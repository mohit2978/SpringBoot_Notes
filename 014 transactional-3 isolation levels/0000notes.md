# @Transactional Part 3: Isolation Levels

**Isolation level:** it tells how the changes made by one transaction are visible to other transactions running in parallel. It is the **I** in ACID, and a very important topic in HLD too.

```java
@Transactional(propagation = Propagation.REQUIRED, isolation = Isolation.READ_COMMITTED)
public void updateUser() {

    //some operations here
}
```

## 1. Where does isolation fit in ACID?

![ACID and where isolation fits](svgs/01-acid-where-isolation-fits.svg)

| Letter | Meaning | Example |
|---|---|---|
| **A**tomicity | All or nothing: commit fully or roll back fully. No partial results are left in the DB. | `debitAccount(A)` succeeds, `creditAccount(B)` fails, so the debit is also rolled back and the DB looks as if nothing happened |
| **C**onsistency | The DB moves from one valid state to another valid state | Before the transfer: A = 1000, B = 500, total = 1500. After: A = 700, B = 800, total is still 1500 |
| **I**solation | Running transactions don't see each other's in-progress (uncommitted) work | TX A is updating a balance, TX B cannot see A's uncommitted changes |
| **D**urability | Once committed, data survives crashes | TX commits and is written to disk, the server crashes 1 second later, the data is still there after restart |

In its pure form, isolation means: *"a transaction in progress is completely invisible to others"*. That is the **SERIALIZABLE** level, the strictest one.

Full isolation is too slow for many real-world apps, so databases offer **weaker levels** as a trade-off. An isolation level is the database asking: *"How strictly do you want the I in ACID enforced?"*

> `@Transactional` alone only turns on a transaction. It does **not** give you full isolation. It uses whatever the DB default is, which is usually `READ_COMMITTED`, not `SERIALIZABLE`. If you need stronger guarantees, you must set the level explicitly.

## 2. The 4 levels and the 3 problems

![Which level stops which problem](svgs/02-isolation-levels-vs-problems.svg)

| Isolation level | Dirty read possible | Non-repeatable read possible | Phantom read possible | Concurrency |
|---|:---:|:---:|:---:|---|
| READ_UNCOMMITTED | Yes | Yes | Yes | Highest |
| READ_COMMITTED | No | Yes | Yes | ↓ |
| REPEATABLE_READ | No | No | Yes | ↓ |
| SERIALIZABLE | No | No | No | Lowest |

High concurrency is good, so why not always use `READ_UNCOMMITTED`? Because it allows all 3 problems. The right choice depends on the requirement.

**The default depends on the DB.** Most relational databases use `READ_COMMITTED`, but check yours:

| Database | Default | Worth knowing |
|---|---|---|
| PostgreSQL | READ_COMMITTED | `READ_UNCOMMITTED` behaves like `READ_COMMITTED` |
| Oracle | READ_COMMITTED | supports only READ_COMMITTED and SERIALIZABLE |
| SQL Server | READ_COMMITTED | lock-based by default |
| H2 | READ_COMMITTED | |
| **MySQL (InnoDB)** | **REPEATABLE_READ** | the well-known exception |

---

## 3. Problem 1: Dirty read

Transaction A reads the **uncommitted** data of another transaction. If the other transaction is then **rolled back**, A is left holding a value that never really existed.

![Dirty read problem](svgs/03-dirty-read-problem.svg)

A read "123 is booked" from B, but B got rolled back. **Reading uncommitted data is a dirty read.** It already counts as dirty at the moment of reading; the rollback is what makes it hurt.

### How READ_COMMITTED solves it

As the name says, it reads only **committed** data. A write takes an **exclusive lock** that is kept until the end of the transaction, so nobody can read that row before the writer commits or rolls back.

