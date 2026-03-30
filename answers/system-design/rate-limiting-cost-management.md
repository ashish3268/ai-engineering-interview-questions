# How Do You Design Rate Limiting and Cost Management for AI APIs?

## Overview

An AI API rate limiting and cost management system sits between the outside world and your model inference layer, enforcing per-user and per-tenant consumption limits, attributing every token spent to a specific user, team, or cost center, and gracefully degrading service quality when a budget is exhausted rather than hard-failing requests. A typical request flows through an API gateway that validates the JWT and resolves the caller's identity, consults a Redis-backed token bucket to determine whether the request is within rate limits, checks an active budget ledger to confirm available quota remains, and routes the request to the appropriate model tier — sending a simple query to a cheaper model when the tenant is in a cost-conscious mode. Every model call is metered, usage is written back to Redis and asynchronously flushed to a PostgreSQL ledger, and rolling spend is compared against configured budget thresholds. When a user's hourly request limit is hit they receive a 429; when a tenant's monthly budget reaches a warning threshold an alert fires and the system shifts traffic to cheaper models; when the budget is exhausted requests are served from cached responses or a degraded model until the period resets or a human intervenes.

---

## Requirements

### Functional

The system must enforce multiple simultaneous rate limits — per-user requests per minute, per-user tokens per day, per-tenant requests per minute, and per-model concurrency limits. Each limit applies independently, so a user can be capped on request rate without exceeding their daily token allowance. Every call to the model API is attributed to an identifiable entity — user, team, project, or external API key — so the cost of any query can be reconstructed after the fact. Tenants can define budget caps at multiple granularities: hourly, daily, and monthly, with the system automatically enforcing the tightest applicable cap. Budget alerts fire at configurable thresholds (50%, 80%, 95%, 100%) via webhook, email, or Slack. When a budget is exceeded, the system must choose between refusing new requests outright and routing to a cheaper degraded-mode model rather than simply failing — the choice is configurable per tenant. A quota management API allows administrators to inspect current usage, adjust limits dynamically, grant temporary overrides, and audit the history of limit changes.

### Non-Functional

The rate limiting decision must be low-latency — adding no more than 5ms to the hot path. At thousands of requests per second across hundreds of tenants, the checking logic cannot touch a relational database on every call. The system needs to handle bursty traffic gracefully without allowing short bursts to exhaust daily budgets. All metering data must be durable — losing track of a tenant's usage means potentially allowing overages the system can't bill for or defend against. The cost attribution model must be auditable: given any historical request, the system can reconstruct which model was called, how many tokens were consumed, at what unit price, and against which budget it was charged.

---

## High-Level Architecture

```
  External Clients (users, API keys, services)
              │
              ▼
       API Gateway
  (JWT validation, identity resolution,
   routing, DDoS defense)
              │
              ▼
    Rate Limit Middleware
  (Redis token bucket check —
   per-user / per-tenant / per-model)
              │
         ┌────┴────┐
         │         │
         ▼         ▼
   Quota Check   Budget Check
   (Redis: daily  (Redis: rolling
    token count)   spend ledger)
         │         │
         └────┬────┘
              │
              ▼
    Model Tier Router
  (route to GPT-4o / GPT-4o mini /
   cached response / fallback)
              │
         ┌────┴────┐
         ▼         ▼
   Inference     Semantic
    Proxy        Cache
   (metered)    (hit → skip model)
         │         │
         └────┬────┘
              ▼
       Usage Ledger Writer
  (Redis: increment counters
   PostgreSQL: durable audit log)
              │
              ▼
     Budget Alert Engine
  (async: evaluate thresholds,
   fire webhooks / Slack)
              │
              ▼
     Quota Management API
  (admin: inspect, adjust, override)
```

### Key Components

The **API Gateway** is the entry point for all traffic. It validates the JWT or API key, resolves the caller's identity to a `(user_id, tenant_id, project_id)` tuple, and attaches that context as trusted headers before forwarding the request downstream. It also enforces the outermost defense — IP-level DDoS protection and connection limits — before any AI-specific rate limiting logic runs. Kong, Envoy, or AWS API Gateway fill this role in practice.

