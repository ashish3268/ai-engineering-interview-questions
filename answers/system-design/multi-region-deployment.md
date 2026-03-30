# What Are the Key Considerations for Multi-Region Deployment of AI Systems?

## Overview

A multi-region AI deployment is about two things: keeping the service available even when a cloud region has an outage, and serving users from compute that is geographically close to them to minimize latency. These two goals share infrastructure but have different design implications. For a customer support AI, a single-region deployment is sufficient until the cost of a regional outage becomes unacceptable — then you add a secondary region for disaster recovery. For a global product serving users across Europe, Asia, and the Americas, the latency reduction from regional deployment is a core feature, not just an HA concern. The system described here serves both: a global load balancer routes users to the nearest healthy region, each region operates independently with its own model serving infrastructure and data stores, data is replicated asynchronously across regions with conflict resolution for shared state, and a regional failure causes automatic failover to the next nearest region within 60–90 seconds without operator intervention. Every design choice in this document is shaped by the tension between consistency (all regions seeing the same data) and availability (each region continuing to serve requests even when it can't reach the others).

---

## Requirements

### Functional

The system must serve users from the nearest healthy region, with latency targets of under 200ms for API responses (excluding LLM generation time) for users in any supported geography. It must continue serving user requests when any single region fails, with automatic failover to the next nearest region. Conversation session state must be restorable in the failover region so users don't lose their conversation when failover occurs. Data residency requirements must be enforced per user or per tenant — EU users' data must stay in EU regions, and the system must reject any request that would violate this constraint rather than silently routing to a non-compliant region. Vector indexes and knowledge bases must be replicable across regions so each region can answer queries independently without cross-region data plane calls.

### Non-Functional

Cross-region replication lag must be under 5 minutes for user session data and under 30 minutes for vector index updates. The cost of cross-region data transfer must be explicitly managed — inter-region bandwidth is the most surprising cost in multi-region deployments, and it can dwarf compute costs if not controlled. Recovery Time Objective (RTO) for regional failover is 60–90 seconds (the time for DNS to propagate and clients to reconnect). Recovery Point Objective (RPO) is under 5 minutes for session data (the replication lag window) and effectively zero for transactional data written with synchronous cross-region replication.

---

## High-Level Architecture

```
          Global Load Balancer
       (Anycast / GeoDNS / Cloudflare)
                  │
    ┌─────────────┼─────────────┐
    │             │             │
    ▼             ▼             ▼
 US-EAST       EU-WEST      APAC-EAST
 (primary)    (primary)    (primary)
    │             │             │
┌───┴───┐     ┌───┴───┐     ┌───┴───┐
│  API  │     │  API  │     │  API  │
│ Layer │     │ Layer │     │ Layer │
└───┬───┘     └───┬───┘     └───┬───┘
    │             │             │
┌───┴───┐     ┌───┴───┐     ┌───┴───┐
│ Model │     │ Model │     │ Model │
│Serving│     │Serving│     │Serving│
└───┬───┘     └───┬───┘     └───┬───┘
    │             │             │
┌───┴───┐     ┌───┴───┐     ┌───┴───┐
│Vector │     │Vector │     │Vector │
│  DB   │←───→│  DB   │←───→│  DB   │
└───┬───┘     └───┬───┘     └───┬───┘
    │             │             │
┌───┴───┐     ┌───┴───┐     ┌───┴───┐
│ Redis │     │ Redis │     │ Redis │
│  (L)  │←───→│  (L)  │←───→│  (L)  │
└───┬───┘     └───┬───┘     └───┬───┘
    │             │             │
    └─────────────┼─────────────┘
                  │
         Global PostgreSQL
       (CockroachDB or Aurora
        Global Database)
        (transactional data,
         user accounts, ACLs)
```

### Key Components

The **Global Load Balancer** uses anycast routing or GeoDNS to direct each user to their nearest region. Anycast (used by Cloudflare) works by announcing the same IP address from multiple locations simultaneously — BGP routing automatically directs each client to the nearest announcement point without any application-level routing logic. GeoDNS (Route 53, Cloudflare Traffic Manager) resolves DNS queries to different IP addresses based on the requester's geographic location. Both approaches require health checks to detect regional failures and stop routing traffic to unhealthy regions. The health check probes each region's `/healthz` endpoint every 10–30 seconds; two consecutive failures trigger removal from routing.

Each **Regional API Layer** is a full, independent deployment of the API server pool, API gateway, and rate limiting infrastructure. A region that loses connectivity to other regions must continue serving users in that region from its local data stores. This design — where each region can operate independently — is the key architectural property that provides both HA and low latency. A region that needs to call another region for every request is neither highly available nor low-latency.

The **Model Serving Layer** in each region deploys the primary LLM client for the region's cloud provider API (e.g., OpenAI in US-EAST, Anthropic in EU-WEST as a primary for EU data residency compliance) plus a self-hosted fallback model on GPU instances within the region. Having a self-hosted model within each region is what enables the system to serve AI responses during cloud provider outages without cross-region API calls. vLLM on GPU instances handles this.

The **Vector Index Replication** ensures each region has a local copy of the full knowledge base so queries don't require cross-region reads. Qdrant's cluster mode supports replication across nodes; for cross-region replication, an async replication pipeline writes updates to a change log, and a consumer in each target region applies them to its local index. This is eventually consistent — a document indexed in US-EAST is visible in EU-WEST within minutes, not milliseconds.

The **Global PostgreSQL Layer** handles transactional data that needs cross-region consistency: user accounts, ACLs, billing records, and audit logs. CockroachDB and AWS Aurora Global Database both support multi-region writes with automatic conflict resolution. For read-heavy workloads, Aurora Global Database's approach of having a single writer region with multiple read replicas is simpler and lower-latency for reads. For write-heavy workloads where global write latency matters, CockroachDB's multi-master approach allows writes from any region.

---

## Data Flow

1. A user in Frankfurt sends a request. DNS resolves the API hostname to the EU-WEST region's IP via GeoDNS.
2. The EU-WEST API gateway validates the JWT, checks the user's data residency requirement (EU only), and confirms the request is eligible for EU processing. If the user's data residency flag requires EU-only processing, any failover during this session must also go to an EU region (not US-EAST), which is enforced by the global load balancer's routing rules.
3. The EU-WEST API server reads the session from the EU-WEST Redis instance (local read, sub-millisecond). If the session doesn't exist locally (the user's last session was in a different EU datacenter), it fetches from the global MongoDB replica set read replica in EU-WEST.
4. The EU-WEST vector database handles the retrieval query locally. No cross-region call is needed because the vector index is fully replicated. The local Qdrant cluster returns results within 50–100ms.
5. The EU-WEST model serving layer calls the regional LLM endpoint. For EU data residency compliance, the EU-WEST region may use Azure OpenAI EU deployment or Anthropic's EU API (which processes requests within EU infrastructure) rather than the US-based endpoints.
6. The response is returned to the user. The EU-WEST session is updated in local Redis and asynchronously replicated to the global session store (MongoDB) within seconds.
7. Audit and billing events are written to the global PostgreSQL layer (CockroachDB), which replicates to all regions. Reads for billing reports can be served from any region's replica.

