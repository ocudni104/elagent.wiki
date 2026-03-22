# **1. Overview**

This document defines the authentication and authorization architecture for **Westats**.

Scope:

* User authentication (OAuth2 / OIDC)
* Session management (BFF pattern)
* Internal authorization (JWT between services)
* Token storage and lifecycle
* Security boundaries and trust model

Out of scope:

* Observability (MDC, tracing, logging)
* Auditing (covered in a separate SRD)

---

# **2. Goals**

* Secure access to user data (YouTube, analytics)
* Prevent token exposure to the browser
* Enable scalable microservice communication
* Keep frontend simple (no token management)
* Provide a realistic distributed auth model

---

# **3. Architectural Principles**

---

## **3.1 Core Decisions**

| Concern                | Decision                         |
| ---------------------- | -------------------------------- |
| Browser authentication | Server-side session via BFF      |
| OAuth flow             | Authorization Code + PKCE        |
| Token exposure         | Tokens never reach browser       |
| Internal communication | Short-lived JWT                  |
| External APIs          | Centralized integration services |
| Trust boundaries       | Explicit and layered             |

---

## **3.2 Trust Boundaries**

```mermaid
flowchart LR
    Browser --> BFF
    BFF --> Gateway
    Gateway --> Services
    Services --> ExternalAPIs

    classDef trust fill:#1e293b,color:#fff;
    class Browser trust;
```

### Interpretation

| Layer         | Trust Level        |
| ------------- | ------------------ |
| Browser       | Untrusted          |
| BFF           | Trusted edge       |
| Gateway       | Internal authority |
| Services      | Semi-trusted       |
| External APIs | External           |

---

# **4. System Components**

---

## **4.1 Frontend + BFF (Astro + Svelte)**

Responsibilities:

* Initiate login
* Maintain session via cookie
* Act as OAuth confidential client
* Proxy requests to backend

---

## **4.2 Identity Provider (IdP)**

Responsibilities:

* Authenticate users
* Issue tokens:

  * `id_token`
  * `access_token`
  * `refresh_token`

---

## **4.3 Session Store (Redis or equivalent)**

Stores:

```text
session_id
user_id
access_token
refresh_token
expires_at
scopes
metadata
```

---

## **4.4 Gateway**

Responsibilities:

* Route requests
* Issue internal JWT
* Enforce coarse-grained authorization

---

## **4.5 Microservices**

Responsibilities:

* Validate JWT
* Apply fine-grained authorization
* Execute business logic

---

## **4.6 Integration Services (YouTube)**

Responsibilities:

* Encapsulate external API usage
* Handle token usage/refresh
* Limit scope exposure

---

# **5. Token Model**

---

## **5.1 Token Types**

| Token                   | Location | Purpose            |
| ----------------------- | -------- | ------------------ |
| Session cookie          | Browser  | Identify session   |
| Access token (external) | Server   | Call IdP / YouTube |
| Refresh token           | Server   | Renew access       |
| Internal JWT            | Services | Authorization      |

---

## **5.2 Storage Strategy**

### Browser

* Stores:

  * `sid` (opaque session ID)

Cookie flags:

* `HttpOnly`
* `Secure`
* `SameSite=Lax` (or `None` if cross-site required)

---

### Server (Session Store)

* Stores:

  * access token
  * refresh token
* Refresh tokens:

  * encrypted or protected
* Sessions:

  * revocable
  * expirable

---

### Internal

* JWT:

  * short-lived (5–15 min)
  * not persisted

---

# **6. Authentication Flows**

---

## **6.1 User Login (OAuth2 Authorization Code + PKCE)**

```mermaid
sequenceDiagram
    participant Browser
    participant BFF
    participant IdP
    participant SessionStore

    Browser->>BFF: GET /login
    BFF->>IdP: Redirect (Auth Code + PKCE)
    IdP->>Browser: Login UI
    Browser->>IdP: Credentials
    IdP->>BFF: Redirect with code
    BFF->>IdP: Exchange code
    IdP->>BFF: Tokens
    BFF->>SessionStore: Store session + tokens
    BFF->>Browser: Set cookie (sid)
```

---

## **6.2 Authenticated Request**

```mermaid
sequenceDiagram
    participant Browser
    participant BFF
    participant Gateway
    participant Service

    Browser->>BFF: Request (cookie)
    BFF->>SessionStore: Validate session
    BFF->>Gateway: Forward request
    Gateway->>Gateway: Issue JWT
    Gateway->>Service: Request + JWT
    Service->>Service: Validate JWT
    Service-->>Gateway: Response
    Gateway-->>BFF: Response
    BFF-->>Browser: Response
```

