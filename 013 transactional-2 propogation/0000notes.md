# @Transactional Part 2: Transaction Managers & Propagation

## 1. Hierarchy of transaction managers

![Transaction manager hierarchy](svgs/01-transaction-manager-hierarchy.svg)

- **`TransactionManager`** is the top-level interface. It is empty: it has no methods of its own.
- **`PlatformTransactionManager`** extends it and defines the **3 core methods**: `getTransaction`, `commit`, `rollback`.
- **`AbstractPlatformTransactionManager`** is an abstract class that **provides default implementations** of these 3 methods. This is also where the propagation logic lives. Child classes override only the parts specific to them.

Which implementation is used depends on how you talk to the DB (JDBC, Hibernate, JPA, ...), but **the method signatures always come from `PlatformTransactionManager`**.

| Concrete class | Used for | Transaction type |
|---|---|---|
| `DataSourceTransactionManager` | plain JDBC: you write the queries | local |
| `JdbcTransactionManager` | extends `DataSourceTransactionManager`, with better exception translation on commit/rollback | local |
| `HibernateTransactionManager` | Hibernate used directly | local |
| `JpaTransactionManager` | JPA (Java Persistence API): entities mapped to tables, most queries are generated | local |
| `JtaTransactionManager` | JTA (Java Transaction API) | **distributed**: spans several databases or resources |

> **Local** = one database. **Distributed** = several databases or resources that must commit together.

---

## 2. Two approaches to transaction management

### Declarative: using annotations

```java
@Component
public class User {

    @Transactional
    public void updateUser() {
        System.out.println("UPDATE QUERY TO update the user db values");
    }
}
```

- Spring Boot looks at what you use (JDBC or JPA) and **auto-configures the right transaction manager**.
- It's simple, with minimal boilerplate code.

### Why do we need a programmatic approach at all?

Look at this method:

```java
@Component
public class User {

    @Transactional
    public void updateUser() {
        //1. update DB
        //2. External API call
        //3. update DB
    }
}
```

`@Transactional` covers the **whole method**. While the external or third-party API takes its time, the **DB connection is held open the entire time**. At peak hours this exhausts the connection pool and chokes the system. **Don't use `@Transactional` around a slow external call.**

![External API call inside a transaction](svgs/02-external-api-inside-transaction.svg)

### Programmatic: using code

With the programmatic approach, we decide exactly when a transaction opens and closes. So we can wrap only the DB operations and leave the API call outside:

```java
public void updateUser() {
    transactionTemplate.executeWithoutResult(status -> userRepository.markPending(id));   // TX 1
    ApiResult result = externalApi.call(id);                                              // no transaction, no connection held
    transactionTemplate.executeWithoutResult(status -> userRepository.saveResult(result)); // TX 2
}
```

> The price: these are now two transactions. If the API call or step 3 fails, step 1 is **already committed**, so you need a status like `PENDING` / `FAILED`, or a compensating update.

![Declarative vs programmatic](svgs/03-declarative-vs-programmatic.svg)

| | Declarative (`@Transactional`) | Programmatic |
|---|---|---|
| Code | minimal | more, managed manually |
| Control | whole method | exactly the lines you choose |
| Needs a proxy call | yes | no |
| Use it for | most service methods | external calls in between, fine-grained limits |

---

## 3. Declarative, with an explicit transaction manager

`AppConfig`:

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        DriverManagerDataSource dataSource = new DriverManagerDataSource();
        dataSource.setDriverClassName("org.h2.Driver");
        dataSource.setUrl("jdbc:h2:mem:testdb");
        dataSource.setUsername("sa");
        dataSource.setPassword("");
        return dataSource;
    }

    @Bean
    public PlatformTransactionManager userTransactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

```java
@Component
public class UserDeclarative {

    @Transactional(transactionManager = "userTransactionManager")
    public void updateUserProgrammatic() {
        //SOME DB OPERATIONS
        System.out.println("Insert Query ran");
        System.out.println("Update Query ran");
    }
}
```

