# Aspect Oriented Programming (AOP)

## 1. What is AOP?

- **AOP** stands for **Aspect Oriented Programming**.
- It is a programming paradigm that helps separate **cross-cutting concerns** from the core business logic.
- **Cross-cutting concerns** are parts of an application that span multiple modules and layers, such as:
  - 📝 **Logging**
  - 🔒 **Security / Authentication**
  - 💾 **Transaction management** (`@Transactional`)
  - ⏱️ **Performance monitoring / metrics**
  - ⚠️ **Exception handling**
  - ⚡ **Caching**
  - 🛡️ **Auditing**
- **Benefits:** better modularity and maintainability, a cleaner architecture, and no repetitive boilerplate code.

The `@Aspect` class is **where we put our boilerplate code**. Spring then applies it wherever the pointcut matches.

![Cross-cutting concerns](svgs/01-cross-cutting-concerns.svg)

---

## 2. AOP core terminology

| Term | Definition | Key annotation / example |
|---|---|---|
| **Aspect** | A modular class that holds the cross-cutting advice and pointcuts | `@Aspect` |
| **Join Point** | A point in program execution where an aspect can be plugged in. In Spring AOP this is always a **method execution**, i.e. the point where the actual method invocation happens | `JoinPoint`, `ProceedingJoinPoint` |
| **Advice** | The action taken `@Before`, `@After` or `@Around` the method execution. The annotation plus the method together are called the advice | `@Before`, `@After`, `@Around`, etc. |
| **Pointcut** | An expression that tells **where** an advice should be applied | `@Pointcut("execution(* com.service.*.*(..))")` |
| **Weaving** | Linking aspects with target beans to create advised proxy objects (done at **runtime** in Spring AOP) | proxy creation |
| **Target object** | The original business bean being advised | e.g. `UserServiceImpl` |
| **AOP proxy** | The wrapper object Spring creates, which runs the advice and then the target | JDK dynamic proxy or CGLIB proxy |
| **Introduction** | Adding extra interfaces/methods to an advised class | `@DeclareParents` |

### Some important AOP concepts: an example

```java
@Component
@Aspect
public class LoggingAspect {

    @Before("execution(public String com.conceptandcoding.learningspringboot.Employee.fetchEmployee())")
    public void beforeMethod(){
        System.out.println("inside beforeMethod Aspect");
    }
}
```

- The string inside `@Before(...)` is a **pointcut**. It tells where to run the advice.
- **`@Before` and the method together are called the Advice.**
- Inside `execution(...)`:
  - the **access modifier** (`public`) is optional and can be omitted;
  - the **return type** (`String`) cannot be omitted, but you can write `*` for "any".

![Aspect, pointcut, advice anatomy](svgs/02-aspect-pointcut-advice-anatomy.svg)

---

## 3. Enabling AOP in Spring Boot

Add the dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

> **Correction:** `spring-boot-starter-web` does **not** include this starter, so add it explicitly. (It brings `aspectjweaver`, which `@Aspect` needs.) In **Spring Boot 4** the starter was renamed to `spring-boot-starter-aspectj`.

`@EnableAspectJAutoProxy` is **optional in Spring Boot**. `AopAutoConfiguration` turns it on automatically once the starter is on the classpath. You need it only in plain Spring (non-Boot) apps:

```java
@SpringBootApplication
// @EnableAspectJAutoProxy   ← not needed in Spring Boot; required in plain Spring
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 4. Pointcut

**Pointcut:** an expression that tells **where an ADVICE should be applied**.

### Types of pointcut

![Pointcut designators](svgs/04-pointcut-designators.svg)

### 4.1 `execution`: matches a particular method in a particular class

```java
@Before("execution(public String com.conceptandcoding.learningspringboot.Employee.fetchEmployee())")
```

There are **2 wildcards**:

**(`*`) wildcard: matches any single item**

Matches any return type:

```java
@Before("execution(* com.conceptandcoding.learningspringboot.Employee.fetchEmployee())")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

Matches any method with a single `String` parameter:

```java
@Before("execution(* com.conceptandcoding.learningspringboot.Employee.*(String))")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

Matches the `fetchEmployee` method that takes any single parameter, with return type `String`:

```java
@Before("execution(String com.conceptandcoding.learningspringboot.Employee.fetchEmployee(*))")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

**(`..`) wildcard: matches 0 or more items**

Matches the `fetchEmployee` method with 0 or more parameters:

```java
@Before("execution(String com.conceptandcoding.learningspringboot.Employee.fetchEmployee(..))")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

Matches the `fetchEmployee` method in classes of the `com.conceptandcoding` package and its subpackages:

```java
@Before("execution(String com.conceptandcoding..fetchEmployee())")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

