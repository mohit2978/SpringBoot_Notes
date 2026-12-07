## Custom Interceptors in Spring Boot

**Interceptor:**
It's a mediator that gets invoked **before or after your actual code**.

In future topics, we might need to write our own custom interceptors for:
- Spring Boot caching,
- Spring Boot logging,
- Spring Boot authentication, etc.

---

## First: where do interceptors live?

Before writing one, it helps to see **where in the request journey** an interceptor can sit. A request passes through 3 layers where you can "intercept" it:

![Where interceptors live in the request flow](svgs/01-where-interceptors-live.svg)

| # | Layer | Lives in | Runs | What it knows |
|---|---|---|---|---|
| 1 | **Filter** (`jakarta.servlet.Filter`) | Servlet container (Tomcat). This is **outside** Spring MVC. | Before the request reaches the DispatcherServlet | Only the raw request/response. It does **not** know which controller will run. |
| 2 | **HandlerInterceptor** (Spring MVC) | **Inside the DispatcherServlet**, wrapped around the controller call | After the controller is chosen, before and after it executes | The request, the response, **and the handler** (which controller method will run) |
| 3 | **AOP interceptor** (`@Aspect` + `@Around`) | A Spring **proxy** around any bean | Around a **bean method** call: controller, service, repository | The method, its arguments, its annotations, and its return value |

So the order on the way **in** is:

**Client → Tomcat → Filter chain → DispatcherServlet → HandlerMapping → `HandlerInterceptor.preHandle()` → Controller → (AOP proxy → bean method)**

On the way **out** it is: `postHandle()` → response written → `afterCompletion()` → back through the filters → client.

### Recap: what the DispatcherServlet does

1. **Choose the controller.** It uses `HandlerMapping`. The result is a `HandlerExecutionChain`: the controller method **plus the list of interceptors** that match the URL.
2. **Get the controller instance from IoC**, with all its dependencies. (Correction: the controller is a singleton bean already created at startup. The DispatcherServlet *gets* it from the IoC container; it does not create a new instance per request.)
3. **Invoke the controller method.** The respective API gets invoked through the `HandlerAdapter`.
4. **Response** goes back through the DispatcherServlet → Tomcat → client.

Our **HandlerInterceptors run between step 1 and step 3, and again after step 3.**

![DispatcherServlet flow](svgs/02-dispatcherservlet-flow.svg)

This note covers 2 kinds of custom interceptor:
- **Part A:** a `HandlerInterceptor` that runs for requests **before they even reach a specific controller**.
- **Part B:** a custom annotation + AOP `@Aspect` that runs **after the request reaches the controller**, around a specific method.

![Filter vs HandlerInterceptor vs AOP](svgs/05-filter-vs-interceptor-vs-aop.svg)

---

## Part A: Custom interceptor for requests *before* they reach a specific controller

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    User user;

    @GetMapping(path = "/getUser")
    public String getUser() {
        user.getUser();      // prints "hitting db to get the userdata"
        return "success";
    }
}
```

The interceptor:

```java
@Component
public class MyCustomInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request,
            HttpServletResponse response, Object handler) throws Exception {
        System.out.println("inside pre handle Method");
        return true;   // true = continue to the controller, false = stop here
    }

    @Override
    public void postHandle(HttpServletRequest request,
            HttpServletResponse response, Object handler,
            @Nullable ModelAndView modelAndView) throws Exception {
        System.out.println("inside post handle method");
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
            HttpServletResponse response, Object handler,
            @Nullable Exception ex) throws Exception {
        System.out.println("inside after completion method");
    }
}
```

Register it (otherwise it never runs):

```java
@Configuration
public class AppConfig implements WebMvcConfigurer {

    @Autowired
    MyCustomInterceptor myCustomInterceptor;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {

        registry.addInterceptor(myCustomInterceptor)
                .addPathPatterns("/api/*") // Apply to these URL patterns
                .excludePathPatterns("/api/updateUser", "/api/deleteUser"); // Exclude for these URL patterns
    }
}
```

`http://localhost:8080/api/getUser`

Output:

```
2024-08-31T23:01:49.217+05:30  INFO 4417 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet
inside pre handle Method
hitting db to get the userdata
inside post handle method
inside after completion method
```

### The 3 methods

| Method | When | Typical use |
|---|---|---|
| `preHandle()` → `boolean` | **Before** the controller. `false` stops the request (the controller is not called; you write the response yourself) | auth/token check, rate limiting, start a timer, put a request-id in MDC |
| `postHandle()` | **After** the controller returns, **before** the view is rendered. Skipped if the controller threw an exception | add model attributes (MVC views) |
| `afterCompletion()` | **After** the complete response, **always** (even after an exception; `ex` is passed in) | cleanup, log total time, clear ThreadLocal/MDC |