The **Rate Limit Middleware** sits immediately after the gateway. It consults Redis to determine whether the caller is within their allowed rate on every dimension: requests per minute for the user, requests per minute for the tenant, concurrent model calls, and tokens per hour if that limit is configured. The critical property of this layer is that it must complete in under 3ms, which means it cannot do anything more expensive than a handful of atomic Redis operations. The middleware runs as in-process middleware in the API server, not as a remote call to a separate service.

The **Model Tier Router** uses the caller's current budget state to decide which model to actually use. A tenant that has consumed 90% of their monthly budget might be downrouted from GPT-4o to GPT-4o mini automatically. A tenant in "cost-savings mode" might have a permanent policy that routes factual lookups to the cheaper model. This routing decision is made once per request using cached budget state from Redis, so it adds minimal latency.

The **Inference Proxy** wraps every call to a model provider API and is the metering point. It records the exact prompt token count, completion token count, model ID, and wall-clock latency for every call, regardless of whether the response came from the model or from a cache. This data is written to Redis counters synchronously (the fast path) and flushed to PostgreSQL asynchronously (the durable path).

The **Budget Alert Engine** runs asynchronously. After each usage write, it checks whether any budget threshold has been crossed. It is intentionally off the hot path — checking thresholds inline on every request would add latency for a check that only matters once every thousands of requests. Instead, the counter write triggers a lightweight pub/sub message, and an async worker evaluates threshold conditions and fires alerts. There is a small lag (seconds to low tens of seconds) between a threshold being crossed and an alert firing, which is acceptable for budget management purposes.

The **Quota Management API** is an administrative interface exposing read endpoints for current usage by user, tenant, and project; write endpoints for adjusting limits and creating temporary overrides; and audit endpoints for the history of all limit changes, who made them, and when. It also provides a simulation endpoint that projects when a tenant will exhaust their budget given their current burn rate, which helps account managers have proactive conversations before an incident.

---

## Data Flow

1. A client sends a POST to `/api/v1/completions` with a JWT or API key.
2. The API gateway validates the credential, resolves `(user_id, tenant_id, project_id, model_requested)`, and attaches these as trusted headers.
3. The rate limit middleware performs a `MULTI/EXEC` block in Redis: atomically increment the per-user request counter with a 60-second TTL, increment the per-tenant request counter, and read both values. If either exceeds its threshold, return `429 Too Many Requests` with a `Retry-After` header. The entire check runs in a single round trip to Redis.
4. The middleware checks the per-tenant daily token budget in Redis — a rolling sum of tokens consumed so far today. If remaining budget is below a configurable floor, the request is routed to the degraded path.
5. The model tier router decides which model to use, based on tenant configuration, current budget state, and optionally a query complexity classification. A complex query routed to GPT-4o stays on GPT-4o for a premium tenant with budget remaining, but is downgraded for a tenant in cost-savings mode.
6. The semantic cache is checked before the model is called. A cache hit short-circuits the inference call entirely. The usage is still logged as a cache hit event (zero token cost) so request counts are tracked accurately.
7. The inference proxy calls the selected model and extracts `prompt_tokens`, `completion_tokens`, `model`, and `response_ms` from the provider's usage metadata.
8. The proxy atomically updates Redis: per-user token counter, per-tenant rolling spend (in fractional cents), and per-model concurrency semaphore.
9. A Kafka message or Redis Streams event is written with the full usage record. A background worker writes the durable row to PostgreSQL and evaluates budget alert thresholds.
10. The response is returned to the client with rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.

---

## Workflow Orchestration

The hot path — rate checking, model routing, inference, and counter updates — is fully synchronous. Every operation that isn't strictly necessary for returning a response is pushed to an async background worker. This is not a minor optimization; it is the reason the rate limiting layer can add under 5ms to every request while simultaneously handling thousands of concurrent requests.

The async side is orchestrated through Kafka or Redis Streams. After each request, the inference proxy emits a usage event. A pool of consumer workers dequeues these events and executes: the PostgreSQL write for audit durability, threshold evaluation against current spend, alert dispatch, and any enrichment needed for billing exports. Because this is decoupled from the response path, a worker failure or backlog doesn't degrade user-facing latency — it only delays the alert and audit trail slightly.

