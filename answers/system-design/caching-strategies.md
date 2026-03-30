# How Do You Implement Caching Strategies for LLM Applications?

## Overview

Caching in LLM applications is qualitatively different from caching in traditional web applications because the inputs are natural language rather than structured database queries. You can't key a cache on an exact string match and expect meaningful hit rates — users phrase the same question hundreds of different ways. A caching system for LLMs needs semantic awareness to recognize that "what's the refund policy?" and "how do I get my money back?" are the same query and should hit the same cache entry. At the same time, some LLM queries are genuinely unique and shouldn't be cached at all. A well-designed LLM caching architecture layers five distinct strategies — semantic query cache, exact prompt cache, KV prefix cache, embedding cache, and result cache — each targeting a different part of the request pipeline and a different cost driver. The overall goal is to eliminate redundant inference, reduce latency, and lower cost without degrading response quality or serving stale answers.

---

## Requirements

### Functional

The system implements semantic caching (using embedding similarity to match queries that are semantically equivalent but not textually identical), exact prompt caching (for byte-for-byte identical queries), KV prefix caching at the model serving layer (for prompts that share a common prefix), embedding caching (to avoid re-embedding identical strings), and downstream result caching for expensive multi-step pipelines. It supports per-query-type TTL configuration so that time-sensitive queries expire quickly while stable factual answers cache for longer. It provides cache invalidation when the underlying knowledge base changes. It tracks cache hit rates, cost savings, and quality signals on cached responses. It supports cache bypass for queries that should never be cached and explicit cache warming for predictable high-traffic queries.

### Non-Functional

Cache lookups must complete within 50ms to not noticeably affect end-to-end latency — the cache should make things faster, not slower. The semantic cache lookup involves an embedding model call (20–50ms) and a vector database search (10–20ms), so these together should stay under 80ms. Cache consistency must be enforced when knowledge updates occur — a stale cached answer that confidently asserts wrong information is worse than no cache. The caching system must be cost-neutral or cost-positive: if the overhead of running the semantic cache exceeds the savings from cache hits, the cache is counterproductive. Target a 30%+ semantic cache hit rate in production to justify the infrastructure overhead.

---

## High-Level Architecture

The caching system is structured as a layered pipeline where each cache layer is checked in order from cheapest to most expensive. A hit at any layer short-circuits the remaining layers.

```
  Incoming Request
        │
        ▼
   Exact Match Cache
   (Redis key-value)
   Hit: return immediately
        │ Miss
        ▼
   Embedding Cache Check
   (has this string been
   embedded before?)
        │
        ▼
   Embed Query
   (if not cached)
        │
        ▼
   Semantic Cache Lookup
   (vector similarity search)
   Hit: return + log similarity
        │ Miss
        ▼
   Retrieval + Context Assembly
   (RAG pipeline)
        │
        ▼
   KV Prefix Cache Check
   (model serving layer)
   Hit: skip prefill computation
        │ Miss or partial hit
        ▼
   LLM Inference
   (full or accelerated
   via KV cache hit)
        │
        ▼
   Response
        │
        ▼
   Async: write to
   semantic cache +
   exact cache +
   log cost savings
```

---

## Key Components

**Exact Prompt Cache** is the simplest and fastest cache layer. It stores responses keyed on a hash (SHA-256) of the exact normalized prompt string. Before any embedding happens, the system normalizes the query (lowercase, whitespace collapsed, punctuation normalized), hashes it, and checks Redis. If the hash exists, the cached response is returned in under 5ms — no embedding, no vector search, no LLM call. Hit rates for exact caching are low in general (real user queries have high diversity) but can be significant for programmatic or API-driven use cases where the same exact query is issued repeatedly: scheduled reports, automated monitoring queries, integration tests, chatbot FAQ flows. The overhead is negligible (a Redis GET), so it's worth checking first regardless of expected hit rate.

**Semantic Cache** is the high-value core of the system. It stores (query_embedding, response) pairs in a vector database and retrieves cached responses when a new query's embedding is close enough to a cached query's embedding. "Close enough" is defined by a cosine similarity threshold — the single most important tunable parameter in the entire caching system. A threshold of 0.92–0.94 works well for most factual Q&A use cases: it catches paraphrases, synonym substitutions, and minor phrasing variations while rejecting queries that are topically related but actually asking different questions. The right threshold is empirical and should be evaluated against your specific query distribution and content type. For a system where incorrect cached answers are costly (medical advice, legal information), raise the threshold toward 0.96–0.97. For a system where approximate answers are fine and speed matters (FAQ bots, customer support), a lower threshold (0.90–0.92) increases hit rates.

**KV Cache (Prompt Prefix Caching)** operates at the model serving layer and is transparent to the application. When a language model processes a prompt, it computes key-value attention states for every token. Prefix caching stores these KV states for prompt prefixes that appear frequently, so subsequent requests that share the same prefix reuse the cached computation rather than recomputing it. This is particularly powerful for RAG applications where the same document chunks appear in many prompts: once a set of retrieved context documents has been prefilled, subsequent queries using the same documents skip the prefill computation entirely. vLLM implements this as "automatic prefix caching" — the application doesn't need to do anything beyond structuring prompts so that shared content appears at the beginning. The key discipline for the application layer is: system prompts first (always identical for the same application), retrieved documents second (in a stable order, not shuffled), conversation history third, user query last. This maximizes the length of the shared prefix across requests.

