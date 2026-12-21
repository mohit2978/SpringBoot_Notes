# Unsatisfied Dependency Problem, and How to Choose a Bean Dynamically

## 1. The problem

An interface has **several implementations**, and all of them are Spring beans (for example with `@Component`). When somebody injects the interface, Spring can't know which one to take.

![Unsatisfied dependency problem](svgs/01-unsatisfied-dependency-problem.svg)

**The interface:**

```java
public interface Order {
    public void createOrder();
}
```

**First implementation:**

```java
@Component
public class OnlineOrder implements Order {

    public OnlineOrder() {
        System.out.println("Online Order Initialized");
    }

    public void createOrder() {
        System.out.println("created Online Order");
    }
}
```

**Second implementation:**

```java
@Component
public class OfflineOrder implements Order {

    public OfflineOrder() {
        System.out.println("Offline Order initialized");
    }

    public void createOrder() {
        System.out.println("created Offline Order");
    }
}
```

**The injection point** (here `User` is a controller):

```java
@RestController
@RequestMapping(value = "/api")
public class User {

    @Autowired
    Order order;

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder() {
        order.createOrder();
        return ResponseEntity.ok("");
    }
}
```

**The result at startup:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Field order in com.example.demo.User required a single bean, but 2 were found:
	- offlineOrder: defined in file [...]
	- onlineOrder: defined in file [...]

Action:

Consider marking one of the beans as @Primary, updating the consumer to accept multiple beans,
or using @Qualifier to identify the bean that should be consumed
```

In the stack trace you find an `UnsatisfiedDependencyException: Error creating bean with name 'user'`, caused by a **`NoUniqueBeanDefinitionException`**.

> **Correction:** the earlier version of this note mixed two different messages. They look similar but mean the opposite:
>
> | Message | Meaning | Fix |
> |---|---|---|
> | `required a single bean, but 2 were found` | **too many** candidates | `@Primary`, `@Qualifier`, or the solutions below |
> | `required a bean of type '...' that could not be found` | **no** candidate | `@Component` missing, or the class is outside the scanned packages |

---

## 2. The two standard fixes: `@Primary` and `@Qualifier`

Both give Spring the missing hint. The difference is **who** decides:

- **`@Primary`** is written on the **bean**: *"Take me by default."*
- **`@Qualifier`** is written at the **injection point**: *"I want exactly this one."*

### `@Primary`: the default bean

```java
@Primary                                    // the default for everybody
@Component
public class OnlineOrder implements Order {
    public void createOrder() {
        System.out.println("created Online Order");
    }
}

@Component
public class OfflineOrder implements Order {
    public void createOrder() {
        System.out.println("created Offline Order");
    }
}
```

```java
@RestController
@RequestMapping(value = "/api")
public class User {

    @Autowired
    Order order;                            // no extra annotation: gets OnlineOrder

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder() {
        order.createOrder();
        return ResponseEntity.ok("");
    }
}
```

```text
POST /api/createOrder   ->   created Online Order
```

![Primary: the default bean](svgs/10-primary-default-bean.svg)

- All classes that inject an `Order` get `OnlineOrder`, without changing them.
- To change the default, move `@Primary` to the other class. That's **one** place for the whole application.
- **Only one** bean of a type may be `@Primary`. With two, the startup fails again: `more than one 'primary' bean found among candidates`.
- It also works on `@Bean` methods:

  ```java
  @Bean
  @Primary
  public Order onlineOrder() { return new OnlineOrder(); }
  ```

### `@Qualifier`: exactly this bean

```java
@Component                                  // bean name: onlineOrder
public class OnlineOrder implements Order { ... }

@Component                                  // bean name: offlineOrder
public class OfflineOrder implements Order { ... }
```

```java
@RestController
@RequestMapping(value = "/store")
public class StoreController {

    @Qualifier("offlineOrder")              // the name of the bean
    @Autowired
    Order order;                            // gets OfflineOrder

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder() {
        order.createOrder();
        return ResponseEntity.ok("");
    }
}
```

```text
POST /store/createOrder   ->   created Offline Order
```

- The text is the **bean name** (class name with a small first letter), or a name you give the bean yourself with `@Qualifier("...")` on the class.
- With **constructor injection** it goes in front of the parameter:

  ```java
  public StoreController(@Qualifier("offlineOrder") Order order) {
      this.order = order;
  }
  ```

- A **typo** in the name is not noticed by the compiler. The application then fails at startup, because no bean matches.

### Both together: `@Qualifier` wins

A very common combination: one default, and a few exceptions.

```java
@Primary
@Component
public class OnlineOrder implements Order { ... }

