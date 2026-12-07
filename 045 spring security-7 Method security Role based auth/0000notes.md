# Spring Security 7: Method Security (Role-Based Authorization)

- We have already covered the different types of authentication (form login, Basic, JWT, OAuth2).
- Along with that, we also covered how to do **authorization at the Security Filter layer** itself:

```java
http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/users").hasRole("USER")
        .anyRequest().authenticated())
    .formLogin(Customizer.withDefaults());
```

- But a large application can have **100s of APIs**. Managing every role inside the Security Filter config becomes hard to maintain and does not scale.

That's where **annotation-based "Role Based Authorization"** comes into the picture. These annotations go **on the controller (or service) methods themselves**.

![Filter level vs method level authorization](svgs/01-filter-vs-method-level-authorization.svg)

### Recap: how the Authentication object reaches the controller

From the Basic Auth chapter, this is the full flow:

1. `BasicAuthenticationFilter` **decodes the Authorization header**.
2. It creates the `Authentication` object and passes it to the `AuthenticationManager`. At this point it is still unauthenticated:
   `UsernamePasswordAuthenticationToken [Principal=user, Credentials=[PROTECTED], Authenticated=false, Details=null, Granted Authorities=[]]`
3. `AuthenticationManager` (default implementation: `ProviderManager`) **delegates** authentication to an `AuthenticationProvider` (`DaoAuthenticationProvider`, which handles username/password).
4. The incoming raw password is **hashed** using the `PasswordEncoder`.
5. The provider fetches UserDetails (username, password, roles, etc.) from the `UserDetailsService` interface. The implementation is either `InMemoryUserDetailsManager` (users kept in memory) or `JdbcUserDetailsManager` (users in a DB).
6. It **validates** the incoming username and hashed password against the stored username and hashed password.
7. It returns an **updated** `Authentication` object.
8. The fully authenticated object goes back to the filter:
   `UsernamePasswordAuthenticationToken [Principal=...User [Username=user, Password=[PROTECTED], Enabled=true, AccountNonExpired=true, CredentialsNonExpired=true, AccountNonLocked=true, Granted Authorities=[ROLE_ADMIN]], Credentials=[PROTECTED], Authenticated=true, Details=WebAuthenticationDetails [RemoteIpAddress=0:0:0:0:0:0:0:1, SessionId=null], Granted Authorities=[ROLE_ADMIN]]`
9. The filter **saves** the Authentication object in the `SecurityContext` (inside `SecurityContextHolder`). Then `AuthorizationFilter` runs.

The request path is: Request → Tomcat (servlet container) → Filter chain (Filter1 … Security Filter Chain … Filter n) → DispatcherServlet (servlets) → **Interceptors** → Controller.

Because the authenticated `Authentication` object is available all the way to the controller, **we can do authorization right at the method** using it.

![Request journey from filters to @PreAuthorize](svgs/02-request-journey-to-method-security.svg)

### Two main annotations

| Annotation | When it runs | Intercepted by |
|---|---|---|
| `@PreAuthorize` | Authorization **before** the API (method) executes | `AuthorizationManagerBeforeMethodInterceptor` |
| `@PostAuthorize` | Authorization **after** the API executes, but **before** the response is sent back to the user | `AuthorizationManagerAfterMethodInterceptor` |

![@PreAuthorize vs @PostAuthorize](svgs/03-preauthorize-vs-postauthorize.svg)

---

## Dynamic user creation (already seen) + permissions

**One user can have ONE role** (like `ROLE_ADMIN` or `ROLE_USER`) but **MANY permissions** (like `ORDER_READ`, `SALES_DELETE`, …). Permissions give more granular control.

### Entity: `UserLoginEntity`

```java
@Entity
@Table(name = "user_login")
public class UserLoginEntity implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String username;

    @Column(nullable = false)
    private String password;

    private String role; // e.g., "ROLE_USER" or "ROLE_ADMIN"

    @OneToMany(cascade = CascadeType.ALL, fetch = FetchType.EAGER)
    private List<UserPermissionEntity> permissions = new ArrayList<>();

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        Set<GrantedAuthority> authorities = new HashSet<>();

        authorities.add(new SimpleGrantedAuthority(role));

        permissions.forEach(permission ->
                authorities.add(new SimpleGrantedAuthority(permission.getName())));

        return authorities;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    // getters / setters (getId() is needed later for authentication.principal.id)
}
```

> **Why `FetchType.EAGER`?** `getAuthorities()` is called by Spring Security after the repository call has finished. With LAZY loading, you would get a `LazyInitializationException` there.