**Embedding Cache** is a micro-optimization but adds up at scale. The embedding model call takes 20–50ms and costs a small amount per token. When the same string is embedded multiple times (which happens frequently for popular queries, system prompt components, and retrieved document chunks), caching the result eliminates redundant API calls. The cache key is the exact string; the value is the embedding vector. Since the same string always produces the same embedding from the same model version, the TTL can be very long — effectively indefinite, refreshed only when the embedding model version changes. An LRU in-memory cache on the application server handles per-instance deduplication; a shared Redis cache handles cross-instance deduplication for strings that are popular across all users.

**Result Cache** applies to expensive multi-step pipeline outputs rather than individual LLM calls. When a pipeline involves multiple LLM calls, retrievals, tool uses, and post-processing steps, caching the final result is often more valuable than caching any individual step. The cache key includes the input query hash, the pipeline configuration hash (so configuration changes invalidate correctly), and the relevant document version hash (so knowledge base updates invalidate stale results). TTL is set based on how frequently the underlying data changes. For a report generation pipeline, the result cache might have a 24-hour TTL if the underlying data updates daily.

**CDN Cache** is the outermost layer for static or semi-static assets. Pre-computed FAQ responses, documentation summaries, and publicly-accessible content can be cached at the CDN edge, reducing origin hits entirely. This is qualitatively different from the LLM-specific caches above, but it's part of the complete caching strategy — preventing unnecessary requests from ever reaching the application tier.

---

## Data Flow

1. A user sends a query. The system immediately normalizes it (lowercase, collapse whitespace) and computes a SHA-256 hash. A Redis GET on that hash checks the exact prompt cache in under 1ms.
2. If the exact cache misses, the system checks the embedding cache for the normalized query string in Redis. If the embedding is cached, it's retrieved (sub-millisecond). If not, the embedding model is called (20–50ms), and the result is written to the embedding cache before continuing.
3. The query embedding is used to search the semantic cache vector database. The search returns the top-5 most similar cached queries with their similarity scores. If the top result exceeds the similarity threshold, the cached response is returned immediately. The hit is logged with the similarity score for quality monitoring.
4. If the semantic cache misses, the full pipeline runs: retrieval, re-ranking, prompt construction, and LLM call. The KV prefix cache at the model serving layer is checked automatically — if the assembled prompt shares a long prefix with recent requests, the prefill computation is skipped or accelerated.
5. After the LLM response is generated and streamed to the user, the system asynchronously writes the query embedding and response to the semantic cache (if the response quality score is above a minimum threshold), and writes the exact-hash to the exact prompt cache.
6. Cost savings from each cache hit are recorded: the estimated cost of the avoided LLM call is calculated based on the model's per-token pricing and the estimated token count, and accumulated in a per-tenant cost savings counter in Redis.

---

## Workflow Orchestration

The cache lookup pipeline is entirely synchronous and on the critical path, so it must be fast and parallel. The exact cache check and the embedding cache check can run simultaneously (both are Redis lookups). Once the embedding is available (either from cache or freshly computed), the semantic cache lookup runs. This means the minimum critical path for a semantic cache lookup is: max(Redis exact hash check, Redis embedding check OR embedding model call) + vector DB ANN search. In practice, the embedding model call is the bottleneck — 20–50ms — which is why the embedding cache matters.

Cache writes are asynchronous and never block the response. After the LLM response is streamed to the user, the write operations run in a background task: (1) write the response to the exact prompt cache in Redis, (2) write the (query_embedding, response) pair to the semantic cache vector database. The semantic cache write is the slower of the two (a vector database upsert) but since it's async, it doesn't affect the user's perceived latency. The embedding was already computed during the lookup, so no additional model call is needed for the write.

Cache invalidation is the most operationally complex part of the workflow. When the knowledge base changes, the semantic cache entries whose responses were derived from the changed documents need to be invalidated. The simplest approach is TTL-based expiry — entries expire after a configurable window, and you tune the TTL to roughly match your update frequency. The more sophisticated approach is tag-based invalidation: each cache entry is tagged with the IDs of the documents whose content contributed to the response, and when a document is updated, all cache entries with that document tag are explicitly invalidated. Tag-based invalidation requires storing the document tags alongside each cache entry and running an invalidation query on document update, but it prevents serving stale cached responses within the TTL window.

---

## Database Design

The caching system's storage requirements are distinct from the application data stores and deserve careful design choices that optimize for the specific access patterns of each cache type.

**Redis** is the primary cache store for exact prompt hashes, embedding vectors, and session-scoped caches. Redis is the right choice because all of these are key-value access patterns that need sub-millisecond reads, support TTL-based expiry natively, and benefit from atomic operations (incrementing hit counters, checking-and-setting cache entries). The data structures used within Redis vary by cache type: a Redis hash for exact prompt cache (hash(query) → response string), Redis strings for embedding cache (hash(query_text + model_version) → serialized float array), and sorted sets for priority-ordered cache eviction when memory is limited. Redis Cluster handles horizontal scaling when the cache grows beyond a single instance's memory — consistent hashing ensures a given key always routes to the same shard, keeping lookup complexity O(1).