@Component
public class OfflineOrder implements Order { ... }
```

```java
public class User {
    @Autowired
    Order order;                            // no wish: @Primary decides -> OnlineOrder
}

public class StoreController {
    @Qualifier("offlineOrder")
    @Autowired
    Order order;                            // exact wish: @Qualifier decides -> OfflineOrder
}
```

![Primary and Qualifier together](svgs/11-primary-and-qualifier-together.svg)

### The difference

| | `@Primary` | `@Qualifier` |
|---|---|---|
| **Written on** | the bean (class or `@Bean` method) | the injection point (and optionally the bean) |
| **Meaning** | "take me by default" | "I want exactly this one" |
| **Who decides?** | the provider of the bean | the class that uses the bean |
| **Applies to** | every injection point of this type | only this one injection point |
| **Needs a name?** | no | yes, as text |
| **How many?** | at most one per type | as many as you like |
| **If both are present** | loses | **wins** |
| **Changing the choice** | in one place, for all | at every injection point |
| **Typical example** | the main database, the standard payment provider | the second database for reports, the one class that needs offline orders |

**Remember it like this:** a café serves coffee with cow's milk by default (`@Primary`). If you say "with oat milk, please" (`@Qualifier`), you get oat milk. Everybody who says nothing gets the default.

> Both have the same limit: the choice is written **in the code**. The next section shows what that means.

---

## 3. The limitation: the choice is hardcoded

Let's look at what happens at startup and at runtime, using `@Qualifier`. With `@Primary` it is the same: every request goes to the same bean.

```java
@RestController
@RequestMapping(value = "/api")
public class User {

    @Qualifier("onlineOrderObject")
    @Autowired
    Order order;

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder() {
        order.createOrder();
        return ResponseEntity.ok("");
    }
}
```

```java
@Qualifier("onlineOrderObject")
@Component
public class OnlineOrder implements Order {

    public OnlineOrder() {
        System.out.println("Online Order Initialized");
    }

    public void createOrder() {
        System.out.println("created Online Order");
    }
}
```

```java
@Qualifier("offlineOrderObject")
@Component
public class OfflineOrder implements Order {

    public OfflineOrder() {
        System.out.println("Offline Order initialized");
    }

    public void createOrder() {
        System.out.println("created Offline Order");
    }
}
```

> **Rule:** the text in `@Qualifier("onlineOrderObject")` at the injection point must match the one on the bean. If the class has no `@Qualifier`, the bean name counts (`onlineOrder`).

**Startup log:** **both** beans are created, because both have `@Component`:

```text
2024-05-07T16:41:14.520+05:30 INFO 98826 --- [           main] c.c.l.SpringBootApplication
2024-05-07T16:41:14.521+05:30 INFO 98826 --- [           main] c.c.l.SpringBootApplication
2024-05-07T16:41:14.953+05:30 INFO 98826 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer
2024-05-07T16:41:14.959+05:30 INFO 98826 --- [           main] o.apache.catalina.core.StandardService
2024-05-07T16:41:14.959+05:30 INFO 98826 --- [           main] o.apache.catalina.core.StandardEngine
2024-05-07T16:41:14.985+05:30 INFO 98826 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]
2024-05-07T16:41:14.985+05:30 INFO 98826 --- [           main] w.s.c.ServletWebServerApplicationContext
Offline Order initialized
Online Order Initialized
2024-05-07T16:41:15.149+05:30 INFO 98826 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer
2024-05-07T16:41:15.154+05:30 INFO 98826 --- [           main] c.c.l.SpringBootApplication
```

**A request:**

```http
POST http://localhost:8090/api/createOrder
```

```text
2024-05-07T16:41:54.579+05:30 INFO 98826 --- [nio-8090-exec-2] o.a.c.c.C.[Tomcat].[localhost].[/]
2024-05-07T16:41:54.579+05:30 INFO 98826 --- [nio-8090-exec-2] o.s.web.servlet.DispatcherServlet
2024-05-07T16:41:54.580+05:30 INFO 98826 --- [nio-8090-exec-2] o.s.web.servlet.DispatcherServlet
created Online Order
```

**Observation:** the choice is hardcoded. Every request goes to `OnlineOrder`.

![Qualifier hardcodes the choice](svgs/02-qualifier-hardcodes-the-choice.svg)

### Does this break Dependency Injection?

The idea of DI is that the class using a dependency doesn't have to know which concrete implementation it gets. With `@Qualifier("onlineOrderObject")`, the controller **does** decide it, in the code.

> Strictly speaking it's still DI: Spring creates and injects the object, and the field has the interface type. But the **choice** is hardcoded, so part of the flexibility is lost.

If the choice has to be dynamic, there are two solutions:
- **Solution 1:** decide at **runtime**, for each request.
- **Solution 2:** decide at **startup**, from the configuration.

![When is the decision made](svgs/08-when-is-the-decision-made.svg)

---

## 4. Solution 1: choose at runtime

In many real applications, the decision depends on something that is only known during the request: a request parameter, an HTTP header, the tenant, or a value in the database.

So **all** candidates are injected, and the code selects the right one.

![Solution 1: runtime selection](svgs/03-solution1-runtime-selection.svg)

```java
@RestController
@RequestMapping(value = "/api")
public class User {