---

## Workflow Orchestration

Multi-region orchestration has two distinct concerns: the data synchronization pipelines that keep regional data stores in sync, and the failover orchestration that redistributes traffic when a region fails.

The **vector index replication pipeline** is the most complex data sync pipeline. Each region's ingestion worker writes to a shared change log (Kafka with cross-region replication, or DynamoDB Streams) when a document is indexed. A consumer in each target region reads from this change log and applies updates to its local vector index. The pipeline is designed for eventual consistency — there is an intentional lag (typically 5–30 minutes) between a document being indexed in the source region and becoming searchable in other regions. This lag is acceptable because vector index updates are not real-time operational events; they are knowledge base updates that users tolerate having propagate over minutes. The pipeline tracks replication progress per region so operators can monitor whether any region is falling behind.

**Session data replication** is lower latency but lower durability requirement. Session data (conversation history) is written to each region's Redis and MongoDB synchronously within the region. Cross-region replication of session data is asynchronous: MongoDB's multi-region replica set configuration replicates sessions to other-region secondaries with typical lag under 1 second. For session continuity on failover, the secondary region can serve the user's session from the MongoDB replica within a second of failover. The user may lose the last few seconds of their session (messages exchanged during the replication lag window), but they do not lose the full conversation history.

**DNS failover orchestration** is managed by Route 53 or Cloudflare. Health checks probe each region's load balancer endpoint every 10–30 seconds. When a region fails two consecutive probes, it is removed from the DNS routing pool. DNS TTL is set to 60 seconds so clients discover the routing change within one TTL window. The total failover time is: failure detection (up to 30 seconds of probe interval) plus DNS propagation (up to 60 seconds TTL) plus client reconnect. In practice, failover completes in 60–90 seconds for most clients.

