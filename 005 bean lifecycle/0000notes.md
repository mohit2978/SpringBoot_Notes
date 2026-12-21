# Beans and the Bean Lifecycle

## 1. What is a bean? What is the IoC container?

- **A bean is a Java object that is created, assembled and managed by the Spring IoC container.**
- **IoC container (Inversion of Control):** the core engine of Spring.
  - It creates the objects, wires their dependencies together, configures them, and manages their destruction.
  - In code it is the **`ApplicationContext`** (in web applications, a `WebApplicationContext`).

The whole life of a bean on one page. The rest of this note explains the steps.

![Bean lifecycle overview](svgs/01-bean-lifecycle-overview.svg)

---

## 2. Two ways to create a bean

1. **`@Component`** on the class (automatic, "convention over configuration")
2. **`@Bean`** on a method inside a `@Configuration` class (explicit)

![Two ways to create a bean](svgs/02-two-ways-to-create-a-bean.svg)

| | `@Component` | `@Bean` |
|---|---|---|
| Where | on your class | on a method in a `@Configuration` class |
| Who creates the object | Spring calls the constructor | your code in the method |
| Bean name | class name with a small first letter: `user` | method name: `createUserBean` |
| Several beans of one class | no | yes, one per method |
| Library classes you can't edit | no | yes |

---

## 3. `@Component`: convention over configuration

- Spring creates the bean following standard conventions. No XML or Java configuration is needed.
- `@Controller`, `@RestController`, `@Service`, `@Repository` and `@Configuration` **all contain `@Component` internally**. So Spring recognises classes with these annotations as beans too. They are called **stereotype annotations**.

```java
package com.conceptandcoding.learningspringboot;

import org.springframework.stereotype.Component;

@Component
public class User {

    String username;
    String email;

    // the Java compiler adds a default no-argument constructor automatically
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

During startup, Spring calls `new User()` and keeps the object in the IoC container.

### What if we write our own constructor?

```java
@Component
public class User {

    String username;
    String email;

    // custom parameterized constructor
    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

**Result:**

```text
***************************
APPLICATION FAILED TO START
***************************
Parameter 0 of constructor in com.conceptandcoding.learningspringboot.User
required a bean of type 'java.lang.String' that could not be found.
```

![Constructor parameters](svgs/03-constructor-parameters.svg)

**Why?**
1. As soon as you define a constructor, the Java compiler **no longer adds the default no-argument one**.
2. So Spring has to call `User(String, String)`, and looks for a **bean** for each parameter.
3. There is no bean of type `String`, and Spring can't guess which values you want.

> **Correction:** `@Component` does **not** always need a no-argument constructor. The exact rule is:
> - **One constructor:** Spring uses it. All parameters must be **beans** (or have `@Value`). That's normal constructor injection.
> - **Several constructors:** Spring uses the one marked `@Autowired`, otherwise the no-argument one.
>
> With values from the configuration, even Strings work: `public User(@Value("${user.name}") String username, ...)`.

---

## 4. `@Bean` in a `@Configuration` class

When the constructor needs special values, **`@Bean`** comes into the picture:

- Remove `@Component` from the class.
- Create a `@Configuration` class with a method annotated with `@Bean`.
- In that method, write exactly how to build the object.

**1. The class (no `@Component`):**

```java
public class User {

    String username;
    String email;

    public User(String username, String email) {
        this.username = username;
        this.email = email;
    }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

**2. The configuration class:**

```java
package com.conceptandcoding.learningspringboot;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public User createUserBean() {
        // telling Spring how to create the bean and which arguments to supply
        return new User("defaultusername", "defaultemail");
    }
}
```

**Typical real use:** a class from a library, where you can't add `@Component`:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

### Several beans of the same type

With `@Bean` you can create as many beans of one type as you need, one per method:

```java
@Configuration
public class AppConfig {

    @Bean
    public User createUserBean() {
        return new User("defaultusername", "defaultemail");
    }

    @Bean
    public User createAnotherUserBean() {
        return new User("anotherUsername", "anotheremail");
    }
}
```

Spring now has **two different beans** of type `User`. Whoever injects a `User` has to say which one:

![Two beans of the same type](svgs/04-two-beans-of-same-type.svg)

```java
@Autowired
@Qualifier("createUserBean")     // the bean name = the method name
private User user;

