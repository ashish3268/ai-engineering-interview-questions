# Design an AI System for High Availability and Fault Tolerance

## Overview

A high-availability AI system is one where a single component failure — a database node, an API server, an LLM provider endpoint, a Redis replica — does not cause user-visible downtime. Fault tolerance goes further: the system can withstand multiple concurrent failures and recover automatically without operator intervention. A request flows through a geographically distributed API gateway to any available API server instance, which reads session state from a Redis cluster with automatic leader election, calls an LLM provider through a circuit-breaker-wrapped client that fails over to a secondary provider in under a second, and logs the result to a PostgreSQL cluster with synchronous replication to a hot standby. Every layer has redundancy — minimum N+1 everywhere, N+2 for critical components — so the failure of any single instance is invisible to users. RTO (Recovery Time Objective) and RPO (Recovery Point Objective) targets drive the architecture: a 99.99% SLA (52 minutes of downtime per year) requires fundamentally different design choices than a 99.9% SLA (8.7 hours per year), and this document covers the approach needed to reach the higher end.

---

## Requirements

### Functional

The system must continue serving user requests correctly when any single component fails. It must detect failures automatically and reroute traffic without manual intervention. Components must recover to full health automatically after failures without requiring manual restart or data recovery procedures. The system must support rolling deployments — upgrading software without taking the service down. It must provide a health status API that allows load balancers and orchestration systems to determine whether an instance is ready for traffic, live and not stuck, and degraded versus fully functional. Chaos engineering experiments — intentional fault injection — must be runnable in production without causing customer-visible incidents.

### Non-Functional

A 99.9% SLA allows 8.7 hours of downtime per year; 99.99% allows 52 minutes. The architecture described here targets 99.99%. Mean Time To Recovery (MTTR) when a component fails should be under 30 seconds for stateless services and under 2 minutes for stateful ones. RPO (the maximum acceptable data loss) is zero for user session data and under 5 seconds for audit logs. RTO (the time to restore service after a failure) is under 60 seconds for any single-component failure. The system must remain functional during planned maintenance windows via rolling restarts and blue-green deployments — maintenance should never require a customer-visible maintenance window.

---

## High-Level Architecture

```
                         Global Load Balancer
                       (Anycast / Route 53 / Cloudflare)
                                │
                    ┌───────────┴───────────┐
                    │                       │
               Region A                Region B
            (primary traffic)        (secondary / DR)
                    │                       │
              API Gateway             API Gateway
              (Kong / Envoy)          (Kong / Envoy)
                    │                       │
           ┌────────┴────────┐    ┌─────────┴────────┐
           │                 │    │                   │
       API Server         API Server             API Server
       (FastAPI)          (FastAPI)              (FastAPI)
       Instance 1         Instance 2             Instance N
           │                 │                       │
           └─────────────────┴───────────────────────┘
                                │
                     ┌──────────┴──────────┐
                     │                     │
               Redis Cluster         PostgreSQL
               (3 nodes, auto-       (primary +
                failover)             hot standby)
                     │                     │
            ┌────────┴────────┐            │
            │                 │            │
        Vector DB          MongoDB     Vector DB
        (Qdrant             (replica    (Qdrant
         cluster)            set)        replica)
```

### Key Components

The **Global Load Balancer** is the entry point for all traffic. It uses anycast routing or GeoDNS to direct users to the nearest healthy region. Health checks probe each regional endpoint continuously; if a region becomes unhealthy, the load balancer stops routing traffic there within 60–90 seconds without any manual intervention. Cloudflare Traffic Manager and AWS Route 53 with health check routing both implement this capability.

The **API Gateway** in each region handles JWT validation, rate limiting, and request routing. Running two gateway instances per region in active-active mode ensures that a single gateway failure doesn't take the region offline. The gateway's configuration — route rules, rate limits, JWT signing keys — is stored in a shared configuration store that both instances read from, so they are always in sync.