---

## Database Design

The **vector database** is the most complex storage system to manage across regions because vector indexes are large, cannot be sharded arbitrarily (shard keys must account for semantic distribution), and require specific hardware (high-memory instances) to serve efficiently. Each region maintains a full copy of the global vector index. Qdrant's distributed mode with a replication factor of 2 handles intra-region HA; cross-region replication is implemented at the application level using an async change log. For large indexes (100M+ vectors), full cross-region replication of every shard is expensive in storage and bandwidth. The practical mitigation is namespace isolation: each tenant's vectors are in a separate namespace, and not every namespace needs to be in every region — only the namespaces whose tenants have users in that region.

The **Redis** in each region handles only local traffic and is a regional component, not a global shared one. Session data is written to the local Redis first, then asynchronously pushed to MongoDB for cross-region durability. The Redis instances in different regions do not replicate directly to each other — they are independent. This is a deliberate choice: synchronous cross-region Redis replication would add the inter-region network latency to every cache write, eliminating the performance advantage of local Redis. The tradeoff is that after a regional failover, the new region's Redis is cold for the user's session and must be warmed from MongoDB — adding one MongoDB read latency to the first request after failover.

The **global PostgreSQL layer (CockroachDB)** stores data that has strict consistency requirements across regions: user accounts, ACLs, billing records, and API keys. CockroachDB's multi-region tables allow you to designate a home region per row, ensuring that reads and writes for a specific user are low-latency in their home region while remaining consistent globally. For a US user, their user account row's home region is US-EAST; reads and writes to that row from US-EAST are local-latency, while reads from EU-WEST have cross-region latency (50–100ms). This design optimizes for the common case (user accessing from their home region) while maintaining global consistency.

For **data residency compliance**, each user's data residency requirement is stored in their user record in PostgreSQL and enforced at multiple layers. The global load balancer uses routing policies that prevent EU-restricted users from being routed to non-EU regions even during failover. If all EU regions are unavailable, EU-restricted users receive a `503` with an explanation that the service is temporarily unavailable in their region rather than being silently routed to a US region. This strict enforcement is required for GDPR compliance — routing EU user data through a US region, even temporarily, could constitute a compliance violation.

---

## Caching Strategy

Semantic query caches in each region are independent and contain only the query-response pairs that users in that region have generated. There is no cross-region semantic cache replication — this would be expensive in bandwidth and the cache hit rate from another region's queries would be low (different users in different regions don't necessarily ask the same questions). Each regional cache warms organically from local traffic and via the pre-warming job that runs nightly based on that region's query logs.

Rate limit counters in Redis are per-region. This creates a theoretical inconsistency: a user could exhaust their rate limit in US-EAST, then switch to EU-WEST (via VPN or failover) and get fresh limits. For most use cases this is acceptable — rate limiting is primarily about protecting the system from abuse, and a user who legitimately fails over regions should not have their session disrupted by cross-region rate limit coordination. For strict quota enforcement (billing-based token limits), the global token spend counter lives in the global PostgreSQL layer where consistency is enforced.

The vector index in each region is cached in memory by the Qdrant cluster — this is what makes vector search fast. The memory requirement for the full index is significant: at 1536-dimensional float32 vectors, 10 million vectors require approximately 60GB of memory. This drives the choice of high-memory instance types for vector database nodes and is a primary cost driver in multi-region deployments (each region needs its own high-memory instance pool for the vector index).

---

## Session Management

Session management in a multi-region context has a specific challenge: a user mid-conversation in one region should be able to continue seamlessly in another region after a failover. The architecture handles this through the separation of hot and cold session state. Hot state (the last few turns, actively needed for the next response) lives in regional Redis. Cold state (the full conversation history, needed for session restoration after failover) lives in the global MongoDB replica set, which is available in all regions.

