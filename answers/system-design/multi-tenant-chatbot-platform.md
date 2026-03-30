# Design a Multi-Tenant AI Chatbot Platform

## Overview

A multi-tenant AI chatbot platform lets organizations ("tenants") deploy white-labeled, customized AI assistants without building the underlying infrastructure themselves. Each tenant configures their own system prompt or fine-tuned model, connects their own knowledge base, sets their branding, and manages their users — while the platform operator handles the underlying LLM inference, scaling, data storage, and reliability. A typical request flows like this: a user interacts with a chat widget embedded in a tenant's product, the request arrives at the platform API gateway, the gateway identifies the tenant from the API key, loads the tenant's configuration (system prompt, model variant, rate limits), fetches or creates the user's session, retrieves relevant context from the tenant's knowledge base, forwards the assembled prompt to the LLM, and streams the response back. Every tenant's data, rate limits, and model configuration is isolated from every other tenant — a poorly-behaving tenant cannot degrade another tenant's experience, and a tenant's users cannot access another tenant's knowledge base.

---

## Requirements

### Functional

The platform lets tenants deploy AI chatbots with custom personas and system prompts. Tenants can optionally provide their own knowledge base (documents, product catalogs, FAQs) that the chatbot retrieves from when answering questions. Tenants can configure white-label branding (custom domain, colors, logo, bot name) for the embedded chat widget. Each tenant has its own user management — their end users authenticate through the tenant's identity system, not the platform's. Tenants on premium tiers can fine-tune or adapt a base model with their own training data. The platform bills tenants per token (or per conversation), tracks usage per tenant, and enforces usage limits. An onboarding API lets tenants provision their environment programmatically without manual platform operator involvement. Tenants can choose between shared infrastructure (default, multi-tenant LLM cluster) and dedicated infrastructure (isolated GPU instance, for tenants with data residency or performance isolation requirements).

### Non-Functional

Tenant data isolation must be enforced at every layer — a bug in one tenant's pipeline must not expose data to another tenant. Rate limits are enforced per tenant so one tenant's traffic burst cannot affect another tenant's response times. The platform must scale to thousands of tenants, each with their own configuration and knowledge base, without operational overhead growing linearly with tenant count. Tenant configuration changes (system prompt update, model swap, knowledge base update) must take effect within 60 seconds without service restart. The platform must support multi-region deployments for tenants with data residency requirements in different geographies.

---

## High-Level Architecture

```
  Tenant A's users          Tenant B's users
  (custom domain A)         (custom domain B)
          │                         │
          ▼                         ▼
    API Gateway (multi-tenant routing by API key / domain)
          │
          ▼
  ┌───────────────────────────────────────────────┐
  │              Platform Core                     │
  │                                               │
  │  Tenant Config Service     Session Manager    │
  │  (system prompts, models,  (per tenant,       │
  │   rate limits, branding)    per user)         │
  │                                               │
  │  Retrieval Service         Billing Engine     │
  │  (per-tenant vector        (token counting,   │
  │   namespaces)              quota enforcement) │
  └───────────────────────────────────────────────┘
          │
          ▼
  ┌───────────────────────────────────────────────┐
  │           Inference Tier                      │
  │                                               │
  │  Shared LLM Cluster        Dedicated Tenant   │
  │  (standard + pro tenants)  Instances          │
  │  (vLLM, GPU pool)          (enterprise tier)  │
  └───────────────────────────────────────────────┘
          │
          ▼
  ┌───────────────────────────────────────────────┐
  │           Storage Layer                       │
  │                                               │
  │  PostgreSQL   Redis      Qdrant               │
  │  (tenants,    (sessions, (per-tenant          │
  │   billing)    config     namespaces)          │
  │               cache)                          │
  └───────────────────────────────────────────────┘
```

---

## Key Components

**Tenant Config Service** is the source of truth for every tenant's configuration: system prompt, model selection, retrieval settings (whether knowledge base retrieval is enabled, how many chunks to retrieve, which collection to query), rate limit tier, white-label settings (domain, branding), and infrastructure tier (shared or dedicated). Configuration is stored in PostgreSQL and heavily cached in Redis — every incoming request reads the tenant configuration, so it must be sub-millisecond. The cache TTL is 60 seconds, and a pub/sub invalidation fires immediately when a tenant updates their configuration through the admin dashboard. This ensures configuration changes propagate to all platform instances within seconds, not minutes.

**Tenant Isolation Enforcer** is not a single service but a cross-cutting concern implemented at every layer where tenant data could mix. At the database layer, every PostgreSQL query and every vector store query includes a `tenant_id` predicate — there is no path by which a query for tenant A can return tenant B's data. Vector namespaces in Qdrant are per-tenant, meaning tenant A's knowledge base vectors are in a completely separate namespace from tenant B's. Redis keys are namespaced by tenant ID. At the inference layer, the LLM request for tenant A never contains tenant B's conversation history or system prompt. This is enforced by the session manager, which always validates that a session belongs to the tenant making the request before loading it.

