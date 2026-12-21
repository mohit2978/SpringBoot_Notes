# Dependency Injection

## 1. What is Dependency Injection (DI)?

**Dependency Injection** means: a class doesn't create the objects it needs. It gets them **from outside**. In Spring, the IoC container does this. DI is the design pattern used to implement **Inversion of Control (IoC)**.

**What it is good for:**
- **Decoupling:** classes are independent of how their dependencies are created and configured.
- **No hardcoded `new`** of concrete classes.
- **It supports the SOLID principles,** especially Dependency Inversion (DIP) and Single Responsibility (SRP).

### The problem: tight coupling

```java
public class User {
    // tightly coupled: concrete instantiation
    Order order = new Order();

    public User() {
        System.out.println("initializing user");
    }
}

public class Order {
    public Order() {
        System.out.println("initializing Order");
    }
}
```

![Tight coupling problem](svgs/01-tight-coupling-problem.svg)

**What is wrong here?**

1. **`User` and `Order` are tightly coupled.** `User` controls how and when its `Order` is created.
2. **It is fragile when requirements change.** Suppose `Order` becomes an interface with several implementations:

   ```java
   public interface Order {
   }

   public class OnlineOrder implements Order {
   }

   public class OfflineOrder implements Order {
   }
   ```

   Now the `User` class itself must be changed:

   ```java
   public class User {
       // code modified directly inside the User class!
       Order order = new OnlineOrder();
   }
   ```

   Every time the implementation changes, the calling classes have to be modified and recompiled.
3. **It breaks the Dependency Inversion Principle (DIP) of SOLID.**

### The Dependency Inversion Principle

> High-level modules should not depend on low-level modules. Both should depend on **abstractions** (interfaces). Do **not** depend on concrete implementations.

![Dependency Inversion Principle](svgs/02-dependency-inversion-principle.svg)

`new OnlineOrder()` is a concrete class, so it violates DIP. The solution is to pass the dependency in from outside, for example through the constructor:

```java
public class User {
    private Order order;

    // whoever uses User creates the concrete Order and passes it in
    public User(Order orderObj) {
        this.order = orderObj;
    }
}
```

### How Spring Boot solves it

Spring creates and connects the objects for us:

```java
@Component
public class Order {
}

@Component
public class User {
    @Autowired
    private Order order;
}
```

`@Autowired` tells Spring to search its `ApplicationContext` for a bean of the required type (`Order`) and inject it into `User`.

> **DI and DIP are not the same:**
> - **DI** = *how* you get the object (from outside).
> - **DIP** = *what* you depend on (an interface, not a concrete class).
>
> DI makes DIP easy, but doesn't enforce it. If `Order` is a concrete class, as in the example above, you use DI, but you still depend on a concrete class.

---

## 2. How does Spring find the right bean?

![How Spring finds the dependency](svgs/03-how-spring-finds-the-dependency.svg)

Section 7 explains the case "found 2 or more" in detail.

---

## 3. When does injection happen in the bean lifecycle?

1. **Application start**
2. **IoC container starts:** configuration and bean definitions are loaded.
3. **Construct the bean:** the constructor is called.
4. **Inject the dependencies** into the constructed bean. (With constructor injection, this happens **together** with step 3.)
5. **`@PostConstruct`** methods run, after everything has been injected.
6. **Use the bean**
7. **`@PreDestroy`** methods run when the context is shutting down.
8. **Bean destroyed**

More about this in [005 bean lifecycle](../005%20bean%20lifecycle/0000notes.md).

---

## 4. The three ways to inject

1. **Field injection**
2. **Setter injection**
3. **Constructor injection** *(recommended, and the standard in the industry)*

![Three ways of injection](svgs/04-three-ways-of-injection.svg)

### 4.1 Field injection

`@Autowired` is written directly on the field.

```java
@Component
public class User {
    @Autowired
    private Order order;

    public User() {
        System.out.println("User initialized");
    }

    public void process() {
        order.process();
    }
}

@Component
@Lazy
public class Order {
    public Order() {
        System.out.println("order initialized");
    }
}
```

```text
Tomcat initialized with port 8080 (http)
Starting service [Tomcat]
User initialized
order initialized
Started SpringbootApplication in 0.811 seconds
```

**How it works:** Spring calls the constructor (`new User()`), and then writes the bean into the private field with the **Java Reflection API** (`field.setAccessible(true)`).

`Order` is `@Lazy`, but it is still created at startup, because the eager `User` needs it.

**Advantage:** very short to write. Fine for a quick prototype or in test classes.

**Three drawbacks:**

**1. No `final` fields**

```java
@Component
public class User {
    @Autowired
    public final Order order; // COMPILE ERROR: Variable 'order' might not have been initialized
}
```

A `final` field must get its value during construction, but field injection happens *afterwards*. So the class can't be immutable.

