# How Do You Handle Failover and Fallback Strategies for AI Systems?

## Overview

A failover and fallback strategy for AI systems is about ensuring that when the primary path for serving a response fails — the LLM provider goes down, a model endpoint becomes unresponsive, a vector database is unreachable — the system degrades gracefully to an alternative rather than surfacing a raw error to the user. A typical request flows through a primary LLM provider with circuit breakers monitoring its health; if the circuit is open, the request is automatically rerouted to a secondary provider without the caller knowing a failover occurred. Deeper failures — both providers down simultaneously — trigger a cascade of increasingly degraded responses: pulling from a semantic cache of recent answers, returning pre-generated static responses for common question categories, or routing to a simpler and faster self-hosted model. At each degradation tier, the system communicates clearly what mode it's operating in and logs the failure for postmortem. The goal is not to pretend failures don't happen; it's to keep the system partially functional for the longest possible time while the primary path recovers.

---

## Requirements

### Functional

The system must detect primary LLM provider failures within seconds — not minutes — and automatically route to a fallback without operator intervention. It must support at least two provider tiers: a primary (e.g., GPT-4o for high quality) and a secondary (e.g., Claude Haiku or GPT-4o mini for lower latency and cost). When both cloud providers are unavailable, the system must serve degraded responses from a cache, a self-hosted model, or pre-generated static content rather than returning a raw 503. Retries on transient failures must use exponential backoff with jitter to avoid thundering herd against a recovering provider. Failed requests that couldn't be served synchronously must be queued for async retry when the primary path recovers, with idempotency guarantees so the same logical request is never processed twice. Health checks must run continuously — not just on failure — to detect partial degradation (high latency, elevated error rates) before it becomes complete unavailability.

### Non-Functional

Failover must be automatic and transparent to users when possible — the first time a user notices a problem should be when response quality drops slightly, not when they see a 500 error. Failover decision latency must be low: circuit breaker state should be checked in memory, not via a database round trip. The system must not cause a thundering herd against a recovering provider — all retry and fallback logic must be bounded and back-pressure aware. Idempotency IDs on retry-able requests ensure that even if a request is submitted multiple times (due to retry loops), the downstream model processes it once and the response is deduplicated.

---

## High-Level Architecture

```
  Client Request
       │
       ▼
  API Gateway
  (auth, routing)
       │
       ▼
  AI Orchestrator
  (primary request path)
       │
       ▼
  Circuit Breaker Layer
  ┌────────────────────────────────┐
  │  Primary Provider              │
  │  (e.g., OpenAI GPT-4o)         │
  │  Circuit: closed / open /      │
  │           half-open            │
  └────────────────────────────────┘
       │  (if circuit open → skip)
       ▼
  ┌────────────────────────────────┐
  │  Secondary Provider            │
  │  (e.g., Anthropic Claude)      │
  │  Circuit: closed / open        │
  └────────────────────────────────┘
       │  (if both open → skip)
       ▼
  ┌────────────────────────────────┐
  │  Degraded Mode Cascade         │
  │  1. Semantic cache lookup      │
  │  2. Self-hosted model          │
  │     (Llama 3 via vLLM)         │
  │  3. Static fallback content    │
  │  4. Human handoff queue        │
  └────────────────────────────────┘
       │
       ▼
  Response to Client
  (with degradation metadata)
       │
       ▼
  Async Retry Queue
  (SQS / Redis Streams)
  (for non-served requests
   to replay on recovery)
```

### Key Components

The **AI Orchestrator** is the central coordinator for all model calls. It holds the circuit breaker state for each provider, knows the priority ordering of providers and fallback tiers, and applies the failover logic on every request. The orchestrator is a stateless service — circuit breaker state lives in Redis so every orchestrator instance sees the same view of provider health. It is also the entry point for idempotency enforcement, checking whether a request ID has already been processed before submitting to a provider.

The **Circuit Breaker Layer** wraps each downstream provider call. Each circuit breaker tracks the error rate and latency over a rolling time window. When the error rate exceeds a threshold (typically 50% of calls failing in the last 10 seconds), the circuit opens and all subsequent calls to that provider fail immediately without attempting the network call. This prevents pile-up against a degraded provider and allows it to recover. The circuit half-opens on a probe interval (typically 30 seconds) to test whether the provider has recovered — if the probe succeeds, the circuit closes; if it fails, the circuit remains open.