On regional failover, the global load balancer routes the user to the next available region. The user's client retries the connection (HTTP retry or SSE reconnect). The new region's API server receives the request with the same session ID from the user's JWT. It checks local Redis (cache miss, since this is a new region for this session) and falls back to MongoDB, which has a replica in the new region. MongoDB returns the last N turns of conversation history. The new region reconstructs the Redis session from this history and serves the request. The user experiences a one-time latency spike on the first request after failover (the MongoDB read), then normal latency for subsequent requests within the new region.

Session affinity at the load balancer level — routing all requests from the same user to the same region — seems like it would simplify this. In practice, it is problematic: it prevents load balancing improvements, complicates failover (you must actively redirect affinity), and the per-request session state design already handles multi-region correctly. Stateless session management at the application layer, with distributed state in MongoDB and Redis, is the right approach regardless of whether load balancer affinity is used.

---

## Flow Diagrams

### Global Request Routing and Data Residency Enforcement

```mermaid
flowchart TD
    A([User sends request]) --> B[Global Load Balancer\nGeoDNS or Anycast\nRoute to nearest region]
    B --> C{Nearest region\nhealthy?}
    C -->|No - region failing| D[Route to next nearest\nhealthy region\nLog: regional_failover]
    C -->|Yes| E[API Gateway in region\nValidate JWT\nExtract user_id, data_residency_requirement]

    E --> F{Data residency\nrequirement?}
    F -->|EU-only| G{Current region\nin EU?}
    G -->|No - wrong region| H[Return 451 Unavailable\nFor Legal Reasons\nDirecting to EU endpoint]
    G -->|Yes| I[Proceed with request]
    F -->|US-only| J{Current region\nin US?}
    J -->|No| K[Return 451 redirect\nto US endpoint]
    J -->|Yes| I
    F -->|No restriction| I

    I --> L[Read session from regional Redis\nlocal read < 1ms]
    L --> M{Session in\nlocal Redis?}
    M -->|Yes| N[Proceed with session]
    M -->|No - first request in region| O[Read from regional\nMongoDB replica\nN-turn history]
    O --> P[Reconstruct Redis session\nfrom MongoDB history]
    P --> N

    N --> Q[Local vector search\nRegional Qdrant cluster\nno cross-region call]
    Q --> R[Regional LLM call\nRegional model endpoint\nData stays in region]
    R --> S[Stream response to user]
    S --> T[Write session to regional Redis\nAsync: replicate to MongoDB\nAsync: audit log to global PostgreSQL]
```

---

### Vector Index Cross-Region Replication

```mermaid
flowchart TD
    A([Document indexed in US-EAST]) --> B[Ingestion worker\nUpsert vectors to US-EAST Qdrant\nWrite change event to Kafka]

    B --> C[US-EAST Kafka Topic\ndocument_index_events\nPartitioned by tenant_id]

    C --> D[EU-WEST replication consumer\nReads from US-EAST Kafka\nvia cross-region Kafka MirrorMaker]

    C --> E[APAC-EAST replication consumer\nReads from US-EAST Kafka]

    D --> F{Validate event\nTenant has EU users?}
    F -->|No - tenant not in EU| G([Skip - no EU replication needed])
    F -->|Yes| H[Apply to EU-WEST Qdrant\nUpsert vectors + metadata]
    H --> I[Write replication checkpoint\nPostgreSQL: replication_lag table\nlast_replicated_offset per region]

    E --> J{Validate event\nTenant has APAC users?}
    J -->|No| K([Skip])
    J -->|Yes| L[Apply to APAC Qdrant]
    L --> M[Write checkpoint]

    I --> N{EU replication lag\n> 30 minutes?}
    N -->|Yes| O[Alert: replication_lag_warning\nRegion: EU-WEST\nLag: N minutes]
    N -->|No| P([Replication healthy])
    M --> Q{APAC lag\n> 30 minutes?}
    Q -->|Yes| R[Alert: replication_lag_warning\nRegion: APAC-EAST]
    Q -->|No| S([Replication healthy])
```