**2. `NullPointerException` outside Spring**

```java
User userObj = new User(); // order is still null!
userObj.process();         // NullPointerException at runtime
```

The constructor `User()` doesn't show that an `Order` is required. It's a **hidden dependency**.

![Field injection hides dependencies](svgs/05-field-injection-hidden-dependency.svg)

**3. Clumsy unit tests**

There is no constructor or setter to pass a mock in:

```java
class UserTest {
    private Order orderMockObj;
    private User user;

    @BeforeEach
    public void setup() {
        this.orderMockObj = Mockito.mock(Order.class);
        this.user = new User();
        // how do we get orderMockObj into user? There is no constructor or setter!
    }
}
```

You have to let Mockito set the private field with reflection:

```java
class UserTest {
    @Mock
    private Order orderMockObj;

    @InjectMocks
    private User user; // Mockito puts the mock into the private field

    @BeforeEach
    public void setup() {
        MockitoAnnotations.openMocks(this);
    }
}
```

This works, but it's less obvious. If a mock is missing, `@InjectMocks` doesn't complain, and you get a `NullPointerException` later.

### 4.2 Setter injection

`@Autowired` is written on a setter method. Spring creates the object first, then calls the setter.

```java
@Component
public class User {
    private Order order;

    public User() {
        System.out.println("User initialized");
    }

    @Autowired
    public void setOrderDependency(Order order) {
        this.order = order;
    }
}
```

**Advantages:**
1. **It can be changed later:** for example from `OnlineOrder` to `OfflineOrder`, by calling the setter again.
2. **Easy unit tests**, no reflection:

   ```java
   User user = new User();
   user.setOrderDependency(mockOrder);
   ```

**Disadvantages:**
1. **No `final` fields**, because the setter runs after construction.
2. **Risk of an incomplete object:** if nobody calls the setter, `order` is `null`.
3. **Easy to overlook:** the setter may be far down in the file.

**Good use: optional dependencies.**

```java
@Autowired(required = false)            // not called if there is no such bean
public void setMailSender(MailSender mailSender) { this.mailSender = mailSender; }
```

> **Careful:** beans are singletons. Changing a dependency at runtime affects **all** users of the application at once.

### 4.3 Constructor injection (recommended)

The dependencies are parameters of the constructor.

```java
@Component
public class User {
    private final Order order;

    // only one constructor: @Autowired is optional (since Spring 4.3)
    public User(Order order) {
        this.order = order;
        System.out.println("User initialized");
    }
}
```

```text
Tomcat initialized with port 8080 (http)
order initialized
User initialized
Started SpringbootApplication in 0.759 seconds
```

Compare the order with field injection: now `order` is created **first**, because it has to be passed into the constructor of `User`.

> **Correction:** it is often said that constructor injection uses "no reflection". Internally, Spring does call the constructor through reflection. The real point is that **your code and your tests** don't need it: `new User(order)` is plain Java.

**Less typing with Lombok:**

```java
@Component
@RequiredArgsConstructor          // generates the constructor for all final fields
public class User {
    private final Order order;
    private final Invoice invoice;
}
```

#### Which constructor does Spring use?

![Which constructor does Spring use](svgs/07-which-constructor-does-spring-use.svg)

**Rule 1: one constructor.** `@Autowired` is **not needed**.

**Rule 2: several constructors.** `@Autowired` is needed on the one Spring should use. Without it:

```java
@Component
public class User {
    Order order;
    Invoice invoice;

    public User(Order order) {
        this.order = order;
    }

    public User(Invoice invoice) {
        this.invoice = invoice;
    }
}
```

```text
Caused by: org.springframework.beans.BeanInstantiationException:
Failed to instantiate [com.conceptandcoding.learningspringboot.User]: No default constructor found
```

**Fix:**

```java
@Autowired
public User(Invoice invoice) {
    this.invoice = invoice;
}
```

> If one of the constructors is the **no-argument** one, Spring silently uses that one. The application starts, but your dependencies are `null`.

---

## 5. Why constructor injection is recommended

1. **The object is always complete**
   - It can't be created without its required dependencies, so no `NullPointerException` because of a forgotten one.
   - No `if (order == null)` checks.
2. **Immutable with `final`**
   - `private final Order order;` can't be replaced after construction, which is also safer with many threads.
3. **Problems show up early**
   - A missing dependency is visible in the code: `new User()` doesn't even compile.
4. **Plain Java unit tests**

   ```java
   Order mockOrder = Mockito.mock(Order.class);
   User user = new User(mockOrder);
   ```

**Bonus: a built-in alarm.** A constructor with 7 to 10 parameters shows immediately that the class does too much and violates the **Single Responsibility Principle**. Field injection hides this.

