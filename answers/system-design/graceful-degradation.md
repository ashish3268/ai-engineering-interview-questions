# Design an AI System That Gracefully Degrades When the Model Is Unavailable

## Overview

A gracefully degrading AI system maintains partial functionality when the primary model is unavailable, rather than returning a hard error to users. The core idea is progressive enhancement in reverse: the system is built with a tiered response strategy where each tier is a less capable but still useful alternative to the one above it. A typical request flows through a feature flag check and circuit breaker evaluation to determine what the system can currently provide — if the LLM is healthy, it returns a live generated response; if the LLM is down, it tries cached responses for semantically similar questions; if the cache misses, it falls back to a structured FAQ lookup; if even that fails, it hands the user off to a human agent or returns a clear message about limited availability. At each tier, the system tells the user what mode it's operating in — not silently serving them degraded content as if nothing were wrong. Feature flags control each degradation tier independently, so operators can manually force a tier down during maintenance or gradually restore capability during recovery without a code deploy.

---

## Requirements

### Functional

The system must continue to serve some response to the user when the primary LLM is unavailable. The response quality degrades in a defined, predictable order: full AI generation first, semantic cache second, structured FAQ lookup third, pre-authored static content fourth, and human handoff last. Each tier must be independently enabled or disabled via feature flags without a deployment. The system must communicate clearly to users when they are receiving a degraded response — users should not be surprised to learn later that their answer came from a cache or a static FAQ. Human handoff must create a queue entry so no user request is silently dropped; if a human agent is not available immediately, the user should receive an acknowledgment and an estimated response time. The system must recover automatically to higher tiers when the primary model becomes available again, without operator intervention.

### Non-Functional

Degradation decisions must be made in under 5ms on the hot path — the tier routing logic cannot itself become a bottleneck during an incident. The degradation tier in effect at any given moment must be consistent across all serving instances — if one instance switches from tier 1 to tier 2, all instances must see the same state within seconds. The system must be able to transition through all tiers in a controlled test without causing a real outage — degradation tiers must be testable in production via feature flag overrides. Telemetry must clearly distinguish responses by tier so operators can track degradation events and users affected.

---

## High-Level Architecture

```
  User (web, mobile, API)
          │
          ▼
    API Gateway
    (auth, routing)
          │
          ▼
    Degradation Router
  ┌──────────────────────────────────────────┐
  │  Feature Flag Check                      │
  │  Circuit Breaker Evaluation              │
  │  → Determine current degradation tier   │
  └──────────────────────────────────────────┘
          │
     ┌────┴────┐
     │         │
     ▼         ▼
 Tier 1:   Tier 2:
 Full AI   Semantic
  (LLM)    Cache
     │         │
     └────┬────┘
          │
     ┌────┴────┐
     │         │
     ▼         ▼
 Tier 3:   Tier 4:
  FAQ      Static
 Lookup   Content
     │         │
     └────┬────┘
          │
          ▼
     Tier 5:
     Human
     Handoff
          │
          ▼
  Response + Degradation Metadata
  (tier_used, message, timestamp)
```

### Key Components

The **Degradation Router** is the decision-making layer that evaluates what tier the system should use for each request. It reads feature flag states from Redis (pre-cached from LaunchDarkly or a similar provider), checks circuit breaker state for the primary LLM, checks circuit breaker state for each downstream service (cache, FAQ, static content), and selects the highest available tier. This is a fast, synchronous operation — it reads from Redis and evaluates in-process logic, completing in under 2ms.

The **Feature Flag System** lets operators control degradation tiers without code deploys. Each tier has a corresponding flag: `llm_enabled`, `cache_fallback_enabled`, `faq_fallback_enabled`, `static_fallback_enabled`, `human_handoff_enabled`. Operators can force-disable the LLM tier to test the fallback path, or force-enable a specific tier to override the automatic circuit breaker logic. Flags are evaluated at request time by reading from Redis (where flag states are cached with a 30-second TTL from the flag management system) rather than on every service call, keeping evaluation latency low.