    @Qualifier("onlineOrderObject")
    @Autowired
    Order onlineOrderObj;

    @Qualifier("offlineOrderObject")
    @Autowired
    Order offlineOrderObj;

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder(@RequestParam boolean isOnlineOrder) {
        // decided at runtime, for each request
        if (isOnlineOrder) {
            onlineOrderObj.createOrder();
        } else {
            offlineOrderObj.createOrder();
        }
        return ResponseEntity.ok("");
    }
}
```

The interface and the two implementations (with `@Qualifier` and `@Component`) stay exactly as in section 3.

**Why this is used in the industry:**
1. **Truly dynamic:** `?isOnlineOrder=true` and `?isOnlineOrder=false` work at the same time, for different clients.
2. **No extra cost per request:** both beans are singletons, created once at startup and ready for all requests.

### Better with more than two types: the Strategy pattern with a `Map`

With every new order type, the `if/else` needs another field, another `@Qualifier` and another branch. Spring can do this work for you: if you inject a **`Map<String, Order>`**, it is filled with **all** beans of type `Order`. The key is the **bean name**.

![Strategy with a Map](svgs/04-strategy-with-map.svg)

```java
@Component("online")
public class OnlineOrder implements Order { ... }

@Component("offline")
public class OfflineOrder implements Order { ... }
```

```java
@Service
public class OrderService {

    private final Map<String, Order> orders;     // {online=OnlineOrder, offline=OfflineOrder}

    public OrderService(Map<String, Order> orders) {
        this.orders = orders;
    }

    public void createOrder(String type) {
        Order order = orders.get(type);
        if (order == null) {
            throw new IllegalArgumentException("Unknown order type: " + type + ", allowed: " + orders.keySet());
        }
        order.createOrder();
    }
}
```

```java
@PostMapping("/createOrder")
public ResponseEntity<String> createOrder(@RequestParam String type) {   // ?type=online
    orderService.createOrder(type);
    return ResponseEntity.ok("");
}
```

A new `@Component("express")` class is picked up automatically. `OrderService` doesn't change (the **Open/Closed Principle**).

> **Tip:** always check for `null`. The type comes from the client, so it can be anything.

---

## 5. Solution 2: choose at startup, from the configuration

If the decision depends on the **environment** or the configuration, we can create **only the bean that is needed**:

- Remove `@Component` from `OnlineOrder` and `OfflineOrder`.
- Write a `@Configuration` class (`AppConfig`) with a `@Bean` method.
- Read the property with `@Value("${isOnlineOrder}")`.
- Return the matching object.

![Solution 2: configuration at startup](svgs/05-solution2-config-at-startup.svg)

**1. The implementations, without `@Component`:**

```java
// no @Component: the object is created in the configuration class
public class OnlineOrder implements Order {

    public OnlineOrder() {
        System.out.println("Online Order Initialized");
    }

    public void createOrder() {
        System.out.println("created Online Order");
    }
}
```

```java
// no @Component here either
public class OfflineOrder implements Order {

    public OfflineOrder() {
        System.out.println("Offline Order initialized");
    }