**Vector Database — Qdrant or pgvector** stores the semantic cache's query embeddings for ANN search. This is fundamentally different from Redis because the lookup is similarity-based (find vectors close to this query vector) rather than key-based (find the value for this exact key). Purpose-built vector databases handle this query pattern efficiently using HNSW indexing — ANN search over millions of cached query embeddings completes in 10–20ms. The semantic cache collection's metadata schema includes: response text (the cached response), model used (so responses from different models are not mixed), timestamp (for staleness assessment and TTL management), document tag IDs (for tag-based invalidation), quality score (so low-quality responses are not served from cache), and hit count (for popularity analysis). pgvector on PostgreSQL is a viable alternative if the semantic cache is small (under 5 million entries) and you want to keep the stack consolidated.

**Relational Database — PostgreSQL** stores the cache effectiveness metrics and cost savings records. Every cache hit or miss generates a record: cache type (exact, semantic, KV), similarity score (for semantic hits), model that would have been called (for cost savings calculation), estimated cost saved, timestamp, and SLA tier. Partitioned by day, this table is the source for cache performance dashboards and for driving TTL tuning decisions. PostgreSQL also stores the cache configuration: per-query-type TTLs, similarity thresholds per application, and invalidation tag definitions. These are read on startup and refreshed periodically — they don't need to be read on every request (the application caches them in-memory with a short refresh interval).

**Object Storage — S3** stores the cache invalidation log (which documents were updated and triggered which cache entries to be invalidated) for audit and debugging purposes, and snapshots of the semantic cache vector database state for point-in-time restoration if the cache needs to be rebuilt after infrastructure issues.

---

## Caching Strategy

The five cache layers each address a different use case and cost driver, and they are complementary rather than competing.

**Semantic query cache** is where the most value comes from in most production LLM applications. The core insight is that real users phrase the same questions differently, and the LLM generates essentially the same answer for all of these phrasings. The FAQ scenario is the canonical example: "what's the return policy?" and "how do I return something I bought?" and "can I get a refund?" are all semantically equivalent for a retail chatbot, and they all warrant the same cached response. The semantic cache catches all of these with a single entry. TTL design for the semantic cache should reflect how frequently the answers to these questions change — a knowledge base that updates weekly should use 48-hour TTLs; one that updates monthly can use 7-day TTLs. The cache should also be partitioned by knowledge base version so that an update doesn't require flushing the entire cache — only the entries tagged with the changed documents.

**Exact prompt cache** is a complementary layer optimized for programmatic use cases. When an external system generates queries programmatically (automated monitoring, scheduled reports, integration pipelines), it often generates exact duplicate strings. The exact cache catches these before the embedding model is even called. For interactive user queries, exact cache hit rates are typically under 1% — users don't type the same thing twice — but for API-driven use cases they can be 30–60%. Both cases are worth handling: the exact cache is a near-zero-cost lookup that precedes everything else.

**KV prefix cache** is a model-serving-layer optimization that requires no application changes beyond prompt structure discipline. The most important rule is that the prompt prefix should be as long and as stable as possible. For a RAG application where the same 20 document chunks appear in most prompts, placing those chunks at a fixed position in the prompt (always in the same order) means the KV states for those 20 chunks are computed once and reused across all requests that include them. The first request to use a given set of retrieved documents incurs the full prefill cost; every subsequent request with the same documents has dramatically reduced prefill time. The application-layer technique that maximizes KV cache hit rate is **prompt prefix standardization**: system prompts never change across requests of the same type, document contexts appear in a deterministic order, and only the user query (which is unique per request) appears at the very end.

**Embedding cache** is a cost and latency optimization rather than a cache strategy in the traditional sense. Embedding the same string twice is pure waste — the result is deterministic. The embedding cache should be implemented as an in-memory LRU cache on each application server instance (fast, no network call) with a Redis backup for strings that are popular across all instances (system prompts, common queries). The LRU size should be tuned to the working set of frequently embedded strings — typically a few thousand entries per application type covers 90%+ of repeated embedding calls.

**Result cache** applies to multi-step pipeline outputs that are expensive to compute and stable for a period. For a document summarization pipeline, the summary of a given document doesn't change unless the document changes — a cache keyed on the document hash and pipeline configuration with a TTL equal to the document update frequency gives high hit rates with correct invalidation. For a complex analysis pipeline that calls the LLM multiple times, caches multiple retrieval results, and applies post-processing, the result cache eliminates 100% of the pipeline cost on a hit rather than just the final LLM call.

---

## Cache Invalidation for Stale Knowledge

Cache invalidation is famously hard in general, and it's particularly subtle for LLM applications because a cached response is semantically derived from knowledge, not just data — updating the underlying documents doesn't automatically tell you which cached responses are now wrong.