The **Semantic Cache** is the first fallback tier. It stores embeddings of past user queries mapped to the AI-generated responses for those queries. When the LLM is unavailable, the user's query is embedded and compared against cached queries using cosine similarity. A match above a configurable threshold returns the cached response with metadata indicating it came from cache and when it was generated. This tier works best when the user population repeatedly asks similar questions — in an enterprise support context, the cache hit rate during an LLM outage can be 30–50%.

The **FAQ Lookup Service** is the second fallback tier. It maintains a structured index of common questions and authoritative answers, authored and maintained by product or support teams. Unlike the semantic cache, FAQ answers are manually curated and always accurate — they don't risk surfacing a stale or hallucinated cached AI response. The FAQ service uses a lightweight BM25 or TF-IDF index to find the most relevant FAQ entry for the user's query. If the match score exceeds a threshold, the FAQ answer is returned. This tier requires maintenance effort (someone must author and update FAQ entries) but is highly reliable.

The **Static Content Fallback** is the third fallback tier, used when the query doesn't match any cached response or FAQ entry. It returns pre-authored static content appropriate to the query's category — determined by a simple keyword or topic classifier running locally, not requiring an LLM. Categories might include "pricing," "account issues," "technical troubleshooting," and "general." Each category has a pre-written response that acknowledges the limited service and provides the most useful general guidance the team can offer without AI.

The **Human Handoff Queue** is the last resort. When the query is too specific or sensitive to serve with any automated content, or when the user explicitly requests human assistance, the system creates a ticket in the support queue and returns an acknowledgment with an estimated wait time. The handoff must be reliable — no ticket should be silently lost — so it writes to a durable queue (SQS, PostgreSQL) rather than a volatile in-memory structure.

---

## Data Flow

1. A user sends a query to the API server.
2. The degradation router reads the current feature flag states and circuit breaker states from Redis. It determines the highest available tier in under 2ms.
3. If Tier 1 (LLM) is available — feature flag enabled and circuit closed — the request is sent to the LLM. If the LLM call succeeds, the response and the query embedding are written to the semantic cache asynchronously.
4. If Tier 1 is unavailable, the query is embedded and the semantic cache is checked. A similarity search returns the best matching cached response. If similarity exceeds the threshold (typically 0.92), the cached response is returned with degradation metadata.
5. If Tier 2 misses or is unavailable, the FAQ lookup service is queried. The query text is matched against the FAQ index using BM25. If a match score exceeds the minimum relevance threshold, the FAQ answer is returned with degradation metadata.
6. If Tier 3 misses or is unavailable, a local topic classifier categorizes the query into a broad category. The pre-authored static response for that category is returned.
7. If the query cannot be adequately served by Tier 4 (the classifier returns "unknown" or the user explicitly escalates), a human handoff ticket is created in the support queue. The user receives an acknowledgment with estimated wait time.
8. All responses — regardless of tier — include `degradation_tier`, `tier_reason`, and `generated_at` fields in the API response so the client can render appropriate UI.

---

## Workflow Orchestration

The degradation logic is implemented as a sequential try-with-fallback pattern in the AI orchestrator. Each tier is attempted in order, and the first successful response wins. This is a synchronous chain, not an async pipeline, because the user is waiting for a response. The orchestrator needs to decide quickly: if tier 1 fails, try tier 2; if that fails, try tier 3; and so on. Each tier has a timeout — if the LLM hasn't responded in 12 seconds, don't wait for it to fail; move to tier 2 immediately.

Feature flag management is handled by a dedicated service (LaunchDarkly, Unleash, or a simple Redis-backed implementation). The key operational requirement is that flag state changes propagate to all serving instances within 30 seconds. The orchestrator caches flag states locally in Redis with a 30-second TTL and refreshes them in a background loop, so flag evaluations on the hot path read from a local cache rather than making a remote call to the flag service.

