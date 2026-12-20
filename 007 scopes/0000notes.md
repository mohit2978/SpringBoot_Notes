# Bean Scopes

The **scope** of a bean tells Spring **how many objects** of it to create, **how long** they live, and **who shares** them.

![Bean scopes overview](svgs/01-bean-scopes-overview.svg)

1. **Singleton:** exactly 1 object per Spring IoC container (the default).
2. **Prototype:** a brand new object every time the bean is requested or injected.
3. **Request:** 1 object per HTTP request (web apps only).
4. **Session:** 1 object per HTTP session (web apps only).
5. **Application:** 1 object per `ServletContext`, i.e. for the entire web application (web apps only).

> There is also a 6th built-in scope, **websocket** (1 object per WebSocket session), and you can register custom scopes. The five above are the ones you need to know.

The same thing as a timeline:

![Scope lifetimes timeline](svgs/02-scope-lifetimes-timeline.svg)

---

## 1. Singleton scope (default)

- **Default:** if there is no `@Scope` on a class or `@Bean` method, the bean is a singleton.
- **1 object per IoC container** (`ApplicationContext`), shared by everybody who injects it.
- **Eager:** created at application startup, before any API request arrives. (Add `@Lazy` to create it on first use instead.)
- **Not thread-safe by itself:** all request threads use the same object, so singletons should be **stateless**.

### Two ways to declare it

```java
// Option 1: String literal
@Scope("singleton")

// Option 2: constant (recommended, no typos)
@Scope(value = ConfigurableBeanFactory.SCOPE_SINGLETON)
```

### Example: one `User` shared by two controllers

```java
@Component
@Scope("singleton")
public class User {

    public User() {
        System.out.println("User initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("User object hashCode: " + this.hashCode());
    }
}
```

```java
@RestController
@RequestMapping(value = "/api")
public class TestController1 {

    @Autowired
    User user;

    public TestController1() {
        System.out.println("TestController1 instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("TestController1 object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode());
    }

    @GetMapping(path = "/fetchUser")
    public ResponseEntity<String> getUserDetails() {
        System.out.println("fetchUser api invoked");
        return ResponseEntity.status(HttpStatus.OK).body("");
    }
}
```

```java
@RestController
@RequestMapping(value = "/api")
@Scope(value = ConfigurableBeanFactory.SCOPE_SINGLETON)
public class TestController2 {

    @Autowired
    User user;

    public TestController2() {
        System.out.println("TestController2 instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("TestController2 object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode());
    }

    @GetMapping(path = "/fetchUser2")
    public ResponseEntity<String> getUserDetails() {
        System.out.println("fetchUser2 api invoked");
        return ResponseEntity.status(HttpStatus.OK).body("");
    }
}
```

**Startup log:**

```text
TestController1 instance initialization
User initialization                                                             <-- User constructor
User object hashCode: 1140202235                                                <-- User @PostConstruct
TestController1 object hashCode: 1046302571 User object hashCode: 1140202235
TestController2 instance initialization
TestController2 object hashCode: 1525241607 User object hashCode: 1140202235    <-- same User reused!
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.771 seconds
```

![Singleton at startup](svgs/03-singleton-startup.svg)

**Order for each bean:** 1. constructor → 2. dependencies are injected (`@Autowired`) → 3. `@PostConstruct`.

**Key observation:** `User` is **not** created a second time for `TestController2`. The same object `1140202235` is injected into both controllers.

### The danger: state in a singleton

![Singleton shared state bug](svgs/04-singleton-shared-state-bug.svg)

```java
@Service
public class OrderService {
    private String userName;                    // BAD: shared by all users

    public Order place(String name) {
        this.userName = name;                   // another thread can overwrite this...
        return orderRepository.save(new Order(this.userName));   // ...before it is read here
    }
}

@Service
public class OrderService {
    public Order place(String name) {           // GOOD: a parameter belongs to one thread only
        return orderRepository.save(new Order(name));
    }
}
```

Fields that hold other singletons (`orderRepository`) are fine, because they never change.

---

## 2. Prototype scope

- **A new object every time** the bean is requested from the container or injected somewhere.
- **Created on demand**, not at startup by itself. **But** if a singleton injects it, it is created at startup together with that singleton (see `Student` in the log below).
- **Good for stateful beans**, where each caller needs its own independent copy.
- **Spring doesn't manage its destruction:** `@PreDestroy` is **never** called. Clean up resources yourself.

### Two ways to declare it

```java
// Option 1: String literal
@Scope("prototype")

// Option 2: constant
@Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE)
```

