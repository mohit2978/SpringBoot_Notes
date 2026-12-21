# 001: Introduction to Spring Boot

![From Servlets to Spring Boot](svgs/01-from-servlets-to-spring-boot.svg)

## 1. Servlet & Servlet Container

Before we talk about Spring or Spring Boot, we first need to understand **Servlet** and **Servlet Container**. They provide the foundation for building web applications.

- A **Servlet** is a Java class that handles a client request, processes it and returns the response.
- A **Servlet Container** manages the servlets: it creates them, calls them and destroys them. Example: **Tomcat**.
- A **Server** is basically the software that helps you give your program to the world. Tomcat is a web server and a servlet container in one, so in Java we often use the words interchangeably.

![Servlet and servlet container](svgs/02-servlet-container-flow.svg)

> **One servlet has only one `doGet`, one `doPost`, one `doPut` and one `doDelete`.** If it has to serve several paths, you need `if/else` inside the method.

---

## 2. Servlet mapping via web.xml

![web.xml mapping](svgs/03-webxml-mapping.svg)

**Servlet1:**

```java
@WebServlet("/demoservletone/*")
public class DemoServlet1 extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request,
                         HttpServletResponse response) {

        String requestPathInfo = request.getPathInfo();

        if(requestPathInfo.equals("/")) {
            //do something
        }
        else if(requestPathInfo.equals("/firstendpoint")) {
            //do something
        }
        else if(requestPathInfo.equals("/secondendpoint")) {
            //do something
        }
    }

    @Override
    protected void doPut(HttpServletRequest request,
                         HttpServletResponse response) {
        //do something
    }
}
```

**Servlet2:**

```java
@WebServlet("/demoservlettwo/*")
public class DemoServlet2 extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request,
                         HttpServletResponse response) {
        //do something
    }

    @Override
    protected void doPut(HttpServletRequest request,
                         HttpServletResponse response) {
        //do something
    }
}
```

**web.xml:**

```xml
<!-- my first servlet configuration below-->
<servlet>
    <servlet-name>DemoServlet1</servlet-name>
    <servlet-class>DemoServlet1</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>DemoServlet1</servlet-name>
    <url-pattern>/demoservletone</url-pattern>
    <url-pattern>/demoservletone/firstendpoint</url-pattern>
    <url-pattern>/demoservletone/secondendpoint</url-pattern>
</servlet-mapping>

<!-- my second servlet configuration below-->
<servlet>
    <servlet-name>DemoServlet2</servlet-name>
    <servlet-class>DemoServlet2</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>DemoServlet2</servlet-name>
    <url-pattern>/demoservlettwo</url-pattern>
</servlet-mapping>
```

**With web.xml, Tomcat knows which servlet to call.** But web.xml is also the culprit: mapping, filters and lots of other things all went into this one place, so it became a very large file.

> **`@WebServlet` and web.xml are two alternatives.** You need only one of them for a servlet. The annotation exists since Servlet 3.0; before that, web.xml was the only way.
>
> **Watch out:** `getPathInfo()` returns the part matched by `/*`. With the exact patterns from this web.xml, or for the plain URL `/demoservletone`, it returns `null` and `requestPathInfo.equals(...)` throws a `NullPointerException`. The `if/else` works with the `/demoservletone/*` pattern.

---

## 3. Spring Framework: solving the servlet challenges

![Servlet problems and Spring solutions](svgs/04-servlet-problems-spring-solutions.svg)

**a) web.xml gets too big**
- Over time it becomes very difficult to manage and understand.
- Spring introduced **annotation-based configuration**, right next to the code.

**b) Object creation: Inversion of Control (IoC)**
- Servlets depend on the servlet container to create the object and maintain its lifecycle.
- IoC is a more flexible way to manage objects, their dependencies and their lifecycle. **Dependency Injection (DI) is how Spring implements IoC.**

**c) Unit testing is much harder**
- Because the object is created by the servlet container, mocking is not easy.
- Spring's dependency injection makes unit testing very easy.

**d) Difficult to manage REST APIs**
- Handling different HTTP methods, request parameters and path mappings by hand makes the code difficult to understand.
- Spring MVC provides an organised approach, which makes it easy to build RESTful APIs.

There are many other areas where Spring makes a developer's life easier, such as integration with Hibernate or adding security.