Recovery from a degraded state should be automatic. When the primary LLM circuit closes (after a successful probe request), the degradation router stops routing to tier 2 and resumes routing to tier 1. The transition is gradual using a traffic-splitting approach: when the circuit first closes, send 10% of traffic to tier 1 and monitor the error rate. If the error rate stays low for 30 seconds, shift to 50%, then 100%. This gradual ramp prevents re-opening the circuit immediately after recovery due to residual load on a recovering provider.

---

## Database Design

The **Redis** layer is the operational backbone for degradation state. Feature flag states are cached here with a 30-second TTL. Circuit breaker states per tier (LLM circuit, cache circuit, FAQ service circuit) are stored here and shared across all serving instances. The semantic cache key-value store lives here — embedding vectors mapped to cached responses with per-entry TTLs. Redis must be highly available itself (Cluster mode or Sentinel) because a Redis failure during an LLM outage would prevent the fallback tiers from working, which is exactly the worst time for Redis to be unavailable.

The **Semantic Cache backing store** uses Redis for the hot cache but also stores cache entries in a PostgreSQL JSONB table for durability and auditability. When Redis is cold (after a restart or cache invalidation event), the cache is pre-warmed from PostgreSQL by loading the most-accessed entries (ranked by access count) back into Redis. Cache entries in PostgreSQL have a `source_query`, `source_embedding`, `cached_response`, `access_count`, `created_at`, and `last_accessed_at`. This dual-layer design means the semantic cache survives Redis restarts rather than starting cold during an incident.

The **FAQ Service** stores its question-answer pairs in PostgreSQL with full-text search indexing. Each FAQ entry has a `question`, `answer`, `category`, `keywords[]`, `created_at`, `updated_at`, and `published` flag. The BM25 matching uses PostgreSQL's `tsvector`/`tsquery` full-text search, which is fast enough for FAQ lookup without a separate search service. For larger FAQ corpora (thousands of entries), a separate Elasticsearch or OpenSearch index improves match quality with richer ranking features. FAQ entries are versioned so edits don't immediately affect served responses — a new version can be reviewed and published separately.

The **Human Handoff Queue** is backed by SQS or PostgreSQL with a queue pattern. Each handoff request is a row with `ticket_id`, `user_id`, `session_id`, `original_query`, `degradation_tier_reached`, `priority`, `created_at`, `claimed_at`, and `resolved_at`. Using PostgreSQL rather than an in-memory queue ensures no ticket is lost even in a system failure. The human agent interface reads from this table and claims tickets to avoid duplicate assignment.

---

## Caching Strategy

The semantic cache is the most sophisticated caching layer in this system because it provides genuine fallback value rather than just performance optimization. Unlike a traditional cache where a miss is just a slower response, a semantic cache miss during an LLM outage means the user moves to a worse fallback tier. This changes how cache population should be managed: rather than waiting for organic traffic to warm the cache, the system should proactively pre-warm it.

Pre-warming the semantic cache is a background job that runs during healthy periods. It identifies the top N most frequently asked question clusters (by query log analysis), generates authoritative LLM responses for each cluster's canonical question, and stores those responses in the cache with long TTLs (24–48 hours for stable content). The pre-warming job essentially creates a hot cache of "most likely questions during an outage" so that when an outage actually happens, users asking common questions are served immediately from cache without needing to be the first person to ask that exact question during the outage.

Cache TTLs for semantic cache entries should be content-aware, not uniform. Responses about stable factual content (product descriptions, pricing, feature specs) can have long TTLs (48 hours). Responses about time-sensitive content (current status, recent changes, live data) should have short TTLs (1–2 hours) or no caching at all — returning a stale answer about a system status or a recent price change is worse than saying "AI service is temporarily limited." The API server enforces content-awareness by checking whether the retrieved documents in the original LLM response carry any "freshness required" metadata tags.

Feature flag state caching in Redis (30-second TTL) is a critical caching layer for the degradation system itself. If the flag management service is unavailable when an LLM outage starts, the system needs to be able to continue operating with the last-known flag state rather than failing the degradation decision. The 30-second TTL means the system operates on flag state that is at most 30 seconds stale — acceptable for a system where degradation decisions are a matter of minutes, not seconds.

---

## Session Management

