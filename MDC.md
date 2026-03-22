# **1. Overview**

Defines the observability model for Westats:

* Request tracing
* Context propagation
* Structured logging
* Auditing events

This system is **orthogonal to authentication**, but aligned with identity propagation.

---

# **2. Goals**

* Correlate requests across services
* Debug distributed flows (especially auth)
* Enable auditability of user actions
* Provide foundation for tracing (OpenTelemetry later)

---

# **3. Core Concepts**

## **3.1 Trace Identity**

```text
trace_id → global request identifier
request_id → per-hop identifier (optional)
```

---

## **3.2 Context Identity**

```text
session_id
user_id
tenant_id (optional)
```

---

## **3.3 Observability vs Security**

| Concern       | Mechanism     |
| ------------- | ------------- |
| Security      | JWT           |
| Observability | MDC + headers |

---

# **4. MDC Model**

## **4.1 Core Fields**

```text
trace_id
request_id
session_id
user_id
service_name
```

---

## **4.2 Derived (from JWT)**

```text
auth_subject
auth_audience
auth_issuer
auth_scope (optional)
```

---

## **4.3 Edge-only**

```text
ip
user_agent
```

---

# **5. Propagation Model**

## **5.1 Headers**

```http
X-Trace-Id
X-Request-Id
X-Session-Id
X-User-Id
```

---

## **5.2 Rules**

* Always propagate headers downstream
* Never trust incoming headers blindly
* Edge (BFF/Gateway) can override

---

# **6. Lifecycle**

---

## **6.1 Entry (BFF)**

```mermaid
sequenceDiagram
    participant Browser
    participant BFF

    Browser->>BFF: Request
    BFF->>BFF: Generate trace_id
    BFF->>BFF: Populate MDC
```

---

## **6.2 Gateway**

```mermaid
sequenceDiagram
    participant BFF
    participant Gateway

    BFF->>Gateway: Request + headers
    Gateway->>Gateway: Normalize headers
    Gateway->>Gateway: Attach JWT context
```

---

## **6.3 Microservices**

```mermaid
sequenceDiagram
    participant Gateway
    participant Service

    Gateway->>Service: Request + headers + JWT
    Service->>Service: Extract headers
    Service->>Service: Validate JWT
    Service->>Service: Populate MDC
```

---

## **6.4 Service-to-Service**

```mermaid
sequenceDiagram
    participant ServiceA
    participant ServiceB

    ServiceA->>ServiceB: Request + headers
    ServiceB->>ServiceB: Rebuild MDC
```

---

# **7. Logging**

---

## **7.1 Format**

Structured JSON logs only:

```json
{
  "timestamp": "...",
  "level": "INFO",
  "message": "...",
  "trace_id": "...",
  "user_id": "...",
  "service": "..."
}
```

---

## **7.2 Rules**

Never log:

* access tokens
* refresh tokens
* full JWTs

---

# **8. Auditing**

---

## **8.1 Purpose**

Capture **business events**, not technical logs.

---

## **8.2 Example**

```json
{
  "event": "channel.sync.started",
  "user_id": "...",
  "trace_id": "...",
  "timestamp": "..."
}
```

---

## **8.3 Principles**

* Immutable
* Append-only
* Correlated via `trace_id`

---

# **9. Design Rationale**

---

## **9.1 Why Separate from Auth**

* Different lifecycle
* Different consumers (devs vs security vs analytics)
* Avoid coupling logging with security logic

---

## **9.2 Why MDC**

* Lightweight
* Works well with JVM stack
* Enables per-request context

---

## **9.3 Why Headers**

* Only way to propagate across services
* Decouples transport from implementation

---

# **10. Trade-offs**

| Decision           | Trade-off        |
| ------------------ | ---------------- |
| MDC usage          | Needs discipline |
| Header propagation | Slight overhead  |
| Structured logs    | Storage cost     |

---

# **11. Future Extensions**

* OpenTelemetry (traces/spans)
* Centralized logging (ELK / Loki)
* Metrics correlation
* User activity timelines

---

# **12. Annex — Key Rules**

---

### **Golden Rules**

1. MDC is local, headers are transport
2. Every request must have a `trace_id`
3. Never trust incoming headers blindly
4. Never log secrets
5. Observability must not affect auth decisions

---

# **3. Resulting Structure (clean)**

You now have:

### **Auth SRD**

* identity
* tokens
* flows
* security

### **Observability SRD**

* tracing
* MDC
* logs
* audit

---

# **4. Why this is the right split**

* You can evolve:

  * auth → OAuth, mTLS, token exchange
  * observability → OpenTelemetry, tracing infra

**independently**

* Easier onboarding
* Cleaner mental model
* More “real-world” architecture
