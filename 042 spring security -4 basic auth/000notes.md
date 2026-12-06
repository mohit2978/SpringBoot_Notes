# Spring Boot Security, Part 4: Basic Authentication

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request, green = response, red = error), the active box lights up, and the yellow bar at the bottom explains each step.
>
> Everything from the three hand-drawn cheat sheets, the Postman screenshots and the debugger screenshots is written out as text below.

## Table of contents
1. [What is Basic Authentication?](#1-what-is-basic-authentication)
2. [How it works on the wire (401 → retry with header → 200)](#2-how-it-works-on-the-wire-401--retry-with-header--200)
3. [Base64 is not encryption](#3-base64-is-not-encryption)
4. [Step 1: create a user](#4-step-1-create-a-user)
5. [Step 2: send the request (Postman / cURL / browser)](#5-step-2-send-the-request-postman--curl--browser)
6. [BasicAuthenticationFilter: what it does with the header](#6-basicauthenticationfilter-what-it-does-with-the-header)
7. [Why the Authorization header and not the body?](#7-why-the-authorization-header-and-not-the-body)
8. [Flow of Basic Authentication inside Spring Security](#8-flow-of-basic-authentication-inside-spring-security)
9. [The Authentication object before and after](#9-the-authentication-object-before-and-after)
10. [Which AuthenticationProvider is chosen? DaoAuthenticationProvider and SecurityContextHolder](#10-which-authenticationprovider-is-chosen-daoauthenticationprovider-and-securitycontextholder)
11. [What do we need to implement it?](#11-what-do-we-need-to-implement-it)
12. [Other ways to configure users](#12-other-ways-to-configure-users)
13. [Is every filter executed? Filter chain position](#13-is-every-filter-executed-filter-chain-position)
14. [Stateless: every request is authenticated again](#14-stateless-every-request-is-authenticated-again)
15. [Disadvantages, when to use, key points](#15-disadvantages-when-to-use-key-points)
16. [Interview questions](#16-interview-questions)

---

## 1. What is Basic Authentication?

- Basic Authentication is a **simple HTTP authentication scheme built into the HTTP protocol** (RFC 7617).
- The client sends **username and password with every request** using the `Authorization` header:

```text
Authorization: Basic <base64(username:password)>
```

- It's a **stateless** authentication method. Stateless means the **server does not maintain the user's authentication state** (no session).
- Credentials are **encoded using Base64, not encrypted**, which makes it insecure over HTTP. **Always use HTTPS.**

**Use cases:** internal services, APIs, testing, or anywhere it runs over HTTPS and you want quick, simple security.

---

## 2. How it works on the wire (401 → retry with header → 200)

![svg](<svgs/01-basic-auth-handshake.svg>)

| # | Direction | Message |
|---|---|---|
| 1 | Client → Server | Request to a protected resource: `GET /api/data` |
| 2 | Server → Client | `401 Unauthorized` with `WWW-Authenticate: Basic realm="RealmName"` |
| 3 | Client → Server | Request with credentials: `Authorization: Basic dXNlcjpwYXNz` (Base64 of `username:password`) |
| 4 | Server | Validates the credentials |
| 5 | Server → Client | `200 OK` + response body |

The `WWW-Authenticate: Basic` header is what makes a **browser show its built-in login popup**. Postman and cURL skip steps 1-2 and send the header directly.

**HTTP header example:**

```text
Authorization: Basic dXNlcjpwYXNz        (Base64 of username:password)

username:password  ⟹  Base64 encode
user:pass          ⟹  dXNlcjpwYXNz
```

---

## 3. Base64 is not encryption

![svg](<svgs/02-base64-is-not-encryption.svg>)

- **Base64 is NOT encryption. Anyone can decode it.** It only turns bytes into header-safe characters.
- **Always use it over HTTPS** to protect the credentials.

```bash
echo -n 'user:pass' | base64          # dXNlcjpwYXNz
echo 'dXNlcjpwYXNz' | base64 -d       # user:pass
echo -n 'mohit:1234' | base64         # bW9oaXQ6MTIzNA==
```

---

## 4. Step 1: create a user

All the possible ways to create users (in-memory, dynamically, stored in a DB with BCrypt, the industry-standard approach) were covered in **Part 2: Username & Password Creation** (the `USER_AUTH` table with `ID=1`, `PASSWORD=$2a$10$euzihUhyp4exMejDkyDb0eK2q49sqTcG8EShOnT2GmaL7lxvIeOfO`, `ROLE=ROLE_USER`, `USERNAME=my_username`). Check that part if there's any doubt about user creation.

For testing, create a user in **application.properties**:

```properties
#creating username and password and assigning the ROLE to the user
spring.security.user.name=user
spring.security.user.password=pass
spring.security.user.roles=ADMIN
```

> If you define **no** user at all, Spring Boot creates a default user `user` and prints a password at startup:
> ```text
> Using generated security password: 7a1b3c4d-xxxx-xxxx-xxxx-xxxxxxxxxxxx
> This generated password is for development use only. Your security configuration must be updated before running your application in production.
> ```
> As soon as you configure your own user, the default user is not created.

---

## 5. Step 2: send the request (Postman / cURL / browser)

**Postman:** `GET localhost:8080/api/users` → **Authorization** tab → Auth Type **Basic Auth** → Username `user`, Password `pass`. ("The authorization header will be automatically generated when you send the request.")

Postman then **automatically generates** the header (Headers tab, 8 headers):

| Key | Value |
|---|---|
| Authorization | `Basic dXNlcjpwYXNz` |

**cURL:**

```bash
curl -u mohit:1234 http://localhost:8080/api/data          # -u username:password, curl builds the header
# or
curl -H "Authorization: Basic bW9oaXQ6MTIzNA==" http://localhost:8080/api/data
```

**Browser:** opening the URL shows the browser's **login popup** (because of `WWW-Authenticate: Basic`); enter username and password.

---

## 6. BasicAuthenticationFilter: what it does with the header

The request goes to **`BasicAuthenticationFilter`**, which uses **`BasicAuthenticationConverter.convert()`**:

```java
@Override
public UsernamePasswordAuthenticationToken convert(HttpServletRequest request) {
    /*
    Reads Authorization Header
    */
    String header = request.getHeader(HttpHeaders.AUTHORIZATION);

    if (header == null) {
        return null;
    }

    header = header.trim();

    if (!StringUtils.startsWithIgnoreCase(header, AUTHENTICATION_SCHEME_BASIC)) {
        return null;
    }

    if (header.equalsIgnoreCase(AUTHENTICATION_SCHEME_BASIC)) {
        throw new BadCredentialsException("Empty basic authentication token");
    }

    byte[] base64Token = header.substring(6).getBytes(StandardCharsets.UTF_8);
    /*
    Decode the encoded username and password
    */
    byte[] decoded = decode(base64Token);

    String token = new String(decoded, getCredentialsCharset(request));
    int delim = token.indexOf(":");
    if (delim == -1) {
        throw new BadCredentialsException("Invalid basic authentication token");
    }
    UsernamePasswordAuthenticationToken result = UsernamePasswordAuthenticationToken
            .unauthenticated(token.substring(0, delim), token.substring(delim + 1));
    result.setDetails(this.authenticationDetailsSource.buildDetails(request));
    return result;
}
```

**Debugging this method:** after decoding, we can see exactly what username and password the client sent:

```text
this        = {BasicAuthenticationConverter@12142}
request     = {HeaderWriterFilter$HeaderWriterRequest@12143}
header      = "Basic dXNlcjpwYXNz"
base64Token = {byte[12]@12167} [100, 88, 78, 108, 99, 106, 112, 119, 89, 88, 78, 122]   ← "dXNlcjpwYXNz"
decoded     = {byte[9]@12177}  [117, 115, 101, 114, 58, 112, 97, 115, 115]               ← "user:pass"
token       = "user:pass"
```

**What the filter does, step by step:**
- It's responsible for Basic Authentication and looks for the `Authorization` header.
- If the header is **missing or not Basic** → it **skips** and continues the filter chain.
- If the header **is present**:
  1. decode the Base64 to get `username:password`,
  2. create a `UsernamePasswordAuthenticationToken` (**unauthenticated**),
  3. call `AuthenticationManager.authenticate(token)`,
  4. on success → store it in `SecurityContextHolder`,
  5. on failure → send **401** with the `WWW-Authenticate` header (via `BasicAuthenticationEntryPoint`).

---

## 7. Why the Authorization header and not the body?

![svg](<svgs/08-why-credentials-in-header.svg>)

Why do we send the username and password in the `Authorization` header, and not in the request body or some other way?

1. **Standard:** HTTP standardization (RFC 7617) defines this format, so it's universally accepted across APIs and clients. Without a standard, some APIs would expect headers, some the body, etc., which is hard to deal with across many APIs and clients.
2. **Security:** web servers sometimes **log the request body** for debugging or analytics, while headers are typically not logged. This reduces the risk of exposing the client's username and password.
3. **Support for every HTTP request:** besides POST and PUT, requests like **GET** don't have a request body. With a header, credentials can be sent consistently for every API.

---

## 8. Flow of Basic Authentication inside Spring Security

If the form-based authentication flow (Part 3: the `/login` → `Set-Cookie: JSESSIONID=#1` → `Cookie: JSESSIONID=#1` → session lookup → "fulfil request" or "redirect to login page" sequence) is clear, this flow is very similar. The difference: **no session, no login page; the credentials come in every request**.

Where it sits: Request → **Tomcat** (servlet container) → **Filters chain** (Filter1 → **Security Filter Chain** → Filter n) → DispatcherServlet (or Servlets 2…n) → Interceptors → Controller. The response goes back the same way.

### 8.1 High-level flow

![svg](<svgs/03-high-level-flow.svg>)

| # | Step |
|---|---|
| 1 | **Client** (browser / Postman) sends a request to a protected resource |
| 2 | **Spring Security Filter Chain** (many filters, executed in a defined order) → **`BasicAuthenticationFilter`** looks for the `Authorization` header |
| 3 | **`AuthenticationManager`** delegates to a provider |
| 4 | **`AuthenticationProvider`** authenticates |
| 5 | **`UserDetailsService`** loads user details from the **user store** (DB / in-memory / LDAP etc.) |
| 6 | On success → an **Authentication object** is returned |
| 7 | It's **stored in `SecurityContextHolder`** and the request continues to the controller |
| 8 | **Response:** `200 OK` (or `401 Unauthorized`) |

### 8.2 Detailed internal flow (steps 1-9)

![svg](<svgs/04-basic-auth-internal-flow.svg>)

| # | Component | What happens |
|---|---|---|
| 1 | `BasicAuthenticationFilter` | **Decodes the Authorization header** (`Basic <Base64(username:password)>`) |
| 2 | → `AuthenticationManager` | **Creates and passes the "Authentication" object** (unauthenticated `UsernamePasswordAuthenticationToken`) |
| 3 | `AuthenticationManager` → `AuthenticationProvider` | **Delegates authentication**. The default implementation is `ProviderManager`: it holds a list of AuthenticationProviders and tries each provider until one authenticates. Here: `DaoAuthenticationProvider` (handles username/password) |
| 4 | → `PasswordEncoder` | The **incoming raw password is hashed / matched** (encodes the raw password, e.g. BCrypt) |
| 5 | → `UserDetailsService` («interface») | **Fetches UserDetails** (username, password, roles etc.), either from `InMemoryUserDetailsManager` (manages username/password in memory) or `JdbcUserDetailsManager` (manages username/password in the **DB**) |
| 6 | `DaoAuthenticationProvider` | **Validates the incoming username and hashed password** against the stored username and hashed password |
| 7 | Provider → Manager | Returns the **updated "Authentication" object (authenticated)** |
| 8 | Manager → Filter | **Returns** the fully authenticated "Authentication" object |
| 9 | `BasicAuthenticationFilter` | **Saves the Authentication object** in the SecurityContext (`SecurityContextHolder` → `SecurityContext` → Authentication stored there) |
| 10 | `AuthorizationFilter` | **Uses the Authentication from the SecurityContext** to decide whether the user has permission to access the requested resource |

**What each component does:**
- **AuthenticationManager:** receives the Authentication object, decides which AuthenticationProvider to use, delegates authentication, returns the authenticated object.
- **AuthenticationProvider:** knows how to authenticate (e.g. username/password), validates the credentials, returns an authenticated object on success.
- **ProviderManager:** holds the list of AuthenticationProviders and tries each one until one authenticates.
- **PasswordEncoder:** encodes/matches the raw password (e.g. BCrypt).

**Key idea:**
- ✓ The filter creates an **unauthenticated** Authentication object.
- ✓ AuthenticationManager & provider **validate** it.
- ✓ On success, the **authenticated** object is returned and stored in the SecurityContext.

---

## 9. The Authentication object before and after

![svg](<svgs/05-authentication-object-before-after.svg>)

**Before (not authenticated)**, as created by the filter. "This is how the Authentication object looks currently; Authenticated is false":

```text
UsernamePasswordAuthenticationToken [Principal=user, Credentials=[PROTECTED], Authenticated=false,
Details=null, Granted Authorities=[]]
```

**After successful authentication**. "This is how the Authentication object looks after successful authentication; Authenticated status changed to true":

```text
UsernamePasswordAuthenticationToken [Principal=org.springframework.security.core.userdetails.User
[Username=user, Password=[PROTECTED], Enabled=true, AccountNonExpired=true, CredentialsNonExpired=true,
AccountNonLocked=true, Granted Authorities=[ROLE_ADMIN]], Credentials=[PROTECTED], Authenticated=true,
Details=WebAuthenticationDetails [RemoteIpAddress=0:0:0:0:0:0:0:1, SessionId=null], Granted
Authorities=[ROLE_ADMIN]]
```

| Field | Before | After |
|---|---|---|
| Principal | `user` (just the string) | `org.springframework.security.core.userdetails.User` (full UserDetails) |
| Credentials | `[PROTECTED]` | `[PROTECTED]` |
| Authenticated | `false` | **`true`** |
| Authorities | `[]` | `[ROLE_ADMIN]` |
| Details | `null` | `WebAuthenticationDetails [RemoteIp…, SessionId=null]` |

`SessionId=null` confirms that **no session** was involved.

---

## 10. Which AuthenticationProvider is chosen? DaoAuthenticationProvider and SecurityContextHolder

**Which provider will be chosen?**
- `AuthenticationManager` doesn't know which provider to use for a token.
- It tries providers in order (as configured).
- Each provider supports a specific Authentication type.
- The **first provider whose `supports(Class)` matches the token type** is used.

**For Basic Auth:** `BasicAuthenticationFilter` creates a `UsernamePasswordAuthenticationToken`, so the provider that supports `UsernamePasswordAuthenticationToken` is used. Typically that's **`DaoAuthenticationProvider`** (for DB users; it implements UserDetailsService-based authentication).

**What happens inside `DaoAuthenticationProvider`:**
1. Calls `UserDetailsService.loadUserByUsername(username)`.
2. `UserDetailsService` loads the user from DB / in-memory / LDAP.
3. Compares the provided password with the stored password using `PasswordEncoder`.
4. Additional checks: account locked, disabled, expired, etc.
5. If all checks pass → returns a fully authenticated Authentication object; otherwise → throws `AuthenticationException`.

**UserDetails (loaded):** username, password (encoded), authorities/roles, accountNonExpired, accountNonLocked, credentialsNonExpired, enabled.

**SecurityContextHolder:**
- On successful authentication, the Authentication object is stored in `SecurityContextHolder`.
- It uses a **ThreadLocal** by default.
- All downstream components (controllers, services, method security) can get the current user from it:

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
Collection<? extends GrantedAuthority> roles = auth.getAuthorities();
```

---

## 11. What do we need to implement it?

**pom.xml**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

**application.properties**

```properties
#creating username and password and assigning the ROLE to the user, or create users dynamically (your choice)
spring.security.user.name=user
spring.security.user.password=pass
spring.security.user.roles=ADMIN,USER
```

**SecurityConfig.java**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                /*
                Added for authorization
                */
                .requestMatchers("/api/users").hasAnyRole("USER")
                .anyRequest().authenticated())
            .sessionManagement(session -> session
                /*
                It's a stateless method. Form login uses IF_REQUIRED (create a session only if required)
                */
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            /*
            Since it's stateless, CSRF is not required. CSRF is needed where we have a session (cookie)
            */
            .csrf(csrf -> csrf.disable())
            /*
            Basic authentication method to be used, overriding the default form one
            */
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

Notes:
- `/api/users` needs `ROLE_USER`. With the first properties example (`roles=ADMIN` only), the user would get **403 Forbidden** on `/api/users`, which is why the second example uses `roles=ADMIN,USER`.
- `.roles("USER")` / `spring.security.user.roles=USER` store the authority as **`ROLE_USER`** (prefixed internally), and `hasRole("USER")` checks for `ROLE_USER`.
- In Spring Security 6, `BasicAuthenticationFilter` saves the context in a request attribute (not the session) by default, so Basic Auth is effectively stateless anyway. `STATELESS` additionally makes sure no other part of the app creates a session.

---

## 12. Other ways to configure users

**Option 1: application.properties** (above).

**Option 2: Spring Security configuration with an in-memory user (`{noop}` = no encoding, dev only):**

```java
@Bean
public InMemoryUserDetailsManager userDetailsService() {
    UserDetails user = User.withUsername("mohit")
            .password("{noop}1234")      // {noop} means no encoding
            .roles("USER", "ADMIN")
            .build();
    return new InMemoryUserDetailsManager(user);
}
```

**Option 3 (recommended): custom user with a PasswordEncoder:**

```java
@Bean
public UserDetailsService userDetailsService(PasswordEncoder encoder) {
    UserDetails user = User.builder()
            .username("mohit")
            .password(encoder.encode("1234"))
            .roles("USER", "ADMIN")
            .build();
    return new InMemoryUserDetailsManager(user);
}

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();   // strong hashing
}
```

Notes:
- `{noop}` is for plain text, **only for dev**.
- In production use a `PasswordEncoder` (and users from a DB, Part 2).
- Roles are prefixed with `ROLE_` internally (`ROLE_USER`).

**Minimal config (all endpoints protected) and disabling Basic Auth for specific endpoints:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**", "/health").permitAll()   // no credentials needed
                .anyRequest().authenticated()                           // all other endpoints protected
            )
            .httpBasic(Customizer.withDefaults())   // enable basic auth
            .csrf(csrf -> csrf.disable());          // for stateless APIs
        return http.build();
    }
}
```

---

## 13. Is every filter executed? Filter chain position

![svg](<svgs/06-filter-chain-position.svg>)

**Is every filter executed?**
- Every request goes through the **entire filter chain** in the configured order.
- But not every filter does heavy work for every request: **each filter decides internally whether to process or just pass the request on**.
- Example: `BasicAuthenticationFilter` checks the header. If it's not present → it just calls `chain.doFilter(req, res)` and skips authentication.

**Default Spring Security filter chain (important ones):**

| # | Filter | Job |
|---|---|---|
| 1 | `SecurityContextHolderFilter` (old: `SecurityContextPersistenceFilter`) | Load the context from the session (if any) |
| 2 | **`BasicAuthenticationFilter`** | Read the Authorization header, create the Authentication token |
| 3 | `AuthenticationManager` | Delegate to an AuthenticationProvider |
| 4 | `SecurityContextHolder` | Store the successful Authentication in the context |
| 5 | … other filters … | CSRF, Logout, `ExceptionTranslationFilter`, `AuthorizationFilter` (old `FilterSecurityInterceptor`), etc. |
| 6 | Controller / Resource | |

> Note: the order can vary slightly between Spring Security versions. The cheat sheet says `BasicAuthenticationFilter` is placed *before* `UsernamePasswordAuthenticationFilter`, but in Spring Security 6 it actually comes **after** it (`… LogoutFilter → UsernamePasswordAuthenticationFilter → DefaultLoginPageGeneratingFilter → BasicAuthenticationFilter → … → AuthorizationFilter`). It makes no practical difference: each filter only acts on its own kind of request (POST `/login` form vs. an `Authorization: Basic` header).

When `BasicAuthenticationFilter` finds valid credentials, it creates the Authentication and sets it in `SecurityContextHolder`.

**No header at all?** The filter skips → `AuthorizationFilter` sees an **anonymous** user → `AccessDeniedException` → `ExceptionTranslationFilter` → **`BasicAuthenticationEntryPoint`** → `401 Unauthorized` + `WWW-Authenticate: Basic realm="Realm"`.

### Complete step-by-step flow (Basic Auth)

| Step | What happens |
|---|---|
| 1 | Client sends a request to a protected URL |
| 2 | The request passes through all filters in the chain |
| 3 | `BasicAuthenticationFilter` checks the Authorization header. Absent → skip authentication, continue the chain. Present → decode credentials and create a token |
| 4 | Filter calls `AuthenticationManager.authenticate(token)` |
| 5 | `AuthenticationManager` iterates over providers and finds the one that supports `UsernamePasswordAuthenticationToken` (usually `DaoAuthenticationProvider`) |
| 6 | Provider loads the user via `UserDetailsService` |
| 7 | Password is matched using `PasswordEncoder` |
| 8 | If success → return an authenticated Authentication |
| 9 | Filter stores it in `SecurityContextHolder` and continues the chain |
| 10 | Other filters (authorization, exception handling, etc.) run |
| 11 | Finally the request reaches the Controller / Resource |
| 12 | Response is returned |

If any step fails → **401 Unauthorized** is sent.

**Summary chain:** Client sends request → `BasicAuthenticationFilter` (checks Authorization header) → decode Base64 (username:password) → `AuthenticationManager` (provider validates credentials) → on success, store Authentication in `SecurityContextHolder` → request proceeds to Controller / Resource. On failure → `401 Unauthorized`, `WWW-Authenticate: Basic realm="RealmName"`.

---

## 14. Stateless: every request is authenticated again

![svg](<svgs/07-stateless-every-request.svg>)

Because nothing is remembered between requests, **each request** repeats: read header → Base64 decode → load the user from the DB → BCrypt-hash and compare the password (slow on purpose) → build the Authentication → throw it away after the response.

| | Form login (Part 3) | Basic Auth |
|---|---|---|
| Credentials sent | once, at login | **every request** |
| Server state | HttpSession + `JSESSIONID` cookie | none (stateless) |
| CSRF | needed (cookie sent automatically) | not needed for API clients (header must be added explicitly) |
| Logout | invalidate session | no real logout (browser caches credentials until closed) |
| Cost per request | session lookup | decode + DB lookup + BCrypt |

---

## 15. Disadvantages, when to use, key points

![svg](<svgs/09-when-to-use-basic-auth.svg>)

**Disadvantages of Basic Authentication**
1. **Credentials are sent in every request.** If HTTPS is not enforced, they can be intercepted and decoded.
2. **If credentials are compromised, the only fix is to change them.** There's no session or token to invalidate.
3. **Not suitable for large-scale applications**, since sending credentials with every request is extra overhead:
   - a. request size increases because of the Authorization header,
   - b. extra work like decoding, hashing the incoming password, fetching username and password from the DB, comparing, etc.,
   - c. a DB lookup to fetch user details, which also increases latency.
4. Not suitable for browser-based apps (no proper logout, ugly popup). Use form login / OAuth2 there.

**Important points**
- Credentials are sent with every request, which increases overhead.
- Not suitable for browser-based apps (use form login / OAuth2).
- Always use HTTPS.
- Simple to implement and stateless; simple, but less secure than token-based auth.
- Good for internal microservices, testing, tools or APIs where tokens are not used.

**Key takeaways**
- ✓ Every request passes through the filter chain, but each filter decides whether to act.
- ✓ `BasicAuthenticationFilter` processes only when the Authorization header is present.
- ✓ `AuthenticationManager` chooses the provider that supports the token type.
- ✓ `DaoAuthenticationProvider` + `UserDetailsService` are used for username/password auth.
- ✓ On success, the Authentication is stored in `SecurityContextHolder` for the request.
- ✓ If authentication fails → `401 Unauthorized` with the `WWW-Authenticate` header.
- Basic Auth is a simple, stateless authentication where the client sends a Base64-encoded `username:password` in the Authorization header. Use it over HTTPS and avoid it in browser-based apps.

> One of the cheat sheets says "After authentication, SecurityContext is stored in session (stateful)". That applied to older versions. In Spring Security 6, `BasicAuthenticationFilter` keeps the context only for the current request by default (`RequestAttributeSecurityContextRepository`), and with `SessionCreationPolicy.STATELESS` no session is created at all, as the `SessionId=null` in the debugger output shows.

---

## 16. Interview questions

**Q1. What is Basic Authentication and how is the header built?**
An HTTP auth scheme (RFC 7617) where the client sends `Authorization: Basic base64(username:password)` with every request. For `user:pass` the header is `Basic dXNlcjpwYXNz`.

**Q2. Is Basic Auth secure?**
Only over HTTPS. Base64 is reversible encoding, not encryption, so anyone who sees the request can read the password. It also sends the real password on every call, and the only revocation is changing the password.

**Q3. What happens when a client calls a protected endpoint without credentials?**
`BasicAuthenticationFilter` finds no header and continues. `AuthorizationFilter` denies the anonymous user, and `ExceptionTranslationFilter` calls `BasicAuthenticationEntryPoint`, which returns `401` with `WWW-Authenticate: Basic realm="Realm"`. That header makes browsers show the login popup.

**Q4. Walk through what Spring Security does with `Authorization: Basic …`.**
`BasicAuthenticationFilter` → `BasicAuthenticationConverter` decodes it into an unauthenticated `UsernamePasswordAuthenticationToken` → `AuthenticationManager` (ProviderManager) → `DaoAuthenticationProvider` → `UserDetailsService.loadUserByUsername` + `PasswordEncoder.matches` + account checks → authenticated token with authorities → stored in `SecurityContextHolder` → `AuthorizationFilter` checks roles → controller.

**Q5. 401 vs 403 in Basic Auth?**
401: authentication failed or missing (wrong password, no header). 403: authenticated but not allowed, e.g. a user with only `ROLE_ADMIN` calling an endpoint that requires `hasRole("USER")`.

**Q6. Why is CSRF usually disabled with Basic Auth APIs?**
CSRF exploits credentials the browser sends automatically (cookies). API clients add the Authorization header explicitly, so a forged cross-site request has no credentials. Caveat: browsers do cache Basic credentials after the popup and resend them automatically, so for browser-facing apps using Basic Auth, CSRF can still matter.

**Q7. Why send credentials in a header and not in the body?**
It's the HTTP standard (interoperable), headers are less often logged than bodies, and it works for every method, including GET/DELETE which have no body.

**Q8. Why is Basic Auth not suited to large-scale systems?**
Every request carries the credentials and triggers decode + DB lookup + BCrypt hashing (deliberately slow), which adds CPU and latency. There's also no session or token to revoke. At scale you log in once and use a session or a token (JWT/OAuth2).

**Q9. How does Spring pick the AuthenticationProvider for Basic Auth?**
`ProviderManager` loops over its providers and calls `supports(UsernamePasswordAuthenticationToken.class)`. `DaoAuthenticationProvider` returns true, so it authenticates. You can add custom providers (e.g. LDAP) to the list.

**Q10. How do you allow some endpoints without authentication?**
`requestMatchers("/public/**", "/health").permitAll()` before `.anyRequest().authenticated()`. Order matters: the first matching rule wins.

**Q11. How do you get the current user inside a controller?**
`SecurityContextHolder.getContext().getAuthentication()` (ThreadLocal), or the `@AuthenticationPrincipal UserDetails user` / `Principal principal` method parameter.

**Q12. Is Basic Auth stateless in Spring Security 6?**
Yes by default: `BasicAuthenticationFilter` stores the context only as a request attribute, not in the session. Add `SessionCreationPolicy.STATELESS` to make sure nothing else creates a session. So every request must carry the header.