Matches any method in classes of the `com.conceptandcoding` package and its subpackages (all methods of the packages and subpackages of conceptandcoding):

```java
@Before("execution(String com.conceptandcoding..*())")
public void beforeMethod(){
    System.out.println("inside beforeMethod Aspect");
}
```

> This one still matches only methods that **return `String`** and take **no parameters**. The usual "everything in the package" form is `execution(* com.conceptandcoding..*.*(..))`.

![execution expression and wildcards](svgs/03-execution-expression-wildcards.svg)

More `execution` examples:

| Pointcut expression | Matches |
|---|---|
| `execution(* com.example.service.*.*(..))` | all methods of all classes directly inside `com.example.service` |
| `execution(public * *(..))` | every `public` method |
| `execution(* *..*Repository.*(..))` | all methods of any class whose name ends with `Repository` |
| `execution(* get*(..))` | any method whose name starts with `get` |
| `execution(* com.example.service.*.*(String, ..))` | methods whose first parameter is a `String` |

### 4.2 `within`: matches all methods within a class or package

No return type here: you give just a class path or a package path.

```java
// runs for each method in the class Employee
@Before("within(com.conceptandcoding.learningspringboot.Employee)")

// runs for each method in this package and its subpackages
@Before("within(com.conceptandcoding.learningspringboot..*)")
```

### 4.3 `@within`: matches any method in a class that has this annotation

Here we match an **annotation on a class!!** Like `within`, there is no return type.

```java
@RestController
@RequestMapping(value = "/api/")
public class Employee {

    @Autowired
    EmployeeUtil employeeUtil;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        employeeUtil.employeeHelperMethod();
        return "item fetched";
    }
}
```

```java
@Aspect                       // this needs to be there
@Component
public class LoggingAspect {

    @Before("@within(org.springframework.stereotype.Service)")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

```java
@Service
public class EmployeeUtil {

    public void employeeHelperMethod() {
        System.out.println("employee helper method called");
    }
}
```

Output:

```
2024-06-22T11:54:02.459+05:30  INFO 66918 --- [           main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 1.646 s
2024-06-22T11:54:04.070+05:30  INFO 66918 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2024-06-22T11:54:04.070+05:30  INFO 66918 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2024-06-22T11:54:04.070+05:30  INFO 66918 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 0 ms
inside beforeMethod aspect
employee helper method called
```

> The **`@`** in front means we need to give an **annotation**.

### 4.4 `@annotation`: matches any method that is annotated with the given annotation

`@within` looked for a **class** with the annotation. `@annotation` looks at the annotation on a **method**.

```java
@RestController
@RequestMapping(value = "/api/")
public class Employee {

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        return "item fetched";
    }
}
```

```java
@Component
@Aspect
public class LoggingAspect {

    @Before("@annotation(org.springframework.web.bind.annotation.GetMapping)")
    public void beforeMethod(){
        System.out.println("inside beforeMethod Aspect");
    }
}
```

This is the most common way to build **custom annotations** like `@LogExecutionTime`. See [019 custom interceptor](../019%20custom%20interceptor/0000notes.md).

### 4.5 `args`: matches any method with particular arguments (parameters)

```java
@Before("args(String,int)")
```

```java
@RestController
@RequestMapping(value = "/api/")
public class Employee {

    @Autowired
    EmployeeUtil employeeUtil;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        employeeUtil.employeeHelperMethod("xyz", 123);
        return "item fetched";
    }
}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Before("args(String, int)")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

```java
@Service
public class EmployeeUtil {

    public void employeeHelperMethod(String str, int val) {
        System.out.println("employee helper method called");
    }
}
```

Output (after the Hibernate/Tomcat startup logs: `HHH000204: Processing PersistenceUnitInfo`, `HHH000412: Hibernate ORM core`, `Tomcat started on port 8080`, `Started SpringbootApplication` …):

```
2024-06-22T11:13:30.409+05:30  INFO 64094 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet : Completed initialization in 1 ms
inside beforeMethod aspect
employee helper method called
```

If we need an object instead of a primitive type, we give the **full class path** (needed for any non-primitive type):

```java
@Before("args(com.conceptandcoding.learningspringboot.Employee)")
```

> ⚠ `args(...)` on its own is checked against **every bean** in the app, including Spring's internal ones. Narrow it down: `@Before("within(com.conceptandcoding..*) && args(String, int)")`.
>
> You can also **bind** the values: `@Before("execution(* *..EmployeeUtil.*(..)) && args(name, id)") public void log(String name, int id) {...}`

### 4.6 `@args`: matches any method whose parameter's class is annotated with a particular annotation

```java
@Before("@args(org.springframework.stereotype.Service)")
```

