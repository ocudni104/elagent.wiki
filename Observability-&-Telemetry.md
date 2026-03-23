
# 1. MDC

Defines:

* Tracing (trace_id)
* Context propagation
* Structured logging
* Auditing

Aligned with identity propagation (auth), but independent.

---

## 2. Core Model

### 2.1 Trace Context

* `trace_id` → global request
* `request_id` → per-hop (optional)

### 2.2 Identity Context

* `session_id`
* `user_id`
* `tenant_id` (optional)

---

## 3. Context Propagation

### Headers

* `X-Trace-Id`
* `X-Request-Id`
* `X-Session-Id`
* `X-User-Id`

### Rules

* Always propagate downstream
* Edge (BFF/Gateway) generates or overrides
* Never trust external input blindly

---

## 4. MDC (Local Context)

*(This replaces your standalone page)*

### Purpose

Per-request in-process context for logging and correlation.

### Core Fields

* `trace_id`
* `session_id`
* `user_id`
* `service_name`

### Derived (from JWT)

* `auth_subject`
* `auth_audience`
* `auth_issuer`

### Rules

* MDC is **local only**
* Never used for authorization decisions
* Always populated at request entry

---

## 5. Lifecycle

### Entry (BFF)

* Generate `trace_id`
* Extract `session_id`, `user_id`
* Initialize MDC

### Gateway

* Validate session
* Enrich context
* Issue JWT

### Services

* Validate JWT
* Populate MDC from:

  * headers
  * JWT claims

---

## 6. Logging

Structured JSON:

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

### Rules

* Never log:

  * access tokens
  * refresh tokens
  * full JWTs

---

## 7. Auditing

### Purpose

Business-level events (not logs)

### Example

```json
{
  "event": "channel.sync.started",
  "user_id": "...",
  "trace_id": "...",
  "timestamp": "..."
}
```

---

## 8. Design Rationale

* MDC → simple per-request context
* Headers → cross-service propagation
* Separation from auth → different lifecycle & consumers

---

## 9. Core Rules

* MDC = local
* Headers = transport
* Every request has `trace_id`
* Never log secrets
* Observability ≠ authorization

---

## Final Call

* **Do not keep MDC as its own page**
* Make it a **section (not top-level concept)**
* If doc grows → collapse MDC under expandable section

---

If you want to go one step further (recommended for your architecture level):

* Align naming with **W3C Trace Context** (`traceparent`) instead of custom headers
* That will make future OpenTelemetry integration almost trivial.