![Dirty read solved by READ_COMMITTED](svgs/04-dirty-read-solved-read-committed.svg)

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public SeatStatus getStatus(Long seatId) {
    return seatRepository.findById(seatId).orElseThrow().getStatus();
}
```

---

## 4. Problem 2: Non-repeatable read

Transaction A reads the **same row** several times and gets a **different value**.

![Non-repeatable read problem](svgs/05-non-repeatable-read-problem.svg)

At T3 some other transaction set status = Booked for ID 1 and committed, so A got a different value than before. This is **not** a dirty read: the new value *is* committed. The problem is that it changed in the middle of A's work.

### How REPEATABLE_READ solves it

Both locks are released only at the **end of the transaction**. While A holds a shared lock on the row, others can only take another shared lock, so nobody can write to it.

![Non-repeatable read solved by REPEATABLE_READ](svgs/06-non-repeatable-read-solved-repeatable-read.svg)

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public Invoice createInvoice(Long orderId) {
    BigDecimal price = orderRepository.findPrice(orderId);   // 1st read
    BigDecimal tax   = taxService.calculate(price);
    BigDecimal again = orderRepository.findPrice(orderId);   // 2nd read: guaranteed the same
    return new Invoice(again, tax);
}
```

---

## 5. Problem 3: Phantom read

Transaction A executes the **same query** several times, and the **rows returned are different**.

![Phantom read problem](svgs/07-phantom-read-problem.svg)

`REPEATABLE_READ` does not fix this in the locking model, because it locks only the rows that **existed** at the time of the read. Rows 1 and 3 are locked, but nothing stops another transaction from inserting a new row with ID 2 (or ID 4). The next read of `ID>0 and ID<5` then returns 3 rows.

| | Non-repeatable read | Phantom read |
|---|---|---|
| What changes | the **value** in a row you already read | the **set of rows** your query returns |
| Caused by | UPDATE (or DELETE) of that row | INSERT or DELETE inside the range |
| Fixed by | REPEATABLE_READ (lock the row) | SERIALIZABLE (lock the range) |

### How SERIALIZABLE solves it: the range lock

It works like `REPEATABLE_READ` **plus a range lock**. For `ID>0 and ID<5`, it locks IDs 1 to 4, including the ones that don't exist yet.

![Phantom read solved by SERIALIZABLE](svgs/08-phantom-read-solved-serializable.svg)

A **range lock** locks a range of values instead of specific rows. No other transaction can insert or delete rows that would affect that range, even if the individual rows are not explicitly locked. You cannot write anything inside a locked range, so no exclusive lock can be taken there.

**Example:** a transaction reads all orders with `customer_id = 123`. If a second transaction inserts a new order for that customer, the first one would see a phantom row. A range lock on `customer_id = 123` blocks others from adding, deleting or modifying rows there.

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void addOrder(Long customerId, Order order) {
    long open = orderRepository.countOpenOrders(customerId);   // range is protected
    if (open >= 5) throw new LimitExceededException();
    orderRepository.save(order);                               // the limit cannot be broken by a parallel insert
}
```

| Benefits of range locks | Drawbacks |
|---|---|
| **Prevents phantom reads:** the set of rows doesn't change because of inserts or deletes | **Performance overhead:** others can't write into the locked range, which can become a bottleneck |
| **Consistency:** conflicting transactions can't modify overlapping ranges | **Complexity:** the DB needs more logic to manage ranges correctly |
| **Concurrency control:** transactions on *different* ranges still run in parallel | **More deadlocks and retries:** your code must handle them |

---

## 6. The locks behind it

Locking makes sure that no other transaction updates the locked rows.

![Shared vs exclusive lock](svgs/09-shared-vs-exclusive-lock.svg)

- **Shared lock (S)**, also known as **READ lock**: others can still read the item.
- **Exclusive lock (X)**, also known as **WRITE lock**: others can neither read nor write the item.

| The row already has | Another shared lock? | Another exclusive lock? |
|---|:---:|:---:|
| Shared lock | Yes | No |
| Exclusive lock | No | No |

### Locking strategy of each level

![Locking strategy per isolation level](svgs/10-locking-strategy-per-level.svg)

| Isolation level | Read | Write | Result |
|---|---|---|---|
| **Read Uncommitted** | no lock | no lock | Solves nothing: all 3 problems remain, but concurrency is the highest. Suitable only for read-type applications with no writes |
| **Read Committed** | shared lock, released **as soon as the read is done** | exclusive lock, kept till the **end** of the transaction | no dirty read |
| **Repeatable Read** | shared lock, released only at the **end** | exclusive lock, released only at the **end** | + no non-repeatable read |
| **Serializable** | same as Repeatable Read **+ range lock**, released only at the end | same as Repeatable Read | + no phantom read |

> "Write: no lock" for Read Uncommitted is the textbook simplification. Real databases still lock the row for writers, so that two transactions can't overwrite each other's uncommitted data.

**Who takes these locks?** The **database**, not your application. Spring only passes the chosen isolation level on to the DB connection.

---

## 7. What modern databases really do: MVCC

The locking model above is the one to explain in an interview. PostgreSQL, Oracle and MySQL (InnoDB) mostly use **MVCC (Multi-Version Concurrency Control)** for plain SELECTs: they keep old versions of a row, so **readers don't block writers and writers don't block readers**.

![MVCC snapshots](svgs/11-mvcc-snapshot.svg)

So in these databases, A in problem 1 would not *wait*. It would immediately read the last committed version (Free). The guarantee is the same, only the mechanism differs.

| Database | Difference from the standard table |
|---|---|
| PostgreSQL `REPEATABLE_READ` | one snapshot per transaction, so **phantom reads don't happen either** |
| PostgreSQL `SERIALIZABLE` | doesn't make you wait; it detects conflicts and **aborts** one transaction (SQLSTATE `40001`), so you must retry |
| MySQL `REPEATABLE_READ` | a snapshot for plain SELECTs, and gap / next-key locks (a kind of range lock) for `SELECT ... FOR UPDATE`, UPDATE and DELETE; this prevents most phantoms |
| SQL Server `READ_COMMITTED` | uses locks by default; row versioning is available as an option |

---

## 8. Bonus problem: Lost update

This is not one of the 3 classic problems, but it is the most common one in web apps, and `READ_COMMITTED` does **not** prevent it.

![Lost update problem](svgs/12-lost-update-problem.svg)

**Fixes** (no need to raise the isolation level for the whole app):

```java
// 1. Let the DB do the maths in one atomic statement
@Modifying
@Query("update Account a set a.balance = a.balance + :amt where a.id = :id")
int deposit(@Param("id") Long id, @Param("amt") BigDecimal amt);