**Onboarding Service** provides a programmatic API for tenant self-service. When a new tenant signs up, the onboarding service provisions their environment: creates the tenant record in PostgreSQL, creates a Qdrant namespace for their knowledge base, generates and stores their API key, and initializes their billing account. The entire onboarding flow completes in under 30 seconds and requires no manual intervention from platform operators. Tenants who want to upload an initial knowledge base during onboarding can do so as part of the onboarding API call — the onboarding service accepts a set of document URLs or file uploads and enqueues an ingestion job that runs asynchronously, with the tenant notified via webhook when ingestion completes.

**Knowledge Base Service** manages per-tenant document ingestion and retrieval. Each tenant's documents are indexed into their dedicated Qdrant namespace, with no possibility of cross-tenant retrieval. The service handles the full ingestion pipeline: parsing, chunking, embedding, and upserting into the tenant's namespace. At query time, it retrieves the most relevant chunks from the tenant's namespace using the same tenant-scoped query. The isolation guarantee here is architectural: Qdrant namespaces are enforced at the client SDK level, and the Knowledge Base Service never constructs a query without a namespace parameter derived from the authenticated tenant ID — there is no untrusted input that controls which namespace is searched.

**Billing Engine** tracks token consumption per tenant in real time and enforces usage limits. Every LLM response includes the token count in the response metadata. The billing engine atomically increments the tenant's monthly token counter in Redis on every request completion. When a tenant approaches their limit (80%, 95%), alert webhooks fire. When the limit is hit, subsequent requests return `402 Payment Required` until the tenant upgrades or the billing period resets. For enterprise tenants on committed contracts, the billing engine tracks usage against the committed amount and calculates overage charges. Usage data is streamed to ClickHouse for billing reports and invoicing.