### Entity: `UserPermissionEntity`

```java
@Entity
@Table(name = "user_permission")
public class UserPermissionEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name; // e.g., ORDER_READ, SALES_READ

    // getters and setters
}
```

![Tables: user_login, join table, user_permission](svgs/04-user-role-permission-tables.svg)

> **Note:** a unidirectional `@OneToMany` without `@JoinColumn` makes Hibernate create a third **join table**, `user_login_permissions`. Add `@JoinColumn(name = "user_id")` if you want the FK directly inside `user_permission`.

### Controller (register user)

```java
@RestController
public class UserLoginController {

    @Autowired
    UserLoginEntityService userLoginEntityService;

    @Autowired
    PasswordEncoder passwordEncoder;

    @PostMapping("/user-login")
    public ResponseEntity<String> login(@RequestBody UserLoginEntity userLoginEntity) {
        // Hash the password before saving
        userLoginEntity.setPassword(passwordEncoder.encode(userLoginEntity.getPassword()));
        userLoginEntityService.save(userLoginEntity);
        return ResponseEntity.ok("User registered successfully!");
    }
}
```

### Service (also our `UserDetailsService`)

```java
@Service
public class UserLoginEntityService implements UserDetailsService {

    @Autowired
    private UserLoginEntityRepository userLoginEntityRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userLoginEntityRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("user not found"));
    }

    public UserDetails save(UserLoginEntity userLoginEntity) {
        return userLoginEntityRepository.save(userLoginEntity);
    }
}
```

### Repository

```java
@Repository
public interface UserLoginEntityRepository extends JpaRepository<UserLoginEntity, Long> {
    Optional<UserLoginEntity> findByUsername(String username);
}
```

### Security config: **enable method security**

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true) // without this, @PreAuthorize / @PostAuthorize are IGNORED
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                        .requestMatchers("/user-login").permitAll()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())
                .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

> `prePostEnabled` is already `true` by default with `@EnableMethodSecurity` (Spring Security 6+). Writing it out is just explicit. The old `@EnableGlobalMethodSecurity` is deprecated.

Notice that the filter layer only says "authenticated". The **fine-grained rules now live in the controllers**:

```java
@RestController
@RequestMapping("/api")
public class OrderController {

    @GetMapping("/orders")
    @PreAuthorize("hasRole('USER') and hasAuthority('ORDER_READ')")
    public ResponseEntity<String> readOrders() {
        return ResponseEntity.ok("All orders has been fetched successfully");
    }
}
```

```java
@RestController
@RequestMapping("/api")
public class SalesController {

    @GetMapping("/sales")
    @PreAuthorize("hasAuthority('SALES_READ')")
    public ResponseEntity<String> readSalesDetails() {
        return ResponseEntity.ok("All Sales details has been fetched successfully");
    }
}
```

### Try it in Postman

**1. Create user:** `POST localhost:8080/user-login`, raw JSON body:

```json
{
  "username": "sj",
  "password": "123",
  "role": "ROLE_USER",
  "permissions": [
    { "name": "ORDER_READ" }
  ]
}
```
Response: `User registered successfully!`

**2. `GET localhost:8080/api/orders`** with Authorization → Basic Auth → username `sj`, password `123`.
Response `200`: `All orders has been fetched successfully`

The user we created has both `ROLE_USER` and `ORDER_READ`, so the API executed successfully.

**3. `GET localhost:8080/api/sales`** with the same credentials. This user does **not** have `SALES_READ`, so the request is rejected:

```json
{
  "timestamp": "2025-04-24T05:57:42.823+00:00",
  "status": 403,
  "error": "Forbidden",
  "path": "/api/sales"
}
```

![/orders OK vs /sales 403](svgs/05-orders-ok-vs-sales-forbidden.svg)

> **401 vs 403:** 401 means "I don't know who you are" (bad or missing credentials, decided in the filters). 403 means "I know who you are, but you are not allowed" (decided here, by the method interceptor).

---

## `hasRole` vs `hasAuthority`

Both are treated the same way. The only difference is that **`hasRole` prepends `"ROLE_"`** before comparing.

### SecurityExpressionRoot.java