Budget alert fanout is handled as a separate concern. When a threshold is crossed, a dedicated alert service reads the tenant's configured notification channels — webhook URL, email, Slack webhook — and dispatches notifications. Idempotency is critical here: the same threshold can be crossed multiple times if counters fluctuate near a boundary. The alert engine uses a Redis key with a TTL equal to the alert cooldown window (1 hour by default) to deduplicate alerts for the same threshold crossing within that period.

---

## Database Design

The **Redis** layer carries the entire real-time rate limiting and metering burden, and this is entirely by design. Redis is the only storage system that can serve sub-millisecond reads and writes at the per-request scale needed. The data stored in Redis includes token bucket counters per user per window (key: `ratelimit:user:{user_id}:{window}`, TTL set to the window duration), per-tenant rolling spend counters (a float incremented by the per-request cost in cents), per-model concurrency semaphores, and the semantic cache (key: hash of normalized query plus model, TTL based on content freshness policy). All entries have TTLs so they are self-cleaning. Redis is configured with persistence (RDB plus AOF) to survive restarts, but the architecture accepts that Redis can lose the last second of writes in a crash and treats that as a minor overage risk rather than a correctness issue.

The **PostgreSQL** layer is the durable audit and billing ledger. It stores every metered request as an append-only row: `(request_id, user_id, tenant_id, project_id, model, prompt_tokens, completion_tokens, cost_usd, cache_hit, latency_ms, created_at)`. The table is partitioned by `created_at` on a monthly interval so the current month's partition is hot and historical months are cold but still queryable. Rate limit configuration — the per-user, per-tenant, and per-model limit values — is also stored in PostgreSQL and cached in Redis so limit lookups on the hot path never need a database round trip. When an admin changes a limit via the quota management API, both the PostgreSQL row and the Redis cache are updated atomically.

The **NoSQL layer (DynamoDB or MongoDB)** stores tenant and user profiles, including configured alert thresholds, notification channels, billing plan tier, and feature flags like "allow model downgrade on budget exhaustion" versus "reject requests on budget exhaustion." This data is read once per session or once per JWT validation and cached in the API server's in-process LRU cache with a 5-minute TTL. DynamoDB is the right choice on AWS for its single-digit-millisecond reads and zero operational burden; MongoDB works well for self-hosted deployments where the richer query API is useful for the quota management API's reporting features.

---

## Caching Strategy

The semantic cache in Redis is the most impactful cost-reduction mechanism in the system. If a user asks "what are the pricing tiers for our enterprise plan?" and a colleague asked the same question two hours ago, there is no reason to call the model a second time. The semantic cache stores a mapping from query embedding to cached response. When a new query arrives, its embedding is computed and compared against recent cache entries using cosine similarity. A threshold of around 0.93 is a useful starting point — below it, the queries are different enough that the cached answer might not apply. Above it, the response is returned from cache, costing zero tokens. In enterprise settings where dozens of users ask similar questions about the same product or policy content, cache hit rates of 20–40% are realistic, directly reducing LLM spend by that proportion.

The rate limit configuration cache eliminates the most frequent database read in the system. On every request, the middleware needs to know the per-user and per-tenant rate limits. These values live in PostgreSQL but change rarely. The API server maintains an in-process LRU cache of limit configurations keyed by `(user_id, tenant_id)` with a 5-minute TTL. This means a limit change propagates within 5 minutes — fast enough for operational needs — and eliminates PostgreSQL reads on every request entirely. The TTL needs to be short enough that limit reductions take effect quickly after an enforcement action or budget exhaustion event.

Budget state caching ensures the hot path never reads PostgreSQL. The current spend for a tenant's active period lives in Redis as a running counter, which is fast to read and write. On system startup or Redis failover, the current-period spend is rehydrated into Redis by summing the PostgreSQL ledger for the current period — an operation that takes seconds and runs in the background without blocking the serving path.

---

## Session Management

Session management in this system serves a different purpose than in a user-facing chat product. Sessions here are primarily for attributing a series of requests to a coherent interaction, carrying forward the caller's current rate limit state without re-reading Redis on every internal operation, and enforcing per-session limits when the use case calls for them — some APIs cap the number of turns in a single session rather than or in addition to per-minute request rates.

