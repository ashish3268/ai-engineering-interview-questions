# How Do You Design for Latency vs Quality Trade-offs in AI Systems?

## Overview

Latency vs quality is the fundamental tension in every production AI system. A model that takes 30 seconds to respond with a near-perfect answer and a model that responds in 300ms with a good-enough answer are solving different product problems, and the right point on that spectrum depends entirely on the use case, the SLA tier, and the user's expectations in that moment. A well-designed AI system doesn't make a single latency/quality trade-off at architecture time — it makes the trade-off dynamically, per-request, based on query complexity, user tier, and system load. This system design covers how to build infrastructure that supports a full range of trade-off strategies: model cascades that route simple queries to cheap fast models and complex queries to expensive slow ones, speculative decoding that generates tokens faster without degrading quality, semantic and KV caching that eliminates inference entirely for common queries, approximate nearest neighbor search that trades a fraction of retrieval precision for milliseconds of latency, and SLA tier routing that applies different latency budgets to different customer classes.

---

## Requirements

### Functional

The system must route queries to the appropriate model tier based on complexity classification, apply semantic caching to avoid redundant LLM calls, support streaming responses so users see output before generation completes, implement speculative decoding where the infrastructure supports it, offer configurable SLA tiers (standard, premium, batch) with different latency budgets and model quality settings, measure and report latency at each pipeline stage, support early exit mechanisms that return partial results when a quality threshold is reached, and pre-fetch context or warm model state for predictable query patterns. The system must make these trade-offs transparently so engineers can tune them per use case without rearchitecting the pipeline.

### Non-Functional

The latency targets vary by tier: premium tier targets first token under 500ms and p99 under 3 seconds, standard tier targets first token under 1 second and p99 under 8 seconds, and batch tier accepts minutes-to-hours with no streaming requirement but higher quality expectations. The system must measure latency accurately at the component level (time to first token, time per token, end-to-end), not just at the API boundary. Quality regressions from latency optimizations must be detectable — you need to know when a cascade routing decision or cache hit produces a noticeably worse response. The system should be composable: adding a new trade-off strategy (say, a new smaller model for a specific query type) should not require rewriting the pipeline.

---

## High-Level Architecture

The system is built around a **Request Router** that sits between the API gateway and the model serving layer, making per-request decisions about which trade-off strategies to apply. Each strategy is an independently deployable component that the router can invoke.

```
  User Request
       │
       ▼
  API Gateway
  JWT + SLA tier extraction
       │
       ▼
  Request Router
  (per-request trade-off decisions)
       │
   ┌───┴──────────────────────────────────┐
   ▼           ▼            ▼             ▼
Semantic    KV Cache    Complexity    SLA Tier
 Cache      Check       Classifier    Budget
 Check     (prefix      (small LLM    (available
(vector     match)       or rules)     latency)
similarity)    │             │             │
   │           └─────────────┴─────────────┘
   │                         │
   │ Cache hit                │ Cache miss
   ▼                         ▼
Return cached           Model Cascade Router
result                  (route to tier 1, 2, or 3)
                             │
                 ┌───────────┼───────────┐
                 ▼           ▼           ▼
            Small Model  Medium Model  Large Model
            (e.g.        (e.g.         (e.g. GPT-4o
            GPT-4o mini) Claude        Claude 3.7
            <200ms TTFT) Haiku)        Sonnet)
                 │           │           │
                 └─────────────────────────┘
                             │
                      Early Exit Check
                      (quality threshold)
                             │
                        Response
                        (stream or batch)
                             │
                     Async: update caches
                     measure quality signal
```

---

## Key Components

**Request Router** is the decision engine for every incoming request. It evaluates the request against a priority-ordered set of strategies: check the semantic cache first (cheapest win), then the KV cache, then classify query complexity, then apply SLA tier budget constraints, then route to the appropriate model tier. The router is implemented as a fast synchronous pipeline — it must complete its decisions in under 30ms to stay within the latency budget. All downstream model calls and cache lookups are I/O-bound, so async execution is essential: the router fires non-blocking calls to the semantic cache, the KV cache check, and the complexity classifier simultaneously, waits for all three, and makes the routing decision with the full picture.

**Semantic Cache** stores embeddings of recent queries alongside their responses. Before any model call is made, the incoming query is embedded (fast, ~20ms) and compared against the cache using cosine similarity. If a query is within the similarity threshold (typically 0.92–0.95), the cached response is returned directly — no model call at all. The threshold is the key tunable: a lower threshold (0.90) catches more cache hits but risks returning responses that aren't quite right for the specific query. A higher threshold (0.97) is very conservative but only catches near-exact matches. For most production systems, 0.92–0.93 hits a good balance. The semantic cache is the single highest-leverage latency optimization in this system — a cache hit turns a 2-second LLM call into a 50ms response.