```java
private String defaultRolePrefix = "ROLE_";

public final boolean hasAuthority(String authority) {
    return hasAnyAuthority(authority);
}

public final boolean hasAnyAuthority(String... authorities) {
    return hasAnyAuthorityName(null, authorities);        // no prefix
}

public final boolean hasRole(String role) {
    return hasAnyRole(role);
}

public final boolean hasAnyRole(String... roles) {
    return hasAnyAuthorityName(this.defaultRolePrefix, roles);   // "ROLE_" prefix
}

private boolean hasAnyAuthorityName(String prefix, String... roles) {
    Set<String> roleSet = getAuthoritySet();
    for (String role : roles) {
        String defaultedRole = getRoleWithDefaultPrefix(prefix, role);
        if (roleSet.contains(defaultedRole)) {
            return true;
        }
    }
    return false;
}
```

![hasRole vs hasAuthority](svgs/06-hasrole-vs-hasauthority.svg)

---

## How does the authorization run *before* the controller method?

Because of **INTERCEPTORS** (Spring AOP proxies around the bean):

Tomcat → Filters → DispatcherServlet → **Interceptors** → Controller

The `@PreAuthorize` annotation is intercepted by **`AuthorizationManagerBeforeMethodInterceptor`**.

(What interceptors are, how they work, and how they differ from filters were covered in depth in earlier chapters.)

The expression inside `@PreAuthorize` is written in **SpEL (Spring Expression Language)**. `SpelExpressionParser` compiles these strings. The high-level flow inside the interceptor is:

1. **Reads the String** from the annotation: `"hasRole('USER') and hasAuthority('ORDER_READ')"`.
2. **Parses it with `SpelExpressionParser`**, which converts the String into an **AST (Abstract Syntax Tree)**. In the debugger, `ast = OpAnd` (operatorName = "and", startPos = 16, endPos = 19) has 2 children:
   - `MethodReference name="hasRole"` (startPos 0, endPos 7)
   - `MethodReference name="hasAuthority"` (startPos 20, endPos 32)
3. **Resolves the expression**: the references found in it are resolved against `SecurityExpressionRoot` (which holds the `Authentication`).
4. **Validates the result** and decides whether to invoke the method or not.

`OpAnd.java` short-circuits:

```java
@Override
public TypedValue getValueInternal(ExpressionState state) throws EvaluationException {
    if (!getBooleanValue(state, getLeftOperand())) {
        // no need to evaluate right operand
        return BooleanTypedValue.FALSE;
    }
    return BooleanTypedValue.forValue(getBooleanValue(state, getRightOperand()));
}
```

![Interceptor + SpEL evaluation](svgs/07-interceptor-spel-evaluation.svg)

### More SpEL operators

| Operator | Description | Example |
|---|---|---|
| `and` | Logical AND | `hasRole('ADMIN') and hasAuthority('READ')` |
| `or` | Logical OR | `hasRole('ADMIN') or hasRole('USER')` |
| `not` | Logical NOT | `not hasRole('ADMIN')` |
| `!` | Also logical NOT | `!hasAuthority('DELETE')` |

**Relational operators**

| Operator | Description | Example |
|---|---|---|
| `==` | Equal | `#value == 15` |
| `!=` | Not equal | `#value != 15` |
| `<` | Less than | `#value < 100` |
| `>` | Greater than | `#value > 100` |
| `<=` | Less than or equal | `#value <= 15` |
| `>=` | Greater than or equal | `#value >= 90` |

Using a **method parameter** (`#id`) together with the logged-in principal:

```java
@PreAuthorize("#id == authentication.principal.id")
@GetMapping("/users/{id}")
public User fetchUserDetails(@PathVariable Long id) {
    return userServiceObject.fetchUserDetails(id);
}
```

Evaluating `authentication.getPrincipal()` in the debugger gives our own `UserLoginEntity`: `id = 2`, `username = "rj"`, `password = "$2a$10$KO0YOsEqdl79w5dPe7EnuOnZhwFwSr8.9wP.eVinhqo97rOYJVaRS…"`, `role = "ROLE_USER"`, `permissions = PersistentBag size = 1`. That is why `principal.id` works: the principal is whatever `UserDetails` object `loadUserByUsername` returned.

![SpEL operators](svgs/08-spel-operators.svg)

---

## @PostAuthorize

- It does authorization **after** the API executes but **before** sending the response back to the user.
- **`AuthorizationManagerAfterMethodInterceptor`** is the one that intercepts the `@PostAuthorize` annotation.
- The return value of the method is available in SpEL as **`returnObject`**.

### Let's see with an example

Created 2 users with `POST localhost:8080/user-login`:

```json
{ "username": "a_user", "password": "123", "role": "ROLE_USER", "permissions": [ { "name": "ORDER_READ" } ] }
```
```json
{ "username": "b_user", "password": "123", "role": "ROLE_USER", "permissions": [ { "name": "ORDER_READ" } ] }
```
Both responses: `User registered successfully!`

`SELECT * FROM USER_LOGIN;` (2 rows, 6 ms)

| ID | PASSWORD | ROLE | USERNAME |
|---|---|---|---|
| 1 | `$2a$10$oLOsKKtsbEsC63.MmGuNbO2CYqN8kvcCZW8/fwMvBB0p6mtKnQZ5u` | ROLE_USER | a_user |
| 2 | `$2a$10$Eb/CtlSeC0uUpTd09iyTUOcXDjdKTNiX.9C6CjZj2zZ9L2Ol0YW.m` | ROLE_USER | b_user |

```java
@RestController
@RequestMapping("/api")
public class OrderController {

    @GetMapping("/orders")
    @PreAuthorize("hasRole('USER') and hasAuthority('ORDER_READ')")
    @PostAuthorize("returnObject.userID == authentication.principal.id")
    public OrderDTO readOrders() {
        OrderDTO orderDTO = new OrderDTO();
        orderDTO.userID = 1l; // hardcoding for now
        orderDTO.orderID = 10000l;
        return orderDTO;
    }
}
```

For testing, the user ID is hardcoded to the userID of **"a_user"** (1).

The returned `OrderDTO` is available as `returnObject`. Before the response goes out, we check whether the order being returned actually belongs to the logged-in user.

Now invoke this API (`GET localhost:8080/api/orders`, Basic Auth) with **"b_user"** credentials. `@PreAuthorize` passes, but `returnObject.userID (1) != principal.id (2)`:

```json
{
  "timestamp": "2025-04-24T10:31:41.797+00:00",
  "status": 403,
  "error": "Forbidden",
  "path": "/api/orders"
}
```

Now invoke it with **"a_user"** credentials. `1 == 1`, so the response goes through:

```json
{
  "userID": 1,
  "orderID": 10000
}
```

![@PostAuthorize returnObject example](svgs/09-postauthorize-returnobject-example.svg)

> ⚠ With `@PostAuthorize` the method **has already run**. If it wrote to the DB or sent an email, that already happened (unless a transaction rolls back). Use it for **read** operations. For writes, check ownership in `@PreAuthorize` using the arguments.

---

## More examples

![Method security annotation toolbox](svgs/10-method-security-annotation-family.svg)

### 1. `hasAnyRole` / `hasAnyAuthority`

```java
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")              // ROLE_ADMIN or ROLE_MANAGER
@DeleteMapping("/orders/{id}")
public void deleteOrder(@PathVariable Long id) { ... }

@PreAuthorize("hasAnyAuthority('ORDER_READ', 'ORDER_WRITE')")
@GetMapping("/orders/{id}")
public OrderDTO getOrder(@PathVariable Long id) { ... }
```

### 2. Using method arguments (`#name`)

```java
// a user can update only their own profile, but an admin can update anyone's
@PreAuthorize("#username == authentication.name or hasRole('ADMIN')")
@PutMapping("/users/{username}")
public void updateProfile(@PathVariable String username, @RequestBody ProfileDto dto) { ... }

// combine with relational operators
@PreAuthorize("hasAuthority('REFUND') and #amount <= 5000")
@PostMapping("/refund")
public void refund(@RequestParam Long orderId, @RequestParam double amount) { ... }
```

> `#username` needs the parameter name at runtime. Spring Boot compiles with `-parameters` by default. Otherwise use `@P("username")` or `@Param`.

### 3. Other built-in expressions

| Expression | Meaning |
|---|---|
| `isAuthenticated()` | any logged-in user |
| `isAnonymous()` | not logged in |
| `permitAll()` / `denyAll()` | always true / always false |
| `isFullyAuthenticated()` | logged in, not via remember-me |
| `authentication` / `principal` | the Authentication / its principal |
| `authentication.name` | the username |

### 4. Custom bean in SpEL (keeps complex rules out of strings)

```java
@Component("orderSecurity")
public class OrderSecurity {
    @Autowired OrderRepository orderRepository;

    public boolean isOwner(Long orderId, Authentication auth) {
        UserLoginEntity user = (UserLoginEntity) auth.getPrincipal();
        return orderRepository.findById(orderId)
                .map(o -> o.getUserId().equals(user.getId()))
                .orElse(false);
    }
}

@PreAuthorize("@orderSecurity.isOwner(#orderId, authentication)")
@GetMapping("/orders/{orderId}")
public OrderDTO getOrder(@PathVariable Long orderId) { ... }
```