Session management during degradation must ensure that a user who starts a conversation in tier 1 and then experiences a tier change mid-session receives a coherent experience. The session record in Redis includes the current degradation tier for this session, the conversation history, and metadata about which tiers have been used within the session. When the session tier changes — because the LLM became unavailable mid-session — the system appends a system message to the conversation history noting the service change, and the next response carries explicit degradation metadata.

For human handoff sessions, the session data is included in the handoff ticket so the human agent can see the full conversation context before responding. A user should never have to repeat their question to the human agent because the handoff captured the session. The human agent's response is delivered back to the user via a webhook (if the user is still connected) or via email/push notification (if they've navigated away).

Sessions persist across tier transitions without requiring the user to re-authenticate or re-establish state. The session ID in the JWT is the same regardless of which tier is serving the request. This is important for the user experience: a tier change should feel like slower or different responses, not like being logged out and starting over.

---

## Flow Diagrams

### Degradation Tier Selection and Request Routing

```mermaid
flowchart TD
    A([User sends query]) --> B[API Gateway\nAuth + rate limiting]
    B --> C[Degradation Router\nRead feature flags + circuit states\nfrom Redis — < 2ms]

    C --> D{LLM tier enabled\nand circuit closed?}
    D -->|Yes| E[Call LLM\nwith timeout 12s]
    D -->|No - disabled or circuit open| F{Semantic cache\ntier enabled?}

    E --> G{LLM responded\nwithin timeout?}
    G -->|Yes - success| H[Return full AI response\ndegradation_tier: 1\nAsync: write to semantic cache]
    G -->|No - timeout or error| I[Record failure in circuit\nCheck: should circuit open?]

    I --> J{Circuit threshold\nbreached?}
    J -->|Yes| K[Open LLM circuit\nLog: circuit_opened\nAlert on-call]
    J -->|No| F

    K --> F

    F -->|Cache enabled| L[Embed query\nSearch semantic cache\nCosine similarity ≥ 0.92?]
    F -->|Cache disabled| N[Skip to FAQ tier]

    L --> M{Cache hit?}
    M -->|Hit| O[Return cached response\ndegradation_tier: 2\ncached_at: timestamp]
    M -->|Miss| N

    N --> P{FAQ tier enabled?}
    P -->|Yes| Q[Query FAQ index\nBM25 match score\n≥ min relevance threshold?]
    P -->|No| S[Skip to static tier]

    Q --> R{FAQ match found?}
    R -->|Yes| T[Return FAQ answer\ndegradation_tier: 3\nfaq_entry_id: id]
    R -->|No| S

    S --> U{Static content\ntier enabled?}
    U -->|Yes| V[Classify query topic\nLocal classifier\nno LLM needed]
    U -->|No| X[Skip to human handoff]

    V --> W{Topic classified?}
    W -->|Yes - known category| AA[Return static content\ndegradation_tier: 4\ntopic: category]
    W -->|No - unknown topic| X

    X --> Y{Human handoff\ntier enabled?}
    Y -->|Yes| Z[Create handoff ticket\nSQS + PostgreSQL\nNotify support team]
    Z --> AB[Return acknowledgment\ndegradation_tier: 5\nestimated_wait: N minutes]
    Y -->|No - all tiers disabled| AC([Return service_unavailable\nwith status page link])
```

---

### Feature Flag and Circuit Breaker State Machine