### Example: prototype and singleton together

```java
// Prototype bean
@Component
@Scope("prototype")
public class User {

    public User() {
        System.out.println("User initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("User object hashCode: " + this.hashCode());
    }
}
```

```java
// Singleton bean (default scope)
@Component
public class Student {

    @Autowired
    User user;

    public Student() {
        System.out.println("Student instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("Student object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode());
    }
}
```

```java
// Prototype controller
@RestController
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
@RequestMapping(value = "/api")
public class TestController1 {

    @Autowired
    User user;

    @Autowired
    Student student;

    public TestController1() {
        System.out.println("TestController1 instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("TestController1 object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode()
                + " Student object hashCode: " + student.hashCode());
    }

    @GetMapping(path = "/fetchUser")
    public ResponseEntity<String> getUserDetails() {
        System.out.println("fetchUser api invoked");
        return ResponseEntity.status(HttpStatus.OK).body("");
    }
}
```

**Phase 1, application startup:**

```text
Student instance initialization                                                 <-- Student is a singleton: created now
User initialization                                                             <-- a new prototype User for Student
User object hashCode: 1510009630                                                <-- User #1
Student object hashCode: 2092450685 User object hashCode: 1510009630
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.768 seconds
```

`TestController1` is a prototype and no singleton needs it, so it is **not** created at startup.

**Phase 2, the API is called (`GET /api/fetchUser`):**

```text
TestController1 instance initialization                                         <-- controller requested: created now
User initialization                                                             <-- another new User for the controller
User object hashCode: 1984730322                                                <-- User #2 (different hashCode!)
TestController1 object hashCode: 1786739287 User object hashCode: 1984730322 Student object hashCode: 2092450685
fetchUser api invoked
```

![Prototype: new object every time](svgs/05-prototype-new-object-every-time.svg)

**Key observations:**
1. `Student` has no scope defined, so it is a **singleton**: `2092450685` is reused everywhere.
2. `User` is a **prototype**: `1510009630` inside `Student`, `1984730322` inside `TestController1`.
3. Each injection of a prototype gets a **completely distinct object**.

### The trap: a prototype inside a singleton

A singleton is created **once**, so its dependencies are injected **once**. The prototype inside it is never renewed:

![Prototype in singleton problem](svgs/06-prototype-in-singleton-problem.svg)

This is the case for the `User` inside `Student` above: it stays `1510009630` forever.

**Fix:** ask the container for a new object each time, for example with `ObjectProvider`:

![Prototype in singleton fix](svgs/07-prototype-in-singleton-fix.svg)

```java
// 1. ObjectProvider (recommended)
@Service
public class OrderService {
    @Autowired
    private ObjectProvider<CartCalculator> calculatorProvider;

    public BigDecimal total(Cart cart) {
        CartCalculator calculator = calculatorProvider.getObject();   // a new one on every call
        return calculator.sum(cart);
    }
}

// 2. @Lookup: Spring overrides this method and returns a new prototype each time
@Service
public abstract class OrderService {
    @Lookup
    protected abstract CartCalculator newCalculator();
}
```

> A scoped proxy (section 4) also works with prototypes, but it creates a new object on **every method call**, so state set by one call is lost in the next. That is rarely what you want.

---

## 3. Request scope (web)

- **1 object per HTTP request**, destroyed when the request is complete. `@PreDestroy` is called.
- **Only in web applications** (`WebApplicationContext`).
- **Lazy:** created the first time it is needed *during* a request, never at startup.
- **Shared within the request:** if several beans inject it during the same request, they all get the **same object**.

### Ways to declare it

```java
// Option 1: String literal
@Scope("request")

// Option 2: constant
@Scope(value = WebApplicationContext.SCOPE_REQUEST)

// Option 3: composed annotation
@RequestScope
```

> **Option 3 is not exactly the same as 1 and 2.** `@RequestScope` already includes `proxyMode = TARGET_CLASS`, so it can be injected into singletons without a crash (see section 4). The same goes for `@SessionScope` and `@ApplicationScope`.

### Example

```java
@Component
@Scope("request")
public class User {

    public User() {
        System.out.println("User initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("User object hashCode: " + this.hashCode());
    }
}
```

```java
@Component
@Scope("prototype")
public class Student {

    @Autowired
    User user;

    public Student() {
        System.out.println("Student instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("Student object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode());
    }
}
```

