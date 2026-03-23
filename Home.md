# Westats — Architecture (C4 Model)

---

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

---

## 2. Container Architecture (C4 Level 2)

### Description

- **WAF** → traffic filtering and protection
- **Gateway** → routing + cross-cutting concerns (auth, JWT, observability)
- **BFF** → frontend adapter (session, UI shaping)
- **Backend Services** → domain logic
- **Workers** → async processing
- **AI Layer** → optional intelligence augmentation

---

## 3. Core Services (C4 Level 3)

<details>
<summary><strong>App Service (Decision Engine)</strong></summary>

### Responsibilities

- Aggregate data from multiple services
- Apply domain rules
- Prioritize actions
- Decide user-facing outputs
- Trigger ingestion/digestion workflows

</details>

---

<details>
<summary><strong>Channel Service</strong></summary>

### Responsibilities

- Manage connected channels
- Store OAuth tokens
- Handle token refresh
- Track synchronization state

</details>

---

<details>
<summary><strong>Insights Service</strong></summary>

### Responsibilities

- Persist insights and actions
- Serve read-optimized data
- Build card representations

</details>

---

## 4. Async Processing Layer (C4 Level 3)

<details>
<summary><strong>Workers Overview</strong></summary>

Workers are stateless and event-driven components responsible for data processing.

</details>

<details>
<summary><strong>Polling Worker</strong></summary>

- Periodically checks for updates
- Triggers ingestion flows

</details>

<details>
<summary><strong>Ingestion Function</strong></summary>

- Fetches raw data from YouTube
- Stores initial datasets

</details>

<details>
<summary><strong>Preparation Job</strong></summary>

- Normalizes and structures data
- Prepares for analysis

</details>

<details>
<summary><strong>Digestion Function</strong></summary>

- Computes metrics
- Generates derived data

</details>

---

## 5. AI Layer (C4 Level 3)

<details>
<summary><strong>AI / LLM Integration</strong></summary>

### Responsibilities

- Generate summaries
- Answer analytical queries
- Enrich insights with contextual reasoning

</details>

---

## 6. Data Model (C4 Level 4)

<details>
<summary><strong>Data Architecture</strong></summary>

- Centralized relational storage (Postgres)
- Read/write patterns optimized per service
- Derived data stored for performance

</details>

---

## 7. Data Flow Summary

<details>
<summary><strong>End-to-End Flow</strong></summary>

1. User connects channel (OAuth)
2. Polling worker detects updates
3. Ingestion fetches raw data
4. Preparation normalizes data
5. Digestion computes metrics
6. App Service evaluates and decides
7. Insights Service persists results
8. BFF serves structured UI data

</details>

---

## 8. Architectural Notes

<details>
<summary><strong>Key Characteristics</strong></summary>

- BFF handles session and UI composition
- Gateway handles routing, auth, and observability
- App Service is the central decision layer
- Workers are stateless and async
- Data is centralized in Postgres
- AI layer is optional but integrated

</details>

---

## 9. Key Design Decisions

<details>
<summary><strong>V1 Constraints</strong></summary>

- No Kafka (simplified async model)
- No heavy control plane
- Serverless used only for execution
- Backend orchestrates workflows
- Polling + async ingestion approach

</details>

---

## 10. Evolution Strategy

<details>
<summary><strong>Future Improvements</strong></summary>

- Extract Insights Service fully
- Introduce notification service
- Expand RAG capabilities
- Add advanced analytics

</details>