```mermaid
flowchart TD
    A([Operator action or\nautomatic circuit trip]) --> B{Action type?}

    B -->|Manual flag disable via dashboard| C[Update feature flag\nin LaunchDarkly / Unleash]
    C --> D[Propagate to Redis\nwithin 30 seconds\nvia flag SDK background sync]
    D --> E[All serving instances\nread updated flag\non next request]

    B -->|Circuit breaker trips automatically| F[Circuit state written\nto Redis by orchestrator\ncircuit:{service}:state = open]
    F --> G[All instances read\nopen circuit on next request\nRoute to next tier]

    B -->|Manual circuit reset\nPOST /internal/v1/circuit/reset| H[Write closed state to Redis\noverride automatic logic]
    H --> I[Traffic gradually ramps\nto restored tier\n10% → 50% → 100%]

    G --> J{Automatic recovery\nprobe timer fires?}
    J -->|No - still in cooldown| G
    J -->|Yes - probe time reached| K[Send single probe request\nto LLM provider]

    K --> L{Probe result?}
    L -->|Success| M[Transition to half-open\nSend 10% traffic to tier 1]
    L -->|Failure| N[Reset probe timer\nKeep circuit open\nLog: probe_failed]

    M --> O{10% traffic\nerror rate?}
    O -->|Low - provider recovered| P[Close circuit\nRamp to 50% then 100%\nLog: circuit_recovered]
    O -->|High - still degraded| Q[Re-open circuit\nLog: premature_recovery_detected]
    Q --> J
    P --> R([Normal operation\nAll traffic on tier 1])
```

---

### Human Handoff Flow

```mermaid
flowchart TD
    A([Query reaches tier 5\nhuman handoff]) --> B[Create ticket record\nPostgreSQL: handoff_tickets\nstatus: pending]
    B --> C[Enqueue in SQS\nhigh-priority queue\nfor urgent queries\nstandard queue otherwise]
    C --> D[Return acknowledgment\nto user\nticket_id, estimated_wait_min]

    D --> E[Support team receives\nnotification\nSlack / email / PagerDuty]
    E --> F{Agent available?}

    F -->|Yes - claim ticket| G[Agent claims ticket\nstatus: claimed\nView full conversation context\nfrom session history]
    F -->|No - queue full| H[Update estimated wait\nSend user notification\nif wait > threshold]

    G --> I[Agent composes response\nin support interface]
    I --> J[Post response to API\nPATCH /api/v1/handoff/{ticket_id}/response]
    J --> K{User still connected\nvia SSE / WebSocket?}

    K -->|Yes - active session| L[Push response\nvia SSE stream\nto user's session]
    K -->|No - session expired| M[Send via email or\npush notification]

    L --> N[Update ticket status: resolved\nLog: handoff_resolution_time_minutes]
    M --> N
    N --> O([User receives human response\nSatisfaction rating prompt])
```

---

## API Design

The external API surface is largely unchanged from the normal path — the degradation is transparent in the response payload rather than requiring different endpoints. This is intentional: clients written against the normal path continue to work during degradation without code changes, because they receive a valid response object with additional metadata fields they can optionally inspect.

### 1. External User-Facing API

```
POST /api/v1/query
Body:    { query, session_id?, preferred_tier? }
Returns: {
  answer: "...",
  degradation: {
    tier: 1 | 2 | 3 | 4 | 5,
    tier_name: "ai" | "cache" | "faq" | "static" | "human_handoff",
    reason: "normal_operation" | "llm_unavailable" | "cache_miss" | ...,
    cached_at?: "2025-03-15T14:22:00Z",   -- tier 2 only
    faq_entry_id?: "faq-1234",            -- tier 3 only
    ticket_id?: "tkt-5678",               -- tier 5 only
    estimated_wait_minutes?: 15           -- tier 5 only
  },
  session_id,
  latency_ms
}
```

The `preferred_tier` field allows clients to specify a preference (e.g., a batch processing client that only wants cached responses and should not trigger LLM calls even if the LLM is available). This supports use cases where the caller wants to control cost or latency rather than always getting the best available response.

```
GET  /api/v1/degradation/status         -- current system tier + reason for all clients
GET  /api/v1/sessions/{id}/history      -- conversation history, tier-annotated per turn
POST /api/v1/handoff/{ticket_id}/rating -- user satisfaction rating for handoff responses
```

### 2. Internal Feature Flag and Tier Control API

```
GET  /internal/v1/degradation/tiers         -- current state of all tiers
PATCH /internal/v1/degradation/tiers/{tier} -- enable or disable a specific tier
Body: { enabled: false, reason: "scheduled_maintenance" }

POST /internal/v1/degradation/test
Body: { simulate_tier: 3, duration_seconds: 60, user_id_override: "test-user-1" }
-- run a degradation scenario against a specific test user without affecting others

GET  /internal/v1/degradation/metrics       -- tier distribution for last hour
```