// 2. Optimistic lock: the second writer gets an OptimisticLockingFailureException and retries
@Entity
public class Account {
    @Id Long id;
    BigDecimal balance;
    @Version Long version;
}

// 3. Pessimistic lock: SELECT ... FOR UPDATE, the second reader waits
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Account a where a.id = :id")
Optional<Account> findForUpdate(@Param("id") Long id);
```

---

## 9. Isolation in Spring

| `Isolation.` | Meaning |
|---|---|
| `DEFAULT` | use the DB's default (this is what you get if you write nothing) |
| `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE` | Spring calls `connection.setTransactionIsolation(...)` before the transaction starts |

**Things that surprise people:**

1. **Isolation is set only when a new transaction starts.** If a `REQUIRED` method joins an existing transaction, its own `isolation` value is silently ignored:

   ```java
   @Service
   public class OrderService {
       @Transactional                                          // starts with the DB default
       public void outer() { reportService.report(); }
   }

   @Service
   public class ReportService {
       @Transactional(isolation = Isolation.SERIALIZABLE)      // ignored! joins outer's transaction
       public void report() { ... }
   }
   ```

   Use `propagation = REQUIRES_NEW` if it really needs its own level. To get an error instead of silence, call `setValidateExistingTransaction(true)` on the transaction manager.

2. **JPA can hide a non-repeatable read.** Calling `findById(1)` twice in one transaction returns the same object from the first-level cache, with no second SELECT. You see the effect with `entityManager.refresh(...)`, or with queries that return plain columns or DTOs.

3. **SERIALIZABLE needs a retry.** The DB may abort your transaction, and the retry must start a **new** transaction, so put it *outside* the transactional method:

   ```java
   // Spring Retry: needs the spring-retry dependency and @EnableRetry
   @Retryable(retryFor = ConcurrencyFailureException.class, maxAttempts = 3)
   public void placeOrder(Long customerId, Order order) {
       orderTxService.addOrder(customerId, order);   // the @Transactional(SERIALIZABLE) method, in another bean
   }
   ```

4. **Keep transactions short.** The stricter the level, the longer locks (or snapshots) are held. Don't call external APIs inside a `REPEATABLE_READ` or `SERIALIZABLE` transaction.

---

## 10. Which level should I use?

![Which isolation level to choose](svgs/13-which-isolation-level-to-choose.svg)

If the interviewer asks which isolation level to use, **ask back whether non-repeatable reads are a problem** for this use case. If yes, use `REPEATABLE_READ`. If not, go with `READ_COMMITTED`. Use `SERIALIZABLE` only when a decision depends on a whole range of rows.

| Use case | Level |
|---|---|
| Approximate dashboard counters | READ_UNCOMMITTED (where supported) or READ_COMMITTED |
| Normal CRUD API | READ_COMMITTED |
| Invoice or report reading the same rows several times | REPEATABLE_READ |
| Seat booking, stock, balance updates | READ_COMMITTED + `@Version` or `FOR UPDATE` |
| "Max 5 open orders", no overlapping bookings | SERIALIZABLE + retry, or a DB constraint |

---

## Key points

- Isolation level = how visible one transaction's changes are to other parallel transactions.
- **Dirty read:** uncommitted data. **Non-repeatable read:** same row, different value. **Phantom read:** same query, different rows.
- Each level fixes one more problem: READ_COMMITTED fixes dirty reads, REPEATABLE_READ adds non-repeatable reads, SERIALIZABLE adds phantoms.
- The difference is **how long locks are held**: the shared lock is released right after the read (READ_COMMITTED) or at the end (REPEATABLE_READ); SERIALIZABLE adds a range lock.
- Stricter level = less concurrency.
- The default comes from the DB: mostly READ_COMMITTED, but REPEATABLE_READ in MySQL.
- MVCC databases give the same guarantees with snapshots instead of making readers wait.
- READ_COMMITTED doesn't stop lost updates. Use an atomic update, `@Version` or `FOR UPDATE`.
- In Spring, `isolation` is ignored when the method joins an existing transaction.

## Interview questions

1. **What is an isolation level?**
   It defines how and when the changes of one transaction become visible to other concurrent transactions.
2. **Dirty read vs non-repeatable read?**
   A dirty read sees *uncommitted* data. A non-repeatable read sees *committed* data, but the same row gives a different value the second time.
3. **Non-repeatable read vs phantom read?**
   The first is about a changed *value* in an existing row (UPDATE). The second is about a changed *set of rows* (INSERT/DELETE).
4. **How does READ_COMMITTED prevent dirty reads?**
   With locking: the writer holds an exclusive lock until commit, so readers wait. With MVCC: readers get the last committed version.
5. **Why does READ_COMMITTED still allow non-repeatable reads?**
   The shared lock is released right after each read (or, with MVCC, every statement gets a new snapshot), so another transaction can change the row between two reads.
6. **Why doesn't REPEATABLE_READ stop phantoms, according to the standard?**
   It locks only existing rows. A row that doesn't exist yet can't be locked, so it can be inserted. A range lock is needed.
7. **What is a range lock?**
   A lock on a range of values, including the gaps. No one can insert, delete or modify rows inside the range until the transaction ends.
8. **Shared vs exclusive lock?**
   Many transactions can hold a shared (read) lock together. An exclusive (write) lock is held by only one and is not compatible with any other lock.
9. **What is the default isolation level in Spring?**
   `Isolation.DEFAULT`, i.e. the DB's default: READ_COMMITTED in PostgreSQL, Oracle and SQL Server, REPEATABLE_READ in MySQL.
10. **Why not always use SERIALIZABLE?**
    It has the lowest concurrency: more waiting, more deadlocks, and aborted transactions that must be retried.
11. **What happens if a SERIALIZABLE method is called from an existing READ_COMMITTED transaction?**
    With `REQUIRED` it joins the existing transaction, and its isolation setting is ignored. Use `REQUIRES_NEW` for a separate one.
12. **What is MVCC?**
    The DB keeps several versions of a row. Readers use a snapshot, so reads and writes don't block each other.
13. **Two users update the same balance at the same time under READ_COMMITTED. What can go wrong?**
    A lost update. Fix it with an atomic UPDATE, optimistic locking (`@Version`), or pessimistic locking (`SELECT ... FOR UPDATE`).
14. **Does `@Transactional` alone guarantee full isolation?**
    No. It uses the DB's default level, which usually allows non-repeatable and phantom reads.
