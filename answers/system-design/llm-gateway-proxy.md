# Design an AI Gateway/Proxy for Managing LLM Access Across an Organization

## Overview

An LLM gateway is the single ingress point that sits between every application in an organization and the LLM providers those applications depend on. Rather than each team wiring their own API keys, rate limits, and logging, the gateway centralizes all of that: it presents a unified API that looks like any standard LLM provider, routes individual requests to the appropriate backend (routing by cost, latency, or capability), redacts PII before the prompt leaves the organization, logs every request and response for audit purposes, caches semantically similar responses, enforces per-user and per-team rate limits, tracks cost against allocated budgets, and fails over to a backup provider when the primary is degraded. A typical request flows from an application through TLS to the gateway, which validates the API key, classifies the request for routing, optionally redacts sensitive fields, forwards to the chosen provider, caches and logs the response, and streams tokens back to the caller — all in a way that is transparent to the application.

---

## Requirements

### Functional

The gateway exposes a unified API surface compatible with the OpenAI Chat Completions format, so existing applications need no changes beyond updating their base URL and API key. It routes requests to multiple LLM providers (OpenAI, Anthropic, Cohere, Azure OpenAI, self-hosted vLLM) based on configurable routing rules that consider cost per token, provider latency, model capability requirements, and provider health. It logs every request and response — prompt, completion, model used, latency, token counts, cost estimate — to an immutable audit store. Before forwarding prompts to external providers, it scans for PII (names, emails, SSNs, credit card numbers) and either redacts, blocks, or alerts based on configurable policy per team. It caches responses for semantically identical requests to avoid redundant API calls. It enforces rate limits per user and per team with configurable quotas and burst allowances. It tracks cumulative token spend per team, per project, and per user, and alerts when budgets are approached or breached.

### Non-Functional

The gateway must add minimal overhead to the request path — under 50ms of added latency for the proxy layer itself, measured as gateway-to-provider minus provider-only latency. It must handle thousands of concurrent in-flight streaming requests (each streaming response is a long-lived connection). It must be highly available — an LLM gateway outage blocks every AI-powered feature in the organization simultaneously. Configuration changes (routing rules, rate limits, new team API keys) must take effect without restarting the service. The audit log must be tamper-evident — once written, log entries cannot be modified or deleted by application operators. The gateway must support multi-tenancy at the team level: one team's configuration, keys, and budget should be fully isolated from another's.

---

## High-Level Architecture

```
  Applications / Teams (internal clients)
            │
            ▼
     API Gateway Layer
  (TLS, API key auth, routing)
            │
            ▼
  ┌─────────┴──────────┐
  ▼                    ▼
Request Pipeline    Admin API
(PII scan, cache    (team mgmt,
 check, routing)    routing rules,
  │                 budgets)
  ▼
  ┌──────────────────────────┐
  │    Routing Engine        │
  │ (cost / latency / model) │
  └───────────┬──────────────┘
              │
    ┌─────────┴────────────┐
    ▼         ▼            ▼
 OpenAI   Anthropic     Self-Hosted
 (GPT-4o) (Claude 3.5)  (vLLM / TGI)
    │         │            │
    └────┬────┘            │
         ▼                 │
   Response Pipeline       │
  (cache write, log,       │
   cost tracking, stream)  │
         │                 │
         └────────┬─────────┘
                  ▼
         Response to Caller
```

---

## Key Components

**API Key Manager** handles authentication for incoming requests from internal applications. Each team is issued one or more gateway API keys — these are distinct from the upstream provider keys, which only the gateway holds. This separation means provider keys are never distributed to application teams and can be rotated centrally without touching any application. The gateway API key carries metadata: team ID, project ID, allowed models, budget limits, and rate limit tier. On every request, the key is validated against a Redis cache of active keys, with a fallback to PostgreSQL for cache misses. Revoked keys are invalidated in Redis immediately.

**PII Redaction Service** scans prompts for sensitive data before they are forwarded to external providers. This is particularly important for organizations in regulated industries — health data, financial data, legal matter details — that must not appear in third-party provider logs or training data. The service uses a combination of regex patterns (for structured PII like emails, SSNs, credit card numbers) and a small NER model (for unstructured PII like names and addresses in free-form text). Redaction policy is configurable per team: one team might allow names but not financial data; another might block any external forwarding and only allow routing to a self-hosted model. If the prompt contains PII that the policy requires blocking, the gateway returns a `400` with a `policy_violation` reason before forwarding anything.