`transactionManager = "..."` takes the **bean name** (here: the name of the `@Bean` method) and tells Spring which manager to use.

> **Correction:** there are *not* automatically two managers. Once you define your own `TransactionManager` bean, Spring Boot **backs off** and doesn't create its default one. So with a single manager the attribute is optional. You need it when you define **two or more** managers yourself, for example one per database.
>
> `DriverManagerDataSource` is fine for demos, but it opens a new connection every time. Real apps use a pool (HikariCP, the Spring Boot default).

---

## 4. Programmatic approach 1: `PlatformTransactionManager`

(Same `AppConfig` as above.)

```java
@Component
public class UserProgrammaticApproach1 {

    PlatformTransactionManager userTransactionManager;

    UserProgrammaticApproach1(PlatformTransactionManager userTransactionManager) {
        this.userTransactionManager = userTransactionManager;
    }

    public void updateUserProgrammatic() {
        TransactionStatus status = userTransactionManager.getTransaction(null);
        try {
            //SOME INITIAL SET OF DB OPERATIONS
            System.out.println("Insert Query run1");
            System.out.println("Update Query run1");
            userTransactionManager.commit(status);
        }
        catch (Exception e) {
            userTransactionManager.rollback(status);
        }
    }
}
```

1. `getTransaction(null)` gives us a transaction. `null` means "use the default settings" (REQUIRED, DB default isolation).
2. In the `try` block we run the operations and call `commit()`.
3. If anything fails, `rollback()` is called.

> ⚠ This example **swallows the exception**, so the caller believes everything worked. Commit after the `try`, and rethrow:
>
> ```java
> TransactionStatus status = tm.getTransaction(null);
> try {
>     // DB operations
> } catch (RuntimeException | Error e) {
>     tm.rollback(status);
>     throw e;
> }
> tm.commit(status);   // outside the try: a failed commit must not be followed by rollback()
> ```

---

## 5. Programmatic approach 2: `TransactionTemplate`

`TransactionTemplate` is a **wrapper around `getTransaction`, `commit` and `rollback`**. The template handles them, and we write only the business logic.

Add this bean to `AppConfig`. The template needs the transaction manager:

```java
@Bean
public TransactionTemplate transactionTemplate(PlatformTransactionManager userTransactionManager) {
    return new TransactionTemplate(userTransactionManager);
}
```

```java
@Component
public class UserProgrammaticApproach2 {

    TransactionTemplate transactionTemplate;

    public UserProgrammaticApproach2(TransactionTemplate transactionTemplate) {
        this.transactionTemplate = transactionTemplate;
    }

    public void updateUserProgrammatic() {
        TransactionCallback<TransactionStatus> dbOperationsTask = (TransactionStatus status) -> {
            System.out.println("Insert Query ran");
            System.out.println("Update Query ran");
            return status;
        };
        TransactionStatus status = transactionTemplate.execute(dbOperationsTask);
    }
}
```

`execute()` takes the functional interface `TransactionCallback`. It calls `getTransaction`, runs the callback, then calls `commit()` or `rollback()` depending on whether an exception was thrown. This is better than approach 1 because we don't write those calls ourselves.

![TransactionTemplate flow](svgs/04-transaction-template-flow.svg)

In practice you return a real result, or nothing:

```java
Long id = transactionTemplate.execute(status -> orderRepository.save(order).getId());

transactionTemplate.executeWithoutResult(status -> {
    orderRepository.save(order);
    if (stockIsEmpty) status.setRollbackOnly();   // roll back without throwing an exception
});
```

### Internal source code of `TransactionTemplate.execute()`