@Bean
@Primary                         // or: this one is used when nobody asks for a specific one
public User createUserBean() { ... }
```

> If the **field name** equals a bean name (`User createUserBean;`), Spring also picks that one.

### What if there is both a `@Component` and a `@Bean` for the same class?

> **Correction:** "`@Bean` always wins" is only half true. It depends on the **bean name**:
>
> | Names | What happens |
> |---|---|
> | **Different** (`user` from `@Component`, `createUserBean` from the method: our example) | You get **both** beans, and injecting `User` is ambiguous (see above) |
> | **Same** (the method is called `user()`) | In plain Spring the `@Bean` definition replaces the scanned one. Spring Boot disables bean overriding by default, so depending on the version you may get a `BeanDefinitionOverrideException` at startup |
>
> **Best practice: use only one of the two for a class.**

---

## 5. How Spring Boot finds beans

### 1. With `@ComponentScan`

It scans the base package **and all its sub-packages** for classes with `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController` and `@Configuration`.

![Component scan](svgs/05-component-scan.svg)

`@SpringBootApplication` already includes `@ComponentScan` for the package of the main class. You only need to write it yourself to scan **other** packages:

```java
@SpringBootApplication
@ComponentScan(basePackages = "com.conceptandcoding.learningspringboot")
public class SpringbootApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

### 2. Through `@Configuration` classes

- Spring processes all `@Bean` methods in classes annotated with `@Configuration`.
- `@Configuration` contains `@Component`. So the component scan finds these classes first, and then their `@Bean` methods are called.

> **"Bean not found"?** Check these three: does the class have an annotation, is its package below the main class, and is it really a `@Configuration` class that holds the `@Bean` method?

---

## 6. When are beans created? Eager vs lazy

![Eager vs lazy](svgs/06-eager-vs-lazy-timeline.svg)

**Eager (default)**
- Created **during application startup**.
- The default scope is **singleton**, and **all singleton beans are eager by default**.
- When Tomcat starts accepting requests, all of them are already constructed and injected.
- Advantage: **fail fast**. A missing dependency stops the startup, not a customer's request.

**Lazy**
- Created **on demand**, when the bean is requested or injected for the first time.
- This applies to:
  1. beans with `@Lazy` on the class or `@Bean` method;
  2. prototype-scoped beans (a new one each time they are requested).

```java
@Lazy
@Component
public class Order {

    public Order() {
        System.out.println("initializing Order");
    }
}
```

All beans can be made lazy with `spring.main.lazy-initialization=true`. That is handy during development, but errors then show up late.

---

## 7. The lifecycle step by step

### Step 1: application start, IoC container starts

- Spring Boot creates the IoC container (`ApplicationContext`).
- It reads the configuration classes and runs the component scan, to learn **which** beans have to be created.

```text
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.19]
main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext  <-- the IoC container
main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 419 ms
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.771 seconds (process running for 0.946)
```

### Step 2: construct the bean

Spring calls the constructor. For singletons this happens during startup.

```java
@Component
public class User {

    public User() {
        System.out.println("initializing user");
    }
}
```

```text
main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
initializing user                                                                  <-- the bean object is created
main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 412 ms
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.756 seconds (process running for 0.927)
```

### Step 3: inject the dependencies

- Spring looks for `@Autowired` on fields, setters and constructors.
- It searches the container for a bean of the matching type (and creates it, if needed), then injects it.
- There are 3 kinds: **constructor**, **setter** and **field** injection.

![Field vs constructor injection](svgs/08-field-vs-constructor-injection-order.svg)

> With **constructor injection**, steps 2 and 3 happen **together**: the dependency must exist *before* the object can be created. With field or setter injection, the object is created first and filled afterwards.

#### What if the dependency is `@Lazy`?

`User` is eager and depends on `Order`, which is marked `@Lazy`:

```java
@Component
public class User {

    @Autowired
    Order order;

    public User() {
        System.out.println("initializing user");
    }
}

@Lazy
@Component
public class Order {

    public Order() {
        System.out.println("Lazy: initializing Order");
    }
}
```

```text
main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
initializing user                                                                  <-- 1. User constructor
Lazy: initializing Order                                                           <-- 2. Order, because User needs it
main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 416 ms
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.76 seconds (process running for 0.929)
```

![Lazy dependency of an eager bean](svgs/07-lazy-dependency-of-eager-bean.svg)

**Key takeaway:** although `Order` is `@Lazy`, it is **created at startup**, because the eager `User` needs it.

To really delay it, put `@Lazy` at the **injection point** as well. Spring then injects a proxy, and creates the real `Order` on the first method call:

```java
@Autowired
@Lazy
Order order;
```

### Step 4: `@PostConstruct`

- Runs **after construction and after all dependencies have been injected**, before anybody uses the bean.
- Use it for initialization: load a cache, check the configuration, open a connection.

```java
@Component
public class User {

    @Autowired
    Order order;

    @PostConstruct
    public void initialize() {
        System.out.println("Bean has been constructed and dependencies have been injected");
    }

    public User() {
        System.out.println("initializing user");
    }
}
```

```text
main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
initializing user                                                                  <-- 1. constructor
Lazy: initializing Order                                                           <-- 2. dependency created and injected
Bean has been constructed and dependencies have been injected                      <-- 3. @PostConstruct
main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 417 ms
```

> **Why not simply use the constructor?** With field injection, `order` is still **`null`** inside the constructor. In `@PostConstruct` it's available.
>
> **Import:** in Spring Boot 3 it is `jakarta.annotation.PostConstruct` (in Boot 2: `javax.annotation`). The method takes no parameters.

**A realistic example:**

```java
@Service
public class CountryService {
    private final CountryRepository repository;
    private Map<String, Country> byCode;

    public CountryService(CountryRepository repository) { this.repository = repository; }

    @PostConstruct
    void loadCache() {
        byCode = repository.findAll().stream().collect(Collectors.toMap(Country::getCode, c -> c));
    }
}
```

#### The trap: `@Transactional` doesn't work in `@PostConstruct`

![PostConstruct and Transactional trap](svgs/11-postconstruct-transactional-trap.svg)

```java
@EventListener(ApplicationReadyEvent.class)   // runs when the application is completely ready
@Transactional
public void importData() { ... }
```

### Step 5: use the bean

The bean is complete and ready. It lives in the `ApplicationContext` and does its work: business logic, requests, calls to other services.

### Step 6: `@PreDestroy`

- Runs **right before the bean is destroyed**, when the `ApplicationContext` is closing.
- Use it to release resources: close files, stop background threads, close connections.

![PreDestroy on shutdown](svgs/09-predestroy-on-shutdown.svg)

To see it, we close the context ourselves:

```java
@SpringBootApplication
public class SpringbootApplication {

    public static void main(String[] args) {
        ConfigurableApplicationContext context = SpringApplication.run(SpringbootApplication.class, args);
        // closing the context triggers the @PreDestroy methods
        context.close();
    }
}
```

```java
@Component
public class User {

    @PostConstruct
    public void initialize() {
        System.out.println("Post Construct initiated");
    }

    @PreDestroy
    public void preDestroy() {
        System.out.println("Bean is about to destory, in PreDestoryMethod");
    }

    public User() {
        System.out.println("initializing user");
    }
}
```

```text
initializing user                                                                  <-- 1. constructor
Post Construct initiated                                                           <-- 2. @PostConstruct
main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 0.764 seconds
Bean is about to destory, in PreDestoryMethod                                      <-- 3. @PreDestroy, on context.close()
main] org.apache.tomcat.util.net.Acceptor      : The acceptor thread [http-nio-8080-Acceptor] did not stop cleanly
```

- **Before** destroying a bean, Spring calls its `@PreDestroy` method.
- After that the container lets go of the bean, and it can be garbage collected.
- In a real application you don't call `context.close()`. Spring Boot registers a **shutdown hook** that does it on a normal stop (Ctrl+C, `SIGTERM` from Docker or Kubernetes).

> **`@PreDestroy` is NOT called:**
> - for **prototype** beans: Spring doesn't track them after creation;
> - when the process is killed hard (`kill -9`, power loss). So never rely on it for important data.

---

## 8. The lifecycle in detail

The 6 steps are enough for daily work. Interviewers sometimes ask for the full list:

![Detailed lifecycle](svgs/10-detailed-lifecycle-with-callbacks.svg)

A **`BeanPostProcessor`** can step in before and after the initialization of **every** bean. Spring uses this itself: `@Autowired`, `@PostConstruct` and the proxies for `@Transactional` are all implemented with post-processors.

| You want to run code | Recommended | Alternatives |
|---|---|---|
| after creation | `@PostConstruct` | `InitializingBean.afterPropertiesSet()`, `@Bean(initMethod = "...")` |
| before destruction | `@PreDestroy` | `DisposableBean.destroy()`, `@Bean(destroyMethod = "...")` |