---

## 4. Dependency Injection: the core feature of Spring

The most important feature of the Spring Framework is **Dependency Injection**, based on **Inversion of Control (IoC)**.

- **IoC** is the principle: *you don't create your objects, the framework does.*
- **DI** is the technique: *the framework hands the needed objects over to your class.*

### Without Dependency Injection

```java
public class Payment {
    User sender = new User();

    void getSenderDetails(String userID){
        sender.getUserDetails(userID);
    }
}
```

```java
public class User {
    public void getUserDetails(String id) {
        //do something
    }
}
```

![Without DI: tight coupling](svgs/05-without-di-tight-coupling.svg)

`Payment` creates the `User` object itself. The major problem is **tight coupling**: `Payment` is glued to `User`.

- **Testing:** suppose I want to unit test `getSenderDetails()`. I can't easily **mock** `User`, because `Payment` creates a new one, so the real `User` method is always called.
- **Flexibility:** suppose we later have different types of users, like `AdminUser` or `MemberUser`. I can't change the user dynamically. I have to edit `Payment` (`User sender = new AdminUser()`).

### With Dependency Injection

```java
@Component
public class Payment {
    @Autowired
    User sender;

    void getSenderDetails(String userID){
        sender.getUserDetails(userID);
    }
}
```

```java
@Component
public class User {
    public void getUserDetails(String id) {
        //do something
    }
}
```

![With DI: loose coupling](svgs/06-with-di-loose-coupling.svg)

- **`@Component`** tells Spring: *you have to manage this class.* The object Spring creates is called a **bean**. Whatever Spring should manage needs `@Component` (or a specialised form like `@Service`, `@Repository`, `@Controller`).
- **`@Autowired`** tells Spring: *find this dependency and put it in here.*

> **Better in real projects: constructor injection.** The field can be `final`, and in a test you can simply write `new Payment(mockUser)`, without Spring. `@Autowired` isn't needed when there is only one constructor.
>
> ```java
> @Component
> public class Payment {
>     private final User sender;
>
>     public Payment(User sender) { this.sender = sender; }
> }
> ```

---

## 5. Mocking

**Mocking** means simulating the behaviour of a dependency in a unit test instead of using the real one. The test then checks only the logic of one class, without a database or an external web service. The usual framework is **Mockito**.

**Why it is useful:**
- **Isolation:** a failure in a dependency doesn't break the test of your class.
- **Speed:** no waiting for database queries or network requests.
- **Control:** you can simulate anything: specific return values, exceptions, timeouts.

Suppose a service depends on a repository:

```java
@Service
public class MyService {
    @Autowired
    private MyRepository myRepository;

    public String processData() {
        MyEntity entity = myRepository.findById(1L);
        return "Processed: " + entity.getName();
    }
}
```

In the test we replace `MyRepository`, so the database is never touched:

```java
@SpringBootTest
public class MyServiceTest {

    @MockBean
    private MyRepository myRepository; // mocked version of MyRepository

    @Autowired
    private MyService myService; // the service to be tested

    @Test
    public void testProcessData() {
        // define the behaviour of the mock: we fix the result of the external repository
        MyEntity mockEntity = new MyEntity(1L, "Mock Entity");
        Mockito.when(myRepository.findById(1L)).thenReturn(mockEntity);

        // call the method to be tested
        String result = myService.processData();

        // verify the result
        assertEquals("Processed: Mock Entity", result);
    }
}
```

- `@MockBean` creates a mock and puts it into the Spring context **instead of** the real bean, so it gets injected into `MyService`.
- `Mockito.when(...)` defines what the mock answers when a specific method is called.

> **Versions:**
> - The original example used `@RunWith(SpringRunner.class)`. That was needed for JUnit 4. With JUnit 5 (Spring Boot 2.4+), leave it out.
> - Since Spring Boot 3.4, `@MockBean` is deprecated. Use **`@MockitoBean`** instead, with the same idea.
> - With Spring Data JPA, `findById` returns an `Optional`, so there you write `thenReturn(Optional.of(mockEntity))`.

**Even simpler and much faster: a plain unit test without Spring**