When a user first authenticates, the gateway validates the JWT and resolves the identity. The resulting `(user_id, tenant_id, project_id)` context is either encoded into a short-lived session token or simply carried forward via the JWT itself for stateless auth. For stateful sessions, Redis stores a session record keyed by `session:{session_id}` with a sliding 30-minute TTL, holding the caller's identity context, their current rate limit state snapshot, and the count of requests made within this session. This session record is read once at the start of each request and written back with updated counters at the end, making subsequent requests within the same session cheaper because identity resolution has already been done.

For machine-to-machine callers — services using API keys rather than user JWTs — sessions are effectively stateless. The API key maps to a `(service_id, tenant_id)` pair and all rate limiting is per-API-key per-tenant. No session persistence is needed; the key itself is the identity.

---

## Flow Diagrams

### Request Rate Limiting and Routing Flow

```mermaid
flowchart TD
    A([Client sends request]) --> B[API Gateway\nValidate JWT / API key\nResolve user_id, tenant_id]
    B --> C{Credential valid?}
    C -->|No| D([Return 401 Unauthorized])
    C -->|Yes| E[Rate Limit Check\nRedis MULTI/EXEC\nIncrement user + tenant counters]

    E --> F{User rate limit\nexceeded?}
    F -->|Yes| G([Return 429\nRetry-After: window_reset_seconds])
    F -->|No| H{Tenant rate limit\nexceeded?}

    H -->|Yes| I([Return 429\nRetry-After: window_reset_seconds])
    H -->|No| J[Budget Check\nRedis: read tenant rolling spend\nvs configured cap]

    J --> K{Budget status?}
    K -->|Exhausted - reject mode| L([Return 402\nBudget exhausted for period])
    K -->|Exhausted - degrade mode| M[Force model downgrade\nRoute to cheapest available tier]
    K -->|Warning threshold crossed| N[Log warning event\nAsync: trigger budget alert\nContinue with requested model]
    K -->|OK| O[Model Tier Router\nApply tenant routing policy\nand complexity classification]

    M --> P[Semantic Cache Check\nEmbed query\nCosine similarity ≥ 0.93?]
    N --> O
    O --> P

    P --> Q{Cache hit?}
    Q -->|Hit| R[Return cached response\nLog: cache_hit=true, tokens=0]
    Q -->|Miss| S[Concurrency Check\nRedis semaphore for target model\nMax concurrent requests]

    S --> T{Concurrency limit\nreached?}
    T -->|Yes| U([Return 429\nX-Retry-After: est_wait_ms])
    T -->|No| V[Inference Proxy\nCall model API\nRecord start timestamp]

    V --> W{Model call\nsucceeded?}
    W -->|Provider error / timeout| X[Retry with backoff\nmax 2 attempts\nthen fallback model]
    X --> W
    W -->|Success| Y[Extract usage\nprompt_tokens, completion_tokens\ncost_usd, latency_ms]

    Y --> Z[Write usage to Redis\nIncrement user token counter\nIncrement tenant spend\nRelease concurrency semaphore]
    Z --> AA[Emit usage event to Kafka\nfor async processing]
    AA --> AB[Return response to client\nHeaders: X-RateLimit-Remaining\nX-RateLimit-Reset\nX-Cost-USD]

    R --> AB
    AB --> AC([Async workers:\nPostgreSQL audit write\nBudget threshold evaluation\nAlert dispatch])
```

---

### Budget Alert Flow

```mermaid
flowchart TD
    A([Usage event consumed by worker]) --> B[Write row to PostgreSQL\nrequest_id, tokens, cost_usd]
    B --> C[Read current spend from Redis\nfor tenant + active period]
    C --> D[Read budget thresholds\nfrom tenant config cache]

    D --> E{Any threshold\ncrossed this event?}
    E -->|No| F([Done])
    E -->|Yes| G{Dedup check\nRedis key: alert:{tenant}:{threshold}\nTTL = cooldown window}

    G -->|Key exists - alert sent recently| H([Skip - already alerted])
    G -->|Key absent - new crossing| I[Set dedup key in Redis\nTTL = 1 hour cooldown]

    I --> J[Load tenant notification config\nwebhook URL, email, Slack channel]
    J --> K[Dispatch alerts in parallel]

    K --> L[Webhook POST\ntenantId, threshold_pct\ncurrent_spend, budget_cap\nperiod, timestamp]
    K --> M[Email notification\nbudget summary + link to dashboard]
    K --> N[Slack webhook\nformatted spend alert]

    L --> O{Threshold = 100%?}
    M --> O
    N --> O

    O -->|Yes - budget exhausted| P[Update tenant state in Redis\nbudget_exhausted=true\nfor current period]
    P --> Q[Routing policy activates\nnext requests use degrade or reject mode]
    O -->|No - warning only| R([Alert sent, continue serving normally])
    Q --> R
```