> **Correction:** "only constructor injection fails fast" is not true. If a required bean is **missing**, the application doesn't start with **any** of the three types:
>
> ```text
> APPLICATION FAILED TO START
> Description:
> Parameter 0 of constructor in com.conceptandcoding.learningspringboot.User
> required a bean of type 'Order' that could not be found.
> ```
>
> (For a field it says `Field order in ... required a bean of type ...`.) The difference is **outside** Spring: in tests, or with a manual `new`.

### Comparison

![Injection types compared](svgs/06-injection-types-compared.svg)

| | Field | Setter | Constructor |
|---|---|---|---|
| **`final` possible?** | no (compile error) | no | **yes** |
| **`NullPointerException` risk** | high outside Spring | medium, if the setter is skipped | **none for forgotten dependencies** |
| **Unit test** | `@InjectMocks` or reflection | call the setter | **`new User(mock)`** |
| **Missing bean** | startup fails | startup fails | startup fails |
| **Circular dependency** | startup fails since Boot 2.6 (hidden before) | the same | always fails |
| **Recommendation** | avoid | optional dependencies | **everything required** |

---

## 6. Common issue 1: circular dependency

Bean A needs bean B, and bean B (directly or indirectly) needs bean A.

```java
@Component
public class Order {
    @Autowired
    private Invoice invoice;
}

@Component
public class Invoice {
    @Autowired
    private Order order;
}
```

![Circular dependency problem](svgs/08-circular-dependency-problem.svg)

```text
***************************
APPLICATION FAILED TO START
***************************

Description:
The dependencies of some of the beans in the application context form a cycle:
```

Below this line, Spring Boot lists the beans of the cycle: here `invoice` and `order`, each pointing to the other.

> **Since Spring Boot 2.6** circular references are forbidden by default. Before that, Spring could resolve them for field and setter injection, by handing out a half-finished bean. With **constructor** injection it was never possible. The switch `spring.main.allow-circular-references=true` brings the old behaviour back. Use it only as a temporary help for old projects.

### Solution 1: refactoring (best practice)

A circle usually means that the responsibilities aren't split well. Move the logic both classes need into a third one:

![Circular dependency refactoring](svgs/09-circular-dependency-refactoring.svg)

```java
@Service
public class CommonOrderInvoiceService {
    // the shared functionality
}

@Component
public class Order {
    private final CommonOrderInvoiceService commonService;
    public Order(CommonOrderInvoiceService commonService) {
        this.commonService = commonService;
    }
}

@Component
public class Invoice {
    private final CommonOrderInvoiceService commonService;
    public Invoice(CommonOrderInvoiceService commonService) {
        this.commonService = commonService;
    }
}
```

The circle has become a clean graph without cycles (a *Directed Acyclic Graph*, DAG).

> Another clean way is **events**: `Order` publishes an `OrderPlacedEvent`, and `Invoice` listens to it with `@EventListener`. Then `Order` doesn't need to know `Invoice` at all.

### Solution 2: `@Lazy` at one injection point

Spring injects a **proxy** instead of the real bean, which breaks the circle at startup:

![Circular dependency with Lazy](svgs/10-circular-dependency-lazy.svg)

```java
@Component
public class Order {
    @Autowired
    private Invoice invoice;
}

@Component
public class Invoice {
    @Lazy // injects a proxy, so the circle is broken
    @Autowired
    private Order order;
}
```

- `Invoice.order` holds a proxy. The proxy looks up the real `Order` when a method is called.
- One `@Lazy` is enough. It works with constructor injection too: `public Invoice(@Lazy Order order)`.
- The real `Order` is still created at startup here, since it is a normal singleton. Only the *lookup* is delayed.

### Solution 3: `@PostConstruct` (not recommended)

```java
@Component
public class Order {
    @Autowired
    private Invoice invoice;

    @PostConstruct
    public void init() {
        invoice.setOrder(this); // manual wiring
    }
}

@Component
public class Invoice {
    private Order order; // not @Autowired

    public void setOrder(Order order) {
        this.order = order;
    }
}
```

Why not? You are wiring by hand what the IoC container should do. `Invoice` is incomplete until `init()` has run. And `this` is the raw object without its proxy, so `@Transactional` or `@Async` on `Order` wouldn't work when called from `Invoice`.

---

## 7. Common issue 2: several beans of the same type

If an interface has several implementing beans, Spring can't know which one you want:

```java
public interface Order { }

@Component
public class OnlineOrder implements Order { }

@Component
public class OfflineOrder implements Order { }

@Component
public class User {
    @Autowired
    private Order order; // which one should Spring inject?
}
```

```text
APPLICATION FAILED TO START
UnsatisfiedDependencyException: Error creating bean with name 'user':
expected single matching bean but found 2: onlineOrder, offlineOrder
```

The cause inside it is a `NoUniqueBeanDefinitionException`.