```java
@Service
public class EmployeeUtil {

    public void employeeHelperMethod(EmployeeDAO employeeDAO) {
        System.out.println("employee helper method called");
    }
}
```

```java
@Service
public class EmployeeDAO {

}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Before("@args(org.springframework.stereotype.Service)")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

`EmployeeDAO` (the parameter's class) is annotated with `@Service`, so the advice runs.

> **Remember:** `@` means "give the path of an **annotation**"!!

### 4.7 `target`: matches any method on a particular instance of a class

Give the full class path:

```java
@RestController
@RequestMapping(value = "/api/")
public class Employee {

    @Autowired
    EmployeeUtil employeeUtil;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        employeeUtil.employeeHelperMethod();
        return "item fetched";
    }
}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Before("target(com.conceptandcoding.learningspringboot.EmployeeUtil)")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

```java
@Component
public class EmployeeUtil {

    public void employeeHelperMethod() {
        System.out.println("employee helper method called");
    }
}
```

`target` **can also take an interface**. Then **any child class** (implementation) matches:

```java
@Before("target(com.conceptandcoding.learningspringboot.IEmployee)")
```

```java
@RestController
@RequestMapping(value = "/api/")
public class EmployeeController {

    @Autowired
    @Qualifier("tempEmployee")      // telling which implementation to use
    IEmployee employeeObj;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        employeeObj.fetchEmployeeMethod();
        return "item fetched";
    }
}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Before("target(com.conceptandcoding.learningspringboot.IEmployee)")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

```java
public interface IEmployee {

    public void fetchEmployeeMethod();
}

@Component
@Qualifier("tempEmployee")
public class TempEmployee implements IEmployee {
    @Override
    public void fetchEmployeeMethod() {
        System.out.println("in temp Employee fetch method");
    }
}

@Component
@Qualifier("permaEmployee")
public class PermanentEmployee implements IEmployee {
    @Override
    public void fetchEmployeeMethod() {
        System.out.println("inside permanent fetch employee method");
    }
}
```

Output:

```
2024-06-22T12:12:42.485+05:30  INFO 67695 --- [           main] c.c.l.SpringbootApplication              : Started SpringbootApplication
2024-06-22T12:12:48.193+05:30  INFO 67695 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
inside beforeMethod aspect
in temp Employee fetch method
```

> **`within` vs `target`:** `within` matches by the class where the code is **declared** (a fixed, compile-time check). `target` matches the **runtime object** (`instanceof`), so interfaces and subclasses match too.

### 4.8 Combining two pointcuts with `&&` (boolean and) and `||` (boolean or)

```java
@RestController
@RequestMapping(value = "/api/")
public class EmployeeController {

    @Autowired
    EmployeeUtil employeeUtil;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        return "item fetched";
    }
}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.conceptandcoding.learningspringboot.EmployeeController.*())"
            + "&& @within(org.springframework.web.bind.annotation.RestController)")
    public void beforeAndMethod() {
        System.out.println("inside beforeAndMethod aspect");
    }

    @Before("execution(* com.conceptandcoding.learningspringboot.EmployeeController.*())"
            + "|| @within(org.springframework.stereotype.Component)")
    public void beforeOrMethod() {
        System.out.println("inside beforeOrMethod aspect");
    }
}
```

Output:

```
2024-06-22T13:02:39.698+05:30  INFO 70500 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2024-06-22T13:02:39.698+05:30  INFO 70500 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2024-06-22T13:02:39.699+05:30  INFO 70500 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
inside beforeAndMethod aspect
inside beforeOrMethod aspect
```

`!` (not) also works, for example `"serviceLayer() && !execution(* *.get*(..))"`.

### 4.9 Named pointcuts

Named pointcuts are just used to **give names to pointcut expressions!!** Then you reference the name, which makes the expression reusable:

```java
@Aspect
@Component
public class LoggingAspect {

    @Pointcut("execution(* com.conceptandcoding.learningspringboot.EmployeeController.*())")
    public void customPointcutName() {
        //always stays empty
    }

