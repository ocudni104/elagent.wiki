# Westats — Architecture (C4 Model, Detailed)

---

# 1. C4 Level 1 — System Context

```mermaid
flowchart TB

User["Creator (User)"]

Westats["Westats Platform"]

YouTube["YouTube API"]
LLM["LLM Provider"]

User --> Westats
Westats --> YouTube
Westats --> LLM
```

## Description

Westats is a platform that:

* Connects to YouTube channels
* Processes performance data
* Produces insights and actions
* Optionally augments reasoning with LLMs

External systems:

* YouTube → data source
* LLM provider → reasoning / NLP

---

# 2. C4 Level 2 — Container Diagram

```mermaid
flowchart TB

%% ===== EDGE =====
subgraph EDGE["Edge Layer"]
    WAF["WAF / CDN"]
    GW["Spring Cloud Gateway"]
end

%% ===== FRONTEND =====
subgraph FRONTEND["Frontend"]
    UI["Astro + Svelte/React"]
    BFF["Frontend BFF (Astro server)"]
end

%% ===== BACKEND =====
subgraph BACKEND["Backend Services"]
    APP["App Service (Decision Engine)"]
    CHANNELS["Channel Service"]
    INSIGHTS["Insights Service"]
    AUTH["Auth Service"]
end

%% ===== AI =====
subgraph AI["AI Layer"]
    LLM_SVC["LLM Service"]
    RAG["RAG Service"]
end

%% ===== WORKERS =====
subgraph WORKERS["Async Workers"]
    POLL["Polling Worker"]
    INGEST["Ingestion Function"]
    PREP["Preparation Job"]
    DIGEST["Digestion Function"]
end

%% ===== DATA =====
subgraph DATA["Data Layer"]
    DB[(Postgres)]
    CACHE[(Redis)]
    VDB[(Vector DB)]
end

%% ===== EXTERNAL =====
subgraph EXT["External Systems"]
    YT["YouTube API / RSS"]
    LLM_API["LLM API"]
end

User --> WAF
WAF --> GW
GW --> BFF
BFF --> UI

BFF --> APP
BFF --> CHANNELS
BFF --> INSIGHTS
BFF --> AUTH

AUTH --> YT

APP --> DB
CHANNELS --> DB
INSIGHTS --> DB
AUTH --> DB

APP --> CACHE

APP --> LLM_SVC
LLM_SVC --> LLM_API
LLM_SVC --> RAG
RAG --> VDB

POLL --> YT
INGEST --> YT

POLL --> DB
INGEST --> DB
PREP --> DB
DIGEST --> DB

APP --> INGEST
APP --> DIGEST
```

## Description

* WAF protects and filters traffic
* Gateway handles routing and cross-cutting concerns
* BFF is coupled to frontend and adapts responses
* Backend services handle domain logic
* Workers process data asynchronously
* AI layer augments insights

---

# 3. C4 Level 3 — App Service (Decision Engine)

```mermaid
flowchart TB

subgraph AppService

API["REST API"]

ORCH["Orchestration Layer"]

DASH["Dashboard Builder"]
ACTIONS["Action Engine"]
CARDS["Card Composer"]
STALE["Staleness Logic"]

CLIENTS["Service Clients"]

end

API --> ORCH

ORCH --> DASH
ORCH --> ACTIONS
ORCH --> CARDS
ORCH --> STALE

ORCH --> CLIENTS
```

## Responsibilities

* Aggregates data from multiple services
* Applies domain rules
* Prioritizes actions
* Decides what is shown to the user
* Triggers ingestion/digestion

---

# 4. C4 Level 3 — Channel Service

```mermaid
flowchart TB

subgraph ChannelService

API["Channel API"]

OAUTH["OAuth Manager"]
TOKENS["Token Storage"]
SYNC["Channel Sync Metadata"]

end

API --> OAUTH
OAUTH --> TOKENS
API --> SYNC
```

## Responsibilities

* Manage connected channels
* Store OAuth tokens
* Handle refresh logic
* Track sync state

---

# 5. C4 Level 3 — Insights Service

```mermaid
flowchart TB

subgraph InsightsService

API["Insights API"]

STORE["Insights Store"]
ACTIONS["Actions Store"]
CARDS["Cards Projection"]

end

API --> STORE
STORE --> ACTIONS
ACTIONS --> CARDS
```

