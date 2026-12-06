# Spring Security - 3: Form Login Authentication

> The diagrams marked **(animated)** play the request/response flow step by step: a coloured dot travels each arrow (blue = request, green = response, orange = redirect, red = error), boxes light up, and the yellow caption explains the current step. They loop. Open the note in a Markdown preview / GitHub / browser to see them move.

## Table of Contents

1. [What is form-based authentication?](#1-what-is-form-based-authentication)
2. [Where the Security Filter Chain sits](#2-where-the-security-filter-chain-sits)
3. [Default setup: zero code](#3-default-setup-zero-code)
4. [Flow 1: user logs in for the first time](#4-flow-1-user-logs-in-for-the-first-time)
5. [Inside POST /login: authentication step by step](#5-inside-post-login-authentication-step-by-step)
6. [Flow 2: every request after login](#6-flow-2-every-request-after-login)
7. [Sessions: timeout and storing them in the DB](#7-sessions-timeout-and-storing-them-in-the-db)
8. [What you see in the browser (network tab)](#8-what-you-see-in-the-browser-network-tab)
9. [Customising form login (own login page, logout, public URLs)](#9-customising-form-login)
10. [Loading users from the database (UserDetailsService)](#10-loading-users-from-the-database-userdetailsservice)
11. [Authorization (roles) and 403](#11-authorization-roles-and-403)
12. [Controlling sessions per user](#12-controlling-sessions-per-user)
13. [Session creation policies](#13-session-creation-policies)
14. [After login and after logout](#14-after-login-and-after-logout)
15. [Stateful vs stateless, advantages & disadvantages](#15-stateful-vs-stateless-advantages--disadvantages)
16. [Key points](#16-key-points)
17. [Interview Questions](#17-interview-questions)

---

## 1. What is form-based authentication?

- It's the **default authentication mechanism** in Spring Security.
- The user submits **username/password through an HTML form**.
- Spring Security validates the credentials and creates a **session** (because it's stateful).
- After success, the user is authenticated and can access protected resources.

It's a **stateful** authentication method. **Stateful** means the **server keeps the user's authentication state** (a **session**), so the user doesn't have to send username/password with every request.

- The user enters their credentials (username/password) in an HTML login form.
- On successful authentication, a **session (JSESSIONID)** is created to keep the user's authentication state across requests.
- On subsequent requests, the client sends **only the JSESSIONID** cookie, not username/password, and the server validates it against the stored session.

**High-level flow**
1. User sends a request to a protected URL: `GET /dashboard`.
2. Not authenticated → redirected to the login page: `GET /login`.
3. User submits the login form (username/password): `POST /login`.
4. Spring Security authenticates (`UsernamePasswordAuthenticationFilter`).
5. If success → `SecurityContextHolder` is populated and the user is redirected to the original URL.
- If authentication fails → the login page is shown again with an error.

---

## 2. Where the Security Filter Chain sits

![svg](<svgs/05-where-security-filter-chain-sits.svg>)

Request → **Tomcat** (servlet container) → **filters chain** (Filter 1 → **Security Filter Chain** → Filter n) → servlets (**DispatcherServlet**, Servlet 2 … Servlet n) → **Interceptors** → **Controller**. The response goes back the same way in reverse.

**Relevant part of the Spring Security filter chain for form login:**

![svg](<svgs/12-form-login-filter-order.svg>)

---

## 3. Default setup: zero code

You don't write a single line of security code: form login is the **default authentication method** of Spring Security. Spring Boot's `SpringBootWebSecurityConfiguration` registers this chain when you haven't defined your own:

**SpringBootWebSecurityConfiguration**

```java
@Bean
@Order(SecurityProperties.BASIC_AUTH_ORDER)
SecurityFilterChain defaultSecurityFilterChain(HttpSecurity http) throws Exception {

    http.authorizeHttpRequests((requests) ->
        requests.anyRequest().authenticated()
    );
    http.formLogin(withDefaults());
    http.httpBasic(withDefaults());

    return http.build();
}
```

So **form login and HTTP Basic are both on by default** in `defaultSecurityFilterChain`, and every request must be authenticated. All we add is a dependency and some config:

**pom.xml**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-jdbc</artifactId>   <!-- only to store sessions in the DB (section 7) -->
</dependency>
```

**application.properties**

```properties
spring.security.user.name=user
spring.security.user.password=pass
spring.session.store-type=jdbc
# spring create db for me
spring.session.jdbc.initialize-schema=always
server.servlet.session.timeout=5m
```

**Default endpoints (all can be customised with `formLogin()` in your `SecurityFilterChain`):**

![svg](<svgs/11-form-login-defaults-at-a-glance.svg>)

| What | Default |
|---|---|
| Login page (GET) | `/login` |
| Login processing (POST) | `/login` |
| Logout (POST) | `/logout` |
| Default success URL | `/` (or the saved request) |
| Default failure URL | `/login?error` |

**The default login page** (`http://localhost:8080/login`): a generated page titled **"Please sign in"** with a *Username* field, a *Password* field and a blue **Sign in** button.

---

## 4. Flow 1: user logs in for the first time

At this point **the session does not exist yet; only the user exists**. The `/login` API is invoked.

![svg](<svgs/01-form-login-first-time-flow.svg>)

**The JSESSIONID exchange between client and server:**

![svg](<svgs/13-jsessionid-exchange.svg>)

After step 5, if the session id is **invalid or already expired**, the user is redirected to the login page.

**Detailed authentication flow (step by step)**
1. User accesses `GET /dashboard` → not authenticated, so redirected to `GET /login`.
2. Spring Security shows the login page (default or custom).
3. User enters username `mohit` and password `abc123` and submits the form.
4. The form is submitted as `POST /login`.
5. `UsernamePasswordAuthenticationFilter` intercepts the request and creates an `Authentication` object (`UsernamePasswordAuthenticationToken`) with `principal = "mohit"`, `credentials = "abc123"`, `authenticated = false`.
6. The filter passes this object to `AuthenticationManager.authenticate(...)`.
7. `AuthenticationManager` delegates to an `AuthenticationProvider` (usually `DaoAuthenticationProvider`).
8. `DaoAuthenticationProvider` uses `UserDetailsService` to load the user from the DB and `PasswordEncoder` to verify the password.
9. If success:
   - creates an authenticated `Authentication` object (`principal = UserDetails`, `authorities = roles`, `authenticated = true`);
   - sets it into `SecurityContextHolder`;
   - redirects the user to the originally requested URL.
10. If failure: redirects back to `/login?error`.

**After successful authentication:**
- If the `/login` endpoint itself was opened, the user lands on the **default endpoint** (`/`).
- If a specific endpoint was opened (e.g. `/users`), the user is redirected to **that** endpoint after login.

| You opened | What happens | Result |
|---|---|---|
| `/login` | Login form → POST `/login` → default success URL | `localhost:8080` shows **hello** from the default endpoint below |
| `/users` | Redirected to the login page → POST `/login` → back to the saved request | `localhost:8080/users?continue` shows `[]` (the empty user list) |

```java
@GetMapping("/")
public String hello() {
    return "hello";
}
```

> `?continue` is added by Spring Security 6 when it replays the saved request after login.

**Sessions with multiple servers:** sessions are normally stored **in the server's memory**. That's a problem with multiple servers: a user who logged in through server 1 may send the next request to server 2, which doesn't have the session. So in that case we **store the session in a DB (or Redis)** shared by all servers.

![svg](<svgs/02-session-lookup-and-multiple-servers.svg>)

---

## 5. Inside POST /login: authentication step by step

![svg](<svgs/03-authentication-internal-flow.svg>)

| Step | Who | What happens |
|---|---|---|
| 1 | `UsernamePasswordAuthenticationFilter` | Intercepts the `/login` request, reads username & password, creates an **unauthenticated** `Authentication` object and **passes it** to the `AuthenticationManager` |
| 2 | `AuthenticationManager` (default implementation `ProviderManager`) | Receives the `Authentication` object, decides which `AuthenticationProvider` to use (tries each provider until one authenticates) and **delegates** to it |
| 3 | `AuthenticationProvider` → `PasswordEncoder` | The **incoming raw password is hashed** / compared by the `PasswordEncoder` (e.g. BCrypt) |
| 4 | `UserDetailsService` (interface) | **Fetch UserDetails** (username, password, roles etc.), either from `InMemoryUserDetailsManager` (stores users in memory) or `JdbcUserDetailsManager` (loads users from the DB) |
| 5 | `DaoAuthenticationProvider` (handles username/password) | **Validates** the incoming username and hashed password against the stored username and hashed password |
| 6 | Provider → `AuthenticationManager` | Returns an **updated, authenticated** `Authentication` object |
| 7 | `AuthenticationManager` → filter | **Returns back** the fully authenticated `Authentication` object |
| 8 | Filter chain | The **next filter is invoked**; `SecurityContextHolderFilter` sets the authentication in `SecurityContextHolder` |
| 9 | `SecurityContext` | The **Authentication is saved in the SecurityContext** |
| 10 | → `HttpSessionSecurityContextRepository` | The **SecurityContext object is passed** to the repository |
| 11 | `HttpSessionSecurityContextRepository` | **Creates a new HttpSession** object (if needed) |
| 12 | `HttpSessionSecurityContextRepository` | **Stores the SecurityContext object in the session**; on subsequent requests it loads it from there |

**The Authentication object before and after authentication**

![svg](<svgs/08-authentication-object-before-after.svg>)

| Field | Before (not authenticated) | After (authenticated) |
|---|---|---|
| Principal | `"mohit"` (String) | `org.springframework.security.core.userdetails.User [Username="mohit", Password=[PROTECTED], Enabled=true, AccountNonExpired=true, CredentialsNonExpired=true, AccountNonLocked=true, Authorities=[ROLE_ADMIN]]` |
| Credentials | `"1234"` (password) | `[PROTECTED]` |
| Authorities | `[]` | `[ROLE_ADMIN]` |
| Authenticated | `false` | `true` |
| Details | `WebAuthenticationDetails [RemoteIp=…, SessionId=null]` | `WebAuthenticationDetails [RemoteIp=…, SessionId=xxx]` |
| Granted | `null` | `[ROLE_ADMIN]` |

The real `toString()` printed after a successful login in the demo:

```text
UsernamePasswordAuthenticationToken [Principal=org.springframework.security.core.userdetails.User
 [Username=user, Password=[PROTECTED], Enabled=true, AccountNonExpired=true, CredentialsNonExpired=true,
 AccountNonLocked=true, Granted Authorities=[ROLE_ADMIN]], Credentials=[PROTECTED], Authenticated=true,
 Details=WebAuthenticationDetails [RemoteIpAddress=0:0:0:0:0:0:0:1, SessionId=null], Granted Authorities=[ROLE_ADMIN]]
```

This shows how the `Authentication` object looks before and after successful authentication: **the authenticated status changed to true**.

> **Correction (from the original Q&A in the architecture notes):** the `AuthenticationManager` usually returns a **new, richer** `Authentication` object, not the same instance with a flag flipped.

**Components involved**

| Component | Responsibility |
|---|---|
| `UsernamePasswordAuthenticationFilter` | Intercepts `POST /login`, extracts username/password |
| `AuthenticationManager` | Decides which `AuthenticationProvider` to use |
| `DaoAuthenticationProvider` (common) | Uses `UserDetailsService` + `PasswordEncoder` |
| `UserDetailsService` | Loads the user from the DB (by username) |
| `SecurityContextHolder` | Stores the authenticated `Authentication` object |

**Key points:** before authentication → `authenticated = false`; after → `authenticated = true`. The `Authentication` object carries user info, authorities and status. `SecurityContext` holds the `Authentication`. `HttpSessionSecurityContextRepository` persists the `SecurityContext` in the session for stateful authentication.

---

## 6. Flow 2: every request after login

After authentication, the user calls other APIs. Now `SecurityContextHolderFilter` does the work, **not** `UsernamePasswordAuthenticationFilter`: every subsequent request just passes the session id to the server.

![svg](<svgs/04-subsequent-request-flow.svg>)

**What is this?** It shows how the `SecurityContext` is **loaded** from the `HttpSession` at the beginning of a request and **saved** back to the `HttpSession` at the end of the request, and how authorization is performed using `AuthorizationFilter`.

**Key idea:** once a user is authenticated, Spring Security stores the `Authentication` object inside the `SecurityContext`. The `SecurityContext` is stored in the `HttpSession`. For every request, Spring Security loads it from the session and sets it in `SecurityContextHolder`.

| Step | What happens |
|---|---|
| 1 | `SecurityContextHolderFilter` (first filter in the chain) **passes the request** to `HttpSessionSecurityContextRepository` to load the `SecurityContext` |
| 2 | The repository **tries to fetch the HttpSession** based on the JSESSIONID (SESSION) cookie |
| 3 | If the session is found, it **gets the SecurityContext** from it. If the HttpSession is not valid or not found, the user needs to **re-authenticate** (log in again) |
| 4 | The repository **returns the SecurityContext** from the HttpSession (it may be empty) |
| 5 | The filter **stores the SecurityContext in SecurityContextHolder**, so the `Authentication` object is available for the complete lifecycle of the request. If none was found, it creates an empty `SecurityContext` |
| 6 | The filter **passes the SecurityContextHolder** to the next filter |
| 7 | `AuthorizationFilter` reads the `Authentication` from `SecurityContextHolder` and validates whether the user has the required role/permission for the requested resource. Not authorized → **Access Denied (403)**; authorized → the request continues |
| 8 | The request continues to the next filter / controller |
| 9 | After the request is processed (end of the filter chain), the `SecurityContext` is saved back to the `HttpSession` (if it changed) using `HttpSessionSecurityContextRepository` |
| 10 | The same session can be used for the next request without logging in again |

**Important classes**

| Class | Role |
|---|---|
| `SecurityContextHolder` | Holds the `SecurityContext` for the current thread |
| `SecurityContext` | Holds the `Authentication` |
| `Authentication` | Contains principal, authorities, credentials, etc. |
| `HttpSessionSecurityContextRepository` | Loads / saves the `SecurityContext` in the session |
| `SecurityContextHolderFilter` | Loads the context at the start of each request |
| `AuthorizationFilter` | Checks authorization (roles/permissions) |

**Key points:** session-based (stateful) mechanism · the JSESSIONID cookie identifies the session · `SecurityContext` is stored in the `HttpSession` · `SecurityContextHolderFilter` loads it at the beginning of each request · `AuthorizationFilter` uses it to decide access · the context lives in the session for the next request.

> **Spring Security 6 note:** `SecurityContextPersistenceFilter` (older versions, and the hand-drawn notes) was replaced by `SecurityContextHolderFilter`. The new filter only **loads** the context; saving it at login is done explicitly by the authentication filter (form login does this for you).

---

## 7. Sessions: timeout and storing them in the DB

**Users table** (the user already exists from the previous "User Creation" notes). The password is stored **hashed**:

```sql
SELECT * FROM USER_AUTH;
```

| ID | PASSWORD | ROLE | USERNAME |
|---|---|---|---|
| 1 | `$2a$10$euzihUhyp4exMejDkyDb0eK2q49sqTcG8EShOnT2GmaL7lxvIeOfO` | ROLE_USER | my_username |

**Session timeout.** By default the HTTP session lives for **30 minutes** (depends on the servlet container), but we can configure it:

```properties
server.servlet.session.timeout=1m
```

Now the session expires after **1 minute of inactivity**. If the user keeps making requests, it does **not** expire: each request resets the timer, so it expires only after 1 minute without any activity.

**Storing the session in the DB.** Add this dependency to `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-jdbc</artifactId>
</dependency>
```

and this config to `application.properties`:

```properties
spring.session.store-type=jdbc

## create session table for me
spring.session.jdbc.initialize-schema=always

server.servlet.session.timeout=5m
```

Spring Boot automatically creates and manages the **`SPRING_SESSION`** table (plus `SPRING_SESSION_ATTRIBUTES`) for us. The expiry time keeps moving forward as long as the user keeps sending requests.

```sql
SELECT * FROM SPRING_SESSION;
```

| PRIMARY_ID | SESSION_ID | CREATION_TIME | LAST_ACCESS_TIME | MAX_INACTIVE_INTERVAL | EXPIRY_TIME | PRINCIPAL_NAME |
|---|---|---|---|---|---|---|
| 308bfed3-98fe-4d29-8745-b8df60b71fdc | a3d2b136-57c8-4211-983e-8cd8871385f8 | 1742579548528 | 1742579548542 | 300 | 1742579848542 | user |

- `MAX_INACTIVE_INTERVAL = 300` seconds = the 5-minute timeout.
- `EXPIRY_TIME = LAST_ACCESS_TIME + 300 000 ms`, pushed forward on every request.
- `PRINCIPAL_NAME = user`: whose session it is.

> **Spring Boot 3 note:** `spring.session.store-type` was removed in Spring Boot 3.0. Having `spring-session-jdbc` on the classpath is enough, so the property is harmless but unnecessary.

---

## 8. What you see in the browser (network tab)

**1. Login form submission: `POST /login` → Payload tab (Form Data)**

```text
username: user
password: b5341001-1e0d-4bad-9440-0f8b1c51cfa9
_csrf:    fFrZDNfWkRwEM9Z0Cvuu0zIq5mqv75itOKlveqKLgrm7u5wlSDy4au_hqSUpAOEXPdaatlcYywiYja-AAMsNQsHpsouPgv0W
```

(This run used Spring Boot's generated password. The hidden `_csrf` token is added to the form automatically, because CSRF protection is on.)

**2. Login response: `POST /login` → Headers tab**

```text
General
  Request URL:      http://localhost:8080/login
  Request Method:   POST
  Status Code:      302 Found
  Remote Address:   [::1]:8080
  Referrer Policy:  strict-origin-when-cross-origin

Response Headers
  Cache-Control:    no-cache, no-store, max-age=0, must-revalidate
  Connection:       keep-alive
  Content-Length:   0
  Date:             Sat, 22 Mar 2025 09:29:31 GMT
  Expires:          0
  Keep-Alive:       timeout=60
  Location:         http://localhost:8080/
  Pragma:           no-cache
  Set-Cookie:       SESSION=MGE3M2M3YjUtNDhlMi00NzFlLThjOGEtZjkwODM5Mzc5YzBj; Path=/; HttpOnly; SameSite=Lax
```

Since `spring-session-jdbc` is used, the cookie is named **`SESSION`** (not `JSESSIONID`). `HttpOnly` means JavaScript can't read it, and `SameSite=Lax` limits cross-site sending.

**3. Next request: `GET http://localhost:8080/users`.** The browser sends the cookie automatically:

```text
Request Headers
  Accept:          text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,...
  Accept-Encoding: gzip, deflate, br, zstd
  Accept-Language: en-GB,en-US;q=0.9,en;q=0.8
  Connection:      keep-alive
  Cookie:          JSESSIONID=AA681DA22BA3F7D5856520AA51938339; SESSION=MGE3M2M3YjUtNDhlMi00NzFlLThjOGEtZjkwODM5Mzc5YzBj
  Host:            localhost:8080

Response Headers (part)
  X-Frame-Options:  DENY
  X-Xss-Protection: 0

Body: []
```

(The `JSESSIONID` cookie is a leftover from an earlier run with in-memory Tomcat sessions; Spring Session only uses `SESSION`. `X-Frame-Options: DENY` and `X-Xss-Protection: 0` are Spring Security's default security headers.)

---

## 9. Customising form login

Say we want to change a few things:
- the default login and logout page,
- relax authentication on a few endpoints (public APIs),
- etc.

Then we **override the default `SecurityFilterChain`** with our own bean:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/users").permitAll()   // users api is a public api, all other requests must be authenticated
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

**Full custom setup (Spring Boot 3 / Security 6):**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/login", "/css/**", "/js/**", "/img/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")                  // GET login page
                .loginProcessingUrl("/login")         // POST login url
                .defaultSuccessUrl("/dashboard")      // default success
                .failureUrl("/login?error")           // failure url
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")                 // POST /logout
                .logoutSuccessUrl("/login?logout")
                .invalidateHttpSession(true)
                .deleteCookies("JSESSIONID")          // "SESSION" when using Spring Session
                .permitAll()
            )
            .csrf(csrf -> csrf.disable());           // for simplicity only — keep CSRF ON for form login (section 15)

        return http.build();
    }
}
```

(The hand-written notes say `.successUrl(...)`. The real method is **`defaultSuccessUrl(...)`**; `defaultSuccessUrl("/x", true)` always goes there, ignoring the saved request.)

- **`loginPage()`** → the page that shows the login form (default `/login`).
- **`loginProcessingUrl()`** → the URL that processes the login form (must match the form's `action`).
- **CSRF is enabled by default.** For an HTML form you need to include the CSRF token.

**HTML login page (`src/main/resources/templates/login.html`, Thymeleaf):**

```html
<form action="/login" method="post">
    <h2>Login</h2>
    <input type="text" name="username" placeholder="Username" required />
    <input type="password" name="password" placeholder="Password" required />
    <button type="submit">Login</button>
</form>

<p th:if="${param.error}" style="color:red;">Invalid username or password</p>
<p th:if="${param.logout}" style="color:green;">Logged out successfully</p>
```

**CSRF in the form** (Thymeleaf adds the first one automatically when you use `th:action="@{/login}"`):

```html
<input type="hidden" name="_csrf" th:value="${_csrf.token}"/>
<input type="hidden" name="_csrf_header" th:value="${_csrf.headerName}"/>   <!-- header name, useful for JavaScript/AJAX -->
```

A custom login page also needs a controller that returns the view:

```java
@Controller
public class LoginController {
    @GetMapping("/login")
    public String login() {
        return "login";          // templates/login.html
    }
}
```

---

## 10. Loading users from the database (UserDetailsService)

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public CustomUserDetailsService(UserRepository repo, PasswordEncoder encoder) {
        this.userRepository = repo;
        this.passwordEncoder = encoder;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        com.example.entity.User user = userRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        return org.springframework.security.core.userdetails.User
                .withUsername(user.getUsername())
                .password(user.getPassword())                       // already BCrypt-hashed in the DB
                .roles(user.getRole().replace("ROLE_", ""))         // roles() adds "ROLE_" again
                .build();
    }
}
```

(Fully qualified names avoid the clash between your `User` entity and Spring's `User`. The `PasswordEncoder` isn't needed inside `loadUserByUsername`: `DaoAuthenticationProvider` uses the `PasswordEncoder` **bean** to compare passwords, so just make sure one exists, e.g. `@Bean PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }`.)

**User table example**

| id | username | password | role |
|---|---|---|---|
| 1 | mohit | `$2a$10$…` | ROLE_ADMIN |

**Role table example**

| id | name |
|---|---|
| 1 | ROLE_ADMIN |
| 2 | ROLE_USER |

---

## 11. Authorization (roles) and 403

Form-based authentication is clear, but one thing is left: the **AuthorizationFilter**.

Once the user is authenticated and tries to access a resource, an **authorization check is mandatory** to make sure the user has permission to access it. By default, Spring Security doesn't restrict resources by role; we have to do it ourselves.

![svg](<svgs/06-authorization-check.svg>)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/users").hasRole("USER")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

**application.properties**

```properties
#creating username and password and assigning the ROLE to the user
spring.security.user.name=user
spring.security.user.password=pass
spring.security.user.roles=USER

#just for storing the session details in DB
spring.session.store-type=jdbc
spring.session.jdbc.initialize-schema=always
server.servlet.session.timeout=5m
```

Now any user trying to access `/users` must have the **`ROLE_USER`** role.
- With `hasRole`, you don't add `"ROLE_"`: it's prepended automatically (`hasRole("USER")` checks the authority `ROLE_USER`).
- `AuthorizationFilter` checks whether the endpoint has a restriction (a required role). If yes, it compares the roles in the `SecurityContext` with what the endpoint requires.
- If the required role is missing, it throws a **FORBIDDEN** exception. The browser shows Spring Boot's error page:

```text
Sat Mar 22 16:48:44 IST 2025
There was an unexpected error (type=Forbidden, status=403).
```

Role names are just strings (ADMIN, USER, ANONYMOUS, …), but should have a clear meaning. **A user can have more than one role:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/users").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

```properties
#creating username and password and assigning the ROLE to the user
spring.security.user.name=user
spring.security.user.password=pass
spring.security.user.roles=USER,ADMIN

#just for storing the session details in DB
spring.session.store-type=jdbc
spring.session.jdbc.initialize-schema=always
server.servlet.session.timeout=5m
```

**Authorization has 2 phases:**

![svg](<svgs/10-authorization-two-phases.svg>)

1. **Authorization check as part of the Security Filter** (`AuthorizationFilter` + URL rules, as above).
2. **Authorization check after the request passes the security filters and reaches the controller** (method security, e.g. `@PreAuthorize`). This is common to all authentication methods (Form, Basic, JWT) and is covered in the method-security notes.

---

## 12. Controlling sessions per user

One user can keep logging in from different browsers. To limit the number of sessions per user:

![svg](<svgs/07-maximum-sessions-per-user.svg>)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/users").hasRole("USER")
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .maximumSessions(1)
                .maxSessionsPreventsLogin(true)
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

- I'm already logged in on one browser.
- When I try to log in through a **different browser with the same user**, the login page shows:

```text
Please sign in
Maximum sessions of 1 for this principal exceeded
```

- `maxSessionsPreventsLogin(true)` → **block the new login**.
- `maxSessionsPreventsLogin(false)` (default) → allow the new login and **expire the oldest session** instead.
- Session counting needs Spring Security to hear about session destruction (Spring Boot registers `HttpSessionEventPublisher` for you when needed; with Spring Session use `SpringSessionBackedSessionRegistry` for a cluster-wide count).

---

## 13. Session creation policies

![svg](<svgs/09-session-creation-policies.svg>)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/users").hasRole("USER")
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
            )
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

| Policy | Description |
|---|---|
| `IF_REQUIRED` | An HttpSession is only created when needed (**DEFAULT**). E.g. for a public API that needs no authentication, no HttpSession is created with this policy. |
| `ALWAYS` | An HttpSession is always created; if one is already present, it's used. E.g. even for a public API that needs no authentication, an HttpSession is created with this policy. |
| `NEVER` | Doesn't create a session, but uses one if it's present. |
| `STATELESS` | No session is created. Used for stateless applications (JWT, Basic). Form login needs a session, so don't combine it with `STATELESS`. |

---

## 14. After login and after logout

**After successful login**
- The authenticated `Authentication` is stored in `SecurityContextHolder`.
- With the default (stateful) setup, an **HttpSession is created**.
- The user is redirected to the originally requested URL (or `successUrl()` / the default target).

**After logout** (`POST /logout`)
- The session is **invalidated**.
- `SecurityContextHolder` is **cleared**.
- The user is redirected to `logoutSuccessUrl()` (default `/login?logout`).

---

## 15. Stateful vs stateless, advantages & disadvantages

| Stateful (default with form login) | Stateless |
|---|---|
| Uses an HTTP session (JSESSIONID cookie) | No session; the server doesn't remember the user |
| The server remembers the user between requests | Uses JWT or tokens instead of form login |
| Suitable for traditional web apps | Suitable for REST APIs / SPAs |

**Disadvantages of form-based authentication**

1. **Vulnerable to security issues like CSRF and session hijacking.** CSRF protection is enabled by default for form login, and **we should not disable it**:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            )
            .csrf(csrf -> csrf.disable()) // we should not do this for form based authentication
            .formLogin(Customizer.withDefaults());

        return http.build();
    }
}
```

   (Session hijacking: protect the cookie with `HttpOnly`, `Secure` (HTTPS), `SameSite`. Spring Security also changes the session id at login to prevent **session fixation**.)

2. **Session management is a big overhead**, and in distributed systems it can cause scalability issues.

3. **Database load:** with multiple servers we may need to store sessions in a DB or cache, which costs memory and lookup time and can add latency.

---

## 16. Key points

- Form login is the default and easy to use.
- `UsernamePasswordAuthenticationFilter` handles the login.
- On success → `SecurityContextHolder` is populated (and saved in the session).
- On failure → redirected to `/login?error`.
- You can customise the login page, URLs, success and failure handling.
- On every later request, `SecurityContextHolderFilter` loads the login from the session; `AuthorizationFilter` checks roles.

---

## 17. Interview Questions

**Q1. What is form-based authentication and why is it called stateful?**
The user logs in once through an HTML form. The server stores the authenticated `SecurityContext` in an HTTP session and gives the browser a session cookie, then recognises the user from that cookie on later requests. The server keeps state, hence "stateful".

**Q2. Walk through what happens when an unauthenticated user opens `/dashboard`.**
Anonymous user → `AuthorizationFilter` denies → `ExceptionTranslationFilter` saves the request and redirects (302) to `/login` → login page → `POST /login` → `UsernamePasswordAuthenticationFilter` → `AuthenticationManager` → `DaoAuthenticationProvider` (`UserDetailsService` + `PasswordEncoder`) → success → context saved in the session, `Set-Cookie` → 302 back to `/dashboard` → the next request is authorised via the cookie.

**Q3. Which filter handles login and which handles subsequent requests?**
`UsernamePasswordAuthenticationFilter` handles `POST /login`. On later requests `SecurityContextHolderFilter` loads the `SecurityContext` from the session (via `HttpSessionSecurityContextRepository`), and `AuthorizationFilter` checks access.

**Q4. How are sessions shared across multiple server instances?**
Store them in a shared store with Spring Session (JDBC → `SPRING_SESSION` table, or Redis). Otherwise use sticky sessions at the load balancer (worse: a server failure loses its sessions).

**Q5. Why is the cookie called `SESSION` instead of `JSESSIONID`?**
`JSESSIONID` is the servlet container's (Tomcat's) session cookie. Spring Session replaces the container's session handling and names its cookie `SESSION` by default.

**Q6. How does session timeout work?**
`server.servlet.session.timeout` (default 30 min) is an **inactivity** timeout: every request extends it. After that much idle time the session expires, and the next request is redirected to login.

**Q7. `hasRole("USER")` vs `hasAuthority("ROLE_USER")`?**
Same check: `hasRole` adds the `ROLE_` prefix automatically. `hasAuthority` uses the exact string, which is useful for fine-grained permissions like `orders:read`.

**Q8. What does `maximumSessions(1)` do, and what's `maxSessionsPreventsLogin`?**
It limits concurrent sessions per user. With `true`, a second login is rejected ("Maximum sessions of 1 for this principal exceeded"); with `false` (default), the oldest session is expired instead.

**Q9. Explain the session creation policies.**
`IF_REQUIRED` (default, create when needed), `ALWAYS`, `NEVER` (don't create, but use an existing one), `STATELESS` (never create or use; for token-based APIs).

**Q10. Why must CSRF stay enabled for form login?**
The browser automatically attaches the session cookie to cross-site requests, so an attacker's page could make the victim's browser perform actions. The per-session CSRF token (hidden `_csrf` field) proves the request came from your own page.

**Q11. What is session fixation and how does Spring Security prevent it?**
An attacker makes the victim use a session id the attacker already knows, then waits for the victim to log in. Spring Security changes the session id on successful authentication (`changeSessionId`) by default.

**Q12. Disadvantages of form login?**
CSRF / session hijacking exposure, session management overhead, scaling across servers needs a shared session store, extra DB/cache load and latency. For REST APIs and mobile clients, stateless JWT/OAuth2 is usually preferred.