![HandlerInterceptor lifecycle](svgs/03-handlerinterceptor-lifecycle.svg)

> All 3 are `default` methods in `HandlerInterceptor`, so you only override the ones you need.
>
> For `@RestController`, the JSON body is already written when `postHandle` runs, so you can't change the body or headers there (use `ResponseBodyAdvice` instead), and `modelAndView` is `null`.

### Path patterns

![addPathPatterns and excludePathPatterns](svgs/04-interceptor-path-patterns.svg)

- `/api/*` matches **one** path segment (`/api/getUser`), but **not** `/api/users/5`. Use `/api/**` for everything under `/api`.
- Without `addPathPatterns`, the interceptor applies to **all** handler URLs.
- An interceptor runs only for requests that **reach the DispatcherServlet and match a handler**. Requests rejected earlier by a filter (for example by Spring Security) never get here.

### Example: request-timing + auth-header interceptor

```java
@Component
public class TimingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        req.setAttribute("startTime", System.currentTimeMillis());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        long start = (long) req.getAttribute("startTime");
        String name = (handler instanceof HandlerMethod hm) ? hm.getMethod().getName() : handler.toString();
        System.out.println(req.getRequestURI() + " -> " + name + " took " + (System.currentTimeMillis() - start) + " ms");
    }
}

@Component
public class ApiKeyInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) throws Exception {
        if (!"secret-123".equals(req.getHeader("X-API-KEY"))) {
            res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            res.getWriter().write("Missing or invalid API key");
            return false;                    // controller is NOT invoked
        }
        return true;
    }
}
```

### Multiple interceptors: order

```java
registry.addInterceptor(apiKeyInterceptor).order(1);
registry.addInterceptor(timingInterceptor).order(2);
```

`preHandle` runs in order. `postHandle` and `afterCompletion` run in **reverse** order, like a stack.

![Multiple interceptors execution order](svgs/08-multiple-interceptors-order.svg)

---

## Part B: Custom interceptor for requests *after* they reach a specific controller

Here we intercept a **specific method**, not a URL. We do this by marking the method with our own annotation and writing an AOP aspect for that annotation.

### Step 1: Create a custom annotation

We create a custom annotation using the `@interface` keyword.

```java
public @interface MyCustomAnnotation {
}
```

```java
public class User {

    @MyCustomAnnotation
    public void updateUser(){
        //some business logic
    }
}
```

**Two important meta-annotations:**

**@Target:**
This meta-annotation tells **where** the annotation can be applied: on a method, class, constructor, etc.

```java
@Target(ElementType.METHOD)
public @interface MyCustomAnnotation {
}
```

```java
@Target({ElementType.CONSTRUCTOR, ElementType.METHOD,
        ElementType.PARAMETER, ElementType.FIELD})
public @interface MyCustomAnnotation {
}
```

Other values: `TYPE` (class/interface/enum), `LOCAL_VARIABLE`, `ANNOTATION_TYPE`, `PACKAGE`, `TYPE_PARAMETER`, `TYPE_USE`, `RECORD_COMPONENT`. Without `@Target`, the annotation can be used on most declarations.

**@Retention:**
This meta-annotation tells **how long** the annotation is kept by Java.

- **RetentionPolicy.SOURCE**: the compiler discards the annotation; it is not even recorded in the .class file.
- **RetentionPolicy.CLASS**: the annotation is recorded in the .class file but ignored by the JVM at run time. **This is the default** when `@Retention` is not written.
- **RetentionPolicy.RUNTIME**: the annotation is recorded in the .class file and also available at run time (through reflection).

![Retention policies](svgs/06-annotation-retention-policies.svg)

**RetentionPolicy.SOURCE:**

```java
@Target({ElementType.METHOD})
@Retention(RetentionPolicy.SOURCE)
public @interface MyCustomAnnotation {
}
```

```java
public class User {

    @MyCustomAnnotation
    public void updateUser(){
        //some business logic
    }
}
```

After compilation, the decompiled `User.class` (bytecode version 61.0, Java 17) is below. The annotation is discarded; there is no trace of `@MyCustomAnnotation`:

```java
package com.conceptandcoding.learningspringboot.CustomAnnotationTesting;

public class User {
    public User() {
    }

    public void updateUser() {
    }
}
```