```java
@RestController
@Scope("request")
@RequestMapping(value = "/api")
public class TestController1 {

    @Autowired
    User user;

    @Autowired
    Student student;

    public TestController1() {
        System.out.println("TestController1 instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("TestController1 object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode()
                + " Student object hashCode: " + student.hashCode());
    }

    @GetMapping(path = "/fetchUser")
    public ResponseEntity<String> getUserDetails() {
        System.out.println("fetchUser api invoked");
        return ResponseEntity.status(HttpStatus.OK).body("");
    }
}
```

**Application startup:**

```text
:: Spring Boot ::                (v3.2.3)
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.795 seconds
```

**None of our beans is created at startup**: two are request-scoped, and no singleton needs the prototype.

**1st request (`GET /api/fetchUser`):**

```text
TestController1 instance initialization
User initialization
User object hashCode: 39793904                                                  <-- User #1
Student instance initialization
Student object hashCode: 275139209 User object hashCode: 39793904               <-- Student shares the SAME User #1
TestController1 object hashCode: 898967761 User object hashCode: 39793904 Student object hashCode: 275139209
fetchUser api invoked
```

**2nd request (`GET /api/fetchUser`):**

```text
TestController1 instance initialization                                         <-- new controller
User initialization                                                             <-- new User
User object hashCode: 1227388929                                                <-- User #2 (new hashCode)
Student instance initialization                                                 <-- new prototype Student
Student object hashCode: 1206886228 User object hashCode: 1227388929            <-- Student shares User #2
TestController1 object hashCode: 1137709937 User object hashCode: 1227388929 Student object hashCode: 1206886228
fetchUser api invoked
```

![Request scope: two requests](svgs/08-request-scope-two-requests.svg)

**Key rule:** within one HTTP request, **all beans get the same object** (`39793904` in request 1, `1227388929` in request 2).

### Prototype vs request

| | Prototype | Request |
|---|---|---|
| **Where** | any Spring app (batch, CLI, messaging, web) | web applications only |
| **Created** | every time it is requested or injected | once per HTTP request |
| **Injected twice in one request** | **2** separate objects | the **same** object |
| **Destruction** | not managed by Spring (no `@PreDestroy`) | Spring destroys it when the request ends |
| **Typical use** | stateful calculations, short-lived helpers | request headers, auth info, audit data |

> ⚠ Request scope is bound to the request **thread**. In an `@Async` method or your own thread there is no active request, and you get `Scope 'request' is not active for the current thread`. Read the value first and pass it as a parameter.

### A realistic example

```java
@Component
@RequestScope
public class RequestInfo {
    private final String requestId = UUID.randomUUID().toString();
    public String getRequestId() { return requestId; }
}

@Service                       // a singleton: works because @RequestScope includes a proxy
public class OrderService {
    @Autowired RequestInfo requestInfo;

    public void place(Order order) {
        log.info("[{}] placing order", requestInfo.getRequestId());   // the id of the CURRENT request
    }
}
```

---

## 4. The scoped proxy: a request bean inside a singleton

### The problem

What happens if an eagerly created **singleton** injects a **request-scoped** bean?

![Scoped proxy problem](svgs/09-scoped-proxy-problem.svg)

```java
@RestController
@Scope("singleton") // created at application startup!
@RequestMapping(value = "/api")
public class TestController1 {

    @Autowired
    User user; // request-scoped bean!
}

@Component
@Scope("request")
public class User {
    // needs an active HTTP request to be created!
}
```

**The application doesn't start:**

```text
org.springframework.beans.factory.UnsatisfiedDependencyException:
Error creating bean with name 'testController1': Unsatisfied dependency expressed through field 'user'...
Scope 'request' is not active for the current thread;
IllegalStateException: No thread-bound request found: Are you referring to request attributes outside of an actual web request?
```

**Why?**
1. `TestController1` is a singleton, so Spring creates it **at startup**.
2. Spring must fill all its `@Autowired` fields at that moment.
3. `User` is request-scoped: it can only exist while there is an **active HTTP request**.
4. At startup there is **no** HTTP request.
5. Spring can't create `User`, so the injection fails and the application crashes.

### The solution: `proxyMode = ScopedProxyMode.TARGET_CLASS`

```java
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class User {

    public User() {
        System.out.println("User initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("User object hashCode: " + this.hashCode());
    }

    public void dummyMethod() { }
}
```

![Scoped proxy solution](svgs/10-scoped-proxy-solution.svg)

1. **At startup** Spring doesn't create the real `User`. It generates a **CGLIB proxy** (a dummy object, a subclass of `User`) and injects that into the singleton.
2. **At runtime**, when the controller calls a method on `user`, the proxy intercepts the call, finds (or creates) the **real `User` of the current request**, and delegates the call to it.