**Model Cascade** implements a small-to-large routing strategy where queries are first attempted with a small, fast model, and escalated to a larger model only when the small model's output doesn't meet quality criteria. The simplest form is the two-stage cascade: the query goes to the small model first, the output is evaluated by a lightweight quality judge (another small model, or a set of heuristics), and if quality is below threshold, the large model is called. The more sophisticated form is a three-tier cascade where the router classifies query complexity upfront and routes directly to the appropriate tier — simple factual queries go to the small model without trying the medium model first, complex reasoning queries go directly to the large model without wasting time on the small model. The upfront complexity classifier is a small model (GPT-4o mini or a fine-tuned classifier) that runs fast and produces a routing signal with high accuracy for clearly simple or clearly complex queries, deferring to cascade escalation for ambiguous cases.

**KV Cache (Prefix Cache)** exploits the structure of prompts that share a common prefix. When many requests share the same system prompt, document context, or conversation prefix, the key-value attention states for that shared prefix only need to be computed once — subsequent requests that share the prefix reuse the cached KV state and only compute the unique suffix. This is implemented at the model serving layer (vLLM's prefix caching, SGLang's RadixAttention) and is transparent to the application layer. The application layer can maximize KV cache hits by: placing shared context (system prompts, retrieved documents) at the beginning of the prompt rather than the end, using the same system prompt across requests of the same type, and batching requests with similar prefixes together when latency allows.

**Speculative Decoding** is a hardware-level optimization for autoregressive generation that runs a small draft model in parallel with the main model. The draft model speculatively generates N tokens ahead; the main model verifies all N tokens in a single forward pass (which is much cheaper than N sequential forward passes). When the speculative tokens are correct, they're accepted as output, which can yield 2–3x throughput improvement without any quality degradation. The speed gain is highest when the small draft model's speculation is accurate (which is common for predictable continuations and factual responses) and lower when the output is creative or unpredictable. vLLM and TensorRT-LLM both support speculative decoding natively.

**Approximate Nearest Neighbor Search** introduces a controlled retrieval accuracy trade-off for RAG pipelines. Exact nearest neighbor search is linear in the number of vectors — it gets slower as the corpus grows. ANN algorithms (HNSW, IVF-PQ) trade a small amount of recall accuracy for dramatically faster search by not guaranteeing they find the globally nearest neighbor, only a very good approximation. In practice, for well-tuned HNSW indexes, the accuracy loss is under 1% at 100x the query speed of exact search. The tunable parameters are the index's `ef_construction` (quality of the index build) and `ef_search` (quality of the query, traded directly for speed). For latency-sensitive retrieval, lower `ef_search` values (e.g., 50) are appropriate; for highest-recall applications, higher values (200+) at the cost of slower queries.

**Early Exit** is a pattern where the system returns a partial or preliminary result as soon as it crosses a quality threshold, rather than waiting for full generation to complete. In the context of LLM generation, this manifests as stopping generation when a natural completion point is reached rather than generating the full maximum token limit. More structurally, early exit applies when a cascade system gets a sufficiently high-confidence answer from the small model in stage one — rather than always escalating to the large model, the system exits the cascade early. The quality signal for early exit is typically a combination of: the model's own confidence (log probability of the generated tokens), a lightweight judge model's score on the partial output, or structural heuristics (the response ends with a natural sentence boundary, the response contains a required field).

**Async Pre-fetching** reduces perceived latency by starting expensive operations before the user's explicit request arrives. In a multi-turn conversation, after the current response is delivered, the system can predict what the user is likely to ask next based on the conversation trajectory and begin pre-embedding likely follow-up queries, pre-fetching relevant context chunks, or even warming the KV cache with the next turn's likely prefix. This prediction doesn't need to be perfect — even a 50% hit rate on pre-fetching the right context eliminates retrieval latency for half of follow-up queries.

---

## Data Flow

1. A request arrives at the API gateway, which validates the JWT and extracts the user's SLA tier (premium, standard, or batch) from their token claims. The SLA tier determines the latency budget for the request, which is attached to the request context and passed to all downstream components.
2. The Request Router receives the request and fires three parallel operations: embed the query for semantic cache lookup, check the KV cache for a matching prompt prefix, and run the query through the complexity classifier.
3. If the semantic cache returns a hit above the similarity threshold, the cached response is immediately streamed back to the user. The cache hit is logged with the similarity score for quality monitoring.
4. If there's no semantic cache hit, the router waits for the complexity classifier result. The classifier returns a tier recommendation (small / medium / large model) based on the query's estimated reasoning requirements, token count, and domain.
5. The router cross-references the classifier's tier recommendation with the SLA tier's latency budget. If a premium-tier user gets classified as "large model" but the latency budget is tight, the router may override to "medium model" and note this in the request trace. If a batch-tier user gets classified as "simple," the router may still use the large model since batch requests have no latency constraint.
6. The request is dispatched to the selected model tier. If the model serving layer has a KV cache hit on the prompt prefix, generation starts from the cached state, shaving meaningful time off the prefill phase.
7. As tokens are generated, they are streamed to the user if streaming is enabled for their tier (streaming is on for premium and standard, off for batch). The early exit logic monitors the generation and can terminate it early if quality criteria are met.
8. If the cascade strategy is in use for this request and the small model's output score falls below the quality threshold (assessed by a lightweight judge or log probability check), the output is discarded and the request is re-sent to the next tier in the cascade. A flag in the response metadata records that the response came from the escalated tier.
9. After the response is delivered, async operations update the semantic cache with the query embedding and response, write latency metrics for each pipeline stage to the observability system, and pre-fetch likely next-turn context if the conversation trajectory supports it.
10. Latency at each stage (semantic cache lookup, complexity classification, KV cache check, model prefill, time to first token, generation time per token, total) is recorded in the distributed trace for the request.