The test endpoint is particularly valuable for validating that fallback tiers work correctly. By targeting a specific test user, operators can trigger and validate each degradation tier in production without affecting real users — this is the key to making chaos engineering safe and routine.

### 3. Tool Calling and MCP Integration

When the system is operating at tier 1 (full AI), the LLM may call tools (database lookups, API calls, calculators). During degradation, tool calls are not available at tiers 2–4 because there is no LLM to parse and emit tool calls. The system tracks which tools were registered for the session and includes a `tools_unavailable` flag in the degradation metadata when tool-calling features are disabled. If the user's query specifically requires a tool call (e.g., "what is my current account balance"), the static content tier should return a message directing the user to check directly rather than trying to serve a cached response that couldn't have the current value.

```
GET  /mcp/v1/tools               -- MCP tool discovery (returns only tools available in current tier)
POST /mcp/v1/tools/call          -- MCP-standard tool call (returns 503 with reason if in degraded tier)
```

---

## API Gateway & Load Balancing

The API gateway plays a specific role in graceful degradation: it must not route requests to serving instances that are in an unhealthy degradation state that would cause worse-than-expected responses. An instance that has lost its Redis connection cannot evaluate feature flags or read circuit breaker state, and its degradation routing decisions would be unreliable. The readiness probe (`/readyz`) for API server instances checks Redis connectivity as one of its health checks — an instance that loses Redis connection marks itself as not-ready and is removed from the load balancer rotation.

Rate limiting during degradation requires special consideration. During an LLM outage, traffic to the service may spike as users retry failed requests, opening multiple browser tabs, or submitting repeated queries hoping to get a real AI response. This retry traffic amplification can overwhelm the fallback tiers (which have lower capacity than the LLM tier). The gateway should tighten rate limits during degradation — if the system is in tier 2 or lower, the per-user request rate limit should be halved to prevent amplified retry traffic from overwhelming the fallback path.

Circuit breakers at the gateway level (not application-level) protect against misbehaving client behavior during incidents. If a specific client is sending requests at 10x its normal rate (a misbehaving client in a retry loop), the gateway's per-client rate limiting should throttle them independently of the system-wide degradation state. This isolation ensures one misbehaving client can't exhaust the fallback tier capacity for everyone else.

TLS 1.3 with session resumption ensures that clients retrying after a connection failure don't pay the full TLS handshake cost on each retry. During an incident when users are retrying frequently, the reduced connection overhead from session resumption meaningfully reduces the gateway's TLS processing load. Certificate management via cert-manager (Kubernetes) or ACM (AWS) ensures certificates don't expire during incidents — certificate expiry during an LLM outage would be a cascading failure of the worst kind.

---

## Key Design Decisions & Trade-offs

**Explicit tier communication vs silent degradation.** The choice to tell users explicitly that they're receiving a degraded response (via the `degradation_tier` metadata) is a deliberate product decision that prioritizes trust over the illusion of seamlessness. Silently returning a cached response as if it were a fresh AI response would seem smoother on the surface, but if the cached response is outdated or doesn't quite fit the question, users lose trust in the system without understanding why. Explicit degradation metadata allows the UI to render a "using cached response" banner, which sets appropriate expectations. Research in chatbot design consistently shows users prefer honest limitation disclosure over silent quality degradation.

**Pre-warmed semantic cache vs organic cache population.** Building the semantic cache only from organic traffic means the cache is cold at the start of an outage — the first users to ask common questions during an outage get a cache miss and fall through to lower tiers. Pre-warming solves this by proactively caching the most common question categories during healthy periods. The cost is a background job that runs LLM queries specifically for cache population (adding a few percent to LLM spend), but the payoff is dramatically higher cache hit rates during outages.