    @Before("customPointcutName()")
    public void beforeMethod() {
        System.out.println("inside beforeMethod aspect");
    }
}
```

`localhost:8080/api/fetchEmployee` → `item fetched`

```
2024-06-22T13:07:37.055+05:30  WARN 70647 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. ...
2024-06-22T13:07:37.254+05:30  INFO 70647 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path ''
2024-06-22T13:07:37.260+05:30  INFO 70647 --- [           main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 1.526 seconds
2024-06-22T13:07:41.085+05:30  INFO 70647 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 0 ms
inside beforeMethod aspect
```

Reusing a pointcut from **another class** (use its fully-qualified name):

```java
@Aspect
@Component
public class CommonPointcuts {
    @Pointcut("execution(* com.example.service.*.*(..))")
    public void serviceLayer() {}
}

@Aspect
@Component
public class SecurityAspect {
    @Before("com.example.aspect.CommonPointcuts.serviceLayer()")
    public void checkSecurity() {
        System.out.println("[Security Check] Validating permissions...");
    }
}
```

![Combining and named pointcuts](svgs/05-combining-and-named-pointcuts.svg)

---

## 5. Advice

**Advice:** an action taken **`@Before`**, **`@After`** or **`@Around`** the method execution.

```java
@Component
@Aspect
public class LoggingAspect {

    @Before("execution(public String com.conceptandcoding.learningspringboot.Employee.fetchEmployee())")
    public void beforeMethod(){                       // ← this @Before + method = Advice
        System.out.println("inside beforeMethod Aspect");
    }
}
```

`@Before` and `@After` are simple, and we have already seen them.

### `@Around`

As the name says, it **surrounds** the method execution (both before and after). **`@Around` = `@Before` + `@After`.**

```java
@RestController
@RequestMapping(value = "/api/")
public class EmployeeController {

    @Autowired
    EmployeeUtil employeeUtil;

    @GetMapping (path = "/fetchEmployee")
    public String fetchEmployee(){
        employeeUtil.employeeHelperMethod();   // needed for the EmployeeUtil pointcut to fire
        return "item fetched";
    }
}
```

```java
@Aspect
@Component
public class LoggingAspect {

    @Around("execution(* com.conceptandcoding.learningspringboot.EmployeeUtil.*())")
    public void aroundMethod(ProceedingJoinPoint joinPoint) throws Throwable {
        System.out.println("inside before Method aspect");   // runs BEFORE the method
        joinPoint.proceed();                                 // runs the actual method
        System.out.println("inside after Method aspect");    // runs AFTER the method
    }
}
```

```java
@Component
public class EmployeeUtil {

    public void employeeHelperMethod() {
        System.out.println("employee helper method called");
    }
}
```

`localhost:8080/api/fetchEmployee` → `item fetched`

```
2024-06-22T16:25:41.032+05:30  INFO 79523 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet : Completed initialization in 1 ms
inside before Method aspect
fetching employee details
inside after Method aspect
```

- The code **before** `proceed()` runs before the method, and the code **after** it runs after the method.
- The **join point needs to be passed in as a parameter** (`ProceedingJoinPoint`).
- (The middle line in the original screenshot is "fetching employee details", which means the helper method printed that text when the screenshot was taken. With the code above, it prints "employee helper method called".)

> ⚠ Declare `@Around` as returning **`Object`** and `return joinPoint.proceed();`. A `void` around advice makes every advised method return `null`. This only worked here because `employeeHelperMethod()` is `void`.

### All advice types

| Annotation | When it runs | Signature | Typical use |
|---|---|---|---|
| `@Before` | before the method | `void x(JoinPoint jp)` | security checks, logging entry |
| `@After` | after the method, success **or** exception (like `finally`) | `void x(JoinPoint jp)` | cleanup, audit |
| `@AfterReturning` | only after **successful** completion | `void x(JoinPoint jp, Object result)` | log the return value |
| `@AfterThrowing` | only if the method **throws** | `void x(JoinPoint jp, Exception ex)` | error logging, alerts |
| `@Around` | **surrounds** the method; you decide whether to call `proceed()` | `Object x(ProceedingJoinPoint pjp) throws Throwable` | timing, transactions, caching, retry |

![Advice lifecycle](svgs/06-advice-types-lifecycle.svg)

### Complete aspect example (all 5 advices)

```java
@Aspect
@Component
public class LoggingAspect {

    // 1. Before advice
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        System.out.println("[BEFORE] Method: " + joinPoint.getSignature().getName());
    }

    // 2. After returning advice
    @AfterReturning(
        pointcut = "execution(* com.example.service.*.*(..))",
        returning = "result"
    )
    public void logAfterReturning(JoinPoint joinPoint, Object result) {
        System.out.println("[AFTER RETURNING] Method: " + joinPoint.getSignature().getName() + " -> Result: " + result);
    }

    // 3. After throwing advice
    @AfterThrowing(
        pointcut = "execution(* com.example.service.*.*(..))",
        throwing = "ex"
    )
    public void logAfterThrowing(JoinPoint joinPoint, Exception ex) {
        System.out.println("[AFTER THROWING] Method: " + joinPoint.getSignature().getName() + " -> Exception: " + ex.getMessage());
    }

    // 4. After (finally) advice
    @After("execution(* com.example.service.*.*(..))")
    public void logAfter(JoinPoint joinPoint) {
        System.out.println("[AFTER (FINALLY)] Method: " + joinPoint.getSignature().getName());
    }

    // 5. Around advice (performance monitoring)
    @Around("execution(* com.example.service.*.*(..))")
    public Object logAround(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("[AROUND - BEFORE] " + pjp.getSignature().getName());
        long start = System.currentTimeMillis();

        Object result = pjp.proceed(); // 🌟 proceeds to the actual target method

        long end = System.currentTimeMillis();
        System.out.println("[AROUND - AFTER] Time taken: " + (end - start) + " ms");
        return result;
    }
}
```

Output for a successful call to `OrderService.placeOrder()` (Spring 5.2.7+ ordering within one aspect):

```
[AROUND - BEFORE] placeOrder
[BEFORE] Method: placeOrder
... method body runs ...
[AFTER RETURNING] Method: placeOrder -> Result: ORD-1
[AFTER (FINALLY)] Method: placeOrder
[AROUND - AFTER] Time taken: 12 ms
```

### Useful `JoinPoint` methods

```java
joinPoint.getSignature().getName();          // "placeOrder"
joinPoint.getSignature().toShortString();    // "OrderService.placeOrder(..)"
joinPoint.getArgs();                         // Object[] of the arguments
joinPoint.getTarget();                       // the real bean
joinPoint.getThis();                         // the proxy
((MethodSignature) joinPoint.getSignature()).getMethod();   // java.lang.reflect.Method
```

### More examples

**Retry with `@Around`:**

```java
@Around("@annotation(retry)")
public Object retry(ProceedingJoinPoint pjp, Retry retry) throws Throwable {
    for (int attempt = 1; ; attempt++) {
        try {
            return pjp.proceed();
        } catch (Exception e) {
            if (attempt >= retry.times()) throw e;
            System.out.println("retry " + attempt + " for " + pjp.getSignature().getName());
        }
    }
}
// usage:  @Retry(times = 3) public Payment charge(...) { ... }
```

**Simple cache with `@Around`** (skip the method if the value is already cached):

```java
private final Map<Object, Object> cache = new ConcurrentHashMap<>();