    public void createOrder() {
        System.out.println("created Offline Order");
    }
}
```

**2. The configuration class:**

```java
@Configuration
public class AppConfig {

    @Bean
    public Order createOrderBean(@Value("${isOnlineOrder}") boolean isOnlineOrder) {
        if (isOnlineOrder) {
            return new OnlineOrder();
        } else {
            return new OfflineOrder();
        }
    }
}
```

**3. `application.properties`:**

```properties
isOnlineOrder=false
```

**4. The controller:**

```java
@RestController
@RequestMapping(value = "/api")
public class User {

    // clean: no @Qualifier and no if/else in the controller
    @Autowired
    Order order;

    @PostMapping("/createOrder")
    public ResponseEntity<String> createOrder() {
        order.createOrder();
        return ResponseEntity.ok("");
    }
}
```

**Startup log** with `isOnlineOrder=false`:

```text
2024-05-08T19:30:38.605+05:30 INFO 45167 --- [           main] o.apache.catalina.core.StandardService   :
2024-05-08T19:30:38.606+05:30 INFO 45167 --- [           main] o.apache.catalina.core.StandardEngine    :
2024-05-08T19:30:38.631+05:30 INFO 45167 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       :
2024-05-08T19:30:38.632+05:30 INFO 45167 --- [           main] w.s.c.ServletWebServerApplicationContext :
Offline Order initialized
2024-05-08T19:30:38.793+05:30 INFO 45167 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  :
2024-05-08T19:30:38.798+05:30 INFO 45167 --- [           main] c.c.l.SpringBootApplication              :
```

**Observation:** **only** `Offline Order initialized` appears. An `OnlineOrder` object was never created.

**A request:**

```http
POST http://localhost:8090/api/createOrder
```

```text
2024-05-08T19:32:33.610+05:30 INFO 45167 --- [nio-8090-exec-2] o.a.c.c.C.[Tomcat].[localhost].[/]       :
2024-05-08T19:32:33.610+05:30 INFO 45167 --- [nio-8090-exec-2] o.s.web.servlet.DispatcherServlet        :
2024-05-08T19:32:33.611+05:30 INFO 45167 --- [nio-8090-exec-2] o.s.web.servlet.DispatcherServlet        :
created Offline Order
```

> **"Dynamic" here means: without changing the code.** The value is read **once, at startup**. After changing the property you have to restart the application.

### What it is really good for

The same JAR behaves differently in each environment:

![Same JAR, different environments](svgs/06-same-jar-different-environments.svg)

### The same with Spring's own annotations

Spring Boot has annotations for exactly this. Then you don't need the `if` in a configuration class:

```java
@Component
@ConditionalOnProperty(name = "isOnlineOrder", havingValue = "true")
public class OnlineOrder implements Order { ... }

@Component
@ConditionalOnProperty(name = "isOnlineOrder", havingValue = "false", matchIfMissing = true)
public class OfflineOrder implements Order { ... }
```

This is the topic of [009 conditionalOn property](../009%20conditionalOn%20property/0000notes.md). To choose by environment (dev, test, prod), see [010 profiles](../010%20profiles/0000notes.md).

---

## 6. The `@Value` annotation

`@Value` injects a value into a field, a constructor parameter or a `@Bean` method parameter. The value can come from:

1. **Property files:** `application.properties` or `application.yml`, with `${property.name}`
2. **Environment variables, JVM properties (`-D`) and command line arguments**, with the same syntax
3. **A literal** written directly into the annotation

![Where @Value gets its value](svgs/07-where-value-gets-its-value.svg)

| Syntax | Result |
|---|---|
| `@Value("${isOnlineOrder}")` | the value of the property. If it is missing, the application doesn't start |
| `@Value("${isOnlineOrder:true}")` | the property, or `true` if it isn't set |
| `@Value("false")` | the fixed value `false` |
| `@Value("${allowed.types:online,offline}") List<String> types` | a comma-separated list |

So you can override the file when starting the application, without touching the JAR:

```bash
java -jar app.jar --isOnlineOrder=true
```

### Example with a literal

```java
@Configuration
public class AppConfig {