**FAQ tier as manually curated content.** The FAQ tier is more reliable than the semantic cache because its content is authored by humans who know what the correct answer is. But it requires maintenance effort — someone has to write FAQ entries, keep them current, and expand them as new common questions emerge. Without this maintenance, the FAQ tier becomes stale and unhelpful. The design explicitly assigns ownership of FAQ content to a content team with a quarterly review cadence, making the maintenance burden explicit rather than leaving it as an implicit responsibility.

**Per-feature circuit breakers vs system-wide degradation.** The system uses per-tier circuit breakers rather than a single system-wide degradation flag. This means the FAQ service can fail without affecting the semantic cache, and the semantic cache can be slow without affecting the LLM tier. A system-wide degradation flag would be simpler to implement but would force all features to degrade together even when some are functioning normally. Per-feature circuit breakers are more complex to operate but allow more granular degradation — the semantic cache might be 100% functional and serving 40% of traffic while the FAQ service is down.

**Human handoff as a reliable queue, not a fire-and-forget.** The human handoff tier writes to both SQS and PostgreSQL before returning an acknowledgment to the user. This dual-write ensures no ticket is lost even if SQS experiences an issue. The durability of the handoff is non-negotiable — a user whose AI query failed and who escalated to a human must have confidence their request was received. The latency of the dual-write (a few milliseconds for the PostgreSQL insert) is worth the durability guarantee.

**Gradual ramp-up on recovery.** When the LLM becomes available again after an outage, routing all traffic back immediately creates the risk of re-triggering the circuit — the recovering provider may be under increased load from the accumulated demand. The gradual ramp (10% → 50% → 100% with success rate monitoring at each step) provides a controlled recovery. The downside is a few minutes of continued partial degradation after the LLM is technically available, which is a small cost for the protection against immediate re-failure.

---

## Failure Modes & Mitigations

**Redis unavailable at the time of an LLM outage.** If Redis fails at the same time as the LLM (a compound failure), the degradation router cannot read feature flags or circuit breaker state. Mitigation: the degradation router has a local in-process cache of feature flags and circuit states with a 2-minute TTL. If Redis is unreachable, it uses this stale cache to make degradation decisions rather than failing entirely. The worst case is 2 minutes of acting on potentially outdated flag state — which is acceptable compared to returning raw errors to all users.

**Semantic cache returning confidently wrong answers.** The semantic cache can return a cached response for a query that is semantically similar but not actually asking the same question. At a cosine similarity threshold of 0.92, most matches are legitimate — but edge cases exist. Mitigation: the UI should prominently show the cached response timestamp and a "this answer may be outdated" notice for all tier 2 responses, giving users the context they need to judge whether to trust the answer. For high-stakes queries (identified by topic classification), the system can use a more conservative threshold (0.96) to require higher confidence before serving a cached response.

**FAQ tier returning irrelevant answers.** If the BM25 matching returns a FAQ entry with a score just above the minimum threshold, the answer may be only loosely relevant to the user's question. Mitigation: include a "was this helpful?" prompt on all FAQ-tier responses. Low helpfulness ratings on specific FAQ entries trigger a review flag, and the content team re-evaluates those entries during their next review cycle. Over time, this feedback loop improves FAQ match quality.

**Human handoff queue overflow.** During a long outage, more users escalate to human handoff than the support team can handle. The queue grows and wait times balloon. Mitigation: the system monitors queue depth and average handle time and updates the estimated wait time shown to users dynamically. If wait time exceeds a threshold (e.g., 2 hours), the system offers users the option to receive a callback rather than waiting, or redirects them to self-service documentation. The queue is bounded — very long waits are surfaced as an operational alert to manage support staffing.

**All tiers disabled simultaneously.** An operator mistakenly disables all feature flags during a test, leaving the system with no available tier. Mitigation: the feature flag system enforces a constraint that at least one tier must always be enabled. The admin UI validates this constraint before saving a configuration change that would disable all tiers. If somehow all tiers are disabled, the system returns a structured `service_unavailable` response with a link to the status page and a message explaining the situation — never a raw 503 with no context.

---

## Scaling Considerations

