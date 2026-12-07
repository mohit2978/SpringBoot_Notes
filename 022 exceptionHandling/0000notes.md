# Spring Boot Exception Handling

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request, red = exception/error, orange = forward to `/error`, green = response), the active box lights up, and the yellow bar at the bottom explains each step. There are no text-based diagrams: the old screenshots and the mermaid flowchart are now SVGs.

![svg](<svgs/01-http-status-codes.svg>)

## Table of contents
1. [Exception handling: the big picture](#1-exception-handling-the-big-picture)
2. [The sequence when an exception occurs](#2-the-sequence-when-an-exception-occurs)
3. [The flow with an example: why always 500?](#3-the-flow-with-an-example-why-always-500)
4. [Creating the ResponseEntity yourself](#4-creating-the-responseentity-yourself)
5. [DefaultErrorAttributes: the source code](#5-defaulterrorattributes-the-source-code)
6. [What is DefaultErrorAttributes, and where does it fit?](#6-what-is-defaulterrorattributes-and-where-does-it-fit)
7. [Resolver 1: ExceptionHandlerExceptionResolver](#7-resolver-1-exceptionhandlerexceptionresolver)
8. [Global exception handling (@ControllerAdvice)](#8-global-exception-handling-controlleradvice)
9. [Resolver 2: ResponseStatusExceptionResolver](#9-resolver-2-responsestatusexceptionresolver)
10. [@ResponseStatus on an @ExceptionHandler method: the internals](#10-responsestatus-on-an-exceptionhandler-method-the-internals)
11. [Resolver 3: DefaultHandlerExceptionResolver](#11-resolver-3-defaulthandlerexceptionresolver)
12. [Key points](#12-key-points)
13. [Interview questions](#13-interview-questions)

---

## 1. Exception handling: the big picture

Exception handling is **very frequently asked in interviews**.

![svg](<svgs/02-handler-exception-resolver-hierarchy.svg>)

| Class | Kind | Role |
|---|---|---|
| `HandlerExceptionResolver` | «interface» | The top interface. Has `resolveException(…)`; `AbstractHandlerExceptionResolver` implements it and calls the template method **`doResolveException()`** |
| `HandlerExceptionResolverComposite` | helper | **Orchestrates** all resolvers, in order |
| `AbstractHandlerExceptionResolver` | «abstract» | Base class of the resolvers |
| `AbstractHandlerMethodExceptionResolver` | «abstract» | Base for `ExceptionHandlerExceptionResolver` |
| **`ExceptionHandlerExceptionResolver`** | resolver 1 | `@ExceptionHandler` / `@ControllerAdvice` |
| **`ResponseStatusExceptionResolver`** | resolver 2 | `@ResponseStatus` / `ResponseStatusException` |
| **`DefaultHandlerExceptionResolver`** | resolver 3 | Standard Spring MVC exceptions |
| `DefaultErrorAttributes` | helper | Builds the error response body (map) |

- `ExceptionHandlerExceptionResolver`, `ResponseStatusExceptionResolver` and `DefaultHandlerExceptionResolver` are the **very important resolvers**.
- `HandlerExceptionResolverComposite` and `DefaultErrorAttributes` are **helper classes**, and also very important.
- We know requests first come to the **DispatcherServlet**, which invokes the controller. An exception can be thrown inside the controller, or the DispatcherServlet itself can fail to call the controller (e.g. no handler, bad request body).

---

## 2. The sequence when an exception occurs

![svg](<svgs/03-resolver-chain-flow.svg>)

Whenever an exception occurs, the DispatcherServlet calls `HandlerExceptionResolverComposite`, which calls the 3 resolvers **in sequence, left to right**.

**Flow:**
1. `DispatcherServlet` → any exception? → **Yes** → `HandlerExceptionResolverComposite` (flow from left to right).
2. First → **`ExceptionHandlerExceptionResolver`**.
3. After each resolver, control goes back to `HandlerExceptionResolverComposite`, which checks: **was the exception handled by the previous resolver?**
   - **Yes** → don't go further; go to `DefaultErrorAttributes` / return the response.
   - **No** → **`ResponseStatusExceptionResolver`** → handled? **No** → **`DefaultHandlerExceptionResolver`**.
4. → `DefaultErrorAttributes` → **return the error response**.

This is how the resolvers handle an exception:
- `HandlerExceptionResolverComposite` **orchestrates / manages** all the resolvers.
- `DefaultErrorAttributes` is the class that **creates the content of the response** sent to the client. More precisely, `BasicErrorController` (the `/error` endpoint) builds the `ResponseEntity` and asks `DefaultErrorAttributes` for the body map (section 6).

> Precision: when a resolver writes the response itself (e.g. an `@ExceptionHandler` returning a `ResponseEntity`), `DefaultErrorAttributes` is **not** used. It's used when the exception is unhandled, or when a resolver only calls `response.sendError(...)`, which makes the servlet container forward to `/error`.

---

## 3. The flow with an example: why always 500?

![svg](<svgs/04-why-500-without-responseentity.svg>)

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public String getUser() {
        throw new NullPointerException("throwing null pointer exception for testing");
    }
}
```

Output:

```http
GET localhost:8080/api/get-user
500 Internal Server Error

{
  "timestamp": "2024-10-22T16:36:34.796+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/api/get-user"
}
```

That's the output we get. Now with our own exception:

```java
public class CustomException extends RuntimeException{
    HttpStatus status;
    String message;

    CustomException(HttpStatus status, String message) {
        this.status = status;
        this.message = message;
    }

    public HttpStatus getStatus() {
        return status;
    }

    @Override
    public String getMessage() {
        return message;
    }
}
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public String getUser() {
        throw new CustomException(HttpStatus.BAD_REQUEST,
                "request is not correct, UserID is missing");
    }
}
```

Again the output is the same:

```http
500 Internal Server Error

{
  "timestamp": "2024-10-22T16:41:41.887+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/api/get-user"
}
```

We threw BAD_REQUEST, but the output is again the same.

**Why is the output the same for both? Why, when my return code is BAD_REQUEST (400), is the output still 500, and why isn't my error message shown?**

- In both examples we are **not creating the `ResponseEntity` object**; we just throw the exception, and **some other class creates the ResponseEntity**.
- If we need full control and don't want to rely on exception resolvers, we have to **create the ResponseEntity object ourselves**.
- The `HttpStatus status` field lives in **our** class; Spring doesn't know about it. None of the 3 resolvers understands `NullPointerException` or our plain `CustomException`, so no status or message is set. Then `/error` → `BasicErrorController` + `DefaultErrorAttributes` fill in defaults, and the **default status is 500**.
- The `message` field is missing because `server.error.include-message` defaults to `never` (so internal messages don't leak).

---

## 4. Creating the ResponseEntity yourself

```java
public class ErrorResponse {
    private Date timestamp;
    private String msg;
    private int status;

    public ErrorResponse(Date timestamp, String msg, int status) {
        this.msg = msg;
        this.status = status;
        this.timestamp = timestamp;
    }

    public Date getTimestamp() {
        return timestamp;
    }

    public String getMessage() {
        return msg;
    }

    public int getStatus() {
        return status;
    }
}
```

(Another way, instead of overriding `getMessage()`, is to call `super(message)` in the constructor.)

```java
public class CustomException extends RuntimeException{
    HttpStatus status;
    String message;

    CustomException(HttpStatus status, String message) {
        this.status = status;
        this.message = message;
    }

    public HttpStatus getStatus() {
        return status;
    }

    @Override
    public String getMessage() {
        return message;
    }
}
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        try {
            //your business logic and validations...
            throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
        }
        catch (CustomException e) {
            ErrorResponse errorResponse = new ErrorResponse(new Date(), e.getMessage(), e.getStatus().value());
            return new ResponseEntity<>(errorResponse, e.getStatus());
        }
        catch (Exception e) {
            ErrorResponse errorResponse = new ErrorResponse(new Date(), e.getMessage(), HttpStatus.INTERNAL_SERVER_ERROR.value());
            return new ResponseEntity<>(errorResponse, HttpStatus.INTERNAL_SERVER_ERROR);
        }
    }
}
```

You need to create the ResponseEntity. Now the output:

```http
400 Bad Request

{
  "timestamp": "2024-10-25T12:13:02.318+00:00",
  "status": 400,
  "message": "UserID is missing"
}
```

We need to put the status code into the ResponseEntity ourselves.

**Recap of what happened in the 500 case:** the exception passes through all 3 resolvers:
- `ExceptionHandlerExceptionResolver` only resolves `@ControllerAdvice` / `@ExceptionHandler`, so it doesn't handle it.
- It then goes to `ResponseStatusExceptionResolver`, which only handles `@ResponseStatus`.
- Then it goes to the default one, which only handles predefined (Spring MVC) exceptions.
- All 3 passed, so it goes to `DefaultErrorAttributes` (see the class below).

---

## 5. DefaultErrorAttributes: the source code

### 5.1 The WebFlux version (by Yanming Zhou)

> This snippet is from the **reactive** `org.springframework.boot.web.reactive.error.DefaultErrorAttributes` (it takes a `ServerRequest`). The servlet version (section 5.3) has the same `determineHttpStatus` logic.

```java
public class DefaultErrorAttributes implements ErrorAttributes {

    private static final String ERROR_INTERNAL_ATTRIBUTE = DefaultErrorAttributes.class.getName() + ".ERROR";

    @Override
    public Map<String, Object> getErrorAttributes(ServerRequest request, ErrorAttributeOptions options) {
        Map<String, Object> errorAttributes = getErrorAttributes(request, options.isIncluded(Include.STACK_TRACE));
        options.retainIncluded(errorAttributes);
        return errorAttributes;
    }

    private Map<String, Object> getErrorAttributes(ServerRequest request, boolean includeStackTrace) {
        Map<String, Object> errorAttributes = new LinkedHashMap<>();
        errorAttributes.put("timestamp", new Date());
        errorAttributes.put("path", request.requestPath().value());
        Throwable error = getError(request);
        MergedAnnotation<ResponseStatus> responseStatusAnnotation = MergedAnnotations
                .from(error.getClass(), SearchStrategy.TYPE_HIERARCHY)
                .get(ResponseStatus.class);
        //HttpStatus errorStatus = determineHttpStatus(error, responseStatusAnnotation);
        errorAttributes.put("status", errorStatus.value());
        errorAttributes.put("error", errorStatus.getReasonPhrase());
        errorAttributes.put("requestId", request.exchange().getRequest().getId());
        handleException(errorAttributes, error, responseStatusAnnotation, includeStackTrace);
        return errorAttributes;
    }

    private HttpStatus determineHttpStatus(Throwable error, MergedAnnotation<ResponseStatus> responseStatusAnnotation)
    ...
```

See the commented line: it calls `determineHttpStatus`, shown below. That method **sets 500 as the default status**, and all the other details are set right here.

### 5.2 determineHttpStatus

```java
private HttpStatus determineHttpStatus(Throwable error, MergedAnnotation<ResponseStatus> responseStatusAnnotation) {
    if (error instanceof ResponseStatusException responseStatusException) {
        HttpStatus httpStatus =
            HttpStatus.resolve(responseStatusException.getStatusCode().value());
        if (httpStatus != null) {
            return httpStatus;
        }
    }

    return (HttpStatus)responseStatusAnnotation.getValue("code",
        HttpStatus.class).orElse(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

So if no resolver handles the error, the status is **500** and all the other details are set. If a resolver handled it with `sendError(status, message)`, that status and message are used instead.

### 5.3 When we don't return a ResponseEntity

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public String getUser() {
        throw new CustomException(HttpStatus.BAD_REQUEST,
                "request is not correct, UserID is missing");
    }
}
```

Then, in an exception scenario, the exception passes through each resolver (`ExceptionHandlerExceptionResolver`, `ResponseStatusExceptionResolver` and `DefaultHandlerExceptionResolver`) in sequence.

Each resolver sets the proper **status** and **message** in the HTTP response for the exceptions it takes care of. `NullPointerException` and `CustomException` are understood by none of the 3 resolvers, so no status or message is set.

So when control reaches `DefaultErrorAttributes`, it fills the HTTP response with **default values**:

```java
// DefaultErrorAttributes (servlet version)
@Override
public Map<String, Object> getErrorAttributes(WebRequest webRequest, ErrorAttributeOptions options) {
    Map<String, Object> errorAttributes = getErrorAttributes(webRequest, options.isIncluded(Include.STACK_TRACE));
    options.retainIncluded(errorAttributes);
    return errorAttributes;
}

private Map<String, Object> getErrorAttributes(WebRequest webRequest, boolean includeStackTrace) {
    Map<String, Object> errorAttributes = new LinkedHashMap<>();
    errorAttributes.put("timestamp", new Date());
    addStatus(errorAttributes, webRequest);
    addErrorDetails(errorAttributes, webRequest, includeStackTrace);
    addPath(errorAttributes, webRequest);
    return errorAttributes;
}

// BasicErrorController (the /error endpoint)
@RequestMapping
public ResponseEntity<Map<String, Object>> error(HttpServletRequest request) {
    HttpStatus status = this.getStatus(request);
    if (status == HttpStatus.NO_CONTENT) {
        return new ResponseEntity(status);
    } else {
        Map<String, Object> body = this.getErrorAttributes(request, this.getErrorAttributeOptions(request, MediaType.ALL));
        return new ResponseEntity(body, status);
    }
}
```

Output:

```http
500 Internal Server Error

{
  "timestamp": "2024-10-22T16:41:41.887+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "path": "/api/get-user"
}
```

The error attributes end up in the ResponseEntity built by `BasicErrorController.error()`. For a big application we don't want to write try/catch everywhere, which is why we use the resolvers.

---

## 6. What is DefaultErrorAttributes, and where does it fit?

In Spring Boot, **`DefaultErrorAttributes`** is the default implementation of the **`ErrorAttributes`** interface.

It is responsible for **extracting, collecting, and assembling error details into a `Map<String, Object>`** that is returned in the response body whenever an unhandled exception or error occurs (typically rendered by `BasicErrorController` at the `/error` endpoint).

### Where does it fit in the error-handling flow?

![svg](<svgs/05-error-endpoint-basicerrorcontroller-flow.svg>)

| Step | From | To | Condition |
|---|---|---|---|
| 1 | Client request | Controller | |
| 2 | Controller | HandlerExceptionResolver chain | throws an exception |
| 3 | chain | `@ExceptionHandler` / `@ControllerAdvice` handled? | **Yes** → custom error response |
| 4 | | `@ResponseStatus` / `ResponseStatusExceptionResolver` | No |
| 5 | | `DefaultHandlerExceptionResolver` | not handled |
| 6 | | `BasicErrorController` | still unhandled / forwarded to `/error` |
| 7 | `BasicErrorController` | `DefaultErrorAttributes` | calls `getErrorAttributes` → returns a map of error details |
| 8 | `BasicErrorController` | client | JSON / HTML error response |

1. If an exception isn't intercepted by `@ExceptionHandler` / `@ControllerAdvice` (or another resolver), Spring forwards the request to the global error mapping (`/error`). A resolver that only calls `response.sendError(...)` also ends up there.
2. Spring Boot's **`BasicErrorController`** handles this `/error` endpoint.
3. Instead of hard-coding which fields to send back, `BasicErrorController` asks **`ErrorAttributes`** (implemented by **`DefaultErrorAttributes`**) to extract all the metadata from the request.

### What attributes does it provide?

By default, `DefaultErrorAttributes` constructs a map containing these keys:

| Field | Description | Example |
| :--- | :--- | :--- |
| `timestamp` | Time when the error occurred | `2026-08-31T05:57:06.318+00:00` |
| `status` | HTTP status code | `404`, `500`, `400` |
| `error` | Reason phrase for the HTTP status | `"Not Found"`, `"Internal Server Error"` |
| `message` | Exception message or validation summary *(optional/configurable)* | `"User not found with id 10"` |
| `path` | The URL path that caused the error | `"/api/users/10"` |
| `errors` | List of field validation errors (if `BindingResult` exists) | `[ ... ]` |
| `trace` | Stack trace *(disabled by default in production)* | `"java.lang.NullPointerException..."` |
| `exception` | The class name of the root exception *(optional/configurable)* | `"com.example.UserNotFoundException"` |

### Key methods in `DefaultErrorAttributes`

- **`getError(WebRequest webRequest)`**: retrieves the actual `Throwable` stored as a request attribute.
- **`getErrorAttributes(WebRequest webRequest, ErrorAttributeOptions options)`**: the main entry point that builds the `Map<String, Object>` with all error details, based on which options (stack trace, message, binding errors) are enabled.

### 1. Customizing via `application.properties` / `application.yml`

You can control what `DefaultErrorAttributes` includes without writing any Java code:

```properties
# Control what is included in the error map
server.error.include-message=always          # never, always, on_param
server.error.include-binding-errors=always   # never, always, on_param
server.error.include-stacktrace=never        # never, always, on_param
server.error.include-exception=false         # true, false
```

### 2. Customizing via Java (extending `DefaultErrorAttributes`)

If you want to add custom fields (e.g. `company`, `traceId`, `serviceName`) to the default error response, extend `DefaultErrorAttributes` and register it as a `@Component`:

```java
import org.springframework.boot.web.error.ErrorAttributeOptions;
import org.springframework.boot.web.servlet.error.DefaultErrorAttributes;
import org.springframework.stereotype.Component;
import org.springframework.web.context.request.WebRequest;

import java.util.Map;

@Component
public class CustomErrorAttributes extends DefaultErrorAttributes {

    @Override
    public Map<String, Object> getErrorAttributes(WebRequest webRequest, ErrorAttributeOptions options) {
        // 1. Get default attributes from parent
        Map<String, Object> errorAttributes = super.getErrorAttributes(webRequest, options);

        // 2. Add custom fields
        errorAttributes.put("company", "MyCompany");
        errorAttributes.put("supportEmail", "support@mycompany.com");

        // 3. (Optional) Remove or modify existing fields
        errorAttributes.remove("trace");

        return errorAttributes;
    }
}
```

Sample custom response:

```json
{
  "timestamp": "2026-08-31T05:57:06.318+00:00",
  "status": 404,
  "error": "Not Found",
  "message": "No static resource api/test.",
  "path": "/api/test",
  "company": "MyCompany",
  "supportEmail": "support@mycompany.com"
}
```

### Summary

- **Role:** extracts error metadata into a key-value map.
- **Used by:** `BasicErrorController`, to build the fallback `/error` JSON response.
- **Extensible:** tweak it via `server.error.*` properties, or override it by extending `DefaultErrorAttributes`.

**So now the question is: which exceptions do `ExceptionHandlerExceptionResolver`, `ResponseStatusExceptionResolver` and `DefaultHandlerExceptionResolver` handle?**

---

## 7. Resolver 1: ExceptionHandlerExceptionResolver

Responsible for handling these annotations:
- `@ExceptionHandler`
- `@ControllerAdvice`

**Controller-level exception handling:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.getMessage(), ex.getStatus());
    }
}
```

Output:

```http
400 Bad Request

UserID is missing
```

It handles the exceptions thrown by this controller's handler methods, so there's no need for try/catch. Whenever any method in the controller throws a `CustomException`, this `@ExceptionHandler` handles it, and we control the body.

**Use case: returning an `ErrorResponse` object instead of just a message:**

```java
public class ErrorResponse {
    private Date timestamp;
    private String msg;
    private int status;

    public ErrorResponse(Date timestamp, String msg, int status) {
        this.msg = msg;
        this.status = status;
        this.timestamp = timestamp;
    }

    public Date getTimestamp() {
        return timestamp;
    }

    public String getMessage() {
        return msg;
    }

    public int getStatus() {
        return status;
    }
}
```

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<Object> handleCustomException(CustomException ex) {
        ErrorResponse errorResponse = new ErrorResponse(new Date(), ex.getMessage(), ex.getStatus().value());
        return new ResponseEntity<>(errorResponse, ex.getStatus());
    }
}
```

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-24T15:41:24.294+00:00",
  "status": 400,
  "message": "UserID is missing"
}
```

**Use case: multiple `@ExceptionHandler`s in a single controller class:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @GetMapping(path = "/get-user-history")
    public ResponseEntity<?> getUserHistory() {
        //your business logic and validations...
        throw new IllegalArgumentException("inappropriate arguments passed");
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.getMessage(), ex.getStatus());
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleCustomException(IllegalArgumentException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }
}
```

The same controller has two exception handlers.

Output for `/api/get-user`:

```http
400 Bad Request

UserID is missing
```

Output for `/api/get-user-history`:

```http
400 Bad Request

inappropriate arguments passed
```

**Use case: one `@ExceptionHandler` handling multiple exceptions:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @GetMapping(path = "/get-user-history")
    public ResponseEntity<?> getUserHistory() {
        //your business logic and validations...
        throw new IllegalArgumentException("inappropriate arguments passed");
    }

    @ExceptionHandler({CustomException.class, IllegalArgumentException.class})
    public ResponseEntity<String> handleCustomException(Exception ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.BAD_REQUEST);
    }
}
```

Both `CustomException` and `IllegalArgumentException` give bad request. Because it handles two exceptions, the parameter type is **`Exception`**, the common parent of both.

A handler can also take `HttpServletRequest` and `HttpServletResponse` as parameters, **in any order**.

**Use case: an `@ExceptionHandler` that doesn't return a ResponseEntity, letting `DefaultErrorAttributes` (via `/error`) create it:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @GetMapping(path = "/get-user-history")
    public ResponseEntity<?> getUserHistory() {
        //your business logic and validations...
        throw new IllegalArgumentException("inappropriate arguments passed");
    }

    @ExceptionHandler(CustomException.class)
    public void handleCustomException(HttpServletResponse response, CustomException ex) throws IOException {
        response.sendError(HttpStatus.BAD_REQUEST.value(), ex.message);
    }
}
```

Without the property below, `DefaultErrorAttributes` filters out the `message` field in the response.

application.properties:

```properties
server.error.include-message=always
```

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-24T15:55:07.807+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "UserID is missing",
  "path": "/api/get-user"
}
```

In this handler we don't create a ResponseEntity; we only call `sendError`. The 1st resolver handles the exception, the container forwards to `/error`, and `BasicErrorController` + `DefaultErrorAttributes` build the ResponseEntity with that status and message.

---

## 8. Global exception handling (@ControllerAdvice)

The problem with controller-level `@ExceptionHandler`:
- if multiple controllers have the same types of exceptions, we might do the same handling in multiple controllers,
- which is just **code duplication**.

```java
@ControllerAdvice
public class GlobalExceptionHandling {

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.message, ex.getStatus());
    }
}
```

Output:

```http
400 Bad Request

UserID is missing
```

(`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`, so you can return plain objects as JSON.)

![svg](<svgs/06-exceptionhandler-priority.svg>)

**What if I provide both controller-level and global-level `@ExceptionHandler`? Which one has priority?**

```java
// Controller level
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.message + ": from Controller ExceptionHandler", ex.getStatus());
    }
}

// Global level
@ControllerAdvice
public class GlobalExceptionHandling {

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.message + ": from Global ExceptionHandler", ex.getStatus());
    }
}
```

Output:

```http
400 Bad Request

UserID is missing: from Controller ExceptionHandler
```

The **controller-level handler is given priority**.

**What if two handlers can handle an exception? Which one gets priority?**

It always follows the hierarchy **from bottom to top**: first look for an exact match; if there isn't one, check its parent, and so on.

```java
// Global level with 2 handlers
@ControllerAdvice
public class GlobalExceptionHandling {

    @ExceptionHandler(CustomException.class)
    public ResponseEntity<String> handleCustomException(CustomException ex) {
        return new ResponseEntity<>(ex.message, ex.getStatus());
    }

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<String> handleRuntimeException(RuntimeException ex) {
        return new ResponseEntity<>(ex.getMessage(), HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

`CustomException` goes to `handleCustomException` (exact match); any other `RuntimeException` goes to `handleRuntimeException`.

That covers the global exception handler. Now the 2nd resolver: it handles **uncaught exceptions annotated with `@ResponseStatus`**.

---

## 9. Resolver 2: ResponseStatusExceptionResolver

Handles **uncaught** exceptions annotated with the **`@ResponseStatus`** annotation (and `ResponseStatusException`).

![svg](<svgs/07-responsestatus-on-exception-class.svg>)

**Use case 1: used on an exception class**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException("UserID is missing");
    }
}
```

```java
@ResponseStatus(HttpStatus.BAD_REQUEST)
public class CustomException extends RuntimeException {

    CustomException(String message) {
        super(message);
    }
}
```

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-25T12:50:42.453+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "UserID in missing",
  "path": "/api/get-user"
}
```

The response status is BAD_REQUEST. It's an **uncaught** exception (there's no `@ExceptionHandler` for it), so the 2nd resolver handles it. (The `message` shows because `server.error.include-message=always` is set.)

**Custom uncaught exception with a `reason` as the message:**

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException("UserID is missing");
    }
}
```

```java
@ResponseStatus(value = HttpStatus.BAD_REQUEST, reason = "Invalid Request Passed")
public class CustomException extends RuntimeException {

    HttpStatus status;

    CustomException(HttpStatus status, String message) {
        super(message);
        this.status = status;
    }
}
```

(With this constructor the controller would call `new CustomException(HttpStatus.BAD_REQUEST, "UserID is missing")`. The status from the annotation is what counts.)

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-25T13:03:50.574+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid Request Passed",
  "path": "/api/get-user"
}
```

The `reason` replaces the exception message.

> Without any annotation you can also throw `new ResponseStatusException(HttpStatus.NOT_FOUND, "User not found")`; resolver 2 handles that too.

---

## 10. @ResponseStatus on an @ExceptionHandler method: the internals

**Use case 2: used on an `@ExceptionHandler` method**

`ResponseStatusExceptionResolver` handles uncaught exceptions annotated with `@ResponseStatus`. But when `@ResponseStatus` is used **on an `@ExceptionHandler` method**, it's **not** handled by `ResponseStatusExceptionResolver`. It's handled by Spring's request-handling mechanism itself.

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.INTERNAL_SERVER_ERROR, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    @ResponseStatus(value = HttpStatus.BAD_REQUEST, reason = "Invalid Request Sent")
    public ResponseEntity<Object> handleCustomException(CustomException e) {
        return new ResponseEntity<>("you are not authorized", HttpStatus.FORBIDDEN);
    }
}
```

```java
public class CustomException extends RuntimeException {
    HttpStatus status;

    CustomException(HttpStatus status, String message) {
        super(message);
        this.status = status;
    }
}
```

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-25T14:05:53.089+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid Request Sent",
  "path": "/api/get-user"
}
```

We're setting **3 different statuses** here (500 in the exception, 400 in the annotation, 403 in the ResponseEntity). We might think the resolvers decide and the last one handles `@ResponseStatus`, so BAD_REQUEST and "Invalid Request Sent" are sent.

**But the 1st resolver handles it, creates a ResponseEntity and sends that back; it never goes to the 2nd resolver. So how does the output end up as 400?** This is handled by the Spring flow:

```java
protected ModelAndView doResolveHandlerMethodException(HttpServletRequest request,
        HttpServletResponse response, @Nullable HandlerMethod handlerMethod, Exception exception) {

    ServletInvocableHandlerMethod exceptionHandlerMethod = getExceptionHandlerMethod(handlerMethod, exception);
    if (exceptionHandlerMethod == null) {
        return null;
    }

    if (this.argumentResolvers != null) {
        exceptionHandlerMethod.setHandlerMethodArgumentResolvers(this.argumentResolvers);
    }
    if (this.returnValueHandlers != null) {
        exceptionHandlerMethod.setHandlerMethodReturnValueHandlers(this.returnValueHandlers);
    }

    ServletWebRequest webRequest = new ServletWebRequest(request, response);
    ModelAndViewContainer mavContainer = new ModelAndViewContainer();

    ArrayList<Throwable> exceptions = new ArrayList<>();
    try {
        if (logger.isDebugEnabled()) {
            logger.debug("Using @ExceptionHandler " + exceptionHandlerMethod);
        }
        // Expose causes as provided arguments as well
        Throwable exToExpose = exception;
        while (exToExpose != null) {
            exceptions.add(exToExpose);
            Throwable cause = exToExpose.getCause();
            exToExpose = (cause != exToExpose ? cause : null);
        }
        Object[] arguments = new Object[exceptions.size() + 1];
        exceptions.toArray(arguments);  // efficient arraycopy call in ArrayList
        arguments[arguments.length - 1] = handlerMethod;
        exceptionHandlerMethod.invokeAndHandle(webRequest, mavContainer, arguments);//see here it is called
    }
    ...
}
```

**`ExceptionHandlerExceptionResolver.java`** calls **`ServletInvocableHandlerMethod.java`**'s `invokeAndHandle` method via `exceptionHandlerMethod.invokeAndHandle(webRequest, mavContainer, arguments);`

```java
// ServletInvocableHandlerMethod.java
public void invokeAndHandle(ServletWebRequest webRequest, ModelAndViewContainer mavContainer,
        Object... providedArgs) throws Exception {

    Object returnValue = invokeForRequest(webRequest, mavContainer, providedArgs);
    setResponseStatus(webRequest);

    if (returnValue == null) {
        if (isRequestNotModified(webRequest) || getResponseStatus() != null || mavContainer.isRequestHandled()) {
            disableContentCachingIfNecessary(webRequest);
            mavContainer.setRequestHandled(true);
            return;
        }
    }
    else if (StringUtils.hasText(getResponseStatusReason())) {
        mavContainer.setRequestHandled(true);
        return;
    }

    mavContainer.setRequestHandled(false);
    Assert.state(this.returnValueHandlers != null, "No return value handlers");
    try {
        this.returnValueHandlers.handleReturnValue(
                returnValue, getReturnValueType(returnValue), mavContainer, webRequest);
    }
    catch (Exception ex) {
        if (logger.isTraceEnabled()) {
            logger.trace(formatErrorForReturnValue(returnValue), ex);
        }
        throw ex;
    }
}
```

So whatever you set with `@ResponseStatus` on the handler method is handled by `setResponseStatus(webRequest)`, **not by a resolver**. The response is handled by the Spring framework itself.

**Once one resolver is involved, the other resolvers are not involved.**

Here is the step-by-step breakdown of why you get **`400 Bad Request`** instead of `403 Forbidden`, and why it doesn't go to the second resolver.

![svg](<svgs/08-responsestatus-reason-short-circuit.svg>)

### 10.1 Why does it NOT go to the 2nd resolver (`ResponseStatusExceptionResolver`)?

Remember the chain sequence in `HandlerExceptionResolverComposite`:
1. **1st:** `ExceptionHandlerExceptionResolver`
2. **2nd:** `ResponseStatusExceptionResolver`
3. **3rd:** `DefaultHandlerExceptionResolver`

Because `CustomException.class` matched the `@ExceptionHandler(CustomException.class)` method, **resolver #1 successfully claimed and handled the exception**. Once a resolver successfully processes an exception, the composite stops. **It never passes control to resolver #2.**

### 10.2 So why did the `ResponseEntity` (403 Forbidden) get ignored?

```java
@ExceptionHandler(CustomException.class)
@ResponseStatus(value = HttpStatus.BAD_REQUEST, reason = "Invalid Request Sent")
public ResponseEntity<Object> handleCustomException(CustomException e) {
    return new ResponseEntity<>("you are not authorized", HttpStatus.FORBIDDEN);
}
```

When `ExceptionHandlerExceptionResolver` invokes this handler, it delegates to **`ServletInvocableHandlerMethod.java`**'s `invokeAndHandle(...)`. The exact Spring internal code, annotated:

```java
// Inside ServletInvocableHandlerMethod.java
public void invokeAndHandle(ServletWebRequest webRequest, ModelAndViewContainer mavContainer,
        Object... providedArgs) throws Exception {

    // 1. Invokes your method: returns ResponseEntity with 403 FORBIDDEN
    Object returnValue = invokeForRequest(webRequest, mavContainer, providedArgs);

    // 2. Checks @ResponseStatus annotation present on the method!
    setResponseStatus(webRequest);

    if (returnValue == null) {
        if (isRequestNotModified(webRequest) || getResponseStatus() != null || mavContainer.isRequestHandled()) {
            disableContentCachingIfNecessary(webRequest);
            mavContainer.setRequestHandled(true);
            return;
        }
    }
    // 3. THIS IS THE KEY CONDITION:
    else if (StringUtils.hasText(getResponseStatusReason())) {
        mavContainer.setRequestHandled(true);
        return; // <--- EXITS EARLY! Bypasses returnValueHandlers!
    }

    mavContainer.setRequestHandled(false);
    // 4. This writes the ResponseEntity to the HTTP response
    this.returnValueHandlers.handleReturnValue(
            returnValue, getReturnValueType(returnValue), mavContainer, webRequest);
}
```

### 10.3 Step-by-step internal execution trace

**Step 1: `invokeForRequest(...)`.** Spring executes your method:

```java
return new ResponseEntity<>("you are not authorized", HttpStatus.FORBIDDEN);
```

`returnValue` now holds the `ResponseEntity` object (`403 FORBIDDEN`).

**Step 2: `setResponseStatus(webRequest)`.** Spring inspects the `@ResponseStatus` annotation on the method:
- Since **`reason = "Invalid Request Sent"`** is present (not empty), `setResponseStatus` calls the Servlet API directly:
  ```java
  response.sendError(HttpStatus.BAD_REQUEST.value(), "Invalid Request Sent");
  ```
- This sets the HTTP status to **`400`** and commits an error state on the response.
- It also stores the string `"Invalid Request Sent"` in `this.responseStatusReason`.

**Step 3: the short-circuit (`StringUtils.hasText(getResponseStatusReason())`).** Spring checks:

```java
else if (StringUtils.hasText(getResponseStatusReason())) {
    mavContainer.setRequestHandled(true);
    return;
}
```

Because `reason` is `"Invalid Request Sent"`, this condition is **`true`**:
- it marks the request as handled: `mavContainer.setRequestHandled(true)`,
- it executes **`return;`** immediately.

**Step 4: `handleReturnValue(...)` is SKIPPED.** Because of that early `return;`, Spring **never executes** `this.returnValueHandlers.handleReturnValue(...)`. Your returned `ResponseEntity("you are not authorized", HttpStatus.FORBIDDEN)` is **completely dropped and ignored**.

**Step 5: Spring Boot default error handling takes over.** Because `response.sendError(400, "Invalid Request Sent")` was called in step 2, the servlet container forwards the request to `/error`, where `DefaultErrorAttributes` produces the final output:

```json
{
  "timestamp": "2024-10-25T14:05:53.089+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid Request Sent",
  "path": "/api/get-user"
}
```

### 🔍 Summary table: with `reason` vs without `reason`

| Case | Annotation on `@ExceptionHandler` | Return value | Result | Why? |
| :--- | :--- | :--- | :--- | :--- |
| **With `reason`** | `@ResponseStatus(HttpStatus.BAD_REQUEST, reason = "Invalid...")` | `ResponseEntity(403)` | **`400 Bad Request`** | `reason` triggers `response.sendError(...)` and an early `return`, skipping the `ResponseEntity`. |
| **Without `reason`** | `@ResponseStatus(HttpStatus.BAD_REQUEST)` *(no reason)* | `ResponseEntity(403)` | **`403 Forbidden`** | No early return; `returnValueHandlers` writes the `ResponseEntity`, overriding the status to `403`. |

> **Best-practice rule:** never mix `@ResponseStatus(reason = "...")` with a returned `ResponseEntity` in an `@ExceptionHandler` method. Return a `ResponseEntity` directly, or use `@ResponseStatus` on a `void` method, not both.

### 10.4 What if the @ExceptionHandler sets the response status and message itself?

![svg](<svgs/09-senderror-plus-responsestatus-conflict.svg>)

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.INTERNAL_SERVER_ERROR, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    @ResponseStatus(value = HttpStatus.BAD_REQUEST, reason = "Invalid Request Sent")
    public void handleCustomException(CustomException e, HttpServletResponse response) throws IOException {
        response.sendError(HttpStatus.FORBIDDEN.value(), "you are not authorized");
    }
}
```

Output:

```http
500 Internal Server Error

{
  "timestamp": "2024-10-25T14:08:14.390+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "YOUR ARE NOT AUTHORIZED",
  "path": "/api/get-user"
}
```

That's because `response.sendError` **first sets the status and message in the response and COMMITS it**. Then the method-level `@ResponseStatus` tries to do the same thing (`sendError(400, reason)`), and an exception occurs in the exception-handler resolution because we try to reset an already-committed status.

Here we're not returning a ResponseEntity; we're writing the status and message straight into the response. `CustomException` is caught by the 1st resolver, which sets FORBIDDEN and commits. Then, as per Spring, BAD_REQUEST is applied and committed again on a response that's already committed. You cannot commit twice, so the result is Internal Server Error.

So it's advisable **not to use `@ExceptionHandler` and `@ResponseStatus` together**, to avoid confusion. If you have to, use them like this:

```java
@RestController
@RequestMapping(value = "/api/")
public class UserController {

    @GetMapping(path = "/get-user")
    public ResponseEntity<?> getUser() {
        //your business logic and validations...
        throw new CustomException(HttpStatus.INTERNAL_SERVER_ERROR, "UserID is missing");
    }

    @ExceptionHandler(CustomException.class)
    @ResponseStatus(value = HttpStatus.BAD_REQUEST, reason = "Invalid Request Sent")
    public void handleCustomException(CustomException e) {
        //do nothing here
    }
}
```

Output:

```http
400 Bad Request

{
  "timestamp": "2024-10-25T14:14:52.389+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "Invalid Request Sent",
  "path": "/api/get-user"
}
```

**Either the handler sets the response status, or the annotation does, not both.** The 3rd resolver is the default one.

---

## 11. Resolver 3: DefaultHandlerExceptionResolver

Handles **Spring framework–related exceptions only**, like method not supported, `NoResourceFound`, etc.

### 📌 What is `DefaultHandlerExceptionResolver`?

`DefaultHandlerExceptionResolver` is the **3rd and final built-in resolver** in the Spring MVC exception-resolution chain run by `HandlerExceptionResolverComposite`.

If an exception occurs and:
1. `ExceptionHandlerExceptionResolver` cannot resolve it (no `@ExceptionHandler` defined),
2. `ResponseStatusExceptionResolver` cannot resolve it (no `@ResponseStatus` / `ResponseStatusException`),
3. ➡️ then **`DefaultHandlerExceptionResolver`** takes over.

Its main responsibility is to catch **Spring MVC framework-level standard exceptions** (routing issues, HTTP method mismatch, missing parameters, validation errors, malformed request bodies, etc.) and convert them into the appropriate **HTTP status codes** (RFC standards).

### ⚙️ How it works internally

`DefaultHandlerExceptionResolver` extends `AbstractHandlerExceptionResolver` and implements `doResolveException(...)`:

```java
// Inside DefaultHandlerExceptionResolver.java (Spring Framework)
@Override
@Nullable
protected ModelAndView doResolveException(
        HttpServletRequest request, HttpServletResponse response,
        @Nullable Object handler, Exception ex) {

    try {
        if (ex instanceof HttpRequestMethodNotSupportedException subEx) {
            return handleHttpRequestMethodNotSupported(subEx, request, response, handler);
        }
        else if (ex instanceof HttpMediaTypeNotSupportedException subEx) {
            return handleHttpMediaTypeNotSupported(subEx, request, response, handler);
        }
        else if (ex instanceof HttpMediaTypeNotAcceptableException subEx) {
            return handleHttpMediaTypeNotAcceptable(subEx, request, response, handler);
        }
        else if (ex instanceof MissingPathVariableException subEx) {
            return handleMissingPathVariable(subEx, request, response, handler);
        }
        else if (ex instanceof MissingServletRequestParameterException subEx) {
            return handleMissingServletRequestParameter(subEx, request, response, handler);
        }
        else if (ex instanceof HttpMessageNotReadableException subEx) {
            return handleHttpMessageNotReadable(subEx, request, response, handler);
        }
        else if (ex instanceof MethodArgumentNotValidException subEx) {
            return handleMethodArgumentNotValidException(subEx, request, response, handler);
        }
        else if (ex instanceof NoResourceFoundException subEx) { // Spring Boot 3 / Spring 6+
            return handleNoResourceFoundException(subEx, request, response, handler);
        }
        // ... other spring exceptions ...
    }
    catch (Exception handlerEx) {
        logger.warn("Handling of [" + ex.getClass().getName() + "] resulted in Exception", handlerEx);
    }
    return null; // Returns null if exception is not a standard Spring MVC exception
}
```

#### Key highlights of its execution
1. **`response.sendError(statusCode, message)`**: inside the handler methods, it calls `response.sendError(...)` to set the HTTP status (e.g. `405`, `400`, `415`, `404`).
2. **Returns an empty `new ModelAndView()`**: this tells Spring *"this exception has been handled; don't forward it to later resolvers or treat it as an unhandled 500 server error."* (Because `sendError` was called, the container still renders the body via `/error`.)
3. **Sets required headers**: e.g. on a `405 Method Not Allowed` it automatically sets the `Allow` header with the supported HTTP methods (e.g. `Allow: GET, HEAD`).

### 📋 Standard exceptions handled and their status codes

![svg](<svgs/10-defaulthandlerexceptionresolver-mapping.svg>)

| Standard Spring exception | HTTP status code | Reason / when it occurs |
| :--- | :--- | :--- |
| `HttpRequestMethodNotSupportedException` | **405 Method Not Allowed** | When a `POST` request is sent to a `@GetMapping` endpoint. |
| `HttpMediaTypeNotSupportedException` | **415 Unsupported Media Type** | When sending `Content-Type: text/plain` to an endpoint expecting `application/json`. |
| `HttpMediaTypeNotAcceptableException` | **406 Not Acceptable** | When the client requests `Accept: application/xml` but the controller can only produce JSON. |
| `MissingPathVariableException` | **500 Internal Server Error** | Missing URI template variable in `@PathVariable`. |
| `MissingServletRequestParameterException` | **400 Bad Request** | Required `@RequestParam` is missing in the query parameters. |
| `TypeMismatchException` / `MethodArgumentTypeMismatchException` | **400 Bad Request** | Path variable / param type mismatch (e.g. sending `"abc"` for `int id`). |
| `HttpMessageNotReadableException` | **400 Bad Request** | Request body JSON is invalid / malformed JSON syntax. |
| `MethodArgumentNotValidException` | **400 Bad Request** | Validation failed on a `@Valid` / `@Validated` payload. |
| `NoHandlerFoundException` / `NoResourceFoundException` | **404 Not Found** | No controller mapped to the requested URL path, or static resource not found. |
| `AsyncRequestTimeoutException` | **503 Service Unavailable** | Asynchronous request processing timed out. |

### 🧪 Practical examples

#### Example 1: `HttpRequestMethodNotSupportedException` (405 Method Not Allowed)

```java
@RestController
@RequestMapping("/api")
public class UserController {

    @GetMapping("/users")
    public String getUser() {
        return "User details";
    }
}
```

**Client request:**

```http
POST http://localhost:8080/api/users
```

**Output handled by `DefaultHandlerExceptionResolver`:**

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET
Content-Type: application/json

{
  "timestamp": "2024-10-25T15:20:10.123+00:00",
  "status": 405,
  "error": "Method Not Allowed",
  "message": "Request method 'POST' is not supported",
  "path": "/api/users"
}
```

#### Example 2: `HttpMessageNotReadableException` (400 Bad Request)

```java
@RestController
@RequestMapping("/api")
public class UserController {

    @PostMapping("/users")
    public String createUser(@RequestBody UserDTO user) {
        return "User created";
    }
}
```

**Client request (malformed JSON, missing closing bracket):**

```http
POST http://localhost:8080/api/users
Content-Type: application/json

{
  "name": "John"
```

**Output handled by `DefaultHandlerExceptionResolver`:**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "timestamp": "2024-10-25T15:25:40.456+00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "JSON parse error: Unexpected end-of-input...",
  "path": "/api/users"
}
```

### 💡 Customizing `DefaultHandlerExceptionResolver` with `ResponseEntityExceptionHandler`

When using `@ControllerAdvice`, Spring provides an abstract helper base class called **`ResponseEntityExceptionHandler`**.

It contains pre-built `@ExceptionHandler` methods for all the exceptions handled by `DefaultHandlerExceptionResolver`. You override specific methods to customize the JSON error body without rewriting boilerplate code:

```java
@ControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    // Overriding standard Spring MVC exception handling
    @Override
    protected ResponseEntity<Object> handleHttpRequestMethodNotSupported(
            HttpRequestMethodNotSupportedException ex,
            HttpHeaders headers,
            HttpStatusCode status,
            WebRequest request) {

        CustomErrorResponse customError = new CustomErrorResponse(
                HttpStatus.METHOD_NOT_ALLOWED.value(),
                "This HTTP method is not allowed on this endpoint. Supported: " + ex.getSupportedHttpMethods()
        );
        return new ResponseEntity<>(customError, headers, status);
    }
}
```

Because this is an `@ExceptionHandler` (resolver 1), these exceptions no longer reach resolver 3. In Spring 6 / Boot 3 the defaults return RFC 7807 **`ProblemDetail`** bodies (`spring.mvc.problemdetails.enabled=true` to use them globally).

---

## 12. Key points

- Exception → `DispatcherServlet` → `HandlerExceptionResolverComposite` → **1. `ExceptionHandlerExceptionResolver`** (`@ExceptionHandler`, `@ControllerAdvice`) → **2. `ResponseStatusExceptionResolver`** (`@ResponseStatus`, `ResponseStatusException`) → **3. `DefaultHandlerExceptionResolver`** (Spring MVC exceptions). The first one that handles it wins.
- Unhandled exception, or `sendError(...)` → forward to `/error` → `BasicErrorController` + `DefaultErrorAttributes` → default **500** if nothing set the status.
- Whoever **creates the ResponseEntity** decides the status and body. A custom `status` field in your exception means nothing to Spring.
- Priority: controller-level `@ExceptionHandler` > `@ControllerAdvice`; the most specific exception type wins.
- `@ResponseStatus(reason)` on an `@ExceptionHandler` method → `sendError` + early return, so a returned `ResponseEntity` is ignored. Never mix them; and don't call `sendError` yourself plus use `@ResponseStatus` (double commit → 500).
- Control the default error body with `server.error.include-message / include-binding-errors / include-stacktrace / include-exception`, or extend `DefaultErrorAttributes`.
- Production pattern: one `@RestControllerAdvice` (optionally extending `ResponseEntityExceptionHandler`) with handlers for your business exceptions + a catch-all `Exception` → a clean, consistent `ErrorResponse` / `ProblemDetail`.

---

## 13. Interview questions

**Q1. Walk through what Spring does when a controller throws an exception.**
DispatcherServlet catches it and calls `HandlerExceptionResolverComposite`, which tries `ExceptionHandlerExceptionResolver`, then `ResponseStatusExceptionResolver`, then `DefaultHandlerExceptionResolver`. The first resolver returning a non-null `ModelAndView` stops the chain. If none handles it (or a resolver only called `sendError`), the container forwards to `/error`, where `BasicErrorController` builds the response using `DefaultErrorAttributes`.

**Q2. I throw a custom exception with a 400 status field, but the client gets 500. Why?**
Spring doesn't know about your field. No resolver handles the exception, so `/error` → `DefaultErrorAttributes.determineHttpStatus()` finds no `ResponseStatusException` and no `@ResponseStatus`, and falls back to 500. Fix it with an `@ExceptionHandler`, `@ResponseStatus` on the class, or by extending `ResponseStatusException`.

**Q3. @ExceptionHandler vs @ControllerAdvice?**
`@ExceptionHandler` methods inside a controller apply only to that controller. Put them in a `@ControllerAdvice` / `@RestControllerAdvice` class to apply them globally (optionally scoped by `basePackages`, `assignableTypes` or `annotations`).

**Q4. Both a controller-level and a global handler match. Which runs?**
The controller-level one. Among several matching handlers, the closest exception type in the hierarchy wins (exact class before parent classes). Among several advice classes, `@Order` / `Ordered` decides.

**Q5. What does @ResponseStatus do on an exception class vs on a handler method?**
On the exception class: when it's thrown uncaught, `ResponseStatusExceptionResolver` calls `sendError(status, reason or message)`. On an `@ExceptionHandler` method: `ServletInvocableHandlerMethod.setResponseStatus` applies it; with a `reason` it calls `sendError` and returns early, ignoring any returned body.

**Q6. Why does `@ResponseStatus(BAD_REQUEST, reason="…")` + `return ResponseEntity(403)` give 400?**
`setResponseStatus` calls `sendError(400, reason)`, then `invokeAndHandle` sees a non-empty reason, marks the request handled and returns before `handleReturnValue`. The `ResponseEntity` is never written, and `/error` renders the 400 body. Without a reason, the `ResponseEntity`'s 403 wins.

**Q7. What is DefaultErrorAttributes, and how do you customize the error JSON?**
It's the `ErrorAttributes` implementation that builds the map (`timestamp`, `status`, `error`, `message`, `path`, `errors`, `trace`, `exception`) used by `BasicErrorController`. Customize it with `server.error.include-*` properties, or a `@Component` that extends `DefaultErrorAttributes` and overrides `getErrorAttributes`.

**Q8. Why is `message` missing from the default error response?**
`server.error.include-message` defaults to `never` (so internal messages don't leak). Set it to `always` or `on_param` (`?message=true`), and likewise `include-binding-errors` for validation details.

**Q9. Which exceptions does DefaultHandlerExceptionResolver handle?**
Standard Spring MVC exceptions: 405 method not supported, 415/406 media type, 400 for missing parameters / type mismatch / unreadable body / validation failures, 404 no handler/resource, 503 async timeout, 500 missing path variable. It calls `sendError` and returns an empty `ModelAndView`.

**Q10. What is ResponseEntityExceptionHandler for?**
It's a base class for `@ControllerAdvice` with ready `@ExceptionHandler` methods for all those standard exceptions. Override `handleMethodArgumentNotValid`, `handleHttpRequestMethodNotSupported` etc. to return your own body, typically a `ProblemDetail` in Spring 6.

**Q11. ResponseStatusException vs a custom exception annotated with @ResponseStatus?**
`ResponseStatusException` is thrown with the status and reason at runtime (flexible, no new class). `@ResponseStatus` fixes the status per exception class (cleaner domain exceptions). Both are handled by `ResponseStatusExceptionResolver`. For a consistent API body, a global `@RestControllerAdvice` is usually preferred.

**Q12. How do you handle validation errors (@Valid) nicely?**
Catch `MethodArgumentNotValidException` (body) and `ConstraintViolationException` / `HandlerMethodValidationException` (params) in a `@RestControllerAdvice`, and map `getBindingResult().getFieldErrors()` to `{ field: message }` with status 400 (or a `ProblemDetail` with an `errors` property).

**Q13. What happens to exceptions thrown in filters (e.g. Spring Security) or before DispatcherServlet?**
`@ControllerAdvice` doesn't see them: resolvers only run inside DispatcherServlet. Filters handle them themselves (Security's `AuthenticationEntryPoint` / `AccessDeniedHandler`), or the container forwards to `/error`. To route them to your advice, delegate to `HandlerExceptionResolver` from the filter.

**Q14. Should you expose stack traces or exception messages to clients?**
No. Keep `include-stacktrace=never`, log the full exception server-side with a correlation id, and return a sanitized message. Messages can leak SQL, class names or internal state.