**Startup log with the proxy:**

```text
TestController1 instance initialization
TestController1 object hashCode: 1356419559 User object hashCode: 1159352444    <-- this is the PROXY
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http)
```

**`GET /api/fetchUser`** (the controller calls `user.dummyMethod()`):

```text
fetchUser api invoked
User initialization                                                             <-- the real User is created now
User object hashCode: 1078757370                                                <-- the real User
```

> **Two details worth knowing:**
> - The real object is created only when you **call a method** on it. That is why the example needs `dummyMethod()`: just having the field injected creates nothing.
> - `user.hashCode()` called from the controller always returns the **proxy's** hashCode. `hashCode()` and `equals()` are answered by the proxy itself and not forwarded. Print `this.hashCode()` *inside* `User` to see the real one.

| `proxyMode` | Proxy type | Needs |
|---|---|---|
| `TARGET_CLASS` | CGLIB subclass | a non-final class; don't access its fields directly, only methods |
| `INTERFACES` | JDK dynamic proxy | the bean implements an interface, and you inject the interface |
| `NO` / `DEFAULT` | no proxy | the injecting bean must not outlive the injected one |

> **Rule of thumb:** a longer-living bean can't hold a shorter-living one directly. Use a proxy or an `ObjectProvider`. The other way round (a request bean injecting a singleton) is always fine.

---

## 5. Session scope (web)

- **1 object per HTTP session.** It stays alive across many requests of the same user's browser.
- The session is found through the **`JSESSIONID`** cookie sent by the browser.
- It is destroyed when the session **times out** (`server.servlet.session.timeout`, 30 minutes by default) or is ended with `request.getSession().invalidate()`.

### Ways to declare it

```java
// Option 1: String literal
@Scope("session")

// Option 2: constant
@Scope(value = WebApplicationContext.SCOPE_SESSION)

// Option 3: composed annotation (includes the proxy)
@SessionScope
```

### Example with logout

```java
@Component
@Scope("singleton") // singleton User
public class User {

    public User() {
        System.out.println("User initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("User object hashCode: " + this.hashCode());
    }
}
```

```java
@RestController
@Scope(value = "session") // session-scoped controller
@RequestMapping(value = "/api")
public class TestController1 {

    @Autowired
    User user;

    public TestController1() {
        System.out.println("TestController1 instance initialization");
    }

    @PostConstruct
    public void init() {
        System.out.println("TestController1 object hashCode: " + this.hashCode()
                + " User object hashCode: " + user.hashCode());
    }

    @GetMapping(path = "/fetchUser")
    public ResponseEntity<String> getUserDetails() {
        System.out.println("fetchUser api invoked");
        return ResponseEntity.status(HttpStatus.OK).body("");
    }

    @GetMapping(path = "/logout")
    public ResponseEntity<String> logout(HttpServletRequest request) {
        System.out.println("end the session");
        HttpSession session = request.getSession();
        session.invalidate(); // ends the session!
        return ResponseEntity.status(HttpStatus.OK).body("");
    }
}
```

![Session scope lifecycle](svgs/11-session-scope-lifecycle.svg)

| Step | What happens | `TestController1` | `User` (singleton) |
|---|---|---|---|
| Startup | `User` is created, the controller is not | - | `254812619` |
| 1st `/fetchUser` | new session A, new controller | `1476370807` | `254812619` |
| 2nd `/fetchUser` | same cookie, same session A | `1476370807` (reused) | `254812619` |
| `/logout` | `session.invalidate()`: session A ends | `1476370807` destroyed | `254812619` |
| next `/fetchUser` | new session B, **brand new** controller | `754846954` | `254812619` (still the same) |

### A realistic example: shopping cart

```java
@Component
@SessionScope
public class ShoppingCart implements Serializable {
    private final List<Long> productIds = new CopyOnWriteArrayList<>();
    public void add(Long id) { productIds.add(id); }
    public List<Long> items() { return List.copyOf(productIds); }
}

@RestController                        // a singleton, the proxy finds each user's own cart
public class CartController {
    @Autowired ShoppingCart cart;

    @PostMapping("/cart/{id}")
    public List<Long> add(@PathVariable Long id) {
        cart.add(id);
        return cart.items();
    }
}
```

**Good to know:**
- Keep session beans **small**: one object per logged-in user stays in memory until logout or timeout.
- They are **not automatically thread-safe**: two tabs of the same user can send requests at the same time.
- With several servers, the session lives on only one of them. Use Spring Session (e.g. with Redis) or sticky sessions, and make the bean `Serializable`.
- **Stateless REST APIs with JWT have no session**, so session scope isn't used there.

