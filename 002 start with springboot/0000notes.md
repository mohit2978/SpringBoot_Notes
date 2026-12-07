# Start with Spring Boot: Project Setup & Layered Architecture

## Setting up the project

Go to **Spring Initializr**, i.e. **"start.spring.io"** (we already know how to start).

![Spring Initializr setup](svgs/01-spring-initializr-setup.svg)

Options selected in the example:

| Field | Value | Meaning |
|---|---|---|
| Project | **Maven** (other options: Gradle - Groovy, Gradle - Kotlin) | build tool |
| Language | **Java** (Kotlin, Groovy) | |
| Spring Boot | **3.2.3** (others shown: 3.3.0 (SNAPSHOT), 3.3.0 (M1), 3.2.4 (SNAPSHOT), 3.1.10 (SNAPSHOT), 3.1.9) | always pick a stable version, not SNAPSHOT/M1 |
| Group | `com.conceptandcoding` | **company name** (reverse domain) |
| Artifact | `learningspringboot` | **project name** |
| Name | `springboot application` | display name |
| Description | `project for learning spring boot` | |
| Package name | `com.conceptandcoding.learningspringboot` | base package = group + artifact |
| Packaging | **Jar** (War) | see below |
| Java | **17** (21) | Spring Boot 3 needs Java 17+ |
| Dependencies | **Spring Web** [WEB] | "Build web, including RESTful, applications using Spring MVC. Uses Apache Tomcat as the default embedded container." |

- **Group + Artifact together uniquely identify a project.** They are the Maven `groupId:artifactId`.
- Click **GENERATE**, unzip the download, and open it in the IDE.
- In **IntelliJ IDEA Ultimate** we can create a Spring Boot project directly, like we do in **STS** (Spring Tool Suite). The Community edition doesn't have this wizard, so use start.spring.io there.

## JAR vs WAR

- **JAR (Java ARchive)**
  - Used in **standalone** web applications. The server (Tomcat) is **embedded** inside the jar, so you just run `java -jar app.jar`.
  - In today's world **each microservice is a standalone application**, so we **mostly use JAR**.
- **WAR (Web ARchive)**
  - Contains HTML, CSS, JS, JSP.
  - Deployed into an **externally installed** server (Tomcat/JBoss).
  - Used **a way back**, when many apps shared one server.

![JAR vs WAR](svgs/02-jar-vs-war.svg)

---

## Layered architecture

Clients ⇄ **Controller layer** ⇄ **Service layer** ⇄ **Repository layer** ⇄ **DB**

These layers are supported by **DTO**, **Utility**, **Entity** and **Configuration**.

![Layered architecture](svgs/03-layered-architecture.svg)

| Part | Responsibility |
|---|---|
| **Controller** | Entry point for HTTP requests. Maps incoming data to a **Request DTO**, calls the service, and returns the **Response DTO**. No business logic. |
| **Service** | Business logic. Maps whatever comes from the Repository into the Response DTO. The service layer *can* interact with the DB, **but that's not the correct way!! The Repository should always do the DB operations!!** |
| **Repository** | The only layer that talks to the DB. Works with `@Entity` objects. |
| **DTO** (Data Transfer Object) | Objects used to carry data between the client and the layers (Request DTO, Response DTO). |
| **Utility** | **Helper methods common to more than one class.** |
| **Entity** | A **class annotated with `@Entity`**, which is a **direct representation of a table**. Used **mostly by the Repository**. |
| **Configuration** | **`application.properties` values: all configuration goes here!!** Also `@Configuration` classes that define beans. |

### DTO (Data Transfer Object)

- **Request DTO**
  - Data coming from outside is mapped into this DTO.
  - Inner layers work with the **fields of the Request DTO**, not the raw request sent by the client.
- **Response DTO**
  - The **service layer maps whatever comes from the Repository** into the Response DTO.
  - **We send the Response DTO to the user!!** We never send the Entity directly.

With this, the service can also **create an `@Entity` object, set its values, and then save it directly through the Repository**. `@Entity` is used **mostly by the Repository**.

---

## Example: Payment API through all layers

### Controller

```java
@RestController
@RequestMapping("/payments")
public class PaymentController {

    @Autowired
    PaymentService paymentService;

    @GetMapping("/{id}")
    public ResponseEntity<PaymentResponse> getPaymentById(@PathVariable Long id) {

        //map incoming data to internal request DTO
        PaymentRequest internalRequestObj = new PaymentRequest();
        internalRequestObj.setPaymentId(id);

        //pass this internalRequestObj to further layer for processing
        PaymentResponse payment = paymentService.getPaymentDetailsById(internalRequestObj);

        //return the Response DTO
        return ResponseEntity.ok(payment);

    }
}
```

### Service

```java
@Service
public class PaymentService {

    @Autowired
    PaymentRepository paymentRepository;

    public PaymentResponse getPaymentDetailsById(PaymentRequest internalRequestObj) {

        PaymentEntity paymentModel = paymentRepository.getPaymentById(internalRequestObj);

        //map it to response obj
        PaymentResponse paymentResponse = mapModelToResponseDTO(paymentModel);
        return paymentResponse;
    }

    private PaymentResponse mapModelToResponseDTO(PaymentEntity paymentEntity){

        PaymentResponse response = new PaymentResponse();
        response.setPaymentId(paymentEntity.getId());
        response.setAmount(paymentEntity.getPaymentAmount());
        response.setCurrency(paymentEntity.getPaymentCurrency());
        return response;
    }
}
```