---

### Regional Failover Flow

```mermaid
flowchart TD
    A([US-EAST region fails]) --> B[Route 53 health check\nProbe fails: GET /healthz]
    B --> C{Two consecutive\nfailures?}
    C -->|No - single probe failure| D([Continue monitoring])
    C -->|Yes| E[Remove US-EAST from\nDNS routing pool\nLog: regional_failover_initiated]

    E --> F[US clients re-resolve DNS\nWithin 60s TTL window]
    F --> G[DNS returns US-WEST-2\nor EU-WEST for US users\nbased on next-nearest policy]

    G --> H[Client reconnects\nto new region]
    H --> I[New region API gateway\nReceives request\nwith same session_id JWT]

    I --> J[Session lookup in regional Redis\ncache miss - new region]
    J --> K[Fetch from MongoDB replica\nIn new region]
    K --> L{Session found\nin MongoDB?}
    L -->|Yes| M[Reconstruct session\nWrite to new region Redis]
    L -->|No - new user| N[Create fresh session]

    M --> O[Serve request normally\nfrom new region\nLog: session_restored_after_failover]
    N --> O

    O --> P[Monitor US-EAST recovery\nHealth check probes continue\nevery 30s]
    P --> Q{US-EAST healthy again?}
    Q -->|No| P
    Q -->|Yes - two consecutive successes| R[Gradually add US-EAST\nback to routing pool\n5% → 25% → 50% → 100%]
    R --> S([Regional recovery complete\nLog: region_restored])
```

---

## API Design

### 1. External User-Facing API

The external API is region-agnostic from the client's perspective — clients always connect to a single global hostname (e.g., `api.yourproduct.com`) and the global load balancer handles region selection transparently.

```
POST /api/v1/query
Headers: Idempotency-Key: <uuid>
Body:    { messages: [...], session_id?, collection_id? }
Returns: SSE stream
  event: token  data: { token: "..." }
  event: done   data: {
    id, model_used, session_id,
    serving_region: "eu-west",    -- for debugging and compliance verification
    data_residency: "eu",
    usage: { prompt_tokens, completion_tokens }
  }

GET /api/v1/health/regional           -- per-region health for status page display
Returns: {
  regions: [{
    name: "us-east", status: "healthy", latency_ms: 145, last_check: "..."
  }, ...]
}
```

Including `serving_region` in the response is important for compliance verification — EU customers can confirm their requests are being served from EU infrastructure — and for debugging latency issues (a user reporting slow responses might be getting routed to a distant region).

### 2. Internal Cross-Region Data Management API

These endpoints are used by internal tooling for replication monitoring and operational tasks.

```
GET  /internal/v1/replication/status          -- per-region, per-data-type lag
Returns: {
  vector_index: {
    "eu-west": { lag_minutes: 3, last_event_at: "..." },
    "apac-east": { lag_minutes: 8, last_event_at: "..." }
  },
  sessions: { "eu-west": { lag_seconds: 2 }, "apac-east": { lag_seconds: 4 } }
}

POST /internal/v1/replication/backfill        -- trigger manual backfill for a region
Body: { region: "apac-east", data_type: "vector_index", from_timestamp: "..." }

GET  /internal/v1/regions/routing             -- current traffic distribution by region
POST /internal/v1/regions/{region}/drain      -- gradually drain traffic from region
POST /internal/v1/regions/{region}/undrain    -- restore region to full traffic
```

### 3. Data Residency Enforcement API

```
GET  /internal/v1/users/{user_id}/residency           -- user's data residency requirement
PATCH /internal/v1/users/{user_id}/residency          -- update residency constraint
Body: { requirement: "eu-only" | "us-only" | "none", effective_at: "..." }

GET  /internal/v1/compliance/audit?user_id={id}       -- audit log of which regions
                                                      -- served requests for this user
```

---

## API Gateway & Load Balancing

The global load balancer is the first line of the multi-region architecture. Cloudflare Traffic Manager or AWS Route 53 with latency-based routing and health checks is the standard choice. Anycast (Cloudflare) provides the lowest-latency routing because the same IP address is announced from multiple PoPs and BGP routes each client to the nearest — no DNS lookup is needed to get optimal routing. GeoDNS (Route 53) is simpler to configure and provides more explicit control over which geographic regions map to which infrastructure regions.