The simplest invalidation strategy is **time-based (TTL)**. Set the semantic cache TTL to be shorter than your knowledge base update cycle. If your knowledge base updates daily, use a 12–24 hour TTL. This is easy to implement and reason about, but it has two failure modes: stale answers are served up to the TTL window after a knowledge update, and non-stale entries are evicted unnecessarily when most knowledge hasn't changed. For many applications this trade-off is acceptable — a slightly stale FAQ answer for 12 hours is not catastrophic.

The more sophisticated strategy is **tag-based invalidation**. When the LLM response is generated, the cache write includes the IDs of all document chunks that were included in the prompt context (the same chunks that appear in the citations). Each cache entry is tagged with these document IDs. When a document is updated in the knowledge base, an invalidation job queries the cache for all entries tagged with that document ID and deletes them. This requires storing the tags alongside each cache entry and running the invalidation query on document update, but it correctly invalidates only the entries that are actually affected by the change — not the entire cache. The result is that a document update invalidates a small, targeted subset of the cache rather than forcing a full TTL expiry on everything.

**Versioned caching** is a middle path. Rather than invalidating entries, you add a knowledge base version number (or content hash) to the cache key. When the knowledge base updates, the version increments, and all new cache lookups use the new version — old entries are effectively orphaned and expire naturally via TTL. This avoids the complexity of active invalidation while ensuring that post-update queries always get fresh responses. The trade-off is that cache entries from before the update are never actively removed (they sit in memory until they TTL out), which can increase memory usage during transitions.

The practical recommendation for most production systems is to combine TTL with selective tag-based invalidation: TTL handles the bulk of cache freshness maintenance automatically, and tag-based invalidation handles high-priority updates (important policy changes, product launches, bug fixes in documented behavior) where you can't wait for the TTL to expire.

---

## Session Management

Session context is a form of state that interacts with the caching system in important ways. A user in the middle of a multi-turn conversation has established context that should be reflected in responses — and this context means that the "same" query from two different users (or the same user in different conversations) might warrant different responses. This is the core tension between session context and caching: sessions introduce personalization that makes exact response reuse less appropriate.

The practical resolution is to keep session state out of the semantic cache key. The semantic cache operates at the query intent level — if two queries are semantically equivalent, they share the same factual answer regardless of who is asking and what context they're in. The session context is injected at the prompt construction stage (adding conversation history to the prompt), but the cache lookup happens before prompt construction, on the raw query text alone. This means cached responses don't include session-specific context, which is appropriate for most factual Q&A use cases where the correct answer is not user-specific.