### 5. `@PreFilter` / `@PostFilter` (filter collections)

```java
// returns only orders owned by the caller (admins see everything)
@PostFilter("filterObject.userID == authentication.principal.id or hasRole('ADMIN')")
@GetMapping("/orders/all")
public List<OrderDTO> allOrders() {
    return orderService.findAll();   // must return a MUTABLE collection
}

// removes elements from the incoming list before the method runs
@PreFilter("filterObject.userID == authentication.principal.id")
@PostMapping("/orders/bulk")
public void saveAll(@RequestBody List<OrderDTO> orders) { ... }
```

> `@PostFilter` filters in memory **after** loading everything. For big tables, filter in the DB query instead.

### 6. `@Secured` and `@RolesAllowed` (no SpEL)

```java
@EnableMethodSecurity(securedEnabled = true, jsr250Enabled = true)

@Secured("ROLE_ADMIN")                 // full authority name, no SpEL
public void adminOnly() { ... }

@RolesAllowed({"ADMIN", "MANAGER"})    // JSR-250 (jakarta.annotation.security), ROLE_ prefix added
public void managers() { ... }
```

### 7. Annotation on the class = applies to every method

```java
@RestController
@RequestMapping("/admin")
@PreAuthorize("hasRole('ADMIN')")      // every endpoint in this class
public class AdminController {

    @GetMapping("/stats")
    public Stats stats() { ... }

    @PreAuthorize("hasRole('SUPER_ADMIN')")   // method-level annotation overrides the class one
    @DeleteMapping("/purge")
    public void purge() { ... }
}
```

### 8. Meta-annotation (reuse an expression)

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasRole('USER') and hasAuthority('ORDER_READ')")
public @interface CanReadOrders { }

@CanReadOrders
@GetMapping("/orders")
public ResponseEntity<String> readOrders() { ... }
```

### 9. Role hierarchy (ADMIN automatically gets everything USER has)

```java
@Bean
static RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.fromHierarchy("""
            ROLE_ADMIN > ROLE_MANAGER
            ROLE_MANAGER > ROLE_USER
            """);
}
// now @PreAuthorize("hasRole('USER')") also passes for an ADMIN
```

### 10. Method security on the service layer

```java
@Service
public class PaymentService {
    @PreAuthorize("hasAuthority('PAYMENT_APPROVE')")
    public void approve(Long paymentId) { ... }   // protected no matter which controller/job calls it
}
```

> ⚠ **Self-invocation is NOT secured.** If `methodA()` in the same class calls `this.approve()`, the call skips the proxy, so no check happens. The same rule applies to `@Transactional`. Also, annotations on `private` methods are ignored.

### 11. Custom 403 response

```java
@RestControllerAdvice
public class SecurityExceptionHandler {
    @ExceptionHandler(AccessDeniedException.class)   // org.springframework.security.access
    public ResponseEntity<Map<String, Object>> denied(AccessDeniedException ex) {
        return ResponseEntity.status(HttpStatus.FORBIDDEN)
                .body(Map.of("status", 403, "message", "You don't have permission for this action"));
    }
}
```

Method-security exceptions are thrown inside the DispatcherServlet, so `@RestControllerAdvice` can catch them. Without it, `ExceptionTranslationFilter` turns them into the default 403. Filter-level denials go to the `AccessDeniedHandler` configured in `http.exceptionHandling(...)`.

### 12. Testing

```java
@SpringBootTest
@AutoConfigureMockMvc
class OrderControllerTest {
    @Autowired MockMvc mvc;

    @Test
    @WithMockUser(username = "sj", authorities = {"ROLE_USER", "ORDER_READ"})
    void ordersAllowed() throws Exception {
        mvc.perform(get("/api/orders")).andExpect(status().isOk());
    }