Within each region, the API gateway handles JWT validation, rate limiting, and routing. The gateway is configured with knowledge of the data residency rules: a middleware checks the user's `data_residency` claim in the JWT against the current region before processing any request. This check is the last-line enforcement against routing configuration bugs — even if the global load balancer misconfigures and routes an EU-restricted user to US-EAST, the US-EAST gateway will reject the request with a `451` redirect.

Load balancing within each region uses least-connections for the same reasons as in single-region deployments — LLM call latency is variable and least-connections prevents pile-ups on instances stuck on slow calls. Health checks at the regional load balancer probe each API server every 10 seconds; a failed instance is removed from rotation within 20 seconds.

TLS 1.3 is enforced globally. TLS session tickets are scoped per region — a session ticket issued by an EU-WEST gateway cannot be resumed at a US-EAST gateway because they use different session ticket keys. This means that on regional failover, the first request from a client to the new region pays a full TLS handshake cost (one additional round trip at TLS 1.3). The subsequent requests resume normally. The additional latency on the first post-failover request is acceptable.

For internal service-to-service calls within a region, mTLS is enforced via Istio. Cross-region service calls (the replication pipeline, not the user request path) also use mTLS with certificates issued by a global internal CA, ensuring that inter-region communication cannot be intercepted or forged.

---

## Key Design Decisions & Trade-offs

**Active-active vs active-passive multi-region.** Active-active means all regions serve user traffic simultaneously, providing both latency benefits (local serving) and HA benefits (failover is a rebalancing, not a cold start). Active-passive means one region is warm and the other is standby, taking over on failover. Active-active is more complex and more expensive (full infrastructure in every region) but is the right choice for global products where latency from distant regions is a product issue, not just an HA concern. Active-passive is appropriate for DR-only scenarios where the secondary region exists solely for failover and cost is constrained.

**Eventual consistency for vector indexes.** The decision to use async, eventually consistent replication for vector indexes rather than synchronous cross-region replication is a deliberate trade-off. Synchronous replication would mean every document indexed in one region must be confirmed by all other regions before the indexing operation returns — adding cross-region network latency (50–150ms) to every indexing operation. With 10 minutes of cross-region latency, this could turn a 5-second ingestion job into a 15-second one. The eventual consistency approach accepts that documents may be visible in one region before others — a user searching immediately after uploading in the same region sees the document; a user in another region sees it within minutes. For knowledge bases that don't change in real-time, this lag is entirely acceptable.

**Global write database (CockroachDB vs Aurora Global).** The choice between CockroachDB (multi-master, writes from any region) and Aurora Global Database (single writer, multi-region reads) depends on write patterns. For user account management, billing, and ACLs, writes happen from the user's home region and reads are needed globally. Aurora Global Database's single-writer model with multi-region read replicas handles this pattern with lower operational complexity than CockroachDB. Aurora Global Database achieves under 1 second replication lag for reads and under 1 minute failover to a new writer region. CockroachDB is worth the additional complexity only when you need sub-second writes from multiple regions simultaneously, which most AI systems don't.

**Data residency as a hard constraint, not a soft preference.** Making data residency a hard constraint — rejecting requests that would violate it rather than routing suboptimally — means EU-restricted users get service unavailable errors when all EU regions are down rather than seamless failover to US regions. This is the legally correct behavior for GDPR-covered systems, but it means the service availability for EU users is bounded by EU region availability, not global availability. For systems that process personal data from EU users, this is the correct trade-off: GDPR compliance is not negotiable, even at the cost of availability.

**Per-region embedding models vs shared embedding service.** Running the embedding model in each region avoids cross-region calls for embedding at query time, keeping query latency low. The risk is embedding model version drift — if US-EAST updates to a newer embedding model and EU-WEST doesn't update simultaneously, the query embeddings and the index embeddings may use different models, silently degrading retrieval quality. Mitigation: treat embedding model version as a deployment artifact that must be updated atomically across all regions. Centralized embedding model versioning, with a global config that all regions read to determine which model version to use, prevents drift. A cross-region embedding service (one central service) is simpler to version but adds cross-region latency to every query.

