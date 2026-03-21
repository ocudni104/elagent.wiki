Welcome to the elagent wiki!<html><head></head><body><h1>🧠 Westats — Architecture Overview (Extended / Networking-Oriented)</h1><blockquote><p><strong>Objetivo dual</strong></p><ol><li><p>Validar producto (decision engine)</p></li><li><p>Practicar arquitectura real (networking, edge, security, AI)</p></li></ol></blockquote><hr><h1>🎯 1. Principios de Diseño (Actualizados)</h1><ul><li><p><strong>Decision Engine First</strong></p></li><li><p><strong>Edge-aware architecture (Gateway + WAF)</strong></p></li><li><p><strong>Serverless execution, centralized control</strong></p></li><li><p><strong>Microservices where they add learning value</strong></p></li><li><p><strong>AI-ready (LLM + RAG desde diseño, no como parche)</strong></p></li></ul><hr><h1>🌍 2. C4 — System Context (Extended)</h1><pre><code class="language-mermaid">flowchart TB

User["Creator (User)"]

Westats["Westats Platform"]

YouTube["YouTube API"]
LLM["LLM Providers (OpenAI / Local)"]

User --&gt; Westats
Westats --&gt; YouTube
Westats --&gt; LLM
</code></pre><hr><h1>🧱 3. C4 — Container Architecture (Networking + AI)</h1><pre><code class="language-mermaid">flowchart TB

%% ===== EDGE LAYER =====
subgraph EDGE["Edge Layer"]

    WAF["WAF / CDN (Cloudflare / AWS WAF)"]
    GW["Spring Cloud Gateway"]

end

%% ===== FRONTEND =====
subgraph FRONTEND["Frontend"]

    UI["Astro + Svelte/React"]
    BFF["Frontend BFF (Astro server endpoints)"]

end

%% ===== BACKEND =====
subgraph BACKEND["Core Services"]

    APP["App Service (Decision Engine)"]
    CHANNELS["Channel Service"]
    INSIGHTS["Insights Service"]
    AUTH["Auth Service (OAuth / IDP client)"]

end

%% ===== AI LAYER =====
subgraph AI["AI Layer"]

    LLM_SVC["LLM Service"]
    RAG["RAG Service (Embeddings + Retrieval)"]

end

%% ===== WORKERS =====
subgraph WORKERS["Async Processing"]

    POLL["Polling Worker (RSS)"]
    INGEST["Ingestion Lambda"]
    PREP["Preparation Jobs"]
    DIGEST["Digestion Lambda"]

end

%% ===== DATA =====
subgraph DATA["Data Layer"]

    DB[(Postgres)]
    CACHE[(Redis)]
    VDB[(Vector DB - pgvector / Qdrant)]

end

%% ===== EXTERNAL =====
subgraph EXT["External"]

    YT["YouTube API / RSS"]
    LLM_API["LLM Provider API"]

end

%% FLOW
User --&gt; WAF
WAF --&gt; GW

GW --&gt; BFF
BFF --&gt; UI

BFF --&gt; APP
BFF --&gt; CHANNELS
BFF --&gt; INSIGHTS
BFF --&gt; AUTH

AUTH --&gt; EXT

APP --&gt; DB
CHANNELS --&gt; DB
INSIGHTS --&gt; DB

APP --&gt; CACHE

%% AI connections
APP --&gt; LLM_SVC
LLM_SVC --&gt; LLM_API
LLM_SVC --&gt; RAG
RAG --&gt; VDB

%% Workers
POLL --&gt; YT
INGEST --&gt; YT

POLL --&gt; DB
INGEST --&gt; DB
PREP --&gt; DB
DIGEST --&gt; DB