---

## **6.3 Service-to-Service Communication**

```mermaid
sequenceDiagram
    participant ServiceA
    participant Gateway/Auth
    participant ServiceB

    ServiceA->>Gateway/Auth: Request token (aud=ServiceB)
    Gateway/Auth->>ServiceA: JWT
    ServiceA->>ServiceB: Request + JWT
    ServiceB->>ServiceB: Validate JWT
    ServiceB-->>ServiceA: Response
```

---

## **6.4 External API Access (YouTube)**

```mermaid
sequenceDiagram
    participant Service
    participant YTService
    participant SessionStore
    participant YouTubeAPI

    Service->>YTService: Request
    YTService->>SessionStore: Get tokens
    YTService->>YouTubeAPI: API call
    YouTubeAPI-->>YTService: Data
    YTService-->>Service: Response
```

---

## **6.5 Token Refresh Flow**

```mermaid
sequenceDiagram
    participant BFF
    participant SessionStore
    participant IdP

    BFF->>SessionStore: Get refresh_token
    BFF->>IdP: Refresh request
    IdP->>BFF: New tokens
    BFF->>SessionStore: Update tokens
```

---

# **7. Authorization Model**

---

## **7.1 Internal JWT Claims**

```json
{
  "iss": "westats-gateway",
  "sub": "user_id",
  "aud": "service-name",
  "exp": "...",
  "iat": "...",
  "sid": "session_id",
  "scope": ["read:analytics"]
}
```

---

## **7.2 Rules**

* Validate:

  * `iss`
  * `aud`
  * `exp`
* Keep claims minimal
* Use audience-specific tokens
* Do not propagate unnecessary data

---

# **8. Security Considerations**

---

## **8.1 Browser Layer**

* HttpOnly cookies
* SameSite protection
* CSRF protection (state-changing endpoints)
* Session rotation after login

---

## **8.2 OAuth Layer**

* Authorization Code + PKCE
* Confidential client (BFF)
* Refresh token rotation
* Minimal scopes

---

## **8.3 Internal Network**

* Short-lived JWTs
* JWKS-based validation
* Key rotation (`kid`)
* No token logging

---

## **8.4 External Integrations**

* Centralized token handling
* No token sharing across services
* Scope minimization

---

# **9. Design Rationale**

---

## **9.1 Why Server-Side Sessions**

* Prevent token leakage via XSS
* Centralized control
* Simpler frontend

---

## **9.2 Why JWT Internally**

* Stateless validation
* Scales across services
* Low latency

---

## **9.3 Why BFF Pattern**

* Enables confidential OAuth client
* Keeps frontend simple
* Centralizes auth logic

---

## **9.4 Why Integration Services**

* Reduce blast radius
* Control external API usage
* Simplify token management

---

## **9.5 Why Not Store Tokens in Browser**

* Vulnerable to XSS
* Refresh tokens are high-risk
* Browser is untrusted boundary

---

# **10. Trade-offs**

| Decision              | Trade-off                |
| --------------------- | ------------------------ |
| Session-based auth    | Requires session store   |
| Internal JWT          | Requires key management  |
| Gateway-issued tokens | Central trust dependency |
| Token centralization  | Adds service layer       |

---

# **11. Future Extensions**

* Token exchange (downscoped tokens per service)
* Fine-grained authorization (ABAC)
* mTLS / DPoP between services
* Multi-tenant support
* Revocation strategies across services

---

# **12. Annex — Key Concepts**

---

## **12.1 Identity vs Authorization**

| Concept       | Meaning              |
| ------------- | -------------------- |
| Identity      | Who the user is      |
| Authorization | What the user can do |

---

## **12.2 Session vs Token**

| Session        | Token          |
| -------------- | -------------- |
| Stateful       | Stateless      |
| Browser-facing | Service-facing |
| Revocable      | Short-lived    |

---

## **12.3 Least Privilege**

* Minimize scopes
* Restrict audiences
* Limit token propagation

---

## **12.4 Core Rule**

> External identity is session-based.
> Internal communication is token-based.
> Sensitive credentials never leave the server.

---

# **13. Conclusion**

The architecture:

* isolates authentication from frontend risks
* enables scalable service-to-service communication
* protects sensitive external tokens
* aligns with modern OAuth best practices

It provides a solid base for both:

* a production SaaS
* a realistic distributed systems learning platform