@Around("execution(* com.example.service.ProductService.findById(..)) && args(id)")
public Object cache(ProceedingJoinPoint pjp, Long id) throws Throwable {
    if (cache.containsKey(id)) return cache.get(id);   // proceed() NOT called → method skipped
    Object result = pjp.proceed();
    cache.put(id, result);
    return result;
}
```

---

## 6. By now, we should all have a few questions

1. **How does this interception work?**
2. **What if we have 1000s of pointcuts: whenever I invoke a method, does matching happen against all 1000s of them?**

Let's understand the AOP flow to answer these doubts.

### 6.1 When application startup happens (how AOP works internally)

1. Look for `@Aspect` annotated classes.
2. Parse the pointcut expressions. This is done by the **`PointcutParser.java`** class.
3. Store them in an efficient data structure or cache after parsing.
4. Look for `@Component`, `@Service`, `@Controller`, etc. annotated classes.
5. For each class, check whether it's eligible for interception based on the pointcut expressions. This is done by the **`AbstractAutoProxyCreator.java`** class.
6. If yes, create a **proxy** using a JDK dynamic proxy or a CGLIB proxy. The proxy class has code that executes the advice before the method, then the method executes, and then any after advice runs.

**So the proxy class executes all the advice!!**

The proxy is a class made for the class where interception needs to be done, and all the methods of that class are overridden in it.

![AOP startup and proxy creation](svgs/07-aop-startup-proxy-creation.svg)

**Answer to Q2:** no. The matching is done **once at startup, per bean**: a bean with no matching pointcut gets no proxy at all. For proxied beans, the advice chain per method is computed on the first call and **cached**. So a method call does not re-scan 1000s of pointcuts.

**Parse the expression** (decompiled `PointcutParser.class`, Java 8 bytecode):

```java
public PointcutExpression parsePointcutExpression(String expression, Class<?> inScope, PointcutParameter[] formalParameters) {
    PointcutExpressionImpl pcExpr = null;

    try {
        Pointcut pc = this.resolvePointcutExpression(expression, inScope, formalParameters);
        pc = this.concretizePointcutExpression(pc, inScope, formalParameters);
        this.validateAgainstSupportedPrimitives(pc, expression);
        pcExpr = new PointcutExpressionImpl(pc, expression, formalParameters, this.getWorld());
        return pcExpr;
    } catch (ParserException var6) {
        throw new IllegalArgumentException(this.buildUserMessageFromParserException(expression, var6));
    } catch (ReflectionWorld.ReflectionWorldException var7) {
        throw new IllegalArgumentException(var7.getMessage());
    }
}
```

**Create the proxy class (JDK dynamic proxy or CGLIB proxy) if required** (decompiled `AbstractAutoProxyCreator.class`, Java 17). In the debugger: `bean = EmployeeUtil@7593`, `beanName = "employeeUtil"`.

```java
protected Object wrapIfNecessary(Object bean, String beanName, Object cacheKey) {
    if (StringUtils.hasLength(beanName) && this.targetSourcedBeans.contains(beanName)) {
        return bean;
    } else if (Boolean.FALSE.equals(this.advisedBeans.get(cacheKey))) {
        return bean;
    } else if (!this.isInfrastructureClass(bean.getClass()) && !this.shouldSkip(bean.getClass(), beanName)) {
        Object[] specificInterceptors = this.getAdvicesAndAdvisorsForBean(bean.getClass(), beanName, (TargetSource)null);
        if (specificInterceptors != DO_NOT_PROXY) {
            this.advisedBeans.put(cacheKey, Boolean.TRUE);
            Object proxy = this.createProxy(bean.getClass(), beanName, specificInterceptors, new SingletonTargetSource(bean));
            this.proxyTypes.put(cacheKey, proxy.getClass());
            return proxy;                       // ← the proxy class is made here
        } else {
            this.advisedBeans.put(cacheKey, Boolean.FALSE);
            return bean;
        }
    } else {
        this.advisedBeans.put(cacheKey, Boolean.FALSE);
        return bean;
    }
}
```

### 6.2 JDK dynamic proxy vs CGLIB

- If the class is a child of some interface, a **JDK dynamic proxy** is used!!
- If it's not a child of any interface, **CGLIB** is used!! CGLIB has the ability to create a **subclass**!!

![JDK dynamic proxy vs CGLIB](svgs/08-jdk-dynamic-proxy-vs-cglib.svg)

> **Correction for Spring Boot:** the rule above is how **plain Spring** behaves. **Spring Boot 2.0+ uses CGLIB by default for everything** (`spring.aop.proxy-target-class=true`), even when the class implements an interface. That way, injecting by the concrete class never fails. Set `spring.aop.proxy-target-class=false` to get JDK proxies for interface-based beans.

### 6.3 Invoking the request, after "Application startup success"

Invoke a request that needs advice to run: `localhost:8080/api/fetchEmployee`. **Internally, the proxy class is invoked.**

4. The request actually calls the **proxy class**, so it invokes either the CGLIB proxy class or the JDK proxy class. That calls the **intercept method**:

```java
// CglibAopProxy.DynamicAdvisedInterceptor (simplified from the decompiled class)
public Object intercept(Object proxy, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
    ...
    Object target = targetSource.getTarget();
    // this has a list of advice (before, after or around) which need to be run for this method invocation
    List<Object> chain = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method, targetClass);
    Object retVal;
    if (chain.isEmpty()) {
        retVal = methodProxy.invoke(target, argsToUse);          // no advice → call the method directly
    } else {
        retVal = new CglibMethodInvocation(proxy, target, method, args, targetClass, chain, methodProxy).proceed();
    }
    ...
}
```

`proceed()` (in `ReflectiveMethodInvocation`) decides whether to invoke a specific advice or the actual method (the join point):

```java
public Object proceed() throws Throwable {
    // 5. if all advice has finished, then method execution happens
    if (this.currentInterceptorIndex == this.interceptorsAndDynamicMethodMatchers.size() - 1) {
        return invokeJoinpoint();                                  // calls the actual method
    }
    Object interceptorOrInterceptionAdvice =
            this.interceptorsAndDynamicMethodMatchers.get(++this.currentInterceptorIndex);
    if (interceptorOrInterceptionAdvice instanceof InterceptorAndDynamicMethodMatcher dm) {
        return dm.matcher().matches(this.method, targetClass, this.arguments)
                ? dm.interceptor().invoke(this) : proceed();
    }
    return ((MethodInterceptor) interceptorOrInterceptionAdvice).invoke(this);   // calls the particular Advice class
}
```

1. Let's say the **first in the chain is a Before advice** (`MethodBeforeAdviceInterceptor`):

```java
public Object invoke(MethodInvocation mi) throws Throwable {
    this.advice.before(mi.getMethod(), mi.getArguments(), mi.getThis());   // this will invoke the @Before advice
    return mi.proceed();                                                  // 2. back to proceed()
}
```

3. Let's say the **second is an After advice** (the counter `++` happens in `proceed()` above), `AspectJAfterAdvice`:

```java
public Object invoke(MethodInvocation mi) throws Throwable {
    Object var2;
    try {
        var2 = mi.proceed();      // 4. first proceed with the other calls: either Before advice or method execution
    } finally {
        this.invokeAdviceMethod(this.getJoinPointMatch(), (Object)null, (Throwable)null);   // 6. then call the After advice method
    }
    return var2;
}
```

**In the intercept method:**
1. A list of advices that need to be run for this method is made.
2. In that, `proceed()` goes to `ReflectiveMethodInvocation`. There the interceptors make the Before advice run first and the After advice run after the method call.

![AOP runtime interceptor chain](svgs/09-aop-runtime-interceptor-chain.svg)

---

## 7. Multiple aspects: `@Order`

When multiple aspects advise the same join point, use `@Order` to control the sequence.

> **Rule:** a **lower order number = higher priority**. It runs first before the method and last after the method.

```java
@Aspect
@Component
@Order(1) // 🥇 runs 1st (outermost)
public class SecurityAspect { ... }