```java
@ExtendWith(MockitoExtension.class)
class MyServiceTest {
    @Mock MyRepository myRepository;
    @InjectMocks MyService myService;      // Mockito puts the mock into the service

    @Test
    void processesData() {
        when(myRepository.findById(1L)).thenReturn(new MyEntity(1L, "Mock Entity"));
        assertEquals("Processed: Mock Entity", myService.processData());
    }
}
```

### Why doesn't mocking work with `new`?

![Why mocking needs DI](svgs/07-mocking-new-vs-injected.svg)

A mock is a **special object** that Mockito creates (a generated subclass of your class or interface). `new` always gives you a **regular, real object**:

```java
MyRepository myRepository = new MyRepository();
```

- This object is **not** a mock, so `Mockito.when(...)` doesn't work on it.
- If the `new` is **inside `MyService`**, the test has no way to replace it. The service uses the real `MyRepository`, which defeats the purpose of the test.

**So the class must receive its dependency from outside.** Then the test can pass in a mock: with `@MockBean` / `@MockitoBean` in Spring tests, or with `@Mock` in plain unit tests.

> Newer Mockito versions *can* intercept constructors (`mockConstruction`). That is a last resort for legacy code. Needing it is usually a sign that the class should use dependency injection.

---

## 6. Integration: another important feature of Spring

Spring offers lots of ready-made **integrations** with other frameworks. Developers can choose the combination of technologies that best fits their requirements.

![Spring integrations](svgs/08-spring-integrations.svg)

- Unit testing: JUnit, Mockito
- Data access: Hibernate, JDBC, JPA
- Asynchronous programming
- Caching, messaging, security, and more

---

## 7. Spring MVC: the DispatcherServlet

![DispatcherServlet flow](svgs/09-dispatcherservlet-flow.svg)

1. **Choose the controller:** it uses the `HandlerMapping`.
2. **Get the instance:** from the IoC container, along with its dependencies.
3. **Invoke the controller method:** the respective API is called.
4. **Response** goes back to the client.

- The DispatcherServlet is called the **Front Controller**: it is the first stop for every request.
- **With servlets**, Tomcat decided (with web.xml) which servlet handles a URL. **In Spring MVC**, Tomcat sends everything to the DispatcherServlet, and *it* decides which method handles it.
- The application is still deployed to Tomcat: we create a **WAR** and deploy it there.

> **Precisely:** controllers are singletons. The IoC container creates them once at startup, not for every request. In step 2 the DispatcherServlet only picks up the existing object.

### HandlerMapping: what does it do?

The **HandlerMapping** helps the DispatcherServlet find the right **controller method** for a request:

1. The DispatcherServlet receives an HTTP request.
2. It asks the HandlerMapping, which compares the URL, the HTTP method, headers etc. with the known mappings.
3. It returns a **HandlerExecutionChain**: the handler (usually a controller method) plus the interceptors for it.

| Type | How it maps |
|---|---|
| **RequestMappingHandlerMapping** | by `@RequestMapping`, `@GetMapping` etc. The most common one |
| **SimpleUrlHandlerMapping** | URL patterns to handler beans (used for static resources, for example) |
| **BeanNameUrlHandlerMapping** | the bean's name is the URL |

---

## 8. A Spring MVC project

Here is everything we had to write ourselves **before Spring Boot**.

**pom.xml:**

```xml
<modelVersion>4.0.0</modelVersion>
<groupId>com.conceptandcoding</groupId>
<artifactId>learningspringboot</artifactId>
<version>0.0.1-SNAPSHOT</version>
<packaging>war</packaging>
<name>springboot application</name>
<description>project for learning springboot</description>
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>6.1.4</version>
    </dependency>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <version>4.13.2</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

> **Corrected:** the original used `javax.servlet:servlet-api:2.5` together with Spring 6.1.4. That doesn't work, because **Spring 6 needs `jakarta.servlet`**. It's a perfect example of the version headache that Spring Boot takes away. `provided` means Tomcat supplies the library at runtime.

**Controller class:**

```java
@Controller
@RequestMapping("/paymentapi")
public class PaymentController {
    @Autowired
    PaymentDAO paymentService;