---

## API Design

The system has three distinct API surfaces: the external inference API that clients call to make model requests, the internal rate limiting and quota service that the inference proxy consults, and the administrative quota management API for operators and account managers.

### 1. External Inference API

This API is intentionally compatible with the OpenAI API shape so clients already using the OpenAI SDK can point at this system with minimal changes. All endpoints require a JWT or API key in `Authorization: Bearer`.

```
POST /api/v1/completions
Body:    { model, messages: [...], max_tokens, stream: true }
Returns: SSE stream
  event: token  data: { token: "..." }
  event: done   data: {
    id, model_used,         -- may differ from requested model if downrouted
    usage: { prompt_tokens, completion_tokens },
    cost_usd,
    cache_hit: false,
    rate_limit: {
      requests_remaining_minute: 8,
      tokens_remaining_day: 48000,
      budget_remaining_usd: 12.40
    }
  }

GET  /api/v1/usage/me                  -- caller's usage for current period
GET  /api/v1/usage/me?period=2025-03   -- historical period breakdown
GET  /api/v1/budget/me                 -- current budget state + threshold config
```

Returning `model_used` in the response is important because the system may silently downroute the model — callers should know which model actually generated their response so they can reason about quality differences and debug unexpected behavior.

### 2. Internal Rate Limiting Service API

This API is consumed by the inference proxy and API gateway and is not exposed to the public internet. All calls are authenticated via mTLS between internal services.

```
POST /internal/v1/rate-limit/check
Body:    { user_id, tenant_id, project_id, model, estimated_tokens? }
Returns: {
  allowed: true | false,
  reason?: "user_rate_limit" | "tenant_rate_limit" | "budget_exhausted" | "concurrency_limit",
  retry_after_ms?: 12000,
  routed_model: "gpt-4o-mini",
  budget_warning?: { threshold_pct: 80, remaining_usd: 4.20 }
}

POST /internal/v1/rate-limit/record
Body:    { request_id, user_id, tenant_id, model,
           prompt_tokens, completion_tokens, cost_usd,
           cache_hit, latency_ms }
Returns: { user_tokens_remaining_day: 45000, tenant_budget_remaining_usd: 11.80 }
```

Separating the check from the record is important because a cached response should still go through the record endpoint (to track request counts) but with `cache_hit: true` and `cost_usd: 0`, so the rate limit and budget impact is correctly attributed without overstating token costs.

### 3. Quota Management API

This is the administrative interface requiring an admin-scoped JWT with elevated privileges.

```
GET  /api/v1/admin/tenants/{id}/usage            -- full breakdown by user + model + period
GET  /api/v1/admin/tenants/{id}/limits           -- current configured limits
PATCH /api/v1/admin/tenants/{id}/limits          -- update limits
Body: { requests_per_minute?, tokens_per_day?, budget_usd_monthly? }

POST /api/v1/admin/tenants/{id}/overrides        -- temporary limit override
Body: { dimension: "budget_usd_monthly", value: 750.00,
        expires_at: "2025-04-01T00:00:00Z", reason: "special event" }

POST /api/v1/admin/tenants/{id}/simulate
Body:    { daily_requests: 5000, avg_tokens: 2500, model: "gpt-4o" }
Returns: { projected_daily_cost_usd, budget_exhaustion_date, days_remaining }
```

The simulation endpoint is particularly useful in account management — before onboarding a heavy user you can model their projected spend against the configured budget and proactively adjust limits or upgrade their plan.

---

## API Gateway & Load Balancing

