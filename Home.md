Welcome to the elagent wiki!
Welcome to the elagent wiki!
# Initial architecture
<img width="2082" height="1202" alt="image" src="https://github.com/user-attachments/assets/0807ccb0-abc7-4c84-903e-b95da912e86e" />

# Stack

## Backend

### Core platform
- **Java 25**
- **Spring Framework 7**
- **Spring Boot 4**
- **Spring Cloud 2025.1 (Oakwood)**

### API and service layer
- **Spring Web**
- **Spring HTTP Interface Clients** for simple internal synchronous service-to-service calls
- **Spring Cloud Gateway** for edge routing
- **Spring Cloud LoadBalancer** for client-side load balancing
- **Spring Cloud Consul** for service discovery and health registration

### API contract
- **OpenAPI** as the contract source of truth for HTTP APIs
- DTOs generated from OpenAPI specifications
- Contract-first approach for internal and external service interfaces
- Shared API schemas versioned and reviewed as part of normal development flow

### Security
- **Spring Security 7**
- **OAuth 2.1 / OIDC**
- Resource Server for JWT validation
- Token propagation where needed

### Data
- **PostgreSQL** as primary operational database
- **Redis** for cache, deduplication, short-lived coordination, and rate-limit support
- **Object storage** (S3 / MinIO) for workspace artifacts, repo snapshots, and generated outputs
- **Vector store** for embeddings and RAG retrieval

### Async and workflows
- **Kafka** as the event backbone for asynchronous workflows
- Job / workflow state persisted outside Kafka
- Orchestration layer only where multi-step coordination is truly needed

### AI / agent runtime
- **Spring AI** for Java-side AI integration
- Dedicated **LLM broker** service for provider routing, quotas, telemetry, and cost tracking
- Separate worker/runtime model for:
  - workspace preparation
  - indexing
  - agent execution

### Notes
- Prefer **HTTP Interface Clients** over OpenFeign for new code
- Prefer **async messaging** over synchronous chaining for long-running or workflow-driven operations
- Keep execution/runtime capabilities separate from policy/capability grants
- Treat OpenAPI as the boundary contract, not controller code

## Frontend

### Core platform
- **Astro 6**
- **Svelte**
- **Vanilla CSS**
- **Atomic Design** for UI composition

### Frontend architecture
- Astro as the app shell, routing layer, and server-first rendering layer
- Svelte for interactive islands and application-grade UI
- Vanilla CSS with design tokens, utilities, and component-level styling
- Atomic Design structure:
  - Atoms
  - Molecules
  - Organisms
  - Templates
  - Pages

### Styling approach
- CSS custom properties for tokens:
  - color
  - spacing
  - radius
  - typography
  - elevation
- Utility classes only where they reduce repetition
- No framework lock-in for styling
- Strong component contracts and predictable naming

### Recommended frontend structure
- `src/components/atoms`
- `src/components/molecules`
- `src/components/organisms`
- `src/components/templates`
- `src/components/pages`
- `src/styles/tokens.css`
- `src/styles/base.css`
- `src/styles/utilities.css`

### Frontend principles
- Server-first by default
- Hydrate only where interactivity is needed
- Keep Svelte islands focused and composable
- Prefer semantic HTML and CSS over JS-heavy abstractions
- Design system first, page assembly second

## Observability

### Core stack
- **Micrometer**
- **Micrometer Tracing**
- **OpenTelemetry**
- **Prometheus**
- **Grafana**
- Centralized logs

### Observability goals
- Metrics for service health, throughput, latency, and error rates
- Distributed tracing across gateway, services, async workflows, and workers
- Log correlation via trace IDs / correlation IDs
- Dashboard-first visibility for local development and production environments

### Local observability
- Prometheus for metrics scraping
- Grafana for dashboards and local visualization
- Spring Boot Actuator for exposure of health and metrics endpoints

## Testing

### Testing strategy
- Unit tests for domain and application logic
- Integration tests for database, messaging, and service boundaries
- Contract and API-level validation for critical external/internal interfaces
- Smoke, load, and performance testing in CI/CD

### Performance and HTTP testing
- **k6** as the standard suite for:
  - HTTP smoke testing
  - Load testing
  - Performance testing
  - CI/CD execution gates

### Testing principles
- Fast feedback locally
- Repeatable CI/CD execution
- Production-like scenarios for performance-sensitive paths
- Clear thresholds and failure criteria for latency, error rate, and throughput