The **API Server pool** is the stateless application tier. Because all state lives in Redis and PostgreSQL, any server instance can handle any request. The pool runs at minimum N+2 instances — two more than needed for normal load — so two simultaneous instance failures (crash, OOM, bad deployment) still leave the service fully functional. Kubernetes manages the pool with a HorizontalPodAutoscaler that scales based on CPU utilization and request queue depth.

The **Redis Cluster** is the session and cache storage layer. Redis Sentinel or Redis Cluster with automatic leader election handles primary failure: when the primary fails, a replica is elected as the new primary within 30 seconds, and the API servers reconnect to the new primary automatically. Redis is configured with AOF persistence so data is durable on disk with at most one second of exposure.

The **PostgreSQL HA pair** runs a primary with a synchronous hot standby via streaming replication. Patroni manages automatic failover: if the primary becomes unreachable, Patroni promotes the standby to primary within 30–60 seconds. The API servers use a virtual IP managed by Patroni that always points to the current primary, so no application-level change is needed when the primary changes.

---

## Data Flow

1. A user request arrives at the global load balancer and is routed to the nearest healthy region.
2. The API gateway validates the JWT, checks rate limits via Redis, and routes the request to an available API server instance.
3. The API server reads the session from Redis. If the Redis primary is unavailable, the connection pool automatically reconnects to the newly elected primary via Sentinel or the Cluster bus.
4. The API server calls the LLM provider through the circuit-breaker-wrapped client. If the primary provider's circuit is open, the request is routed to the secondary provider transparently.
5. The LLM response is returned, streamed to the client, and the session is updated in Redis.
6. Audit data is written to PostgreSQL asynchronously. If the PostgreSQL primary is unavailable, writes queue in memory for up to 5 seconds waiting for the failover promotion to complete, then flush to the new primary. No audit data is lost because the promotion window is within RPO.
7. If the entire region becomes unhealthy (verified by the health check service), the global load balancer drains traffic from that region and routes all requests to the secondary region. Active sessions reconnect to the secondary region, which can restore session context from the cross-region MongoDB replica.

---

## Workflow Orchestration

Orchestration for HA is primarily about coordinating state during and after failures, not about pipeline steps. The tools that matter here are the cluster management layers for each stateful component.

For the **Redis Cluster**, Redis Sentinel monitors the primary and replica nodes. When the primary becomes unreachable for more than the configured timeout (typically 5–10 seconds), Sentinel reaches quorum among Sentinel instances and elects a new primary. The API server connection pool uses a Sentinel-aware Redis client that automatically discovers the new primary address from Sentinel after failover. This is important: a naive Redis client hardcoded to a specific IP will fail until the client is restarted. Sentinel-aware clients (redis-py with Sentinel support) handle this automatically.

For **PostgreSQL**, Patroni is the standard HA orchestrator. It runs as a sidecar on each database node, stores cluster state in etcd or Consul (a distributed consensus store), and coordinates leader election. When the primary fails, Patroni elects the standby with the most up-to-date WAL position, promotes it, and updates the cluster configuration so the virtual IP points to the new primary. The API server's connection pool, configured to connect to the virtual IP, automatically handles the failover without code changes.

For **Kubernetes-managed services** (API servers, gateways), the orchestration is at the pod level. Kubernetes liveness probes restart pods that are stuck (not responding to `/healthz` within the probe timeout). Readiness probes remove pods from the load balancer rotation during startup, during graceful shutdown, and when the pod is temporarily unable to serve traffic (e.g., its downstream connection pool is exhausted). The combination of liveness and readiness probes means stuck or unhealthy pods are never sent user traffic.

---

## Database Design