---

## Workflow Orchestration

The Request Router's internal decision pipeline needs to be fast and parallel to not eat into the latency budget. The router fires the semantic cache lookup and complexity classifier simultaneously — both return quickly (under 50ms for the cache lookup, under 100ms for the classifier), and the routing decision is made with both results available. This parallel fan-out means the classification cost is effectively hidden within the cache lookup time, adding near-zero overhead to the critical path.

The cascade escalation workflow is where orchestration adds real value. When a request needs to escalate from the small model to the large model, the system shouldn't simply discard the small model's output and start over. Instead, the cascade uses the small model's output as a draft that the large model conditions on — or uses the small model's partial generation to warm the context for the large model's prefill. In practice, the escalation adds 300–500ms of overhead (small model generation + quality check + large model prefill from draft), but this is often better than the 800ms–1.5s it would take the large model to run from scratch, because the KV cache for the shared prefix is already warm.

Batch request processing uses a different orchestration model. Batch requests are queued in Redis or SQS, processed by a dedicated worker pool that is separate from the interactive request path, and use larger batch sizes (grouping 10–50 similar requests together) to improve GPU utilization and reduce per-token cost. The batch worker also has time to apply more aggressive quality-first optimizations: it can use larger models, higher temperature for creative tasks, more retrieved context, and more careful prompt construction without worrying about streaming latency.

---

## Database Design

The trade-off system's storage requirements are dominated by the caching layers, which are the primary mechanism for latency reduction, and the measurement infrastructure, which is needed to validate that trade-offs are working as intended.