For applications where the response genuinely varies by user context (personalized recommendations, user-specific data lookups, queries that reference "my" information), the cache key must include a user-context hash alongside the query embedding. The hit rate drops significantly when the cache key is user-specific, but the alternative (serving one user's personalized response to another user) is worse. The design principle is: only include context in the cache key when the response genuinely differs based on that context, and keep the cache key as narrow as possible to maximize hit rates.

Session state itself (conversation history, user preferences, active context) lives in Redis with a sliding TTL, completely separate from the cache stores. Loading session state on every request is a read operation; writing it after every turn is a write operation. These are always cache misses for the semantic cache (session state is not a query), but they are fast Redis operations that don't affect the LLM query pipeline.

---

## Flow Diagrams

### Cache Lookup Pipeline

```mermaid
flowchart TD
    A([Incoming query]) --> B[Normalize query\nlowercase + whitespace collapse]
    B --> C[SHA-256 hash\nof normalized query]
    C --> D{Exact cache hit?\nRedis GET hash}
    D -->|Hit| E([Return cached response\nlog: exact_cache_hit\ncost_saved = full_inference_cost])
    D -->|Miss| F[Check embedding cache\nRedis GET hash of query text + model_version]

    F --> G{Embedding cached?}
    G -->|Hit| H[Load cached embedding\n< 1ms]
    G -->|Miss| I[Call embedding model\n20-50ms\ntext-embedding-3-small]
    I --> J[Write embedding\nto Redis cache\nTTL = 7 days]
    J --> H

    H --> K[Semantic cache lookup\nVector ANN search\nTop-5 most similar entries\nUser_id filter if personalized]
    K --> L{Top result\nsimilarity score}
    L -->|>= 0.93 threshold| M{TTL still valid?\nCheck cached_at + ttl_config}
    M -->|Valid| N[Quality check:\nIs this query type cacheable?\nIs response marked high quality?]
    N --> O{Quality OK?}
    O -->|Yes| P([Return semantic cached response\nLog: semantic_cache_hit\nSimilarity score + cost_saved])
    O -->|No - quality flag| Q[Proceed to full pipeline\nCache bypass for this query type]
    M -->|Expired| Q
    L -->|< threshold| Q

    Q --> R[Full RAG pipeline:\nRetrieval + Re-ranking]
    R --> S[Assemble prompt\nSystem prompt first\nDocuments second\nHistory third\nQuery last\nfor KV cache optimization]
    S --> T[LLM inference\nKV prefix cache at serving layer]
    T --> U([Stream response to user])
    U --> V[Async cache writes:\nExact cache: Redis SET\nSemantic cache: vector DB upsert\nLog cost metrics]
```

---

### KV Prefix Cache Optimization

```mermaid
flowchart TD
    A([Prompt assembled]) --> B[Identify prompt structure:\nPrefix = system prompt + retrieved docs\nSuffix = conversation + user query]
    B --> C[Hash the prefix tokens\nfor KV cache lookup]
    C --> D{KV prefix cache hit\nat model serving layer\nvLLM / SGLang RadixAttention}

    D -->|Full prefix hit| E[Skip prefill for prefix tokens\nLoad cached KV states\nOnly compute suffix tokens\nSave 200-800ms for large contexts]
    D -->|Partial prefix hit| F[Load cached KV states\nfor matching prefix portion\nCompute remaining tokens]
    D -->|No hit| G[Full prefill computation\nAll prompt tokens through model\nWrite KV states to cache]

    E --> H[Autoregressive generation\nfrom end of prefix]
    F --> H
    G --> H

    H --> I{Speculative decoding\nenabled for this model?}
    I -->|Yes| J[Draft model generates\nN tokens ahead\nMain model verifies in single pass]
    I -->|No| K[Standard autoregressive\ngeneration]

    J --> L([Stream tokens to user\nKV cache hit saves 30-60%\nof prefill computation])
    K --> L
```

---

### Cache Invalidation on Knowledge Update

```mermaid
flowchart TD
    A([Document updated in knowledge base]) --> B[Re-index document\nUpdate vector database\nGenerate new embeddings]
    B --> C[Extract document_id\nand updated_chunk_ids]
    C --> D[Enqueue cache invalidation job\nSQS / Celery]
    D --> E([Return 200 OK\nRe-indexing queued])

    E --> F[Invalidation worker\ndequeues job]
    F --> G{Invalidation strategy\nconfigured?}

    G -->|TTL-based only| H[Log update event\nNo active invalidation\nEntries expire on next TTL cycle]
    G -->|Tag-based| I[Query semantic cache metadata:\nFind all entries tagged\nwith updated document_id]
    G -->|Version-bump| J[Increment knowledge base\nversion number in Redis\nAll future lookups use new version]

    H --> K([Cache will self-heal\nwithin TTL window])
    I --> L{Tag entries found?}
    L -->|None| M([No cache entries affected])
    L -->|Entries found| N[Delete affected entries\nfrom Redis exact cache\nand vector DB semantic cache]
    N --> O[Log invalidation count\nto metrics]
    O --> P([Cache consistent\nwith updated knowledge base])
    J --> Q([New queries get fresh responses\nOld entries expire via TTL])
```

---

## API Design

The caching system needs both a transparent operational layer (queries just work, caching happens invisibly) and an explicit control layer (admins can inspect, warm, and invalidate the cache, and callers can opt out when needed).

### 1. External API (User/Caller-Facing)

Most callers don't need to interact with the cache directly — it's transparent. The API exposes cache control through optional request headers and response metadata.

**Query endpoint (standard)**

```
POST /api/v1/query
Body:    { query, session_id? }
Headers: Cache-Control: no-cache          — bypass cache for this request
         Cache-Control: no-store          — bypass + don't write to cache
Returns: SSE stream or JSON response
  Headers: X-Cache: HIT | MISS
           X-Cache-Type: exact | semantic | none
           X-Cache-Similarity: 0.94       — similarity score for semantic hits
           X-Cache-TTL: 3600              — seconds until this entry expires
```

The `X-Cache` response headers give callers visibility into whether they received a cached response without requiring a separate lookup. For debugging and quality investigation, knowing that a response was a 0.91-similarity semantic cache hit is valuable context.

**Cache management (admin)**

```
GET  /api/v1/cache/stats
Returns: {
  exact_cache: { size, hit_rate_24h, avg_ttl_remaining },
  semantic_cache: { size, hit_rate_24h, avg_similarity_on_hits, p50_lookup_ms },
  embedding_cache: { size, hit_rate },
  cost_savings_24h: { estimated_usd, requests_served_from_cache }
}

POST /api/v1/cache/warm
Body:    { queries: ["query1", "query2", ...], collection_id? }
Returns: { warmed_count, already_cached_count }
-- Pre-populate cache with high-traffic expected queries

POST /api/v1/cache/invalidate
Body:    { document_ids?: [...], collection_id?, invalidate_all?: bool }
Returns: { invalidated_count }

GET  /api/v1/cache/entries                 — paginated list of cached queries (admin)
DEL  /api/v1/cache/entries/{cache_key}     — delete specific cache entry
```

### 2. Internal Service APIs

These run inside the private network. The cache lookup, write, and invalidation operations are exposed as internal service endpoints that the query pipeline calls.

**Cache Service API**

```
POST /internal/v1/cache/lookup
Body:    { query_embedding, query_hash, collection_id, user_context_hash? }
Returns: {
  exact_hit: bool,
  semantic_hit: bool,
  semantic_similarity?: float,
  response?: "...",
  cached_at?: timestamp,
  document_tags?: [...],
  model_used?: "..."
}

POST /internal/v1/cache/write
Body:    { query_text, query_embedding, response, model_used, document_tag_ids: [...],
           quality_score: 0.0-1.0, collection_id, ttl_override?: int }
Returns: { cache_key, semantic_cache_key, ttl_seconds }

POST /internal/v1/cache/invalidate-by-tags
Body:    { document_ids: [...], collection_id }
Returns: { invalidated_exact: int, invalidated_semantic: int }
```

### 3. MCP Server Routing

Cache inspection and warming tools are exposed via MCP for integration with AI-capable monitoring and operations tools.

```
GET  /mcp/v1/tools
POST /mcp/v1/tools/call
  name: "get_cache_stats"
  arguments: { time_window_hours: 24, collection_id? }
  Returns: { content: [{ type: "text", text: "Semantic hit rate: 34%, cost saved: $127..." }] }

  name: "warm_cache"
  arguments: { queries: [...], collection_id }
  Returns: { content: [{ type: "text", text: "Warmed 47 queries, 12 already cached." }] }

  name: "find_uncached_popular_queries"
  arguments: { min_frequency: 10, time_window_hours: 24 }
  Returns: { content: [{ type: "text", text: "Top uncached queries: 'what is...', 'how do I...'" }] }
```

---

## API Gateway & Load Balancing

The API gateway's role in the caching architecture is primarily to enforce cache bypass policies and to route requests consistently enough that in-process caches can be effective. For the semantic cache and exact cache, which live in Redis and the vector database (shared across all instances), load balancing strategy doesn't directly affect cache hit rates — any instance can hit the shared cache. For in-process embedding caches, which are instance-local LRU caches, consistent routing of the same user's requests to the same instance would improve hit rates, but this conflicts with the better operational property of stateless instances. The pragmatic choice is to let the load balancer route freely (round-robin or least-connections) and rely on Redis for the shared caches.

The gateway enforces cache control headers: `Cache-Control: no-cache` and `Cache-Control: no-store` are respected and forwarded to the query pipeline as flags. The gateway also enforces that admin cache management endpoints require elevated permissions (an `admin` scope in the JWT) and are rate-limited separately from standard query endpoints — a single bulk invalidation request that triggers thousands of cache deletes should not count against the user's standard query rate limit.

**Throttling** at the gateway protects the cache infrastructure: cache warming requests (which can generate hundreds of LLM calls) are throttled to a rate that doesn't overwhelm the LLM provider's rate limits. Bulk invalidation requests are queued and processed at a rate that doesn't spike the vector database with simultaneous delete operations.

**TLS 1.3** is enforced at the gateway. Session resumption via TLS session tickets (24-hour validity) is important for the query path because many LLM application clients (browser-based chat UIs, mobile apps) open frequent new connections — each query might be a new connection rather than a persistent one, and session resumption eliminates the TLS handshake overhead on the second and subsequent connections from the same client. Internal services (cache service, vector database) communicate over mTLS enforced by Istio with short-lived certificates from HashiCorp Vault PKI.

**Circuit breakers** are important for the cache infrastructure because cache failures should degrade gracefully, not bring down the application. If the semantic cache vector database is unavailable, the circuit breaker trips and the system falls back to the exact cache + full pipeline. If Redis is unavailable, both the exact cache and the session store are unavailable — this is a more serious failure that likely degrades the application meaningfully, so the Redis circuit breaker should alert immediately rather than silently degrading. Within Redis, the cache stores and the session stores should use separate key namespaces with separate circuit breaker monitoring so a cache layer failure doesn't appear to be a session store failure.

---

## Key Design Decisions & Trade-offs

**Semantic similarity threshold as the most important tunable.** The threshold determines the precision/recall trade-off of the semantic cache. Too low (0.88) and you serve responses to queries that are topically related but not equivalent — "how do I return a product?" and "how do I cancel my subscription?" might both be above 0.88 similarity in an e-commerce FAQ context, but they have completely different answers. Too high (0.98) and you miss obvious paraphrases and synonyms that should definitely share cached responses. The right value is empirical and domain-specific. The process for finding it is: sample 1,000 query pairs from your production logs, manually label whether they should share the same answer, and find the threshold that maximizes precision at the hit rate you need. Revisit this calibration periodically as query patterns evolve.

**Per-query-type TTL strategy over uniform TTL.** A single TTL for all cached responses is simple but wrong — the staleness profile of different query types is completely different. Factual questions about product specifications can cache for a week if the specifications don't change. Questions about business hours or promotional offers might need a 2-hour TTL. Questions about current events, prices, or inventory should probably not be cached at all. Implementing per-query-type TTL requires classifying queries at cache write time (the complexity classifier output used for routing also serves as the TTL selector) and storing the TTL alongside each cache entry. This is moderately more complex than uniform TTL but essential for avoiding stale responses on time-sensitive queries.

**Tag-based invalidation over TTL-only for critical knowledge.** TTL-based invalidation has an inherent staleness window — you will serve stale cached responses for some period after a knowledge update. For most knowledge types, this is acceptable (a 24-hour staleness window on a product FAQ). For critical knowledge updates (a safety recall, a pricing error, a policy change that has legal implications), waiting for TTL expiry is unacceptable. Tag-based invalidation allows you to instantly invalidate cache entries derived from specific documents, at the cost of storing and querying document tags on every cache entry. The practical approach is to implement tag-based invalidation as an additional layer on top of TTL, used only for the subset of documents that warrant it.

**In-process versus distributed embedding cache.** For an application with a single API instance, an in-process LRU cache for embeddings is simple, fast, and sufficient. For a horizontally scaled application with many API instances, an in-process cache has low hit rates for strings that are popular but distributed evenly across instances — each instance maintains its own small LRU and frequently misses strings that other instances have cached. Adding a Redis layer as a distributed embedding cache (checked before the in-process cache for strings not in the local LRU) improves hit rates at the cost of a network round-trip. Whether this trade-off is worth it depends on how many instances you're running and how popular your most frequently embedded strings are.

**Cache quality gates to prevent storing low-quality responses.** Not every LLM response is worth caching. If a response triggered a hallucination flag, was marked as low-quality by the output evaluator, or received negative user feedback, caching it would mean serving that bad response to future users who ask semantically similar questions. The cache write step should include a quality gate: responses below a quality score threshold are not written to the semantic cache (they can still be written to the exact cache with a short TTL, since the exact cache serves only identical queries, not semantically similar ones). The quality threshold is another tunable — too strict and you miss legitimate responses; too lenient and you cache bad responses that will be served widely.

**Cost savings measurement as a business metric.** Cache hit rates are a technical metric. What leadership cares about is cost savings in dollars. For every cache hit, calculate the estimated cost of the avoided LLM call: (input tokens + output tokens) × price per token for the model that would have been used. Accumulate this over time as a cost savings counter. Report this as "the caching infrastructure saved $X,XXX this month in LLM inference costs." This makes the value of caching concrete and justifies the engineering investment in maintaining the cache infrastructure.

---

## Failure Modes & Mitigations

**Semantic cache serving wrong responses after knowledge update.** If the knowledge base changes but the cache isn't invalidated, users receive outdated answers with full confidence. This is the most dangerous failure mode. Mitigation: use tag-based invalidation for critical documents, monitor for user feedback on cached responses (negative feedback on cached responses is a signal of staleness), and set cache TTLs conservatively (shorter rather than longer) when uncertain about update frequency.

**Cache poisoning — bad LLM response cached and served widely.** If a low-quality or incorrect LLM response is written to the semantic cache, it gets served to all subsequent queries that match semantically. Mitigation: the quality gate on cache writes (don't cache responses below a quality threshold), explicit TTLs so even bad cached responses eventually expire, and admin endpoints to delete specific cache entries when bad responses are reported.

**Embedding model version change invalidating all embeddings.** When the embedding model is updated (a new version is deployed), all previously computed embeddings are no longer comparable to new embeddings — cosine similarity between old and new embeddings is meaningless. This silently breaks the semantic cache until all old entries expire. Mitigation: include the model version in all embedding cache keys and all semantic cache entry metadata. When the model version changes, run a background job to re-embed all semantic cache entries with the new model version before switching traffic to the new model.

**Redis memory exhaustion under high cache volume.** If the semantic cache grows without bound, Redis runs out of memory, which affects all Redis-dependent operations (session state, rate limiting, etc.). Mitigation: set Redis memory limits and configure the eviction policy (allkeys-lru for cache-optimized usage) so that when memory is full, the least-recently-used cache entries are evicted rather than Redis refusing new writes. Monitor Redis memory usage and alert at 70% utilization to allow capacity planning before hitting the limit.

**KV cache thrashing reducing rather than improving performance.** In self-hosted vLLM deployments, the KV cache competes with the model weights for GPU memory. If the KV cache is too large (storing states for many long prefixes), it may cause GPU memory pressure that slows generation. If too small, cache entries evict before they can be reused, and the overhead of cache management doesn't pay off. Monitor the KV cache hit rate and GPU memory utilization together — the optimal KV cache size balances hit rate against memory pressure.

---

## Scaling Considerations

The semantic cache vector database is the primary scaling bottleneck. As the cache grows (more unique queries cached over time), ANN search latency increases if the index isn't sized correctly. HNSW's search complexity is O(log N) in the number of cached entries, but the constant factors matter — a cache with 10 million entries on an underpowered instance will have higher lookup latency than the same cache on appropriately provisioned hardware. Monitor the p99 of semantic cache lookup latency; when it starts growing beyond the 30ms target, it's time to either scale up the vector database instance or shard the cache.

Sharding the semantic cache by application or collection (rather than randomly) keeps per-shard sizes manageable and allows different collections to have different TTL and invalidation policies. A customer support FAQ collection and a technical documentation collection have different update frequencies and TTL requirements — keeping them in separate cache namespaces makes policy enforcement straightforward.

Redis Cluster handles the scaling of the exact prompt cache and embedding cache when a single Redis instance's memory is insufficient. The consistent hashing in Redis Cluster ensures that a given key always routes to the same shard — cache lookups don't need to fan out across shards, keeping latency low. Read replicas per shard handle the read-heavy access pattern (cache lookups are reads; writes happen only on cache misses, which are less frequent than hits in a well-functioning cache).

At very high traffic, the embedding model becomes a bottleneck. The embedding API call on every cache miss (and on every new query before the cache check) adds up. Batching embedding calls (accumulate queries from multiple concurrent requests and embed them together) reduces per-embedding cost and latency at the API level. vLLM can also serve embedding models in addition to generation models, allowing you to run the embedding model on your own infrastructure at lower cost and higher throughput than the cloud API.

---

## Tech Stack

**Languages:** Python for the cache service and query pipeline — the LLM SDK, embedding model client, and vector database client are all Python-first. FastAPI handles the async cache service API. The in-process LRU cache for embeddings is a simple `functools.lru_cache` or `cachetools.TTLCache` in Python.

**Cache infrastructure:** Redis (ElastiCache or Redis Cloud) for exact prompt cache, embedding cache, session state, and cache metadata. Redis Cluster for horizontal scaling when a single instance is insufficient. Qdrant or pgvector for the semantic cache vector index — Qdrant is preferred for dedicated deployments (it's purpose-built, has excellent filtering, and handles large collections well); pgvector is a simpler choice for smaller deployments that are already running PostgreSQL.

**AI frameworks:** Direct OpenAI SDK for embedding calls (text-embedding-3-small) and LLM calls. The cache lookup and write logic is application code that wraps the standard SDK calls. For KV prefix caching, vLLM with automatic prefix caching enabled handles the model serving layer; this requires no changes to application code beyond structuring prompts correctly.

**Model serving:** vLLM for self-hosted deployments — it implements automatic prefix caching (KV cache), speculative decoding, continuous batching, and efficient GPU memory management. SGLang's RadixAttention is an alternative with particularly strong KV cache management for long-context workloads.

**Observability:** OpenTelemetry for distributed tracing across cache lookups, embedding calls, vector database searches, and LLM calls. Prometheus for cache metrics (hit rates, latency, memory utilization). Grafana dashboards showing the cost savings trend over time (cached requests saved versus total LLM inference cost) make the value of caching visible to the business.

---

## Cost Considerations

The economics of LLM caching are compelling. A single semantic cache hit eliminates one LLM inference call — at GPT-4o pricing ($15/million output tokens), a typical 500-token response costs roughly $0.0075. At 10,000 queries per day with a 30% semantic cache hit rate, that's 3,000 avoided LLM calls per day, saving approximately $22/day in output tokens alone. Over a month, that's $660 in LLM cost savings. The semantic cache infrastructure (vector database, Redis, embedding API calls) costs a fraction of that — the ROI is typically 5–10x or higher at meaningful query volumes.

The embedding model cost on cache misses is the ongoing cost that partially offsets savings. text-embedding-3-small at $0.02/million tokens costs roughly $0.00002 per query (assuming 1,000 tokens). At 10,000 queries per day (70% cache misses = 7,000 embedding calls), that's $0.14/day in embedding costs. The embedding cache itself reduces this further — popular query embeddings are cached and not re-embedded on every request.

The upfront investment in implementing the caching infrastructure (engineering time to build the semantic cache, write the cache invalidation logic, tune the similarity threshold) is typically recovered within weeks at moderate query volumes. The key metric to track is cost per query with caching versus without caching — this should decrease over time as the cache warms up and hit rates improve. A cache that has been running for a few weeks with a realistic workload typically achieves 25–40% semantic hit rates, representing a proportional reduction in LLM inference costs.

---

## Monitoring & Observability

Cache hit rate by layer is the primary operational metric. Track separately: exact cache hit rate (typically low, 0–5%, except for programmatic use cases), semantic cache hit rate (target 25–40% for steady-state production), embedding cache hit rate (target 60–80% since the embedding cache is warmer), and KV prefix cache hit rate at the model serving layer (varies widely by application structure, target 30–60%). A semantic cache hit rate below 20% indicates either the threshold is too high (lower it) or the query distribution is too diverse to benefit much from semantic caching (consider whether the use case is fundamentally cacheable).

Cache quality signals are as important as cache efficiency metrics. Track the rate at which cached responses receive negative user feedback, the rate at which users request a fresh response (explicit cache bypass), and the quality score distribution of responses served from cache versus those generated fresh. If cached responses have systematically lower quality scores or higher negative feedback rates than fresh responses, the cache threshold needs to be raised or the cache population needs to be filtered more aggressively.

Cost savings tracking should be a first-class dashboard. For each cache hit, record the estimated cost of the avoided LLM call and accumulate it over time. The total LLM cost without caching (estimated from the hit rate and avoided calls) versus actual cost with caching shows the financial impact directly. Stakeholders who see a chart showing "$X,XXX saved this month by the semantic cache" have an intuitive basis for evaluating whether to invest more in cache infrastructure or tuning.

Cache freshness monitoring is important for preventing stale responses. Track the age distribution of semantic cache entries — if many entries are approaching their TTL without having been hit (they were cached but never served from cache again), those entries are occupying cache space without providing value. Conversely, if many entries are being served frequently just before their TTL expiry (they're popular but aging out), the TTL is too short and should be increased. These two distributions together inform TTL tuning decisions.
