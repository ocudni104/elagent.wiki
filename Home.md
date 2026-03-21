Welcome to the elagent wiki!

```mermaid
flowchart TB

%% ===== FRONTEND =====
subgraph FE["Frontend Layer"]
    UI["Astro + React (UI)"]
end

%% ===== BFF / GATEWAY =====
subgraph BFF["BFF + Gateway"]
    GW["Spring Cloud Gateway"]
    BFFS["BFF Service (API Aggregation)"]
end

UI --> GW
GW --> BFFS

%% ===== SERVICE DISCOVERY =====
subgraph DISCOVERY["Service Discovery"]
    CONSUL["Consul"]
end

GW --> CONSUL
BFFS --> CONSUL

%% ===== CORE SERVICES =====
subgraph CORE["Core Microservices"]

    APP["App Service (Core Logic)"]
    INSIGHTS["Insights Service"]
    CHANNELS["Channel Service"]
    AUTH["Auth/IDP Service"]

end

BFFS --> APP
BFFS --> CHANNELS
BFFS --> INSIGHTS
BFFS --> AUTH

APP --> CONSUL
INSIGHTS --> CONSUL
CHANNELS --> CONSUL
AUTH --> CONSUL

%% ===== DATA LAYER =====
subgraph DATA["Data Layer"]

    DB[(Postgres)]
    CACHE[(Redis - optional)]

end

APP --> DB
INSIGHTS --> DB
CHANNELS --> DB
AUTH --> DB

APP --> CACHE

%% ===== SERVERLESS =====
subgraph SERVERLESS["Serverless Workers"]

    POLL["Polling Worker (RSS scan)"]
    INGEST["Ingestion Lambda"]
    PREP["Preparation Job"]
    DIGEST["Digestion Lambda"]

end

%% Polling flow
POLL -->|detect new video| INGEST

%% Ingestion flow
INGEST -->|store raw data| DB

%% Preparation
PREP -->|compute metrics| DB

%% Digestion
DIGEST -->|generate insights/actions| DB

%% Triggering
APP -->|trigger async| INGEST
APP -->|trigger async| DIGEST

%% ===== EVENTS (LIGHT) =====
subgraph EVENTS["Event Flow (Lightweight)"]
    JOBS["Jobs Table / Queue"]
end

APP --> JOBS
POLL --> JOBS
JOBS --> INGEST
JOBS --> DIGEST

%% ===== OPTIONAL FUTURE =====
subgraph FUTURE["V1+ / Future"]

    ANALYTICS["Analytics Service"]
    NOTIF["Notification Service"]
    EXPERIMENT["Experimentation Service"]

end

INSIGHTS --> ANALYTICS
APP --> NOTIF
INSIGHTS --> EXPERIMENT
```