**Cost of cross-region data transfer.** Cross-region data transfer is priced at $0.01–0.09 per GB by most cloud providers, depending on the specific route. For a system with a large vector index (hundreds of GB) replicating to three regions, the monthly data transfer cost for initial replication can run into thousands of dollars. Ongoing incremental replication is cheaper but still meaningful. The mitigation strategies are: compress replication payloads (vectors compress well with LZ4 or Zstd), batch replication updates rather than streaming every individual change, and use cloud provider backbone networks (AWS backbone vs internet routing) which often have lower rates than internet transfer.

---

## Failure Modes & Mitigations

**Regional network partition (not full outage, just connectivity issues).** A region might be healthy internally but unable to reach other regions or the global load balancer health check endpoint. Traffic stops routing there, but the region continues serving users who are connected to it. Users in the partitioned region experience normal service; users trying to connect from scratch are routed elsewhere. Mitigation: design the API servers to continue serving from local Redis and vector database even with zero cross-region connectivity. Session writes to MongoDB will queue and replay when connectivity restores. The system should detect and alert on cross-region connectivity loss separately from component health.

**Vector index replication falling behind.** If the Kafka consumer for vector replication falls behind due to a slow consumer or high ingestion rate in the source region, the target region's vector index becomes stale. Users in the target region get search results that don't include recently indexed documents. Mitigation: alert when replication lag exceeds 30 minutes. For each tenant, track the most recent indexing event and compare against what's visible in each region's index — the difference is the replication lag for that tenant's documents. If a specific tenant's lag exceeds the alert threshold, consider temporarily routing that tenant's queries to the source region (accepting latency) rather than serving stale results.

**DNS failover too slow for some clients.** DNS TTL of 60 seconds means most clients re-resolve within 60 seconds. But some clients (mobile apps with aggressive DNS caching, systems behind corporate DNS proxies) may cache DNS responses for longer than the TTL. These clients continue routing to the failed region for minutes after failover. Mitigation: the API server in the failed region should return `503` with a `Retry-After` header and a hint in the body suggesting the client re-resolve DNS. Well-implemented clients interpret the 503 and trigger a DNS re-resolution. Additionally, keeping DNS TTL at 60 seconds (rather than longer values that would reduce DNS query load) is the correct operating mode for a multi-region system — the DNS query load is negligible compared to the benefit of fast failover.

**Conflicting writes to CockroachDB.** In active-active mode where multiple regions can write to CockroachDB simultaneously, two regions might try to update the same record concurrently. CockroachDB resolves this with serializable transaction isolation — conflicting writes result in one transaction succeeding and the other being retried. The retry logic must be built into the application layer's CockroachDB client. Operations like billing counter increments should use atomic SQL operations (`UPDATE SET balance = balance - cost WHERE balance >= cost`) rather than read-modify-write patterns that are vulnerable to serialization errors.

**Operator error during DR drill.** DR drills (intentional region failovers) can cause real user impact if executed incorrectly. Mitigation: run DR drills during low-traffic windows with a canary — first drain 5% of traffic from the target region, verify the other region handles it correctly, then proceed with the full drain. Automate the drill procedure as a runbook (not just documentation) so the steps are reproducible and less prone to operator error. Track drill frequency and outcomes in a blameless postmortem process.

---

## Scaling Considerations

The vector database is the most expensive component to scale across regions because each region needs its own high-memory instance pool. A 100M-vector index at 1536 dimensions requires approximately 600GB of memory across the cluster — this is typically spread across 4–6 nodes each with 128–256GB RAM. At three regions, this is 12–18 high-memory nodes for the vector index alone. The mitigation is tenant-aware replication: not every tenant's data needs to be in every region. Only tenants with users in a given region need their vector namespace replicated there. For a product where 80% of tenants are US-only, EU-WEST and APAC-EAST only need 20% of the index, dramatically reducing their storage requirements.

The global PostgreSQL layer (CockroachDB or Aurora Global) scales by adding read replicas in each region. For workloads where cross-region read latency matters (e.g., ACL lookups on every request), pinning the user's ACL data to their home region ensures local-latency reads for the common case. CockroachDB's region-pinned tables are designed exactly for this pattern — you designate a home region per row and reads from that region are local, while reads from other regions pay cross-region latency.

