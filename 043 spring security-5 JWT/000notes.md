# Spring Boot Security, Part 5: JWT Authentication

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request, green = response, orange = redirect/side effect, red = error), the active box lights up, and the yellow bar at the bottom explains each step.
>
> All code that was previously in screenshots is now written out as text.

## Table of contents

**Part A: JWT basics**
1. [What a JWT is](#1-what-a-jwt-is)
2. [Structure](#2-structure)
3. [Can someone change the payload? Why forgery fails](#3-can-someone-change-the-payload-why-forgery-fails)
4. [Authentication flow, signing algorithms, access and refresh tokens](#4-authentication-flow-signing-algorithms-access-and-refresh-tokens)
5. [Advantages, drawbacks, best practices, JWT vs sessions](#5-advantages-drawbacks-best-practices-jwt-vs-sessions)
6. [Why JWT disables CSRF](#6-why-jwt-disables-csrf)

**Part B: implementing JWT inside the Spring Security framework (4 steps)**

7. [The 4 steps we will follow](#7-the-4-steps-we-will-follow)
8. [Step 1: User creation (dynamically)](#8-step-1-user-creation-dynamically)
9. [Step 2: Token generation, the theory](#9-step-2-token-generation-the-theory)
10. [Step 2: Token generation, the code](#10-step-2-token-generation-the-code)
11. [Step 3: Token validation](#11-step-3-token-validation)
12. [Step 4: Refresh token](#12-step-4-refresh-token)
13. [Authorization](#13-authorization)
14. [Review: what to improve in the Part B code](#14-review-what-to-improve-in-the-part-b-code)

**Part C: a production-style setup (controller based, DB refresh tokens)**

15. [The design](#15-the-design)
16. [The code](#16-the-code)
17. [The complete flow](#17-the-complete-flow)
18. [Improvements for a real project](#18-improvements-for-a-real-project)

**Part D: logout and revocation**

19. [A JWT stays valid until exp: options 1-4](#19-a-jwt-stays-valid-until-exp-options-1-4)
20. [20 logins = 20 JWTs: is that a problem?](#20-20-logins--20-jwts-is-that-a-problem)
21. [Interview questions](#21-interview-questions)

---

# Part A: JWT basics

## 1. What a JWT is

A JWT (JSON Web Token) is a compact, URL-safe string that carries **claims** (data about a user or session) and is **digitally signed**, so the server can verify it hasn't been tampered with. It lets a server authenticate requests **without storing session state**.

## 2. Structure

![svg](<svgs/02-jwt-structure.svg>)

A JWT has three parts separated by dots, each **Base64URL-encoded**:

```text
xxxxx.yyyyy.zzzzz
Header.Payload.Signature
```

**1. Header** says which algorithm signs the token:
```json
{ "alg": "HS256", "typ": "JWT" }
```

**2. Payload** holds the claims:
```json
{
  "sub": "user123",
  "name": "Mohit",
  "role": "ADMIN",
  "iat": 1731145000,
  "exp": 1731148600
}
```

Common registered claims:

| Claim | Meaning |
|---|---|
| `sub` | subject (usually the username or user ID) |
| `iat` | issued at |
| `exp` | expiry time |
| `iss` | issuer |
| `aud` | intended audience |
| `jti` | unique token ID (used for denylists, Part D) |

**3. Signature** is computed as:
```text
HMACSHA256(base64(header) + "." + base64(payload), secretKey)
```
If anyone changes the header or payload, the signature no longer matches and the token is rejected.

**A real token from our app** (`POST /generate-token` response in section 10), decoded:

```text
eyJhbGciOiJIUzI1NiJ9
.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc2NzA1NCwiZXhwIjoxNzQzNzY3OTU0fQ
.WzAYgpAW6UNTL4nJ6GhFrWPwI1cjK3aUA8xWHRyKNdk

header  = {"alg":"HS256"}
payload = {"sub":"sj","iat":1743767054,"exp":1743767954}
          iat = 2025-04-04 11:44:14 UTC, exp = 11:59:14 UTC → 15 minutes
```

**Key point:** the payload is **encoded, not encrypted**. Anyone can decode and read it (try jwt.io). Never put passwords or sensitive data in it.

## 3. Can someone change the payload? Why forgery fails

![svg](<svgs/03-why-tampering-fails.svg>)

Someone can edit the payload, but the token is then rejected, because you can't produce a valid signature without the server's secret key.

**Why it fails.** The signature isn't just a checksum. It's computed with a **secret key** that only the server knows:

```text
signature = HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

If you change the payload (say `"role": "USER"` to `"role": "ADMIN"`) and also replace the signature, you have two options, and both fail:

1. **Recompute it yourself.** You'd need `SECRET_KEY`. Without it, any signature you generate is just a guess.
2. **Make one up.** When the server receives the token, it recomputes the signature from the header and payload using its real secret. The result won't match yours, so it returns `401 Unauthorized` (in jjwt, a `SignatureException`).

**Example.** The server issued this token:
```text
header.{"role":"USER"}.signature_A
```
You change it to:
```text
header.{"role":"ADMIN"}.signature_B   (signature_B is your fake)
```
The server computes the correct signature for `{"role":"ADMIN"}`, gets `signature_C`, sees that `signature_B ≠ signature_C`, and rejects the token.

**When forgery does become possible.** The mechanism is sound, but implementation mistakes can break it:
- **Weak or guessable secret** (like `"secret"` or `"password123"`). Attackers can brute-force it offline from a single token, then forge any token they like. Use a long random secret (256+ bits).
- **`alg: none` attack.** If the library accepts unsigned tokens, an attacker sets the header to `"alg": "none"` and drops the signature. Modern libraries reject this by default, but always pin the expected algorithm.
- **Algorithm confusion (RS256 → HS256).** With asymmetric keys, an attacker may sign a token using the *public key* as an HMAC secret, and a badly configured server accepts it. Enforce the expected algorithm server-side.
- **Leaked secret key.** Anyone who has it can mint valid tokens.

**Takeaway:** JWT security rests on one thing: **the secret (or private key) stays secret**. Anyone can read and edit the payload, but without the key they can't produce a signature the server will accept.

## 4. Authentication flow, signing algorithms, access and refresh tokens

**Authentication flow:**
1. The client sends credentials (`POST /login`).
2. The server validates them and creates a JWT signed with its secret or private key.
3. The server returns the token.
4. The client stores it and sends it with each request: `Authorization: Bearer <token>`.
5. The server verifies the signature and `exp`, reads the claims, and processes the request.

No session lookup is needed. That's what makes JWT **stateless** and a good fit for scaling across multiple servers or microservices.

**Signing algorithms:**

| Type | Algorithm | How it works |
|---|---|---|
| Symmetric | HS256 | One shared secret signs and verifies |
| Asymmetric | RS256, ES256 | Private key signs, public key verifies |

Asymmetric is better when many services must verify tokens but only one (the auth server) should issue them.

**Access and refresh tokens:** JWTs usually can't be revoked before they expire, so the common pattern is:
- **Access token:** short-lived (5-15 min), sent on every request.
- **Refresh token:** long-lived (days), used only to get new access tokens. It is often stored server-side so it can be revoked.

![svg](<svgs/12-access-vs-refresh-lifetime.svg>)

**Spring Boot example (jjwt 0.12):**

```java
// Generate
String token = Jwts.builder()
    .subject(user.getUsername())
    .claim("role", user.getRole())
    .issuedAt(new Date())
    .expiration(new Date(System.currentTimeMillis() + 15 * 60 * 1000))
    .signWith(secretKey)
    .compact();

// Validate and read
Claims claims = Jwts.parser()
    .verifyWith(secretKey)
    .build()
    .parseSignedClaims(token)
    .getPayload();
String username = claims.getSubject();
```

In Spring Security, you typically write a `OncePerRequestFilter` that extracts the token from the header, validates it, and sets the `Authentication` in the `SecurityContext`.

## 5. Advantages, drawbacks, best practices, JWT vs sessions

**Advantages**
- Stateless and scalable.
- Self-contained, so there's no DB hit per request to look up a session.
- Works well across services and domains.
- Works with mobile and SPA clients.

**Drawbacks and pitfalls**
- **Hard to revoke.** A stolen token is valid until it expires. Mitigate with short expiry, a denylist, or refresh-token rotation (Part D).
- **Larger than session IDs**, and it is sent on every request.
- **Payload is readable**, so don't store secrets in it.
- **Storage dilemma.** localStorage is exposed to XSS. Cookies need CSRF protection. HttpOnly cookies with `SameSite` are often the safer choice.
- **Stale data.** If a user's role changes, the old token still carries the old role until it expires.

**Security best practices**
- Always use HTTPS.
- Use strong secrets (256+ bits for HS256).
- Always check `exp`, and `iss`/`aud` where relevant.
- Pin the expected algorithm. Reject `alg: none` and algorithm-confusion attacks (a classic JWT vulnerability).
- Keep access tokens short-lived.
- Don't put sensitive data in the payload.

**JWT vs sessions**

| | Session | JWT |
|---|---|---|
| State | Server-side | Client-side (stateless) |
| Revocation | Easy | Hard |
| Scaling | Needs a shared store | Easy |
| Size | Small ID | Larger token |

## 6. Why JWT disables CSRF

![svg](<svgs/04-why-jwt-disables-csrf.svg>)

CSRF protection defends against one specific attack, and a JWT sent in the `Authorization` header doesn't have that weakness. That's why people turn it off.

**How CSRF works:** with session-based auth, the browser **automatically attaches the session cookie** to every request to your domain. If you're logged in to `yourbank.com` and visit `evil.com`, a hidden form on that page can post to `yourbank.com/transfer`. The browser sends your cookie along, and the server thinks it's you. A CSRF token stops this because `evil.com` can't read or guess the token.

**Why JWT is different:** in a typical setup, the frontend stores the JWT (in memory or localStorage) and adds it manually:

```text
Authorization: Bearer <token>
```

The browser never attaches this header on its own. A forged request from `evil.com` won't include it, so the request is unauthenticated and gets rejected. The attack has nothing to exploit, and a CSRF token adds no protection.

In Spring Security, you'd typically do:

```java
http
    .csrf(csrf -> csrf.disable())
    .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    ...
```

**Important caveat:** this only holds if the JWT is sent via the header. If you store the JWT in a **cookie** and the server reads it from there, the browser attaches it automatically, so CSRF is a risk again. Keep CSRF protection on in that case (or use `SameSite` cookies plus a CSRF token). This applies to the refresh-token cookie in section 12.

**Trade-off:** storing JWTs in localStorage avoids CSRF but exposes them to **XSS**, since any injected script can read them. HttpOnly cookies protect against XSS but bring CSRF back. Which one you pick depends on which risk you handle better.

**Summary:**
- Header-based JWT, stateless: CSRF can be disabled safely.
- Cookie-based JWT or session: keep CSRF enabled.

---

# Part B: implementing JWT inside the Spring Security framework (4 steps)

## 7. The 4 steps we will follow

![svg](<svgs/01-four-steps-overview.svg>)

| Step | API | What happens |
|---|---|---|
| 1. User Creation | `/api/user-register` | We create the user (with username, password and role) |
| 2. Token Generation | `/generate-token` | The user passes username and password. If the details match, we generate a JWT and return it |
| 3. Token Validation | any protected API | When the user tries to access any resource, they pass back the JWT. We validate it; if it's valid, we authenticate the user and let them access the resource |
| 4. Refresh Token | `/refresh-token` | We provide a way for the user to refresh their JWT |

We provide a refresh token, then we validate the refresh token, and after validating it we generate a new access token.

---

## 8. Step 1: User creation (dynamically)

*(A very important part; we have already seen how user creation is done in Part 2.)*

### 8.1 UserRegisterEntity (the user table)

```java
@Entity
@Table(name = "user_register")
public class UserRegisterEntity implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String username;

    @Column(nullable = false)
    private String password;

    private String role;

    public void setPassword(String password) { this.password = password; }

    public String getRole() { return role; }

    public void setRole(String role) { this.role = role; }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(role));
    }

    @Override
    public String getPassword() { return password; }

    @Override
    public String getUsername() { return username; }
}
```

- `@Entity` and `@Table` map this class to a database table called `user_register`.
- `id` is the primary key, and the database auto-increments it (`IDENTITY`).
- `username` must be unique and can't be null. `password` can't be null.
- `implements UserDetails` is what matters for security. `UserDetails` is the interface Spring Security uses to represent a user, so your entity is both a DB row and a Spring Security user.
  - `getUsername()` and `getPassword()` tell Spring the login name and the stored (hashed) password.
  - `getAuthorities()` turns your `role` string into a `GrantedAuthority`, which Spring uses for permission checks like `hasRole(...)`.
  - The other `UserDetails` methods (`isEnabled()`, `isAccountNonLocked()`, etc.) have default implementations that return `true` (Spring Security 6.3+), so you don't have to write them.

### 8.2 UserRegisterEntityRepository (DB access)

```java
@Repository
public interface UserRegisterEntityRepository extends JpaRepository<UserRegisterEntity, Long> {

    Optional<UserRegisterEntity> findByUsername(String username);
}
```

- Extending `JpaRepository<UserRegisterEntity, Long>` gives you `save`, `findById`, `findAll`, `delete`, etc. for free. `Long` is the type of the ID.
- `findByUsername` is a **derived query**. Spring reads the method name and generates `SELECT * FROM user_register WHERE username = ?` for you.
- It returns `Optional` because the user may not exist.

### 8.3 UserRegisterEntityService (loads users for Spring Security)

```java
@Service
public class UserRegisterEntityService implements UserDetailsService {

    @Autowired
    private UserRegisterEntityRepository userAuthEntityRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userAuthEntityRepository.findByUsername(username)
                .orElseThrow(() -> new UsernameNotFoundException("user not found"));
    }

    public UserDetails save(UserRegisterEntity userRegisterEntity) {
        return userAuthEntityRepository.save(userRegisterEntity);
    }
}
```

- `implements UserDetailsService` makes this the class Spring Security calls when it needs to look up a user by username during authentication.
- `loadUserByUsername` fetches the user from the DB. If they don't exist, it throws `UsernameNotFoundException`, which Spring treats as a failed login. It can return the entity directly because the entity implements `UserDetails`.
- `save` stores a new user. (IntelliJ underlines it only because the return value isn't used anywhere. That's a warning, not an error.)

### 8.4 UserController (the APIs)

```java
@RestController
@RequestMapping("/api")
public class UserController {

    @Autowired
    UserRegisterEntityService userRegisterEntityService;

    @Autowired
    PasswordEncoder passwordEncoder;

    /*
    using this API to register the user into the system. username, password, role.
     */
    @PostMapping("/user-register")
    public ResponseEntity<String> register(@RequestBody UserRegisterEntity userRegisterDetails) {
        // Hash the password before saving
        userRegisterDetails.setPassword(passwordEncoder.encode(userRegisterDetails.getPassword()));

        userRegisterEntityService.save(userRegisterDetails);

        return ResponseEntity.ok("User registered successfully!");
    }

    @GetMapping("/users")
    public String getUsersDetails() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        return "fetched user details successfully";
    }
}
```

- `@RestController` with `@RequestMapping("/api")` means every endpoint here starts with `/api` and returns data (not HTML pages).
- **`POST /api/user-register`:**
  1. `@RequestBody` converts the incoming JSON (`username`, `password`, `role`) into a `UserRegisterEntity`.
  2. The plain-text password is replaced with its BCrypt hash, so the real password is never stored.
  3. The user is saved and a success message is returned.
- **`GET /api/users`:** reads the currently logged-in user from `SecurityContextHolder`, which is where Spring keeps "who is making this request". Right now the `authentication` variable isn't used; the method just returns a fixed string.

### 8.5 SecurityConfig (security rules, Step 1 version)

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

        http.authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/user-register").permitAll()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable());
        return http.build();
    }
}
```

- `passwordEncoder()` registers BCrypt as a bean, which is why the controller can `@Autowired` it. BCrypt adds a random salt, so the same password produces a different hash each time.
- `securityFilterChain` defines the rules:
  - `/api/user-register` is open to everyone (`permitAll`), because new users have no account yet.
  - Every other URL requires the user to be authenticated.
  - `STATELESS` tells Spring not to create HTTP sessions, so each request must prove who it is on its own. This is the setup you use with JWT.
  - `csrf.disable()` is safe here for the reason in section 6: no session cookies, so there's nothing for CSRF to exploit. (The yellow underline is only IntelliJ warning you that CSRF is off.)

### 8.6 How it fits together right now

Registration works fully: JSON goes in, the password is hashed, and the user is saved to the `user_register` table.

**Postman: `POST localhost:8080/api/user-register`** (Body → raw → JSON):

```json
{
    "username" : "sj",
    "password" : "123",
    "role" : "ROLE_USER"
}
```

```text
Response (Body → Raw):
1  User registered successfully!
```

**H2 console:**

```sql
SELECT * FROM USER_REGISTER;
```

| ID | PASSWORD | ROLE | USERNAME |
|---|---|---|---|
| 1 | `$2a$10$uyRFax7bjDk6OwCrLUb4O.i.ICtkK65Sn32wUU0ljxZuRxHvxGP26` | ROLE_USER | sj |

`(1 row, 2 ms)`

But **`/api/users` will always fail at this point**. It requires authentication, and this config has no way to log in: no `httpBasic()`, no form login, and no JWT filter yet. You get 403 rather than 401 because, with no login mechanism configured, Spring uses `Http403ForbiddenEntryPoint`. To make it work, either:
- add `.httpBasic(Customizer.withDefaults())` to the chain for quick testing with username and password, or
- add the JWT token generation and validation from the next steps.

So far we have seen how users are created dynamically.

---

## 9. Step 2: Token generation, the theory

**2nd: Token Generation**
- Spring Boot does **not** provide any default implementation for JWT authentication.
- That's because different applications have different requirements regarding:
  - **Payload:** some need to put only the username, some need to put an ID, etc.
  - **Signing algorithm:** some want RSA, some want HMAC, etc.
  - **Token refreshing strategy:** some might need it, some don't.

Now the onus is on the engineer to implement the JWT functionality. That's why there is no single solution: different engineers, different ways to implement it. For form-based and basic auth Spring Boot gives us implementations; for JWT we must provide everything ourselves: the filters, the AuthenticationProvider and so on.

We will try to **stick to the Security framework** to implement the JWT functionality. So we are **not** going to create APIs to generate tokens or refresh tokens in a controller; we will put everything in **filters**. (Part C shows the other common approach, with a controller.)

> **Note:** remember that the **filter creates the Authentication object**. So here we will create the Authentication object in our filter.
>
> **Note:** the `AuthenticationManager` gets the Authentication object and delegates to the proper `AuthenticationProvider`. The provider interacts with the DB through `UserDetailsService`.
>
> **Note:** when the `AuthenticationManager` gives back the Authentication object to the filter, the filter stores that object in the `SecurityContext`.

### 9.1 Quick recap of the architecture

![svg](<svgs/05-architecture-recap.svg>)

Request → **Tomcat** (servlet container) → **Filters chain** (Filter1 → **Security Filter Chain** → Filter n) → 8. **DispatcherServlet** (or Servlet 2 … Servlet n) → 9. **Interceptors** → 10. **Controller**. The response goes back the same way. **We just need to enhance the Security Filter Chain part for the JWT implementation.**

### 9.2 Authentication architecture

![svg](<svgs/06-authentication-architecture.svg>)

| # | Step |
|---|---|
| 1-2 | `SecurityFilter1` (inside the Security Filter Chain, alongside other filters up to Security Filter N) **creates an "Authentication" object** |
| 3 | It **passes the "Authentication" request** to the `AuthenticationManager` (an «interface»; its **default implementation is `ProviderManager`**) |
| 4 | The manager **delegates authentication** to an `AuthenticationProvider` («interface»): `DaoAuthenticationProvider` (handles username/password) … Authentication Provider N |
| | The provider uses `PasswordEncoder` and `UserDetailsService` («interface»), implemented by `InMemoryUserDetailsManager` (manages username/password in memory) and `JdbcUserDetailsManager` (manages username/password in the **DB**) |
| 5 | The provider **returns** a fully "Authentication" response |
| 6 | The manager **returns** the fully "Authentication" response to the filter |
| 7 | The filter **stores** it in `SecurityContextHolder` (a fully "Authentication" object) |

The raw password is hashed during registration. During validation, the raw password is first hashed and then compared.

### 9.3 Very important: notice one behaviour in the above flow

- The security filter creates the "Authentication" object with data coming from the request: username/password, session ID, token, etc. **But it does not know which AuthenticationProvider can handle it.** Each filter creates its own kind of Authentication object (username/password has one type, basic auth has another, and so on). At this point, `authenticated` is still **false**.
- The `AuthenticationManager` has a **list of AuthenticationProviders**. It calls the **`supports` method** of each `AuthenticationProvider`, passing the "Authentication" object's class, to check whether that provider can handle the request.

![svg](<svgs/07-providermanager-supports-loop.svg>)

**`ProviderManager.java` (framework code):**

```java
@Override
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    Class<? extends Authentication> toTest = authentication.getClass();
    AuthenticationException lastException = null;
    AuthenticationException parentException = null;
    Authentication result = null;
    Authentication parentResult = null;
    int currentPosition = 0;
    int size = this.providers.size();
    for (AuthenticationProvider provider : getProviders()) {   // iterating over the list of Authentication Providers
        if (!provider.supports(toTest)) {                      // calls "supports" and checks if this provider
            continue;                                          // can handle the incoming Authentication request
        }
        if (logger.isTraceEnabled()) {
            logger.trace(LogMessage.format("Authenticating request with %s (%d/%d)",
                    provider.getClass().getSimpleName(), ++currentPosition, size));
        }
        try {
            result = provider.authenticate(authentication);    // if yes, only then it calls its "authenticate" method
            if (result != null) {
                copyDetails(authentication, result);
                break;
            }
        }
        // ... catch blocks, parent manager fallback, etc.
```

**`DaoAuthenticationProvider.java` (framework code), in `AbstractUserDetailsAuthenticationProvider`:**

```java
@Override
public boolean supports(Class<?> authentication) {
    return (UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication));
}
```

So: the security filter creates the `Authentication` object from the username/password, token or session ID. It passes this object to `ProviderManager`. `ProviderManager` hands the request to one of the `AuthenticationProvider`s (e.g. `DaoAuthenticationProvider`) by testing each provider in its list to see which one accepts it.

### 9.4 What we need to do

We just need to enhance this functionality for the JWT implementation:

1. **Add our custom filter.**
2. This custom filter **creates an object of a custom Authentication** type (Creates "Custom Authentication" Object).
3. **Create a new custom AuthenticationProvider**, and update the `AuthenticationManager`'s "AuthenticationProvider" list to add our custom provider. (`ProviderManager`: update `List<AuthenticationProvider>` list. It will iterate over the list and call `supports` to see which provider it needs to invoke.)
4. Now, when the Authentication Manager gets the custom Authentication object, it checks all the providers to see which can handle it. **Only our custom provider returns true**, so the Authentication Manager passes the request to our provider.

**Let's code the token generation part:**
- First, we need to add the JWT dependencies.
- In the token generation part, the user passes username/password in the request, and we have to match it against the stored username and password.
- This functionality is **similar to `DaoAuthenticationProvider`, so we will reuse that** (no custom provider needed for login).
- If the username/password matches, we generate the token.

---

## 10. Step 2: Token generation, the code

![svg](<svgs/08-token-generation-flow.svg>)

### 10.1 Dependencies

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId><!-- for json processing -->
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```

We need a JWT library to generate tokens:
- `jjwt-api` only provides the API your code calls.
- `jjwt-impl` is the implementation that signs with the key and builds/parses the token (other implementations exist).
- `jjwt-jackson` handles JSON, because the payload is key-value JSON.

### 10.2 LoginRequest (the JSON body of /generate-token)

```java
public class LoginRequest {

    private String username;
    private String password;

    public String getUsername() { return username; }

    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }

    public void setPassword(String password) { this.password = password; }
}
```

### 10.3 JWTUtil (as written in the course)

```java
@Component
public class JWTUtil {

    private static final String SECRET_KEY = "your-secure-secret-key-min-32bytes";
    private static final Key key = Keys.hmacShaKeyFor(SECRET_KEY.getBytes(StandardCharsets.UTF_8));

    // Generate JWT Token
    public String generateToken(String username, long expiryMinutes) {
        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(new Date())
                .setExpiration(new Date(System.currentTimeMillis() + expiryMinutes * 60 * 1000)) // in milliseconds
                .signWith(key, SignatureAlgorithm.HS256)
                .compact();
    }

    public String validateAndExtractUsername(String token) {
        try {
            return Jwts.parser()              // JwtParserBuilder
                    .setSigningKey(key)
                    .build()                  // JwtParser
                    .parseClaimsJws(token)    // Jws<Claims>
                    .getBody()                // Claims
                    .getSubject();
        } catch (JwtException e) {
            return null; // Invalid or expired JWT
        }
    }
}
```

This is where the JWT is created. We use HMAC, so **the same key signs and verifies** the token. The key is hard-coded here only for learning. In production it must come from outside the code (environment variable or vault), and you should use different keys per environment.

> **jjwt 0.12 note:** `setSubject`, `setIssuedAt`, `setExpiration`, `signWith(key, SignatureAlgorithm.HS256)`, `setSigningKey`, `parseClaimsJws` and `getBody` are the **old (0.11) API**. They still compile in 0.12 but are **deprecated**. The modern equivalents are `subject()`, `issuedAt()`, `expiration()`, `signWith(key)`, `verifyWith(key)`, `parseSignedClaims()` and `getPayload()`:

```java
@Component
public class JwtUtil {

    private final SecretKey key;
    private final long accessExpirationMs;

    public JwtUtil(@Value("${jwt.secret}") String secret,
                   @Value("${jwt.access-expiration-ms}") long accessExpirationMs) {
        this.key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret));
        this.accessExpirationMs = accessExpirationMs;
    }

    // ---------- GENERATION ----------
    public String generateAccessToken(UserDetails user) {
        List<String> roles = user.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .toList();

        Date now = new Date();
        return Jwts.builder()
                .subject(user.getUsername())                       // "sub"
                .claim("roles", roles)                             // custom claim
                .issuedAt(now)                                     // "iat"
                .expiration(new Date(now.getTime() + accessExpirationMs)) // "exp"
                .signWith(key)                                     // HS256 signature
                .compact();                                        // header.payload.signature
    }

    // ---------- VALIDATION ----------
    // Throws JwtException if the signature is invalid, the token is expired, or it is malformed
    public Claims parseClaims(String token) {
        return Jwts.parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    public String extractUsername(String token) {
        return parseClaims(token).getSubject();
    }

    public boolean isTokenValid(String token, UserDetails user) {
        return extractUsername(token).equals(user.getUsername());
    }
}
```

### 10.4 JWTAuthenticationFilter (the custom login filter)

`OncePerRequestFilter` makes sure the filter runs **only once per request** (never twice for the same request, e.g. after a forward).

Note how this filter "gets its API": we tell it to **work only for the `/generate-token` endpoint**.

```java
public class JWTAuthenticationFilter extends OncePerRequestFilter {

    private final AuthenticationManager authenticationManager;
    private final JWTUtil jwtUtil;

    public JWTAuthenticationFilter(AuthenticationManager authenticationManager, JWTUtil jwtUtil) {
        this.authenticationManager = authenticationManager;
        this.jwtUtil = jwtUtil;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        if (!request.getServletPath().equals("/generate-token")) {
            filterChain.doFilter(request, response);
            return;
        }

        ObjectMapper objectMapper = new ObjectMapper();
        LoginRequest loginRequest = objectMapper.readValue(request.getInputStream(), LoginRequest.class);

        // I am specifically using this Authentication object,
        // so that DaoAuthenticationProvider can handle it.
        UsernamePasswordAuthenticationToken authToken =
                new UsernamePasswordAuthenticationToken(loginRequest.getUsername(), loginRequest.getPassword());

        Authentication authResult = authenticationManager.authenticate(authToken);

        if (authResult.isAuthenticated()) {
            String token = jwtUtil.generateToken(authResult.getName(), 15); // 15min
            response.setHeader("Authorization", "Bearer " + token);
        }
    }
}
```

- We create a **`UsernamePasswordAuthenticationToken`** because it is supported by `DaoAuthenticationProvider` (its `supports()` returns true for it).
- We pass it to the `AuthenticationManager`, which delegates to `DaoAuthenticationProvider`. That provider checks in the DB whether the credentials are valid; if they match, the returned object has `isAuthenticated() == true`.
- If authenticated, we generate the token with JWTUtil (the jjwt API).
- There is **no `filterChain.doFilter()`** after generating the token: the response goes straight back, so no controller is needed for `/generate-token`.

### 10.5 SecurityConfig (Step 2 version)

We also need to provide the `DaoAuthenticationProvider` ourselves:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private JWTUtil jwtUtil;
    private UserDetailsService userDetailsService;

    @Autowired
    public SecurityConfig(JWTUtil jwtUtil, UserDetailsService userDetailsService) {
        this.jwtUtil = jwtUtil;
        this.userDetailsService = userDetailsService;
    }

    @Bean
    public DaoAuthenticationProvider daoAuthenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, AuthenticationManager authenticationManager,
                                                   JWTUtil jwtUtil) throws Exception {

        // Authentication filter responsible for login
        JWTAuthenticationFilter jwtAuthFilter = new JWTAuthenticationFilter(authenticationManager, jwtUtil);

        http.authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/user-register").permitAll()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class); // add generate token filter
        return http.build();
    }

    @Bean
    public AuthenticationManager authenticationManager() {
        return new ProviderManager(Arrays.asList(
                daoAuthenticationProvider()));
    }
}
```

- The filter is **not** a `@Component`/`@Bean`, so we create its object ourselves with `new`. (If it were a `@Component`, Spring Boot would also register it as a plain servlet filter outside the security chain, so it would run twice.)
- We build the `AuthenticationManager` as a **`ProviderManager`** (the implementation of `AuthenticationManager`) and give it a list containing only the Dao provider. The alternative is to take the `ProviderManager` Spring Boot already created and add your `AuthenticationProvider` to its list.
- `addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)` places our filter **before** `UsernamePasswordAuthenticationFilter` in the chain.
- `setUserDetailsService(...)` and the no-arg constructor are deprecated in Spring Security 6.3+. The newer form is `new DaoAuthenticationProvider(userDetailsService)`.

### 10.6 Testing token generation

Register the user (`POST localhost:8080/api/user-register` with `{"username":"sj","password":"123","role":"ROLE_USER"}` → `User registered successfully!`), then:

```text
POST http://localhost:8080/generate-token
Body → raw → JSON
{
    "username" : "sj",
    "password" : "123"
}

Response: 200 OK • 233 ms • 421 B     (Body is empty; look at the Headers (10) tab)
Authorization:          Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc2NzA1NCwiZXhwIjoxNzQzNzY3OTU0fQ.WzAYgpAW6UNTL4nJ6GhFrWPwI1cjK3aUA8xWHRyKNdk
X-Content-Type-Options: nosniff
```

We get the JWT in the **response header**, as configured. Notice that `/generate-token` is **not** an API in any controller; it lives in the filter.

---

## 11. Step 3: Token validation

**3rd: Token Validation.** Now, when a user tries to access any restricted resource, they need to pass the token in the `Authorization` header (Postman → Authorization → Auth Type **Bearer Token** → paste the token; "The authorization header will be automatically generated when you send the request"):

```text
GET localhost:8080/api/users
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc2NjkzMCwiZXhwIjoxNzQzNzY3ODMwfQ.xKCszVZ7jjo-HjCZLrVuWHlaiCed9Q9ytK6aS-tRaVI
```

`/api/users` is a protected API. The user first goes through the security filters, which validate the token, and only if the token is valid does the request reach the controller. So we create **another filter**.

![svg](<svgs/10-token-validation-flow.svg>)

### 11.1 JwtValidationFilter

```java
public class JwtValidationFilter extends OncePerRequestFilter {

    private final AuthenticationManager authenticationManager;

    public JwtValidationFilter(AuthenticationManager authenticationManager) {
        this.authenticationManager = authenticationManager;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        String token = extractJwtFromRequest(request);
        if (token != null) {

            JwtAuthenticationToken authenticationToken = new JwtAuthenticationToken(token);
            Authentication authResult = authenticationManager.authenticate(authenticationToken);
            if (authResult.isAuthenticated()) {
                SecurityContextHolder.getContext().setAuthentication(authResult);
            }
        }

        filterChain.doFilter(request, response);
    }

    private String extractJwtFromRequest(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (bearerToken != null && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7);
        }
        return null;
    }
}
```

- If the token is not null, we create a **`JwtAuthenticationToken`**. It's a child of `AbstractAuthenticationToken`, which implements `Authentication`. Initially `authenticated` is **false**.
- After validating the JWT, we store the Authentication object in the `SecurityContext`.
- `filterChain.doFilter()` makes sure the security chain **continues** rather than ending here (the request still has to reach `AuthorizationFilter` and the controller).

### 11.2 JwtAuthenticationToken (our custom Authentication object)

```java
public class JwtAuthenticationToken extends AbstractAuthenticationToken {

    private final String token;

    public JwtAuthenticationToken(String token) {
        super(null);              // authorities: null
        this.token = token;
        setAuthenticated(false);
    }

    public String getToken() { return token; }

    @Override
    public Object getCredentials() { return token; }

    @Override
    public Object getPrincipal() { return null; }
}
```

### 11.3 JWTAuthenticationProvider (our custom provider)

To authenticate, we need a provider that the `AuthenticationManager` can delegate `authenticate()` to. **`DaoAuthenticationProvider` doesn't understand JWTs**, and Spring Boot has nothing that understands our token, so we create `JWTAuthenticationProvider` and add it to the manager's provider list in `SecurityConfig`.

```java
public class JWTAuthenticationProvider implements AuthenticationProvider {

    private JWTUtil jwtUtil;
    private UserDetailsService userDetailsService;

    public JWTAuthenticationProvider(JWTUtil jwtUtil, UserDetailsService userDetailsService) {
        this.jwtUtil = jwtUtil;
        this.userDetailsService = userDetailsService;
    }

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String token = ((JwtAuthenticationToken) authentication).getToken();

        String username = jwtUtil.validateAndExtractUsername(token);
        if (username == null) {
            throw new BadCredentialsException("Invalid JWT Token");
        }

        UserDetails userDetails = userDetailsService.loadUserByUsername(username);
        return new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities()); // credentials: null
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return JwtAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

- The authentication manager now goes through **both** providers. First it asks `DaoAuthenticationProvider` whether it supports `JwtAuthenticationToken`: **no**. Then it asks `JWTAuthenticationProvider`: **yes**.
- `jwtUtil.validateAndExtractUsername(token)` is where the **validation is done** (signature + expiry). It returns the username we put in the subject.
- In the provider, if the username is **null**, that means bad credentials.
- We return an `Authentication` object of type **`UsernamePasswordAuthenticationToken`**. Its 3-argument constructor (with authorities) **internally sets `authenticated = true`**. That object goes into the SecurityContext and is what the controller sees.

### 11.4 SecurityConfig (Step 3 version)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private JWTUtil jwtUtil;
    private UserDetailsService userDetailsService;

    @Autowired
    public SecurityConfig(JWTUtil jwtUtil, UserDetailsService userDetailsService) {
        this.jwtUtil = jwtUtil;
        this.userDetailsService = userDetailsService;
    }

    @Bean
    public JWTAuthenticationProvider jwtAuthenticationProvider() {
        return new JWTAuthenticationProvider(jwtUtil, userDetailsService);
    }

    @Bean
    public DaoAuthenticationProvider daoAuthenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, AuthenticationManager authenticationManager,
                                                   JWTUtil jwtUtil) throws Exception {

        // Authentication filter responsible for login
        JWTAuthenticationFilter jwtAuthFilter = new JWTAuthenticationFilter(authenticationManager, jwtUtil);

        // Validation filter for checking JWT in every request
        JwtValidationFilter jwtValidationFilter = new JwtValidationFilter(authenticationManager);

        http.authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/user-register").permitAll()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class) // generate token filter
                .addFilterAfter(jwtValidationFilter, JWTAuthenticationFilter.class);        // validate token filter
        return http.build();
    }

    @Bean
    public AuthenticationManager authenticationManager() {
        return new ProviderManager(Arrays.asList(
                daoAuthenticationProvider(),
                jwtAuthenticationProvider()
        ));
    }
}
```

We added `JWTAuthenticationProvider` to the list.

### 11.5 Testing token validation

**1. Register** `{"username":"sj","password":"123","role":"ROLE_USER"}` → `User registered successfully!`

**2. Generate a token:**

```text
POST http://localhost:8080/generate-token   {"username":"sj","password":"123"}
Response: 200 OK • 244 ms • 444 B, Headers (11):
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc4NjgwOCwiZXhwIjoxNzQzNzg3NzA4fQ.U-w7j5mq6DG34ZtTWWaOveUsWYpFePXtNN3rOSt0VUQ
```

**3. Call the protected API with that token:**

```text
GET localhost:8080/api/users
Authorization → Bearer Token:
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc4NjgwOCwiZXhwIjoxNzQzNzg3NzA4fQ.U-w7j5mq6DG34ZtTWWaOveUsWYpFePXtNN3rOSt0VUQ

Response body:
1  fetched user details successfully
```

**4. When we try an invalid token** (same token with `-INVALID` appended):

```text
GET localhost:8080/api/users
Bearer …U-w7j5mq6DG34ZtTWWaOveUsWYpFePXtNN3rOSt0VUQ-INVALID

Response: 403 Forbidden   (empty body)
```

**403 Forbidden is returned.** Why 403 and not 401? The signature check fails, so `validateAndExtractUsername` returns null and the provider throws `BadCredentialsException`. The exception escapes our filter (which sits before `ExceptionTranslationFilter`), the container forwards to `/error`, and `/error` is itself protected. With no login mechanism configured, the default entry point is `Http403ForbiddenEntryPoint`, so the client sees 403 with an empty body. See section 14 for how to return a proper 401.

---

## 12. Step 4: Refresh token

**4th: Refresh Token**
- Generally, access tokens are **short-lived**.
- Once the access token expires, the refresh token (generally **long-lived**) is used to obtain a new access token **without requiring the user to log in again**.

Why not simply make the JWT live 1 or 2 days? Then a compromised JWT stays usable for days, and **there is no way to delete a JWT**. So JWTs should be short-lived, and we use a refresh token instead. The refresh token gets a new token without entering credentials again, so we need a filter for it too.

![svg](<svgs/11-refresh-token-flow.svg>)

### 12.1 Generate the refresh token together with the access token

We want the refresh token to be issued at the same time as the access token. Here is the updated `JWTAuthenticationFilter`:

```java
public class JWTAuthenticationFilter extends OncePerRequestFilter {

    private final AuthenticationManager authenticationManager;
    private final JWTUtil jwtUtil;

    public JWTAuthenticationFilter(AuthenticationManager authenticationManager, JWTUtil jwtUtil) {
        this.authenticationManager = authenticationManager;
        this.jwtUtil = jwtUtil;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        if (!request.getServletPath().equals("/generate-token")) {
            filterChain.doFilter(request, response);
            return;
        }

        ObjectMapper objectMapper = new ObjectMapper();
        LoginRequest loginRequest = objectMapper.readValue(request.getInputStream(), LoginRequest.class);

        UsernamePasswordAuthenticationToken authToken =
                new UsernamePasswordAuthenticationToken(loginRequest.getUsername(), loginRequest.getPassword());
        Authentication authResult = authenticationManager.authenticate(authToken);

        if (authResult.isAuthenticated()) {
            String token = jwtUtil.generateToken(authResult.getName(), 15); // 15min
            response.setHeader("Authorization", "Bearer " + token);

            String refreshToken = jwtUtil.generateToken(authResult.getName(), 7 * 24 * 60); // 7day
            // Set Refresh Token in HttpOnly Cookie
            // we can also send it in response body but then client has to store it in local storage or in-memory
            Cookie refreshCookie = new Cookie("refreshToken", refreshToken);
            refreshCookie.setHttpOnly(true);            // prevent javascript from accessing it
            refreshCookie.setSecure(true);              // sent only over HTTPS
            refreshCookie.setPath("/refresh-token");    // Cookie available only for refresh endpoint
            refreshCookie.setMaxAge(7 * 24 * 60 * 60);  // 7 days expiry
            response.addCookie(refreshCookie);
        }
    }
}
```

- We generate one more token the same way, but the refresh token lives **7 days**.
- We **could** put the refresh token in the response body, so the client stores it in localStorage. The other way is a cookie.
- We put the refresh token in a **cookie**:
  - `setHttpOnly(true)`: no JavaScript code can access it (XSS can't steal it).
  - `setSecure(true)`: only sent over HTTPS.
  - `setPath("/refresh-token")`: the browser normally sends a cookie with **every** request to the domain. With `setPath()` we tell the browser to send this cookie **only** for that path.

### 12.2 JWTRefreshFilter

Now we write our own refresh token filter:

```java
public class JWTRefreshFilter extends OncePerRequestFilter {

    private final AuthenticationManager authenticationManager;
    private final JWTUtil jwtUtil;

    public JWTRefreshFilter(JWTUtil jwtUtil, AuthenticationManager authenticationManager) {
        this.jwtUtil = jwtUtil;
        this.authenticationManager = authenticationManager;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {

        if (!request.getServletPath().equals("/refresh-token")) {
            filterChain.doFilter(request, response);
            return;
        }
        String refreshToken = extractJwtFromRequest(request);
        if (refreshToken == null) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }
        JwtAuthenticationToken authenticationToken = new JwtAuthenticationToken(refreshToken);
        Authentication authResult = authenticationManager.authenticate(authenticationToken);
        if (authResult.isAuthenticated()) {
            String newToken = jwtUtil.generateToken(authResult.getName(), 15); // 15min
            response.setHeader("Authorization", "Bearer " + newToken);
        }
    }

    private String extractJwtFromRequest(HttpServletRequest request) {
        Cookie[] cookies = request.getCookies();
        if (cookies == null) {
            return null;
        }
        String refreshToken = null;
        for (Cookie cookie : cookies) {
            if ("refreshToken".equals(cookie.getName())) {
                refreshToken = cookie.getValue();
            }
        }
        return refreshToken;
    }
}
```

Here we **don't need to reach a controller**, so we don't call `filterChain.doFilter()` once we've handled `/refresh-token`.

The refresh token is a JWT too, so it is validated by the **same** `JWTAuthenticationProvider`:

```java
public class JWTAuthenticationProvider implements AuthenticationProvider {

    private JWTUtil jwtUtil;
    private UserDetailsService userDetailsService;

    public JWTAuthenticationProvider(JWTUtil jwtUtil, UserDetailsService userDetailsService) {
        this.jwtUtil = jwtUtil;
        this.userDetailsService = userDetailsService;
    }

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        String token = ((JwtAuthenticationToken) authentication).getToken();

        String username = jwtUtil.validateAndExtractUsername(token);
        if (username == null) {
            throw new BadCredentialsException("Invalid JWT Token");
        }

        UserDetails userDetails = userDetailsService.loadUserByUsername(username);
        return new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return JwtAuthenticationToken.class.isAssignableFrom(authentication);
    }
}
```

`JWTUtil` and `JwtAuthenticationToken` are unchanged (sections 10.3 and 11.2).

### 12.3 SecurityConfig (Step 4, final version)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private JWTUtil jwtUtil;
    private UserDetailsService userDetailsService;

    @Autowired
    public SecurityConfig(JWTUtil jwtUtil, UserDetailsService userDetailsService) {
        this.jwtUtil = jwtUtil;
        this.userDetailsService = userDetailsService;
    }

    @Bean
    public JWTAuthenticationProvider jwtAuthenticationProvider() {
        return new JWTAuthenticationProvider(jwtUtil, userDetailsService);
    }

    @Bean
    public DaoAuthenticationProvider daoAuthenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http, AuthenticationManager authenticationManager,
                                                   JWTUtil jwtUtil) throws Exception {

        // Authentication filter responsible for login
        JWTAuthenticationFilter jwtAuthFilter = new JWTAuthenticationFilter(authenticationManager, jwtUtil);

        // Validation filter for checking JWT in every request
        JwtValidationFilter jwtValidationFilter = new JwtValidationFilter(authenticationManager);

        // refresh filter for checking JWT in every request
        JWTRefreshFilter jwtRefreshFilter = new JWTRefreshFilter(jwtUtil, authenticationManager);

        http.authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/user-register").permitAll()
                        .anyRequest().authenticated())
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())
                .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class) // generate token filter
                .addFilterAfter(jwtValidationFilter, JWTAuthenticationFilter.class)         // validate token filter
                .addFilterAfter(jwtRefreshFilter, JwtValidationFilter.class);               // refresh token filter
        return http.build();
    }

    @Bean
    public AuthenticationManager authenticationManager() {
        return new ProviderManager(Arrays.asList(
                daoAuthenticationProvider(),
                jwtAuthenticationProvider()
        ));
    }
}
```

**The final filter order and which request each filter handles:**

![svg](<svgs/09-custom-filter-order.svg>)

| Request | JWTAuthenticationFilter | JwtValidationFilter | JWTRefreshFilter | AuthorizationFilter → Controller |
|---|---|---|---|---|
| `POST /generate-token` | **handles it, writes tokens, stops** | – | – | never reached |
| `GET /api/users` + Bearer | skips (path) | **validates, sets context** | skips (path) | checks rules → controller |
| `GET /refresh-token` + cookie | skips (path) | no Bearer header → skips | **issues new access token, stops** | never reached |

That's also why `/generate-token` and `/refresh-token` work **without `permitAll()`**: their filters answer before `AuthorizationFilter` is ever reached.

### 12.4 Testing the refresh token

**1. Register:** `POST localhost:8080/api/user-register` with `{"username":"sj","password":"123","role":"ROLE_USER"}` → `User registered successfully!`

**2. Generate tokens:**

```text
POST http://localhost:8080/generate-token   {"username":"sj","password":"123"}
Response: 200 OK • 251 ms • 692 B, Headers (12):
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MDM2NSwiZXhwIjoxNzQzNzkxMjY1fQ.T…
Set-Cookie:    refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MDM2NSwiZXhwIjoxNzQ0Mzk1MTY1fQ.jmBkb-21PK8_lkooIY3AD7bz2bS9llv2w_IRREYhLJQ;
               Max-Age=604800; Expires=Fri, 11 Apr 2025 18:12:45 GMT; Path=/refresh-token; Secure; HttpOnly
X-Content-Type-Options: nosniff
```

Decoded refresh token payload: `{"sub":"sj","iat":1743790365,"exp":1744395165}`, which is exactly 7 days and matches `Expires=Fri, 11 Apr 2025 18:12:45 GMT`.

**3. Call `/refresh-token`:** no Authorization header is needed. The request headers are just the Postman defaults:

```text
GET localhost:8080/refresh-token
Headers (7): Postman-Token <calculated when request is sent>, Host <calculated when request is sent>,
             User-Agent PostmanRuntime/7.43.2, Accept */*, Accept-Encoding gzip, deflate, br, Connection keep-alive

Response: 200 OK • 9 ms • 444 B
Cookies (2):
| Name         | Value                                   | Domain    | Path           | Expires            | HttpOnly | Secure |
| refreshToken | eyJhbGciOiJIUzI1NiJ9.eyJzd…REYhLJQ       | localhost | /refresh-token | Fri, 11 Apr 2025 1… | true     | true   |
```

Postman (like a browser) automatically sends the stored `refreshToken` cookie because the path matches `/refresh-token`.

**4. In the response header, the new access token is set after the API call succeeds:**

```text
Headers (11):
Authorization:          Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MDQ4NCwiZXhwIjoxNzQzNzkxMzg0fQ.uFZT2dYN7twUPj9LIs5ws-eYWdkHNGAP5MT1rOJFVOM
X-Content-Type-Options: nosniff
```

New payload: `{"sub":"sj","iat":1743790484,"exp":1743791384}`, a fresh 15-minute token. This is very simple.

---

## 13. Authorization

![svg](<svgs/13-authorization-role-check.svg>)

**Authorization:**
- It works **exactly the same** as with form and basic authentication.
- `AuthorizationFilter` gets invoked. It matches the ROLE required by the API against the role the user has.

```java
http.authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/user-register").permitAll()
                .requestMatchers("/api/users").hasRole("USER")      // API accessed by a specific role only
                .anyRequest().authenticated())
        .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable())
        .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class) // generate token filter
        .addFilterAfter(jwtValidationFilter, JWTAuthenticationFilter.class)         // validate token filter
        .addFilterAfter(jwtRefreshFilter, JwtValidationFilter.class);               // refresh token filter
```

**Test:** register `sj` with `ROLE_ADMIN` this time (`{"username":"sj","password":"123","role":"ROLE_ADMIN"}` → `User registered successfully!`; the app was restarted with an empty in-memory H2, otherwise the unique username would clash). Generate a token:

```text
POST http://localhost:8080/generate-token   {"username":"sj","password":"123"}
200 OK • 240 ms • 692 B
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MjQwNiwiZXhwIjoxNzQzNzkzMzA2fQ.m…
Set-Cookie:    refreshToken=eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MjQwNiwiZXhwIjoxNzQ0Mzk3Mj…
```

Then call the API:

```text
GET localhost:8080/api/users
Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJzaiIsImlhdCI6MTc0Mzc5MjQwNiwiZXhwIjoxNzQzNzkzMzA2fQ.mk2BnseVGmplD_2uT6AXPtMZpn-Bxx-Qfaudqfs6hlI

Response: 403 Forbidden • 28 ms • 300 B   (empty body)
```

The `/api/users` API needs **ROLE_USER**, but the user has **ROLE_ADMIN**, so there's a mismatch → **403**. The token itself is valid (the user **is** authenticated); they just aren't **authorized**.

> Roles are not hierarchical by default: ADMIN does **not** automatically include USER. Use `hasAnyRole("USER", "ADMIN")` or define a `RoleHierarchy` bean (`ROLE_ADMIN > ROLE_USER`) if admins should get user APIs too.

---

## 14. Review: what to improve in the Part B code

The Part B code is great for learning the framework internals. Before using it for real, fix these:

| Issue | Why it matters | Fix |
|---|---|---|
| **Refresh token is a JWT with the same shape as the access token** (`{"sub","iat","exp"}`) | The 7-day refresh token can be sent as `Authorization: Bearer …` to **any API**, and `JwtValidationFilter` will accept it. That turns the refresh token into a 7-day access token | Add a `"type":"refresh"` / `"type":"access"` claim and check it in each filter, or use a random DB-stored refresh token (Part C) |
| Refresh token can't be revoked, isn't rotated | A stolen refresh cookie works for 7 days; logout can't kill it | Store refresh tokens server-side, rotate on each use (Part C) |
| Failed login/validation throws out of the filter | Returns an opaque 403/500 instead of a clean 401 | Catch `AuthenticationException` in the filters and write 401, or configure `.exceptionHandling(e -> e.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))` and `permitAll("/error")` |
| `/generate-token` accepts any HTTP method | `GET /generate-token` tries to read a JSON body | Also check `request.getMethod().equals("POST")` |
| Secret hard-coded in the class, 0.11-style jjwt API | Secret ends up in Git; deprecated methods | Load a Base64 256-bit secret from config/env (`openssl rand -base64 32`), use the 0.12 API (section 10.3) |
| Anyone can register with `"role":"ROLE_ADMIN"` | Privilege escalation | Assign `ROLE_USER` on the server; admins are created separately |
| Refresh cookie + `csrf.disable()` | A cookie is sent automatically, so CSRF matters for `/refresh-token` again (section 6) | `SameSite=Strict` on the cookie (use `ResponseCookie`), and/or a CSRF token for that endpoint. The impact is limited because the new token goes into a response header the attacker can't read |
| `new ObjectMapper()` in every request | Wasteful, ignores Boot's Jackson config | Inject the `ObjectMapper` bean |

---

# Part C: a production-style setup (controller based, DB refresh tokens)

Below is a complete setup built on the same Step 1 code. `UserRegisterEntity`, `UserRegisterEntityRepository`, `UserRegisterEntityService`, and the register API stay the same. The difference from Part B: login/refresh/logout are normal **controller endpoints**, there's **one** JWT filter, and the refresh token is a **random string stored in the DB**.

![svg](<svgs/14-production-design-refresh-rotation.svg>)

## 15. The design

| | Access token | Refresh token |
|---|---|---|
| Format | JWT (signed) | Random string (not a JWT) |
| Lifetime | 15 minutes | 7 days |
| Stored on server? | No (stateless) | Yes, in the DB |
| Sent with | Every API request | Only to `/api/auth/refresh` |
| Can be revoked? | No (it expires quickly) | Yes (delete it from the DB) |

The refresh token is stored in the DB so you can **revoke** it on logout. A JWT can't be cancelled before it expires, but a DB row can be deleted. Making the refresh token a random string instead of a JWT keeps it simple: the server just looks it up.

**Files you'll add:**

| Package | Files |
|---|---|
| `config/` | `SecurityConfig.java` (updated) |
| `jwt/` | `JwtUtil.java`, `JwtAuthFilter.java` |
| `entity/` | `RefreshToken.java` |
| `repo/` | `RefreshTokenRepository.java` |
| `service/` | `RefreshTokenService.java` |
| `dto/` | `LoginRequest.java`, `RefreshRequest.java`, `AuthResponse.java` |
| `exception/` | `InvalidRefreshTokenException.java` |
| `controller/` | `AuthController.java` |

## 16. The code

### 16.1 pom.xml

Same three jjwt dependencies as section 10.1. `jjwt-api` is what your code calls; `impl` and `jackson` do the actual signing and JSON work at runtime.

### 16.2 application.properties

```properties
# Generate with: openssl rand -base64 32   (never commit a real secret)
jwt.secret=PASTE_YOUR_BASE64_SECRET_HERE
jwt.access-expiration-ms=900000        # 15 minutes
jwt.refresh-expiration-ms=604800000    # 7 days
```

### 16.3 JwtUtil: access token generation and validation

```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.stereotype.Component;

import javax.crypto.SecretKey;
import java.util.Date;
import java.util.List;

@Component
public class JwtUtil {

    private final SecretKey key;
    private final long accessExpirationMs;

    public JwtUtil(@Value("${jwt.secret}") String secret,
                   @Value("${jwt.access-expiration-ms}") long accessExpirationMs) {
        this.key = Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret));
        this.accessExpirationMs = accessExpirationMs;
    }

    // ---------- GENERATION ----------
    public String generateAccessToken(UserDetails user) {
        List<String> roles = user.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .toList();

        Date now = new Date();
        return Jwts.builder()
                .subject(user.getUsername())                       // "sub"
                .claim("roles", roles)                             // custom claim
                .issuedAt(now)                                     // "iat"
                .expiration(new Date(now.getTime() + accessExpirationMs)) // "exp"
                .signWith(key)                                     // HS256 signature
                .compact();                                        // header.payload.signature
    }

    // ---------- VALIDATION ----------
    // Throws JwtException if the signature is invalid, the token is expired, or it is malformed
    public Claims parseClaims(String token) {
        return Jwts.parser()
                .verifyWith(key)
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    public String extractUsername(String token) {
        return parseClaims(token).getSubject();
    }

    public boolean isTokenValid(String token, UserDetails user) {
        return extractUsername(token).equals(user.getUsername());
    }
}
```

**How it works**
- **Constructor:** decodes your Base64 secret into a `SecretKey`. `hmacShaKeyFor` throws an error at startup if the key is shorter than 256 bits, so a weak key can't slip through.
- **`generateAccessToken`:** builds the three parts:
  - Header: `{"alg":"HS256"}`, added automatically because the key is an HMAC key.
  - Payload: `sub`, `roles`, `iat`, `exp`.
  - Signature: `signWith(key)` computes HMAC-SHA256 over the header and payload.
  - `compact()` joins them into `xxxxx.yyyyy.zzzzz`.
- **`parseClaims`:** this one call does all the validation:
  1. splits the token and decodes it,
  2. recomputes the signature with your key and compares it (a tampered payload throws `SignatureException`),
  3. checks `exp` (an expired token throws `ExpiredJwtException`),
  4. rejects unsigned `alg: none` tokens.

  If it returns without throwing, the token is genuine and still valid.
- **`isTokenValid`:** since signature and expiry are already checked during parsing, all that's left is confirming the token belongs to this user.

### 16.4 JwtAuthFilter: validates the token on every request

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtUtil jwtUtil;
    private final UserRegisterEntityService userService;

    public JwtAuthFilter(JwtUtil jwtUtil, UserRegisterEntityService userService) {
        this.jwtUtil = jwtUtil;
        this.userService = userService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {

        String header = request.getHeader("Authorization");

        // 1. No Bearer token? Let the request continue unauthenticated.
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        String token = header.substring(7); // remove "Bearer "

        try {
            // 2. Validate signature + expiry and read the username
            String username = jwtUtil.extractUsername(token);

            if (username != null
                    && SecurityContextHolder.getContext().getAuthentication() == null) {

                // 3. Load the user from the DB
                UserDetails user = userService.loadUserByUsername(username);

                if (jwtUtil.isTokenValid(token, user)) {
                    // 4. Mark this request as authenticated
                    UsernamePasswordAuthenticationToken auth =
                            new UsernamePasswordAuthenticationToken(
                                    user, null, user.getAuthorities());
                    auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                    SecurityContextHolder.getContext().setAuthentication(auth);
                }
            }
        } catch (JwtException | UsernameNotFoundException e) {
            // Invalid/expired token or deleted user: do nothing.
            // The context stays empty, so Spring returns 401 for protected URLs.
        }

        chain.doFilter(request, response);
    }
}
```

**How it works**
- `OncePerRequestFilter` guarantees the filter runs exactly once per request.
- `SecurityContextHolder` is how Spring knows who is calling. Putting an `Authentication` into it is the same as saying "this request is logged in as this user, with these roles". Your `/api/users` endpoint reads from this same place.
- The filter never rejects a request itself. It either sets the authentication or leaves it empty, and the rules in `SecurityConfig` decide what happens next. That's why the public endpoints (register, login, refresh) still work without a token.
- The authentication is built with `null` credentials because the password isn't needed after login.
- Compared to Part B, this filter does the provider's job itself (no custom `AuthenticationToken`/`AuthenticationProvider`). Both are valid; Part B follows the framework's manager/provider design more strictly.
- It's a `@Component`, so Spring Boot would **also** register it as a regular servlet filter. It still runs only once thanks to `OncePerRequestFilter`, but to be clean, add a `FilterRegistrationBean<JwtAuthFilter>` with `setEnabled(false)`, or don't make it a `@Component` and create it in `SecurityConfig`.

### 16.5 RefreshToken entity

```java
@Entity
@Table(name = "refresh_tokens")
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 200)
    private String token;

    @ManyToOne(optional = false)
    @JoinColumn(name = "user_id")
    private UserRegisterEntity user;

    @Column(nullable = false)
    private Instant expiryDate;

    public Long getId() { return id; }
    public String getToken() { return token; }
    public void setToken(String token) { this.token = token; }
    public UserRegisterEntity getUser() { return user; }
    public void setUser(UserRegisterEntity user) { this.user = user; }
    public Instant getExpiryDate() { return expiryDate; }
    public void setExpiryDate(Instant expiryDate) { this.expiryDate = expiryDate; }
}
```

`@ManyToOne` means one user can have several refresh tokens, for example one per device (phone, laptop). Each login creates a new row.

### 16.6 RefreshTokenRepository

```java
@Repository
public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {

    Optional<RefreshToken> findByToken(String token);

    void deleteByUser(UserRegisterEntity user);
}
```

`findByToken` looks up a token when the client sends it. `deleteByUser` removes all of a user's tokens, which gives you "log out from all devices".

### 16.7 InvalidRefreshTokenException

```java
@ResponseStatus(HttpStatus.UNAUTHORIZED)
public class InvalidRefreshTokenException extends RuntimeException {
    public InvalidRefreshTokenException(String message) {
        super(message);
    }
}
```

`@ResponseStatus` makes Spring automatically return **401** whenever this exception is thrown from a controller.

### 16.8 RefreshTokenService: generation, rotation, revocation

```java
@Service
public class RefreshTokenService {

    private final RefreshTokenRepository refreshTokenRepository;
    private final long refreshExpirationMs;
    private final SecureRandom secureRandom = new SecureRandom();

    public RefreshTokenService(RefreshTokenRepository refreshTokenRepository,
                               @Value("${jwt.refresh-expiration-ms}") long refreshExpirationMs) {
        this.refreshTokenRepository = refreshTokenRepository;
        this.refreshExpirationMs = refreshExpirationMs;
    }

    // ---------- GENERATION ----------
    @Transactional
    public RefreshToken createRefreshToken(UserRegisterEntity user) {
        RefreshToken refreshToken = new RefreshToken();
        refreshToken.setUser(user);
        refreshToken.setToken(generateRandomToken());
        refreshToken.setExpiryDate(Instant.now().plusMillis(refreshExpirationMs));
        return refreshTokenRepository.save(refreshToken);
    }

    // ---------- VALIDATION + ROTATION ----------
    @Transactional(noRollbackFor = InvalidRefreshTokenException.class)
    public RefreshToken rotate(String oldTokenValue) {
        RefreshToken oldToken = refreshTokenRepository.findByToken(oldTokenValue)
                .orElseThrow(() -> new InvalidRefreshTokenException("Invalid refresh token"));

        // A refresh token can be used only once: delete it right away
        refreshTokenRepository.delete(oldToken);

        if (oldToken.getExpiryDate().isBefore(Instant.now())) {
            throw new InvalidRefreshTokenException("Refresh token expired, please log in again");
        }

        // Issue a brand-new refresh token for the same user
        return createRefreshToken(oldToken.getUser());
    }

    // ---------- REVOCATION ----------
    @Transactional
    public void revoke(String tokenValue) {
        refreshTokenRepository.findByToken(tokenValue)
                .ifPresent(refreshTokenRepository::delete);
    }

    @Transactional
    public void revokeAllForUser(UserRegisterEntity user) {
        refreshTokenRepository.deleteByUser(user);
    }

    private String generateRandomToken() {
        byte[] bytes = new byte[64];
        secureRandom.nextBytes(bytes);
        return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
    }
}
```

**How it works**
- **`generateRandomToken`:** 64 bytes from `SecureRandom` (cryptographically secure, unlike `Random`) give 512 bits of randomness, encoded as a URL-safe string (86 characters, which fits `length = 200`). It can't be guessed.
- **`createRefreshToken`:** saves a row of token, user, and expiry date.
- **`rotate`** is the refresh step, and it's the most important method here:
  1. Look up the token. If it isn't found, it's fake or already used, so return 401.
  2. **Delete it immediately**, so it can never be used again.
  3. If it has expired, return 401 and the user must log in again.
  4. Create and return a **new** refresh token.

  This is called **refresh token rotation**. If an attacker steals a refresh token, it stops working as soon as either the attacker or the real user uses it once.
- `noRollbackFor`: by default, throwing a `RuntimeException` rolls back the transaction, which would undo the delete. This setting keeps the expired token deleted even though an exception is thrown.
- **`revoke`:** deletes one token (logout on this device). **`revokeAllForUser`** deletes all of them (logout everywhere, or after a password change).

### 16.9 DTOs

```java
public record LoginRequest(String username, String password) {}

public record RefreshRequest(String refreshToken) {}

public record AuthResponse(String accessToken, String refreshToken) {}
```

Records are short immutable classes. Spring converts JSON to and from them automatically.

### 16.10 AuthController: login, refresh, logout

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthenticationManager authenticationManager;
    private final JwtUtil jwtUtil;
    private final RefreshTokenService refreshTokenService;

    public AuthController(AuthenticationManager authenticationManager,
                          JwtUtil jwtUtil,
                          RefreshTokenService refreshTokenService) {
        this.authenticationManager = authenticationManager;
        this.jwtUtil = jwtUtil;
        this.refreshTokenService = refreshTokenService;
    }

    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody LoginRequest request) {
        try {
            // 1. Check username + password
            Authentication authentication = authenticationManager.authenticate(
                    new UsernamePasswordAuthenticationToken(request.username(), request.password()));

            UserRegisterEntity user = (UserRegisterEntity) authentication.getPrincipal();

            // 2. Issue both tokens
            String accessToken = jwtUtil.generateAccessToken(user);
            RefreshToken refreshToken = refreshTokenService.createRefreshToken(user);

            return ResponseEntity.ok(new AuthResponse(accessToken, refreshToken.getToken()));

        } catch (AuthenticationException e) {
            return ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                    .body("Invalid username or password");
        }
    }

    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(@RequestBody RefreshRequest request) {
        // Validates + rotates; throws 401 if invalid/expired
        RefreshToken newRefreshToken = refreshTokenService.rotate(request.refreshToken());

        String newAccessToken = jwtUtil.generateAccessToken(newRefreshToken.getUser());

        return ResponseEntity.ok(new AuthResponse(newAccessToken, newRefreshToken.getToken()));
    }

    @PostMapping("/logout")
    public ResponseEntity<String> logout(@RequestBody RefreshRequest request) {
        refreshTokenService.revoke(request.refreshToken());
        return ResponseEntity.ok("Logged out");
    }
}
```

**How it works**
- **Login:** `authenticationManager.authenticate(...)` does the following for you:
  1. calls your `loadUserByUsername` to fetch the user,
  2. runs `passwordEncoder.matches(rawPassword, storedHash)` with BCrypt,
  3. throws `BadCredentialsException` (a subclass of `AuthenticationException`) on failure.

  On success, `getPrincipal()` returns your `UserRegisterEntity`, because that's what `loadUserByUsername` returned.
- **Refresh:** no password is needed. The refresh token proves the user logged in recently. You get back a new access token **and** a new refresh token, and the old refresh token is gone.
- **Logout:** deletes the refresh token. The current access token keeps working for up to 15 minutes, which is why access tokens are kept short. The client should also discard it.

### 16.11 SecurityConfig (updated)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;

    public SecurityConfig(JwtAuthFilter jwtAuthFilter) {
        this.jwtAuthFilter = jwtAuthFilter;
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/user-register", "/api/auth/**").permitAll()
                    .anyRequest().authenticated())
            .exceptionHandling(e -> e
                    .authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

**What changed from the Step 1 version**
- `"/api/auth/**"` is public, because login, refresh, and logout must work without an access token.
- The `AuthenticationManager` bean exposes Spring's manager so `AuthController` can use it. Spring Boot wires it automatically to your `UserDetailsService` (`UserRegisterEntityService`) and your `PasswordEncoder` bean, creating the `DaoAuthenticationProvider` for you.
- `HttpStatusEntryPoint(UNAUTHORIZED)`: without this, Spring returns **403** for missing or expired tokens (exactly what we saw in Part B). A **401** is the correct status, and the frontend uses it as the signal "call `/refresh` now".
- `addFilterBefore(...)` makes your JWT filter run before Spring's built-in login filter, so the request is already authenticated when it reaches authorization.

## 17. The complete flow

**1. Register**
```text
POST /api/user-register
{"username":"mohit","password":"1234","role":"ROLE_USER"}
```

**2. Log in**
```text
POST /api/auth/login
{"username":"mohit","password":"1234"}

→ 200 {"accessToken":"eyJhbGciOiJIUzI1NiJ9...","refreshToken":"q8Zk3...xY"}
```

**3. Call a protected API**
```text
GET /api/users
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
→ 200
```
`JwtAuthFilter` validates the token, sets the `SecurityContext`, and the controller runs.

**4. After 15 minutes the access token expires**
```text
GET /api/users  →  401
```

**5. The client refreshes**
```text
POST /api/auth/refresh
{"refreshToken":"q8Zk3...xY"}

→ 200 {"accessToken":"<new JWT>","refreshToken":"<new random token>"}
```
The old refresh token is now deleted. The client retries step 3 with the new access token. The user never notices any of this.

**6. Log out**
```text
POST /api/auth/logout
{"refreshToken":"<current refresh token>"}
```

**7. After 7 days without use**, the refresh token has expired, `/refresh` returns 401, and the user has to log in again.

## 18. Improvements for a real project

- **Hash refresh tokens in the DB.** Store a SHA-256 hash of the token instead of the raw value, so a database leak doesn't hand out working tokens.
- **Reuse detection.** If an already-used refresh token shows up again, it was probably stolen. Call `revokeAllForUser` to log that user out everywhere. (To detect reuse you must keep used tokens marked as `used` instead of deleting them.)
- **Clean up expired rows** with a `@Scheduled` job that deletes tokens past their `expiryDate`.
- **Refresh token storage on the frontend.** Putting it in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie protects it from XSS. If you do that, remember from section 6 that CSRF protection matters again for the `/refresh` endpoint.
- **Lock down roles at registration.** The register API still lets anyone send `"role":"ROLE_ADMIN"`. Set `ROLE_USER` on the server instead of trusting the request.

---

# Part D: logout and revocation

## 19. A JWT stays valid until exp: options 1-4

![svg](<svgs/15-logout-revocation-options.svg>)

**A JWT stays valid until its `exp` time, even after logout.** The server doesn't store it anywhere, so there's nothing to delete. Anyone holding the token can keep using it until it expires.

That's the main trade-off of stateless JWT. To invalidate a token before it expires, the server has to keep *some* state again. Here are the options, from simplest to strongest.

### Option 1: Short access token + revocable refresh token (what Part C already has)

- The access token lives only **15 minutes**.
- Logout **deletes the refresh token** from the DB.
- The client deletes both tokens from its storage.

After logout, the old access token works for at most 15 more minutes, and then it can never be renewed. **For most apps this is good enough**, and it's what most companies do. Lower the expiry (say, 5 minutes) to shrink the window further.

Use options 2 and 3 when you need the token to stop working **immediately**.

### Option 2: Denylist (blacklist) of logged-out tokens

![svg](<svgs/16-denylist-and-token-version.svg>)

Give every JWT a unique ID (`jti`). On logout, save that ID. The filter rejects any token whose ID is on the list. You only need to keep each entry **until the token would have expired anyway**, so the list stays small.

**Step 1: add a unique ID to every token (JwtUtil)**

```java
public String generateAccessToken(UserDetails user) {
    List<String> roles = user.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .toList();

    Date now = new Date();
    return Jwts.builder()
            .id(UUID.randomUUID().toString())   // "jti": unique ID for this token
            .subject(user.getUsername())
            .claim("roles", roles)
            .issuedAt(now)
            .expiration(new Date(now.getTime() + accessExpirationMs))
            .signWith(key)
            .compact();
}
```

**Step 2: table for revoked tokens**

```java
@Entity
@Table(name = "revoked_tokens")
public class RevokedToken {

    @Id
    private String jti;            // the token's unique ID

    @Column(nullable = false)
    private Instant expiresAt;     // when the JWT would expire anyway

    protected RevokedToken() {}    // required by JPA

    public RevokedToken(String jti, Instant expiresAt) {
        this.jti = jti;
        this.expiresAt = expiresAt;
    }
}
```

```java
@Repository
public interface RevokedTokenRepository extends JpaRepository<RevokedToken, String> {

    void deleteByExpiresAtBefore(Instant time);
}
```

**Step 3: TokenBlacklistService**

```java
@Service
public class TokenBlacklistService {

    private final RevokedTokenRepository repository;
    private final JwtUtil jwtUtil;

    public TokenBlacklistService(RevokedTokenRepository repository, JwtUtil jwtUtil) {
        this.repository = repository;
        this.jwtUtil = jwtUtil;
    }

    public void blacklist(String token) {
        try {
            Claims claims = jwtUtil.parseClaims(token);
            repository.save(new RevokedToken(
                    claims.getId(),
                    claims.getExpiration().toInstant()));
        } catch (JwtException e) {
            // Already expired or invalid: nothing to blacklist
        }
    }

    public boolean isRevoked(String jti) {
        return repository.existsById(jti);
    }

    // Runs every hour: removes entries for tokens that have expired anyway
    @Scheduled(fixedRate = 3600000)
    @Transactional
    public void cleanup() {
        repository.deleteByExpiresAtBefore(Instant.now());
    }
}
```

Add `@EnableScheduling` to your main application class so `cleanup()` runs.

**Step 4: check the denylist in JwtAuthFilter**

```java
try {
    Claims claims = jwtUtil.parseClaims(token);   // signature + expiry check

    // NEW: reject tokens that were logged out
    if (tokenBlacklistService.isRevoked(claims.getId())) {
        chain.doFilter(request, response);         // stays unauthenticated → 401
        return;
    }

    String username = claims.getSubject();
    if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
        UserDetails user = userService.loadUserByUsername(username);
        UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
        auth.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
        SecurityContextHolder.getContext().setAuthentication(auth);
    }
} catch (JwtException | UsernameNotFoundException e) {
    // invalid token: leave unauthenticated
}
```

(Inject `TokenBlacklistService` into the filter's constructor.)

**Step 5: logout revokes both tokens (AuthController)**

```java
@PostMapping("/logout")
public ResponseEntity<String> logout(
        @RequestHeader(value = "Authorization", required = false) String authHeader,
        @RequestBody RefreshRequest request) {

    // 1. Kill the refresh token (no more new access tokens)
    refreshTokenService.revoke(request.refreshToken());

    // 2. Kill the current access token immediately
    if (authHeader != null && authHeader.startsWith("Bearer ")) {
        tokenBlacklistService.blacklist(authHeader.substring(7));
    }

    return ResponseEntity.ok("Logged out");
}
```

Now the logout request sends `Authorization: Bearer <accessToken>` plus `{"refreshToken": "..."}` in the body, and **both tokens stop working instantly**.

**Redis is a better fit than a DB table** for the denylist in production. You store `jti` with a TTL equal to the token's remaining lifetime, Redis deletes it automatically when it expires (no cleanup job), and lookups are much faster than a DB query.

### Option 3: Token version per user (logout from all devices)

The denylist handles one token at a time. To kill **every** token for a user at once (after "log out everywhere", a password change, or a ban), store a version number on the user.

**Add a field to UserRegisterEntity**

```java
@Column(nullable = false)
private int tokenVersion = 0;

public int getTokenVersion() { return tokenVersion; }
public void incrementTokenVersion() { this.tokenVersion++; }
```

**Put the version into the JWT (JwtUtil)**

```java
public String generateAccessToken(UserRegisterEntity user) {
    // ... same as before, plus:
    // .claim("ver", user.getTokenVersion())
}
```

**Compare it in JwtAuthFilter**

```java
UserRegisterEntity user = (UserRegisterEntity) userService.loadUserByUsername(username);

Integer tokenVer = claims.get("ver", Integer.class);
if (tokenVer == null || tokenVer != user.getTokenVersion()) {
    chain.doFilter(request, response);   // old token → reject
    return;
}
```

**Logout from all devices**

```java
@Transactional
public void logoutAllDevices(UserRegisterEntity user) {
    user.incrementTokenVersion();              // every existing JWT now has an old "ver"
    userRepository.save(user);
    refreshTokenService.revokeAllForUser(user); // and no refresh token can renew them
}
```

**How it works:** a token issued when the version was `3` carries `"ver": 3`. After the increment, the DB says `4`, so the filter rejects every old token at once. New logins get `"ver": 4`.

This costs nothing extra in your app, because your filter **already loads the user from the DB** on every request.

### Option 4: Change the secret key (emergency only)

If your secret key leaks, replace it. Every token ever issued becomes invalid instantly, and **every user is logged out**. Use this only for emergencies.

### Which one to use

| Need | Solution |
|---|---|
| Normal app, a few minutes of leftover validity is acceptable | Option 1: short expiry + delete refresh token |
| Logout must take effect instantly | Option 1 + Option 2 (denylist, ideally Redis) |
| "Log out all devices", password change, banning a user | Option 3 (token version) |
| Secret key leaked | Option 4 (rotate the key) |

**A good combination for this project:** 15-minute access tokens, refresh token rotation (already done), and token version (Option 3). It needs no extra table or Redis, and it covers password changes and logout-all.

Keep in mind that options 2 and 3 make your API **partly stateful** again, since each request does a lookup. That's the price of instant revocation, and it's an accepted trade-off. Most real systems do some version of it.

## 20. 20 logins = 20 JWTs: is that a problem?

*If a person logs in and out 15 to 20 times, 15 to 20 JWT tokens are generated.*

![svg](<svgs/17-many-logins-what-piles-up.svg>)

Yes, every login creates a **new** JWT, so 20 logins produce 20 tokens. That's normal and not a problem. Here's why, and what does need handling.

**The JWTs themselves cost nothing**
- **The server doesn't store JWTs.** A token exists only on the client that received it, so 20 tokens use zero database space.
- **Generating one is very cheap.** It's a single HMAC computation, a few microseconds.
- **Old tokens die on their own.** Each has a 15-minute `exp`, after which it's useless forever. You never have to delete anything.

So at any moment there are at most a handful of "still valid" tokens for that user, and only within the last 15 minutes.

**Are the old ones a security risk?** Not really. A logged-out token is still technically valid for up to 15 minutes, but only the person who received it has it. Someone would have to **steal** it in that window to misuse it.

| Setup | What happens with 20 login/logout cycles |
|---|---|
| Option 1 (short expiry) | Old tokens expire within 15 minutes. Nothing is stored. |
| Option 2 (denylist) | Each logout adds 1 row, so at most ~20 rows, and the cleanup job removes each one once its token has expired. |
| Option 3 (token version) | Nothing is stored. If you increment the version on logout, every older token dies instantly. |

**What does pile up: refresh tokens.** Refresh tokens **are** stored in the DB. Logout deletes the row, so login → logout → login is fine. The problem is a user who logs in **without** logging out (closes the tab, clears the browser, logs in on many devices). Each login adds a row that lives for 7 days. Two fixes:

**Fix 1: delete expired refresh tokens regularly**

```java
// RefreshTokenRepository
void deleteByExpiryDateBefore(Instant time);
```

```java
// RefreshTokenService
@Scheduled(cron = "0 0 3 * * *")   // every day at 3 AM
@Transactional
public void deleteExpiredTokens() {
    refreshTokenRepository.deleteByExpiryDateBefore(Instant.now());
}
```

(Needs `@EnableScheduling` on your main class.)

**Fix 2: limit active sessions per user.** For example, allow at most 5 devices. On a new login, the oldest session is removed.

```java
// RefreshTokenRepository
List<RefreshToken> findByUserOrderByExpiryDateAsc(UserRegisterEntity user);
```

```java
// RefreshTokenService
private static final int MAX_SESSIONS = 5;

@Transactional
public RefreshToken createRefreshToken(UserRegisterEntity user) {
    List<RefreshToken> existing = refreshTokenRepository.findByUserOrderByExpiryDateAsc(user);

    // Remove the oldest ones so that, after adding the new one, there are at most MAX_SESSIONS
    int toRemove = existing.size() - (MAX_SESSIONS - 1);
    for (int i = 0; i < toRemove; i++) {
        refreshTokenRepository.delete(existing.get(i));
    }

    RefreshToken refreshToken = new RefreshToken();
    refreshToken.setUser(user);
    refreshToken.setToken(generateRandomToken());
    refreshToken.setExpiryDate(Instant.now().plusMillis(refreshExpirationMs));
    return refreshTokenRepository.save(refreshToken);
}
```

With `MAX_SESSIONS = 1`, you get "only one active login at a time", like some banking apps: logging in on a new device logs out the old one.

**One more thing: rate-limit the login endpoint.** Logging in 20 times in a row is harmless for one honest user. But someone hammering `/api/auth/login` thousands of times is usually **password guessing**, and BCrypt checks are deliberately slow, so it also loads your server. Limit login attempts per IP or username (for example, 5 per minute) with a library like **Bucket4j**, or at your API gateway or Nginx.

**Summary**
- Many JWTs being created is fine: they aren't stored and they expire by themselves.
- Refresh tokens are what accumulate, so clean up expired ones and optionally cap sessions per user.
- If you want logout to kill every old token instantly, use the token version from Option 3.

---

## 21. Interview questions

**Q1. What is a JWT and what are its three parts?**
A signed, Base64URL-encoded token: `header.payload.signature`. The header names the algorithm (`{"alg":"HS256"}`), the payload carries claims (`sub`, `iat`, `exp`, roles…), and the signature is `HMAC(header.payload, secret)` (or an RSA/EC signature). It is signed, not encrypted: anyone can read the payload, but nobody can change it without invalidating the signature.

**Q2. Can a user change their role inside the token?**
They can edit the payload, but the server recomputes the signature with its secret and it won't match, so the token is rejected (`SignatureException` → 401). Forgery is only possible with a weak or leaked secret, `alg: none` acceptance, or RS256→HS256 algorithm confusion.

**Q3. Why doesn't Spring Security provide JWT authentication out of the box (in the course's sense)?**
Apps differ in payload content, signing algorithm (HMAC vs RSA) and refresh strategy, so the course builds it by hand. (Spring Security **does** ship `oauth2-resource-server`: `http.oauth2ResourceServer(o -> o.jwt(...))` validates JWTs with a `JwtDecoder` and `JwtAuthenticationProvider`, which is the standard choice when tokens come from an auth server like Keycloak or Auth0.)

**Q4. Explain how ProviderManager chooses an AuthenticationProvider.**
It loops over its provider list and calls `supports(authentication.getClass())` on each. It skips providers that return false, calls `authenticate()` on those that return true, and stops at the first non-null result. That's why a custom `JwtAuthenticationToken` plus a provider whose `supports()` matches it is enough to plug JWT into the framework, while `UsernamePasswordAuthenticationToken` still goes to `DaoAuthenticationProvider`.

**Q5. Walk through the request flow for `GET /api/users` with a Bearer token.**
The JWT filter extracts the token → wraps it in an unauthenticated `Authentication` → `AuthenticationManager` → the JWT provider validates signature and expiry, reads `sub`, loads `UserDetails`, and returns an authenticated `UsernamePasswordAuthenticationToken` with authorities → the filter puts it in `SecurityContextHolder` → `filterChain.doFilter()` → `AuthorizationFilter` checks the rules (`authenticated()`, `hasRole`) → controller.

**Q6. Why do we disable CSRF and sessions for JWT APIs?**
`STATELESS`: each request carries its own proof, and there's no `HttpSession`. CSRF exploits credentials the browser attaches automatically (cookies). A Bearer header is only added by your JS, so a forged cross-site request has no token. If the JWT (or refresh token) lives in a cookie, CSRF protection is needed again.

**Q7. Why short-lived access tokens + refresh tokens?**
A JWT can't be deleted, so a stolen long-lived one is dangerous. Keeping access tokens at 5–15 min limits the damage, and a long-lived refresh token (sent only to the refresh endpoint, ideally stored server-side and rotated) gives new access tokens without asking for the password again.

**Q8. Where should the client store tokens?**
Access token: in memory (or localStorage, accepting XSS risk). Refresh token: an `HttpOnly; Secure; SameSite=Strict` cookie scoped with `Path` to the refresh endpoint, so JS can't read it and it isn't sent everywhere. Then protect the refresh endpoint against CSRF.

**Q9. What is refresh token rotation and reuse detection?**
Each refresh deletes (or marks used) the old refresh token and issues a new one, so every refresh token works once. If a used token is presented again, someone copied it, so revoke all of that user's tokens.

**Q10. How do you log a user out with JWT?**
Delete the refresh token (Option 1). For immediate effect, add the token's `jti` to a denylist (Redis with TTL = remaining lifetime), or bump a per-user `tokenVersion` claim to kill all their tokens. Rotating the signing key logs everyone out (emergency only).

**Q11. 401 vs 403 in a JWT API?**
401: not authenticated (missing, invalid or expired token); the client should refresh or log in. 403: authenticated but not allowed (e.g. a ROLE_ADMIN user calling a `hasRole("USER")` endpoint). Spring returns 403 for both by default when no entry point is configured, so set `HttpStatusEntryPoint(UNAUTHORIZED)`.

**Q12. HS256 vs RS256: when to use which?**
HS256: one shared secret, simple, fine when the same service issues and verifies. RS256/ES256: the private key signs, the public key verifies. Use it when many services verify tokens but only the auth server may issue them (publish keys via JWKS).

**Q13. What problem do you see if the refresh token is also a JWT signed with the same key and validated by the same provider?**
It is indistinguishable from an access token, so a 7-day refresh token can be used directly as a Bearer token on any API. Add a `type` claim (`access`/`refresh`) and check it, use a separate key, or use opaque DB-stored refresh tokens.

**Q14. A user's role changed but their old token still has the old role. How do you handle it?**
Either accept staleness up to the access token's lifetime (keep it short), load authorities from the DB in the filter on each request (as our filter already does via `loadUserByUsername`), or bump the token version to force re-login.

**Q15. Why does our custom filter use `OncePerRequestFilter`, and why isn't it a `@Component` in Part B?**
`OncePerRequestFilter` guarantees a single execution per request even with forwards/includes. If it were a `@Component`, Spring Boot would also auto-register it as a servlet filter outside the security chain, so it's instantiated in `SecurityConfig` and added with `addFilterBefore`/`addFilterAfter` (or the auto-registration is disabled with a `FilterRegistrationBean`).