The **Redis Cluster** for session and cache storage runs three primary nodes (minimum for Redis Cluster to maintain quorum) each with one replica, for six total nodes. Data is sharded across the three primaries using consistent hashing on the key space. Any primary failure causes its replica to be promoted automatically, and the cluster continues serving traffic with reduced write capacity until a replacement node is provisioned. Redis persistence is configured in RDB-plus-AOF mode: AOF provides the durable write log (every write is fsync'd within 1 second), while RDB provides fast restart from a snapshot. This combination achieves the RPO target of under 5 seconds data loss.

The **PostgreSQL HA pair** uses streaming replication in synchronous mode for the hot standby. In synchronous mode, a write is not acknowledged to the application until it has been written to both the primary's WAL and the standby's WAL. This guarantees zero data loss on primary failure — the standby always has an identical copy of the data up to the last committed transaction. The cost of synchronous replication is a small latency increase on writes: each write waits for the standby to acknowledge receipt before returning. For most AI workload patterns (read-heavy, writes for audit and session), this overhead is acceptable. In read-heavy scenarios, queries are distributed across a read replica pool, keeping the primary/standby pair free for write traffic.

The **MongoDB Replica Set** for conversation history and user profiles runs three nodes: one primary and two secondaries with at least one of the secondaries in a different availability zone. Write concern `majority` ensures writes are durable on at least two nodes before acknowledgment, so single-node failure cannot cause data loss. For cross-region deployments, a third replica in the secondary region serves reads locally and can be promoted to primary in a DR scenario.

The **Vector Database (Qdrant)** runs in distributed mode across three nodes with a replication factor of two. Every shard has two copies on different nodes. When a node fails, the cluster automatically serves queries from the remaining replicas. Adding a replacement node triggers automatic shard rebalancing. For vector search specifically, a temporary node failure means slightly slower queries (one replica instead of two for affected shards) rather than unavailability.

---

## Caching Strategy

The Redis cache layer is itself a resilient component in a cluster configuration. A cache miss due to Redis unavailability degrades performance (queries hit the database instead of cache) but does not cause functional failure. The API server is written to treat cache reads as advisory: a `None` result from a cache read triggers a fallback to the source of truth, never an error to the user. This means the cache's availability SLA can be lower than the application's SLA — cache failover degrades performance but not correctness.

Semantic cache entries (embedding-to-response mappings for similar query deduplication) are distributed across the Redis Cluster shards. Because semantic cache entries are ephemeral and reconstructable from source data, they do not need to be replicated synchronously. They can be slightly stale across replica promotion events without causing data integrity issues — a cache miss is just a slightly slower response, not an error.

For critical configuration data (rate limit thresholds, circuit breaker state), the application uses a cache-aside pattern with a short TTL (60 seconds). This means a Redis node failure causes at most 60 seconds of serving stale configuration before the cache is repopulated from PostgreSQL. During the transition period, the system operates with slightly stale config — acceptable for configuration data that changes infrequently.

---

## Session Management

Session management for HA requires that no session state lives on any single server instance. This is why session data lives entirely in Redis rather than in application memory. When an API server instance fails (crash, OOM, deployment restart), the user's next request goes to a different instance that reads the session from Redis and serves it as if nothing happened. The user experience is seamless except for the normal response latency on that single request.

The session record in Redis is written with `SET ... EX <ttl>` (atomic write with TTL). On graceful shutdown, the API server does not delete session records — it simply stops accepting new connections and lets in-flight requests complete. Kubernetes's `terminationGracePeriodSeconds` gives the pod 30 seconds to drain in-flight requests before it is forcefully killed. Requests that are in the middle of an LLM streaming response when the pod terminates will have their stream cut short; the client should handle this with a reconnect and retry against a different server instance.

For cross-region sessions — when a user's primary region becomes unavailable and they are routed to the secondary region — the session state may not be in the secondary region's Redis. The fallback is MongoDB, which holds the persistent conversation history. The secondary region rehydrates a new Redis session from MongoDB, loads the last N turns of conversation history, and the user can continue with at most a few turns of context loss (the window between the last MongoDB flush and the failure). Increasing the frequency of MongoDB flushes from every turn to every turn reduces this window at the cost of slightly more MongoDB write load.

---

## Flow Diagrams

### HA Request Flow with Failure Detection

```mermaid
flowchart TD
    A([User request]) --> B[Global Load Balancer\nRoute to nearest healthy region\nHealth check: every 10s]
    B --> C{Region healthy?}
    C -->|No - region failing| D[Route to secondary region\nUpdate DNS\nLog: regional_failover]
    C -->|Yes| E[API Gateway\nJWT validation\nRate limit check - Redis]

    E --> F{Gateway instance\nhealthy?}
    F -->|No - gateway down| G[Kubernetes: restart pod\nLB: remove from rotation\nRoute to other gateway instance]
    F -->|Yes| H[Load Balancer\nRoute to API server\nLeast-connections]

    H --> I[API Server Instance\nLiveness probe: /healthz\nReadiness probe: /readyz]
    I --> J{Instance healthy\nand ready?}
    J -->|No - not ready| K[Remove from LB rotation\nKubernetes: replace pod\nRoute to other instance]
    J -->|Yes| L[Read session from Redis\nSentinel-aware client]

    L --> M{Redis primary\navailable?}
    M -->|No - failover in progress| N[Wait for Sentinel election\n< 30 seconds\nRetry with backoff]
    N --> O{Redis recovered?}
    O -->|Yes| L
    O -->|No - timeout| P[Read session from MongoDB\nRehydrate Redis session\nlog: redis_failover_fallback]
    M -->|Yes| Q[Call LLM provider\nCircuit breaker wrapped]

    P --> Q

    Q --> R{Primary provider\ncircuit state?}
    R -->|Open| S[Route to secondary provider]
    R -->|Closed| T[Call primary provider\nTimeout: 15s]

    T --> U{Call succeeded?}
    U -->|Yes| V[Stream response\nWrite session to Redis\nAsync: write to PostgreSQL]
    U -->|Timeout or 5xx| W[Record failure in circuit\nRoute to secondary provider]

    S --> X[Call secondary provider]
    W --> X
    X --> Y{Secondary succeeded?}
    Y -->|Yes| Z[Stream response with\nprovider: secondary metadata]
    Y -->|No| AA[Degraded mode cascade\ncache / self-hosted / static]

    V --> AB([Response delivered to user])
    Z --> AB
    AA --> AB
```

---

### Kubernetes Pod Lifecycle and Health Checks

```mermaid
flowchart TD
    A([Pod starts]) --> B[Startup probe\nGET /healthz\nevery 5s, 30s timeout]
    B --> C{Startup probe\npassing?}
    C -->|No - still initializing| B
    C -->|Yes - pod ready| D[Added to load balancer rotation\nReadiness probe begins\nevery 10s]

    D --> E{Liveness probe\nGET /healthz passing?}
    E -->|Yes - healthy| F[Serve traffic normally\nContinue liveness checks]
    F --> E
    E -->|No - stuck or crashed| G[Kubernetes: restart pod\nLB: remove from rotation\nAlert: pod_restart]

    G --> B

    D --> H{Readiness probe\nGET /readyz passing?}
    H -->|Yes - ready| I[Accept new traffic]
    H -->|No - overloaded or\ndownstream failing| J[LB: remove from rotation\nWait for recovery\nLog: readiness_failure]

    J --> K{Downstream recovered?}
    K -->|Yes| L[Readiness probe passes\nLB: add back to rotation]
    K -->|No after 5 min| M[Alert: prolonged_readiness_failure\nInvestigate downstream]

    L --> I
    I --> H

    D --> N([Graceful shutdown signal\nSIGTERM])
    N --> O[Stop accepting new connections\nLB: remove from rotation]
    O --> P[Drain in-flight requests\n30s grace period]
    P --> Q{All requests drained?}
    Q -->|Yes| R([Pod terminates cleanly])
    Q -->|No after 30s| S([SIGKILL - force terminate\nLog: graceful_shutdown_timeout])
```

---

### PostgreSQL Failover Flow

```mermaid
flowchart TD
    A([PostgreSQL primary fails]) --> B[Patroni detects primary\nunavailable\nTimeout: 10 seconds]
    B --> C[Patroni reads replica WAL\nposition from etcd]
    C --> D[Elect standby with\nmost recent WAL position]
    D --> E[Promote standby to primary\nPatroni: pg_promote]
    E --> F[Update virtual IP\nPatroni: VIP switches\nto new primary]
    F --> G[API servers reconnect\nconnection pool detects\nVIP update]
    G --> H{Reconnection\nsucceeded?}
    H -->|Yes - within 30-60s| I[Normal operation resumes\nLog: postgresql_failover_completed]
    H -->|No - timeout| J[Alert: postgresql_failover_failed\nManual intervention required]

    I --> K[Provision replacement\nstandby node\nStream WAL from new primary]
    K --> L[Replacement standby catches up\nReplication lag < 1MB]
    L --> M([Full redundancy restored\nLog: standby_recovered])
```

---

## API Design

### 1. Health Check Endpoints

Every service exposes three standardized health check endpoints. These are not user-facing but are called by load balancers, orchestration systems, and monitoring tools.

```
GET /healthz              -- liveness: is the process alive and not stuck?
Returns: 200 { status: "ok", uptime_seconds: 1234 }
         503 { status: "unhealthy", reason: "deadlock_detected" }

GET /readyz               -- readiness: can this instance accept traffic?
Returns: 200 {
  status: "ready",
  checks: {
    redis: "ok",
    postgres: "ok",
    llm_provider: "degraded",   -- serving from fallback
    queue_depth: 12
  }
}
503 { status: "not_ready", failing_checks: ["redis"] }

GET /health/detailed      -- operator-facing: full component health
Returns: {
  instance_id, region, version, uptime_seconds,
  circuit_breakers: {
    openai: { state: "closed", error_rate_10s: 0.01 },
    anthropic: { state: "closed", error_rate_10s: 0.00 }
  },
  connection_pools: {
    redis: { active: 12, idle: 38, max: 50 },
    postgres: { active: 8, idle: 42, max: 50 }
  }
}
```

The separation between `/healthz` and `/readyz` is critical. Liveness failure causes the pod to be restarted — use this only for truly stuck processes (deadlock, OOM, corrupt state). Readiness failure removes the pod from load balancer rotation without restarting it — use this for temporary conditions like a downstream dependency being unavailable, which the pod can recover from without restart.

### 2. External Inference API

```
POST /api/v1/completions
Headers: Idempotency-Key: <uuid>
Body:    { messages: [...], model: "gpt-4o", stream: true }
Returns: SSE stream
  event: done  data: {
    id, model_used, provider,
    availability_mode: "normal" | "degraded",
    usage: { prompt_tokens, completion_tokens }
  }
```

### 3. Internal Cluster Management API

```
POST /internal/v1/maintenance/drain      -- gracefully remove from rotation
POST /internal/v1/maintenance/undrain    -- re-add to rotation after maintenance
GET  /internal/v1/circuit-breakers       -- current state for all providers
POST /internal/v1/circuit-breakers/{provider}/reset   -- manual circuit reset
GET  /internal/v1/replication-lag        -- PostgreSQL + Redis replication lag metrics
```

---

## API Gateway & Load Balancing

The API gateway contributes to HA by running at minimum two instances per region, active-active, behind the load balancer. Both instances share state (rate limit counters, JWT validation keys) through Redis, so a request that starts on gateway instance 1 can continue on gateway instance 2 without any session mismatch. Gateway instance failure is silent to users because the load balancer removes the failed instance from rotation within 10–20 seconds via health check.

Load balancing at the API server tier uses least-connections with connection draining. When a server instance is removed from rotation — due to failure, readiness check failure, or deliberate drain for deployment — existing connections to it are allowed to complete before the instance is taken offline. New connections are directed elsewhere. This ensures that users mid-stream do not have their responses cut short by a deployment event.

For the 99.99% SLA target, the load balancer itself cannot be a single point of failure. Cloud-managed load balancers (AWS ALB, GCP Load Balancer, Cloudflare) are highly available by design with no single point of failure. For self-hosted deployments with HAProxy or Nginx, the load balancer should run in active-passive with Keepalived (VRRP) managing the virtual IP, so a load balancer failure causes a failover in under 5 seconds.

TLS termination at the gateway is configured with TLS 1.3 and session resumption. The session ticket keys are rotated every 24 hours and shared across all gateway instances via a shared secret in a secure configuration store. This means a user's TLS session ticket issued by gateway instance 1 can be resumed by gateway instance 2 after a failover — the TLS session doesn't need to be re-established from scratch. For internal service-to-service calls, mTLS is enforced at the Istio service mesh level with automatically rotated short-lived certificates, providing encryption in transit without manual certificate management.

Circuit breakers wrap every downstream call from the API server layer — Redis, PostgreSQL, vector database, LLM providers — with provider-specific thresholds and fallback behaviors. The service mesh (Istio) can apply circuit breaking at the infrastructure level for service-to-service calls without application code changes, which is particularly useful for the calls to internal services (classifier, retrieval, re-ranker) that may be separately scaled.

---

## Key Design Decisions & Trade-offs

**Synchronous vs asynchronous replication for PostgreSQL.** Synchronous replication guarantees zero data loss at the cost of higher write latency (each write waits for the standby to acknowledge). Asynchronous replication has lower write latency but risks losing committed transactions if the primary fails before the standby catches up. For audit logs and billing records — where data loss is a compliance issue — synchronous replication is the right choice despite the latency cost. For less critical write paths (analytics events, cache warm data), asynchronous replication is acceptable.

**Bulkhead pattern for resource isolation.** The system uses separate connection pools for different downstream dependencies — one pool for Redis, one for PostgreSQL, one for the vector database. This is the bulkhead pattern. Without it, if the vector database becomes slow and connections pile up, those connections can exhaust the shared pool and prevent Redis and PostgreSQL reads from completing, causing a cascade failure across all functionality. With separate pools, a slow vector database only affects the retrieval path; session management and authentication continue normally.

**N+2 redundancy vs N+1.** Running N+1 instances (one more than needed) means any single failure is tolerated but two simultaneous failures degrade service. Running N+2 tolerates two simultaneous failures — one planned (rolling deployment) and one unplanned (random crash). For the 99.99% SLA target where even brief degradation counts against the budget, N+2 is the right choice for the API server tier. For less critical internal services, N+1 is sufficient.

**RTO vs RPO trade-offs by data type.** Different data types have different loss tolerance. Session data (conversation history): RPO of 30 seconds, RTO of 30 seconds — synchronous Redis write plus async MongoDB flush. Audit logs (billing, compliance): RPO of 0 (synchronous PostgreSQL write), RTO of 60 seconds (PostgreSQL failover time). Semantic cache: RPO is irrelevant (cache is reconstructable), RTO is immediate (cache miss just means slower response). Designing each layer's durability to match its actual data loss tolerance avoids over-engineering durable storage for ephemeral data while ensuring critical data is always protected.

**Chaos engineering as a forcing function.** Without regular fault injection, HA claims are theoretical. Chaos engineering — intentionally killing pods, draining nodes, introducing network partitions — validates that the recovery mechanisms actually work as designed. Running chaos experiments in production (with appropriate safeguards) is the only way to be confident in failover behavior under real conditions. The Chaos Monkey approach (random pod killing) validates pod-level resilience; GameDay exercises (coordinated scenario tests) validate region-level failover. Both should be on a regular schedule, not just run once at launch.

**Graceful shutdown vs hard termination.** Kubernetes SIGTERM gives pods 30 seconds (configurable via `terminationGracePeriodSeconds`) to drain before SIGKILL. For stateless API servers, this is usually sufficient to drain in-flight requests. For processes that hold long-running operations (ingestion jobs, model fine-tuning), 30 seconds may not be enough. These processes should implement checkpoint-and-resume: periodically save their progress state to PostgreSQL, so a SIGKILL mid-process loses at most one checkpoint interval of work rather than all progress.

---

## Failure Modes & Mitigations

**Thundering herd after recovery.** When a component recovers from failure (Redis primary elected, PostgreSQL failover completes), all waiting clients attempt to reconnect simultaneously. This burst of reconnection attempts can itself cause the recovering component to fail again. Mitigation: connection pool clients should reconnect with exponential backoff and jitter, spreading reconnection attempts over a 5–10 second window rather than all at once.

**Split-brain in distributed state.** A network partition can cause two nodes to both believe they are the primary for a replicated component (Redis Sentinel, Patroni). Both then accept writes, creating a split-brain state where each has a different view of the data. Resolution: Patroni uses distributed consensus (etcd/Consul) requiring a quorum to elect a primary, so split-brain is prevented by design. Redis Sentinel requires quorum (majority of Sentinel instances) to trigger failover, preventing a minority partition from electing a new primary while the old one is still serving.

**Liveness probe too aggressive.** A liveness probe with a tight timeout (e.g., 1 second) will kill pods that are merely slow — a pod waiting for a slow database response might not respond to the liveness probe in time, causing an unnecessary restart. Unnecessary restarts add load to the rest of the pool and can cause a cascade where the increased load on remaining pods causes them to also fail liveness checks. Mitigation: liveness probes should have generous timeouts (5–10 seconds) and require multiple consecutive failures before triggering restart. The probe should check only whether the process is alive, not whether it is fast.

**Long-tail latency causing connection pool exhaustion.** When LLM provider latency increases, API server instances hold connections open for longer while waiting for completions. This drains the concurrency capacity of each instance, causing new requests to queue. As the queue grows, liveness or readiness checks may start failing, causing Kubernetes to kill and restart pods — which doesn't solve the underlying problem and adds load. Mitigation: per-request timeouts on all downstream calls, concurrency limits per API server instance that cause requests to be rejected with 429 before queuing indefinitely, and autoscaling that adds instances when queue depth grows.

**Data loss during PostgreSQL failover window.** Even with synchronous replication, there is a window between primary failure detection and standby promotion (10–60 seconds) during which writes may queue in the application layer. If the application layer drops these writes, they are lost. Mitigation: a write-ahead buffer in the application layer queues writes during the failover window and flushes them once the new primary is reachable. This buffer is bounded in size and time — writes older than 60 seconds are dropped and flagged as potentially missing in the audit trail.

---

## Scaling Considerations

The API server pool scales horizontally with Kubernetes HorizontalPodAutoscaler. The key metric for scaling trigger is not CPU (LLM calls are I/O-bound, not CPU-bound) but pending request queue depth and p95 response latency. When p95 latency exceeds 3 seconds, it's a signal that instances are overwhelmed and more capacity is needed. Scaling down should be conservative — prefer keeping a few extra instances warm over frequent scale-down/scale-up cycles that leave the system briefly underprovisioned.

Redis Cluster scales by adding shards. Each shard handles a portion of the key space, so adding a shard doubles write capacity for that portion. The cluster rebalances keys automatically when a shard is added. For the 99.99% SLA target, pre-scaling before anticipated traffic events (major product launches, marketing campaigns) is preferable to reactive scaling — Redis resharding takes time and should not happen under load.

The vector database scales by adding nodes with replication. For 99.99% HA, every shard should have at least two replicas in different availability zones. During query time, queries are fanned out to the replica set for each shard, and the result with the lowest latency wins. This provides both HA and lower query latency under high load.

---

## Tech Stack

Python with FastAPI is the API server runtime — async handling is critical because each request blocks on I/O (Redis, PostgreSQL, LLM) and the server needs to handle hundreds of concurrent requests without thread-per-request overhead. Kubernetes manages the pod lifecycle, health checks, and rolling deployments. Patroni manages PostgreSQL HA. Redis Sentinel or Redis Cluster manages Redis HA. Istio provides the service mesh for mTLS, circuit breaking, and distributed tracing at the infrastructure level without application code changes.

For chaos engineering, Chaos Monkey (Netflix's tool, now open-source) handles random pod termination. Gremlin provides a managed chaos engineering platform with more sophisticated fault types (network latency injection, CPU pressure, disk fill). LitmusChaos is the Kubernetes-native open-source option for teams that want to define chaos experiments as Kubernetes custom resources.

For distributed tracing — essential for root-cause analysis after failures — OpenTelemetry provides vendor-neutral instrumentation, with traces exported to Jaeger (self-hosted) or Datadog APM (managed). Every trace should carry the request ID, user ID, which providers were called, which fallbacks were activated, and the timing of each component, so postmortems can reconstruct the exact execution path of a failed request.

---

## Cost Considerations

HA redundancy has a direct cost: N+2 API server instances instead of N, a three-node Redis Cluster instead of a single Redis instance, a PostgreSQL standby that is running but not serving user traffic, and a self-hosted fallback model on a warm GPU instance. The total cost premium for full 99.99% HA compared to a minimal single-instance deployment is typically 2–3x the base compute cost. The question is always whether the SLA requirement justifies the cost. For a system where downtime directly costs revenue (customer-facing SaaS), the math usually works out in favor of HA. For internal tools, 99.9% with manual recovery is often acceptable and significantly cheaper.

Cross-region redundancy for DR adds another layer of cost — a full second-region deployment running at reduced capacity (enough to handle 100% of traffic on failover) adds roughly 50–100% to the compute bill, plus cross-region data transfer costs for replication traffic. Reserved instance pricing for the baseline capacity and spot/preemptible instances for burst capacity reduces the total cost by 40–60% compared to on-demand pricing for all instances.

---

## Monitoring & Observability

The four golden signals — latency, traffic, errors, and saturation — are the foundation of HA monitoring. For each component, track: request latency (p50, p95, p99), request rate (requests per second), error rate (4xx, 5xx), and saturation (connection pool utilization, CPU, memory). Alert on p99 latency exceeding thresholds and on error rates exceeding baseline, not just on absolute failures. A p99 latency of 30 seconds with zero errors is a precursor to failures, not a healthy state.

Component-specific health metrics complement the golden signals. For Redis: replication lag, memory usage percentage, eviction rate (if evictions are happening, the memory is too small). For PostgreSQL: replication lag (WAL sender to receiver), transaction ID wrap risk, vacuum progress. For the LLM providers: circuit breaker state, provider-reported rate limit headers, streaming completion latency (time from first token to last token).

Distributed tracing is the tool for post-incident analysis. Every request generates a trace that captures the full execution path: which gateway handled it, which API server, which downstream calls were made, which circuit breakers were checked, whether a fallback was activated, and the timing of each step. When a user reports that a request failed 20 minutes ago, the trace for their request ID should tell the complete story of what happened and where the failure occurred, without needing to correlate logs from multiple services.

SLA burn rate alerting is more actionable than simple uptime alerting. Rather than alerting only when SLA is breached, track the burn rate — how fast is the error budget being consumed? If you have a 99.99% monthly SLA (52 minutes of downtime) and you've consumed 26 minutes in the first week of the month, your burn rate is 4x sustainable. Alert at 2x and 10x burn rates so you can intervene before the budget is exhausted, not after.