`initMethod` and `destroyMethod` are useful for library classes, where you can't add annotations:

```java
@Bean(initMethod = "start", destroyMethod = "stop")
public MessageClient messageClient() { return new MessageClient("host:1234"); }
```

> For `@Bean` methods, Spring calls a public `close()` or `shutdown()` method automatically at the end, even if you don't set `destroyMethod`.

---

## 9. Summary of the annotations

| Annotation | On | Phase | What it does |
|---|---|---|---|
| **`@Component`** | class | discovery & creation | the class is found by the scan, and Spring creates the bean |
| **`@Bean`** | method | creation | the returned object becomes a bean |
| **`@Configuration`** | class | configuration | holds `@Bean` methods (contains `@Component`) |
| **`@ComponentScan`** | class | discovery | scans packages for `@Component` and its relatives |
| **`@Lazy`** | class / method / injection point | timing | delays the creation until the bean is needed |
| **`@Autowired`** | constructor / setter / field | injection | injects a matching bean |
| **`@Qualifier` / `@Primary`** | injection point / bean | injection | chooses between several beans of one type |
| **`@PostConstruct`** | method | initialization | runs after construction and injection |
| **`@PreDestroy`** | method | destruction | runs before the bean is destroyed |

## Key points

- Bean = an object managed by the IoC container (`ApplicationContext`).
- The order is: **constructor → injection → `@PostConstruct` → use → `@PreDestroy` → destroyed**.
- `@Component` for your own classes. `@Bean` for library classes, special values, or several beans of one type.
- A single constructor is used automatically, and its parameters must be beans. Spring can't guess a `String`.
- Two beans of one type need `@Qualifier` or `@Primary`.
- The component scan starts at the main class's package and goes down.
- Singletons are eager. A `@Lazy` bean is still created at startup if an eager bean needs it.
- With field injection, dependencies are `null` in the constructor. Use `@PostConstruct`, or better: constructor injection.
- The proxy is created **after** `@PostConstruct`, so `@Transactional` has no effect there.
- `@PreDestroy` isn't called for prototype beans or after `kill -9`.

## Interview questions

1. **What is a Spring bean?**
   An object whose creation, wiring and destruction are managed by the Spring IoC container.
2. **Explain the bean lifecycle.**
   Container starts → constructor → dependency injection → `@PostConstruct` → bean in use → `@PreDestroy` → destroyed.
3. **`@Component` vs `@Bean`?**
   `@Component` is on a class and detected by scanning. `@Bean` is on a method whose return value becomes the bean. `@Bean` also works for classes you can't change.
4. **Difference between `@Component`, `@Service`, `@Repository` and `@Controller`?**
   All are components. The others show the layer, and some add behaviour: `@Repository` translates database exceptions, `@Controller` handles web requests.
5. **Why use `@PostConstruct` instead of the constructor?**
   With field or setter injection, the dependencies aren't there yet in the constructor. In `@PostConstruct` everything has been injected.
6. **Does `@Component` need a default constructor?**
   No. If there's only one constructor, Spring uses it and injects beans as parameters. It fails only if a parameter isn't a bean, such as a plain `String`.
7. **What happens if there are two beans of the same type?**
   `NoUniqueBeanDefinitionException`, unless you use `@Qualifier`, `@Primary`, or a field name that matches a bean name.
8. **Eager vs lazy initialization?**
   Eager: created at startup (the default for singletons), and errors show early. Lazy: created on first use, for a faster startup, but errors show late.
9. **A `@Lazy` bean is injected into a normal singleton. When is it created?**
   At startup, because the singleton needs it. Only with `@Lazy` at the injection point is it delayed, through a proxy.
10. **When is `@PreDestroy` called, and when not?**
    When the context is closed normally. Not for prototype beans, and not if the process is killed.
11. **What is a BeanPostProcessor?**
    A hook that can change or wrap every bean before and after initialization. Spring uses it for `@Autowired`, `@PostConstruct` and AOP proxies.
12. **Why doesn't `@Transactional` work in a `@PostConstruct` method?**
    The method is called on the real object before the transactional proxy exists. Use `ApplicationReadyEvent` instead.
13. **A class has `@Service`, but Spring says "bean not found". Why?**
    It's probably outside the scanned packages. Move it below the main class's package or set `@ComponentScan(basePackages = ...)`.
14. **In which order do `@PostConstruct`, `afterPropertiesSet()` and `initMethod` run?**
    Exactly in this order.