    @GetMapping("/payment")
    @ResponseBody                 // return the text itself, not the name of a view
    public String getPaymentDetails() {
        return paymentService.getDetails();
    }
}
```

> With a plain `@Controller`, a returned `String` is treated as the **name of a view** (e.g. a JSP). `@ResponseBody` sends the value itself. `@RestController` = `@Controller` + `@ResponseBody`.

**Unlike a servlet, a controller can have many GET methods, with no if/else:**

![if/else vs controller methods](svgs/10-servlet-ifelse-vs-controller-methods.svg)

For `/api/user`, `/api/system` and `/api/admin`, a servlet mapped to `/api/*` does everything in one method with `if (...) {} else {}`. In Spring MVC we write 3 separate methods.

**Config class** (in Spring MVC we have to create this):

```java
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = "com.conceptandcoding")
public class AppConfig {
    // add configuration here if required
}
```

**DispatcherServlet class** (it replaces web.xml):

```java
public class MyApplicationInitializer extends
    AbstractAnnotationConfigDispatcherServletInitializer {

    @Override
    protected Class<?>[] getRootConfigClasses() {
        return null;
    }

    @Override
    protected Class<?>[] getServletConfigClasses() {
        return new Class[]{AppConfig.class};  // → points to the config class
    }

    @Override
    protected String[] getServletMappings() {
        return new String[]{"/"};  // → all requests go to the DispatcherServlet
    }
}
```

---

## 9. Advantages of Spring Boot

**Spring Boot** solves the challenges that exist with Spring MVC.

![What Spring Boot removes](svgs/11-what-spring-boot-removes.svg)

### 1. Dependency management

No need to add many dependencies separately, and no headache with compatible versions.

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.3</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
...
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>   <!-- no version needed -->
</dependency>
```

- **`spring-boot-starter-parent`** knows the matching versions of all libraries. You state only **one** version: that of Spring Boot.
- A **starter** bundles everything for a purpose. `spring-boot-starter-web` brings Spring MVC, Tomcat, Jackson (JSON) and more.

### 2. Auto-configuration

No need to configure the `DispatcherServlet`, `AppConfig`, `@EnableWebMvc` or `@ComponentScan` separately. Spring Boot takes care of it by default. If you want a different value, you can override it.

```java
@SpringBootApplication
public class SpringbootApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

`@SpringBootApplication` combines **three** annotations:

| Annotation | What it does |
|---|---|
| `@SpringBootConfiguration` | a `@Configuration` class: you can define `@Bean`s here |
| `@EnableAutoConfiguration` | looks at the classpath and configures what it finds (Tomcat, DispatcherServlet, JSON, DataSource, ...) |
| `@ComponentScan` | finds your `@Component`s in **this package and below** |

> **Correction:** it does **not** contain `@EnableWebMvc`. Spring MVC is set up by auto-configuration. If you add `@EnableWebMvc` yourself, you take full control and **switch off** Boot's MVC defaults (static resources, formatters, etc.). To customise something, implement `WebMvcConfigurer` *without* `@EnableWebMvc`.

### 3. Embedded server *(very important!)*

In a traditional Spring MVC application we build a **WAR** file (your classes, JSP pages, configuration files and dependencies) and deploy it to a servlet container like Tomcat.

In Spring Boot the servlet container is **already embedded**. No WAR, no deployment: just run the application.

![WAR deployment vs embedded server](svgs/12-war-deployment-vs-embedded-server.svg)

Tomcat is the default. You can swap it for Jetty, for example, by changing the dependency.

### So, what is Spring Boot?

- It provides a quick way to create a **production-ready** application.
- It is **based on the Spring Framework**. It doesn't replace it.
- It supports **"Convention over Configuration"**: it uses sensible defaults, and developers who don't want to follow the convention can override them.
- It helps to get an application running as quickly as possible.

> **In one line:** Spring Boot = Spring Framework + starters + auto-configuration + embedded server.

**Overriding a default** takes one line in `application.properties`:

```properties
server.port=9090
```

---

## 10. A complete Spring Boot application

![Spring Boot example in action](svgs/13-spring-boot-app-startup-and-request.svg)

**pom.xml** (we only tell the Spring Boot version):

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.2.3</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
<groupId>com.conceptandcoding</groupId>
<artifactId>learningspringboot</artifactId>
<version>0.0.1-SNAPSHOT</version>
<name>springboot application</name>
<description>project for learning springboot</description>
<properties>
    <java.version>17</java.version>
</properties>
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>   <!-- builds the runnable JAR -->
        </plugin>
    </plugins>
</build>
```

**Main class:**

```java
@SpringBootApplication
public class SpringbootApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

**Controller:**

```java
@RestController
@RequestMapping("/myapi")
public class MyController {

    @GetMapping("/firstapi")
    public String getData() {
        return "Hello from concept and coding";
    }
}
```

**Output:** `localhost:8080/myapi/firstapi` → `Hello from concept and coding`

No DispatcherServlet class, no `@EnableWebMvc`, no config class: **absolutely no configuration here!** 😊

---

## 11. Servlet vs Spring MVC vs Spring Boot

| | Servlet | Spring MVC | Spring Boot |
|---|---|---|---|
| URL mapping | web.xml / `@WebServlet` | `@GetMapping` etc. | `@GetMapping` etc. |
| Who routes the request | Tomcat, to a servlet | DispatcherServlet, to a method | DispatcherServlet, to a method |
| Several GETs in one class | if/else in `doGet` | separate methods | separate methods |
| Object creation | servlet container | IoC container | IoC container |
| Configuration | web.xml | config + initializer classes | auto-configured |
| Versions of libraries | by hand | by hand | managed by the parent |
| Server | external | external | embedded |
| Start | deploy the WAR | deploy the WAR | run `main()` / `java -jar` |

## Key points

- A **servlet** handles requests; a **servlet container** (Tomcat) manages servlets.
- web.xml maps URLs to servlets, and it gets huge. Spring replaced it with annotations.
- **IoC** = the framework creates the objects. **DI** = it hands them to your classes. This gives loose coupling and easy testing.
- `new` inside a class = tight coupling, and no way to mock.
- `@Component` = Spring manages this class. `@Autowired` = inject this dependency (prefer the constructor).
- Spring MVC: the **DispatcherServlet** (front controller) asks the **HandlerMapping** which method to call.
- Spring Boot's 3 big advantages: **dependency management, auto-configuration, embedded server**.
- Spring Boot is not a replacement for Spring. It *is* Spring with good defaults.

## Interview questions

1. **What is a servlet? What is a servlet container?**
   A servlet is a Java class that handles HTTP requests. The container, e.g. Tomcat, manages its lifecycle and routes requests to it.
2. **What is web.xml?**
   The deployment descriptor of a Java web application: servlets, their URL mappings, filters and listeners. Today it is mostly replaced by annotations and Java configuration.
3. **What problems of servlets does Spring solve?**
   Huge web.xml files, tight coupling, hard unit testing, and manual handling of paths and parameters.
4. **IoC vs Dependency Injection?**
   IoC is the principle that the framework controls object creation. DI is the way to do it: dependencies are passed in from outside.
5. **What is tight coupling, and how does DI help?**
   A class that creates its own dependencies is bound to concrete classes. With DI, the implementation is chosen outside, so it can be swapped or mocked.
6. **Field or constructor injection?**
   Constructor injection: fields can be `final`, missing dependencies show up immediately, and tests need no Spring.
7. **What is the role of the DispatcherServlet?**
   It is the front controller: it receives every request, finds the handler through the HandlerMapping, calls it, and writes the response.
8. **What does HandlerMapping return?**
   A `HandlerExecutionChain`: the handler method plus the interceptors that apply.
9. **Difference between Spring, Spring MVC and Spring Boot?**
   Spring is the core framework (IoC/DI and more). Spring MVC is its web module. Spring Boot sits on top and adds starters, auto-configuration and an embedded server.
10. **What does `@SpringBootApplication` consist of?**
    `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`.
11. **How does auto-configuration work?**
    Spring Boot checks conditions, such as "is this class on the classpath?" and "has the user already defined such a bean?", and then creates default beans. Your own beans win.
12. **What is a starter?**
    A dependency that bundles all libraries needed for one purpose, in versions that fit together.
13. **What are the advantages of an embedded server?**
    No server to install, no WAR deployment, the same server version everywhere, and a single `java -jar`. That's ideal for containers and microservices.
14. **What does "Convention over Configuration" mean?**
    Sensible defaults are used unless you say otherwise, so you only configure what is different.
15. **`@Controller` vs `@RestController`?**
    `@RestController` adds `@ResponseBody`, so return values are written directly to the response (as JSON or text) instead of being resolved as view names.