```java
public class TransactionTemplate extends DefaultTransactionDefinition
        implements TransactionOperations, InitializingBean {

    @Override
    public void afterPropertiesSet() {
        if (this.transactionManager == null) {
            throw new IllegalArgumentException("Property 'transactionManager' is required");
        }
    }

    @Override
    @Nullable
    public <T> T execute(TransactionCallback<T> action) throws TransactionException {
        Assert.state(this.transactionManager != null, "No PlatformTransactionManager set");

        if (this.transactionManager instanceof CallbackPreferringPlatformTransactionManager cpptm) {
            return cpptm.execute(this, action);
        }
        else {
            TransactionStatus status = this.transactionManager.getTransaction(this);
            T result;
            try {
                result = action.doInTransaction(status);
            }
            catch (RuntimeException | Error ex) {
                // Transactional code threw application exception -> rollback
                rollbackOnException(status, ex);
                throw ex;
            }
            catch (Throwable ex) {
                // Transactional code threw unexpected exception -> rollback
                rollbackOnException(status, ex);
                throw new UndeclaredThrowableException(ex, "TransactionCallback threw undeclared checked exception");
            }
            this.transactionManager.commit(status);
            return result;
        }
    }
}
```

Note `getTransaction(this)`: the template **is itself** a `TransactionDefinition`. That is why you can set the propagation, isolation and name directly on it.

---

## 6. Transaction propagation

When a transactional method is called, Spring first checks its **PROPAGATION** value. It tells whether a new transaction has to be created or not.

Suppose `m1()` and `m2()` both have `@Transactional`, and `m1()` calls `m2()`:

```java
@Transactional
m1() {
    m2()
}

@Transactional
m2() {

}
```

**Propagation decides:** does `m2()` use the same transaction as `m1()`, or does it get a separate one?

![All propagation types](svgs/05-propagation-types-overview.svg)

| Propagation | Parent transaction exists | No parent transaction | Memory aid |
|---|---|---|---|
| **`REQUIRED`** (default) | join it | create new | Share it: all in this together |
| `REQUIRES_NEW` | suspend it, create own, then resume it | create new | I need my own, don't involve me in yours |
| `SUPPORTS` | join it | run without | With or without, I'm fine either way |
| `NOT_SUPPORTED` | suspend it, run without, then resume it | run without | Keep me out of any transaction |
| `MANDATORY` | join it | **throw exception** | You MUST have one before calling me |
| `NEVER` | **throw exception** | run without | You must NOT have one when calling me |
| `NESTED` | savepoint inside it | create new | Undo only my part if I fail |

> **Mental model:** *"When method B is called, what should it do with the existing transaction of method A?"*

The setup for the pictures and outputs below: `UserService.m1()` calls `UserDAO.m2()`, in **two different beans**.

```java
@Service
public class UserService {
    @Autowired
    UserDAO userDAO;

    @Transactional
    public void m1() {
        System.out.println("Transaction Active :" + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Transaction Name :" + TransactionSynchronizationManager.getCurrentTransactionName());
        System.out.println("Some DB operation");
        userDAO.m2();
        System.out.println("Some DB operation");
    }
}
```

```java
@Service
public class UserDAO {

    @Transactional                    // the propagation is changed here
    public void m2() {
        System.out.println("Transaction Active :" + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Transaction Name :" + TransactionSynchronizationManager.getCurrentTransactionName());
        System.out.println("Some DB operation1");
        System.out.println("Some DB operation2");
    }
}
```

The **transaction name** is the trick to see what happened: it is the name of the method that *started* the transaction.

### 6.1 REQUIRED (default)

```java
@Transactional(propagation = Propagation.REQUIRED)
// if(parent txn present)
//     Use it;
// else
//     Create new transaction;
```

![REQUIRED](svgs/06-required.svg)

```text
2025-03-04T22:50:47.772+05:30  INFO 58852 --- [01TransactionThread]
initialization in 0 ms
Transaction Active :true
Transaction Name :com.app.mohit.UserService.m1
Some DB operation
Transaction Active :true
Transaction Name :com.app.mohit.UserService.m1     ← m2() joined m1()'s transaction (same name)
Some DB operation1
Some DB operation2
Some DB operation
```