APP --&gt; INGEST
APP --&gt; DIGEST
</code></pre><hr><h1>🧠 4. Edge &amp; Networking Layer</h1><h2>🔹 WAF / CDN</h2><ul><li><p>Cloudflare / AWS WAF</p></li><li><p>Protección:</p><ul><li><p>rate limiting</p></li><li><p>bot filtering</p></li><li><p>caching</p></li></ul></li></ul><h2>🔹 Gateway (Spring Cloud Gateway)</h2><ul><li><p>routing central</p></li><li><p>auth forwarding</p></li><li><p>observabilidad (logs, tracing)</p></li></ul><hr><h2>🔹 BFF (Frontend-coupled)</h2><p>✔ Correcto:</p><blockquote><p><strong>El BFF está acoplado al frontend (Astro)</strong></p></blockquote><ul><li><p>vive en el mismo runtime o cerca</p></li><li><p>adapta datos al UI</p></li><li><p>gestiona sesión</p></li></ul><hr><h2>🔥 Flujo real</h2><pre><code class="language-text">User → WAF → Gateway → BFF → Backend services
</code></pre><hr><h1>🔐 5. Auth &amp; IDP Flow</h1><pre><code class="language-text">Frontend → BFF → Gateway → Auth Service → IDP (Google)
</code></pre><ul><li><p>OAuth tokens almacenados en backend</p></li><li><p>nunca en frontend</p></li><li><p>por canal, no por usuario</p></li></ul><hr><h1>🧠 6. AI Layer (LLM + RAG)</h1><h2>🔹 LLM Service</h2><p>Responsabilidad:</p><ul><li><p>generar summaries</p></li><li><p>explicar insights</p></li><li><p>responder queries</p></li></ul><hr><h2>🔹 RAG Service</h2><p>Responsabilidad:</p><ul><li><p>contexto histórico del canal</p></li><li><p>embeddings de:</p><ul><li><p>vídeos</p></li><li><p>insights</p></li><li><p>patrones</p></li></ul></li></ul><hr><h2>Flujo:</h2><pre><code class="language-text">App → LLM Service → RAG → Vector DB → contexto → LLM
</code></pre><hr><h2>🔥 Casos de uso</h2><ul><li><p>“¿por qué mis vídeos bajan?”</p></li><li><p>“qué tienen en común mis top vídeos”</p></li><li><p>generación de summaries</p></li></ul><hr><h1>🧱 7. Workers (Data Pipeline)</h1><h2>Flujo completo</h2><pre><code class="language-mermaid">flowchart LR

POLL --&gt; INGEST
INGEST --&gt; PREP
PREP --&gt; DIGEST
DIGEST --&gt; DB
</code></pre><hr><h2>Responsabilidades</h2>
Worker | Función
-- | --
Polling | detectar vídeos
Ingestion | traer datos
Preparation | métricas base
Digestion | insights/actions

<hr><h1>🗃️ 8. Data Layer (Extended)</h1><ul><li><p>Postgres → source of truth</p></li><li><p>Redis → cache / queue ligera</p></li><li><p>Vector DB → RAG</p></li></ul><hr><h1>⚙️ 9. Orchestration Model</h1><h2>Lightweight Control Plane</h2><ul><li><p>scheduler en App</p></li><li><p>DB-driven jobs</p></li></ul><pre><code class="language-text">channels → next_check_at → execution
</code></pre><hr><h2>Triggers</h2><ul><li><p>cron (base)</p></li><li><p>user-trigger</p></li><li><p>event-driven (nuevo vídeo)</p></li></ul><hr><h1>🧠 10. Microservices Strategy</h1><h2>V1</h2><ul><li><p>App Service (core)</p></li><li><p>Channel Service</p></li><li><p>Auth Service</p></li></ul><hr><h2>V1+</h2><ul><li><p>Insights Service separado</p></li><li><p>LLM Service</p></li><li><p>RAG Service</p></li><li><p>Notification Service</p></li></ul><hr><h1>💸 11. Infra Strategy</h1><h2>Inicial</h2><ul><li><p>VPS / Fly.io / Render</p></li><li><p>serverless para workers</p></li><li><p>sin Kubernetes</p></li></ul><hr><h2>Evolución</h2><ul><li><p>Redis streams</p></li><li><p>separación servicios</p></li><li><p>autoscaling</p></li></ul><hr><h1>🧠 12. Key Architectural Insights</h1><ul><li><p>Edge layer introduce seguridad y práctica real</p></li><li><p>BFF está acoplado al frontend ✔</p></li><li><p>Gateway separa concerns de routing ✔</p></li><li><p>LLM no sustituye lógica → la complementa</p></li><li><p>RAG añade contexto diferencial</p></li></ul><hr><h1>⚠️ 13. Anti-patterns</h1><ul><li><p>❌ LLM como core (sin heurísticas)</p></li><li><p>❌ pipelines distribuidos complejos</p></li><li><p>❌ Webhooks sin fallback</p></li><li><p>❌ lógica en lambdas</p></li><li><p>❌ microservicios prematuros</p></li></ul><hr><h1>🎯 14. Mental Model Final</h1><blockquote><p><strong>Westats = Data Pipeline + Decision Engine + AI Layer + Edge Control</strong></p></blockquote><hr><h1>🚀 15. Next Steps</h1><ul><li><p>definir esquema de embeddings (RAG)</p></li><li><p>diseñar endpoints LLM (<code inline="">/ask</code>, <code inline="">/summary</code>)</p></li><li><p>definir reglas heurísticas base</p></li><li><p>implementar scheduler + polling</p></li></ul><hr></body></html>