@Aspect
@Component
@Order(2) // 🥈 runs 2nd
public class LoggingAspect { ... }
```

![Multiple aspects order](svgs/11-multiple-aspects-order.svg)

---

## 8. Important annotations in Spring AOP

| Annotation | Purpose |
|---|---|
| `@Aspect` | marks a class as an aspect |
| `@Component` | registers the aspect as a Spring bean (`@Aspect` alone is **not** picked up by component scanning) |
| `@EnableAspectJAutoProxy` | enables proxy creation for `@Aspect` classes (automatic in Spring Boot) |
| `@Before` | advice before method execution |
| `@After` | advice after method execution (finally) |
| `@AfterReturning` | advice after successful completion |
| `@AfterThrowing` | advice when the method throws an exception |
| `@Around` | surrounds the method execution (the most powerful advice) |
| `@Pointcut` | declares a reusable, named pointcut |
| `@DeclareParents` | introduction: adds new interfaces to target beans |
| `@Order` | precedence between multiple aspects |

---

## 9. Limitations of Spring AOP

- Only **method execution join points** are supported.
- **Cannot intercept:**
  - ❌ constructor calls
  - ❌ field access
  - ❌ static methods
  - ❌ `final` methods or `final` classes (CGLIB can't override or subclass them)
  - ❌ `private` methods
- **Self-invocation:** calling `this.methodB()` from inside `methodA()` of the same bean **bypasses the proxy**, so no advice runs. This is the same reason `@Transactional` / `@Cacheable` / `@PreAuthorize` sometimes "don't work".

![Spring AOP limitations](svgs/10-spring-aop-limitations.svg)

### Can Spring AOP intercept `private` methods?

**Short answer: NO.** Standard Spring AOP **cannot** intercept `private` methods.

**Why?** Spring AOP is **proxy-based** (it doesn't modify bytecode). It creates a proxy object around your bean at runtime:

1. **CGLIB proxy (subclassing):**
   - Spring creates a runtime subclass, e.g. `class MyService$$SpringCGLIB$$0 extends MyService`.
   - In Java, a subclass **cannot override**, or even see, a `private` method of its parent. So the proxy has no way to intercept it.

   ```java
   // What Spring CGLIB generates under the hood:
   public class MyService$$SpringCGLIB$$0 extends MyService {

       @Override
       public void publicMethod() {
           // intercepts and adds advice ✅
           super.publicMethod();
       }

       // ❌ CANNOT override private methods due to Java visibility rules!
   }
   ```

2. **JDK dynamic proxy (interface implementation):**
   - JDK dynamic proxies implement interfaces, and only **interface methods** can be intercepted. `private` methods can never be part of that contract.

3. **Spring AOP join points:**
   - With CGLIB, `public` and `protected` methods (and package-visible ones, if necessary) can be intercepted. With JDK proxies, only interface (public) methods. **Never `private`.**

### Spring AOP vs full AspectJ

| Feature | Spring AOP (default in Spring Boot) | Full AspectJ (CTW / LTW) |
|---|:---:|:---:|
| **Mechanism** | runtime proxy (CGLIB / JDK dynamic) | bytecode weaving (`.class` file modified) |
| **Intercept `private` methods?** | ❌ **NO** | ✅ **YES** |
| **Intercept `final` methods/classes?** | ❌ **NO** | ✅ **YES** |
| **Intercept self-invocation (`this.method()`)?** | ❌ **NO** | ✅ **YES** |
| **Constructors / field access?** | ❌ **NO** | ✅ **YES** |
| **Extra compiler / JVM agent needed?** | ❌ no (built in) | ✅ yes (`ajc` compiler or `-javaagent`) |

> **Interview line:** *"Spring AOP cannot intercept private methods because it uses runtime proxies (CGLIB / JDK). In Java, a proxy subclass cannot override private methods. Only full AspectJ with bytecode weaving can intercept them."*

---

## 10. Complete execution flow (summary)

1. **Client** calls a method on the Spring bean, which is really the **proxy**.
2. The **proxy** gets the cached advice chain for that method (matching was done at startup).
3. `@Around` (before part) → `@Before` runs.
4. The **target method** executes.
5. On success → `@AfterReturning`. On exception → `@AfterThrowing`.
6. `@After` (finally) runs → `@Around` (after part).
7. Control returns to the caller.

## Key points

- AOP moves cross-cutting concerns (logging, security, transactions, caching, metrics) out of business code into `@Aspect` classes.
- **Aspect** = the class. **Pointcut** = WHERE. **Advice** = WHAT and WHEN. **Join point** = the method execution.
- Pointcut types:
  - `execution` (method signature);
  - `within` (class/package);
  - `@within` (annotation on the class);
  - `@annotation` (annotation on the method);
  - `args` / `@args` (argument types / argument's class annotation);
  - `target` (runtime instance, interfaces OK).
  - A leading **`@` means an annotation**.
- Wildcards: `*` = exactly one item, `..` = zero or more (packages or parameters).
- Combine pointcuts with `&&`, `||`, `!`. Name them with `@Pointcut`.
- `@Around` must call `proceed()` and should return its result.
- Proxies are created at **startup** by `AbstractAutoProxyCreator` (a BeanPostProcessor). At call time, the proxy runs a chain of `MethodInterceptor`s via `ReflectiveMethodInvocation.proceed()`.
- Spring Boot defaults to **CGLIB** proxies. Plain Spring uses JDK proxies for interface-based beans.
- There is no interception of private/final/static methods, constructors, or self-invocation. Use AspectJ weaving if you need that.

## Interview questions

1. **What is AOP, and what problem does it solve?**
   It separates cross-cutting concerns from business logic, which avoids duplicated code (scattering) and mixed responsibilities (tangling).
2. **Explain Aspect, Advice, Pointcut, Join point, Target, Proxy, and Weaving.**
   See section 2.
3. **What advice types exist? In what order do they run?**
   `@Around` (before) → `@Before` → method → `@AfterReturning` / `@AfterThrowing` → `@After` → `@Around` (after).
4. **Difference between `@After`, `@AfterReturning`, and `@AfterThrowing`?**
   `@After` always runs (finally). `@AfterReturning` runs only on success and can bind the result. `@AfterThrowing` runs only on an exception and can bind it; the exception still propagates.
5. **What happens if an `@Around` advice doesn't call `proceed()`?**
   The target method never runs. The advice's return value is what the caller gets (useful for caching or blocking).
6. **`execution` vs `within` vs `@within` vs `@annotation`?**
   They match a method signature, a declaring class/package, a class annotation, and a method annotation, respectively.
7. **`within` vs `target`?**
   `within` checks the static declaring type. `target` checks the runtime instance type, so subclasses and interface implementations match.
8. **What do `*` and `..` mean in a pointcut?**
   `*` = any single element (return type, name, one parameter, one package level). `..` = zero or more (parameters or package levels).
9. **How does Spring AOP work internally?**
   At startup, `@Aspect`s are parsed into advisors. `AbstractAutoProxyCreator.wrapIfNecessary` wraps matching beans in a JDK or CGLIB proxy. At call time, the proxy builds or looks up the interceptor chain, and `ReflectiveMethodInvocation.proceed()` walks it recursively.
10. **With 1000s of pointcuts, is every method call matched against all of them?**
    No. Matching happens per bean at startup (non-matching beans aren't proxied), and the chain per method is cached.
11. **JDK dynamic proxy vs CGLIB? Which does Spring Boot use?**
    JDK implements interfaces. CGLIB subclasses the class. Boot defaults to CGLIB (`proxy-target-class=true`).
12. **Why doesn't my aspect / `@Transactional` work when I call the method from the same class?**
    Self-invocation bypasses the proxy. Move the method to another bean, inject the proxy of itself, use `AopContext.currentProxy()`, or use AspectJ weaving.
13. **Can Spring AOP advise private, final, or static methods?**
    No. It's proxy-based. Full AspectJ (compile-time or load-time weaving) can.
14. **How do you order multiple aspects?**
    With `@Order` (or by implementing `Ordered`). The lower value runs first on the way in and last on the way out.
15. **Is `@EnableAspectJAutoProxy` needed in Spring Boot?**
    No. `AopAutoConfiguration` enables it when `spring-boot-starter-aop` is on the classpath.
16. **Name Spring features built on AOP.**
    `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize` / method security, `@Retryable`, `@Validated` method validation.