Inside `m2()` the name is still `UserService.m1`: it joined the parent, and no new transaction was created.

**Use it for** almost everything.

#### The trap: you can't "catch away" a failure in a shared transaction

```java
@Transactional
public void placeOrder(Order order) {
    orderRepository.save(order);
    try {
        paymentLogDAO.log(order);          // REQUIRED, throws a RuntimeException
    } catch (Exception e) {
        log.warn("logging failed, never mind");
    }
}   // UnexpectedRollbackException here, and the order is NOT saved
```

![REQUIRED rollback-only trap](svgs/13-required-rollback-only-trap.svg)

The message is *"Transaction silently rolled back because it has been marked as rollback-only"*. If the second step really is optional, put it in `REQUIRES_NEW`, or catch the exception **inside** `log()` so that it never crosses the proxy.

### 6.2 REQUIRES_NEW

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
// if(parent txn present)
//     Suspend the parent txn;
//     Create a new Txn and once finished;
//     Resume the parent txn;
// else
//     Create new transaction and execute the method;
```

![REQUIRES_NEW](svgs/07-requires-new.svg)

```text
2025-03-04T22:49:53.110+05:30  INFO 53184 --- [01TransactionThread]
initialization in 1 ms
Transaction Active :true
Transaction Name :com.app.mohit.UserService.m1
Some DB operation
Transaction Active :true
Transaction Name :com.app.mohit.UserDAO.m2          ← m2() has its own brand new transaction
Some DB operation1
Some DB operation2
Some DB operation
```

The name is now `UserDAO.m2`: a **separate** transaction was created, and the one of `m1()` was suspended.

**Use it for** work that must survive a failure of the caller, such as an audit log:

![REQUIRES_NEW audit log](svgs/14-requires-new-audit-log.svg)

> ⚠ **Two things to know:**
> - The suspended transaction **keeps its connection**, so each call needs a **second** one. Under load, if all threads hold one connection and wait for another, the pool is deadlocked.
> - If `m2()` throws and `m1()` doesn't catch it, the exception travels on, and `m1()` rolls back **too**.

### 6.3 SUPPORTS

```java
@Transactional(propagation = Propagation.SUPPORTS)
// if(parent txn present)
//     Use it;
// Else
//     Execute the method without any transaction;
```

![SUPPORTS](svgs/08-supports.svg)

**Output with `SUPPORTS` on `m1()`** (called from the controller, so no parent) **and REQUIRED on `m2()`:**

```text
initialization in 1 ms
Transaction Active :false                              ← m1() SUPPORTS, no parent: no transaction
Transaction Name :com.app.mohit.UserService.m1
Some DB operation
Transaction Active :true                               ← m2() REQUIRED creates its own
Transaction Name :com.app.mohit.UserDAO.m2
Some DB operation1
Some DB operation2
Some DB operation
```

**Output with `SUPPORTS` on both:**

```text
initialization in 2 ms
Transaction Active :false
Transaction Name :com.app.mohit.UserService.m1
Some DB operation
Transaction Active :false                              ← m2() SUPPORTS too, no parent: no transaction either
Transaction Name :com.app.mohit.UserService.m1
Some DB operation1
Some DB operation2
Some DB operation
```

> **Why is there a name when nothing is active?** With `SUPPORTS`, Spring still opens a *transaction scope* and gives it a name, but there is no real DB transaction behind it. So trust **`isActualTransactionActive()`**, not the name.

**Use it for** read methods that don't care either way.

### 6.4 NOT_SUPPORTED

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
// if(parent txn present)
//     Suspend the parent txn;
//     Execute the method without any transaction;
//     Resume the parent txn;
// else
//     Execute the method without any transaction;
```

![NOT_SUPPORTED](svgs/09-not-supported.svg)

**Use it for** work that must not run in a transaction, for example some DDL statements or stored procedures.

> It does **not** solve the external API problem from section 2: the suspended parent still holds its connection while it waits.