    @Test
    @WithMockUser(authorities = {"ROLE_USER", "ORDER_READ"})
    void salesForbidden() throws Exception {
        mvc.perform(get("/api/sales")).andExpect(status().isForbidden());
    }
}
```

> Note: `roles` and `authorities` cannot be combined in `@WithMockUser` (it throws `IllegalStateException`). When you need permissions, use `authorities` only and list `ROLE_USER` explicitly (as above). For tests that use `principal.id`, use `@WithUserDetails("a_user")` so the real `UserLoginEntity` is loaded.

---

## Key points

- Filter-level rules (`requestMatchers`) are good for **coarse** URL rules. Method security (`@PreAuthorize`, …) is good for **fine-grained**, per-method rules. Large apps use both.
- Method security works only with **`@EnableMethodSecurity`**. Without it, the annotations are silently ignored.
- `@PreAuthorize` runs before the method (`AuthorizationManagerBeforeMethodInterceptor`). `@PostAuthorize` runs after it (`AuthorizationManagerAfterMethodInterceptor`) and can use `returnObject`.
- Roles and permissions are both `GrantedAuthority` strings. A "role" is just an authority named `ROLE_xxx`. `hasRole('X')` looks for `ROLE_X`, while `hasAuthority('X')` looks for exactly `X`.
- Expressions are SpEL. `SpelExpressionParser` builds an AST, which is evaluated against `SecurityExpressionRoot`. `and` / `or` short-circuit.
- Failure → `AccessDeniedException` → **403 Forbidden** (the user is authenticated but not authorized). Missing or bad credentials → 401.
- `authentication.principal` is your own `UserDetails` object, so custom fields like `principal.id` can be used.
- Method security is proxy-based: no protection on self-invocation or private methods.
- `@PostAuthorize` does not undo side effects. Prefer it for reads.

## Interview questions

1. **Why move from `requestMatchers(...).hasRole(...)` to `@PreAuthorize`?**
   Hundreds of URL rules in one config don't scale. Annotations keep each rule next to the method it protects, can use method arguments and return values, and also work on service methods.
2. **What does `@EnableMethodSecurity` do?**
   It registers the AOP advisors (`AuthorizationManagerBefore/AfterMethodInterceptor`) that proxy beans with security annotations. `prePostEnabled` is true by default. `securedEnabled` and `jsr250Enabled` turn on `@Secured` and `@RolesAllowed`.
3. **`@PreAuthorize` vs `@PostAuthorize`?**
   Pre runs before execution and can see the arguments. Post runs after execution and can see `returnObject`; the method has already run, so its side effects remain.
4. **`hasRole('ADMIN')` vs `hasAuthority('ADMIN')`?**
   `hasRole` adds the `ROLE_` prefix, so it checks `ROLE_ADMIN`. `hasAuthority` checks the exact string `ADMIN`.
5. **How is a user with 1 role + N permissions modelled?**
   `getAuthorities()` returns a set containing the role plus every permission name, each wrapped in a `SimpleGrantedAuthority`.
6. **Which component evaluates the expression?**
   The interceptor uses a `MethodSecurityExpressionHandler`. `SpelExpressionParser` parses the string into an AST, which is evaluated against `MethodSecurityExpressionRoot` / `SecurityExpressionRoot`.
7. **What HTTP status does a failed `@PreAuthorize` return, and why not 401?**
   403. The user is authenticated, just not permitted. 401 is for missing or invalid authentication.
8. **How do you allow users to access only their own resources?**
   Use `@PreAuthorize("#id == authentication.principal.id")`, `@PostAuthorize("returnObject.userId == authentication.principal.id")`, `@PostFilter`, or a custom bean such as `@orderSecurity.isOwner(...)`.
9. **Why might `@PreAuthorize` not work?**
   Common causes:
   - missing `@EnableMethodSecurity`;
   - the method is private or final, or the call is a self-invocation inside the same class;
   - the bean is not Spring-managed;
   - a wrong prefix, such as `hasRole('ROLE_X')` vs data stored without the prefix.
10. **`@Secured` vs `@RolesAllowed` vs `@PreAuthorize`?**
    `@Secured` is Spring's own, role strings only. `@RolesAllowed` is the JSR-250 standard. `@PreAuthorize` supports full SpEL and is the most flexible.
11. **What is a role hierarchy?**
    A `RoleHierarchy` bean (e.g. `ROLE_ADMIN > ROLE_USER`) makes higher roles inherit lower roles' authorities, so you don't repeat `hasAnyRole` everywhere.
12. **`@PostFilter` on a list of 1 million rows: any problem?**
    Yes. It filters in memory after loading everything. Filter in the query instead (for example a `WHERE user_id = :currentUser`).
13. **How do you test method security?**
    With `@WithMockUser` / `@WithUserDetails` plus MockMvc, asserting `isOk()` / `isForbidden()`.
14. **How do filters and interceptors divide the work here?**
    Filters (before the DispatcherServlet) authenticate and store the `Authentication` in the `SecurityContext`. Method interceptors (around bean methods) authorize individual method calls.