The degradation tiers have very different scaling profiles. The LLM tier is the highest-capacity tier and scales by adding provider capacity. The semantic cache tier is limited by Redis memory and query volume — adding Redis Cluster nodes scales both. The FAQ tier is a lightweight read-only service that scales horizontally by adding more FAQ service instances; it has no shared state. The static content tier is essentially a static file server with a local classifier — it scales to arbitrary load with minimal resources. Human handoff is the lowest-capacity tier and does not scale linearly — it's bounded by human agent availability.

During a major LLM outage, the lower tiers experience dramatically increased load. If 100% of traffic flows to the semantic cache tier, that's potentially 10–100x the cache's normal query rate. The semantic cache's Redis Cluster must be provisioned for this peak case, not just the normal case. Over-provisioning the Redis Cluster for the outage scenario is a deliberate choice — the alternative is cache overload during exactly the scenarios when the cache matters most.

The human handoff queue must be monitored for depth and drain rate. If the queue drains faster than agents can process tickets (drain rate < arrival rate), wait times increase. Monitoring should alert when queue depth exceeds the team's daily processing capacity so staffing decisions can be made before the queue grows unmanageable.

---

## Tech Stack

Python with FastAPI handles the AI orchestrator and degradation router. The degradation tier logic is a clean sequential decision function — not complex enough to warrant a dedicated library. Feature flags use LaunchDarkly (managed, SDK available in all major languages) or Unleash (open-source, self-hosted). The semantic cache embedding is computed via the same embedding model service used for RAG, ensuring consistency between query and cached embeddings. The FAQ service uses PostgreSQL full-text search for its BM25-equivalent matching, which is sufficient for corpora under 10,000 entries without requiring a separate search engine.

The self-hosted fallback model (tier between semantic cache and FAQ in some deployments) uses vLLM with Llama 3 or Mistral, deployed on a GPU instance that is always on. The cost of keeping this instance warm (approximately $500–700/month for a GPU instance) is the price of the live-inference fallback guarantee. For organizations where cost is more critical than having live fallback inference, this tier can be omitted and the cache/FAQ/static tiers are sufficient.

---

## Cost Considerations

The additional cost of graceful degradation is primarily the cost of the infrastructure that runs when the primary LLM is unavailable. The semantic cache (Redis) runs continuously and adds $200–400/month to the Redis cluster cost for the additional memory needed to store cache entries. The FAQ service and static content tier are lightweight and add negligible cost. The self-hosted fallback model (if included) adds $500–700/month for a warm GPU instance.

The benefit side of the equation is the avoided cost of user churn and support load during outages. If the primary LLM goes down for 30 minutes and the system serves 1,000 users from cache and FAQ during that window rather than showing them errors, the churn and support ticket avoided is worth far more than the infrastructure cost of the fallback tiers. The economic argument for graceful degradation is generally strong for any system where users depend on the AI functionality for their daily work.

---

## Monitoring & Observability

Tier distribution is the primary health metric for this system: what percentage of responses came from each tier over the last hour? During normal operation, this should be approximately 100% tier 1. Any non-trivial percentage at tier 2 or below indicates degradation is active. Tracking tier distribution over time provides the complete history of degradation events — when they started, how long each tier was active, and the progression from tier to tier during a recovery.

Time in each degraded tier matters for SLA tracking. If the system spends 4 hours in tier 3 (FAQ) during a month, that's potentially 4 hours of degraded user experience that counts against quality commitments. Tracking cumulative time at each tier per week and month provides the data needed for SLA reporting and improvement discussions.

User impact metrics at each tier — query volume, user session count, downstream metrics like page abandonment rate or task completion rate — quantify how much the degradation actually affected users. A 30-minute tier 3 event with 5% of users affected is very different from a 30-minute tier 3 event with 80% of users affected, even though both show the same tier distribution pattern.

Pre-warming job health is a monitoring concern specific to this system. If the pre-warming job fails silently, the semantic cache will be cold the next time an LLM outage occurs, dramatically reducing cache hit rates. Monitor the pre-warming job's last-successful-run timestamp and alert if it hasn't run within the expected interval (daily, in most deployments).