### 6.5 MANDATORY

```java
@Transactional(propagation = Propagation.MANDATORY)
// if(parent txn present)
//     Use it;
// Else
//     Throw exception;
```

![MANDATORY](svgs/10-mandatory.svg)

The exception is `IllegalTransactionStateException: No existing transaction found for transaction marked with propagation 'mandatory'`.

**Use it for** methods that make no sense alone, such as `debit()`, which must always be paired with `credit()`.

### 6.6 NEVER

```java
@Transactional(propagation = Propagation.NEVER)
// if(parent txn present)
//     Throw exception;
// Else
//     Execute the method without any transaction;
```

![NEVER](svgs/11-never.svg)

The parent must not have any transaction either. Otherwise: `IllegalTransactionStateException: Existing transaction found for transaction marked with propagation 'never'`.

**Use it for** guarding slow methods, such as a long external call, so nobody calls them while holding a DB connection.

### 6.7 NESTED

```java
@Transactional(propagation = Propagation.NESTED)
// if(parent txn present)
//     Set a savepoint inside the parent txn;
//     If this method fails, roll back only to the savepoint;
// else
//     Create new transaction;
```

![NESTED](svgs/12-nested.svg)

| | `REQUIRES_NEW` | `NESTED` |
|---|---|---|
| Transactions / connections | 2 / 2 | 1 / 1 |
| Child fails (and the parent catches it) | parent is not affected | parent is not affected: back to the savepoint |
| **Parent fails after the child is done** | child **stays committed** | child is **rolled back too** |

> `NESTED` uses JDBC savepoints, so it works with `DataSourceTransactionManager` / `JdbcTransactionManager`. With **JPA/Hibernate it normally doesn't work** and throws `NestedTransactionNotSupportedException`.

---

## 7. Where do I put `propagation`: on the parent or on the child?

**On the CHILD (the called) method.**

![Where to put propagation](svgs/17-where-to-put-propagation.svg)

| Method | Role | What it controls |
|---|---|---|
| **Parent** `m1()` | caller / initiator | opens the initial transaction for the whole business operation |
| **Child** `m2()` | callee / participant | **decides how to take part**: join (`REQUIRED`), own transaction (`REQUIRES_NEW`), run without (`NOT_SUPPORTED`), insist on one (`MANDATORY`), ... |

Why the child?

1. When `m1()` calls `userDAO.m2()`, the Spring AOP proxy intercepts the call to `m2()`.
2. The proxy reads `@Transactional(propagation = ...)` **on `m2()`** and asks: *is there an active transaction from `m1()`?*
3. Depending on the setting, it **joins** it, **suspends** it and starts a new one, runs **without** one, or **throws** an exception.

**Can the parent have a propagation too?** Yes, but it only describes how the parent behaves towards *its own* caller (a controller, a scheduled task, another service).

> **Proxy requirement:** for the child's propagation to be checked, the call must go **through a proxy**, so the child normally lives in a separate Spring bean. With an internal call (`this.m2()`), the setting is completely ignored. That is the next section.

---

## 8. Self-invocation: the critical gotcha

`@Transactional` works **only when the method is called through the Spring proxy**. If `m1()` calls `m2()` directly in the **same class**, the `@Transactional` on `m2()` is ignored.

![Self-invocation problem](svgs/15-self-invocation-problem.svg)

```java
@RestController
public class UserController {
    @Autowired
    UserService userService;

    @GetMapping("/user")
    void getUser() {
        userService.m1();
    }
}
```

```java
@Service
public class UserService {

    @Transactional
    void m1() {
        System.out.println("Transaction Active :"
                + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Transaction Name :"
                + TransactionSynchronizationManager.getCurrentTransactionName());
        System.out.println("Some DB operation");
        m2();   // DIRECT CALL: the Spring proxy is bypassed!
        System.out.println("Some DB operation");
    }

    @Transactional
    void m2() {
        System.out.println("Transaction Active :"
                + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Transaction Name :"
                + TransactionSynchronizationManager.getCurrentTransactionName());
        System.out.println("Some DB operation1");
        System.out.println("Some DB operation2");
    }
}
```