Every external request passes through the API gateway, which is the single enforcement point for credentials, routing, SSL termination, and the outermost layer of rate limiting. The gateway validates the JWT or API key and rejects invalid credentials before any application logic runs. It extracts the identity context from the validated credential and forwards it as trusted headers — `X-User-Id`, `X-Tenant-Id`, `X-Project-Id` — so application servers never need to re-validate or re-parse credentials. JWT validation at the gateway is stateless: the gateway holds the public signing key and verifies signatures without a database lookup, which keeps this step sub-millisecond even at high request volumes.

Gateway-level rate limiting is the outermost coarse defense, enforced before a request touches application logic. Two limits apply simultaneously using a token bucket in Redis — each request atomically increments a counter with a 60-second TTL, making limits consistent across all gateway instances. The per-IP limit protects against DDoS and credential stuffing; the per-user limit enforces fair usage policies. Both return `429 Too Many Requests` with a `Retry-After` header. Internal service endpoints (`/internal/v1/*`) are blocked at the gateway from all traffic that doesn't originate from within the internal VPC.

Load balancing across inference proxy instances uses least-connections routing because request latency is bimodal: cache hits return in under 10ms and full model calls take 1–5 seconds. Least-connections ensures that instances handling a burst of slow model calls are not sent additional requests while other instances are idle. Round-robin would pile traffic onto unlucky instances stuck waiting on slow completions.

Circuit breakers wrap every downstream call from the inference proxy: calls to the primary LLM provider, calls to the fallback provider, and calls to Redis. If the primary provider returns 5xx errors or times out on more than 50% of requests in a 10-second window, the circuit opens and requests are immediately routed to the fallback provider without attempting the primary. The circuit half-opens every 30 seconds to probe recovery. At the Redis level, if the rate limit check fails due to Redis unavailability, the system fails open — the request is allowed through and the lack of rate limiting is logged — rather than failing closed and taking down the inference API entirely.

TLS 1.3 is enforced at the gateway with TLS 1.2 as the minimum fallback. TLS session resumption is enabled with a 24-hour session ticket lifetime so returning clients skip the full handshake latency on repeated connections. For internal service-to-service calls, mTLS is enforced at the service mesh level (Istio or Linkerd) with short-lived certificates (24-hour TTL) issued by an internal CA.

---

## Key Design Decisions & Trade-offs

**Token bucket vs leaky bucket for per-user limits.** The token bucket algorithm was chosen over leaky bucket because token buckets allow short bursts. A user who has been idle for 30 seconds can send 5 requests in quick succession without being rate-limited, spending their accumulated burst allowance. This is the right behavior for interactive AI usage — a user refining prompts for a document they're drafting sends several queries in a burst then goes quiet. The leaky bucket enforces a strict output rate and would rate-limit that burst even though the user's average usage is well within their limit. For per-tenant limits where burst fairness is less of a concern, a fixed window counter is simpler and avoids tracking bucket fill levels.

**Redis as the rate limiting store.** Rate limiting requires atomic read-modify-write operations. If two concurrent requests both read the counter, both check that it's below the limit, and both increment it, you get a race condition where both succeed when only one should have. Redis Lua scripts and the `MULTI/EXEC` transaction model make this atomic without distributed locks. In-process counters in each API server don't work at all with multiple server instances — each instance has only a partial view of traffic.

**Redis counter plus PostgreSQL ledger dual-write.** Storing rate limit counters only in Redis and audit records only in PostgreSQL might seem like two sources of truth. In practice, they serve different purposes. Redis holds real-time rate limit state optimized for write throughput and sub-millisecond reads. PostgreSQL holds the immutable audit record optimized for durability, queryability, and long-term retention. The Redis counter is rehydratable from PostgreSQL at any time — if Redis is lost, the current-period sum can be recomputed from the PostgreSQL rows in seconds. This means Redis is a cache of current usage state, not the source of truth, which simplifies failure recovery.

**Automatic model tier routing on budget pressure.** Automatically downrouting a budget-constrained tenant to a cheaper model rather than hard-failing their requests is a deliberate product decision that trades response quality for availability. A tenant hitting 95% of their budget still needs to work — they just get GPT-4o mini instead of GPT-4o for the remainder of the period. Operators can configure this per tenant: some prefer a hard stop (no request should succeed on an exhausted budget), others prefer degraded service. Making this configurable rather than hardcoded means the system can accommodate different business relationships without code changes.