**Cache — Redis** serves the semantic cache (query embeddings and cached responses), the KV cache metadata (which prompt prefixes have cached states in the model servers, keyed by prefix hash), the SLA tier configuration (per-user overrides, per-tenant defaults), and the classifier result cache (for repeated identical queries, the classifier result itself is cached so the classifier isn't called on every request). Redis is the right choice for all of these because they are key-value access patterns that need sub-millisecond reads and benefit from TTL-based expiry. The semantic cache TTL should reflect how quickly your knowledge base changes — a system with daily knowledge updates should expire semantic cache entries within 24–48 hours to prevent stale cached responses.

**Vector Database — Qdrant or pgvector** stores the semantic cache embeddings for similarity lookup. This is a specialized query pattern (ANN search, not key-value lookup) that Redis can't handle — Redis modules like RedisSearch can do approximate vector search but at much smaller scale than a purpose-built vector database. The semantic cache collection is separate from any RAG retrieval collections: it has different indexing parameters (optimized for high-throughput concurrent queries rather than maximum recall), different metadata (response text, model used, timestamp, hit count), and a different TTL management strategy (expiry based on document staleness rather than time-since-access).

**Relational Database — PostgreSQL** stores the latency measurement records and quality signal records that power the monitoring and optimization feedback loop. Every request produces a latency record: request ID, model tier used, cache hit type (semantic / KV / none), SLA tier, time to first token, tokens per second, total latency, and quality score if an evaluator was run. These records are the primary data source for understanding whether trade-off strategies are working and for tuning thresholds. Partitioning by day keeps queries fast as the table grows. For high-traffic systems, the latency records can be streamed to a columnar warehouse (BigQuery, Redshift) for analysis without impacting the transactional database.

**Object Storage — S3** stores the quality evaluation logs: the full request, response, quality judge output, and the routing decision rationale for a sampled fraction of requests. This is the audit trail for understanding why specific routing decisions were made and whether quality judges are calibrated correctly. Full request/response pairs are expensive to store for all requests, so sampling (1–5% of requests, plus all escalations and all low-quality-score responses) provides a representative log without prohibitive storage costs.

---

## Caching Strategy

The caching architecture has five distinct layers, each targeting a different stage of the request path and a different cost driver.

**Semantic query cache** is the first and most valuable cache check. Before any model call, the query is embedded and compared against cached query embeddings in the vector database. A hit means zero LLM cost, zero retrieval cost, and sub-100ms total latency instead of 2–4 seconds. The threshold tuning is critical: too low and you serve wrong responses; too high and hit rates are negligible. For most applications, 0.92–0.94 cosine similarity is a good starting point, with the threshold monitored and tuned based on quality feedback on cache-served responses. Different query types warrant different thresholds — factual Q&A can use a lower threshold (the same factual question has the same correct answer), while creative or opinion-based queries should use a higher threshold or not be cached at all.

**KV cache (prompt prefix caching)** operates at the model serving layer and is transparent to the application. The application layer maximizes KV cache hits by structural discipline in prompt construction: system prompts at the very beginning (never varying), shared document context in a fixed position immediately after (never shuffled), conversation history next, and the user query last. When vLLM's prefix caching is enabled, requests that share the same first K tokens of their prompt skip recomputing attention states for those tokens. For RAG applications where 20 document chunks appear in every prompt for a given collection, this is a substantial saving — potentially eliminating 40–60% of the prefill computation time.

**Embedding cache** prevents re-embedding the same query text on every request. The embedding call adds 20–50ms and costs a small amount per call — not expensive individually, but at high volume it adds up. An LRU in-memory cache on the request router (keyed by normalized query text hash) covers repeated queries within the same service instance. A shared Redis cache covers the same optimization across all instances. TTL is effectively indefinite since the same text always produces the same embedding from the same model version.

**Result cache for expensive multi-step pipelines** applies to use cases like document summarization or complex analysis where the same document or query produces a long-running pipeline result. Rather than re-running the pipeline for every request, the result is cached with a TTL tied to the source document's freshness. The cache key includes the document hash and the pipeline configuration hash so changes to either invalidate correctly.

**CDN caching for static assets** is a last layer that applies to the delivery of UI assets, pre-computed static responses (FAQ pages, documentation summaries), and publicly cacheable API responses. Not directly part of the LLM trade-off system, but worth noting as a layer that prevents unnecessary load from reaching the application at all.

The most important decision about caching is what not to cache. Personalized responses that depend on user memory, session context, or user-specific permissions should not be cached with only the query text as the key. Real-time responses where freshness is a product requirement (live data feeds, time-sensitive queries) need very short TTLs or explicit cache bypass. Responses to low-frequency, highly specific queries have near-zero cache hit rates and add cache storage overhead without benefit — a minimum frequency threshold before a response is cached prevents the cache from filling with one-hit wonders.

---

## Session Management

Session management in a latency-optimized system is primarily about warm-starting state that would otherwise need to be loaded on every request. Two aspects of session state have direct latency implications: the conversation history (needed to build the prompt for multi-turn conversations) and the user's SLA tier and configuration (needed to make routing decisions).

The conversation history is stored in Redis with a sliding TTL. On every request, the orchestrator loads the session from Redis as part of the parallel pre-processing step — it fires the Redis fetch simultaneously with the semantic cache lookup and complexity classification, so the session load adds zero incremental latency to the critical path. If the Redis TTL has expired, the session is loaded from MongoDB (the persistent backing store), reconstructed in Redis, and the request proceeds. The cold path (Redis miss) adds 50–100ms for the MongoDB fetch — this is acceptable because it only happens on session restart after a long gap in activity.

For premium-tier users where latency is particularly critical, session pre-warming is a useful optimization: when a premium user's session expires in Redis (TTL nearing zero), the system proactively refreshes it rather than waiting for the cold path on their next request. This converts all cold-path session loads to warm-path for active premium users.

SLA tier configuration is stored as a claim in the user's JWT, which the API gateway extracts and forwards to the Request Router as a trusted header. This means the routing decision has access to the SLA tier without any database lookup — the JWT is the source of truth, and the data is on the request. Per-tenant configuration overrides (a specific organization that has negotiated a custom latency SLA) are cached in Redis and refreshed on a 5-minute TTL so changes don't require infrastructure restarts.

---

## Flow Diagrams

### Request Routing and Cascade

```mermaid
flowchart TD
    A([User sends query]) --> B[API Gateway\nValidate JWT\nExtract user_id + SLA tier\nAttach latency budget]
    B --> C[Request Router\nFire parallel operations]

    C --> D[Embed query\nEmbedding model]
    C --> E[Complexity Classifier\nSmall LLM or rules engine\nSimple / Medium / Complex / Out-of-scope]
    C --> F[Load session\nRedis fetch]

    D --> G{Semantic cache hit?\nCosine sim >= threshold}
    G -->|Hit >= 0.93| H[Return cached response\nLog: cache hit + similarity score]
    G -->|Miss| I[Wait for classifier result]

    E --> I
    F --> I

    I --> J{SLA tier budget\nvs complexity tier}
    J -->|Budget sufficient\nfor classified tier| K[Route to classified tier]
    J -->|Budget too tight\nfor large model| L[Override: route to\nlower tier + flag in trace]
    J -->|Batch tier - no latency constraint| M[Route to large model\nregardless of complexity]

    K --> N{Tier selection}
    L --> N
    M --> N

    N -->|Simple / Tier 1| O[Small Model\ne.g. GPT-4o mini\nSpeculative decoding enabled\nTarget TTFT < 200ms]
    N -->|Medium / Tier 2| P[Medium Model\ne.g. Claude Haiku\nTarget TTFT < 400ms]
    N -->|Complex / Tier 3| Q[Large Model\ne.g. GPT-4o\nTarget TTFT < 800ms]

    O --> R[Stream tokens to user]
    P --> R
    Q --> R

    R --> S{Early exit check\nfor cascade path}
    S -->|Quality sufficient\nor not cascade| T[Continue streaming\nto completion]
    S -->|Quality below threshold\nafter N tokens| U[Discard output\nEscalate to next tier]
    U --> N

    T --> V([Response complete])
    V --> W[Async: update semantic cache\nRecord latency metrics\nPre-fetch next-turn context]
    H --> X([Response returned\nCache hit path])
```

---

### Speculative Decoding Workflow

```mermaid
flowchart TD
    A([Request arrives at model server]) --> B[Check KV prefix cache\nfor prompt prefix hash]
    B --> C{KV cache hit?}
    C -->|Hit| D[Load cached KV states\nSkip prefill for matched tokens\nSave 200-600ms prefill time]
    C -->|Miss| E[Full prefill computation\nAll prompt tokens through model]

    D --> F[Start speculative decoding\nDraft model generates N tokens ahead\ne.g. N=5]
    E --> F

    F --> G[Main model verifies\nall N draft tokens\nin single forward pass]
    G --> H{All N tokens accepted?}
    H -->|All accepted| I[Emit N tokens to output\nRun draft model for next N]
    H -->|First K accepted\nToken K+1 rejected| J[Emit K accepted tokens\nMain model generates\ncorrection token at K+1\nReset draft from K+1]

    I --> K{Generation complete?}
    J --> K
    K -->|No| F
    K -->|Yes| L([Stream complete\n2-3x speedup vs no speculation])
```

---

### Latency Measurement and SLA Tier Enforcement

```mermaid
flowchart TD
    A([Request starts]) --> B[Record request_start timestamp\nAttach trace_id]
    B --> C[Semantic cache check]
    C --> D[Record cache_check_complete\nCalculate cache_check_ms]
    D --> E{Cache hit?}
    E -->|Hit| F[Record ttft_ms = 0\nRecord total_latency_ms\nReturn response]
    E -->|Miss| G[Complexity classification]
    G --> H[Record classifier_complete\nCalculate classifier_ms]
    H --> I[Model call dispatch\nRecord dispatch_timestamp]
    I --> J[First token arrives\nRecord ttft_ms = now - dispatch_timestamp]
    J --> K{TTFT within\nSLA budget?}
    K -->|Exceeds budget| L[Log SLA violation\nFlag in trace\nContinue streaming]
    K -->|Within budget| M[Continue streaming]
    L --> N[Last token arrives\nRecord total_generation_ms\ntokens_per_second]
    M --> N
    N --> O[Calculate total_latency_ms\nRecord all metrics\nto PostgreSQL + distributed trace]
    O --> P{Quality evaluation\nsampled 5% of requests}
    P -->|Sample| Q[Run quality judge\nRecord quality_score]
    P -->|Not sampled| R[Skip quality eval]
    Q --> S([Async: write quality record\nUpdate routing model if needed])
    R --> S
    F --> T([End: cache hit path])
    S --> U([End: full inference path])
```

---

## API Design

The system's API needs to expose latency-quality controls to callers while keeping the defaults sensible for users who don't want to think about them. The SLA tier and model preference are the primary knobs callers use to influence routing decisions.

### 1. External API (User/Application-Facing)

```
POST /api/v1/generate
Body: {
  prompt,
  session_id?,
  options: {
    stream: bool,                    — stream tokens via SSE
    sla_tier?: "premium" | "standard" | "batch",
    model_preference?: "auto" | "fast" | "quality",
    cache_policy?: "use_cache" | "bypass_cache" | "update_only",
    max_tokens?: int,
    quality_threshold?: 0.0–1.0      — minimum cascade quality before escalation
  }
}
Returns: SSE stream (if stream=true) or { response, metadata }
  metadata: {
    model_used, cache_hit: bool, cache_type?: "semantic" | "kv",
    ttft_ms, total_ms, tier_routed, escalated: bool,
    quality_score?
  }
```

The `model_preference` field is the high-level user-facing control: `fast` routes to the smallest appropriate model regardless of complexity classification, `quality` routes to the large model always, `auto` uses the cascade routing logic. The `cache_policy` field lets callers bypass the cache when they know they need a fresh response (real-time queries, debugging) or update the cache without serving a cached response (`update_only` for cache warming flows).

```
GET  /api/v1/cache/stats             — cache hit rates, TTL distribution, top-K cached queries
DEL  /api/v1/cache                   — clear semantic cache (admin, with auth)
POST /api/v1/cache/warm              — submit queries to pre-warm the semantic cache
GET  /api/v1/sla-tiers               — available SLA tiers and their latency budgets
GET  /api/v1/latency/stats           — P50/P95/P99 latency by tier, model, and cache hit type
```

### 2. Internal Service APIs

These run inside the private network, authenticated via service-to-service tokens.

**Classifier API**

```
POST /internal/v1/classify
Body:    { query, session_context?, available_models: [...] }
Returns: {
  recommended_tier: "small" | "medium" | "large",
  confidence: 0.0–1.0,
  reasoning: "factual lookup" | "multi-step reasoning" | "creative generation" | ...,
  estimated_tokens: int
}
```

**Semantic Cache API**

```
POST /internal/v1/cache/semantic/lookup
Body:    { query_embedding, threshold: 0.93, user_context_hash? }
Returns: {
  hit: bool,
  response?: "...",
  similarity_score?: float,
  cached_at?: timestamp,
  model_used?: "..."
}

POST /internal/v1/cache/semantic/write
Body:    { query_embedding, query_text, response, model_used, quality_score? }
Returns: { cache_key, ttl_seconds }
```

**Quality Judge API**

The quality judge runs asynchronously on a sample of requests and is also used synchronously in the cascade escalation decision.

```
POST /internal/v1/quality/judge
Body:    { query, response, context_chunks?, judge_type: "cascade" | "final" }
Returns: {
  score: 0.0–1.0,
  issues?: ["hallucination" | "incomplete" | "off_topic" | "low_confidence"],
  recommendation: "accept" | "escalate" | "regenerate"
}
```

### 3. MCP Server Routing

The latency optimization tools (cache inspection, quality evaluation, routing simulation) are exposed as MCP tools for AI agent integrations that want to reason about latency/quality trade-offs programmatically.

```
GET  /mcp/v1/tools
POST /mcp/v1/tools/call
  name: "simulate_routing"
  arguments: { query, sla_tier, model_preference }
  Returns: { content: [{ type: "text", text: "Would route to: large model (complexity: high, budget: sufficient)..." }] }

  name: "get_cache_hit_rate"
  arguments: { time_window_hours: 24, tier?: "premium" }
  Returns: { content: [{ type: "text", text: "Semantic cache hit rate: 34%, KV cache: 62%..." }] }
```

---

## API Gateway & Load Balancing

The API gateway's role in a latency-optimized system goes beyond authentication and routing — it is the enforcement point for SLA tier differentiation. The gateway extracts the SLA tier from the JWT and attaches it to the request before it reaches the router, and it enforces tier-specific connection limits: premium-tier requests get dedicated connections to the model serving layer, preventing standard-tier burst traffic from delaying premium-tier requests. This physical separation (separate upstream pools per tier) is stronger than priority queuing, which can still cause head-of-line blocking under extreme load.

Load balancing strategy varies by tier. Premium-tier requests use **least-connections** routing to the model serving pool — this distributes load away from instances that are stuck on long-running generation requests and keeps response times consistent. Batch-tier requests use **weighted round-robin** with larger weight on GPU instances with more available capacity — throughput optimization over latency minimization. Standard-tier requests use round-robin as a default, with least-connections as a fallback when the standard pool's response time variance is high.

**Throttling** uses a token bucket per user in Redis: premium-tier users get a higher request rate budget (e.g., 60 requests/minute versus 10 for standard). LLM token consumption is metered separately — a user who generates 100K tokens per day in large model calls will consume more of their token budget faster than a user sending the same number of requests to the small model. Token-based throttling prevents a small number of heavy users from consuming disproportionate model capacity.

**Circuit breakers** are model-tier-specific. The small model circuit breaker is the most critical: if the small model pool goes down, the cascade has no entry point and all traffic escalates to the large model immediately, which may exceed capacity. The circuit breaker's fallback routes directly to the medium model when the small model is unavailable, preserving the latency-quality trade-off at a different point on the curve rather than dropping the request. The large model circuit breaker falls back to a self-hosted model (Llama or Qwen via vLLM) for batch and standard-tier requests, with premium-tier requests receiving a managed degradation response.

**TLS 1.3** is enforced. For streaming endpoints (SSE), TLS session resumption is important because SSE connections are long-lived but clients may reconnect (mobile network drops, browser tab refresh) — session tickets allow the TLS handshake to complete in a single round trip rather than two on reconnect. Internal services communicate over mTLS via Istio; short-lived certificates from HashiCorp Vault PKI with 48-hour TTL.

---

## Key Design Decisions & Trade-offs

**Upfront classification versus cascade escalation.** Two common approaches to model routing are: classify the query upfront and route directly to the right model, or always start with the small model and escalate based on output quality. Upfront classification is faster (one model call) but requires a good classifier. Cascade escalation is more robust (it directly measures quality) but adds latency for escalated requests (small model generation + quality check + large model generation). The right answer for most systems is a hybrid: use the classifier for clearly simple or clearly complex queries (the easy cases), and apply cascade escalation for the ambiguous middle where the classifier isn't confident. This gets the speed benefit of classification in the common case and the quality robustness of cascade escalation for hard cases.

**Semantic cache threshold as a continuous trade-off.** The similarity threshold for the semantic cache is not a static configuration — it should vary by query type and use case. Factual queries (where the same question has one correct answer) can use a lower threshold (0.90) safely. Creative, opinionated, or context-dependent queries need a higher threshold (0.95+) or should not be cached at all. Implementing per-query-type threshold configuration (based on the classifier's query type output) is more complex than a single global threshold but significantly improves the quality/hit-rate balance.

**Speculative decoding cost vs benefit.** Speculative decoding requires running a draft model alongside the main model, which uses GPU memory and compute. The benefit (2–3x generation speedup) is real but the cost is that the draft model needs to be small enough to not significantly impact per-request cost while being accurate enough that its speculative tokens are frequently accepted. A poor draft model (low acceptance rate) adds overhead without meaningful speedup. The sweet spot is a draft model that is 5–10x smaller than the main model in parameter count, trained on similar data, and evaluated for acceptance rate on your specific query distribution before deployment.

**KV cache hit rate versus prompt structure flexibility.** Maximizing KV cache hits requires structural discipline: the shared prefix must always appear at the same position in the prompt, in the same order, with the same token sequence. This constrains prompt engineering — you can't rearrange context chunks for better coherence if doing so breaks the shared prefix. The trade-off is worth it for high-throughput systems (KV cache hits can eliminate 30–50% of compute), but requires teams to treat prompt structure as a performance-relevant concern, not just a quality concern. Document this constraint explicitly in the engineering guide.

**Quality measurement as a required investment, not optional.** Latency optimizations that degrade quality are worse than no optimization at all — you've made the product faster and worse simultaneously. Every trade-off in this system (cascade routing, semantic cache serving, early exit) needs a quality measurement paired with it. If you can't measure whether a cached response is as good as a fresh one, you can't know whether the cache is helping or hurting. Investing in a lightweight quality judge (even an imperfect one) is a prerequisite for safely applying latency optimizations in production.

**SLA tier differentiation as a product feature, not just an infrastructure concern.** Offering different latency budgets to different user classes requires deliberate product design. Which users get premium tier? What are they paying for beyond raw speed — is it model quality, or just latency? The infrastructure that supports tier differentiation (separate model pools, priority queuing, dedicated rate limits) is straightforward, but the product design that makes the tier distinction valuable and understandable to users is the harder problem. Engineers should design the tier system to support a clear product story, not just to solve an infrastructure capacity problem.

---

## Failure Modes & Mitigations

**Semantic cache serving stale responses after knowledge base update.** If documents in the knowledge base are updated but the semantic cache is not invalidated, users receive cached responses based on old information. Mitigation: tie semantic cache TTLs to the knowledge base update frequency. For event-driven invalidation (when a specific document changes, invalidate cache entries whose source documents include that document), the cache entry metadata needs to include the document IDs used to generate the response. This is more complex to implement but prevents the staleness window from being the full TTL for targeted document updates.

**Complexity classifier routing to the wrong tier.** A query that gets classified as simple but is actually complex will receive a low-quality response from the small model. Mitigation: monitor the escalation rate (what fraction of requests classified as simple get escalated by the quality judge) — a high escalation rate signals the classifier is miscalibrated. A/B test the cascade against direct routing to quantify the quality difference. For critical use cases, bias the classifier toward the medium or large model rather than the small model — the quality cost of under-routing is worse than the latency cost of over-routing.

**KV cache thrashing under high request diversity.** If requests have high prompt diversity (each request has a different system prompt, or documents are included in a random order), the KV cache has low hit rates and the cache management overhead reduces rather than improves throughput. Mitigation: audit prompt construction to identify and extract fixed prefixes. Measure the KV cache hit rate by monitoring GPU memory used for cached states versus total GPU memory — a low ratio means the cache isn't being utilized.

**Speculative decoding hurting latency for unpredictable outputs.** When the draft model's acceptance rate is low (creative tasks, highly technical domains where the draft model doesn't have good priors), speculative decoding adds overhead (running the draft model) without meaningful speedup (the main model rejects most speculative tokens). Mitigation: A/B test speculative decoding on representative query distributions before enabling it in production. Monitor the acceptance rate metric; if it drops below ~60%, the speedup may not justify the overhead for that query type.

**Cascade escalation under provider rate limits.** When the large model provider is rate limited, escalated requests queue or fail. A surge of difficult queries (e.g., a complex topic trending across users) escalates many requests simultaneously, overwhelming the large model capacity. Mitigation: implement a maximum cascade escalation rate per minute, queuing excess escalations rather than failing them. Monitoring the escalation rate with an alert threshold gives early warning before the large model capacity is saturated.

---

## Scaling Considerations

The model serving layer is the primary bottleneck. GPUs are expensive and have fixed throughput (tokens per second per GPU-hour). Scaling strategies differ by request type: for interactive requests where latency matters, scale out horizontally (more GPU instances, smaller batch sizes for lower queuing time); for batch requests where throughput matters, scale with larger batch sizes and higher utilization per GPU. Continuous batching (which vLLM implements) handles the mix efficiently — it batches together requests of different lengths without wasting GPU cycles waiting for shorter requests to catch up with longer ones.

The semantic cache scales horizontally behind a load balancer, with the vector database sharded across nodes. At high query volumes, the cache write path (embedding new query/response pairs after each uncached request) can become a bottleneck — batching cache writes (accumulate N results, then write in a single batch to the vector database) reduces write pressure without meaningfully affecting hit rates, since cache writes are asynchronous and don't affect the current request.

The complexity classifier is a stateless service that can scale horizontally behind a load balancer. At very high traffic, the classifier's LLM calls can be replaced with a smaller fine-tuned classifier model or even a rules-based heuristic (queries under 20 tokens that match simple question patterns go to the small model; queries over 200 tokens go to the large model) that runs in-process without a network call. The performance-accuracy trade-off of a simpler classifier is often acceptable since the cascade's quality judge catches misclassifications anyway.

---

## Tech Stack

**Languages:** Python for the orchestration and routing layer — the LLM provider SDKs, embedding models, and vector database clients are Python-first. Go or Rust for the hot path request router if Python's GIL becomes a latency bottleneck under high concurrency — the router's parallel async operations benefit from truly concurrent execution.

**Model serving:** vLLM for self-hosted model serving — it implements continuous batching, speculative decoding, prefix caching, and multi-LoRA serving. TensorRT-LLM for maximum throughput on NVIDIA hardware. For cloud-hosted models, the provider's own serving infrastructure (OpenAI, Anthropic API endpoints).

**UI/API layer:** FastAPI with async endpoints for the request router — the async model is essential since every request involves multiple parallel I/O operations (cache lookups, model calls, session fetches). Uvicorn as the ASGI server. For the streaming SSE endpoint, async generators in FastAPI handle backpressure correctly.

**AI frameworks:** Direct SDK calls (openai, anthropic Python packages) rather than LangChain for the routing and serving layer — the routing logic is custom and the LangChain abstractions would add latency rather than reduce it. LangSmith or Langfuse for distributed tracing across LLM calls, which is essential for understanding multi-stage cascade latency.

**Caching infrastructure:** Redis (ElastiCache) for embedding cache, session cache, SLA configuration, and KV cache metadata. Qdrant for the semantic cache vector index (ANN search over query embeddings). For KV cache (prompt prefix caching), this is handled internally by vLLM and TensorRT-LLM at the model serving layer — the application layer just structures prompts to maximize hit rates.

**Observability:** OpenTelemetry for distributed tracing across services. Prometheus + Grafana for latency metrics, cache hit rates, cascade escalation rates, and model utilization. LangSmith or Langfuse for LLM-specific tracing (prompt, response, token counts, model used).

---

## Cost Considerations

Model inference cost is the dominant cost driver, and the latency optimizations in this system are also the primary cost optimizations. Semantic cache hits eliminate LLM calls entirely — at a 30% hit rate, 30% of requests have near-zero model inference cost. Model cascade routing sends simple queries to cheap small models (GPT-4o mini at roughly $0.15/million output tokens) rather than expensive large models (GPT-4o at $15/million output tokens) — a 100x cost difference. On a mixed workload where 60% of queries are simple, routing them to the small model reduces the blended model cost by roughly 40–60x compared to routing everything to the large model.

KV cache hits reduce GPU compute cost for prefix computation. In a self-hosted vLLM deployment, the metric to track is GPU utilization efficiency — high KV cache hit rates mean more of your GPU time is spent on generation (the value-producing work) rather than prefill recomputation (the redundant work). At high traffic, this difference compounds to meaningful hardware cost savings.

Speculative decoding increases generation throughput per GPU without additional hardware. At 2x throughput improvement, you can handle twice the traffic with the same GPU fleet, which effectively halves the per-request GPU cost for generation workloads. The draft model requires some additional GPU memory but not a separate GPU.

---

## Monitoring & Observability

Latency distributions are the primary operational metric. Track P50, P95, and P99 latency for each SLA tier, broken down by: model tier used, cache hit type (semantic, KV, none), and whether cascade escalation occurred. A P99 that exceeds the SLA budget for a tier is an immediate operational alert. The breakdown by model tier tells you whether the latency violation is coming from the small model being overloaded, the large model being slow, or retrieval/caching stages adding unexpected overhead.

Cache effectiveness metrics need to be tracked per cache layer separately: semantic cache hit rate, average similarity score of cache hits (hits at low similarity are quality risks), semantic cache eviction rate (if entries are expiring before being reused, the TTL is too short or the cache is too small), and KV cache hit rate from the model serving layer. Degradation in semantic cache hit rate often signals a change in query distribution or a knowledge base update that invalidated many cache entries.

Cascade escalation rate is a quality and cost metric simultaneously. A high escalation rate (more than 10% of requests classified as simple getting escalated) signals that either the complexity classifier is miscalibrated or the small model quality has degraded. A sudden spike in escalation rate — especially correlated with a new query topic trending across users — indicates the small model doesn't have good coverage for that topic and all requests of that type should be pre-routed to the large model.

Quality scores sampled from the quality judge need to be tracked over time by model tier and cache hit type. The key question is: are cache-served responses as good as freshly generated ones? Are small model responses as good as large model responses for the queries that go to the small model? Regression in quality scores — even without a latency change — is a signal to re-tune routing thresholds.
