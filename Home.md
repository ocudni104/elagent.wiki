## 1. System Context (C4 Level 1)

### Description

Westats is a platform that:

- Connects to YouTube channels
- Processes performance data
- Produces insights and actions
- Optionally augments reasoning with LLMs

### External Systems

- **YouTube** → data source  
- **LLM Provider** → reasoning / NLP  

### Diagram — System Context

```mermaid
flowchart LR
    User[User / Browser]
    Westats[Westats Platform]

    YouTube[YouTube API]
    LLM[LLM Provider]

    User -->|HTTPS (cookie: sid)| Westats
    Westats --> YouTube
    Westats --> LLM
````

---

## 2. Container Architecture (C4 Level 2)

### Description

* **WAF** → traffic filtering
* **Gateway** → routing, auth, JWT issuance, observability entry
* **BFF** → session handling, UI adaptation
* **Services** → domain logic
* **Workers** → async processing
* **AI Layer** → optional intelligence
* **Redis + Postgres** → session + data storage

### Diagram — Container Architecture (Auth + Observability Aligned)

```mermaid
flowchart LR
    Browser[Browser]

    WAF[WAF]
    Gateway[Gateway\n(Auth + JWT + Trace Entry)]
    BFF[BFF\n(Session + UI)]

    Redis[(Redis\nSession Cache)]
    Postgres[(Postgres\nSource of Truth)]

    App[App Service]
    Channel[Channel Service]
    Insights[Insights Service]

    Workers[Workers]
    AI[AI Layer]

    YouTube[YouTube API]
    LLM[LLM Provider]

    %% Entry
    Browser -->|sid cookie + trace headers| WAF
    WAF --> Gateway
    Gateway --> BFF

    %% Session
    BFF -->|read/write session| Redis
    BFF -->|refresh + persistence| Postgres

    %% Service calls
    BFF -->|request + JWT + trace_id| App
    BFF --> Channel
    BFF --> Insights

    %% Internal validation
    App -->|validate JWT| App
    Channel -->|validate JWT| Channel
    Insights -->|validate JWT| Insights

    %% Data
    App --> Postgres
    Channel --> Postgres
    Insights --> Postgres

    %% Async
    Workers --> Postgres
    Workers --> YouTube

    %% AI
    App --> AI
    AI --> LLM
```

---

## 3. Core Services (C4 Level 3)

<details>
<summary><strong>App Service (Decision Engine)</strong></summary>

### Responsibilities

* Aggregate data from services
* Apply domain rules
* Prioritize actions
* Decide user-facing outputs
* Trigger async workflows

### Observability

* Consumes `trace_id` from headers
* Rebuilds MDC from JWT + headers

</details>

---

<details>
<summary><strong>Channel Service</strong></summary>

### Responsibilities

* Manage channels
* Store OAuth tokens
* Handle refresh
* Track sync state

### Auth

* Uses stored refresh tokens (server-side only)
* Never exposes tokens externally

</details>

---

<details>
<summary><strong>Insights Service</strong></summary>

### Responsibilities

* Persist insights/actions
* Serve read models

### Observability

* Correlates responses via `trace_id`

</details>

---

## 4. Async Processing Layer (C4 Level 3)

### Diagram — Async Processing (Trace Propagation)

```mermaid
flowchart LR
    Polling[Polling Worker]
    Ingestion[Ingestion Function]
    Preparation[Preparation Job]
    Digestion[Digestion Function]

    YouTube[YouTube API]
    DB[(Postgres)]

    Polling -->|trace_id| Ingestion
    Ingestion --> YouTube
    Ingestion --> DB

    DB --> Preparation
    Preparation --> Digestion
    Digestion --> DB
```

---

## 5. AI Layer (C4 Level 3)

### Diagram — AI Integration

```mermaid
flowchart LR
    App[App Service]
    AI[AI Layer]
    LLM[LLM Provider]

    App -->|context + trace_id| AI
    AI --> LLM
    LLM --> AI
    AI --> App
```

---

## 6. Data Model (C4 Level 4)

### Diagram — Core Entities

```mermaid
erDiagram
    USERS ||--o{ CHANNELS : owns
    CHANNELS ||--o{ VIDEOS : has
    VIDEOS ||--o{ METRICS : produces
    CHANNELS ||--o{ INSIGHTS : generates
    INSIGHTS ||--o{ ACTIONS : produces
```

---

## 7. End-to-End Flow (Auth + Data + Observability)

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant G as Gateway
    participant R as Redis
    participant S as Service
    participant DB as Postgres

    U->>B: Action
    B->>G: request (sid + trace_id)

    G->>R: validate session
    R-->>G: user_id

    G->>G: issue JWT + propagate trace_id

    G->>S: request (JWT + trace_id)
    S->>S: validate JWT + rebuild MDC

    S->>DB: read/write
    S-->>G: response

    G-->>B: response
```

---

## 8. Architectural Notes

<details>
<summary><strong>Key Characteristics</strong></summary>

* BFF handles session (server-side)
* Gateway is auth + observability entry point
* JWT used only internally
* Redis = active sessions (TTL)
* Postgres = persistence
* Trace context flows across all services
* MDC rebuilt per service

</details>

---

## 9. Key Design Decisions

<details>
<summary><strong>V1 Constraints</strong></summary>

* No Kafka
* No heavy control plane
* Serverless for execution only
* Backend orchestrates flows
* Polling + async ingestion

</details>

---

## 10. Evolution Strategy

<details>
<summary><strong>Future Improvements</strong></summary>

* Token exchange (service-scoped JWT)
* OpenTelemetry adoption (traceparent)
* Event-driven pipeline (Kafka / queue)
* Advanced analytics layer
* Notification system

</details>