**Async alert dispatch off the hot path.** Budget alert evaluation is intentionally not inline on the request path. Checking whether a threshold was crossed requires reading current spend, reading threshold configuration, and potentially firing external webhooks — all of which could add 50–200ms to request latency if done synchronously. Since budget thresholds are about general spend trends rather than per-request precision, a few seconds of lag between the threshold being crossed and the alert firing is entirely acceptable. Keeping this off the hot path protects latency SLAs for the overwhelming majority of requests that don't cross any threshold.

**Semantic cache before rate limit enforcement on cost, after on requests.** One design question is whether cache hits should count against the user's request rate. The chosen design enforces request rate limits before the cache check, so cached responses still consume the user's request quota — this prevents abuse of the caching layer as a way to bypass request frequency limits. Token budget enforcement is applied only to actual model calls, so cache hits don't count against token spend. This separates the two concerns cleanly: request frequency is always rate-limited, token cost is only charged when a model actually runs.

---

## Failure Modes & Mitigations

**Redis failure during rate limit check.** If Redis is unavailable when the middleware tries to check rate limits, the system has to choose between failing open (allow the request) and failing closed (reject the request). The recommended default is fail open with logging — a Redis outage should not take down the inference API. The risk is that during an outage users can exceed their rate limits temporarily. This is acceptable because Redis outages are short and infrequent, and the audit trail in PostgreSQL still captures all usage for billing purposes.

**Counter drift after Redis restart.** If Redis restarts without persistence enabled, all counters reset to zero and users near their rate limit suddenly have full quota again. Mitigation: enable Redis AOF persistence to minimize the data loss window to the last second of writes. On startup, rehydrate current-period counters from PostgreSQL by summing all usage rows for the current rate limit window before accepting traffic. This takes seconds for most deployments and can run as a startup health check gate.

**Provider API key exhaustion.** LLM providers impose account-level rate limits that apply across all your tenants. A single tenant generating a large burst can exhaust provider capacity and degrade service for everyone else. Mitigation: maintain per-provider request queues with weighted fair queuing across tenants. High-priority tenants get a larger share of provider quota. When the provider returns 429, back off with exponential jitter and serve from cache where possible. Maintain a secondary provider account and route overflow traffic there.

**Budget misconfiguration.** An operator sets a per-minute rate limit so high that a single user can exhaust the monthly budget in hours. Mitigation: the quota management API runs a consistency check on limit submissions — if the per-minute limit multiplied by minutes in the billing period would allow spending more than 10x the monthly budget cap, it warns the operator before saving. This doesn't prevent the change, but it surfaces likely misconfiguration before it causes a billing incident.

**Alert fatigue from threshold thrashing.** A tenant whose usage oscillates around a threshold boundary would generate a constant stream of alerts without the dedup mechanism. The Redis dedup key with a cooldown TTL solves this — once an alert fires for a threshold, the same threshold won't fire again until the cooldown window passes. The cooldown is configurable per tenant so high-priority accounts can have more aggressive alerting.

---

## Scaling Considerations

The rate limit middleware scales horizontally with the API server because both the token bucket counters and the budget ledger live in Redis, which all API server instances share. Adding more API server instances requires no rate limit configuration changes — every instance hits the same Redis cluster and the limits are globally enforced. Redis Cluster with consistent hashing distributes the counter key space across multiple Redis nodes, so the rate limiting layer itself scales horizontally. At extreme scale with millions of requests per second, key distribution design matters — a single tenant generating enormous traffic should have their counters spread across multiple Redis nodes using slot-aware key patterns to avoid hash slot hotspots.

The inference proxy is stateless beyond its connection pools and scales to as many instances as needed. The primary scaling constraint is LLM provider rate limits — adding more proxy instances doesn't help if the provider caps tokens-per-minute at the account level. The solution is multi-provider routing: maintain API keys with multiple providers (OpenAI, Anthropic, Azure OpenAI) and distribute traffic across them, effectively pooling their combined capacity. A provider capacity manager tracks remaining capacity at each provider and routes requests to whichever provider has headroom.