**RetentionPolicy.RUNTIME:**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyCustomAnnotation {
}
```

```java
public class User {

    @MyCustomAnnotation
    public void updateUser(){
        //some business logic
    }
}
```

After compilation, the decompiled `User.class` (Java 17) is below. The annotation is retained and visible on the compiled method:

```java
package com.conceptandcoding.learningspringboot.CustomAnnotationTesting;

public class User {
    public User() {
    }

    @MyCustomAnnotation
    public void updateUser() {
    }
}
```

> For interceptors/AOP we **must** use `RUNTIME`. With SOURCE or CLASS, `method.isAnnotationPresent(...)` returns false and the `@annotation(...)` pointcut never matches.

### How to create a custom annotation with methods (more like fields)

These methods take no parameters and have no body.

The return type is restricted to:
- primitive types (int, boolean, double, etc.)
- String
- Enum
- `Class<?>`
- annotations
- arrays of the above types

**Using an annotation with a custom attribute value**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyCustomAnnotation {

    String key() default "defaultKeyName";
}
```

```java
public class User {

    @MyCustomAnnotation(key = "userKey")
    public void updateUser(){
        //some business logic
    }
}
```

> If the only attribute is named `value()`, you can skip the name: `@MyCustomAnnotation("userKey")`. An attribute **without** a `default` must always be provided.

**Custom annotation with multiple attribute types**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface MyCustomAnnotation {

    int intKey() default 0;

    String stringKey() default "defaultString";

    Class<?> classTypeKey() default String.class;

    MyCustomEnum enumKey() default MyCustomEnum.ENUM_VAL1;

    String[] stringArrayKey() default {"default1", "default2"};

    int[] intArrayKey() default {1, 2};
}
```

```java
public class User {

    @MyCustomAnnotation(
        intKey = 10,
        stringKey = "user",
        classTypeKey = User.class,
        enumKey = MyCustomEnum.ENUM_VAL2
    )
    public void updateUser(){
        //some business logic
    }
}
```

### Step 2: Create the custom interceptor (AOP aspect)

Dependency needed:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @Autowired
    User user;

    @GetMapping(path = "/getUser")
    public String getUser(){
        user.getUser();
        return "success";
    }
}
```

```java
@Target({ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
public @interface MyCustomAnnotation {

    String name() default "";
}
```

```java
@Component
public class User {

    @MyCustomAnnotation(name = "user")
    public void getUser() {
        System.out.println("get the user details");
    }
}
```

```java
@Component
@Aspect
public class MyCustomInterceptor {

    @Around("@annotation(com.conceptandcoding.learningspringboot.CustomInterceptor.MyCustomAnnotation)") //pointcut expression
    public void invoke(ProceedingJoinPoint joinPoint) throws Throwable { //advice

        System.out.println("do something before actual method");

        Method method = ((MethodSignature) joinPoint.getSignature()).getMethod();

        if(method.isAnnotationPresent(MyCustomAnnotation.class)){
            MyCustomAnnotation annotation = method.getAnnotation(MyCustomAnnotation.class);
            System.out.println("name from annotation: " + annotation.name());
        }

        joinPoint.proceed();

        System.out.println("do something after actual method");
    }
}
```

Output:

```
2024-08-31T17:51:51.344+05:30  INFO 3464 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet
do something before actual method
name from annotation: user
get the user details
do something after actual method
```

![AOP custom annotation interceptor flow](svgs/07-aop-annotation-interceptor-flow.svg)

**How it works:** Spring sees an `@Aspect` whose pointcut matches a method on the `User` bean. So instead of the real `User`, it injects a **proxy** into `UserController`. When the controller calls `user.getUser()`, the call reaches the proxy, which runs the `@Around` advice. The advice calls `joinPoint.proceed()` to run the real method.

> ⚠ **Improvement:** the advice above returns `void`. That works here only because `getUser()` is `void`. For methods that return something, return the result, or the caller gets `null`:
>
> ```java
> @Around("@annotation(annotation)")                // binds the annotation directly, no reflection needed
> public Object invoke(ProceedingJoinPoint joinPoint, MyCustomAnnotation annotation) throws Throwable {
>     System.out.println("before, name = " + annotation.name());
>     Object result = joinPoint.proceed();
>     System.out.println("after");
>     return result;
> }
> ```

### Example: `@LogExecutionTime` annotation (a real use case)

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime { }

@Aspect
@Component
public class ExecutionTimeAspect {
    @Around("@annotation(LogExecutionTime)")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            System.out.println(pjp.getSignature().toShortString() + " took "
                    + (System.currentTimeMillis() - start) + " ms");
        }
    }
}