## Responsibilities

* Persist insights and actions
* Serve read-optimized data
* Build card representations

---

# 6. C4 Level 3 — Workers

## 6.1 Polling Worker

```mermaid
flowchart TB

FETCH["Fetch RSS"]
PARSE["Parse Feed"]
COMPARE["Compare with known videos"]
EMIT["Emit new video event"]

FETCH --> PARSE
PARSE --> COMPARE
COMPARE --> EMIT
```

---

## 6.2 Ingestion Function

```mermaid
flowchart TB

LOAD["Load Channel Tokens"]
REFRESH["Refresh OAuth Token"]
FETCH["Fetch YouTube Data"]
STORE["Store Raw Data"]

LOAD --> REFRESH
REFRESH --> FETCH
FETCH --> STORE
```

---

## 6.3 Preparation Job

```mermaid
flowchart TB

LOAD["Load Raw Data"]
AGG["Aggregate Metrics"]
FEATURES["Compute Features"]
STORE["Store Prepared Data"]

LOAD --> AGG
AGG --> FEATURES
FEATURES --> STORE
```

---

## 6.4 Digestion Function

```mermaid
flowchart TB

LOAD["Load Prepared Data"]
SCORE["Compute Scores"]
PATTERNS["Detect Patterns"]
INSIGHTS["Generate Insights"]
ACTIONS["Generate Actions"]

LOAD --> SCORE
SCORE --> PATTERNS
PATTERNS --> INSIGHTS
INSIGHTS --> ACTIONS
```

---

# 7. C4 Level 3 — AI Layer

```mermaid
flowchart TB

subgraph LLMService

API["LLM API"]
PROMPTS["Prompt Builder"]
CONTEXT["Context Loader"]

end

subgraph RAGService

EMB["Embedding Generator"]
RETRIEVE["Retriever"]
VSTORE["Vector Store"]

end

API --> PROMPTS
PROMPTS --> CONTEXT
CONTEXT --> RETRIEVE
RETRIEVE --> VSTORE
```

## Responsibilities

* Provide summaries
* Answer analytical queries
* Enrich insights with context

---

# 8. C4 Level 4 — Data Model

```mermaid
erDiagram

USERS ||--o{ CHANNELS : owns
CHANNELS ||--o{ VIDEOS : has
VIDEOS ||--o{ METRICS : has
CHANNELS ||--o{ INSIGHTS : generates
INSIGHTS ||--o{ ACTIONS : produces
CHANNELS ||--o{ SYNC_STATE : tracks
VIDEOS ||--o{ VIDEO_STATS : aggregates

USERS {
  int id
}

CHANNELS {
  int id
  int user_id
  string youtube_id
  string refresh_token
}

VIDEOS {
  int id
  int channel_id
  string title
  datetime published_at
}

METRICS {
  int video_id
  int views
  date date
}

VIDEO_STATS {
  int video_id
  float velocity
  float performance_score
}

INSIGHTS {
  int id
  int channel_id
  string type
  float confidence
}

ACTIONS {
  int id
  int insight_id
  string action_text
}

SYNC_STATE {
  int channel_id
  datetime last_sync_at
  datetime next_sync_at
}
```

---

# 9. Data Flow Summary

```mermaid
flowchart LR

POLL["Polling"]
INGEST["Ingestion"]
PREP["Preparation"]
DIGEST["Digestion"]
APP["App Service"]
UI["Frontend"]

POLL --> INGEST
INGEST --> PREP
PREP --> DIGEST
DIGEST --> APP
APP --> UI
```

---

# 10. Architectural Notes

* BFF is coupled to frontend and handles UI composition
* Gateway handles routing and cross-cutting concerns
* App Service is the core decision layer
* Workers are stateless and event-driven
* Data is centralized in Postgres
* AI layer is optional but integrated

---

# 11. Key Design Decisions

* No Kafka in V1
* No heavy control plane
* Serverless for execution only
* Backend controls orchestration
* Polling + async ingestion model

---

# 12. Evolution Strategy

* Extract Insights Service fully
* Introduce notification service
* Expand RAG capabilities
* Add advanced analytics

---