    @Bean
    public Order createOrderBean(@Value("false") boolean isOnlineOrder) {
        if (isOnlineOrder) {
            return new OnlineOrder();
        } else {
            return new OfflineOrder();
        }
    }
}
```

- Spring converts the text `"false"` into the `boolean` value `false`.
- So the method always returns `new OfflineOrder()`.

This only shows how `@Value` works. In practice a fixed value makes no sense here, because the choice is hardcoded again.

> **Two common mistakes:**
> - Forgetting `${...}`: `@Value("isOnlineOrder")` is the *text* "isOnlineOrder", not the property. For a `boolean` this fails at startup.
> - Using a `@Value` **field** in the constructor: it isn't filled yet. Use a constructor parameter.
>
> For groups of related settings, `@ConfigurationProperties` is cleaner than many `@Value`s.

---

## 7. Comparison

| | `@Qualifier` only | Solution 1: runtime | Solution 2: configuration |
|---|---|---|---|
| **When is it decided?** | when writing the code | for every request | once, at startup |
| **Which beans are created?** | both | both | **only the selected one** |
| **What does the user of the bean know?** | the name of the bean | all candidates (or a `Map`) | **only the interface** |
| **Where does the choice come from?** | annotation in the code | request, header, database | properties, environment variables |
| **How to change it** | edit, build, deploy | just send another request | change the property and restart |
| **Good for** | a fixed assignment | business decisions | different environments, mock vs real |

![Which solution to choose](svgs/09-which-solution-to-choose.svg)

---

## Key points

- Several beans of one type and no hint: the application fails at startup with `NoUniqueBeanDefinitionException`.
- "2 were found" and "could not be found" are different problems.
- `@Primary` = the default, written on the bean. `@Qualifier` = the exact choice, written at the injection point. If both are present, `@Qualifier` wins.
- Both solve the ambiguity, but the choice is fixed in the code.
- **Solution 1:** inject all candidates and choose per request. With more than two, use a `Map<String, Order>` (Strategy pattern).
- **Solution 2:** a `@Bean` method creates only the matching bean, depending on a property. The controller knows only the interface.
- `@Value("${key:default}")`: with a default, the application starts even if the property is missing.
- Command line arguments beat environment variables, and those beat `application.properties`.

## Interview questions

1. **What does `UnsatisfiedDependencyException` mean?**
   Spring couldn't provide a dependency: either there is no matching bean, or there are several and it can't choose. The cause at the end of the stack trace tells you which.
2. **An interface has two implementations, and the application doesn't start. What are your options?**
   `@Primary`, `@Qualifier`, inject all of them as a `List` or `Map`, or create only one (`@Bean` with a condition, `@ConditionalOnProperty`, `@Profile`).
3. **What is the difference between `@Primary` and `@Qualifier`?**
   `@Primary` marks the default bean and is written on the bean itself. `@Qualifier` selects one specific bean by name and is written at the injection point.
4. **What happens if both are used?**
   `@Qualifier` wins, because it is the more specific one. Injection points without a qualifier get the `@Primary` bean.
5. **Can two beans of the same type be `@Primary`?**
   No. When the type is injected without a qualifier, the application fails with "more than one 'primary' bean found".
6. **What is the disadvantage of `@Qualifier`?**
   The concrete choice is hardcoded in the class that uses the bean.
7. **How can you choose the implementation for each request?**
   Inject all of them, ideally as `Map<String, Order>`, and look up the right one by a key from the request.
8. **What are the keys of an injected `Map<String, Order>`?**
   The bean names, for example `onlineOrder`, or the name given in `@Component("online")`.
9. **Which design pattern is this?**
   The Strategy pattern: interchangeable algorithms behind one interface, selected at runtime.
10. **How can you choose the implementation without changing the code?**
   With a property: a `@Bean` method that reads it with `@Value`, `@ConditionalOnProperty`, or profiles.
11. **Runtime selection vs selection at startup?**
   Runtime: all beans exist, and each request can differ. Startup: only one bean exists, and all requests use it until a restart.
12. **What happens if a property used in `@Value` doesn't exist?**
   The application fails at startup with "Could not resolve placeholder", unless there is a default: `${key:default}`.
13. **Which one wins: a command line argument, an environment variable, or `application.properties`?**
    The command line argument, then the environment variable, then the file.
14. **`@Value` vs `@ConfigurationProperties`?**
    `@Value` is for single values. `@ConfigurationProperties` binds a whole group of properties to a class, type-safe and with optional validation.