Traffic growth in a specific region may require scaling that region's compute independently of others. Kubernetes HPA scales the API server pool based on CPU and request queue depth per region. The vector database and Redis scale by adding nodes within the region's cluster, without affecting other regions. The global load balancer's routing weights can be adjusted to shift traffic between regions (e.g., route more US traffic from US-EAST to US-WEST-2 during a scaling event) without any regional code changes.

---

## Tech Stack

The global load balancing layer uses Cloudflare Traffic Manager for anycast routing and health checks, or AWS Route 53 with latency-based routing and Route 53 Application Recovery Controller for automated failover. Cloudflare has the advantage of built-in DDoS protection and a global anycast network; Route 53 integrates more naturally with AWS infrastructure.

Each region runs a standard stack: FastAPI for the API server layer, Kong or Envoy as the API gateway, Qdrant in distributed mode for the vector index, Redis Cluster for session and cache, and a MongoDB Atlas replica set (Atlas supports multi-region clusters natively with regional read preference). The global transactional database uses CockroachDB serverless for lower-traffic systems (pay-per-use, automatic global distribution) or Aurora Global Database for higher-traffic AWS-native deployments.

Cross-region replication for vector indexes uses Kafka with Kafka MirrorMaker 2 for cross-region topic replication. The replication consumer in each region is a Python worker using the kafka-python or confluent-kafka library. For the Kafka infrastructure itself, Confluent Cloud supports multi-region clusters with cross-region topic replication as a managed service.

---

## Cost Considerations

Multi-region deployment multiplies infrastructure costs by the number of active regions. For a system running full active-active across three regions, expect roughly 2.5–3x the single-region infrastructure cost (not exactly 3x because some components like the global load balancer and global PostgreSQL are shared). The major regional cost components are: the API server pool ($500–2,000/month per region depending on scale), the vector database ($1,000–5,000/month per region for high-memory instances), Redis Cluster ($300–600/month per region), and the regional model serving GPU instances ($500–1,500/month per region for a warm self-hosted fallback).

Cross-region data transfer is the hidden cost that surprises most teams. Vector index replication transfers hundreds of gigabytes when doing initial replication of a large index, costing $10–50 at $0.09/GB. Ongoing incremental replication adds $1–5/day at typical ingestion rates. Session data replication is small (kilobytes per session) and has negligible transfer cost. Audit and billing data replication to the global PostgreSQL layer is also small.

The cost premium for multi-region is justified by the SLA it enables. A 99.99% SLA (52 minutes of downtime per year) requires multi-region architecture; a 99.9% SLA (8.7 hours per year) can be achieved with single-region HA in most cases. For products with enterprise customers who pay for availability guarantees, the additional infrastructure cost directly enables the revenue from those contracts.

---

## Monitoring & Observability

Regional health dashboards are the top-level view: for each region, show the current request rate, error rate, p95 latency, and whether the region is in the global routing pool. When a region starts degrading — p95 latency rising, error rate increasing — operators can see it clearly and begin diagnosis before the region is fully unhealthy and triggers automatic failover.

Cross-region replication lag per data type is a metric that is easy to overlook in single-region systems but becomes critical in multi-region. Track vector index replication lag per region, session data replication lag, and global PostgreSQL replication lag. Alert when any lag exceeds its threshold. Replication lag is a leading indicator of data consistency issues — a document indexed in US-EAST that hasn't replicated to EU-WEST yet means EU users get worse search results than US users. This is invisible without explicit lag monitoring.

Data residency compliance monitoring provides evidence that the architecture's residency constraints are working. For each request, log the user's residency requirement and the serving region. Generate a daily compliance report showing that zero EU-restricted users were served from non-EU regions. Alert immediately on any compliance violation. In regulated industries, this audit trail is not optional — it may be required for certification.

Failover frequency and duration are the operational metrics for the DR readiness of the system. Track how many regional failovers occurred per month, how long each lasted, and how many users were affected. A system that fails over frequently (more than once per quarter) has a reliability problem that investment in regional redundancy is papering over — the real fix might be addressing the root cause of the failures. A system that has never failed over needs regular DR drills to validate that the failover machinery still works.
