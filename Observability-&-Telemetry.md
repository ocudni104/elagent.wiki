# Observability & Telemetry

Defines:

- Tracing (`trace_id`)
- Context propagation
- Structured logging
- Auditing

Aligned with identity propagation from auth, but independent from authorization.

---

<details>
<summary><strong>Core Model</strong></summary>

### Trace Context

- `trace_id` → global request identifier
- `request_id` → per-hop identifier (optional)

### Identity Context

- `session_id`
- `user_id`
- `tenant_id` (optional)

</details>

---

<details>
<summary><strong>Context Propagation</strong></summary>

### Headers

- `X-Trace-Id`
- `X-Request-Id`
- `X-Session-Id`
- `X-User-Id`

### Rules

- Always propagate context downstream
- Edge components (BFF / Gateway) generate or override headers
- Never trust externally supplied headers blindly

</details>

---

<details>
<summary><strong>Local MDC Model</strong></summary>

### Purpose

MDC provides per-request in-process context for log correlation and request tracing.

### Core Fields

- `trace_id`
- `session_id`
- `user_id`
- `service_name`

### Derived Fields (from JWT)

- `auth_subject`
- `auth_audience`
- `auth_issuer`

### Rules

- MDC is **local only**
- MDC must **never** be used for authorization decisions
- MDC should be initialized at request entry
- Downstream services should rebuild MDC from trusted headers and validated JWT claims

</details>

---

<details>
<summary><strong>Lifecycle</strong></summary>

### Entry (BFF)

- Generate `trace_id` if missing
- Extract `session_id` and `user_id`
- Initialize MDC
- Propagate tracing headers downstream

### Gateway

- Validate session
- Enrich request context
- Issue internal JWT
- Forward tracing and identity context

### Services

- Validate JWT
- Rebuild MDC from:
  - propagated headers
  - validated JWT claims

</details>

---

<details>
<summary><strong>Logging</strong></summary>

### Format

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