@Service
public class ReportService {
    @LogExecutionTime
    public Report generate() { ... }     // → "ReportService.generate() took 312 ms"
}
```

> ⚠ **Self-invocation:** if a method in `ReportService` calls `this.generate()`, the call skips the proxy and the aspect does **not** run. The same applies to `private` methods. This is the same reason `@Transactional` and `@PreAuthorize` sometimes "don't work".

---

## Key points

- **Filter**: Servlet level, before the DispatcherServlet, sees every request, and doesn't know the handler.
- **HandlerInterceptor**: Spring MVC level, inside the DispatcherServlet. It knows the handler and is applied by URL pattern. Register it through `WebMvcConfigurer.addInterceptors`.
- **AOP `@Aspect`**: method level, works on any Spring bean (not only HTTP). It is selected by a pointcut, such as a custom annotation.
- `preHandle` returning `false` stops the chain. `postHandle` is skipped on exception. `afterCompletion` always runs.
- With multiple interceptors, `preHandle` runs in order and `postHandle`/`afterCompletion` run in reverse order.
- `/api/*` = one segment, `/api/**` = any depth.
- A custom annotation needs `@Target` (where) and `@Retention(RUNTIME)` (so reflection/AOP can see it). The default retention is `CLASS`.
- Annotation attribute types: primitives, String, enum, `Class<?>`, annotations, and arrays of these.
- An `@Around` advice should return `joinPoint.proceed()`'s result. AOP is proxy-based, so self-calls and private methods are not intercepted.

## Interview questions

1. **What is the difference between a Filter, a HandlerInterceptor, and an AOP aspect?**
   They differ in layer, timing, and knowledge. A Filter is servlet level (before the DispatcherServlet, all requests, no handler info). An interceptor is Spring MVC level (around the controller, knows the handler, applied by URL pattern). AOP works at the method level on any bean (proxy, pointcuts).
2. **Where exactly is a HandlerInterceptor invoked?**
   In `DispatcherServlet.doDispatch()`. `HandlerMapping` returns a `HandlerExecutionChain` (handler + interceptors). `applyPreHandle` → `HandlerAdapter.handle` → `applyPostHandle` → render → `triggerAfterCompletion`.
3. **What happens if `preHandle` returns false?**
   The controller and the remaining interceptors are skipped. `afterCompletion` runs only for the interceptors whose `preHandle` already returned true. You must write the response yourself (status/body).
4. **Is `postHandle` called when the controller throws an exception?**
   No. `afterCompletion` is called, with the exception.
5. **Why can't I modify the response body in `postHandle` for a REST API?**
   The `@ResponseBody` return value has already been written by the message converter. Use `ResponseBodyAdvice` or a Filter instead.
6. **How do you register an interceptor for specific URLs only?**
   Use `WebMvcConfigurer.addInterceptors` → `registry.addInterceptor(x).addPathPatterns(...).excludePathPatterns(...)`. Control the order with `.order(n)`.
7. **In what order do multiple interceptors run?**
   `preHandle` runs in registration order. `postHandle` and `afterCompletion` run in reverse.
8. **What are `@Target` and `@Retention`?**
   They are meta-annotations. `@Target` says where the annotation can be placed. `@Retention` says how long it is kept: SOURCE, CLASS (the default), or RUNTIME.
9. **Why must a custom annotation used by AOP have `RetentionPolicy.RUNTIME`?**
   The aspect and pointcut matching use reflection at runtime. With SOURCE or CLASS, the annotation is invisible to the JVM.
10. **What return types are allowed for annotation attributes?**
    Primitives, String, enum, `Class<?>`, other annotations, and 1-D arrays of these. `null` is not allowed as a default.
11. **Why didn't my `@Around` advice run?**
    Common causes:
    - a missing `spring-boot-starter-aop` dependency;
    - the class is not a bean;
    - the method is private, or the call is a self-invocation;
    - wrong retention;
    - the fully-qualified annotation name in the pointcut is wrong.
12. **What does `joinPoint.proceed()` do, and what if you don't call it?**
    It invokes the next advice or the real method. If you don't call it, the real method never runs (useful for caching or blocking).
13. **Give real use cases for each.**
    - Filter: Spring Security, CORS, request logging, compression.
    - Interceptor: API-key checks, locale, timing, audit per endpoint.
    - AOP: `@Transactional`, `@Cacheable`, `@PreAuthorize`, `@Retryable`, custom `@LogExecutionTime`.
