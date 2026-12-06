# Spring Boot Security, Part 8: OAuth2 / OIDC Authentication

> All diagrams are in [svgs/](svgs/). Most are **animated**: a coloured dot moves along the arrows (blue = request / front-channel, violet = back-channel server-to-server, orange = redirect or user action, green = response, red = error), the active box lights up, and the yellow bar at the bottom explains each step.
>
> All code, logs and debugger values that were in screenshots are now written out as text.

## Table of contents
1. [What is OAuth](#1-what-is-oauth)
2. [Quick recap: the Authorization Code Grant flow (13 steps)](#2-quick-recap-the-authorization-code-grant-flow-13-steps)
3. [Why not return the token directly in step 6? Front-channel vs back-channel](#3-why-not-return-the-token-directly-in-step-6-front-channel-vs-back-channel)
4. [Where does each step happen? User vs browser vs server](#4-where-does-each-step-happen-user-vs-browser-vs-server)
5. [OAuth2 vs OIDC](#5-oauth2-vs-oidc)
6. [Step 1: register the app with the authorization server](#6-step-1-register-the-app-with-the-authorization-server)
7. [Configuration: pom.xml and application.properties](#7-configuration-pomxml-and-applicationproperties)
8. [Why all these URLs? Property by property](#8-why-all-these-urls-property-by-property)
9. [SecurityConfig and controller: let's try it](#9-securityconfig-and-controller-lets-try-it)
10. [The twist: Postman gets the login page](#10-the-twist-postman-gets-the-login-page)
11. [Internal flow, part 1: /login and /oauth2/authorization/{registration_id}](#11-internal-flow-part-1-login-and-oauth2authorizationregistration_id)
12. [Internal flow, part 2: the callback, the token call and the session](#12-internal-flow-part-2-the-callback-the-token-call-and-the-session)
13. [Subsequent requests: why OAuth login is stateful](#13-subsequent-requests-why-oauth-login-is-stateful)
14. [Making it stateless: return the ID token and validate it](#14-making-it-stateless-return-the-id-token-and-validate-it)
15. [Review: problems in the stateless code and the better way](#15-review-problems-in-the-stateless-code-and-the-better-way)
16. [Key points](#16-key-points)
17. [Interview questions](#17-interview-questions)

---

## 1. What is OAuth

OAuth is an **Open Authorization framework** that enables **secure third-party access to a user's protected data**, without the user giving their password to the third party.

It has different **grant types**, such as:
- **Authorization Code Grant** (the one used for user login, usually with **PKCE** for public clients),
- **Implicit Grant** (deprecated: it returned the token in the URL),
- **Client Credentials Grant** (machine-to-machine, no user),
- etc. (Device Code, Refresh Token grant…).

---

## 2. Quick recap: the Authorization Code Grant flow (13 steps)

![svg](<svgs/01-authorization-code-grant-13-steps.svg>)

The diagram is a **sequence diagram** of the complete OAuth 2.0 Authorization Code Grant flow. It involves **4 actors**:

| Actor | Role |
|---|---|
| **Resource Owner** | The end user (you) who owns the data and wants to sign in |
| **Client (Insta)** | The third-party application (e.g. Instagram) that wants to access your data |
| **Gmail Authorization Server** | The OAuth provider (Google/Gmail) that authenticates the user and issues tokens |
| **Gmail Resource Server** | The API server that holds the user's protected data (e.g. Gmail contacts, calendar) |

### Step-by-step breakdown

**Step 1: Registration** *(Client → Authorization Server)*
> Before the flow begins, the **Client (Insta)** must register itself with the **Gmail Authorization Server** (one-time setup). During registration, the client provides its name, redirect URI, and the scopes it needs.

**Step 2: Client ID & Secret** *(Authorization Server → Client)*
> After registration, the Authorization Server issues a **Client ID** (public identifier) and a **Client Secret** (private key). These are used in later steps to prove the client's identity.

**Step 3: Sign in using Gmail** *(Resource Owner → Client)*
> The user clicks "Sign in with Gmail" on the client app (Insta). This starts the OAuth flow.

**Step 4: Redirect owner to Authorization Server** *(Client → Authorization Server)*
> The client redirects the user's browser to Google's **login/consent page**, passing:
> - `client_id`
> - `redirect_uri`
> - `response_type=code`
> - `scope` (what permissions are being requested)
> - `state` (CSRF protection token)

**Step 5: Owner authenticates and provides consent** *(at the Authorization Server)*
> The user **logs in** with their Gmail credentials on Google's page and sees a **consent screen** listing the permissions the client is requesting (e.g. read your contacts). The user **approves or denies**. *(This is the highlighted box in the diagram, the most important user interaction.)*

**Step 6: Provides Authorization Code** *(Authorization Server → Client)*
> If the user consents, the Authorization Server redirects back to the client's `redirect_uri` with a short-lived, single-use **authorization code** in the URL query. This code is **not an access token**; it's just a ticket to get one.

**Step 7: Request token using the authorization code** *(Client → Authorization Server)*
> The client makes a **back-channel (server-to-server) request** to the **token endpoint**, sending:
> - `code` (from step 6)
> - `client_id`
> - `client_secret`
> - `redirect_uri`
>
> This happens server-side, keeping the client secret hidden from the browser.

**Step 8: Provides token and refresh token** *(Authorization Server → Client)*
> The Authorization Server validates everything and responds with:
> - **Access token**: used to call protected APIs
> - **Refresh token**: used to get a new access token when the current one expires
> - *(In OIDC flows, an **ID token** is also returned here)*

**Step 9: Request protected owner data using the token** *(Client → Resource Server)*
> The client calls the **Gmail Resource Server API** (e.g. to fetch contacts), with `Authorization: Bearer <token>`.

**Step 10: Validate token** *(Resource Server → Authorization Server)*
> The resource server checks the access token with the Authorization Server: **is it authentic and still valid** (not expired, not revoked)? (With JWT access tokens, the resource server can instead verify the signature locally with the server's public keys.)

**Step 11: Valid or invalid** *(Authorization Server → Resource Server)*
> The Authorization Server answers whether the token is **valid or invalid**.

**Step 12: If valid, provides details; else 4XX error** *(Resource Server → Client)*
> - **Valid** → the resource server returns the requested user data.
> - **Invalid/expired** → `401 Unauthorized` or `403 Forbidden`.

**Step 13: Sign-in successful or failure** *(Client → Resource Owner)*
> The client shows the result to the user:
> - ✅ **Success** → user is logged in, profile data is shown
> - ❌ **Failure** → an error message is shown

**Key takeaways**
- The **authorization code** (step 6) is temporary and single-use; it is **not** the access token.
- The **client secret** never reaches the browser; the token exchange (step 7) is server-to-server.
- The **resource server** doesn't blindly trust tokens; it validates them (steps 10-11).
- **Steps 9-12 are specific to OAuth2** (accessing protected data). In **OIDC**, you can skip them if you only need to authenticate the user with the ID token.

---

## 3. Why not return the token directly in step 6? Front-channel vs back-channel

![svg](<svgs/02-front-channel-vs-back-channel.svg>)

This is the most important design decision in OAuth 2.0. The answer is **security**, specifically the difference between **front-channel** and **back-channel** communication.

**🌐 Front-channel (steps 3-6): browser-based, visible, risky.** Step 6 happens via a **browser redirect** (the URL changes), so the authorization code travels through:
- 🔴 **the browser URL bar**: visible to the user and any browser extensions,
- 🔴 **browser history**: logged on the device,
- 🔴 **web server access logs**: via the `Referer` HTTP header,
- 🔴 **any proxy/middleman** between the user and the server.

If the **access token** were returned here (in the URL), it would be exposed in all these places. Anyone with the browser history or the URL would have full access to the user's data. That's exactly what the **Implicit Grant** did, and why it's now deprecated.

**🔒 Back-channel (steps 7-8): server-to-server, hidden, safe.**
- ✅ The token **never appears in any URL**.
- ✅ The token **never touches browser history**.
- ✅ **`client_secret`** is sent along. It proves the client's identity: only the real Insta server knows the secret, not a hacker who grabbed the code from the URL.

**🔑 The authorization code is safe to expose because:**
1. it is **short-lived** (expires in ~10 minutes),
2. it is **single-use**: once exchanged, it's invalidated immediately,
3. it is **useless alone**: exchanging it also needs the `client_secret`, which only the server knows. (For public clients like SPAs or mobile apps that can't keep a secret, **PKCE** plays this role: a one-time `code_verifier` that only the original client knows.)

| | Front-channel (step 6) | Back-channel (steps 7-8) |
|---|---|---|
| **Travels via** | Browser redirect / URL | Direct HTTPS server call |
| **Visible in browser?** | ✅ Yes | ❌ No |
| **Logged in history?** | ✅ Yes | ❌ No |
| **What is sent** | Authorization code (short-lived, single-use) | Code + client secret |
| **What is returned** | Just a code | Access token + refresh token |

> 💡 **Bottom line:** the two-step process moves the sensitive token exchange off the browser onto a secure server-to-server channel. The authorization code is a temporary, low-risk "claim ticket" that only becomes useful together with the `client_secret` on the backend.

---

## 4. Where does each step happen? User vs browser vs server

Every step falls into one of 3 layers. Understanding this is key to OAuth's security model.

| Layer | Description |
|---|---|
| 👤 **User action** | The user does something manually (click, type, approve) |
| 🌐 **Browser / front-channel** | Happens automatically via browser URL redirects: visible, logged, risky |
| 🖥️ **Server / back-channel** | Direct HTTPS calls between servers: hidden from the browser, safe |

| Step | Layer | What happens |
|---|---|---|
| 1 | 🖥️ Server | Client registers with the Authorization Server (one-time setup, done by the developer) |
| 2 | 🖥️ Server | Authorization Server issues client ID & secret to the client |
| 3 | 👤 User | User clicks "Sign in with Gmail" on the client app (Insta) |
| 4 | 🌐 Browser | Client redirects the browser to the Authorization Server's login page (URL changes) |
| 5 | 👤 User | User types Gmail credentials and clicks "Allow" on the consent screen (in the browser) |
| 6 | 🌐 Browser | Auth server redirects the browser back to the client's `redirect_uri` with the code in the URL |
| 7 | 🖥️ Server | Client backend sends code + client secret to the Auth server (hidden) |
| 8 | 🖥️ Server | Auth server returns access token + refresh token to the client backend (hidden) |
| 9 | 🖥️ Server | Client backend calls the resource server API with the access token (hidden) |
| 10 | 🖥️ Server | Resource server asks the Auth server to validate the token (hidden) |
| 11 | 🖥️ Server | Auth server replies valid / invalid (hidden) |
| 12 | 🖥️ Server | Resource server returns the protected data to the client backend (hidden) |
| 13 | 🌐 Browser | Client sends the final response (logged in / error) to the user's browser |

**👤 Steps triggered by the user (manual actions)**

| Step | What the user does | Where |
|---|---|---|
| **3** | Clicks **"Sign in with Gmail"** | Client app (Insta) UI in the browser |
| **5** | Enters Gmail username/password → clicks **"Allow"** on the consent screen | Google's own login page in the browser |

> These are the **only 2 steps** where the user does something manually. Everything else is automatic.

**🌐 Steps in the browser (front-channel: visible, URL-based)**

| Step | What happens | Risk |
|---|---|---|
| **4** | Browser goes to `accounts.google.com/o/oauth2/auth?client_id=...&redirect_uri=...` | Low: no secrets here |
| **6** | Browser goes to `insta.com/callback?code=abc123` | Medium: code in URL (but short-lived & single-use) |
| **13** | Client shows "Login successful" or an error page | None |

> ⚠️ These steps are **visible in the URL bar, browser history and server logs**. That's why **the access token never goes here**.

**🖥️ Steps done server-to-server (back-channel: hidden, secure)**

| Step | What happens | Who talks to whom |
|---|---|---|
| **1** | App registration (one-time) | Developer registers the client on the Auth server's developer portal |
| **2** | Auth server issues `client_id` + `client_secret` | Auth server → client's backend |
| **7** | Client exchanges code for token | Client backend → Auth server token endpoint (HTTPS POST) |
| **8** | Auth server returns access + refresh token | Auth server → client backend |
| **9** | Client calls the resource server API | Client backend → Gmail resource server |
| **10** | Resource server validates the token | Gmail resource server → Auth server |
| **11** | Auth server confirms valid/invalid | Auth server → Gmail resource server |
| **12** | Resource server returns protected data | Gmail resource server → client backend |

> ✅ These steps are **invisible to the browser**: no URL changes, nothing in history. That's why tokens are safe here.
>
> 💡 **Key insight:** steps 7-12 never touch the browser at all. The browser only takes part in the redirect dance (steps 4 and 6), which carries the low-value code, never the real token.

---

## 5. OAuth2 vs OIDC

![svg](<svgs/03-oauth2-vs-oidc.svg>)

Before implementing user authentication with OAuth, let's understand the difference between OAuth and OIDC.

| S.No | Title | OAuth2 | OIDC |
|---|---|---|---|
| 1. | Full form | Open Authorization | OpenID Connect |
| 2. | Purpose | Used for **authorization**: grant secure third-party access to user-protected data, like a third-party app showing my Google Calendar data | **Authentication**: a layer built on top of OAuth2 that lets a third-party app verify the identity of the user via an authorization server |
| 3. | Token generated | Access token (opaque or JWT) used by the third-party app to call resource server APIs. Access tokens are often **opaque**, meaning only the authorization server can interpret and validate them | **ID_TOKEN (JWT) + access token**. The ID_TOKEN is a JWT meant for the third-party app, used to authenticate the user (it contains minimal user info needed for authentication). The access token can be used to call resource server APIs for more user data, if required |
| 4. | Scope | `read/write`: access to read or write resources. `profile`: basic profile info like name, picture. `email`: the user's email address, etc. | `openid` (**must**): the app is requesting an ID_TOKEN (to authenticate the user). The ID_TOKEN contains minimal info for authentication; for more, use `scope=openid profile` so the JWT also carries profile data |

- With **OIDC** we **don't need step 9** just to log in; the ID token already tells us who the user is. In plain **OAuth2**, step 9 is how you get the private data.
- OIDC **also** returns an access token (it's built on OAuth2), so we can still access the user's private data if needed.

---

## 6. Step 1: register the app with the authorization server

![svg](<svgs/04-step1-app-registration.svg>)

The **ThirdPartyApp** (in our case, our Spring Boot app) **registers itself** with the **AuthorizationServer** (like Auth0, GitLab, etc.), which **provides a Client ID and Client Secret**.

**GitLab registration** (User Settings → Applications → *Edit application*):

| Field | Value |
|---|---|
| Name | `My-SpringBoot-App` |
| Redirect URI | `http://localhost:8080/login/oauth2/code/gitlab` (one URI per line) |
| Scopes | only **`openid`** ✅: "Grants permission to authenticate with GitLab using OpenID Connect. Also gives read-only access to the user's profile and group memberships." |

Other scopes listed but **not** selected: `api`, `read_api`, `read_user`, `create_runner`, `manage_runner`, `k8s_proxy`, `read_repository`, `write_repository`, `read_registry`, `write_registry`, `read_virtual_registry`, `write_virtual_registry`, `read_observability`, `write_observability`, `ai_features`, `sudo`, `admin_mode`, `read_service_ping`, `profile` (read-only profile data via OIDC), `email` (read-only primary email via OIDC). Then **Save application**.

After saving, GitLab shows:

| Field | Value |
|---|---|
| Application | `My-SpringBoot-App` |
| Application ID | `e224307910b1fd7b087b36076cddd11488bd829da99ff9c2dea3cd7516b87e45` |
| Secret | `••••••••` (Renew secret). **"This is the only time the secret is accessible. Copy the secret and store it securely."** |
| Callback URL | `http://localhost:8080/login/oauth2/code/gitlab` |
| Confidential | Yes |
| Scopes | `openid` (Authenticate using OpenID Connect) |

**Auth0 registration** (Applications → *My SpringBoot App* → Settings):

| Field | Value |
|---|---|
| Name | `My SpringBoot App` |
| Domain | `dev-g4t3m70i6jqdcl6i.us.auth0.com` |
| Client ID | `pCDhGLi2bXTLLYb0PwPZGMVqFek6PiEx` |
| Client Secret | `••••••••` ("The Client Secret is not base64 encoded.") |
| Allowed Callback URLs | `http://localhost:8080/login/oauth2/code/auth0` |
| JSON Web Token (JWT) Signature Algorithm | **RS256**: "HS256: JWT will be signed with your client secret. RS256: JWT will be signed with your private signing key and they can be verified using your public signing key." |
| Trust Token Endpoint IP Header | off |
| OIDC Conformant | **on**: "Applications flagged as OIDC Conformant will strictly follow the OIDC specification." |

After registration we have the **client ID and secret** for each provider.

---

## 7. Configuration: pom.xml and application.properties

**pom.xml**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

**application.properties**

```properties
#OAuth configurations
##Gitlab
spring.security.oauth2.client.registration.gitlab.client-id=e224307910b1fd7b087b36076cddd11488bd829da99ff9c2dea3cd7516b87e45
spring.security.oauth2.client.registration.gitlab.client-secret=${GITLAB_CLIENT_SECRET}
spring.security.oauth2.client.registration.gitlab.scope=openid
spring.security.oauth2.client.registration.gitlab.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.gitlab.redirect-uri=http://localhost:8080/login/oauth2/code/gitlab
spring.security.oauth2.client.provider.gitlab.authorization-uri=https://gitlab.com/oauth/authorize
spring.security.oauth2.client.provider.gitlab.token-uri=https://gitlab.com/oauth/token
spring.security.oauth2.client.provider.gitlab.issuer-uri=https://gitlab.com
spring.security.oauth2.client.provider.gitlab.jwk-set-uri=https://gitlab.com/oauth/discovery/keys

##Auth0
spring.security.oauth2.client.registration.auth0.client-id=pCDhGLi2bXTLLYb0PwPZGMVqFek6PiEx
spring.security.oauth2.client.registration.auth0.client-secret=${AUTH0_CLIENT_SECRET}
spring.security.oauth2.client.registration.auth0.scope=openid, profile
spring.security.oauth2.client.registration.auth0.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.auth0.redirect-uri=http://localhost:8080/login/oauth2/code/auth0
spring.security.oauth2.client.provider.auth0.authorization-uri=https://dev-g4t3m70i6jqdcl6i.us.auth0.com/authorize
spring.security.oauth2.client.provider.auth0.token-uri=https://dev-g4t3m70i6jqdcl6i.us.auth0.com/oauth/token
spring.security.oauth2.client.provider.auth0.issuer-uri=https://dev-g4t3m70i6jqdcl6i.us.auth0.com/
spring.security.oauth2.client.provider.auth0.jwk-set-uri=https://dev-g4t3m70i6jqdcl6i.us.auth0.com/.well-known/jwks.json
```

> 🔐 **Secrets removed from these notes.** The original notes contained the real GitLab secret (`gloas-4d80…`) and Auth0 secret (`crSW…`). They are now read from environment variables (`${GITLAB_CLIENT_SECRET}`, `${AUTH0_CLIENT_SECRET}`). Because those values were committed to git earlier, **rotate both secrets** ("Renew secret" in GitLab, "Rotate" in Auth0). Client IDs are public, so they can stay.
>
> Tip: when `issuer-uri` is set, Spring can **discover** `authorization-uri`, `token-uri`, `jwk-set-uri` and `user-info-uri` from `<issuer>/.well-known/openid-configuration`, so those three lines are optional. For well-known providers (Google, GitHub, Facebook, Okta) Spring even ships the provider defaults via `CommonOAuth2Provider`, so only `client-id`/`client-secret` are needed.

---

## 8. Why all these URLs? Property by property

![svg](<svgs/05-properties-mapped-to-steps.svg>)

Every property maps to a specific **OAuth 2.0 flow step**. Spring Security reads them at startup and uses them automatically at runtime. There are **two groups**:

| Prefix | Group | What it configures |
|---|---|---|
| `spring.security.oauth2.client.registration.*` | **Registration** | Who your client (app) is: credentials & behaviour |
| `spring.security.oauth2.client.provider.*` | **Provider** | Where to find the Authorization Server's endpoints |

**📋 Registration properties (`client.registration.*`)**: tell Spring Security **about your app** and **how** it behaves in the flow.

| Property | Value | Used in step | What it does |
|---|---|---|---|
| `client-id` | `e224307...` | **4, 7** | Your app's public identity. Sent in the redirect (step 4) and again in the token exchange (step 7) so the Auth server knows which app is asking |
| `client-secret` | (secret) | **7 only** | Your app's private password. Sent **only** in the back-channel token exchange; never goes to the browser. This is why step 7 exists |
| `scope` | `openid` | **4** | Which permissions your app needs. `openid` = "I want an ID_Token (for authentication)". Sent as `?scope=openid` in the redirect URL |
| `authorization-grant-type` | `authorization_code` | **4** | Which OAuth flow to use: the secure two-step code → token exchange instead of returning the token in the URL |
| `redirect-uri` | `http://localhost:8080/login/oauth2/code/gitlab` | **4, 6** | The URL on **your server** where the Auth server sends the code after consent. Registered upfront (step 1), sent again in step 4; the Auth server verifies it matches |

**📋 Provider properties (`client.provider.*`)**: tell Spring Security **where the Auth server lives**.

| Property | Value | Used in step | What it does |
|---|---|---|---|
| `authorization-uri` | `https://gitlab.com/oauth/authorize` | **4** | Where Spring redirects the browser: GitLab's login + consent page, with `?client_id=...&scope=...&redirect_uri=...` |
| `token-uri` | `https://gitlab.com/oauth/token` | **7** | Where Spring POSTs (server-to-server) `code + client_id + client_secret` to get `access_token + id_token` |
| `issuer-uri` | `https://gitlab.com` | **Token validation** | Base URL of the Auth server. Used to auto-discover the OIDC configuration (`https://gitlab.com/.well-known/openid-configuration`) and to validate the `iss` claim inside the JWT |
| `jwk-set-uri` | `https://gitlab.com/oauth/discovery/keys` | **Token validation** | Where GitLab publishes its **public keys** (JSON Web Key Set). Spring fetches them to verify the **signature** of the ID token, i.e. that GitLab really signed it and nobody tampered with it |

**🗺️ Which step uses which property?**

| Step | Properties used |
|---|---|
| 1 | `client-id`, `redirect-uri` are pre-registered with the Auth server (setup) |
| 4 | `authorization-uri` (browser redirected here), `client-id`, `scope`, `redirect-uri` (query params), `authorization-grant-type` (Spring picks this flow internally) |
| 5 | user action, no properties |
| 6 | `redirect-uri` (Auth server sends the code to this URL) |
| 7 | `token-uri` (POST target), `client-id` + `client-secret` (POST body / Basic auth: the secret step!) |
| 8 | tokens received, no properties needed |
| Token validation | `issuer-uri` (validate the `iss` claim), `jwk-set-uri` (public keys to verify the JWT signature) |

> 💡 If any URL is wrong, the flow breaks at exactly that step:
> - wrong `authorization-uri` → step 4 redirect fails (404 or wrong page),
> - wrong `token-uri` → step 7 fails, no token received,
> - wrong `jwk-set-uri` → token signature verification fails, login fails,
> - wrong `redirect-uri` → the Auth server rejects the callback with a "redirect_uri mismatch" error.

---

## 9. SecurityConfig and controller: let's try it

**SecurityConfig.java**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated())
            .csrf(csrf -> csrf.disable())
            .oauth2Login(Customizer.withDefaults());

        return http.build();
    }
}
```

A basic controller, just for testing:

```java
@RestController
public class UserDetailsController {

    @GetMapping("/")
    public String defaultHomePageMethod(){
        return "hello, you are logged in";
    }

    @GetMapping("/users")
    public String getUsersDetails(){
        return "fetched the details of successfully";
    }
}
```

**Let's try.** Notice that **I have not created any user in our Spring Boot app**.

**1. Start the server** (startup logs):

```text
2025-04-13T20:00:23.955+05:30  INFO 28511 --- [           main] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000489: No JTA platform available (set 'hibernate.transaction.jta.platform' ...)
Hibernate:
    drop table if exists user_register cascade
Hibernate:
    create table user_register (
        id bigint generated by default as identity,
        password varchar(255) not null,
        role varchar(255),
        username varchar(255) not null unique,
        primary key (id)
    )
2025-04-13T20:00:23.963+05:30  INFO 28511 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2025-04-13T20:00:25.216+05:30  WARN 28511 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore ...
2025-04-13T20:00:25.264+05:30  INFO 28511 --- [           main] r$InitializeUserDetailsManagerConfigurer : Global AuthenticationManager configured with UserDetailsService ...
2025-04-13T20:00:25.515+05:30  INFO 28511 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2025-04-13T20:00:25.520+05:30  INFO 28511 --- [           main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 2.87 seconds (process ...)
2025-04-13T20:00:26.563+05:30  INFO 28511 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2025-04-13T20:00:26.563+05:30  INFO 28511 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2025-04-13T20:00:26.564+05:30  INFO 28511 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
```

(The `user_register` table and the UserDetailsService line are leftovers from the previous JWT project in the same codebase; OAuth login doesn't use them.)

**2. Open `localhost:8080`**: it takes us to `/login`:

```text
localhost:8080/login
Login with OAuth 2.0
  https://dev-g4t3m70i6jqdcl6i.us.auth0.com/
  https://gitlab.com
```

These are the **two authorization servers we added in application.properties**.

**3. Click the Auth0 link**: it redirects to the Auth0 login page:

```text
Welcome
Log in to dev-g4t3m70i6jqdcl6i to continue to My SpringBoot App.
[ Email address* ]
[ Password*      ]
Forgot password?
[ Continue ]
```

**4. After signing in at Auth0 and giving consent**, I'm logged in. `localhost:8080` shows:

```text
hello, you are logged in
```

**5. Now any other API works without signing in again.** `localhost:8080/users` shows:

```text
fetched the details of successfully
```

**What? With just pom.xml, application.properties and SecurityConfig.java, the complete OAuth2 flow runs?** Yes. The Spring Boot Security framework provides the complete OAuth2/OIDC client functionality; we don't have to code anything.

---

## 10. The twist: Postman gets the login page

When I call the `/users` API from **Postman** (not the browser), it takes me back to the login page. Why?

```text
GET localhost:8080/users        (no Authorization, Headers (7))

Response Body → Preview:
Login with OAuth 2.0
  https://dev-g4t3m70i6jqdcl6i.us.auth0.com/
  https://gitlab.com
```

Because Spring Boot assumes OAuth2 login is done **in a browser**, so by default it **creates a session**. Is OAuth stateful? **By default, Spring makes `oauth2Login()` stateful**; to call APIs from Postman or other clients we need a stateless approach (sections 13-15).

---

## 11. Internal flow, part 1: /login and /oauth2/authorization/{registration_id}

![svg](<svgs/06-spring-oauth2-login-end-to-end.svg>)

### 11.1 GET /login → DefaultLoginPageGeneratingFilter

When `/login` is invoked, **`DefaultLoginPageGeneratingFilter`**'s `generateLoginPageHtml()` builds the login page HTML with the list of registered authorization servers. That list was **filled at application startup from application.properties**.

Security filter chain flow for `/login`: Request `/login` → Tomcat → (1) Filters chain → (2) Security Filter Chain → **DefaultLoginPageGeneratingFilter** (returns the list of authorization servers supported) → (3) back → (4) Response. The request never reaches the DispatcherServlet.

```java
// DefaultLoginPageGeneratingFilter.generateLoginPageHtml()
if (this.oauth2LoginEnabled) {
    sb.append("<h2 class=\"form-signin-heading\">Login with OAuth 2.0</h2>");
    sb.append(createError(loginError, errorMsg));
    sb.append(createLogoutSuccess(logoutSuccess));
    sb.append("<table class=\"table table-striped\">\n");
    for (Map.Entry<String, String> clientAuthenticationUrlToClientName : this.oauth2AuthenticationUrlToClientName
            .entrySet()) {
        sb.append(" <tr><td>");
        String url = clientAuthenticationUrlToClientName.getKey();
        sb.append("<a href=\"").append(contextPath).append(url).append("\">");
        String clientName = HtmlUtils.htmlEscape(clientAuthenticationUrlToClientName.getValue());
        sb.append(clientName);
        sb.append("</a>");
        sb.append("</td></tr>\n");
    }
    sb.append("</table>\n");
}
```

Sequence: User → `localhost:8080/login` → ThirdPartyApp (our Spring Boot app) → **shows the list of authorization servers supported** ("Login with OAuth 2.0", the auth0 and gitlab links).

![svg](<svgs/07-login-page-and-registration-id.svg>)

### 11.2 Click a provider → /oauth2/authorization/{registration_id}

When the user clicks one of the links, **`/oauth2/authorization/{registration_id}`** is invoked. The `registration_id` is either **`auth0`** or **`gitlab`**: the name we used in application.properties (`spring.security.oauth2.client.registration.`**`gitlab`**`.client-id=…`, `…registration.`**`auth0`**`.client-id=…`). **These names are the registration_ids.**

Security filter chain flow for `/oauth2/authorization/{registration_id}`: Request → Tomcat → (1) Filters chain → (2) Security Filter Chain → **OAuth2AuthorizationRequestRedirectFilter** → (3) **redirects the user to the authorize URI of the Authorization Server, passing the client ID** → user authorizes the app → the Authorization Server calls the redirect URI and returns the authorization code → (4) back through the chain → (5) response.

```java
// OAuth2AuthorizationRequestRedirectFilter
@Override
protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
        throws ServletException, IOException {
    try {
        OAuth2AuthorizationRequest authorizationRequest = this.authorizationRequestResolver.resolve(request);
        if (authorizationRequest != null) {
            this.sendRedirectForAuthorization(request, response, authorizationRequest);
            return;
        }
    }
    // ...
}
```

**Debugger values of `authorizationRequest` (GitLab):**

```text
authorizationRequest = {OAuth2AuthorizationRequest@14004}
  additionalParameters   = {Collections$UnmodifiableMap@14012}
  authorizationUri       = "https://gitlab.com/oauth/authorize"
  authorizationGrantType = {AuthorizationGrantType@12119}         (authorization_code)
  responseType           = {OAuth2AuthorizationResponseType@14007} (code)
  clientId               = "e224307910b1fd7b087b36076cddd11488bd829da99ff9c2dea3cd7516b87e45"
  redirectUri            = "http://localhost:8080/login/oauth2/code/gitlab"
  scopes                 = {Collections$UnmodifiableSet@14010} size = 1   (openid)
  state                  = "g78hs5E5KUkfW5sDJSs3Vg5KEW4qT9aEOiqL3w8RxwM="
  authorizationRequestUri = "https://gitlab.com/oauth/authorize?response_type=code&client_id=e224307910b1fd7b087b36076cd6…"
  attributes             = {Collections$UnmodifiableMap@14014} size = 2
    "registration_id" -> "gitlab"
```

**The full redirect URL (decoded):**

```text
https://gitlab.com/oauth/authorize
  ?response_type=code
  &client_id=e224307910b1fd7b087b36076cddd11488bd829da99ff9c2dea3cd7516b87e45
  &scope=openid
  &state=g78hs5E5KUkfW5sDJSs3Vg5KEW4qT9aEOiqL3w8RxwM=
  &redirect_uri=http://localhost:8080/login/oauth2/code/gitlab
  &nonce=y7Bfhui5GUs3LUjfKq5BSRs_-GGHU5SXa6TDlAi3sa8
```

- `state` protects against CSRF on the callback: Spring saves it (in the session, via `HttpSessionOAuth2AuthorizationRequestRepository`) and checks it when the code comes back.
- `nonce` (OIDC) ends up inside the ID token, which prevents replay of an old ID token.

`OAuth2AuthorizationRequestRedirectFilter` **invokes the authorization-uri of the specific registration_id** (`https://dev-g4t3m70i6jqdcl6i.us.auth0.com/authorize` **or** `https://gitlab.com/oauth/authorize`) and redirects to that provider's own login/consent page:
- Auth0: "Welcome. Log in to dev-g4t3m70i6jqdcl6i to continue to My SpringBoot App." (Email address, Password, Continue)
- GitLab: "GitLab.com" (Username or primary email, Password, Remember me, Forgot your password?, Sign in)

---

## 12. Internal flow, part 2: the callback, the token call and the session

### 12.1 The redirect back with the code

Once the user signs in and consents, **the Authorization Server invokes our redirect API** (`http://localhost:8080/login/oauth2/code/gitlab` **or** `…/code/auth0`) **with the authorization code in the request**:

```text
authorizationResponse = {OAuth2AuthorizationResponse@17855}
  redirectUri = "http://localhost:8080/login/oauth2/code/gitlab"
  state       = "g78hs5E5KUkfW5sDJSs3Vg5KEW4qT9aEOiqL3w8RxwM="     ← same state we sent
  code        = "7353f4ccf6c510ef0439428a3eccb579143c2e6b1a6bdf063c680662efa4d781"
  error       = null
```

### 12.2 OAuth2LoginAuthenticationFilter → OidcAuthorizationCodeAuthenticationProvider

![svg](<svgs/08-oauth2-login-internal-flow.svg>)

**`OAuth2LoginAuthenticationFilter.attemptAuthentication()`** creates an **`OAuth2LoginAuthenticationToken`** (an Authentication object) and calls the AuthenticationManager. Since our scope is **"openid"** and the Authentication object is an `OAuth2LoginAuthenticationToken`, **`OidcAuthorizationCodeAuthenticationProvider`** handles the request.

```java
// OAuth2LoginAuthenticationFilter
@Override
public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response)
        throws AuthenticationException {
    // ... (params, registrationId, authorizationRequest, clientRegistration resolved above)
    OAuth2AuthorizationResponse authorizationResponse = OAuth2AuthorizationResponseUtils.convert(params,
            redirectUri);
    Object authenticationDetails = this.authenticationDetailsSource.buildDetails(request);
    OAuth2LoginAuthenticationToken authenticationRequest = new OAuth2LoginAuthenticationToken(clientRegistration,
            new OAuth2AuthorizationExchange(authorizationRequest, authorizationResponse));   // creates an Authentication object
    authenticationRequest.setDetails(authenticationDetails);
    OAuth2LoginAuthenticationToken authenticationResult = (OAuth2LoginAuthenticationToken) this
            .getAuthenticationManager()
            .authenticate(authenticationRequest);   // calls the AuthenticationManager → OidcAuthorizationCodeAuthenticationProvider
    OAuth2AuthenticationToken oauth2Authentication = this.authenticationResultConverter
            .convert(authenticationResult);
    Assert.notNull(oauth2Authentication, "authentication result cannot be null");
    oauth2Authentication.setDetails(authenticationDetails);
    OAuth2AuthorizedClient authorizedClient = new OAuth2AuthorizedClient(
            authenticationResult.getClientRegistration(), oauth2Authentication.getName(),
            authenticationResult.getAccessToken(), authenticationResult.getRefreshToken());

    this.authorizedClientRepository.saveAuthorizedClient(authorizedClient, oauth2Authentication, request, response);
    return oauth2Authentication;
}
```

**`OidcAuthorizationCodeAuthenticationProvider.authenticate()`** invokes the **token URI** of the Authorization Server. From the response it takes the access token and ID token, and returns them to `OAuth2LoginAuthenticationFilter`:

```java
// OidcAuthorizationCodeAuthenticationProvider
@Override
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    OAuth2LoginAuthenticationToken authorizationCodeAuthentication = (OAuth2LoginAuthenticationToken) authentication;
    // Section 3.1.2.1 Authentication Request -
    // https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest
    // scope
    // REQUIRED. OpenID Connect requests MUST contain the "openid" scope value.
    if (!authorizationCodeAuthentication.getAuthorizationExchange()
            .getAuthorizationRequest()
            .getScopes()
            .contains(OidcScopes.OPENID)) {
        // This is NOT an OpenID Connect Authentication Request so return null
        // and let OAuth2LoginAuthenticationProvider handle it instead
        return null;
    }
    OAuth2AuthorizationRequest authorizationRequest = authorizationCodeAuthentication.getAuthorizationExchange()
            .getAuthorizationRequest();
    OAuth2AuthorizationResponse authorizationResponse = authorizationCodeAuthentication.getAuthorizationExchange()
            .getAuthorizationResponse();
    if (authorizationResponse.statusError()) {
        throw new OAuth2AuthenticationException(authorizationResponse.getError(),
                authorizationResponse.getError().toString());
    }
    if (!authorizationResponse.getState().equals(authorizationRequest.getState())) {
        OAuth2Error oauth2Error = new OAuth2Error(INVALID_STATE_PARAMETER_ERROR_CODE);
        throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
    }
    OAuth2AccessTokenResponse accessTokenResponse = getResponse(authorizationCodeAuthentication);  // invokes the token URI
    ClientRegistration clientRegistration = authorizationCodeAuthentication.getClientRegistration();
    Map<String, Object> additionalParameters = accessTokenResponse.getAdditionalParameters();
    if (!additionalParameters.containsKey(OidcParameterNames.ID_TOKEN)) {
        OAuth2Error invalidIdTokenError = new OAuth2Error(INVALID_ID_TOKEN_ERROR_CODE,
                "Missing (required) ID Token in Token Response for Client Registration: "
                        + clientRegistration.getRegistrationId(),
                null);
        throw new OAuth2AuthenticationException(invalidIdTokenError, invalidIdTokenError.toString());
    }
    OidcIdToken idToken = createOidcToken(clientRegistration, accessTokenResponse);  // fetches + validates the ID token
    // ... loads OidcUser (optionally from the UserInfo endpoint), builds the authenticated token
}
```

Note the two providers: with `openid` in the scope → `OidcAuthorizationCodeAuthenticationProvider` (returns an `OidcUser`). Without it, this provider returns `null` and **`OAuth2LoginAuthenticationProvider`** handles plain OAuth2 login (calls the UserInfo endpoint, returns an `OAuth2User`). `createOidcToken` verifies the ID token signature with the provider's JWKS keys and validates `iss`, `aud`, `exp`, `iat` and `nonce`.

### 12.3 What came back from the token URI

The token call goes to `https://dev-g4t3m70i6jqdcl6i.us.auth0.com/oauth/token` or `https://gitlab.com/oauth/token`, which **returns the access token and the ID_TOKEN**:

![svg](<svgs/11-opaque-access-token-vs-id-token.svg>)

```text
accessTokenResponse = {OAuth2AccessTokenResponse@13583}
  accessToken = {OAuth2AccessToken@17345}
    tokenType  = {OAuth2AccessToken$TokenType@17355}  (Bearer)
    scopes     = size = 1
    tokenValue = "ce88c80dfba062836d55d7dd029d4452ea009af418cee3d3593de4581d988b0d"
    issuedAt   = "2025-04-14T10:06:18.180819Z"
    expiresAt  = "2025-04-14T12:06:18.180819Z"
  refreshToken = {OAuth2RefreshToken@17346}
  additionalParameters = size = 2
    "created_at" -> 1744625177
    "id_token"   -> "eyJ0eXAiOiJKV1QiLCJraWQiOiJrZXdpUXE5amlDODRDdlNzSlJQQi1ONkE4V0ZMU1YyME1iLXk3SWxXRFNRIiwiYWxnIjoiUlMyNTYifQ.eyJpc3MiOiJodHRwc…"
```

**Notice: the access token is not a JWT** (a JWT has 3 parts separated by `.`), so it must be an **opaque token**: only GitLab can interpret it. The **ID token is a JWT**, and its payload holds all the data needed for authentication:

```text
idToken = {OidcIdToken@17606}
  claims = size = 14
    "sub"                -> "1305204"
    "groups_direct"      -> []  (size = 0)
    "profile"            -> "https://gitlab.com/shrayansh8"
    "iss"                -> "https://gitlab.com"
    "preferred_username" -> "shrayansh8"
    "nonce"              -> "kYJMoavcRYoJFulQf_SuuDViC0yrtt0oxYPkqF1GJ-I"
    "picture"            -> "https://secure.gravatar.com/avatar/ff704974a3a9ad29f48a8e781109055ec607f8b9739aca3519bc310efe128727?s=80&d=identicon"
    "aud"                -> [ size = 1 ]  (our client_id)
    "auth_time"          -> "2025-04-13T14:40:38Z"
    "name"               -> "shrayansh jain"
    "nickname"           -> "shrayansh8"
    "sub_legacy"         -> "0616f3fd985fecae5fda9b57b8cc8959ea58967e45a36dc885be6a2a4ed28cc2"
    "exp"                -> "2025-04-14T10:08:18Z"
    "iat"                -> "2025-04-14T10:06:18Z"
```

Decoded ID token header: `{"typ":"JWT","kid":"kewiQq9jiC84CvSsJRPB-N6A8WFLSV20Mb-y7IlWDSQ","alg":"RS256"}`. It is signed with GitLab's **private** key and verified with the public key whose `kid` matches in the JWKS. Also notice `exp − iat` = **2 minutes**, while the access token lives **2 hours**.

### 12.4 Tokens stored, session created, home page served

**Now `OAuth2LoginAuthenticationFilter` stores these tokens and creates an HttpSession.** The login-success home page is then called **with the session id in a cookie**:

```text
Request URL:     http://localhost:8080/
Request Method:  GET
Status Code:     200 OK
Remote Address:  [::1]:8080
Referrer Policy: strict-origin-when-cross-origin

Response Headers
  Cache-Control:          no-cache, no-store, max-age=0, must-revalidate
  Connection:             keep-alive
  Content-Length:         40
  Content-Type:           text/html;charset=UTF-8
  Date:                   Mon, 14 Apr 2025 10:17:43 GMT
  Expires:                0
  Keep-Alive:             timeout=60
  Pragma:                 no-cache
  X-Content-Type-Options: nosniff
  X-Frame-Options:        DENY
  X-Xss-Protection:       0

Request Headers
  Accept:          text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
  Accept-Encoding: gzip, deflate, br, zstd
  Accept-Language: en-GB,en-US;q=0.9,en;q=0.8
  Connection:      keep-alive
  Cookie:          SESSION=ZWU2YjNhNGEtNWExOC00NDE5LTk5ZTUtOTZhOTk0ZjA2ZmNi
```

(The cookie is named `SESSION` rather than `JSESSIONID` because Spring Session JDBC from the form-login project is on the classpath; see Part 3.)

### 12.5 The complete internal flow (steps 1-10)

| # | Step |
|---|---|
| 1 | Once the user authorizes the third-party app, the Authorization Server calls the **redirect URI** and returns the **authorization code** |
| 2 | `OAuth2LoginAuthenticationFilter` **creates an `OAuth2LoginAuthenticationToken`** object |
| 3 | It **passes the "Authentication" request** to the `AuthenticationManager` («interface») |
| 4 | The manager **delegates authentication** to an `AuthenticationProvider` («interface») → `OidcAuthorizationCodeAuthenticationProvider` |
| 5 | The provider **invokes the token URI** of the Authorization Server to fetch the access and ID token, passing the **client ID, secret and authorization code** |
| 6 | The Authorization Server **returns the access token, refresh token and ID_TOKEN** |
| 7 | The provider **returns** a fully "Authentication" response containing all the tokens and user details |
| 8 | The manager **returns** that fully "Authentication" response to the filter |
| 9 | The filter **stores the user details like tokens and other profile info** in **`InMemoryOAuth2AuthorizedClientService`** (key is registration_id + unique user name) |
| 10 | It **creates an HttpSession and stores the Authentication in `SecurityContextHolder`** (the SecurityContext object holds the Authentication object) |

---

## 13. Subsequent requests: why OAuth login is stateful

![svg](<svgs/09-subsequent-request-session-vs-postman.svg>)

A subsequent request to `/users` goes through the Security Filter Chain:

| # | Step |
|---|---|
| 1 | `SecurityContextHolderFilter` **passes the request** to `HttpSessionSecurityContextRepository` |
| 2 | The repository **tries to fetch the HttpSession based on JSESSIONID** (here: `SESSION`) |
| 3 | **HttpSession found**: get the SecurityContext from it |
| 4 | **Returns the SecurityContext** from the HttpSession |
| 5 | **Stores the SecurityContext in `SecurityContextHolder`**, so the Authentication object is available for the complete lifecycle of the request |

That's why the request from **Postman** asked for login again: **no session id was sent in a cookie**.

Also, while the session is valid, Spring **doesn't re-validate the token on each request**. So the ID token may expire (here after 2 minutes) or be revoked while the session is still active. **This makes OAuth login stateful.**

**How do we fix it?** Make it **STATELESS**: return the ID_TOKEN in the response. The client passes the token with each request, and we validate it every time.

---

## 14. Making it stateless: return the ID token and validate it

![svg](<svgs/10-stateless-id-token-flow.svg>)

The `/oauth2/authorization/{registration_id}` part is unchanged: `OAuth2AuthorizationRequestRedirectFilter` redirects the user to the provider, and the provider calls the redirect URI with the code. The full internal flow is also the same (steps 1-10 in section 12.5), **but now the ID_TOKEN is written to the response body** ("Set ID_TOKEN in response body") instead of relying on the session.

### 14.1 Custom success handler

`OAuth2LoginAuthenticationFilter`'s parent class (`AbstractAuthenticationProcessingFilter`) calls an `AuthenticationSuccessHandler` (`onAuthenticationSuccess()`) at the end, which by default redirects to the saved request. I replaced it with my own handler that writes the ID_TOKEN into the response body:

```java
@Component
public class CustomOAuth2SuccessHandler implements AuthenticationSuccessHandler {

    private final OAuth2AuthorizedClientService clientService;

    @Autowired
    public CustomOAuth2SuccessHandler(OAuth2AuthorizedClientService clientService) {
        this.clientService = clientService;
    }

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
            Authentication authentication) throws IOException {

        OAuth2AuthenticationToken authToken = (OAuth2AuthenticationToken) authentication;
        OAuth2AuthorizedClient client = clientService.loadAuthorizedClient(
                authToken.getAuthorizedClientRegistrationId(), authToken.getName());

        if (client != null) {
            String idToken = null;
            if (authToken.getPrincipal() instanceof OidcUser) {
                OidcUser oidcUser = (OidcUser) authToken.getPrincipal();
                idToken = oidcUser.getIdToken().getTokenValue();
            }

            // Send the ID token in the response (JSON)
            response.setContentType("application/json");
            response.getWriter().write("{ \"id_token\": \"" + idToken + "\" }");
            response.getWriter().flush();
        } else {
            response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Authorization failed");
        }
    }
}
```

### 14.2 SecurityConfig: stateless + success handler

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http,
            CustomOAuth2SuccessHandler successHandler) throws Exception {

        http.authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated())
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())
            .oauth2Login(oauth -> oauth
                .successHandler(successHandler));

        return http.build();
    }
}
```

**Start the application:**

```text
Hibernate:
    drop table if exists user_register cascade
Hibernate:
    create table user_register ( id bigint generated by default as identity, password varchar(255) not null,
        role varchar(255), username varchar(255) not null unique, primary key (id) )
2025-04-14T18:40:51.827+05:30  INFO 31908 --- [           main] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2025-04-14T18:40:53.200+05:30  WARN 31908 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may ...
2025-04-14T18:40:53.242+05:30  INFO 31908 --- [           main] r$InitializeUserDetailsManagerConfigurer : Global AuthenticationManager configured with UserDetailsService bean with name ...
2025-04-14T18:40:53.487+05:30  INFO 31908 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2025-04-14T18:40:53.492+05:30  INFO 31908 --- [           main] c.c.l.SpringbootApplication              : Started SpringbootApplication in 2.985 seconds (process running for 3.125)
2025-04-14T18:40:57.746+05:30  INFO 31908 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2025-04-14T18:40:57.746+05:30  INFO 31908 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2025-04-14T18:40:57.747+05:30  INFO 31908 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
```

**After authorizing at the authorization server**, the browser lands on the callback URL and shows the JSON:

```text
localhost:8080/login/oauth2/code/gitlab?code=4f81edfc5aa3fb24fe48f5abddb6093723553710ed2d2d994e7edff62a2b5d6&state=N6wdRrcHB-OIWWFqp5Nr7UyTxNonY7O1YIBXBG4Tihw…

{ "id_token": "eyJ0eXAiOiJKV1QiLCJraWQiOiJrZXdpUXE5amlDODRDdlNzSlJQQi1ONkE4V0ZMU1YyME1iLXk3SWxXRFNRIiwiYWxnIjoiUlMyNTYifQ.eyJpc3MiOiJodHRwczovL2dpdGxhYi5jb20iLCJzdWIiOiIxMzA1MjA0IiwiYXVkIjoiZTIyNDMwNzkx…" }
```

### 14.3 Validate the token on every request

Only one task is left: the client passes this token with every request (Postman → Authorization → **Bearer Token**), and we have to verify it.

A new filter validates the token:

```java
public class OAuthValidationFilter extends OncePerRequestFilter {

    private final OAuthTokenValidatorUtil tokenValidatorUtil;

    @Autowired
    public OAuthValidationFilter(OAuthTokenValidatorUtil tokenValidatorUtil) {
        this.tokenValidatorUtil = tokenValidatorUtil;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        String token = extractJwtFromRequest(request);
        if (token != null) {

            String username = tokenValidatorUtil.isTokenValid(token);
            if (StringUtil.isNullOrEmpty(username)) {
                response.sendError(HttpServletResponse.SC_UNAUTHORIZED, "Invalid or expired token");
                return;
            }

            Authentication auth = new UsernamePasswordAuthenticationToken(username, null, List.of());
            SecurityContextHolder.getContext().setAuthentication(auth);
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

A utility class, just to validate the token:

```java
@Component
public class OAuthTokenValidatorUtil {

    public String isTokenValid(String accessToken) {

        String issu = getIssuerIdFromToken(accessToken);
        JwtDecoder decoder = JwtDecoders.fromIssuerLocation(issu);
        Jwt jwt = decoder.decode(accessToken);
        if (jwt != null) {
            return (String) jwt.getClaims().get("sub");
        }
        return null;
    }

    public static String getIssuerIdFromToken(String jwtToken) {
        try {
            String[] parts = jwtToken.split("\\.");
            if (parts.length < 2) {
                throw new IllegalArgumentException("Invalid JWT token.");
            }

            String payloadJson = new String(Base64.getUrlDecoder().decode(parts[1]));
            ObjectMapper mapper = new ObjectMapper();
            Map<String, Object> payloadMap = mapper.readValue(payloadJson, Map.class);
            String iss = (String) payloadMap.get("iss");
            return iss;
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }
}
```

- `JwtDecoders.fromIssuerLocation(iss)` fetches `<iss>/.well-known/openid-configuration`, finds the `jwks_uri`, and builds a decoder that **verifies the RS256 signature** with GitLab's public keys and checks `exp`/`iss`.
- `decoder.decode(token)` returns the claims; `sub` (`1305204`) becomes the principal.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Autowired
    private OAuthTokenValidatorUtil tokenValidatorUtil;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http,
            CustomOAuth2SuccessHandler successHandler) throws Exception {

        http.authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated())
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())
            .oauth2Login(oauth -> oauth
                .successHandler(successHandler))
            .addFilterBefore(new OAuthValidationFilter(tokenValidatorUtil),
                UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }
}
```

**Now passing the Bearer token with the request to `/users` succeeds, without any session:**

```text
GET localhost:8080/users
Authorization → Bearer Token:
eyJ0eXAiOiJKV1QiLCJraWQiOiJrZXdpUXE5amlDODRDdlNzSlJQQi1ONkE4V0ZMU1YyME1iLXk3SWxXRFNRIiwiYWxnIjoiUlMyNTYifQ
.eyJpc3MiOiJodHRwczovL2dpdGxhYi5jb20iLCJzdWIiOiIxMzA1MjA0IiwiYXVkIjoiZTIyNDMwNzkxMGIxZmQ3YjA4N2IzNjA3NmNkZGQxMTQ4OGJkODI5ZGE5OWZmOWMyZGVhM2NkNzUxNmI4N2U0NSIsImV4cCI6MTc0NDYzNzg4NywiaWF0IjoxNzQ0NjM3NzY3LCJub25jZSI6IjdRalQ3OXdiQkNCMGZyR2k0bTZ2bGprZlFsYk1UekFpOHUzS29fXzU4cTQiLCJhdXRoX3RpbWUiOjE3NDQ1NTUyMzgsInN1Yl9sZWdhY3kiOiIwNjE2ZjNmZDk4NWZlY2FlNWZkYTliNTdiOGNjODk1OWVhNTg5NjdlNDVhMzZkYzg4NWJlNmEyYTRlZDI4Y2MyIi…
.<signature>

Response: 200 OK
fetched the details of successfully
```

Decoded payload of that token:

```json
{
  "iss": "https://gitlab.com",
  "sub": "1305204",
  "aud": "e224307910b1fd7b087b36076cddd11488bd829da99ff9c2dea3cd7516b87e45",
  "exp": 1744637887,
  "iat": 1744637767,
  "nonce": "7QjT79wbBCB0frGi4m6vljkfQlbMTzAi8u3Ko__58q4",
  "auth_time": 1744555238,
  "sub_legacy": "0616f3fd985fecae5fda9b57b8cc8959ea58967e45a36dc885be6a2a4ed28cc2"
}
```

`exp − iat = 120` seconds: **this token only works for 2 minutes**. After that the filter returns `401 Invalid or expired token`, and the user has to log in again (ID tokens aren't refreshed with the refresh token in this setup).

---

## 15. Review: problems in the stateless code and the better way

![svg](<svgs/12-custom-filter-vs-resource-server.svg>)

The course code shows **how** validation works. Before using it for real, know its problems:

| Problem | Why it matters | Fix |
|---|---|---|
| **The issuer comes from the unverified token itself.** `getIssuerIdFromToken` reads `iss` before any check, then trusts whatever issuer it finds | An attacker can run their own OIDC server, put `"iss":"https://attacker.example"` in a token signed with their own key, and the decoder happily fetches *their* keys and accepts it | **Pin the trusted issuer(s)** in config, e.g. `JwtDecoders.fromIssuerLocation("https://gitlab.com")` created **once**, or a map of allowed issuers |
| A new `JwtDecoder` on **every request** | Each call does HTTP discovery + JWKS download: slow, and can get rate-limited | Build the decoder once (it caches keys) |
| No **audience** check | An ID token issued by GitLab for *any other app* would be accepted | Add a validator: `aud` must contain our client_id |
| `decode()` throws `JwtException` on bad/expired tokens | The exception isn't caught, so the client gets a 500 or an odd error instead of 401 | Catch `JwtException` → 401 |
| `List.of()` authorities | `hasRole(...)` can never pass | Map claims/groups to authorities |
| ID token used as an API credential | ID tokens are meant for the **client** to learn who logged in, not for calling APIs. GitLab's expire in 120 s | Use **access tokens** for APIs (JWT access tokens from Auth0/Keycloak with an `audience`), or keep a session (BFF) |
| Token in the redirect page's JSON body | A browser page shows the raw token; SPAs then store it in JS-readable storage | BFF pattern, or the SPA uses Authorization Code + PKCE itself |
| `StringUtil.isNullOrEmpty` | Not a JDK/Spring class (Netty's `io.netty.util.internal.StringUtil`) | `!StringUtils.hasText(username)` from Spring |

**The Spring way: make the API a resource server.** Spring Security already ships everything the custom filter does, done safely:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

```properties
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://dev-g4t3m70i6jqdcl6i.us.auth0.com/
spring.security.oauth2.resourceserver.jwt.audiences=https://my-api.example.com
```

```java
@Bean
public SecurityFilterChain api(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests(auth -> auth
            .requestMatchers("/users").hasAuthority("SCOPE_read:users")
            .anyRequest().authenticated())
        .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));   // BearerTokenAuthenticationFilter + JwtAuthenticationProvider
    return http.build();
}
```

- The issuer is **fixed in config**; keys are fetched once from the JWKS and cached (and refreshed when a new `kid` appears).
- Signature, `exp`, `nbf`, `iss` (and `aud` with `audiences`) are validated.
- Failures return **401 with a `WWW-Authenticate: Bearer error="invalid_token"`** header.
- Scopes become authorities (`SCOPE_read:users`); use a `JwtAuthenticationConverter` to map roles/groups.
- For **opaque** access tokens (like GitLab's), use `.opaqueToken(...)` with the provider's introspection endpoint.

**Which architecture?**

| Client | Recommended |
|---|---|
| Server-rendered web app | `oauth2Login()` with a session (what section 9 does), CSRF on |
| SPA (React/Angular) | **BFF**: a Spring backend does `oauth2Login()` + session cookie and proxies API calls (Spring Cloud Gateway `TokenRelay`). Or the SPA does Authorization Code + **PKCE** and sends **access tokens** to a resource server |
| Mobile app | Authorization Code + PKCE in the system browser (AppAuth), access tokens to a resource server |
| Service-to-service | **Client Credentials** grant, resource server on the receiving side |

---

## 16. Key points

- **OAuth2 = authorization** (delegated access to data, access token). **OIDC = authentication** on top of OAuth2 (adds the `openid` scope and the **ID token**, a JWT about the user).
- Authorization Code Grant: the **code** travels through the browser (front-channel), the **tokens** come back server-to-server with the **client secret** (back-channel). `state` blocks CSRF on the callback, `nonce` blocks ID token replay, and **PKCE** protects public clients.
- In Spring Boot: add `spring-boot-starter-oauth2-client`, register each provider under `spring.security.oauth2.client.registration.<registration_id>`, and call `http.oauth2Login()`. No user table is needed.
- The filters involved:
  - `DefaultLoginPageGeneratingFilter` shows `/login` with the providers.
  - `OAuth2AuthorizationRequestRedirectFilter` handles `/oauth2/authorization/{id}` and redirects to the provider.
  - `OAuth2LoginAuthenticationFilter` handles `/login/oauth2/code/{id}`, calls the token URI through `OidcAuthorizationCodeAuthenticationProvider` (or `OAuth2LoginAuthenticationProvider` without `openid`), stores the `OAuth2AuthorizedClient`, and creates the session.
- By default `oauth2Login()` is **stateful** (session cookie), so non-browser clients without the cookie get the login page.
- To serve API clients statelessly, validate Bearer tokens on each request. In production use **`oauth2ResourceServer().jwt()`** with a **pinned issuer** and an **audience**, and use access tokens rather than ID tokens.
- Never commit client secrets; load them from environment variables or a vault.

---

## 17. Interview questions

**Q1. What's the difference between OAuth2 and OpenID Connect?**
OAuth2 is a delegation (authorization) framework: it gives a client an access token to call APIs on the user's behalf. It says nothing standard about **who** the user is. OIDC adds authentication on top: the `openid` scope, a signed **ID token** (JWT with `sub`, `iss`, `aud`, `exp`, `nonce`…), the UserInfo endpoint, and discovery (`.well-known/openid-configuration`).

**Q2. Why does the Authorization Code flow return a code first instead of the token?**
The redirect back to the client goes through the browser (URL, history, Referer, extensions). A code is short-lived, single-use, and useless without the client secret (or PKCE verifier), so leaking it is low-risk. The real tokens are fetched over a direct back-channel HTTPS call that also authenticates the client.

**Q3. What are `state`, `nonce` and PKCE for?**
- `state`: a random value sent in the authorize request and checked on the callback. It stops CSRF/login-injection on the redirect URI.
- `nonce`: a random value that the provider puts inside the ID token. It stops replay of an old ID token.
- PKCE: the client sends `code_challenge = SHA256(code_verifier)` in the authorize request and the `code_verifier` in the token request, so a stolen code can't be redeemed. It's required for public clients (SPA/mobile) and recommended for all.

**Q4. Which grant type would you use for a SPA, a mobile app, a backend batch job?**
SPA: Authorization Code + PKCE (or a BFF). Mobile: Authorization Code + PKCE through the system browser. Batch / service-to-service: Client Credentials. Implicit and Resource Owner Password grants are deprecated (OAuth 2.1 removes them).

**Q5. Opaque vs JWT access tokens: how does a resource server validate each?**
A JWT is self-contained: verify the signature with the issuer's public keys (JWKS), then check `exp`, `iss`, `aud`. There's no network call per request, but it's hard to revoke. An opaque token is a random string: the resource server calls the provider's **introspection** endpoint (RFC 7662) or UserInfo. That's revocable and private but costs a call per request (cache it). In our demo, GitLab's access token was opaque and the ID token was a JWT.

**Q6. Walk through what Spring Security does after `oauth2Login()`.**
`/login` → `DefaultLoginPageGeneratingFilter` lists the registrations → `/oauth2/authorization/{registrationId}` → `OAuth2AuthorizationRequestRedirectFilter` saves the request (state, nonce) and redirects to `authorization-uri` → the provider redirects to `/login/oauth2/code/{registrationId}?code&state` → `OAuth2LoginAuthenticationFilter` builds an `OAuth2LoginAuthenticationToken` → `ProviderManager` → `OidcAuthorizationCodeAuthenticationProvider` calls `token-uri`, validates the ID token via JWKS, loads the `OidcUser` → the filter saves the `OAuth2AuthorizedClient` (`OAuth2AuthorizedClientService`), stores the `OAuth2AuthenticationToken` in the SecurityContext/session → the success handler redirects to the original URL.

**Q7. What is the `registration_id`, and how does Spring use it?**
It's the key under `spring.security.oauth2.client.registration.<id>` (here `gitlab`, `auth0`). It appears in `/oauth2/authorization/{id}` and in the redirect URI template `{baseUrl}/login/oauth2/code/{registrationId}`. Spring uses it to pick the `ClientRegistration` (client id, secret, scopes, provider endpoints) from the `ClientRegistrationRepository`.

**Q8. Why did Postman get the login page while the browser worked?**
`oauth2Login()` is stateful: after login the SecurityContext lives in the HTTP session, and the browser sends the session cookie. Postman had no cookie, so `HttpSessionSecurityContextRepository` found no context, the request was anonymous, and the entry point redirected to `/login`.

**Q9. How do you make an OAuth-protected Spring API stateless?**
Have the API act as a **resource server**: `spring-boot-starter-oauth2-resource-server`, `issuer-uri` (+ `audiences`), `http.oauth2ResourceServer(o -> o.jwt())`, `SessionCreationPolicy.STATELESS`. Clients obtain access tokens from the authorization server and send them as `Authorization: Bearer`.

**Q10. What's wrong with reading `iss` from the token to decide where to fetch validation keys?**
The token isn't verified yet, so the attacker controls `iss`. They can point it at their own discovery document and keys, sign any token they want, and it validates. Always pin the trusted issuer(s) server-side and check `aud`.

**Q11. Should an API accept ID tokens?**
Generally no. The ID token's audience is the client app; it's proof of authentication for that client. APIs should accept **access tokens** issued for them (`aud` = the API). ID tokens are also short-lived (GitLab: 120 s) and carry identity claims, not API scopes.

**Q12. Where are tokens stored in Spring's OAuth2 client, and what changes in a cluster?**
In an `OAuth2AuthorizedClientService` (default `InMemoryOAuth2AuthorizedClientService`) / `OAuth2AuthorizedClientRepository` (default: session-backed). The authentication itself lives in the HTTP session. With multiple instances, use **Spring Session** (Redis/JDBC) or sticky sessions, and `JdbcOAuth2AuthorizedClientService` if tokens must survive restarts.

**Q13. How do you call a downstream API with the logged-in user's access token?**
Inject `@RegisteredOAuth2AuthorizedClient("auth0") OAuth2AuthorizedClient client` and use `client.getAccessToken()`, or configure `WebClient`/`RestClient` with `ServletOAuth2AuthorizedClientExchangeFilterFunction` / `OAuth2ClientHttpRequestInterceptor`. The `OAuth2AuthorizedClientManager` refreshes expired tokens automatically with the refresh token.

**Q14. What happens if the redirect URI doesn't match the registered one?**
The authorization server rejects the request ("redirect_uri mismatch") before showing the login page. Exact matching prevents an attacker from redirecting codes to their own site. That's why the Callback URL in GitLab/Auth0 must be exactly `http://localhost:8080/login/oauth2/code/<registrationId>`.

**Q15. How does the client verify that an ID token really came from GitLab?**
The header has `alg: RS256` and a `kid`. The client fetches GitLab's JWKS (`jwk-set-uri`), picks the key with that `kid`, verifies the signature, then checks `iss == https://gitlab.com`, `aud` contains the client_id, `exp`/`iat` are valid, and `nonce` matches the one it sent.