PostgreSQL for the audit ledger is a write-heavy append-only workload that scales well with monthly table partitioning. At deployments handling millions of requests per day, TimescaleDB handles the partitioning and compression automatically and is purpose-built for this time-series append pattern. For billing aggregation queries, read replicas and pre-computed daily rollup tables keep aggregate queries fast without touching the raw audit partition.

---

## Tech Stack

Python is the primary language for the inference proxy and rate limit service. FastAPI serves as the API framework for all HTTP surfaces: async by default, excellent performance for I/O-bound workloads, and automatic OpenAPI documentation generation. For the API gateway layer, Kong or AWS API Gateway with a Lambda Authorizer handles JWT validation, routing, and outermost IP-level rate limiting without custom code.

Redis 7+ is the rate limiting and caching backbone, run in Cluster mode for horizontal scaling. The Python `redis-py` client with connection pooling keeps connection overhead minimal. Lua scripts that implement atomic counter operations are preloaded via `SCRIPT LOAD` at startup so each rate limit check is a single `EVALSHA` call. PostgreSQL 15+ handles the durable audit ledger and configuration store, with TimescaleDB for the audit table and PgBouncer for connection pooling. Usage events flow through Kafka with a Python consumer that batch-writes to PostgreSQL every 500ms, reducing per-row overhead by two orders of magnitude compared to individual inserts.

---

## Cost Considerations

The primary operational cost of this system is the Redis Cluster — rate limiting at scale requires a memory-optimized cluster handling tens of thousands of operations per second. A three-node Redis Cluster on memory-optimized instances costs approximately $300–600/month depending on cloud provider. This is a fixed overhead that doesn't scale linearly with the number of tenants or requests within the cluster's throughput capacity.

The system's infrastructure cost is dwarfed by the LLM API costs it manages. A well-tuned semantic cache achieving 30% hit rate on a system handling $10,000/month in LLM spend saves $3,000/month in LLM costs. The cost of the Redis Cluster that powers the cache is $500/month — a 6x return on infrastructure spend. The economic case for aggressive caching is strong, which is why the semantic cache is a first-class feature rather than an optional optimization.

Model tier routing based on complexity classification also generates direct cost savings. Routing 60% of queries to GPT-4o mini (at roughly 1/10th the cost of GPT-4o) while routing the remaining 40% of complex queries to GPT-4o reduces the blended cost per request by 50–60% compared to routing everything to the expensive model. The classification step that enables this routing costs a small amount itself — a GPT-4o mini call to classify the query adds about 0.2 cents per request — but the savings on the routed request more than offset this.

---

## Monitoring & Observability

Rate limiting metrics are the foundation of operational visibility. Track the rate limit rejection rate per user, per tenant, and globally — a sudden spike in 429s may indicate a misbehaving client, a legitimate traffic surge requiring limit adjustments, or a misconfiguration. Track the rejection breakdown by reason (`user_rate_limit`, `tenant_rate_limit`, `budget_exhausted`, `concurrency_limit`) separately, so you can distinguish between usage pattern issues and infrastructure capacity issues.

Budget burn rate dashboards are the primary tool for both operators and account managers. For each tenant, show the daily spend rate as a trend line against the monthly budget cap, with a projected exhaustion date extrapolated from the 7-day rolling average burn rate. A tenant burning at twice their historical rate is a leading indicator of a runaway process, an unexpected traffic surge, or an opportunity to offer a plan upgrade. Alerts on burn rate acceleration — when the daily spend is 2x the 30-day average — catch problems before the budget is actually exhausted.

Model usage distribution tracks the percentage of requests served by each model tier over time. If model downrouting is increasing — more requests going to the cheaper fallback model — that may indicate more tenants hitting budget pressure, which is worth investigating. If cache hit rate is declining, the query distribution may have shifted to more unique queries, reducing cache effectiveness and driving up costs.

LLM provider health metrics matter because provider issues directly impact user experience. Track request success rates, latency percentiles (p50, p95, p99), and error rates per provider. When a provider's p95 latency spikes above 10 seconds or error rate exceeds 1%, the circuit breaker triggers automatically. Dashboard visibility into circuit breaker state (closed, open, half-open) per model lets operators understand why traffic is being routed to fallback providers during incidents without needing to dig through logs.