The **Degraded Mode Cascade** is the sequence of increasingly limited fallbacks the system tries when primary and secondary providers are both unavailable. The cascade is ordered by response quality: semantic cache first (exact cached answer), self-hosted model second (lower quality but live inference), static content third (pre-authored answers for common question types), and human handoff queue last (for cases where no automated response is acceptable). Each tier in the cascade includes metadata in the response indicating which fallback was used, so clients can display appropriate UX (e.g., "This answer may be outdated").

The **Async Retry Queue** holds requests that could not be served during an outage. When the primary path recovers and circuits close, the queue drains and processes the backed-up requests. Idempotency IDs prevent duplicate processing. The queue has a TTL per message — requests older than a configurable window (e.g., 15 minutes) are expired as stale rather than replayed, because a 15-minute-old user request likely has no one waiting for the answer.

The **Health Check Service** runs continuous synthetic probes against each provider endpoint. These are not real user requests — they are pre-defined test prompts with known expected responses, fired every 10–30 seconds. Health check probes detect degradation proactively, before user-visible failures accumulate enough to trip the circuit breaker on real traffic. When a probe begins timing out or returning malformed responses, the orchestrator can preemptively shift traffic to the secondary provider rather than waiting for live requests to fail.

---

## Data Flow

1. A client request arrives at the AI orchestrator with an idempotency key in the request header.
2. The orchestrator checks whether a response for this idempotency key already exists in the response cache (Redis). If it does, return the cached response immediately — the request was already processed.
3. The orchestrator reads the circuit breaker state for the primary provider from Redis. If the circuit is closed, attempt the primary provider.
4. The primary provider call is made with a timeout (typically 10–15 seconds for streaming, shorter for non-streaming). If the call succeeds, the response is returned and the circuit breaker records a success.
5. If the primary call fails (timeout, 5xx, provider 429), the failure is recorded in the circuit breaker counter. If this failure trips the threshold, the circuit opens. The orchestrator immediately proceeds to the secondary provider without retrying the primary.
6. The secondary provider is attempted under the same circuit breaker logic. If the secondary succeeds, the response is returned with a metadata field indicating `provider: "secondary"`.
7. If both providers are unavailable (both circuits open), the degraded mode cascade begins: check the semantic cache for a recent similar answer, attempt the self-hosted model if available, fall back to static content, or enqueue for human handoff.
8. Regardless of which path served the response, the result is written to the response cache keyed by idempotency ID with a TTL (to handle client retries arriving within the same window).
9. If the request could not be served at all, it is written to the async retry queue with the idempotency key, the original request payload, and an expiry timestamp.
10. On provider recovery (circuit closes), the retry queue drains in FIFO order, respecting rate limits on the recovered provider to avoid re-triggering an overload.

---

## Workflow Orchestration

The failover logic is embedded directly in the AI orchestrator service rather than delegated to a separate orchestration platform. This matters for latency — every failover decision needs to complete in milliseconds, which means reading from Redis (circuit state) and applying deterministic routing logic inline, not making a remote call to a workflow engine.