**White-Label Service** manages the branding layer. Each tenant has a configuration record: bot name, custom domain, CSS color palette, logo URL, chat widget position, and welcome message. The platform serves a JavaScript widget snippet that tenants embed in their product. The widget script is parameterized by the tenant's API key — when it loads, it fetches the tenant's branding configuration and renders the chat UI with the tenant's branding rather than the platform's. Custom domains are supported via a wildcard TLS certificate (or tenant-specific certificates via Let's Encrypt) and CNAME DNS records that point to the platform's load balancer with a tenant routing header.

---

## Data Flow

1. A user interacts with the embedded chat widget on a tenant's website. The widget sends a POST to the platform API with the tenant's API key in the Authorization header.
2. The API gateway validates the API key and extracts the tenant ID. Invalid or revoked keys return 401 immediately.
3. The Tenant Config Service loads the tenant's configuration from the Redis cache (or falls back to PostgreSQL on a cache miss). This includes the system prompt, model selection, retrieval settings, and rate limit tier.
4. Rate limit check: the billing engine checks both the per-second rate limit (burst protection) and the monthly token quota (hard budget) from Redis. If either is exceeded, return 429 or 402 accordingly.
5. The session manager loads or creates the user's session within the tenant's session namespace. User sessions are scoped to both the tenant ID and the user ID — the same user ID in two different tenants produces completely separate sessions.
6. If knowledge base retrieval is enabled for this tenant, the Knowledge Base Service embeds the user's query and retrieves the top-K relevant chunks from the tenant's Qdrant namespace.
7. The prompt assembler constructs the full prompt: the tenant's system prompt, retrieved knowledge base chunks, conversation history from the session, and the user's message.
8. The request is routed to either the shared LLM cluster (standard and pro tenants) or the tenant's dedicated instance (enterprise tenants). The routing decision is made by reading the tenant's infrastructure tier from the configuration.
9. The LLM generates a response. Token counts (input + output) are recorded.
10. The response streams back to the user via SSE. Asynchronously: the turn is appended to the session, the billing counter is incremented, and the response is logged to the audit store.

---

## Workflow Orchestration

Tenant onboarding is a multi-step workflow that must complete reliably even if individual steps fail. Creating the tenant record, provisioning the vector namespace, generating the API key, and initializing the billing account are independent steps that need coordination. A simple saga pattern works well here: the onboarding service maintains a state machine per onboarding request, and each step is idempotent so it can be safely retried on failure. If the Qdrant namespace creation fails after the PostgreSQL record was created, the retry simply attempts namespace creation again without duplicating the PostgreSQL record. The onboarding saga completes when all steps succeed and sends a provisioning-complete webhook to the tenant's registered webhook URL.

Knowledge base ingestion for each tenant runs as an async pipeline that is the same architecture as any RAG ingestion pipeline, just scoped to the tenant. Ingestion jobs are keyed by tenant ID and document ID, and the pipeline is idempotent — re-ingesting a document that already exists updates the vectors rather than duplicating them. For tenants who upload many documents simultaneously (initial setup), the ingestion queue fans out to a pool of workers, and the tenant is notified via webhook as each document completes rather than waiting for the entire batch.

Fine-tuning jobs for tenants on the enterprise tier are longer-running workflows orchestrated by a separate ML pipeline (Kubeflow Pipelines or SageMaker). The fine-tuning workflow takes the tenant's training data, runs a fine-tuning job on the base model, evaluates the result against a validation set, and deploys the fine-tuned model to a model registry keyed to the tenant. The tenant's configuration is then updated to point to their fine-tuned model. Rollback is supported by keeping the previous model version in the registry — if the fine-tuned model performs worse, the tenant can revert via the admin dashboard.

---

## Database Design

The platform needs a storage architecture that provides strong tenant isolation while sharing infrastructure efficiently across tenants.

**PostgreSQL** is the source of truth for all platform metadata: the tenant registry (tenant ID, name, contact, tier, API keys, billing configuration, white-label settings, system prompt, model configuration, retrieval settings), user records per tenant (user ID within the tenant's namespace, account status, created date), billing records (monthly usage per tenant, invoice history, committed contract amounts), and the audit log (every request, tenant ID, user ID, token counts, model used, timestamp). Row-level security (RLS) in PostgreSQL enforces tenant isolation at the database layer — every table that contains tenant-scoped data has a `tenant_id` column with RLS policies that prevent any query from reading rows outside the currently authenticated tenant's scope. This means that even if an application-level bug constructs a query without a `tenant_id` WHERE clause, the database still enforces isolation.

**Qdrant** is the vector store for tenant knowledge bases. Each tenant's documents live in a dedicated Qdrant collection (namespace) with no shared collections across tenants. Collection names are derived deterministically from the tenant ID (`kb_{tenant_id}`) so there is no lookup needed to find the tenant's collection — it is computed from the tenant ID directly. At millions of total vectors across all tenants, Qdrant's collection-level isolation means no cross-tenant retrieval is possible even under adversarial conditions. Tenants on the enterprise tier can optionally have their Qdrant collections in a dedicated Qdrant cluster rather than the shared cluster, providing both isolation and performance guarantees.

**Redis** is the hot-path cache for tenant configuration, session state, rate limit counters, and billing counters. Every Redis key is namespaced by tenant ID: `tenant:{tenant_id}:config`, `session:{tenant_id}:{user_id}:{session_id}`, `ratelimit:{tenant_id}:second`, `billing:{tenant_id}:tokens_month`. This namespacing ensures that even in the case of a Redis key collision (astronomically unlikely with UUID-based tenant IDs), data from two tenants cannot mix. Redis Cluster is used in production, with the tenant ID as the natural sharding key — all keys for a given tenant hash to the same cluster shard, which means tenant-level operations (load config + check rate limit + load session) are always served from the same shard without cross-shard coordination.

**MongoDB** (or DynamoDB) stores persistent conversation histories per tenant and per user. The document model is a natural fit for conversation history — a document per session containing an array of variable-length turns, each with role, content, token counts, retrieved chunk IDs, and timestamp. The schema is tenant-aware: all documents have a `tenant_id` field, and MongoDB's multi-tenancy support (shared cluster with tenant-level filtering, or separate databases per tenant for enterprise) provides the isolation level appropriate to the tier. For enterprise tenants with strong isolation requirements, separate databases per tenant with separate credentials are the right configuration.

---

## Caching Strategy

Tenant configuration is the most cache-critical data in the system. It is read on every request (to get the system prompt, model, and retrieval settings) but changes infrequently (tenants update their system prompt occasionally). A Redis cache of the full tenant config object with a 60-second TTL and immediate invalidation on updates gives sub-millisecond config reads on the hot path while keeping the cache fresh within a minute of any change. The invalidation is implemented via Redis pub/sub: when an admin updates a tenant's configuration in PostgreSQL, the admin service publishes a `config:updated:{tenant_id}` message to a Redis channel that all platform instances subscribe to, causing them to delete the cached config for that tenant. The TTL provides a safety net for cases where the pub/sub message is dropped.

Session caching follows the same hot/cold two-tier pattern as other RAG systems: Redis holds active sessions with a 30-minute sliding TTL, and MongoDB holds the permanent conversation history. The key difference in a multi-tenant system is that session keys include both the tenant ID and the user ID — `session:{tenant_id}:{user_id}:{session_id}` — ensuring session data can never be accessed across tenant boundaries even if the session lookup logic has a bug.

Knowledge base retrieval results are cacheable for frequently asked questions within a tenant's knowledge base. A semantic cache per tenant (scoped to the tenant's vector namespace) catches repeated or near-identical questions and returns cached responses, reducing both vector search load and LLM inference cost. The cache key includes the tenant ID so cached results from one tenant cannot be served to another. TTL is configured per tenant based on how frequently their knowledge base changes — a tenant with a static FAQ can use a 24-hour TTL, while a tenant with live product data might use a 5-minute TTL.

---

## Session Management

Session management in a multi-tenant platform must enforce tenant isolation at every step. A user's session in tenant A must never be accessible in the context of tenant B, even if the platform shares a single Redis cluster across tenants.

When a user first messages a chatbot, the session manager creates a new session scoped to `{tenant_id, user_id}`. If the tenant supports anonymous users (no login required), the user ID is derived from a first-party cookie on the tenant's domain. If the tenant requires authentication, the user ID comes from the tenant's identity token, which the platform validates against the tenant's configured identity provider (the tenant registers their OIDC/SAML provider with the platform during onboarding). The platform never stores tenant user passwords or manages tenant user identity — it only validates tokens from the tenant's identity system.

Session isolation is enforced structurally: the `tenant_id` is always derived from the API key (never from user-supplied input), and the session lookup always takes `{tenant_id, user_id, session_id}` as the key. There is no code path by which supplying a session ID belonging to another tenant's user would successfully return that session — the tenant ID from the API key and the tenant ID embedded in the session key must match, and a mismatch returns 404 rather than a cross-tenant session.

For enterprise tenants with strict data isolation requirements, session data is stored in a dedicated Redis instance (not the shared cluster) and a dedicated MongoDB database. This ensures that even an infrastructure-level failure or security event affecting the shared infrastructure cannot expose enterprise tenant session data.

---

## Flow Diagrams

### Multi-Tenant Request Flow

```mermaid
flowchart TD
    A([User sends message\nin tenant's chat widget]) --> B[API Gateway\nExtract API key from Authorization\nRoute to platform by custom domain or key]
    B --> C[API Key Validation\nRedis lookup: key → tenant_id, tier, status]
    C --> D{Key valid?}
    D -->|Invalid or revoked| E([Return 401])
    D -->|Valid| F[Load Tenant Config\nRedis cache: tenant_id → config\nFallback: PostgreSQL + cache write]

    F --> G[Rate Limit Check\nPer-second: Redis counter tenant_id\nMonthly quota: Redis billing counter]
    G --> H{Rate limits OK?}
    H -->|Per-second exceeded| I([Return 429 with Retry-After])
    H -->|Monthly quota exceeded| J([Return 402 Payment Required\nUpgrade plan or wait for reset])
    H -->|OK| K[Load Session\nRedis: session tenant_id + user_id + session_id\nFallback: MongoDB]

    K --> L{Knowledge base\nretrieval enabled?}
    L -->|Yes| M[Knowledge Base Service\nEmbed query\nSearch Qdrant namespace: kb_tenant_id\nReturn top-K chunks]
    L -->|No| N[Skip retrieval]
    M --> O[Assemble Prompt\nTenant system prompt\n+ retrieved chunks\n+ conversation history\n+ user message]
    N --> O

    O --> P{Tenant infrastructure tier?}
    P -->|Shared LLM pool\nstandard + pro| Q[Route to shared vLLM cluster\nRequest tagged with tenant_id\nfor cost attribution]
    P -->|Dedicated\nenterprise tier| R[Route to tenant's\ndedicated GPU instance]

    Q --> S[LLM generates response\nToken counts recorded]
    R --> S

    S --> T[Stream response via SSE\nto user]
    T --> U[Async post-processing:\nAppend turn to session Redis + MongoDB\nIncrement billing counter\nWrite audit log entry]
    U --> V([User sees response])
```

---

### Tenant Onboarding Flow

```mermaid
flowchart TD
    A([New tenant submits\nonboarding API request]) --> B[Validate registration data\ncompany name, email, plan tier\npayment info]
    B --> C{Valid registration?}
    C -->|No| D([Return 400 with validation errors])
    C -->|Yes| E[Create tenant record in PostgreSQL\ntenant_id = new UUID\nstatus = provisioning]

    E --> F[Generate API key\nStore hashed in PostgreSQL\nReturn plaintext once - never again]
    F --> G[Provision Qdrant namespace\ncollection: kb_tenant_id\ncreate with appropriate shard count for tier]
    G --> H{Qdrant provisioning OK?}
    H -->|Failed| I[Retry up to 3 times\nif all fail: mark tenant status = failed\nalert platform ops]
    I --> H
    H -->|Success| J[Initialize billing account\nset tier limits in Redis\nset monthly quota counter to 0]

    J --> K[Initialize Redis config cache\npopulate with defaults + submitted config]
    K --> L[Update tenant status = active\nin PostgreSQL]
    L --> M{Initial documents provided\nin onboarding request?}
    M -->|Yes| N[Enqueue knowledge base\ningestion jobs for each document\nwith tenant_id + webhook URL]
    N --> O[Fire provisioning-complete webhook\nto tenant's registered endpoint\ninclude API key + chat widget snippet]
    M -->|No| O
    O --> P([Tenant environment ready\ntypically < 30 seconds])
```

---

### Per-Tenant Fine-Tuning Flow

```mermaid
flowchart TD
    A([Tenant uploads training data\nvia Admin API]) --> B[Validate training data format\nCheck tenant tier: enterprise only\nCheck data size limits]
    B --> C{Validation pass?}
    C -->|No| D([Return 400 with reason])
    C -->|Yes| E[Store training data\nin tenant-isolated S3 prefix:\ntraining-data-tenant_id]
    E --> F[Create fine-tuning job record\nPostgreSQL: job_id, tenant_id,\nstatus = queued, created_at]

    F --> G[Fine-tuning pipeline\nKubeflow / SageMaker]
    G --> H[Load base model + tenant training data\nRun fine-tuning with LoRA adapter\nIsolated compute: tenant data never\nmixed with other tenants]
    H --> I[Evaluate fine-tuned model\non held-out validation set]
    I --> J{Evaluation pass?\nquality > threshold vs base?}
    J -->|Fail| K[Notify tenant via webhook:\nfine-tuning failed quality gate\nrefund token cost]
    K --> L([Done])
    J -->|Pass| M[Register model artifact\nin model registry:\nmodel_id keyed to tenant_id]

    M --> N[Update tenant config\nmodel = fine-tuned model_id\nstatus = deployed]
    N --> O[Warm up dedicated instance\nwith new model weights]
    O --> P[Fire webhook: fine-tuning complete\nmodel now active]
    P --> Q([Tenant chatbot now uses\ncustom fine-tuned model])
```

---

## API Design

The platform has four API layers: the external chat API used by end users of tenant chatbots, the tenant admin API used by tenants to configure their environment, an internal service API used within the platform, and the MCP server interface for tool integrations.

### 1. External Chat API (End-User Facing, Per-Tenant)

End users interact with this API through the embedded widget. Requests are authenticated by the tenant's API key plus an optional user identity token.

**Chat Completions**

```
POST /v1/chat
Authorization: Bearer <tenant-api-key>
Headers:  x-user-id (optional, from tenant's identity system)
Body:    { session_id?, message, stream: true }
Returns: SSE stream
  event: token    data: { token: "..." }
  event: done     data: { session_id, message_id, usage: { input_tokens, output_tokens } }
```

The response returns the `session_id` on first interaction so subsequent messages can reference the same session. Token counts in the `done` event are used by the tenant to show users their usage if desired, and are recorded by the billing engine.

```
GET  /v1/sessions/{session_id}         — load conversation history for a session
POST /v1/sessions                      — create a new session explicitly
DEL  /v1/sessions/{session_id}         — delete session (user GDPR erasure)
```

### 2. Tenant Admin API

Tenants use this API to manage their configuration. Requires a higher-privilege admin API key.

```
GET  /admin/v1/config                  — get current configuration
PUT  /admin/v1/config/system-prompt    — update system prompt (takes effect within 60s)
PUT  /admin/v1/config/model            — change base model or fine-tuned model
PUT  /admin/v1/config/retrieval        — enable/disable knowledge base retrieval, tune top-K
PUT  /admin/v1/config/branding         — update white-label settings

POST /admin/v1/knowledge-base/ingest
Body:    { documents: [{ url?, content?, filename? }] }
Returns: { job_id, status: "queued" }

GET  /admin/v1/knowledge-base/status/{job_id}   — poll ingestion status

POST /admin/v1/fine-tuning/jobs
Body:    { training_data_url, validation_split, epochs, learning_rate }
Returns: { job_id, status: "queued", estimated_completion: timestamp }

GET  /admin/v1/usage
Params:  start_date, end_date, group_by: "day"|"user"
Returns: { usage: [{ period, input_tokens, output_tokens, conversations, cost_usd }] }

GET  /admin/v1/analytics/conversations
Params:  date_range, page
Returns: { conversations: [{ session_id, user_id, turns, topics, feedback_score }] }
```

### 3. Internal Platform API

These endpoints are within the private VPC, authenticated via service tokens.

**Tenant Config Service**

```
GET  /internal/v1/tenants/{tenant_id}/config
Returns: { system_prompt, model, retrieval_config, rate_limits, tier }
```

**Knowledge Base Service**

```
POST /internal/v1/kb/query
Body:    { tenant_id, query_embedding, top_k }
Returns: { chunks: [{ chunk_id, text, source, score }] }
```

**Billing Engine**

```
POST /internal/v1/billing/record
Body:    { tenant_id, user_id, session_id, input_tokens, output_tokens, model }
Returns: { recorded: true, quota_remaining: int }
```

### 4. MCP Server Interface

The platform exposes an MCP server so enterprise tenants can register custom tools that their chatbot can call. The MCP server is per-tenant — tenant A's tool registrations are not visible to tenant B's chatbot.

```
GET  /mcp/v1/{tenant_id}/tools          — list tenant's registered tools and schemas
POST /mcp/v1/{tenant_id}/tools/call
Body:    { name, arguments: {} }
Returns: { content: [{ type: "text", text: "..." }] }
```

Enterprise tenants register tool webhooks (URLs to their own APIs) via the admin API. When the chatbot emits a tool call, the platform calls the tenant's webhook and feeds the response back into the conversation. The tenant's tools can be anything — CRM lookups, order status APIs, live data feeds — without the platform needing to know their implementation.

### Keeping Latency Low

The tenant config load is the first thing that happens on every request, so its latency directly affects time-to-first-token. With the configuration cached in Redis, this is a single sub-millisecond hash get. The rate limit check is two atomic increments in Redis — also sub-millisecond. The session load is a Redis get with a MongoDB fallback for cold sessions. Parallelizing the session load with the knowledge base query embedding (both can start before the config is fully loaded) shaves meaningful milliseconds off the critical path. The goal is to have the fully assembled prompt ready to submit to the LLM within 100-150ms of the request arriving.

---

## API Gateway & Load Balancing

The API gateway handles multi-tenant routing in addition to the standard TLS termination, rate limiting, and circuit breaking. The routing decision — which tenant is this request for? — happens at the gateway via two mechanisms: API key inspection (the tenant API key directly encodes the tenant ID prefix) and custom domain routing (requests arriving at `tenant-a.chat.platform.com` are routed to the platform with tenant A's routing header appended). The application servers never need to extract tenant identity from the URL or domain — they trust the `x-tenant-id` header set by the gateway.

Per-tenant rate limiting at the gateway enforces burst protection independently for each tenant using a token bucket in Redis keyed by tenant ID. Tenant A's rate limit exhaustion results in 429s for tenant A's users — tenant B's requests proceed normally. This is the critical isolation property at the network layer. Global rate limiting (protecting the platform from any single badly-behaved tenant) applies on top of per-tenant limits as a second layer.

TLS termination is more complex in a multi-tenant system because tenants want their own custom domains (e.g., `chat.acme-corp.com`) to appear as the origin rather than the platform's domain. The platform manages TLS certificates for tenant custom domains using Let's Encrypt with cert-manager and a wildcard DNS configuration. Tenants configure a CNAME from their custom domain to the platform's gateway endpoint and provide the domain to the platform via the admin API. Cert-manager automatically provisions and renews the certificate for the tenant's domain. TLS 1.3 is enforced for all connections; session resumption via session tickets ensures returning users on a tenant's domain pay zero additional TLS overhead after their first connection. Certificate expiry monitoring covers all tenant custom domains with alerts at 30, 14, and 7 days before expiry.

Circuit breakers are configured per downstream component — the shared LLM cluster, each dedicated tenant LLM instance, the knowledge base service, and the billing engine. If the shared LLM cluster's circuit opens, shared-tier tenants receive graceful degradation (cached responses where possible, a queue with estimated wait time displayed to users). Dedicated enterprise tenant instances have their own circuit breakers independent of the shared cluster — an issue with the shared cluster does not affect dedicated-tier tenants at all.

---

## Key Design Decisions & Trade-offs

**Shared infrastructure versus per-tenant infrastructure.** The fundamental multi-tenancy trade-off: shared infrastructure is more cost-efficient (one LLM cluster serves thousands of tenants), but creates blast radius concerns (a shared cluster degradation affects all tenants simultaneously) and makes strict data isolation harder to guarantee. Dedicated infrastructure eliminates blast radius and provides compliance-friendly isolation at the cost of significantly higher per-tenant compute cost. The tiered approach — shared for standard and pro, dedicated for enterprise — aligns the isolation level with the isolation requirement (and willingness to pay). The architecture must keep the shared and dedicated paths as identical as possible so the shared path is not architecturally inferior; it just runs on shared hardware.

**Tenant data isolation at multiple layers.** Relying on a single isolation mechanism (e.g., only filtering by tenant_id in application code) creates a single point of failure for tenant isolation. The defense-in-depth approach — RLS in PostgreSQL, separate Qdrant namespaces, tenant-namespaced Redis keys, API key binding to tenant ID at the gateway — means a bug in any single layer is insufficient to compromise isolation. An application-level bug that accidentally omits the tenant_id filter in a PostgreSQL query is caught by RLS. An application-level bug that accidentally uses the wrong Qdrant collection name would still be bound to a collection that encodes the tenant ID in its name. The layers are redundant by design.

**System prompt as the primary customization mechanism versus fine-tuning.** System prompts are cheaper, faster to iterate on, and available to all tenants — they require no ML infrastructure. Fine-tuning produces a model that has genuinely internalized the tenant's domain, writing style, or specialized knowledge in a way that a system prompt cannot replicate. But fine-tuning requires compute, time (hours to days per fine-tuning run), labeled training data (which most tenants do not have), and careful evaluation. The right architecture makes both available: system prompts for all tenants as the default, fine-tuning as a premium option for tenants who have the data and the use case to justify it. LoRA (Low-Rank Adaptation) fine-tuning is the right approach — it produces adapter weights (tens to hundreds of MB) rather than full model copies (tens of GB), which makes per-tenant fine-tuned models economically feasible to store and serve.

**Per-tenant LoRA adapters versus separate model instances.** If fine-tuning is implemented as LoRA, the serving question is whether to load adapters dynamically at request time or to spin up a separate model instance per fine-tuned tenant. Dynamic adapter loading (LoRA fusion at request time) allows a single GPU to serve multiple fine-tuned tenants by swapping adapters between requests — resource-efficient but adds latency for the adapter load step. Separate model instances eliminate the adapter swap latency and provide stronger isolation, but cost significantly more. The right answer depends on volume: below a request threshold, dynamic adapters are cost-efficient; above it, dedicated instances are justified. The platform can offer both and let tenants choose.

**Billing based on tokens versus conversations versus users.** Token-based billing (per input + output token) most accurately reflects the platform's cost structure and is most transparent for tenants running analytical workloads or summarization tasks with variable response lengths. Conversation-based billing (per conversation started) is simpler for tenants to reason about but creates perverse incentives (discourages use of the system). User-seat billing is familiar from traditional SaaS but disconnected from actual AI compute costs. Token-based billing with a monthly tier-based cap is the right model — it reflects costs accurately, allows tenants to budget, and has a clear overage model.

**Multi-region deployment for data residency.** Some enterprise tenants will have legal requirements that their conversation data and knowledge base must reside in a specific geographic region (EU, Australia, etc.). The architecture supports this by deploying the full platform stack (API gateway, LLM inference, Qdrant, PostgreSQL, Redis, MongoDB) in each required region and routing tenant traffic to their designated region at the DNS level. Control plane operations (billing, tenant registry) can be in a primary region with replication to other regions for read access. This means the platform operator commits to operating N independent regional deployments, which is operationally heavier but necessary for enterprise sales in regulated markets.

---

## Failure Modes & Mitigations

**Shared LLM cluster degradation affecting all tenants.** This is the most impactful failure mode for the shared-tier architecture. Mitigation: multiple LLM cluster nodes behind a load balancer with circuit breakers per node. Semantic caching reduces the fraction of traffic that actually hits the LLM cluster. For degraded-mode operation, the platform can surface a wait time estimate to users rather than erroring immediately. Enterprise tenants on dedicated instances are unaffected by shared cluster issues.

**Tenant configuration cache staleness.** If the Redis pub/sub invalidation message is dropped during a high-load period, some gateway instances may serve requests with a stale system prompt for up to 60 seconds (the TTL). This is acceptable for most configuration changes but problematic for emergency prompt changes (e.g., removing harmful content from a system prompt). Mitigation: for urgent configuration updates, the admin API supports a `force_immediate` flag that both writes to PostgreSQL and waits for confirmation that all known gateway instances have invalidated their cache before returning.

**Qdrant namespace collision across tenants.** If two tenants are assigned the same Qdrant collection name (due to a UUID collision — astronomically unlikely — or a software bug), one tenant's documents could appear in another tenant's search results. Mitigation: collection names are derived as `kb_{UUID_tenant_id}` where the UUID has 128 bits of entropy, making collision negligible. At creation, the service checks for an existing collection with that name and fails loudly if one exists, preventing silent collisions.

**Fine-tuning data leakage.** A tenant's fine-tuning training data should never be used to train or adapt models for other tenants. Mitigation: each fine-tuning job runs in an isolated compute environment with access only to the specific tenant's training data in their S3 prefix. The training pipeline is reviewed by the security team specifically for data isolation, and training data is deleted from compute after the job completes. The resulting adapter weights are stored in a tenant-scoped registry path.

**Billing counter discrepancy.** If the Redis billing counter is updated but the audit log write fails (or vice versa), the billing record and the usage counter diverge. Mitigation: the billing counter in Redis is the real-time enforcement mechanism, and the audit log is the billing system of record. A nightly reconciliation job compares aggregate token counts from the audit log against the Redis billing counters and alerts on any discrepancy greater than 0.1%. Discrepancies are resolved in favor of the audit log (the durable record).

---

## Scaling Considerations

The platform's multi-tenant nature means scaling must account for both overall request volume growth and tenant count growth. These scale differently: request volume growth primarily drives the LLM inference cluster size, while tenant count growth primarily drives the control plane services (tenant config service, billing engine, onboarding service) and the Qdrant vector store capacity.

The shared LLM cluster scales horizontally as total request volume grows. The cluster is unaware of individual tenants — it processes tokens, not tenants. Tenant count has no effect on inference cluster size; only request volume does. GPU auto-scaling based on queue depth and utilization (as described in the capacity planning design) handles this automatically.

Qdrant capacity scales with the total number of indexed documents across all tenants. With thousands of tenants each potentially having thousands of documents, the total vector count can reach hundreds of millions. Sharding the Qdrant cluster by tenant ID allows tenant knowledge bases to be distributed across shards. Small tenants (few documents) may share a shard; large tenants can be assigned dedicated shards. Managed vector database services (Pinecone Serverless) can absorb this scaling challenge at the cost of per-query pricing.

The tenant configuration service and billing engine are lightweight services that scale horizontally. Configuration reads are served from Redis (sub-millisecond, high throughput), and billing counter increments are atomic Redis operations that scale well under high concurrency. The PostgreSQL writes (tenant records, billing summaries) are the lower-throughput operations that do not need horizontal scaling until thousands of tenants are all updating configuration simultaneously — connection pooling via PgBouncer and read replicas handle normal scaling.

For the enterprise tier specifically, each new dedicated-instance tenant requires provisioning a dedicated GPU node and deploying the model. This is a slower operation (minutes) that must be handled asynchronously as part of onboarding. At tens or hundreds of dedicated enterprise tenants, dedicated-tier capacity planning is its own concern, managed separately from the shared pool.

---

## Tech Stack

**Language and framework:** Python and FastAPI for the platform backend — the LLM ecosystem is Python-first, and FastAPI's async handling is appropriate for the high-concurrency streaming workload. Go for the API gateway component if gateway throughput becomes the bottleneck — Go handles high-concurrency proxy workloads more efficiently than Python.

**LLM inference:** vLLM for the shared and dedicated LLM clusters — continuous batching, LoRA support for per-tenant adapters, and a well-maintained OpenAI-compatible API make it the right choice. TGI (Hugging Face) as an alternative with slightly different model support coverage.

**Vector store:** Qdrant for tenant knowledge bases — named collection support for per-tenant namespaces, strong metadata filtering, and self-hosted deployment simplicity. Pinecone Serverless as a managed alternative for operators who want to eliminate vector infrastructure management.

**Database:** PostgreSQL with row-level security for the control plane and audit log. PgBouncer for connection pooling. Redis Cluster for hot-path caching, rate limiting, and billing counters. MongoDB Atlas for conversation histories — managed service reduces operational overhead for a database that scales primarily on document volume.

**Multi-tenant session management:** Custom session manager built on Redis and MongoDB — standard session frameworks are not multi-tenant-aware and require too much adaptation to be worth using.

**White-label widget:** A vanilla JavaScript widget (no framework dependencies) served from a CDN, parameterized at load time by the tenant's API key. Framework-heavy widgets create version conflicts when embedded in tenant products. The widget fetches branding from a lightweight config endpoint and renders a styled chat UI.

**Fine-tuning:** Hugging Face PEFT (Parameter-Efficient Fine-Tuning) library for LoRA adapter training. Training runs on A100s provisioned on-demand via Kubernetes batch jobs. Adapter weights are stored in S3 with tenant-scoped paths and loaded by vLLM at model serving time.

**Observability:** Prometheus for metrics (per-tenant request rate, token throughput, error rate). Grafana dashboards with tenant ID as a filterable dimension. OpenTelemetry for distributed tracing. Tenant-scoped logs in Elasticsearch so tenants can view their own request logs via the admin dashboard.

---

## Cost Considerations

The cost model for a multi-tenant platform is fundamentally different from a single-tenant system because costs are incurred by the platform operator but billed to tenants — the margin is the difference between the platform's cost and the tenant's payment. The largest cost is LLM inference: shared-tier tenants share GPU costs across all tenants, making the effective per-tenant cost very low at high total request volume but unpredictable at low volume. The per-tenant cost floor for the shared tier is the amortized infrastructure cost divided by the number of active tenants. Semantic caching is the most powerful lever for improving the platform's gross margin — each cache hit reduces GPU spend with no reduction in tenant billing.

Dedicated instances for enterprise tenants are a fixed cost per tenant regardless of their actual usage. Pricing these tiers correctly (committed minimums, overage charges) is important so the dedicated instance cost is covered. An enterprise tenant paying for a dedicated instance but using only 10% of its capacity is economically problematic for the platform operator — minimum committed token volumes address this.

Knowledge base ingestion has a one-time cost per document (embedding computation) and an ongoing storage cost (vector store). For small tenants with modest knowledge bases, this cost is negligible. For tenants ingesting millions of documents, the embedding cost can be substantial. Offering tiered knowledge base sizes (number of documents, total tokens stored) as part of the pricing model controls this cost.

---

## Monitoring & Observability

**Per-tenant dashboards** are a first-class product feature, not just internal tooling. Tenants should be able to see their own request volume, token usage, average response time, top queries, and cache hit rate through the admin dashboard. This both provides value (tenants understand their usage) and reduces support load (tenants can self-diagnose issues without contacting support).

**Cross-tenant isolation auditing** must be continuous. The security team should run automated isolation tests against the production platform: construct requests as tenant A that attempt to read session data, vector index data, or configuration from tenant B. These tests should run on every deployment and alert immediately if any isolation boundary is breached. Tenant data isolation is a core security guarantee — it should be verified continuously, not assumed.

**Billing accuracy monitoring** tracks the delta between token counts recorded in Redis counters and token counts in the audit log on a daily basis. Any discrepancy above 0.1% triggers investigation. Tenants who are billed incorrectly (either overcharged or undercharged) create both financial and trust problems — billing accuracy is a product quality metric as much as an operational one.

**LLM output quality per tenant** is harder to monitor than request metrics but important for platform trust. Tenants occasionally report chatbot quality regressions that are caused by LLM model changes, system prompt issues, or knowledge base drift (stale documents). Tracking user feedback signals (thumbs up/down on responses, explicit negative feedback) per tenant and alerting when a tenant's satisfaction score drops significantly provides early warning of quality issues before the tenant escalates or churns.

**Onboarding funnel metrics** — how many tenants complete each step of onboarding, where they drop off, and how long each step takes — are the growth metrics for the platform. A tenant who starts onboarding but does not complete it within 30 minutes is at risk of churning before they ever experience the product. Monitoring the onboarding completion rate and the time-to-first-chatbot-response for new tenants identifies friction in the onboarding flow that reduces activation.
