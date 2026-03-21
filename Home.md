Welcome to the elagent wiki!
# 🧠 Westats — Architecture Overview

> **Westats convierte datos de YouTube en decisiones accionables.**
> Esta arquitectura está diseñada para maximizar velocidad de desarrollo, coste bajo y evolución progresiva hacia microservicios.

---

# 🎯 1. Principios de Diseño

* **Decision Engine First** → el valor está en insights + actions
* **Simplicidad > Complejidad** → evitar sobreingeniería (Kafka, control planes, etc.)
* **Event-driven light** → sin infra pesada
* **Serverless para ejecución, backend para control**
* **Evolución progresiva a microservicios (no desde día 1)**

---

# 🧱 2. C4 — System Context

```mermaid
flowchart TB

User["Creator (User)"]
Westats["Westats Platform"]
YouTube["YouTube API"]

User --> Westats
Westats --> YouTube
```

### Contexto

* Usuarios conectan sus canales
* Westats analiza rendimiento
* YouTube es sistema externo (data source)

---

# 🧱 3. C4 — Container Architecture

```mermaid
flowchart TB

subgraph Frontend
    UI["Astro + React"]
end

subgraph Edge
    GW["Spring Cloud Gateway"]
    BFF["BFF Service"]
end

subgraph Core
    APP["App Service (Decision Engine)"]
    CHANNELS["Channel Service"]
    INSIGHTS["Insights Service"]
    AUTH["Auth Service"]
end

subgraph Workers
    POLL["Polling Worker (RSS)"]
    INGEST["Ingestion Lambda"]
    PREP["Preparation Jobs"]
    DIGEST["Digestion Lambda"]
end

subgraph Data
    DB[(Postgres)]
    CACHE[(Redis - optional)]
end

subgraph External
    YT["YouTube API / RSS"]
end

UI --> GW
GW --> BFF

BFF --> APP
BFF --> CHANNELS
BFF --> INSIGHTS
BFF --> AUTH

APP --> DB
CHANNELS --> DB
INSIGHTS --> DB
AUTH --> DB

APP --> CACHE

POLL --> YT
INGEST --> YT

POLL --> DB
INGEST --> DB
PREP --> DB
DIGEST --> DB

APP --> INGEST
APP --> DIGEST
```

---

# 🧠 4. Component Model

## 4.1 App Service (Core del producto)

```mermaid
flowchart TB

API["REST Controller"]
ORCH["Orchestration Layer"]

DASH["Dashboard Builder"]
ACTIONS["Action Engine"]
STALE["Staleness / Sync Logic"]

CLIENTS["Service Clients"]

API --> ORCH
ORCH --> DASH
ORCH --> ACTIONS
ORCH --> STALE
ORCH --> CLIENTS
```

### Responsabilidades

* Orquestación de datos
* Construcción de dashboard
* Priorización de acciones
* Trigger de ingestion/digestion

> ⚠️ No es un wrapper → es el cerebro del sistema

---

## 4.2 Workers (Data Pipeline)

### Ingestion

```mermaid
flowchart TB

FETCH["Fetch YouTube Data"]
REFRESH["OAuth Refresh"]
STORE["Store Raw Data"]

FETCH --> REFRESH
REFRESH --> STORE
```

---

### Digestion

```mermaid
flowchart TB

LOAD["Load Prepared Data"]
SCORE["Compute Scores"]
PATTERNS["Detect Patterns"]
INSIGHTS_GEN["Generate Insights"]
ACTIONS_GEN["Generate Actions"]

LOAD --> SCORE
SCORE --> PATTERNS
PATTERNS --> INSIGHTS_GEN
INSIGHTS_GEN --> ACTIONS_GEN
```

---

# 🗃️ 5. Data Model (Simplified)

```mermaid
erDiagram

USERS ||--o{ CHANNELS : owns
CHANNELS ||--o{ VIDEOS : has
VIDEOS ||--o{ METRICS : has
CHANNELS ||--o{ INSIGHTS : generates
INSIGHTS ||--o{ ACTIONS : produces

USERS {
  id
}

CHANNELS {
  id
  user_id
  youtube_id
  refresh_token
}

VIDEOS {
  id
  channel_id
  title
}

METRICS {
  video_id
  views
  date
}

INSIGHTS {
  id
  channel_id
  type
}

ACTIONS {
  id
  insight_id
  action_text
}
```

---

# 🔄 6. Data Flow (End-to-End)

```mermaid
flowchart LR

POLL["Polling (RSS)"]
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

# ⚙️ 7. Processing Strategy

## 🔹 Polling (event detection)

* RSS feeds
* sin OAuth
* cada 10–30 min

## 🔹 Ingestion

* usa OAuth tokens
* guarda datos raw

## 🔹 Preparation

* métricas derivadas
* SQL o batch jobs

## 🔹 Digestion

* genera insights + actions

---

# ⚡ 8. Orchestration Model

## Control Plane (Lightweight)

* DB como source of truth
* scheduler simple
* jobs table

```text
channels → next_check_at → worker → execution
```

---

## Triggers

* Schedule (base)
* On-demand (user-driven)
* Event-driven (nuevo vídeo)

---

# 🔐 9. Auth & Multi-tenancy

* OAuth por canal (no por usuario)
* multi-channel por usuario
* aislamiento vía `user_id` + `channel_id`

---

# 💸 10. Infra Strategy

## V1

* Postgres
* Spring Boot services
* Serverless workers
* sin Kafka
* sin Kubernetes

---

## V1+

* Redis (cache / queue)
* separación de microservicios
* notificaciones
* experimentación

---

# 🚀 11. Evolution Path

## V0.5

* ingestion básica
* scoring simple
* actions básicas

## V1

* insights completos
* cards
* comparativas
* queries limitadas

## V1+

* microservicios separados
* analytics avanzado
* sistema de experimentación

---

# 🧠 12. Key Architectural Insights

* Workers generan valor → App lo convierte en producto
* Serverless ejecuta → backend decide
* Polling detecta → OAuth extrae valor
* DB = fuente de verdad

---

# ⚠️ 13. Anti-patterns

* ❌ Kafka prematuro
* ❌ Control plane complejo
* ❌ Microservicios excesivos
* ❌ Lógica en lambdas
* ❌ Realtime innecesario

---

# 🎯 14. Mental Model

> **Westats = Decision Engine + Data Pipeline**

---

# 🧩 15. Next Steps

* Definir schema SQL completo
* Definir endpoints (`/dashboard`, `/actions`, `/sync`)
* Implementar worker + scheduler
* Definir primeras reglas de insights/actions

---
