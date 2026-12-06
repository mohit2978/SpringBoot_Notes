# Spring Boot Security, Part 2: User Creation

Before we look at authentication and authorization methods, we need to see how **users are created**, because that is the first step. A user can only be authenticated and authorized **after** the user exists.

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request, green = response, orange = redirect/side effect, red = error), the active box lights up, and the yellow bar at the bottom explains each step.

## Table of contents
1. [What happens when you only add the security dependency](#1-what-happens-when-you-only-add-the-security-dependency)
2. [SecurityProperties and UserDetailsServiceAutoConfiguration](#2-securityproperties-and-userdetailsserviceautoconfiguration)
3. [InMemoryUserDetailsManager and the UserDetailsService hierarchy](#3-inmemoryuserdetailsmanager-and-the-userdetailsservice-hierarchy)
4. [How can we control user creation? 3 ways](#4-how-can-we-control-user-creation-3-ways)
5. [Way 1: application.properties](#5-way-1-applicationproperties)
6. [Way 2: a custom InMemoryUserDetailsManager bean](#6-way-2-a-custom-inmemoryuserdetailsmanager-bean)
7. [The {id} prefix: {noop}, {bcrypt} and DelegatingPasswordEncoder](#7-the-id-prefix-noop-bcrypt-and-delegatingpasswordencoder)
8. [Testing login with the in-memory user](#8-testing-login-with-the-in-memory-user)
9. [Defining a PasswordEncoder bean: no {id} needed](#9-defining-a-passwordencoder-bean-no-id-needed)
10. [Way 3: users in the database (production)](#10-way-3-users-in-the-database-production)
11. [Why do we use UserDetails in Spring Security?](#11-why-do-we-use-userdetails-in-spring-security)
12. [What if I skip UserDetails? What actually breaks](#12-what-if-i-skip-userdetails-what-actually-breaks)
13. [The code: entity, repository, service, controller](#13-the-code-entity-repository-service-controller)
14. [Making /auth/register public: SecurityConfig](#14-making-authregister-public-securityconfig)
15. [Key points](#15-key-points)
16. [Interview questions](#16-interview-questions)

---

## 1. What happens when you only add the security dependency

As seen in the previous architecture notes, add this dependency and start the server:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

![svg](<svgs/01-default-user-at-startup.svg>)

**Logs when the server starts** (copied from the console screenshots):

```text
2025-03-08T15:09:16.356+05:30  INFO 44103 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2025-03-08T15:09:16.466+05:30  WARN 44103 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database ...
2025-03-08T15:09:16.500+05:30  WARN 44103 --- [           main] .s.s.UserDetailsServiceAutoConfiguration :

Using generated security password: b5341001-1e0d-4bad-9440-0f8b1c51cfa9

This generated password is for development use only. Your security configuration must be updated before running your application in production.

... main] r$InitializeUserDetailsManagerConfigurer : Global AuthenticationManager configured with UserDetailsService bean with name inMemoryUserDetailsManager
... main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
... main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 1.751 seconds (process running for 1.889)
... exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
... exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
... exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
```

**So what exactly happened?**
- During startup, a user is **created automatically** with the default username **`user`**.
- A **random password** (a UUID) is generated for testing and printed in the log.
- **Every restart generates a new random password.**
- The line `Global AuthenticationManager configured with UserDetailsService bean with name inMemoryUserDetailsManager` tells you **where** that user lives: in an `InMemoryUserDetailsManager` bean, which the `AuthenticationManager` uses at login.

---

## 2. SecurityProperties and UserDetailsServiceAutoConfiguration

**`SecurityProperties.java`** holds the default user:

```java
public static class User {

    /** Default user name */
    private String name = "user";

    /** Password for the default username */
    private String password = UUID.randomUUID().toString();

    /** Granted roles for the default username */
    private List<String> roles = new ArrayList<>();

    private boolean passwordGenerated = true;

    // getters and setters
}
```

**`UserDetailsServiceAutoConfiguration.java`** (an `@AutoConfiguration`) creates a bean of `InMemoryUserDetailsManager`, which stores the user created above **in memory**. It reads the user from `SecurityProperties`:

```java
@Bean
public InMemoryUserDetailsManager inMemoryUserDetailsManager(
        SecurityProperties properties,
        ObjectProvider<PasswordEncoder> passwordEncoder) {

    SecurityProperties.User user = properties.getUser();
    List<String> roles = user.getRoles();

    return new InMemoryUserDetailsManager(
        User.withUsername(user.getName())
            .password(getOrDeducePassword(user, passwordEncoder.getIfAvailable()))
            .roles(StringUtils.toStringArray(roles))
            .build()
    );
}
```

What `getOrDeducePassword` does:
- If the password was **generated**, it prints the "Using generated security password" log line.
- If you have **no `PasswordEncoder` bean** and the password has no `{id}` prefix, it prepends **`{noop}`**, so the stored value is `{noop}b5341001-…` (see section 7).

> This auto-configuration **backs off** (does nothing) as soon as you define your own `UserDetailsService`, `AuthenticationManager` or `AuthenticationProvider` bean. That's why the generated password disappears in ways 2 and 3.

---

## 3. InMemoryUserDetailsManager and the UserDetailsService hierarchy

`UserDetailsService` → `UserDetailsManager` → `InMemoryUserDetailsManager`:

![svg](<svgs/03-userdetailsservice-hierarchy.svg>)

| Type | What it is |
|---|---|
| `UserDetailsService` (interface) | One method: `UserDetails loadUserByUsername(String username)`. Spring Security only needs this to **read** a user at login. |
| `UserDetailsManager` (interface) | Extends it with **write** operations: `createUser`, `updateUser`, `deleteUser`, `changePassword`, `userExists`. |
| `InMemoryUserDetailsManager` | Implementation that keeps users in a `HashMap` in RAM (the default). |
| `JdbcUserDetailsManager` | Implementation that uses the standard `users` / `authorities` tables via JDBC. |
| Your own service (e.g. `UserAuthEntityService`) | Implements `UserDetailsService` and loads users from **your** table (section 13). |

**`InMemoryUserDetailsManager.java`**: this is where the user is put. Note the user is passed as `UserDetails`; **`UserDetails` is the interface and `User` is the implementation**.

```java
private final Map<String, MutableUserDetails> users = new HashMap<>();

public InMemoryUserDetailsManager(UserDetails... users) {
    for (UserDetails user : users) {
        createUser(user);
    }
}

@Override
public void createUser(UserDetails user) {
    Assert.isTrue(!userExists(user.getUsername()), "user should not exist");
    this.users.put(user.getUsername().toLowerCase(), new MutableUser(user));
}
```

- Spring beans are **singletons** by default, and the map is a `final` field of that one bean, so there is **a single map** holding all in-memory users, no matter how many users are added.
- The key is the **lowercase username**, so in-memory usernames are case-insensitive.
- `createUser` fails if the username already exists ("user should not exist").

Now we want a **custom user and a custom password**.

---

## 4. How can we control user creation? 3 ways

![svg](<svgs/02-three-ways-to-control-user-creation.svg>)

| Way | Where users live | Use for |
|---|---|---|
| 1. `application.properties` | One user, in memory | Development / testing only |
| 2. Custom `InMemoryUserDetailsManager` bean | Many users, in memory, lost on restart | Development / testing only |
| 3. Database + `UserDetailsService` | Table rows, hashed passwords | **Production (recommended)** |

---

## 5. Way 1: application.properties

*(Not recommended; only for development and testing.)*

```properties
spring.security.user.name=my_username
spring.security.user.password=my_password
spring.security.user.roles=ADMIN
```

- Spring Boot **binds** these properties into `SecurityProperties.User`: it calls the setters `setName()`, `setPassword()`, `setRoles()` and overrides the default values.
- Calling `setPassword()` also sets `passwordGenerated = false`, so during startup **no default username and no generated password** are created or logged.

---

## 6. Way 2: a custom InMemoryUserDetailsManager bean

*(Not recommended; only for development and testing.)*

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public UserDetailsService userDetailsService() {

        UserDetails user1 = User.withUsername("my_username_1")
                .password("{noop}my_password_1") // {noop} means no encoding or hashing
                .roles("ADMIN")
                .build();

        UserDetails user2 = User.withUsername("my_username_2")
                .password("{noop}1234")          // {noop} means no encoding or hashing
                .roles("USER")
                .build();

        return new InMemoryUserDetailsManager(user1, user2);
    }
}
```

`.roles("ADMIN")` stores the authority **`ROLE_ADMIN`**: the `ROLE_` prefix is added for you.

---

## 7. The {id} prefix: {noop}, {bcrypt} and DelegatingPasswordEncoder

**Why do we add `{noop}`?** The default format for storing a password is:

```text
{id}encodedPassword
```

`{id}` can be: `{noop}`, `{bcrypt}`, `{sha256}`, `{pbkdf2}`, `{scrypt}`, `{argon2}`, etc.

When storing a password, if we want to store it **without any encoding or hashing**, we store `"{noop}plain_password"`.

**During authentication:**
1. It **fetches** the user's password from memory.
2. It goes to the **comparing logic**: the in-memory password vs the password provided at login.
3. It **takes out** the `{noop}` / `{bcrypt}` etc. prefix from the in-memory password.
4. If it's **`{noop}`**, it directly compares the rest of the stored password with the provided password.
5. If it's **`{bcrypt}`**, it first hashes the provided password using `BCryptPasswordEncoder` and then matches it with the rest of the stored password.

**Storing a hashed password (BCrypt):**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public UserDetailsService userDetailsService() {

        UserDetails user1 = User.withUsername("my_username_1")
                .password("{bcrypt}" + new BCryptPasswordEncoder().encode("my_password_1"))
                .roles("ADMIN")
                .build();

        return new InMemoryUserDetailsManager(user1);
    }
}
```

- In memory, the password is stored as `{bcrypt}hashed_password` (for example `{bcrypt}$2a$10$7EqJtq98hPqEX7fNZaFWoO…`).
- At login I type `my_password_1`, and I can still authenticate successfully. That works because of **`DelegatingPasswordEncoder`**: it first checks the format `{id}` of the stored password (here `{bcrypt}`), passes the incoming password to `BCryptPasswordEncoder`, and after hashing it does the matching.

**`PasswordEncoder` hierarchy and how delegation works:**

![svg](<svgs/04-passwordencoder-delegation.svg>)

| Class | `{id}` | Role |
|---|---|---|
| `PasswordEncoder` (interface) | | `encode(raw)` when saving, `matches(raw, encoded)` at login |
| `DelegatingPasswordEncoder` | **default** | Its work is to **delegate to another PasswordEncoder based on `{id}`** |
| `BCryptPasswordEncoder` | `{bcrypt}` | Salted, slow, adaptive hash (recommended) |
| `NoOpPasswordEncoder` | `{noop}` | Plain text, no hashing (deprecated, never in production) |
| `Pbkdf2…`, `SCrypt…`, `Argon2…`, … | `{pbkdf2}`, `{scrypt}`, `{argon2}` | Other algorithms |

The default `DelegatingPasswordEncoder` comes from `PasswordEncoderFactories.createDelegatingPasswordEncoder()`. It **encodes** new passwords with BCrypt (`{bcrypt}…`) and can **match** any of the known ids. The big benefit: you can migrate algorithms over time, because old `{sha256}` and new `{bcrypt}` passwords can live side by side.

---

## 8. Testing login with the in-memory user

![svg](<svgs/06-in-memory-user-login-test.svg>)

**1. Default login page** (`localhost:8080`, "Please sign in"):

| Field | Value |
|---|---|
| Username | `my_username_1` |
| Password | `•••••••••••••` (`my_password_1`) |
| Button | **Sign in** |

**2. DevTools → Network → `login` request → Payload tab → Form Data:**

```text
username: my_username_1
password: my_password_1
_csrf:    riTNYwhbq7nc26EwHywkGjgR…z19ZXZgqeC
```

The Network list shows two requests: `login` (the POST) and `localhost` (the page you land on after the redirect).

**3. After login:** the browser goes to `localhost:8080` and the page shows **`hello`** (from the default `/` endpoint).

---

## 9. Defining a PasswordEncoder bean: no {id} needed

If we don't want to store `{bcrypt}` (or any other `{id}`) in front of the password, we can **define which `PasswordEncoder` to use**.

Since we now always use **one** encoding/hashing algorithm, control doesn't go to `DelegatingPasswordEncoder`; it goes **directly** to that specific encoder, so there is **no need to put `{id}` in front of the password**.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder passwordEncoder) {

        UserDetails user1 = User.withUsername("my_username_1")
                .password(passwordEncoder.encode("my_password_1"))   // no {bcrypt} prefix
                .roles("ADMIN")
                .build();

        return new InMemoryUserDetailsManager(user1);
    }
}
```

![svg](<svgs/05-passwordencoder-bean-vs-id-prefix.svg>)

Mistakes to avoid:
- **No `PasswordEncoder` bean and no prefix:** login fails with `IllegalArgumentException: There is no PasswordEncoder mapped for the id "null"`.
- **A `BCryptPasswordEncoder` bean but the stored value starts with `{bcrypt}`:** matching fails, with the warning `Encoded password does not look like BCrypt`.

We don't want users in memory; we want `UserDetails` **stored in the DB**.

---

## 10. Way 3: users in the database (production)

*(Recommended for production.)* Store the username and the **hashed** password in a DB table.

**For every authentication, we need to go and fetch the user.** The type returned after fetching from the DB must be `UserDetails`, because **Spring Security recognises only `UserDetails` objects**. If our entity implements `UserDetails`, we **don't need any mapping** from `UserAuthEntity` to another class.

---

## 11. Why do we use UserDetails in Spring Security?

*(All of this comes from the hand-drawn "Why do we use UserDetails in Spring Security?" sheet.)*

### 11.1 What is UserDetails?
- `UserDetails` is a **core interface** in Spring Security.
- It provides a **standard representation** of a user, including username, password, authorities and account status flags.
- Spring Security **always works with objects of type `UserDetails`** (not with our custom classes directly).

```java
public interface UserDetails {
    String getUsername();
    String getPassword();
    Collection<? extends GrantedAuthority> getAuthorities();
    boolean isAccountNonExpired();
    boolean isAccountNonLocked();
    boolean isCredentialsNonExpired();
    boolean isEnabled();
}
```

> Since Spring Security 6.3, the 4 `boolean` methods are `default` methods returning `true`, so you only **must** implement `getUsername`, `getPassword` and `getAuthorities`.

### 11.2 Why do we use UserDetails?
1. **Standard contract:** provides a common interface for user information. Spring Security components expect `UserDetails`.
2. **Authentication process:** during authentication, the `AuthenticationManager` loads `UserDetails` using `UserDetailsService` and compares the password and authorities.
3. **Authorization (access control):** authorities from `UserDetails` are used to decide whether a user can access a resource.
4. **Account status checks:** flags like `isAccountNonLocked()`, `isEnabled()` etc. are automatically checked by Spring Security before allowing login.
5. **Extensibility:** we can create our own user class by implementing `UserDetails` and add our custom fields.

### 11.3 How it works in Spring Security (flow) and step-by-step sequence

![svg](<svgs/07-how-userdetails-works.svg>)

Overview: the user submits username and password (login form / JWT / Basic auth). The **AuthenticationFilter** extracts the credentials and creates a `UsernamePasswordAuthenticationToken`. The **AuthenticationManager** calls `UserDetailsService.loadUserByUsername()` to get the `UserDetails`, which contains the username, password, authorities and account status flags. The **PasswordEncoder** matches the submitted password with `UserDetails.getPassword()`. If that succeeds, the `Authentication` object is set in the `SecurityContext`, and the **user is authenticated and can access resources**.

Step by step:
1. User tries to log in.
2. `AuthenticationFilter` captures the request.
3. It creates an authentication token with username and password.
4. `AuthenticationManager` tries to authenticate.
5. It calls our `UserDetailsService.loadUserByUsername(username)`.
6. We load the user from the DB and return an object of type `UserDetails`.
7. Spring Security checks the account status flags (locked, expired, etc.).
8. `PasswordEncoder` matches the raw password with the stored (encoded) password.
9. If valid → authentication is successful.
10. Authorities (roles/permissions) are used for authorization.

**Simple flow diagram (authentication), as text:**
- The chain is: Login request (username, password) → `AuthenticationFilter` → `AuthenticationManager` → `UserDetailsService (loadUserByUsername)`, which loads the user from the **Database** → returns `UserDetails` object → `PasswordEncoder (match password)` → **Success?**
- If yes: set `Authentication` in `SecurityContext` → **User authenticated**.
- If no: **Authentication failed**.
- `UserDetails` contains: Username, Password (encoded), Authorities (roles), AccountNonExpired, AccountNonLocked, CredentialsNonExpired, Enabled.

### 11.4 Example of custom UserDetails

```java
public class CustomUserDetails implements UserDetails {
    private String username;
    private String password;
    private List<GrantedAuthority> authorities;
    private boolean accountNonExpired;
    private boolean accountNonLocked;
    private boolean credentialsNonExpired;
    private boolean enabled;
    // constructor, getters

    @Override public String getUsername() { return username; }
    @Override public String getPassword() { return password; }
    @Override public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }
    @Override public boolean isAccountNonExpired() { return accountNonExpired; }
    @Override public boolean isAccountNonLocked() { return accountNonLocked; }
    @Override public boolean isCredentialsNonExpired() { return credentialsNonExpired; }
    @Override public boolean isEnabled() { return enabled; }
}
```

### 11.5 What if we do NOT use UserDetails?

![svg](<svgs/11-with-vs-without-userdetails.svg>)

If we don't use `UserDetails` (and `UserDetailsService`), then:
1. **Spring Security won't know how to load user data.** The `AuthenticationManager` depends on `UserDetailsService`, which returns `UserDetails`.
2. **Many built-in features won't work:**
   - account checks (locked, expired, disabled, etc.);
   - remember-me and logout handling;
   - role/authority-based authorization;
   - session management.
3. **You have to re-implement the whole authentication flow.** You must write custom filters, token validation, user loading, authority checks, etc. That means more code, more error-prone and less secure.
4. **No integration with Spring Security components.** Components like `DaoAuthenticationProvider`, `JwtAuthenticationProvider`, method security, `hasRole()`, `hasAuthority()` etc. expect a `UserDetails` object.
5. **Harder to maintain and extend.** Spring Security is designed around the `UserDetails` contract; not following it means going against the framework.

**Conclusion:** using `UserDetails` gives us standard, secure and plug-and-play integration with Spring Security. Not using it means more manual work, loss of features, and less security.

### 11.6 Summary
- Spring Security works with `UserDetails` and `UserDetailsService`.
- `UserDetails` is the contract describing a user.
- It enables authentication, authorization and many built-in security features.
- Not using `UserDetails` means rewriting core parts of Spring Security.
- Always implement `UserDetails` in your custom user entity, or create a class that implements it.

---

## 12. What if I skip UserDetails? What actually breaks

*(All of this comes from the "Spring Security: Skipping UserDetails. What actually breaks (and what doesn't)" page.)*

![svg](<svgs/09-skipping-userdetails-what-breaks.svg>)

### If I skip UserDetails… does the user not save to the DB?
**No.** Saving to the DB and authenticating a login are **two completely separate things**. `UserDetails` affects **only the second one**. This is the key misconception to clear up first.

### Part 1: Registration, saving a user (no security involved)
When someone signs up, your controller just does a normal JPA save. This has **nothing** to do with `UserDetails`: it works exactly the same whether or not Spring Security is even in your project.

```java
@PostMapping("/register")
public void register(@RequestBody User user) {
    user.setPassword(encoder.encode(user.getPassword()));
    userRepository.save(user);   // plain JPA. saves fine, always.
}
```

Run this with or without a `UserDetailsService` and the row lands in your users table either way. So "user will not save in DB" is **not** what breaks.

### Part 2: Login, where UserDetails matters
When someone tries to log in, Spring Security needs to answer: *"does a user with this username exist, and does this password match?"* It does **not** query your database on its own; it has no idea your `User` table even exists.

It asks for exactly one thing: **a bean of type `UserDetailsService`**. If you never define one, Spring Boot auto-configures a **fallback**.

### Example: what actually happens without UserDetailsService
You start the app. In the console you'll see something like this, every single time:

```text
Using generated security password: 8e557245-73a2-4c8c-b19a-...

This generated password is for development use only.
```

Spring Boot created **one** default in-memory user, username `user`, with that random generated password. This has nothing to do with your users table.

Now try logging in with a real user you registered in Part 1, e.g. username `alice`, password `alice123` (the one actually sitting in your DB row):

```text
POST /login
{ "username": "alice", "password": "alice123" }

response: 401 Unauthorized -- Bad credentials
```

It fails. Not because alice wasn't saved (she's sitting right there in the table), but because **Spring Security never looked in your DB at all**. It only knows about the one generated in-memory `user` account.

> Precision: the exact failure depends on the login mechanism. With **HTTP Basic** you get `401 Unauthorized`. With **form login** you get a `302` redirect to `/login?error` ("Bad credentials"). Form login expects form fields (`application/x-www-form-urlencoded`), not a JSON body. The point stays the same: alice is never found.

### Side by side

| | Register alice | Login as alice | Login as `user` + generated password |
|---|---|---|---|
| **Without** `UserDetailsService` | saved to DB **[OK]** | 401 Bad credentials **[FAILS]** | works (but useless) |
| **With** `UserDetailsService` | saved to DB **[OK]** | 200 OK, authenticated **[WORKS]** | gone (fallback removed) |

### The fix: wire your DB into the authentication flow

```java
@Service
public class MyUserDetailsService implements UserDetailsService {
    @Autowired UserRepository userRepository;

    public UserDetails loadUserByUsername(String username) {
        User u = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException(username));
        return org.springframework.security.core.userdetails.User
            .withUsername(u.getUsername())
            .password(u.getPassword())
            .authorities("USER")
            .build();
    }
}
```

Here the entity (`User`) does **not** implement `UserDetails`; instead the service **maps** it to Spring's built-in `User`. That's the alternative to making the entity implement `UserDetails` (section 13).

Once this bean exists, Spring Boot's auto-generated fallback user **disappears completely**, and every login attempt now calls **your** method, which checks **your** users table.

### Takeaway
`UserDetails` / `UserDetailsService` never controls whether data gets saved; that's plain `repository.save()`, unrelated to security. What it controls is whether **login** can find and verify a user at all. Skip it, and registration keeps working fine, but real users can never log in against their own DB record: Security just doesn't know to look there.

---

## 13. The code: entity, repository, service, controller

![svg](<svgs/08-register-user-flow.svg>)

### `UserAuthEntity.java`
The entity **implements `UserDetails`**, so it can be returned to Spring Security directly with no mapping.

```java
@Entity
@Table(name = "user_auth")
public class UserAuthEntity implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String username;

    @Column(nullable = false)
    private String password;

    private String role;          // stored WITH the prefix, e.g. "ROLE_USER"

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(role));
    }

    @Override
    public boolean isAccountNonExpired() { return true; }

    @Override
    public boolean isAccountNonLocked() { return true; }

    @Override
    public boolean isCredentialsNonExpired() { return true; }

    @Override
    public boolean isEnabled() { return true; }

    // Getters and Setters
    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getRole() {
        return role;
    }

    public void setRole(String role) {
        this.role = role;
    }
}
```

`SimpleGrantedAuthority(role)` uses the string **as-is**, so store `ROLE_USER` (not `USER`) if you plan to use `hasRole("USER")`.

### `UserAuthEntityRepository.java`

```java
@Repository
public interface UserAuthEntityRepository extends JpaRepository<UserAuthEntity, Long> {

    Optional<UserAuthEntity> findByUsername(String username); // Spring Data creates the query from the method name
}
```

### `UserAuthEntityService.java`
Here we tell Spring Security **which table and which method** to use to get the `UserDetails`.

```java
@Service
public class UserAuthEntityService implements UserDetailsService {

    @Autowired
    private UserAuthEntityRepository userAuthEntityRepository;

    public UserAuthEntity save(UserAuthEntity userAuth) {
        return userAuthEntityRepository.save(userAuth);
    }

    // note: we return UserAuthEntity, not UserDetails (allowed: covariant return type)
    @Override
    public UserAuthEntity loadUserByUsername(String username) throws UsernameNotFoundException {
        return userAuthEntityRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));
    }
}
```

`UserDetailsService.loadUserByUsername` is declared to return `UserDetails`. If `UserAuthEntity` did **not** implement `UserDetails`, this method could **not** return `UserAuthEntity`.

### `UserAuthController.java`

```java
@RestController
@RequestMapping("/auth")
public class UserAuthController {

    @Autowired
    private UserAuthEntityService userAuthEntityService;

    @Autowired
    private PasswordEncoder passwordEncoder;

    @PostMapping("/register")
    public ResponseEntity<String> register(@RequestBody UserAuthEntity userAuthDetails) {
        // Hash the password before saving
        userAuthDetails.setPassword(passwordEncoder.encode(userAuthDetails.getPassword()));

        // Save user
        userAuthEntityService.save(userAuthDetails);
        return ResponseEntity.ok("User registered successfully!");
    }
}
```

**Output (Postman):**

```text
POST  localhost:8080/auth/register
Body → raw → JSON
{
    "username" : "my_username",
    "password" : "111abc",
    "role" : "ROLE_USER"
}

Response (Body → Pretty → Text):
1  User registered successfully!
```

The row saved in `user_auth` looks like `id=1 | my_username | $2a$10$… (BCrypt hash, never "111abc") | ROLE_USER`.

> In a real app, use a separate request DTO (`RegisterRequest`) instead of binding the entity directly, and **don't let the client choose its own role**. Otherwise anyone can register as `ROLE_ADMIN`.

---

## 14. Making /auth/register public: SecurityConfig

By default in Spring Boot security, **all endpoints are authenticated**: we must authenticate ourselves (username/password, JWT, etc.) to access any API. So how do we access `/auth/register`, which is the very **first step** to create a user? We make it **public**:

![svg](<svgs/10-permitall-register-endpoint.svg>)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/auth/register").permitAll()
                        .anyRequest().authenticated()
                )
                .csrf(csrf -> csrf.disable())
                .httpBasic(Customizer.withDefaults());
        return http.build();
    }
}
```

- `requestMatchers("/auth/register").permitAll()`: no authentication is needed for this endpoint; it is **public**.
- `anyRequest().authenticated()`: every other endpoint still needs a logged-in user.
- `csrf.disable()`: lets Postman call `POST /auth/register` without a CSRF token. That's acceptable for a stateless API tested with HTTP Basic; keep CSRF **on** for browser/form-login apps.
- `httpBasic(...)`: other endpoints can be called with the header `Authorization: Basic base64(username:password)`. The user is loaded through `UserAuthEntityService` and the password is checked with the `BCryptPasswordEncoder` bean.
- With a `UserDetailsService` bean and a `PasswordEncoder` bean present, Spring Security automatically builds a `DaoAuthenticationProvider` that uses both. No extra wiring is needed.

---

## 15. Key points

- Adding only the starter creates **one in-memory user `user`** with a **random UUID password**, logged at every startup. It's for development only.
- `SecurityProperties.User` holds the defaults. `UserDetailsServiceAutoConfiguration` turns them into an `InMemoryUserDetailsManager` bean, and it **backs off** when you define your own `UserDetailsService`.
- There are 3 ways to control users: properties (dev), an in-memory bean (dev), or a DB with `UserDetailsService` (**production**).
- Stored password format is `{id}encodedPassword`. The default **`DelegatingPasswordEncoder`** picks the encoder from the `{id}`.
- If you define a `PasswordEncoder` bean (e.g. BCrypt), that encoder is used directly, so **no `{id}` prefix** is needed.
- Spring Security only understands **`UserDetails`**, which it gets from **`UserDetailsService.loadUserByUsername()`**. Either the entity implements `UserDetails`, or the service maps it to Spring's `User`.
- **Saving** users is plain JPA. `UserDetailsService` only affects **login**.
- Hash passwords **before** saving (`passwordEncoder.encode`), and make the register endpoint `permitAll()`.

---

## 16. Interview questions

**Q1. You add `spring-boot-starter-security` and nothing else. What happens?**
Every endpoint becomes protected. `UserDetailsServiceAutoConfiguration` creates an `InMemoryUserDetailsManager` with one user, `user`, whose password is a random UUID printed in the log ("Using generated security password: …"). The password changes on every restart. Form login and HTTP Basic are enabled by default.

**Q2. Why does the generated password disappear when I define my own `UserDetailsService`?**
The auto-configuration is conditional: it only runs when there is no `UserDetailsService`, `AuthenticationManager` or `AuthenticationProvider` bean (`@ConditionalOnMissingBean`). Your bean replaces it.

**Q3. Difference between `UserDetailsService` and `UserDetailsManager`?**
`UserDetailsService` only **reads** a user (`loadUserByUsername`), which is all authentication needs. `UserDetailsManager` extends it with `createUser`, `updateUser`, `deleteUser`, `changePassword` and `userExists`. `InMemoryUserDetailsManager` and `JdbcUserDetailsManager` implement it.

**Q4. What is `{noop}` / `{bcrypt}` in a stored password?**
It is the `{id}` prefix of the `{id}encodedPassword` format. `DelegatingPasswordEncoder` reads it to decide which encoder should verify the password: `{noop}` means plain-text comparison, `{bcrypt}` means BCrypt.

**Q5. What does `DelegatingPasswordEncoder` solve?**
Algorithm migration. Passwords hashed with different algorithms (old `{sha256}`, new `{bcrypt}`) can coexist; each is verified by the right encoder, and new passwords are encoded with the current default (BCrypt). It's the default when you don't declare a `PasswordEncoder` bean.

**Q6. "There is no PasswordEncoder mapped for the id null". Why?**
The stored password has no `{id}` prefix, and no `PasswordEncoder` bean is defined, so the default `DelegatingPasswordEncoder` cannot pick an encoder. Fix it by either prefixing (`{bcrypt}…`) or declaring a `PasswordEncoder` bean.

**Q7. Why BCrypt instead of SHA-256 or MD5?**
BCrypt is **salted** (the same password gives a different hash each time) and **deliberately slow** with a configurable cost factor, which makes brute-force and rainbow-table attacks expensive. SHA-256 and MD5 are fast general-purpose hashes, which is exactly what attackers want. Argon2 and SCrypt are also good choices.

**Q8. Why does Spring Security need `UserDetails`; why not my own `User` class?**
It's the framework's contract. Providers, authority checks, account status checks, remember-me and session management all work with `UserDetails`. Either implement `UserDetails` in your entity, or map your entity to `org.springframework.security.core.userdetails.User` inside `loadUserByUsername`.

**Q9. Entity implements `UserDetails` vs mapping in the service: which is better?**
Implementing it on the entity is less code (no mapping). Mapping in the service keeps the JPA entity free of security concerns, and avoids putting a lazy-loaded JPA entity into the HTTP session. Many teams prefer a separate `SecurityUser implements UserDetails` wrapper for that reason.

**Q10. A registered user can't log in, but the row is in the DB. What do you check?**
1. Is there a `UserDetailsService` bean that reads **that** table, or is the auto-configured in-memory fallback still active (generated password in the log)?
2. Was the password hashed with the same encoder used at login? Was a `{bcrypt}` prefix stored while a BCrypt bean is used, or the other way round?
3. Does the username lookup match (case, trimming)?
4. Are any of `isEnabled` / `isAccountNonLocked` / etc. returning false?
5. Is the role stored with the `ROLE_` prefix?

**Q11. How do you let unauthenticated users call the register endpoint?**
`authorizeHttpRequests(a -> a.requestMatchers("/auth/register").permitAll().anyRequest().authenticated())`. Also hash the password before saving, don't trust a client-supplied role, and validate the input (unique username, password strength).

**Q12. What happens inside `loadUserByUsername` when the user doesn't exist?**
It throws `UsernameNotFoundException`. `DaoAuthenticationProvider` converts it into `BadCredentialsException` (with `hideUserNotFoundExceptions = true`, the default), so the client can't tell "unknown user" from "wrong password". That prevents username enumeration.

**Q13. Can I store users from `application.properties` in production?**
No. It supports a single user, the password sits in config (often plain text), and changing it needs a redeploy. Use a database (or an identity provider such as Keycloak or Okta via OAuth2/OIDC) with hashed passwords.