### Repository

```java
@Repository
public class PaymentRepository {

    public PaymentEntity getPaymentById(PaymentRequest request){
        PaymentEntity paymentModel = executeQuery(request);
        return paymentModel;
    }

    private PaymentEntity executeQuery(PaymentRequest request){
        //connect with DB and fetch the data
        PaymentEntity payment = new PaymentEntity();
        payment.setId(request.getPaymentId());
        payment.setPaymentCurrency("INR");
        payment.setPaymentAmount(100.00);
        return payment;
    }
}
```

> Here the repository **fakes** the DB call. Later with Spring Data JPA, it becomes just an interface: `public interface PaymentRepository extends JpaRepository<PaymentEntity, Long> {}`.

### DTOs and Entity used above (not shown in the original, needed to compile)

```java
public class PaymentRequest {          // Request DTO
    private Long paymentId;
    // getters & setters
}

public class PaymentResponse {         // Response DTO: only what the client should see
    private Long paymentId;
    private Double amount;
    private String currency;
    // getters & setters
}

@Entity                                // direct representation of the "payment" table
public class PaymentEntity {
    @Id
    private Long id;
    private Double paymentAmount;
    private String paymentCurrency;
    // getters & setters
}
```

`GET http://localhost:8080/payments/1` →

```json
{
  "paymentId": 1,
  "amount": 100.0,
  "currency": "INR"
}
```

![Payment example object flow](svgs/04-payment-example-object-flow.svg)

### Why not return the Entity directly?

- **Security**: entities may contain internal fields (passwords, audit columns) that you don't want to expose.
- **Decoupling**: you can change the DB table without breaking the API contract.
- **Lazy-loading problems**: serializing JPA relationships can trigger extra queries or `LazyInitializationException`.
- **Shape**: the API may need combined or renamed fields (`amount` vs `paymentAmount`).

---

## Project structure

![Project folder structure](svgs/05-project-folder-structure.svg)

## What happens when the app starts

```java
@SpringBootApplication
public class SpringbootApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringbootApplication.class, args);
    }
}
```

![@SpringBootApplication startup](svgs/06-springbootapplication-startup.svg)

`application.properties` example:

```properties
server.port=8081
spring.application.name=learningspringboot
```

---

## Key points

- Create projects at **start.spring.io** (or with IntelliJ Ultimate / STS). **Group** = company and **Artifact** = project name; together they uniquely identify the project.
- **JAR** packaging with embedded Tomcat is the default and fits microservices. **WAR** is for deploying to an external server (legacy).
- The **layers** are Controller → Service → Repository → DB, with DTO / Utility / Entity / Configuration supporting them.
- Only the **Repository** does DB operations. The **Service** holds the business logic and does the Entity ↔ DTO mapping. The **Controller** handles HTTP only.
- **Request DTO**: data coming from the client. **Response DTO**: data going to the client. **Entity**: maps to a table.
- `@SpringBootApplication` = `@Configuration` + `@EnableAutoConfiguration` + `@ComponentScan`. Keep all packages under the main class's package.

## Interview questions

1. **What is Spring Initializr?**
   A web tool (start.spring.io) that generates a ready-to-run Spring Boot project skeleton: build file, main class, and the chosen starters.
2. **What do Group and Artifact mean?**
   The Maven `groupId` (organization, reverse domain) and `artifactId` (project name). Together with the version, they uniquely identify the artifact.
3. **JAR vs WAR? Why does Spring Boot prefer JAR?**
   A JAR has an embedded server and runs standalone with `java -jar`, which is ideal for microservices and containers. A WAR needs an external servlet container.
4. **Explain layered architecture. Why separate the layers?**
   Each layer has a single responsibility, which gives separation of concerns. This makes the code easier to test, change, and reuse. For example, you can swap the DB without touching the controllers.
5. **Can the service layer access the DB directly?**
   Technically yes, but it shouldn't. DB access belongs in the Repository, so the business logic stays independent of persistence.
6. **What is a DTO, and how is it different from an Entity?**
   A DTO carries data across boundaries (API ↔ layers). An Entity is a JPA-managed mapping of a DB table. Don't expose Entities in APIs.
7. **What are `@Controller` / `@RestController`, `@Service`, and `@Repository`?**
   They are stereotype annotations, specializations of `@Component`, so they're picked up by component scanning. `@Repository` also translates DB exceptions into Spring's `DataAccessException`. `@RestController` = `@Controller` + `@ResponseBody`.
8. **What does `ResponseEntity` give you?**
   Full control over the HTTP status, headers, and body. For example, `ResponseEntity.ok(body)` or `ResponseEntity.status(404).build()`.
9. **What does `@SpringBootApplication` do?**
   It combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
10. **Where do you put configuration values?**
    In `application.properties` / `application.yml`. Read them with `@Value` or `@ConfigurationProperties`, and override them with profiles or environment variables.