**Output:**

```text
initialization in 4 ms
Transaction Active :true
Transaction Name :com.app.mohit.UserService.m1
Some DB operation
Transaction Active :true
Transaction Name :com.app.mohit.UserService.m1     ← still m1's transaction
Some DB operation1
Some DB operation2
Some DB operation
```

> **Careful:** with plain `REQUIRED` this output is *identical* to the correct one in section 6.1, because `m2()` would have joined `m1()` anyway. The bug becomes visible when `m2()` has **another propagation** (with `REQUIRES_NEW` the name should change, but it doesn't), or when `m1()` is **not** transactional: then `m2()` runs with no transaction at all.

> Make transactional methods **`public`**. Non-public ones (like `void m1()` above) work only since Spring 6, and only with class-based (CGLIB) proxies. In older versions the annotation is silently ignored. `private` methods never work.

### Fix: move `m2()` to a separate bean

![Self-invocation fix](svgs/16-self-invocation-fix.svg)

This is the `UserService` + `UserDAO` setup from section 6. It is the cleanest fix. The alternatives:

```java
// Inject yourself: "self" is the proxy
@Service
public class UserService {
    @Autowired @Lazy
    private UserService self;

    @Transactional
    public void m1() { self.m2(); }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void m2() { ... }
}

// Or use TransactionTemplate: it needs no proxy at all
public void m1() {
    transactionTemplate.executeWithoutResult(status -> m2());
}
```

---

## 9. Full declarative example: with and without a parent transaction

```java
@Component
public class UserDeclarative {

    @Autowired
    UserDAO userDAOobj;

    @Transactional
    public void updateUser() {
        System.out.println("Is transaction active: " + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Current transaction name: " + TransactionSynchronizationManager.getCurrentTransactionName());

        System.out.println("Some initial DB operation");
        userDAOobj.dbOperationWithRequiredPropagation();
        System.out.println("Some final DB operation");
    }

    public void updateUserFromNonTransactionalMethod() {
        System.out.println("Is transaction active: " + TransactionSynchronizationManager.isActualTransactionActive());
        System.out.println("Current transaction name: " + TransactionSynchronizationManager.getCurrentTransactionName());
        System.out.println("Some initial DB operation");
        userDAOobj.dbOperationWithRequiredPropagation();
        System.out.println("Some final DB operation");
    }
}
```

```java
@Component
public class UserDAO {

    /**
     * if(parent txn present)
     *      use it
     * else
     *      create new
     */
    @Transactional(propagation = Propagation.REQUIRED)
    public void dbOperationWithRequiredPropagation() {
        boolean isTransactionActive = TransactionSynchronizationManager.isActualTransactionActive();
        String currentTransactionName = TransactionSynchronizationManager.getCurrentTransactionName();
        System.out.println("****************************");
        System.out.println("Propagation.REQUIRED: Is parent transaction active: " + isTransactionActive);
        System.out.println("Propagation.REQUIRED: Current transaction name: " + currentTransactionName);
        System.out.println("****************************");
    }
}
```

**Output of `updateUser()` (parent transaction present):**

```text
Is transaction active: true
Current transaction name: com.conceptandcoding.learningspringboot.TransactionManagement.UserDeclarative.updateUser
Some initial DB operation
****************************
Propagation.REQUIRED: Is parent transaction active: true
Propagation.REQUIRED: Current transaction name: com.conceptandcoding.learningspringboot.TransactionManagement.UserDeclarative.updateUser
****************************
Some final DB operation
```

**Output of `updateUserFromNonTransactionalMethod()` (no parent transaction):**

```text
Is transaction active: false
Current transaction name: null
Some initial DB operation
****************************
Propagation.REQUIRED: Is parent transaction active: true
Propagation.REQUIRED: Current transaction name: com.conceptandcoding.learningspringboot.TransactionManagement.UserDAO.dbOperationWithRequiredPropagation
****************************
Some final DB operation
```

There is no active transaction in the second case, so `REQUIRED` creates a brand new one, named after `UserDAO.dbOperationWithRequiredPropagation`.

> The label "Is **parent** transaction active: true" is misleading in the second output. At that point the method is already inside the **new** transaction, so it prints its own, not the parent's.

---

## 10. Setting the propagation programmatically

### Approach 1: `PlatformTransactionManager`

We pass a `DefaultTransactionDefinition` that holds the **name** and the **propagation behaviour**:

```java
@Component
public class UserDAO {

    PlatformTransactionManager userTransactionManager;

    UserDAO(PlatformTransactionManager userTransactionManager) {
        this.userTransactionManager = userTransactionManager;
    }

    /**
     * if(parent txn present) use it
     * else create new
     */
    public void dbOperationWithRequiredPropagationUsingProgrammaticApproach1() {
        DefaultTransactionDefinition transactionDefinition = new DefaultTransactionDefinition();
        transactionDefinition.setName("Testing REQUIRED propagation");
        transactionDefinition.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
        TransactionStatus status = userTransactionManager.getTransaction(transactionDefinition);
        try {
            //EXECUTE operation
            System.out.println("****************************");
            System.out.println("Propagation.REQUIRED: Is transaction active: "
                    + TransactionSynchronizationManager.isActualTransactionActive());
            System.out.println("Propagation.REQUIRED: Current transaction name: "
                    + TransactionSynchronizationManager.getCurrentTransactionName());
            System.out.println("****************************");
            userTransactionManager.commit(status);
        }
        catch (Exception e) {
            userTransactionManager.rollback(status);
        }
    }
}
```

### Approach 2: `TransactionTemplate`

Set the **propagation behaviour** and a **name** on the bean (the other beans in `AppConfig` stay the same; this demo used the username `sa2`):

```java
@Bean
public TransactionTemplate transactionTemplate(PlatformTransactionManager userTransactionManager) {
    TransactionTemplate transactionTemplate = new TransactionTemplate(userTransactionManager);
    transactionTemplate.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRED);
    transactionTemplate.setName("TRANSACTION TEMPLATE REQUIRED PROPAGATION");
    return transactionTemplate;
}
```

```java
@Component
public class UserDAO {

    TransactionTemplate transactionTemplate;

    UserDAO(TransactionTemplate transactionTemplate) {
        this.transactionTemplate = transactionTemplate;
    }

    /**
     * if(parent txn present) use it
     * else create new
     */
    public void dbOperationWithRequiredPropagationUsingProgrammaticApproach2() {
        TransactionCallback<TransactionStatus> operations = (TransactionStatus status) -> {
            //some operations for this method
            System.out.println("****************************");
            System.out.println("Propagation.REQUIRED: Is transaction active: "
                    + TransactionSynchronizationManager.isActualTransactionActive());
            System.out.println("Propagation.REQUIRED: Current transaction name: "
                    + TransactionSynchronizationManager.getCurrentTransactionName());
            System.out.println("****************************");
            return status;
        };
        TransactionStatus status = transactionTemplate.execute(operations);
    }
}
```

**Output when a parent transaction exists (`updateUser()` is transactional):**

```text
Is transaction active: true
Current transaction name: com.conceptandcoding.learningspringboot.TransactionManagement.UserDeclarative.updateUser
Some initial DB operation
****************************
Propagation.REQUIRED: Is transaction active: true
Propagation.REQUIRED: Current transaction name: com.conceptandcoding.learningspringboot.TransactionManagement.UserDeclarative.updateUser
****************************
Some final DB operation
```

**Output without a parent transaction (called from the non-transactional method):**

```text
Is transaction active: false
Current transaction name: null
Some initial DB operation
****************************
Propagation.REQUIRED: Is transaction active: true
Propagation.REQUIRED: Current transaction name: TRANSACTION TEMPLATE REQUIRED PROPAGATION
****************************
Some final DB operation
```

Without a parent, the template creates a new transaction with its own configured name.

> A `TransactionTemplate` holds **one** configuration. If you need different propagation values, create one template for each. Don't change the settings of a shared bean at runtime.

---

## Key points

- `PlatformTransactionManager` defines `getTransaction`, `commit` and `rollback`. `AbstractPlatformTransactionManager` implements them and handles propagation.
- `@Transactional` covers the whole method. For slow external calls in between, use `TransactionTemplate` around the DB parts only.
- Propagation answers: *what do I do with the transaction of whoever calls me?* Put it on the **child** method. The default is **REQUIRED**.
- `REQUIRED` = one shared transaction, so one failure rolls back everything, even if you catch the exception.
- `REQUIRES_NEW` = an independent transaction and a **second connection**. `NESTED` = a savepoint in the same transaction (JDBC only).
- `MANDATORY` and `NEVER` are guards: they throw `IllegalTransactionStateException`.
- `this.m2()` bypasses the proxy, so its `@Transactional` is ignored. Move it to another bean.
- To check what is going on, print `isActualTransactionActive()` and `getCurrentTransactionName()`.

## Interview questions

1. **What is transaction propagation?**
   It defines how a transactional method behaves when it is called with, or without, an existing transaction: join, create, suspend, run without, or throw.
2. **What is the default propagation?**
   `REQUIRED`: join the existing transaction, or create a new one.
3. **`REQUIRED` vs `REQUIRES_NEW`?**
   `REQUIRED` shares the caller's transaction, so both commit or roll back together. `REQUIRES_NEW` suspends it and commits or rolls back independently, on a second connection.
4. **`REQUIRES_NEW` vs `NESTED`?**
   `REQUIRES_NEW` is a separate physical transaction that stays committed even if the caller fails later. `NESTED` is a savepoint inside the caller's transaction, so it is undone if the caller rolls back.
5. **`SUPPORTS` vs `NOT_SUPPORTED`?**
   `SUPPORTS` uses the caller's transaction if there is one. `NOT_SUPPORTED` never uses one and suspends it if present.
6. **`MANDATORY` vs `NEVER`?**
   `MANDATORY` throws if there is *no* transaction. `NEVER` throws if there *is* one.
7. **m1 (REQUIRED) calls m2 (REQUIRED), m2 throws a RuntimeException, m1 catches it. What happens?**
   The shared transaction was marked rollback-only, so everything is rolled back and m1's caller gets an `UnexpectedRollbackException`.
8. **How would you save an audit record even if the main transaction fails?**
   In a separate bean, in a method with `REQUIRES_NEW`.
9. **Why doesn't `@Transactional(propagation = REQUIRES_NEW)` work when called from the same class?**
   The call goes to `this`, not to the proxy, so the annotation is never evaluated. Move the method to another bean, inject the bean into itself, or use `TransactionTemplate`.
10. **Should propagation be set on the caller or on the called method?**
    On the called method. The proxy of the called bean evaluates it.
11. **What is the risk of using `REQUIRES_NEW` a lot?**
    Each nested call needs an extra connection while the outer one is still held. This can exhaust the pool, or even deadlock it.
12. **Declarative vs programmatic transaction management?**
    Declarative is simple and covers whole methods through a proxy. Programmatic gives exact control over the limits and needs no proxy, but more code.
13. **Why is an external API call inside `@Transactional` a bad idea?**
    The DB connection (and any locks) stay occupied while waiting, which starves the connection pool under load.
14. **What does `TransactionTemplate` do?**
    It wraps `getTransaction`, `commit` and `rollback` around your callback, and rolls back and rethrows if the callback throws.
15. **Which transaction manager handles transactions across two databases?**
    `JtaTransactionManager`, together with a JTA provider. The others manage a single resource.