---

## 6. Application scope (web)

- **1 object per `ServletContext`**: created once, on first use, and shared across the entire web application.

```java
@Scope("application")
@Scope(value = WebApplicationContext.SCOPE_APPLICATION)
@ApplicationScope
```

### Singleton vs application

![Singleton vs application scope](svgs/12-singleton-vs-application-scope.svg)

- **Singleton:** 1 object per **IoC container** (`ApplicationContext`). If a web application has several containers (for example several DispatcherServlets with parent and child contexts), each one creates its **own** singleton.
- **Application:** 1 object per **`ServletContext`**, shared by all IoC containers of that web application.
- **In practice:** a standalone Spring Boot app normally has one `ApplicationContext`, so both behave the same, and application scope is **rarely used**.

---

## 7. Comparison of all 5 scopes

| Scope | Where | Objects | Created | Lives until | `@PreDestroy`? | Use for |
|---|---|---|---|---|---|---|
| **singleton** | any app | 1 per IoC container | at startup | the application stops | yes | stateless services, repositories, configuration |
| **prototype** | any app | 1 per injection / lookup | on demand | the caller drops it | **no** | stateful helpers, temporary tasks |
| **request** | web | 1 per HTTP request | on first use in the request | the request ends | yes | audit info, user IP, request id |
| **session** | web | 1 per HTTP session | on first use in the session | logout or timeout | yes | shopping cart, user settings |
| **application** | web | 1 per ServletContext | on first use | the web application stops | yes | global config shared by several contexts |

![Which scope to choose](svgs/13-which-scope-to-choose.svg)

---

## Key points

- Scope = how many objects, how long they live, who shares them. The default is **singleton**.
- Singletons are created at startup and shared by all threads: keep them **stateless**.
- Prototype = a new object per injection. `@PreDestroy` is never called.
- A prototype injected into a singleton is injected **once**. Use `ObjectProvider` (or `@Lookup`) to get a new one each time.
- Request = one object per request, shared by all beans in that request. Session = one per user session.
- A request or session bean inside a singleton needs a **scoped proxy**. Without one the application fails at startup.
- `@RequestScope`, `@SessionScope` and `@ApplicationScope` already include the proxy. `@Scope("request")` doesn't.
- The proxy chooses the real object on **every method call**.

## Interview questions

1. **What is the default scope of a Spring bean?**
   Singleton: one object per IoC container.
2. **Is a Spring singleton the same as the GoF singleton pattern?**
   No. The pattern allows one object per class (per class loader). Spring creates one per container **and bean definition**, so two `@Bean` methods of the same class give two objects.
3. **Are singleton beans thread-safe?**
   No, Spring doesn't synchronize anything. They are safe as long as they are stateless.
4. **Singleton vs prototype?**
   Singleton: one shared object, created at startup, fully managed. Prototype: a new object for every injection or lookup, and Spring doesn't destroy it.
5. **Is `@PreDestroy` called for prototype beans?**
   No. Spring hands the object over and forgets it. The client has to clean up.
6. **What happens when you inject a prototype into a singleton?**
   It is injected once, when the singleton is created, so the same object is used forever. Use `ObjectProvider`, `@Lookup`, or a scoped proxy.
7. **What happens when you inject a request-scoped bean into a singleton?**
   Without a proxy, startup fails with `UnsatisfiedDependencyException` ("Scope 'request' is not active"). With `proxyMode = TARGET_CLASS` a proxy is injected, which delegates to the real object of the current request.
8. **How does a scoped proxy know which object to use?**
   On every method call it asks the scope for the bean. For request scope, Spring looks it up in the current request, which is bound to the thread.
9. **Prototype vs request scope?**
   Two injections in one request give two prototype objects, but only one request-scoped object. Request scope works only in web apps, and its destruction is managed.
10. **Singleton vs application scope?**
    One per IoC container vs one per `ServletContext`. They are effectively the same in a normal Spring Boot app.
11. **Difference between `@Scope("request")` and `@RequestScope`?**
    `@RequestScope` also sets `proxyMode = TARGET_CLASS`.
12. **When is a session-scoped bean destroyed?**
    When the session is invalidated (logout) or times out.
13. **Can you use a request-scoped bean in an `@Async` method?**
    Not directly: the new thread has no request bound to it. Pass the data you need as a parameter.
14. **Can you create your own scope?**
    Yes. Implement `org.springframework.beans.factory.config.Scope` and register it with `CustomScopeConfigurer` or `beanFactory.registerScope(...)`.