The async retry queue is where workflow tooling becomes useful. When requests are queued for replay on recovery, you need retry scheduling, back-pressure control (don't drain the queue at a rate that re-overloads the recovering provider), dead-letter handling for requests that fail repeatedly after recovery, and visibility into queue depth as an operational metric. SQS with a visibility timeout and a dead-letter queue handles this pattern cleanly in AWS environments. For self-hosted deployments, Celery with Redis Streams provides the same guarantees with more configuration control.

Provider health state is coordinated across orchestrator instances through Redis. When one orchestrator instance trips a circuit breaker, it writes the state to a Redis key (`circuit:{provider_id}:state = "open"`). All other orchestrator instances read this key on each request and see the updated state immediately. This avoids a scenario where one instance sees a provider as healthy (because its local counter hasn't tripped yet) while another has already opened the circuit, leading to inconsistent routing behavior across the fleet.

---

## Database Design

The **Redis** layer is the operational core for failover state. Circuit breaker state per provider is stored as a simple key with the state value and a timestamp. Failure counters for the circuit breaker sliding window are stored as sorted sets where each entry is a timestamp of a failure, and the window is evaluated by counting entries in the last N seconds. The response cache for idempotency uses a key-value structure keyed by idempotency ID with a TTL matching the expected client retry window (typically 5–15 minutes). The semantic cache for degraded mode responses stores embedding-to-response mappings with a longer TTL (hours to days) since these are fallback answers that are acceptable to serve slightly stale.

The **PostgreSQL** layer stores the permanent failure audit trail: every provider failure event, circuit breaker state transition, and fallback activation with its type, timestamp, duration, and affected request count. This is the data that drives postmortems and informs decisions about provider SLA negotiations. It also stores the configuration for each provider: priority order, timeout settings, circuit breaker thresholds, and the degraded mode cascade configuration. Storing this in a relational database means configuration changes can be audited, rolled back, and applied without code deploys.

The **Async retry queue** lives in SQS or Redis Streams depending on the deployment environment. Each message in the queue is the original request payload plus metadata: `idempotency_id`, `original_timestamp`, `expiry_timestamp`, `attempt_count`, and `last_failure_reason`. The queue is partitioned by request priority if some users have SLA guarantees that their requests should be retried before general traffic.

---

## Caching Strategy

The response cache is the most important cache for failover scenarios. Every successful AI response is written to Redis keyed by idempotency ID with a TTL of 10–15 minutes. When a client retries a request after a timeout (because they didn't know whether the original succeeded), the response cache prevents the model from running twice and ensures the client gets an identical response on retry. Without this, retries during partial failures cause duplicate processing and inconsistent responses.

The semantic cache is the fallback of last resort before the system goes completely static. Unlike the response cache (which requires an exact idempotency match), the semantic cache uses embedding similarity to find responses to similar past queries. When both primary and secondary providers are down, the semantic cache can serve answers for questions it has seen before — "what is our refund policy?" might match a cached response from an hour ago even if the query phrasing is slightly different. The TTL on semantic cache entries should be set based on how quickly the underlying knowledge changes: a cache serving answers about stable policy documents might use a 48-hour TTL, while a cache serving answers about real-time operational data should have a much shorter TTL or no cache at all.

Circuit breaker state in Redis is effectively a cache of provider health — a snapshot that is stale by at most one evaluation interval. The staleness is acceptable and intentional: reading from a database or making a probe call on every single request to check provider health would be too slow. The sliding window counter that determines whether a circuit should open is also stored in Redis and evaluated on every request, which is fast enough because it's a sorted set range query against an in-memory data structure.

---

## Session Management

Session management interacts with failover in a specific way: a user mid-conversation when a provider goes down should not lose their conversation history, and the fallback response should have access to the same session context as the primary would have had. This is why session state must not live on the AI orchestrator instances themselves — it must live in Redis and be accessible to any instance handling any request, including requests that fall back to a different provider or a different orchestrator instance.

The session record in Redis holds the conversation history (last N turns), the active provider for this session (so the user has some consistency in response style within a session), and the degradation tier currently active for this session. When failover occurs mid-session, the orchestrator updates the session's active provider field and logs the transition. If the user is in an active streaming response when the provider fails, the partially streamed response is terminated gracefully — the UI shows a "Connection interrupted, please retry" message rather than a half-rendered response that just stops.

For the async retry queue, each queued message carries the full session context at the time of queuing. When the message is replayed after recovery, the session context is restored from the message payload rather than from Redis, because the Redis session may have expired or been updated by subsequent activity from the same user. This ensures replayed requests are processed with the context that was appropriate at the time they were originally submitted.

---

## Flow Diagrams

### Primary Request and Failover Flow

```mermaid
flowchart TD
    A([Client request arrives]) --> B[Orchestrator\nCheck idempotency cache\nRedis: idempotency_id lookup]
    B --> C{Cached response\nfor this idempotency_id?}
    C -->|Yes| D([Return cached response\nno model call needed])
    C -->|No| E[Load session context\nfrom Redis]

    E --> F[Check primary provider\ncircuit breaker state]
    F --> G{Primary circuit?}
    G -->|Open| H[Skip primary\nroute to secondary]
    G -->|Closed| I[Call primary provider\nwith timeout 15s]

    I --> J{Primary call\nresult?}
    J -->|Success| K[Record success in circuit\nWrite to idempotency cache\nStream response to client]
    J -->|Timeout or 5xx| L[Record failure in circuit\nIncrement failure counter\nCheck threshold]

    L --> M{Circuit threshold\nbreached?}
    M -->|Yes| N[Open primary circuit\nWrite state to Redis\nLog circuit_open event]
    M -->|No| H

    N --> H
    H --> O[Check secondary provider\ncircuit breaker state]
    O --> P{Secondary circuit?}
    P -->|Open| Q[Both providers unavailable\nEnter degraded cascade]
    P -->|Closed| R[Call secondary provider\nwith timeout 15s]

    R --> S{Secondary call\nresult?}
    S -->|Success| T[Return response\nwith provider: secondary metadata]
    S -->|Failure| Q

    Q --> U[Semantic cache lookup\nEmbed query\nSimilarity search in Redis]
    U --> V{Cache hit ≥ 0.92?}
    V -->|Yes| W[Return cached answer\nwith degraded: cache_hit metadata]
    V -->|No| X{Self-hosted model\navailable?}

    X -->|Yes| Y[Call self-hosted Llama 3\nvia vLLM endpoint]
    Y --> Z{vLLM call\nsucceeded?}
    Z -->|Yes| AA[Return response\nwith degraded: self_hosted metadata]
    Z -->|No| AB[Return static fallback\npre-authored content\nfor query category]

    X -->|No| AB
    AB --> AC{Query requires\nhuman response?}
    AC -->|Yes| AD[Enqueue for human handoff\nNotify support team]
    AC -->|No| AE[Return static content\nwith degraded: static metadata]

    K --> AF([Async: update semantic cache\nUpdate session history])
    T --> AF
    W --> AF
    AA --> AF
    AE --> AF
    AD --> AF
```

---

### Circuit Breaker State Transitions

```mermaid
flowchart TD
    A([Closed - normal operation\nRequests pass through]) --> B{Failure rate\nin sliding window?}
    B -->|Below threshold| A
    B -->|Exceeds threshold\ne.g. 50% in 10 seconds| C([Open - failing fast\nRequests fail immediately\nno network calls])

    C --> D{Probe timer\n30 seconds elapsed?}
    D -->|Not yet| C
    D -->|Timer fires| E([Half-open\nSingle probe request allowed])

    E --> F{Probe result?}
    F -->|Success| G([Closed - circuit recovered\nNormal traffic resumes\nLog: circuit_recovered])
    F -->|Failure| H([Back to Open\nReset probe timer\nLog: circuit_probe_failed])

    H --> D
    G --> B
```

---

### Async Retry Queue Flow

```mermaid
flowchart TD
    A([Request failed during outage]) --> B{Was a partial response\nstreamed to client?}
    B -->|Yes| C[Client already received partial\nskip queue, log only]
    B -->|No| D[Write to retry queue\nSQS / Redis Streams\nPayload: request + session context\nidempotency_id + expiry_timestamp]

    D --> E([Queue holds message\nwaiting for recovery])
    E --> F{Circuit breaker closed\nfor primary provider?}
    F -->|Still open| E
    F -->|Circuit recovered| G[Drain queue\nwith rate limit\nrespect provider capacity]

    G --> H[Dequeue message]
    H --> I{Message expired?\ncreated_at > expiry_timestamp}
    I -->|Yes - stale| J([Discard, log as expired\nno user waiting])
    I -->|No - still valid| K[Check idempotency cache\nalready processed?]

    K -->|Already processed| L([Discard - duplicate\nidempotency prevents double processing])
    K -->|Not yet processed| M[Submit to primary provider\nwith original context]

    M --> N{Retry succeeded?}
    N -->|Yes| O[Write to idempotency cache\nNotify client via webhook\nor push notification]
    N -->|No - provider failing again| P{Attempt count\n< max retries?}

    P -->|Yes| Q[Requeue with backoff delay\nincrement attempt_count]
    P -->|No - max retries exhausted| R[Move to dead-letter queue\nAlert on-call engineer]

    Q --> E
```

---

## API Design

### 1. External API

The external inference endpoint is unchanged for clients — failover is entirely transparent at the API surface. The only observable difference during degradation is the `degradation_mode` field in the response metadata.

```
POST /api/v1/completions
Headers: Idempotency-Key: <uuid>   -- required for retry safety
Body:    { messages: [...], model: "gpt-4o", stream: true }
Returns: SSE stream
  event: token  data: { token: "..." }
  event: done   data: {
    id, model_used,
    provider: "primary" | "secondary" | "self_hosted",
    degradation_mode: null | "cache_hit" | "self_hosted" | "static",
    usage: { prompt_tokens, completion_tokens },
    latency_ms
  }
```

The `Idempotency-Key` header is required, not optional. Clients that retry on timeout must provide the same key on the retry so the response cache can return the already-computed answer without reprocessing. The API server returns `400 Bad Request` if the idempotency key is missing, making it a hard contract.

### 2. Internal Health and Circuit Breaker API

These endpoints allow the orchestrator and health check service to read and write circuit breaker state.

```
GET  /internal/v1/health/providers           -- current health state for all providers
Returns: {
  providers: [{
    name: "openai", circuit_state: "closed",
    error_rate_10s: 0.02, p95_latency_ms: 1240,
    last_failure_at: null
  }]
}

POST /internal/v1/circuit-breaker/{provider}/force-open   -- manual override for deployments
POST /internal/v1/circuit-breaker/{provider}/force-close  -- re-enable after manual intervention
```

Manual override endpoints are critical for operator control during incidents — sometimes you know a provider is degraded (from their status page) before your circuit breaker has collected enough local failures to open automatically. Forcing the circuit open preemptively protects users during announced maintenance windows.

### 3. Retry Queue Management API

```
GET  /internal/v1/retry-queue/status         -- queue depth, oldest message age
POST /internal/v1/retry-queue/drain          -- trigger immediate drain on recovery
POST /internal/v1/retry-queue/purge          -- discard all queued messages (emergency)
```

---

## API Gateway & Load Balancing

The API gateway in a failover-aware system has one critical responsibility beyond normal routing: it must not send requests to orchestrator instances that are stuck waiting on a hung provider call. An orchestrator instance that is blocking on a 30-second LLM timeout is effectively unavailable for new requests even though it is technically healthy. Least-connections load balancing handles this correctly — an instance blocking on a hung call will have a high connection count and receive fewer new requests until it drains.

Health checks at the gateway level probe each orchestrator instance's `/health` endpoint every 10 seconds. The `/health` endpoint returns a rich status including circuit breaker state for each provider, current in-flight request count, and whether the instance is in graceful shutdown. An instance that returns `degraded` from `/health` — meaning it can only serve from cache and not from live providers — can be soft-removed from the rotation for critical traffic while remaining in rotation for lower-priority traffic, if the load balancer supports priority routing.

DNS-level failover is the last line of defense for multi-region deployments. If an entire region becomes unavailable — not just the LLM providers, but the orchestrator itself — DNS failover shifts traffic to a secondary region. Route 53 health checks or Cloudflare Traffic Manager can detect regional failures within 60–90 seconds and update DNS TTLs accordingly. For AI workloads where data residency is not a constraint, active-active multi-region operation is preferable to active-passive — both regions serve traffic simultaneously, so DNS failover only needs to shift the proportion of traffic rather than doing a full cutover.

TLS 1.3 is enforced at the gateway with session resumption enabled. When a client retries after a failover, the TLS session ticket allows the new connection to skip the full handshake, reducing the overhead of retry attempts. Circuit breaker state is not managed at the gateway — it lives in the orchestrator layer, which has semantic knowledge of what a failure means (a 429 from a rate-limited provider is different from a 503 from an overloaded one), rather than treating all non-200 responses identically.

---

## Key Design Decisions & Trade-offs

**Active-active vs active-passive multi-provider routing.** Active-active — sending a small percentage of traffic to the secondary provider at all times — provides faster failover than cold-starting the secondary when the primary fails. The secondary's API keys stay warm, latency is measured continuously, and the circuit breaker has real traffic data to evaluate health rather than relying solely on synthetic probes. The cost is a small steady-state spend on the secondary provider. For most systems, this is worth it. Active-passive (routing to the secondary only on failure) is simpler but means the first requests after failover have uncertain latency as the secondary connection warms up.

**Circuit breaker thresholds: error rate vs error count.** An error-count-based circuit breaker opens after N failures, regardless of traffic volume. This causes false trips during low-traffic periods — 2 consecutive failures at 2 AM trips the circuit even though the error rate is not statistically meaningful. An error-rate-based circuit breaker (trip at 50% failure rate over a rolling window) is more robust because it requires sustained failure, not just a short burst. The trade-off is that at very high traffic, a 50% error rate means half of all requests are failing before the circuit opens. The right answer is a hybrid: minimum request threshold (circuit doesn't evaluate until N requests have been observed in the window) combined with an error rate threshold.

**Idempotency key as client responsibility.** Making the `Idempotency-Key` header required places the burden on clients to generate and manage idempotency keys. This is the correct design because the client knows whether a request is a fresh attempt or a retry — the server cannot reliably distinguish between "this is a new request that looks identical to a previous one" and "this is a retry of a request that may have been processed." Clients that don't implement idempotency keys correctly may experience duplicate processing during retries, but this is preferable to server-side guessing that creates subtle bugs.

**Fail open vs fail closed on circuit breaker unavailability.** If the Redis cluster holding circuit breaker state becomes unavailable, the orchestrator can't read circuit states. The choice is to fail open (treat all circuits as closed and attempt all providers normally) or fail closed (treat all circuits as open and serve from cache). Failing open means the system continues serving real responses at the cost of potentially hammering a struggling provider. Failing closed means guaranteed degradation even if the providers are healthy. The right answer depends on the system's tolerance for provider overload — for most interactive AI systems, failing open is preferable because a momentary Redis outage during an LLM outage is a rare compound failure, and failing open keeps the user experience functional.

**Degraded mode response transparency.** When the system returns a cached or static fallback response, telling the user explicitly — "this response is from cache" or "our AI service is temporarily limited, here's a pre-written answer" — is more trustworthy than silently returning potentially outdated content as if it were a live response. The `degradation_mode` field in the API response enables clients to build appropriate UI affordances. This transparency also helps in debugging: support teams can immediately see from the response metadata that a user received a degraded response rather than having to dig through logs to explain unexpected answer quality.

**Queue TTL and replay strategy.** Not all requests should be replayed. A user who asked a question 20 minutes ago during an outage has probably given up waiting or re-submitted their question through a different channel. Replaying a 20-minute-old request when the primary recovers would generate a duplicate response (confusing the user) or compete with their re-submitted request (wasting tokens). A 10–15 minute TTL on queued messages balances the need to replay legitimately queued requests against the risk of replaying stale ones that no one wants.

---

## Failure Modes & Mitigations

**Thundering herd on provider recovery.** When a circuit closes after a provider recovers, every queued request and every new request attempt to reach the provider simultaneously. This can immediately overload the recovering provider and re-trip the circuit. Mitigation: implement a gradual ramp-up on circuit close — the half-open state allows only N requests per second to flow through, gradually increasing over a few minutes. The retry queue drains at a controlled rate bounded by the provider's known capacity limits.

**Semantic cache returning outdated information after recovery.** During an extended outage, the semantic cache serves answers as the best available fallback. If the underlying knowledge has changed during the outage (a price update, a policy change), cached answers may be stale. Mitigation: invalidate semantic cache entries that are derived from documents that have been updated since the cache entry was written. If the knowledge base has version timestamps, compare the cache entry's `sourced_at` timestamp against the document's `updated_at` timestamp and discard cache entries that predate the document update.

**False positive circuit trips on network blips.** A brief network partition lasting 2 seconds can trigger enough failures to open a circuit against a healthy provider if the threshold window is too short. The provider recovers in 2 seconds, but the circuit stays open for 30 seconds, and all requests during that window use the secondary. Mitigation: use a minimum observation window (at least 30 seconds) before evaluating whether to open the circuit. This prevents momentary blips from causing unnecessary failovers while still detecting real outages quickly.

**Session continuity during mid-conversation failover.** A user in an active multi-turn conversation has session context that the fallback provider needs to generate a coherent response. If the fallback is a different provider with different prompt formatting requirements, the context needs to be reformatted before submission. Mitigation: the orchestrator maintains a provider-agnostic session context representation in Redis and applies provider-specific prompt formatting at submission time, not at storage time.

**Human handoff queue becoming overwhelmed.** During a major outage, every request that can't be served automatically gets routed to the human handoff queue, potentially flooding support with thousands of requests simultaneously. Mitigation: the human handoff path is reserved for high-priority or safety-critical use cases only. Most requests fail gracefully to static content rather than generating human-review tickets. The static content for each major question category should be maintained proactively — not authored in the moment of an incident.

---

## Scaling Considerations

Circuit breaker state in Redis scales easily because it is a small, frequently-read, infrequently-written dataset. Each provider has a handful of keys: state, failure counter sorted set, and probe timestamp. Even at thousands of orchestrator instances all reading circuit state on every request, Redis can handle this read load with trivial headroom. The sorted set for the sliding window failure counter is the most write-heavy structure — each request failure does a `ZADD` — but even at 10,000 failures per second this is well within Redis's write throughput.

The async retry queue is where scaling requires care. During a major outage, requests queue up faster than they can be drained. The queue depth is bounded by the TTL — messages expire and are discarded — so the queue doesn't grow unboundedly. But the drain rate on recovery must respect provider rate limits. The queue consumer uses a token bucket per provider to control drain rate and a backoff strategy that monitors provider error rates during the drain, slowing down if errors begin accumulating.

The semantic cache for degraded responses benefits from pre-warming. Rather than waiting for queries to arrive during normal operation to populate the cache, you can proactively embed and cache answers to the most common question categories identified from query logs. A nightly batch job that computes embeddings and caches answers for the top 1,000 query types ensures that the most common user needs are cacheable even if the outage begins before those queries arrive organically.

---

## Tech Stack

Python with FastAPI handles the AI orchestrator service — async request handling is essential because each request may involve multiple sequential provider calls (primary fails, try secondary) and the orchestrator needs to handle hundreds of concurrent requests without thread-per-request overhead. The `tenacity` library provides robust retry logic with configurable backoff strategies and integrates cleanly with async code. For circuit breaker implementation, `pybreaker` provides the three-state machine out of the box, or the logic can be implemented directly against Redis using Lua scripts for atomic state transitions.

The self-hosted fallback model runs on `vLLM`, which provides OpenAI-compatible API endpoints for open-weight models like Llama 3 or Mistral. vLLM's continuous batching handles concurrent requests efficiently even on a small GPU instance. The orchestrator calls the vLLM endpoint using the same client interface as the cloud providers, making the fallback model transparent to the orchestrator's caller logic.

For DNS-level failover, AWS Route 53 with health check-based routing handles the regional failover case. CloudFlare's Traffic Manager provides the same capability for non-AWS deployments and adds anycast routing so requests always go to the nearest available region.

---

## Cost Considerations

Running a secondary provider in active-active mode has a steady-state cost — a small percentage of traffic always goes to the secondary, paying for warm connections and real latency data. At 5% of traffic routed to the secondary for health verification, the steady-state cost is 5% additional LLM spend. This is a direct trade for faster and more reliable failover, and for most production systems the reliability value exceeds the cost.

The self-hosted fallback model on vLLM requires a GPU instance running continuously. A single NVIDIA A10G instance costs approximately $1.00/hour on AWS Spot or $0.50/hour on reserved pricing, or about $360–720/month. This is the cost of the degraded fallback guarantee — in exchange, the system can serve live AI responses even during complete cloud provider outages.

The async retry queue has negligible cost (SQS message fees are fractions of a cent per message) but the replayed requests when the queue drains do cost LLM tokens. At typical outage durations of 5–30 minutes, the queued request replay after recovery adds 5–30 minutes of additional LLM spend — a one-time cost that is acceptable relative to the cost of losing those requests entirely.

---

## Monitoring & Observability

Circuit breaker state transitions are the most important operational signal to monitor. Every transition — closed to open, open to half-open, half-open to closed, or probe failure — should generate a structured log event and a metric increment with tags for `provider` and `transition_type`. Alert on circuit open events for the primary provider immediately (P1 alert) and on circuit open events for the secondary provider (P0 alert, both providers failing simultaneously requires immediate response).

Failover rate by provider measures how often traffic is diverted from the primary to the secondary or degraded mode. A sudden increase in failover rate indicates provider degradation that may not yet have tripped the circuit fully. Tracking this as a percentage of all requests (not just absolute counts) normalizes for traffic volume variations, making it useful for anomaly detection.

Degraded response type distribution shows the breakdown of responses served from each tier: primary, secondary, self-hosted, semantic cache, and static fallback. During normal operation, this should be nearly 100% primary. A shift toward secondary or degraded tiers is an early warning sign. During incidents, tracking how quickly this distribution returns to normal after recovery confirms that failover and recovery are working as designed.

Retry queue depth and drain rate are the key metrics during and after an outage. Queue depth shows how many users are waiting for answers. Drain rate shows whether recovery is happening at the expected speed. A queue that is draining more slowly than expected may indicate that the recovered provider is still under stress from the return of normal traffic.

End-to-end latency by resolution path (primary, secondary, cache, self-hosted, static) lets you understand the user experience at each tier. Serving from the self-hosted model should be faster than serving from a congested cloud provider, even though quality may be lower. If self-hosted latency is high (indicating the vLLM instance is overloaded), that's a signal to provision more fallback capacity.
