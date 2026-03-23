Versión compacta con los **diagramas clave** añadidos:

---

# **Authentication & Session Architecture – Westats**

## 1. Overview

Defines authentication, session management, and internal authorization.

**Scope:**

* OAuth2 / OIDC authentication
* Server-side sessions (BFF)
* Internal JWT for services
* Token lifecycle and storage
* Trust boundaries

---

## 2. Core Architecture

**Principles:**

* Browser is untrusted → no token exposure
* Authentication = **server-side session**
* Internal comms = **short-lived JWT**
* External APIs centralized

---

## 3. Trust Boundaries

| Layer         | Trust Level  |
| ------------- | ------------ |
| Browser       | Untrusted    |
| BFF/Gateway   | Trusted edge |
| Services      | Semi-trusted |
| External APIs | External     |

---

## 4. System Relationships

```mermaid
flowchart LR
    Browser[Browser]
    BFF[BFF / Gateway]
    IdP[OAuth / OIDC Provider]
    Redis[(Redis)]
    Postgres[(Postgres)]

    Browser -->|sid cookie| BFF
    Browser <-->|redirect-based login flow| IdP
    BFF -->|OAuth callback handling| IdP
    BFF -->|active sessions| Redis
    BFF -->|session persistence + refresh metadata| Postgres
```

**Notes:**

* Browser only holds `sid` (HttpOnly cookie)
* Tokens live only in backend
* Redis = active session
* Postgres = persistence

---

## 5. Authentication Flows

### 5.1 OAuth Login (PKCE)

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as BFF
    participant I as IdP

    U->>B: Click login
    B->>S: /auth/login
    S->>S: generate state + PKCE
    S->>B: redirect to IdP
    B->>I: authorize

    I->>B: redirect (code)
    B->>S: /callback?code

    S->>I: exchange code
    S->>S: validate ID token
    S->>S: resolve identity
    S->>S: create session

    S->>B: set cookie (sid)
```

---

### 5.2 Authenticated Request

```mermaid
sequenceDiagram
    participant B as Browser
    participant G as Gateway
    participant R as Redis
    participant S as Service

    B->>G: request (cookie: sid)
    G->>R: validate session

    R-->>G: user_id

    G->>G: issue JWT
    G->>S: request + JWT

    S->>S: validate JWT
    S-->>G: response
    G-->>B: response
```

---

### 5.3 Session Refresh

```mermaid
sequenceDiagram
    participant B as Browser
    participant G as Gateway
    participant R as Redis
    participant DB as Postgres

    B->>G: request (sid)
    G->>R: lookup session

    R-->>G: not found

    G->>DB: validate refresh token
    DB-->>G: valid

    G->>R: recreate session
    G-->>B: continue request
```

---

## 6. Session Management

### Model

* Redis → active session (TTL: **12h**)
* Postgres → persistence + refresh tokens

---

### Behavior

* Fast validation via Redis
* Recovery via Postgres
* Revocation:

  * delete Redis entry
  * invalidate refresh token

---

### Rationale

* Redis → performance
* Postgres → consistency
* TTL 12h → balance UX / security

---

## 7. Internal Authorization (JWT)

### Flow

* Gateway validates session
* Issues short-lived JWT (5–15 min)
* Services validate JWT

---

### Claims (minimal)

```json
{
  "sub": "user_id",
  "sid": "session_id",
  "aud": "service",
  "iss": "gateway"
}
```
Añade esta sección breve bajo **Internal Authorization (JWT)**:

---

### JWT Validation (Services)

Services validate JWTs locally without calling the Gateway.

#### Validation Steps

1. **Verify signature**

   * Use public key (JWKS) or shared secret
   * Reject if signature is invalid

2. **Validate standard claims**

   * `iss` → must match trusted issuer (gateway)
   * `aud` → must match target service
   * `exp` → must not be expired
   * `iat` → must be reasonable (optional skew check)

3. **Validate session binding**

   * `sid` must exist
   * (optional) check against Redis for high-risk operations

4. **Extract identity**

   * `sub` → user_id
   * `scope` / roles → authorization

---

#### Key Distribution

* Gateway exposes **JWKS endpoint**
* Services cache keys (with TTL)
* Use `kid` to select correct key
* Support key rotation transparently

---

#### Failure Handling

* Invalid / expired JWT → **401 Unauthorized**
* Valid JWT but insufficient scope → **403 Forbidden**



---

## 8. Security Model

* HttpOnly cookies
* PKCE + signed state
* No token exposure to browser
* Hashed refresh tokens
* Short-lived JWT
* No token logging

---

## 9. Core Rule

> External identity is session-based
> Internal communication is token-based
> Sensitive credentials never leave the server