![Primary vs Qualifier](svgs/11-primary-vs-qualifier.svg)

### Solution 1: `@Primary` (the default)

```java
@Primary
@Component
public class OnlineOrder implements Order {
}

@Component
public class OfflineOrder implements Order {
}

@Component
public class User {
    @Autowired
    private Order order; // Spring injects OnlineOrder
}
```

### Solution 2: `@Qualifier` (the exact choice)

```java
@Component
@Qualifier("offlineOrderName")
public class OfflineOrder implements Order {
}

@Component
public class User {
    @Qualifier("offlineOrderName")
    @Autowired
    private Order order; // injects OfflineOrder
}
```

`@Qualifier` on the class is optional: **the bean name works too**, so `@Qualifier("offlineOrder")` is enough. With constructor injection it goes in front of the parameter:

```java
public User(@Qualifier("offlineOrder") Order order) {
    this.order = order;
}
```

### `@Primary` vs `@Qualifier`

| | `@Primary` | `@Qualifier` |
|---|---|---|
| Written on | the bean | the injection point (and optionally the bean) |
| Meaning | "take me by default" | "I want exactly this one" |
| Caller has to know about it | no | yes, by name |
| How many | at most one per type | as many as you like |
| If both are used | loses | **wins** |

> **Without any annotation:** if the field or parameter name equals a bean name (`Order offlineOrder`), Spring uses that bean. It works, but a simple rename can break it, so prefer an explicit annotation.

### Solution 3: inject all of them

Very practical when the choice is made at **runtime** (the strategy pattern):

```java
@Service
public class CheckoutService {
    private final Map<String, Order> orders;       // key = bean name

    public CheckoutService(Map<String, Order> orders) {
        this.orders = orders;                      // {onlineOrder=..., offlineOrder=...}
    }

    public void checkout(String type) {
        orders.get(type).process();                // e.g. "onlineOrder"
    }
}
```

`List<Order>` works the same way and contains all implementations. A new implementation is picked up automatically, without changing this class.

---

## Key points

- DI = a class gets its dependencies from outside instead of creating them with `new`.
- DI is the technique. DIP is the principle: depend on **interfaces**, not on concrete classes.
- Spring looks for beans by **type** first. If there are several: `@Qualifier`, then `@Primary`, then the name.
- **Use constructor injection** for everything required: complete objects, `final` fields, simple tests. Setter injection is for optional things. Avoid field injection.
- One constructor needs no `@Autowired`. With several, mark one.
- A missing bean stops the startup with all three injection types.
- Circular dependency: refactor. `@Lazy` is only a quick fix.
- Several implementations: `@Primary` for the default, `@Qualifier` for the exact choice, `Map` or `List` for all.

## Interview questions

1. **What is Dependency Injection? How is it related to IoC?**
   IoC means the framework controls the creation of objects. DI is the way it does that: it passes the dependencies in from outside.
2. **What is the difference between Dependency Injection and Dependency Inversion?**
   DI is a technique for supplying objects. Dependency Inversion is a design principle: depend on abstractions, not on concrete classes.
3. **Which types of injection exist, and which one is recommended?**
   Field, setter and constructor. Constructor injection: it guarantees complete objects, allows `final` fields, and makes tests simple.
4. **When is `@Autowired` optional?**
   Since Spring 4.3, if the class has only one constructor.
5. **Why is field injection discouraged?**
   No `final` fields, hidden dependencies, `null` outside Spring, and harder unit tests.
6. **When would you use setter injection?**
   For optional dependencies or ones that must be changeable later.
7. **How does `@Autowired` decide which bean to inject?**
   First by type. If there are several: `@Qualifier`, then `@Primary`, then the field or parameter name as the bean name. Otherwise an exception.
8. **What is a circular dependency, and how do you resolve it?**
   Two beans need each other. Best: refactor the shared logic into a third class, or use events. Quick fix: `@Lazy` at one injection point.
9. **Why can't Spring resolve a circular dependency with constructor injection?**
   To create A it needs a finished B, and for B a finished A. With field injection it could hand out a half-finished object, but Boot 2.6+ forbids that as well by default.
10. **How does `@Lazy` break the circle?**
    Spring injects a proxy, so the real bean isn't needed yet. The proxy looks it up on the first method call.
11. **`@Primary` vs `@Qualifier`?**
    `@Primary` marks the default bean. `@Qualifier` selects one exactly at the injection point, and wins if both are present.
12. **How do you make a dependency optional?**
    `@Autowired(required = false)` on a setter, or a parameter of type `Optional<X>` or `ObjectProvider<X>`.
13. **How do you inject all implementations of an interface?**
    With a `List<X>` or a `Map<String, X>`, where the keys are the bean names.
14. **What does a constructor with 10 parameters tell you?**
    The class probably has too many responsibilities and should be split.