**Routing Engine** is the decision layer that selects which provider and model to use for a given request. Routing rules are configurable per team and per request type. The simplest rule is capability-based: if the request specifies GPT-4o, route to OpenAI; if it specifies Claude 3.5 Sonnet, route to Anthropic. More sophisticated rules use cost optimization (route to the cheapest model that meets the quality bar for the task), latency-based routing (route to whichever provider currently has the lowest observed P50 latency), and fallback routing (if the primary provider's circuit breaker is open, route to the secondary). A/B routing is also supported — send 20% of a team's traffic to a new model for shadow testing before fully switching.

**Response Cache** stores LLM responses keyed on a semantic hash of the prompt and routing parameters. For exact-match caching, the key is `hash(model + messages[] + temperature + max_tokens)`. For semantic caching, the incoming prompt is embedded and compared against a cache index of recently answered prompts — if cosine similarity exceeds a threshold (typically 0.93-0.95) and the parameters match, the cached response is returned without calling the provider. Semantic caching captures variations like "summarize this text in 3 bullet points" versus "give me a 3-point summary of this text" that exact-match caching misses entirely. The cache is scoped per team to avoid leaking one team's responses to another.

**Audit Logger** writes an immutable log entry for every request regardless of outcome — whether it was served from cache, forwarded to a provider, blocked by PII policy, or failed. Each entry includes: timestamp, team ID, user ID, model requested, model used, prompt hash (not the raw prompt, to allow PII-free log storage), response hash, token counts (input, output, total), cost estimate, latency, provider used, and cache hit status. Logs are written to an append-only store (S3 in write-once mode or an audit-specific PostgreSQL table with deletion disabled) and streamed to a SIEM for compliance monitoring.

**Cost Tracker** maintains running token spend counters per team and per project in Redis, updated atomically on every request. When a request completes, the gateway atomically increments `team:{team_id}:tokens_today` and `project:{project_id}:cost_month`. Threshold alerts fire when spend reaches 80% and 95% of the configured budget — these trigger notifications via Slack or email to team leads. When the 100% threshold is hit, the gateway enforces a hard stop by returning `429 Budget Exceeded` for subsequent requests until the budget is reset or raised. Budget resets run on a monthly schedule.

---

## Data Flow

1. An application sends a POST request to the gateway's `/v1/chat/completions` endpoint with a gateway API key in the Authorization header.
2. The API key is validated against the Redis key cache. The team ID, project ID, rate limit tier, and allowed models are extracted from the key metadata.
3. Rate limit check: the gateway atomically checks and increments the token bucket for this user and team in Redis. If either limit is exceeded, return `429` with `Retry-After`.
4. Budget check: verify the team's current month spend against the configured budget ceiling. If over budget, return `429 Budget Exceeded`.
5. The prompt is sent to the PII Redaction Service. Depending on team policy: redact and proceed, block and return `400`, or log and proceed.
6. The cache is checked. For exact-match requests, a hash is computed and looked up in Redis. For semantic cache, the prompt is embedded and compared against cached embeddings. On a hit, return the cached response immediately.
7. The Routing Engine selects the provider and model based on the request parameters, team routing rules, current provider health signals, and cost targets.
8. The request is forwarded to the chosen provider with the organization's provider API key. Streaming responses are proxied token-by-token back to the caller via SSE.
9. On response completion, the response is written to the cache, the audit log entry is written, and the cost tracker increments the team and user spend counters — all asynchronously so they do not add to the response latency.
10. If the provider returns an error (429, 5xx), the circuit breaker records the failure. If the failure threshold is exceeded, the circuit opens and the routing engine falls back to the secondary provider for subsequent requests.

---

## Workflow Orchestration

The gateway is primarily a synchronous request proxy, so orchestration in the traditional workflow-engine sense does not apply to the request path. What requires coordination is configuration propagation: when an admin updates a routing rule, changes a rate limit, or adds a new team API key, those changes must propagate to all gateway instances within seconds without a restart. This is achieved through a combination of Redis pub/sub (for immediate push notification to all instances to invalidate their local config caches) and a configuration reload mechanism that each instance polls as a safety net. The admin API writes changes to PostgreSQL as the source of truth, publishes an invalidation event to Redis, and all gateway instances reload the affected configuration within seconds.

Routing rule evaluation is event-driven in a different sense: the routing engine maintains a live view of provider health based on recent request outcomes. Every request result (latency, success/failure) is written to a sliding window in Redis. The routing engine reads from this window to compute current provider health scores — a provider that returned `429` in the last 60 seconds gets a lower routing weight; a provider with P50 latency under 300ms gets a higher weight. This scoring runs continuously in the background, and every routing decision uses the most current health snapshot. No external orchestration tool is needed for this — it is implemented as a lightweight background task within the gateway process.

---

## Database Design

The gateway needs four distinct storage layers, each handling a fundamentally different concern.

**PostgreSQL** is the source of truth for all configuration: team records, API key metadata (hashed, not plaintext), routing rule definitions, budget configurations, model registry (which models exist, which providers serve them, their pricing per token), and usage summaries for billing. PostgreSQL's ACID guarantees are important here because API key creation and revocation are security-sensitive operations — you need to know definitively that a revoked key is in the database as revoked, not in a state of uncertain eventual consistency. Budget configuration and routing rules also benefit from transactional writes: a rule that half-creates (partial write) could route traffic incorrectly. The usage summary tables are append-only by convention, populated by a periodic aggregation job from the raw Redis counters.

**Redis** serves three distinct functions that all share the need for sub-millisecond access. First, it is the active API key cache — the gateway reads key metadata from Redis on every request, and the TTL is kept at 5 minutes so revocations propagate quickly. Second, it is the rate limit store — token bucket counters per user and per team, implemented as atomic increment-and-check operations. Third, it is the real-time cost counter — running spend totals per team that are incremented on every completed request. Redis is the right choice for all three because they are purely key-value access patterns that need sub-millisecond reads and atomicity for correct behavior under concurrent load.

**Object Store (S3 or GCS in write-once mode)** is the long-term audit log repository. Every request's audit record is serialized as JSON and appended to a partitioned prefix in S3 (`audit/{year}/{month}/{day}/{hour}/`). Write-once bucket policies prevent deletion or overwrite by any operator. This is the tamper-evident property that compliance teams require. The raw audit records in S3 are the system of record; the PostgreSQL usage summaries are derived aggregates. For real-time SIEM integration, audit events are simultaneously written to a Kafka topic that feeds a SIEM platform like Splunk or Elasticsearch.

**Vector Store (Redis or Qdrant)** holds the embeddings of recently cached prompts for the semantic cache layer. Each cached entry stores the prompt embedding alongside the response, model, and parameters. The cache is a rolling window — entries expire after 24 hours by default (TTL configurable per team). For most deployments a Redis module with vector search capability (Redis Stack with RediSearch) is sufficient, avoiding the operational overhead of running a separate vector database. For organizations with very high query volumes, a dedicated Qdrant collection per team provides better isolation and more granular control over cache capacity.

---

## Caching Strategy

Caching in an LLM gateway has unusually high impact because LLM API calls are expensive — each cache hit eliminates a cost and a latency that are orders of magnitude larger than the cache lookup itself.

**Exact-match response cache (Redis)** is the first and cheapest cache layer. The cache key is the deterministic hash of `model + messages[] serialized + temperature + max_tokens + any other sampling parameters`. If the hash matches, the cached response is returned immediately without any provider call. This cache is most effective for templated or programmatic workloads where the same prompt string is issued repeatedly — automated report generation, batch classification jobs, CI pipeline integrations. TTL is 1 hour by default, configurable per team. Temperature = 0 requests are far more cache-friendly than temperature > 0 requests, since identical prompts produce deterministic outputs only when temperature is zero.

**Semantic response cache (Vector Store + Redis)** captures variations that exact-match misses. The incoming prompt is embedded using a small, fast embedding model (a local model like bge-small for latency, not a hosted API to avoid adding a network hop). The embedding is compared against the rolling cache of recently answered prompts. If cosine similarity exceeds the configured threshold (0.93 default, configurable per team and use case), the cached response is returned. The similarity threshold is a trade-off: a high threshold (0.97+) reduces false positives but misses many genuinely equivalent prompts; a low threshold (0.90) increases hit rate but risks returning slightly wrong answers for prompts that are close but not equivalent. Teams that work with factual or safety-critical applications should raise the threshold; teams running summarization or creative generation can lower it.

**What not to cache:** Requests with temperature > 0 can be cached but the cached response will be a specific sample rather than the expected distribution — whether this is acceptable depends on the use case. Requests that include current-time context (like "what should I do today?") should not be cached or should have very short TTLs. Requests that include unique session context (conversation history with user-specific details) will almost never hit a semantic cache and should not spend the embedding call on the check — the gateway should detect high-uniqueness prompts and skip the semantic cache check.

---

## Session Management

The LLM gateway is fundamentally stateless at the request level — each API call is independent, and the gateway does not maintain conversational context on behalf of applications. Applications manage their own conversation history and send the full `messages[]` array on every request. The gateway's session model is therefore about identity and access control, not about conversation state.

When a new team is onboarded, an admin creates team records in PostgreSQL and generates one or more gateway API keys. Each key is stored as a bcrypt hash (the raw key is shown once at generation and never again) alongside its metadata: team ID, allowed models, rate limit tier, budget ceiling, PII policy, and routing preferences. The key is immediately loaded into the Redis cache. When a key is revoked (an engineer leaves, a key is compromised), PostgreSQL is updated and a Redis invalidation is published — the key is removed from all gateway instance caches within seconds.

User-level tracking is distinct from team-level tracking. Applications can optionally pass a `x-user-id` header to the gateway, which is logged against each request for per-user analytics and per-user rate limiting. This is opt-in — applications that do not pass a user ID are tracked at the team level only. The user ID is never validated by the gateway (it trusts the application to pass a meaningful value) but is stored in the audit log for later analysis.

---

## Flow Diagrams

### Request Pipeline (Cache Miss)

```mermaid
flowchart TD
    A([Application sends POST /v1/chat/completions]) --> B[API Gateway\nTLS termination\nExtract Authorization header]
    B --> C[API Key Validation\nRedis lookup → PostgreSQL fallback\nExtract team_id, user_id, policy]
    C --> D{Key valid?}
    D -->|Invalid or revoked| E([Return 401 Unauthorized])
    D -->|Valid| F[Rate Limit Check\nToken bucket in Redis\nPer-user + per-team]
    F --> G{Rate limit OK?}
    G -->|Exceeded| H([Return 429 with Retry-After])
    G -->|OK| I[Budget Check\nRead team spend from Redis\nCompare to monthly ceiling]
    I --> J{Budget OK?}
    J -->|Exceeded| K([Return 429 Budget Exceeded])
    J -->|OK| L[PII Redaction Service\nScan prompt for PII\nApply team policy]
    L --> M{PII policy result?}
    M -->|Block| N([Return 400 Policy Violation])
    M -->|Redact and proceed| O[Prompt with PII redacted]
    M -->|Pass| P[Original prompt]
    O --> Q[Semantic Cache Check\nEmbed prompt with local model\nCompare against rolling cache index]
    P --> Q
    Q --> R{Cache hit?\nCosine sim ≥ threshold}
    R -->|Hit| S[Return cached response\nLog cache hit to audit log\nIncrement cost counter at 0 cost]
    S --> T([Response to application])
    R -->|Miss| U[Routing Engine\nSelect provider + model\nbased on rules + health + cost]
    U --> V{Routing decision}
    V -->|OpenAI| W[Forward to OpenAI\nStream tokens back via SSE]
    V -->|Anthropic| X[Forward to Anthropic\nTranslate to Messages API format\nStream tokens back]
    V -->|Self-hosted vLLM| Y[Forward to internal vLLM\nStream tokens back]
    W --> Z[Async post-processing\nWrite to response cache\nWrite audit log entry\nIncrement cost counters]
    X --> Z
    Y --> Z
    Z --> AA([Stream response to application])
```

---

### Provider Fallback Flow

```mermaid
flowchart TD
    A([Routing Engine selects primary provider]) --> B[Forward request to primary]
    B --> C{Provider response}
    C -->|200 OK streaming| D[Proxy tokens to caller\nRecord latency + tokens\nCircuit remains closed]
    D --> E([Done])
    C -->|429 Rate Limited| F[Record failure in circuit breaker\nApply provider-level backoff]
    F --> G{Circuit breaker threshold\nexceeded for primary?}
    G -->|No| H[Retry after backoff\nmax 2 retries]
    H --> B
    G -->|Yes - circuit opens| I[Route to secondary provider\nper fallback config]
    C -->|5xx Server Error| F
    I --> J{Secondary available?}
    J -->|Yes| K[Forward to secondary\nProxy tokens to caller]
    K --> L[Log fallback event\nAlert on-call if sustained]
    L --> E
    J -->|No secondary configured| M{Self-hosted fallback available?}
    M -->|Yes| N[Route to self-hosted vLLM]
    N --> E
    M -->|No| O([Return 503 Service Unavailable\nwith retry hint])
```

---

### Admin Configuration Update Flow

```mermaid
flowchart TD
    A([Admin updates routing rule\nor rate limit via Admin API]) --> B[Validate admin JWT\nCheck admin role in PostgreSQL]
    B --> C{Valid admin?}
    C -->|No| D([Return 403 Forbidden])
    C -->|Yes| E[Write updated config\nto PostgreSQL\ntransactional]
    E --> F{Write successful?}
    F -->|Failed| G([Return 500\nconfig not changed])
    F -->|Success| H[Publish invalidation event\nto Redis pub/sub channel:\nconfig-updates]
    H --> I[All gateway instances\nreceive pub/sub message]
    I --> J[Each instance reloads\naffected config from PostgreSQL\nwithin 1-2 seconds]
    J --> K[New config active\nacross all instances]
    K --> L([Admin sees success response\nnew rule takes effect immediately])
```

---

## API Design

The gateway exposes four API layers: the external-facing provider-compatible API that applications call, an internal metadata API used by the gateway's own components, an admin API for configuration management, and an MCP server interface for tool-calling integrations.

### 1. External Application API (Provider-Compatible)

The external API is intentionally compatible with OpenAI's Chat Completions API format. Applications need only change their `base_url` and `api_key` — no code changes to prompt structure, response parsing, or streaming handling.

**Chat Completions (primary endpoint)**

```
POST /v1/chat/completions
Authorization: Bearer <gateway-api-key>
Headers:  x-user-id (optional), x-project-id (optional)
Body:    { model, messages[], temperature, max_tokens, stream, ... }
Returns: OpenAI-compatible ChatCompletion object
         or SSE stream if stream: true
```

Gateway-specific extensions are passed as custom headers rather than body parameters to avoid breaking OpenAI SDK compatibility. `x-gateway-routing-hint` overrides the routing engine decision for a specific call; `x-gateway-cache-ttl` sets a per-request cache TTL override.

```
GET  /v1/models               — list available models across all configured providers
POST /v1/embeddings           — proxy embedding requests (same routing + logging)
```

**Usage and cost**

```
GET  /v1/usage
Params:  start_date, end_date, group_by: "model"|"user"|"project"
Returns: { usage: [{ period, model, input_tokens, output_tokens, cost_usd }] }
```

Teams use this endpoint to build internal dashboards showing AI spend broken down by project and model. It reads from the PostgreSQL usage summary tables.

### 2. Internal Gateway APIs

These run within the gateway process or as separate internal services, not exposed externally.

**PII Redaction Service**

```
POST /internal/v1/pii/scan
Body:    { text, team_id }
Returns: {
  action: "pass" | "redact" | "block",
  redacted_text?: string,
  findings: [{ type: "email"|"ssn"|"name"|..., start, end, confidence }]
}
```

**Routing Engine**

```
POST /internal/v1/route
Body:    { model_requested, team_id, estimated_tokens, latency_priority }
Returns: {
  provider: "openai" | "anthropic" | "azure_openai" | "self_hosted",
  model: string,
  endpoint_url: string,
  routing_reason: string
}
```

The `routing_reason` field is logged with the audit record — it explains why a specific provider was chosen, which is critical for debugging unexpected routing behavior.

### 3. Admin API

```
POST /admin/v1/teams                     — create team, generate API keys
POST /admin/v1/teams/{id}/keys           — issue new API key for team
DEL  /admin/v1/teams/{id}/keys/{key_id}  — revoke key immediately

POST /admin/v1/routing-rules             — create or update routing rule
GET  /admin/v1/routing-rules             — list all rules with effective priorities

POST /admin/v1/budgets                   — set monthly budget ceiling per team
GET  /admin/v1/budgets/usage             — current spend vs budget for all teams

GET  /admin/v1/audit-logs
Params:  team_id, start_time, end_time, model, page
Returns: { logs: [{ timestamp, team_id, user_id, model, tokens, cost, action }] }
```

### 4. MCP Server Interface

The gateway exposes an MCP (Model Context Protocol) server so that MCP-compatible LLM clients — Claude Desktop, Cursor, other MCP hosts — can discover and call the gateway's tools directly.

```
GET  /mcp/v1/tools                       — tool discovery (returns schemas for all registered tools)
POST /mcp/v1/tools/call
Body:    { name, arguments: {} }         — MCP-standard tool call format
Returns: { content: [{ type: "text", text: "..." }] }
```

This allows internal tools that route through the gateway — document search, database lookup, internal API calls — to be exposed to MCP-compatible clients without any additional integration work. The MCP router translates MCP protocol calls into internal tool execution calls, keeping the internal APIs MCP-agnostic.

### Keeping Latency Low

The gateway's own overhead must stay under 50ms added latency. The primary tactics are: keeping the API key validation in Redis (sub-millisecond) rather than PostgreSQL, parallelizing the PII scan and cache check where the PII scan result is not needed to determine whether to check the cache, using connection pooling to all upstream providers to avoid TCP handshake overhead per request, and avoiding synchronous writes to the audit log on the critical path — log entries are written asynchronously via an in-process queue after the response begins streaming.

---

## API Gateway & Load Balancing

The LLM gateway itself acts as an API gateway for LLM traffic, but it also sits behind an outer infrastructure gateway layer for the organization's network edge. The outer layer handles SSL termination, DDoS protection, and coarse-grained IP-based rate limiting. The LLM gateway layer handles everything LLM-specific.

TLS 1.3 is enforced for all incoming connections at the outer gateway. The LLM gateway receives plain HTTP from the outer gateway within the private network, which keeps the application-level implementation simpler. For connections to external LLM providers, the gateway acts as a TLS client — it maintains persistent TLS connections to each provider with connection pooling and session resumption so that provider connections are reused across requests. Establishing a new TLS connection to OpenAI adds 80-150ms of handshake overhead; a warm persistent connection adds essentially zero. Maintaining a pool of 10-20 warm connections per provider is standard practice for a high-volume gateway.

Load balancing across gateway instances uses round-robin with a twist: streaming requests are long-lived connections (a streaming response might last 10-30 seconds), so least-connections is actually the right strategy here rather than round-robin. An instance handling many concurrent long-running streams should not receive more traffic while under load. Health checks ping `/health` every 5 seconds. Because the gateway holds no request state (no session stickiness), any instance handles any request and failures are transparent.

Rate limiting at the gateway layer enforces per-user and per-team token buckets stored in Redis. The token bucket implementation uses a Lua script in Redis for atomicity — a single script increments the counter and checks the limit in one atomic operation, avoiding the race condition of a separate read-then-increment approach. This guarantees correctness under concurrent requests from the same user across multiple gateway instances. The bucket refills at the configured rate (e.g., 100 tokens/minute for standard tier), and burst allowance is encoded as the initial bucket size.

Circuit breakers protect the gateway from cascading failures when providers are degraded. Each provider has an independent circuit breaker tracked in Redis so the state is shared across gateway instances — if OpenAI trips the circuit on instance A, instance B does not need to also observe failures before routing away. The breaker uses a sliding window of the last 30 seconds of requests to the provider, opening when the error rate exceeds 30% or the P95 latency exceeds 5 seconds. When open, the breaker routes to the next configured provider in the fallback chain without even attempting the primary.

---

## Key Design Decisions & Trade-offs

**Unified OpenAI-compatible API surface.** The decision to make the gateway API compatible with OpenAI's Chat Completions format means existing applications need no code changes to onboard. The alternative — a gateway-specific API format that is provider-agnostic — requires every application to update their HTTP client code. The trade-off is that the gateway must translate between OpenAI format and Anthropic's Messages API format, Cohere's format, and so on, which adds translation logic per provider. This is acceptable because the translation is well-understood and provider-specific, and the benefit of drop-in compatibility across the organization outweighs the maintenance of translation adapters.

**PII redaction before forwarding versus PII blocking.** The initial design blocked any prompt containing PII and returned an error, forcing applications to handle PII sanitization themselves. This created too much friction — applications have legitimate reasons to process data containing names or email addresses, and they should not be penalized with hard errors. The current design opts for configurable policy per team: redact (replace with `[REDACTED_EMAIL]`), audit-only (log the detection but forward the prompt), or block. Redaction is the default for external providers; audit-only is the default for the self-hosted provider since the data stays within the organization's network. Teams in heavily regulated domains (HIPAA, financial services) can configure hard blocking.

**Semantic caching with configurable thresholds.** A single global similarity threshold for semantic caching is wrong — different use cases have radically different tolerance for approximate responses. A creative writing prompt at threshold 0.92 might return a cached story that is close but not the same as what a fresh generation would produce, which is acceptable. A factual lookup at threshold 0.92 might return a response to a slightly different question, which is not acceptable. Making the threshold configurable per team and defaulting it to the conservative side (0.95) is the right compromise. Teams that understand their use case can lower it.

**Cost tracking in Redis with async persistence.** Real-time cost counters in Redis give instant spend visibility without database write overhead on the critical path. The risk is that Redis is not durable by default — a Redis failure could lose recent counter increments, causing spend tracking to undercount. The mitigation is twofold: Redis persistence (AOF mode) is enabled so counter state survives restarts, and the PostgreSQL usage summaries are reconciled from the audit log nightly, providing a durable ground truth that can correct any Redis discrepancy.

**Circuit breaker state in Redis versus in-process.** Storing circuit breaker state in Redis rather than in process memory means all gateway instances share a single view of provider health. If OpenAI starts throwing 429s, all instances immediately route to the fallback rather than each instance needing to independently observe enough failures to trip its own local circuit. The trade-off is that Redis becomes a dependency for the circuit breaker itself — if Redis is unavailable, each instance falls back to in-process circuit breaker state. This is acceptable because Redis unavailability is a more severe failure than a single provider being degraded.

**Separate audit log from operational database.** Storing audit logs in S3 in write-once mode (rather than in PostgreSQL alongside operational data) provides the tamper-evident property that compliance requires, but at the cost of making ad-hoc log queries slower (S3 Select versus a database query). The Kafka → Elasticsearch pipeline feeds a live search interface for recent logs, covering the operational case. The S3 archive covers compliance, litigation holds, and long-term retention. This split serves both needs without compromising either.

---

## Failure Modes & Mitigations

**Primary LLM provider outage.** The most common and most impactful failure mode. Mitigation: circuit breaker per provider, configured fallback chain (primary → secondary → self-hosted), with automatic failover that fires within seconds of the circuit opening. Operators are alerted when the circuit opens for any provider so they can investigate, but the system continues serving traffic automatically.

**Redis unavailability.** Redis failure affects API key cache, rate limiting, cost tracking, and circuit breaker state simultaneously. Mitigation: for API key validation, fall back to PostgreSQL direct queries (slower but correct). For rate limiting, fail open with logging (skip the rate limit check rather than blocking all traffic). For cost tracking, buffer increments in-process and flush when Redis recovers. For circuit breakers, fall back to in-process state. Redis unavailability should be treated as a P0 incident regardless.

**PII model misclassification.** The NER model may miss PII (false negative) or incorrectly flag legitimate content as PII (false positive). False negatives are the more dangerous failure in regulated industries. Mitigation: layer regex patterns (deterministic) with the NER model (probabilistic), requiring both to agree before marking safe. For high-risk data categories (SSN, financial account numbers), use regex-only detection which has no false negatives by design. False positive rates are measured weekly against a labeled test set and model updates are deployed when false positive rate exceeds 0.5%.

**Cache serving stale responses.** A cached response becomes incorrect if the underlying facts change — a product description was updated, a policy was revised. Mitigation: cache TTLs keep responses fresh at the cost of cache hit rate. Teams that work with frequently changing factual content should use short TTLs (5-15 minutes) or disable semantic caching entirely. Exact-match caching has the same staleness risk but at least the cache key is deterministic and exact — updating the prompt (e.g., adding a current date) immediately misses the cache.

**Routing engine sending traffic to wrong model.** A routing rule misconfiguration could route sensitive data to an external provider that should only go to self-hosted, or route expensive tasks to a cheap model that produces poor results. Mitigation: routing rule changes go through the admin API with required `reason` field, which is audit-logged. A staging environment validates routing rule changes against a set of canary requests before production deployment. Alerts fire when the ratio of external-to-internal provider routing deviates significantly from historical baseline.

---

## Scaling Considerations

The gateway is stateless at the request level — all state (API keys, rate limits, cost counters, circuit breaker state) lives in Redis and PostgreSQL. This means horizontal scaling is as simple as adding gateway instances behind a load balancer. The primary scaling bottleneck is Redis, which serializes all counter increments. At very high request rates (thousands per second), Redis counter operations can become a bottleneck. The mitigation is to pre-aggregate in-process counters over short windows (100ms) and write the aggregate to Redis in a single operation, reducing Redis write frequency by 100x for any given request rate.

Streaming connections are the other scaling constraint. Each streaming response holds a long-lived connection to both the upstream provider and the downstream application — a gateway instance handling 1,000 concurrent streaming requests is holding 2,000 open TCP connections. Async I/O (asyncio in Python, Goroutines in Go) handles this efficiently without a thread-per-connection model. Right-sizing gateway instance memory for connection overhead (roughly 5-10MB per streaming connection at peak buffer size) prevents OOM failures under high concurrency.

The audit log is a write-heavy workload that must not slow down the request path. Writing to S3 asynchronously via an in-process buffer queue decouples the audit log write from the response latency. The buffer queue provides backpressure — if S3 writes fall behind (network issue, S3 throttling), the queue depth increases and triggers an alert. If the queue fills to capacity, audit log writes are dropped with an error counter incremented (and later reconciled from the Kafka topic as a safety net).

Provider connection pools need scaling proportional to request throughput. Each gateway instance maintains a connection pool per provider. Pool size defaults to 50 connections per provider and is tuned based on observed concurrent request count. When throughput grows, increasing pool size and adding gateway instances scales the outbound connection capacity to providers proportionally.

---

## Tech Stack

**Language:** Go is the preferred language for the gateway core — it has excellent async I/O for streaming, low per-connection overhead for managing thousands of concurrent streams, fast compilation, and a strong HTTP library ecosystem. Python is the right choice only if the team is exclusively Python-oriented, since Python's GIL creates overhead for high-concurrency async workloads.

**API framework:** Go's `net/http` with `chi` or `fiber` for routing. The gateway is not a complex application — it is primarily a proxy with middleware, and a lightweight HTTP framework is the right fit. Avoid heavy frameworks that add request processing overhead.

**PII detection:** Microsoft Presidio (Python service) for NER-based PII detection — it supports 15+ PII entity types out of the box and is production-hardened. Deployed as a separate lightweight sidecar service to keep the gateway core in Go. Regex patterns for structured PII (SSN, email, credit card) run in the gateway core without a service call.

**Vector cache:** Redis Stack with RediSearch for the semantic cache — avoids running a separate vector database for a use case that is essentially a rolling 24-hour window. For organizations with very high volume (millions of requests per day), Qdrant provides better performance and more granular control.

**Provider SDKs:** Official OpenAI Go client for OpenAI and Azure OpenAI. Anthropic's Go SDK for Claude models. For self-hosted vLLM, the OpenAI-compatible API means the same OpenAI client works with a different base URL.

**Audit log:** Kinesis Data Firehose (AWS) or Pub/Sub with Dataflow (GCP) for streaming audit events to S3/GCS. Elasticsearch for the live audit log search interface fed from Kafka.

**Observability:** Prometheus for gateway metrics (request rate, error rate, provider latency P50/P95/P99, cache hit rate, cost per team). Grafana dashboards. Jaeger for distributed tracing of requests through the gateway components. PagerDuty for alerting on provider circuit breaker opens and budget threshold breaches.

---

## Cost Considerations

The gateway's own infrastructure cost is modest compared to the LLM API costs it manages. A small fleet of Go gateway instances (2-4 instances for high availability) handles millions of requests per day. Redis is the most critical infrastructure cost — a Redis Cluster with sufficient memory for the rate limit counters, cost counters, API key cache, and semantic cache vector index runs $200-500/month on managed cloud depending on memory capacity.

The most valuable cost optimization the gateway enables is organization-wide semantic caching. At a 20-30% cache hit rate across all teams — realistic for organizations where multiple teams run similar workflows — the gateway pays for itself many times over in eliminated LLM API calls. Measuring and reporting cache hit rate per team in the usage dashboard creates an incentive for teams to structure their prompts in ways that are more cache-friendly.

Model routing based on cost is the second major cost lever. Many tasks that teams default to GPT-4o actually perform adequately on GPT-4o mini or Claude Haiku at 10-30x lower cost per token. The routing engine can enforce cost-conscious routing rules: classify incoming requests by complexity and route simple classification or extraction tasks to cheaper models automatically. Teams can configure a cost ceiling per project — requests that would exceed the ceiling are downgraded to a cheaper model unless the application explicitly overrides. Budget dashboards surfacing per-team and per-project spend make cost optimization a shared organizational priority rather than invisible infrastructure overhead.

---

## Monitoring & Observability

**Provider health dashboard** is the operational heartbeat of the gateway. Track request rate, error rate, P50/P95/P99 latency, and token throughput for each provider in real time. Circuit breaker open/closed state for each provider should be prominently visible. When a provider is degraded, operators should be able to see the degradation, confirm fallback routing is active, and estimate when the primary provider has recovered — all from a single dashboard view.

**Cost tracking per team** is the most-used operational view for non-engineering stakeholders. Track daily, weekly, and monthly spend per team against their budget ceiling. Show the trend line and projected end-of-month spend based on current run rate. Alert team leads at 80% and 95% budget consumption. Make the spend visible to teams rather than surprising them with unexpected overages at month end.

**Cache hit rate** should be tracked per team and per model. Low cache hit rates on workloads that should be highly cacheable (batch classification jobs, templated report generation) indicate either overly short TTLs, insufficiently normalized prompts (extra whitespace or timestamp variations breaking exact-match caching), or similarity thresholds set too high for the use case. Cache hit rate is both a cost metric and a quality-of-service metric.

**PII detection false positive rate** must be tracked continuously. A high false positive rate means legitimate business prompts are being blocked or corrupted, which creates friction for applications. Track the number of PII findings per policy action (redacted, blocked, logged) per team and alert when the false positive rate exceeds a threshold. Teams should be able to report false positives through the admin API to feed back into model retraining.

**Audit log completeness** — the fraction of completed requests that have a corresponding audit log entry — should be 100%. Any gap between request count and audit log count indicates a logging failure, which is a compliance concern. Track this gap and alert if it exceeds 0.1%. The nightly reconciliation between audit log entries and PostgreSQL usage summaries provides an automatic consistency check.
