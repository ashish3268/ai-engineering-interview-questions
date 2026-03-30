# Design an AI-Powered Search Engine for an E-Commerce Platform

## Overview

An AI-powered e-commerce search engine takes a user's query — whether it's a precise product name, a vague intent like "gifts for hikers under $50," or an uploaded photo — and returns a ranked list of products that are relevant to the intent and available to purchase. The system runs two independent pipelines: an offline indexing pipeline that continuously encodes the product catalog using text and image embeddings, maintains keyword indexes, and integrates real-time inventory signals; and an online query pipeline that handles live search requests. When a user types a query, the system first understands intent (are they browsing broadly, hunting for a specific item, or comparing options?), applies spell correction and query expansion, runs a hybrid search combining semantic vector retrieval with BM25 keyword matching, applies facet filters, personalizes the ranking using purchase and browsing history, and returns results in under 200 milliseconds. A/B testing of ranking models is a first-class concern built into the architecture from the start.

---

## Requirements

### Functional

The system lets shoppers search a product catalog using natural language and keyword queries. It returns relevant, ranked product results alongside facets — brand, price range, rating, availability, category — that users can interactively filter. It handles spell correction for common misspellings and surfaces query suggestions when no results are found. It understands query intent: someone searching "running shoes" is browsing, while "Nike Air Max 270 size 10 men" is hunting for a specific item, and these two queries should yield differently shaped result sets. Recommendations are personalized using each user's purchase history, recently viewed products, and behavioral signals. Results reflect real-time inventory — out-of-stock products are suppressed or demoted. Image-based search is supported: users upload a photo and the system returns visually similar products. Admins can pin specific products to appear at the top of results for commercial reasons and can suppress products from appearing for certain queries.

### Non-Functional

Search latency must be fast — P99 under 200 milliseconds for the full request including personalization. The catalog can contain tens of millions of products across hundreds of categories. The system must sustain a 10x traffic burst on peak shopping events without degradation. Catalog updates — new products, price changes, inventory changes — must be reflected in search results within 60 seconds. The system must support A/B testing of ranking models and embedding models without a full redeployment. Adding a new ranking signal (seller trust score, return rate, sponsored status) should not require re-architecting the pipeline.

---

## High-Level Architecture

The system separates the offline indexing pipeline, which keeps the product index fresh, from the online query pipeline, which serves live user searches.

```
                        INDEXING PIPELINE

  Product Catalog (database / feed)
            │
            ▼
     Product Processor
   (normalize, clean, enrich)
            │
        ┌───┴────────┐
        ▼            ▼
   Text Encoder   Image Encoder
  (CLIP / BGE)   (CLIP / ViT)
        │            │
        └────┬────────┘
             ▼
       Vector Index
    (HNSW per category)
             │
             ▼
    Keyword Index (BM25)
    + Facet Index (inverted)
             │
             ▼
    Inventory Signal Layer
    (real-time availability)


                        QUERY PIPELINE

  User (Web / Mobile / API)
            │
            ▼
     API Gateway + Auth
            │
            ▼
    Query Understanding Service
  (intent, spell correct, expand)
            │
            ▼
    Hybrid Retrieval
  (vector + BM25 + facet filter)
            │
            ▼
    Ranking & Personalization
  (learning-to-rank + user signals)
            │
            ▼
    Inventory Filter
    (real-time stock check)
            │
            ▼
    Results + Facets + Suggestions
```

---

## Key Components

**Product Processor** takes raw product records from the catalog and normalizes them into a unified representation for indexing. This means cleaning HTML from descriptions, resolving inconsistent attribute naming (a "color" field in one category might be "colour" or "shade" in another), and generating an enriched text document by concatenating product title, brand, description, category path, and structured attributes into a single string that gets embedded as a whole. The order and emphasis of fields in this enriched document meaningfully affect retrieval quality and is worth tuning empirically — title and brand should appear early and carry higher weight than boilerplate description text.

**Text Encoder** converts the enriched product document and the user's query into dense vectors in the same semantic space. The critical constraint is that the same model version must be used for both indexing and querying — a mismatch silently destroys retrieval quality because the vector spaces no longer align. CLIP's text encoder is a strong choice because it shares a latent space with the image encoder, enabling cross-modal search natively. For purely text-based retrieval, BGE-large-en-v1.5 produces better retrieval quality than CLIP but requires a separate image encoder for multimodal capabilities.

**Image Encoder** generates visual embeddings for product images using a vision transformer. Each product typically has multiple images — hero, lifestyle, color variants — and a strategy is needed for which to embed. A common approach is to embed all images and store multiple vectors per product, then at query time find the nearest product (not image) by taking the minimum distance across all of its images. This improves image search recall at the cost of more storage and slightly more complex retrieval logic.

**Query Understanding Service** is a preprocessing layer that runs before retrieval. It applies spell correction using a dictionary plus edit-distance model, identifies query intent (browse / find / compare / navigational), expands the query with domain-relevant synonyms (a user searching "sofa" should also retrieve results for "couch" and "loveseat"), and extracts hard modifiers that should become filters ("under $100," "black," "size medium"). Intent classification uses a small fine-tuned model or a prompt to a small LLM — the result shapes both retrieval behavior and ranking emphasis downstream.

**Hybrid Retrieval** runs dense vector search and BM25 keyword search simultaneously and merges results via Reciprocal Rank Fusion. The semantic channel handles vague, natural-language queries with no keyword overlap to any product description, while the keyword channel handles exact model numbers, SKUs, and brand names that embedding models may not represent precisely. Neither alone is sufficient for a real product catalog — both fail in different systematic ways, and their failures are complementary. The merged candidate set, typically 100-200 products, passes to the ranker.

**Ranking and Personalization Service** takes the merged retrieval candidates and produces the final ordered list. A learning-to-rank model — typically LightGBM trained on click, add-to-cart, and purchase signals — combines base relevance scores with product quality signals (rating, review count, return rate, seller reliability), personalization signals (user category affinities, price sensitivity, brand preferences), inventory urgency (low-stock demotion), and commercial signals (sponsored placement, margin). For anonymous users the system falls back to session-level browsing signals and collaborative filtering based on similar behavioral profiles.

**Inventory Signal Layer** maintains a lightweight in-memory map of `product_id → {available, stock_count, updated_at}` that is updated by a streaming pipeline from the warehouse management system, targeting under 60 seconds of lag. The ranker reads this map during scoring and applies a multiplier — in-stock products score 1.0, out-of-stock products score near 0 (suppressed unless the user explicitly wants to see them) or displayed with a "notify me" label depending on business rules.

---

## Data Flow

1. A shopper submits a query from the search bar. The request reaches the API gateway, which validates the session token and extracts the user ID (or marks as anonymous).
2. The Query Understanding Service runs spell correction, intent classification, modifier extraction, and query expansion on the raw query text.
3. The user's personalization profile is fetched from Redis cache. On a cache miss, it is rebuilt from PostgreSQL and written back to Redis with a 15-minute TTL.
4. The corrected, expanded query is simultaneously sent to the vector index (as an embedding after calling the Text Encoder) and to the keyword index (as a BM25 query text). Both calls are made in parallel.
5. Hard filter modifiers (price, brand, size, color) extracted in step 2 are applied at the retrieval layer — passed as filter conditions to both the vector index and Elasticsearch — rather than as a post-processing step.
6. Results from both retrieval channels are merged via Reciprocal Rank Fusion, producing a unified candidate list of 100-200 products.
7. The Ranking Service scores each candidate using the LTR model, incorporating retrieval scores, personalization signals, inventory availability from the Redis map, seller quality scores, and any configured boosts or pins.
8. The top-N ranked results (typically 20-40 per page) are returned with facet counts computed over the full pre-filter candidate set.
9. The result set, query, intent, user ID, and experiment variant are logged asynchronously to Kafka for downstream use as training signal and for monitoring.

---

## Workflow Orchestration

The indexing pipeline handles three distinct update patterns with different orchestration needs. Full catalog re-indexing is a rare bulk operation — triggered when the embedding model is upgraded (invalidating all existing vectors) or when the enrichment logic changes substantially. This runs as a batch job orchestrated by Prefect or Airflow, fanning out embedding work across a pool of GPU workers via Kafka, and typically takes several hours for a catalog of tens of millions of products. Incremental product updates are the steady-state mode — every product create, update, or deletion publishes an event to a Kafka topic, which an indexing worker consumes and re-indexes within 30-60 seconds. Inventory-only updates are the highest-frequency stream: warehouse availability signals flow directly into the Redis inventory map via a streaming consumer, bypassing the embedding pipeline entirely since inventory changes don't require re-embedding.

The query pipeline needs no external orchestration framework — it is a synchronous chain of service calls with a hard latency budget. The budget allocation looks roughly like this: query understanding takes 20ms, embedding 30ms, hybrid retrieval 50ms, ranking and personalization 40ms, and response assembly 20ms. When a downstream service is slow or unavailable, the system follows predefined degradation rules rather than failing the entire request — skip personalization and use demographic defaults, skip the vector retrieval channel and return BM25-only results, skip re-ranking and sort by retrieval score. These fallback behaviors are tested in production periodically via chaos engineering.

---

## Database Design

The system needs five distinct storage layers to support the different access patterns across indexing, serving, and analytics.

**Vector Index (Qdrant or Pinecone)** stores dense embedding vectors for all products — both text and image vectors — alongside payload metadata: product ID, category, price, brand, availability flag, and seller ID. A purpose-built vector database is required here because the query pattern — approximate nearest neighbor search over high-dimensional vectors at sub-50ms latency — is something general-purpose databases cannot handle efficiently. Qdrant's HNSW index makes this feasible even at tens of millions of products. Filter conditions (price range, brand, in-stock status) are passed directly to the ANN search as payload filters, which is far more efficient than post-filtering because it avoids scoring products that would be discarded anyway.

**Keyword Index (Elasticsearch or OpenSearch)** provides the BM25 component of hybrid retrieval and the facet computation layer. Elasticsearch does two jobs simultaneously: fast full-text BM25 search across product text fields, and efficient facet aggregation (how many products per brand, per price bucket, per category). Facet counts need to be computed over the full candidate set before hard filters are applied — that is what makes facets interactive, showing users how many results exist in each bucket before they click. A pure vector database cannot compute facet aggregations efficiently; Elasticsearch was designed for exactly this pattern. Elasticsearch also handles the autocomplete suggestion endpoint via completion suggesters.

**PostgreSQL** is the source of truth for the product catalog — product records, category taxonomy, brand registry, seller accounts, pricing rules, and boost/pin configurations. It also stores A/B experiment definitions and the audit log for admin actions. Relational integrity matters here: a product's category path change should trigger re-indexing; a price update should propagate to the search index within the 60-second SLA. PostgreSQL's ACID guarantees make it the right anchor for these transactional records.

**Redis** serves as the hot-path cache for personalization profiles, query result caches, and the real-time inventory map. The inventory map lives in Redis as a hash table of `product_id → {available, stock_count, updated_at}` updated in-place by the inventory streaming pipeline. The access pattern — random point reads during ranking for potentially hundreds of candidates per query — requires sub-millisecond latency that only in-memory storage can provide. Personalization profiles for active users are cached with a 15-minute TTL. A/B experiment assignments are also stored in Redis per session so results are consistent across a user's session.

**ClickHouse or BigQuery** is the analytics and model training layer. Every search event — query, result set, ranked positions, clicks, add-to-carts, purchases — is streamed here. This is the training corpus for the LTR ranking model and the data source for search quality dashboards. ClickHouse handles the high write throughput from the event stream and fast analytical queries over hundreds of millions of rows needed for model training and quality analysis.

---

## Caching Strategy

There are three distinct caching layers in this system, each targeting a different part of the request path and a different performance goal.

**Result Cache (Redis, exact match)** caches the full ranked result set for popular queries submitted by anonymous users or for the non-personalized portion of results. Popular e-commerce queries are issued by thousands of users per hour, and re-running the full retrieval and ranking pipeline for each one is unnecessary. The cache key is `hash(normalized_query + active_filters + sort_order + page)`, and the TTL is 5 minutes — short enough that inventory changes are reflected promptly, long enough to absorb burst traffic on popular queries. Personalized results are not cached at the result level since personalization is by definition user-specific. Instead, retrieval candidates (pre-ranking) are cached and the ranker applies personalization freshly per user.

**Personalization Profile Cache (Redis)** caches each user's behavioral profile — category affinities, price sensitivity, brand preferences, recently viewed items — with a 15-minute sliding TTL. Profile computation from raw event data is expensive and incompatible with the 200ms query budget. Invalidation is event-driven: when a user makes a purchase or adds to cart, the Redis profile is immediately updated rather than simply expired, so the next search reflects the new signal without waiting for the TTL.

**Embedding Cache (Redis or in-memory LRU)** caches computed query embeddings keyed by the normalized query string. The embedding model takes 20-40ms per call — entirely avoidable for repeated queries. An LRU in-memory cache on each query service instance catches hot queries within that instance. For queries popular enough to benefit from cluster-wide sharing, Redis handles cross-instance caching. The TTL is effectively indefinite per model version — the same string always produces the same vector. When the embedding model is upgraded, a cache invalidation event flushes all embedding caches before the new model goes live.

---

## Session Management

Session management for search is lighter weight than for a conversational system because search sessions are short and stateless between queries. But sessions matter for two reasons: in-session personalization and A/B experiment consistency.

When a user arrives, the API gateway validates an existing session token or issues a new one. For authenticated users, the session token maps to a persistent user ID in PostgreSQL. For anonymous users, a session ID is generated and stored in Redis with a 30-minute idle TTL. The anonymous session accumulates behavioral signals — product views, searches, category navigation — used as in-session personalization signals. If the anonymous user logs in mid-session, the session signals are merged into their persistent profile.

A/B experiment assignment is decided at session start and must remain consistent for the session's duration to avoid confusing users and producing analytically noisy results. The assignment is stored in Redis against the session ID. When a session expires, the experiment exposure and any conversion events (clicks, purchases) are flushed to ClickHouse for statistical analysis. The experiment framework reads from ClickHouse to compute significance and declare winners.

---

## Flow Diagrams

### Query Pipeline

```mermaid
flowchart TD
    A([User submits search query]) --> B[API Gateway\nValidate session token\nExtract user_id or anonymous_id]
    B --> C{Session valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E[Query Understanding Service\nSpell correction\nIntent classification\nModifier + filter extraction\nQuery expansion]

    E --> F{Intent type?}
    F -->|Navigational exact product| G[Direct product lookup\nby ID or exact title]
    G --> H([Return single product result])
    F -->|Browse / Find / Compare| I[Parallel: Embed query\nText Encoder CLIP / BGE]

    I --> J{Personalization cache hit?\nRedis lookup by user_id}
    J -->|Cache hit| K[Load profile from Redis]
    J -->|Cache miss| L[Load profile from PostgreSQL\nWrite back to Redis TTL 15 min]
    K --> M[Parallel retrieval\nVector search ANN + HNSW → Qdrant\nBM25 keyword search → Elasticsearch\nBoth with hard filter pre-conditions]
    L --> M

    M --> N[Merge via RRF\nReciprocal Rank Fusion\nCandidate set 100-200 products]
    N --> O[Ranking Service\nLTR model LightGBM\nRelevance + personalization\n+ inventory score + boosts]
    O --> P[Inventory Filter\nRead Redis inventory map\nSuppress out-of-stock\nor apply availability demotion]

    P --> Q{A/B experiment variant?}
    Q -->|Variant A base ranker| R[Return base LTR ranked results]
    Q -->|Variant B neural ranker| S[Neural re-ranker\napply re-scored order]
    R --> T[Facet aggregation\nCount candidates per brand\nper price bucket per category]
    S --> T

    T --> U[Return results + facets\n+ spell correction notice\n+ related query suggestions]
    U --> V[Async: log search event\nquery + results + variant\nKafka → ClickHouse]
    V --> W([User sees ranked results])
```

---

### Product Indexing Pipeline

```mermaid
flowchart TD
    A([Product change event\nCreate / Update / Delete]) --> B[Kafka topic: product-updates\npartitioned by product_id]
    B --> C[Indexing Worker\nDequeue event]

    C --> D{Event type?}
    D -->|Delete| E[Remove from Qdrant vector index\nRemove from Elasticsearch\nMark inactive in PostgreSQL]
    E --> F([Done])

    D -->|Create or Update| G[Fetch full product record\nfrom PostgreSQL]
    G --> H[Product Processor\nNormalize attributes\nClean HTML\nBuild enriched text document]

    H --> I{Has product images?}
    I -->|Yes| J[Image Encoder CLIP ViT\nEmbed hero + variant images\nStore all image vectors]
    I -->|No| K[Skip image embedding]
    J --> L[Text Encoder\nEmbed enriched text document]
    K --> L

    L --> M{Embedding succeeded?}
    M -->|Failed| N[Retry with exponential backoff\nmax 3 attempts\nDead-letter queue on failure]
    N --> M
    M -->|Success| O[Upsert to Qdrant\nText vector + image vectors\n+ metadata payload]

    O --> P[Upsert to Elasticsearch\nText fields for BM25\nStructured fields for facets\nCompletion fields for autocomplete]
    P --> Q[Update Redis inventory map\nproduct_id → availability]
    Q --> R[Update PostgreSQL\nindexed_at timestamp\nstatus = active]
    R --> S([Product searchable within ~45 seconds])
```

---

### Personalization Profile Update Flow

```mermaid
flowchart TD
    A([User interaction event\nview / click / add-to-cart / purchase]) --> B[Kafka topic: user-events]
    B --> C[Event Processor\nEnrich with product metadata\nWrite raw event to ClickHouse]

    C --> D{Event type?}
    D -->|Purchase| E[Immediately update\nuser profile in PostgreSQL\nBrand + category + price\npreference updated]
    E --> F[Invalidate Redis profile cache\nfor this user_id\nForce fresh rebuild on next query]

    D -->|View or Click| G[Accumulate in session signals\nRedis session key TTL 30 min]
    G --> H[Periodic batch recomputation\nevery 15 min from ClickHouse\nRecompute affinities over\nrolling 30-day event window]
    H --> I[Write updated profile\nto PostgreSQL\nUpdate Redis cache TTL reset]

    F --> J([Next search uses updated personalization])
    I --> J
```

---

## API Design

The system has three API layers: the external search API that the UI and mobile apps call, internal service APIs used within the query pipeline, and an admin API for catalog management and experiment configuration.

### 1. External Search API (User-Facing)

All endpoints require a session token. The search endpoint has the tightest latency SLA — P99 under 200ms.

**Search**

```
GET  /api/v1/search
Params:  q, page, page_size, sort, filters (JSON), session_id
Returns: {
  results: [{ product_id, title, price, brand, thumbnail_url,
               rating, review_count, availability, badges }],
  facets: { brand: [{value, count}], price_range: [...], ... },
  total_count: int,
  corrected_query: string,
  query_id: uuid,
  experiment_variant: string
}
```

The `query_id` is returned to the client and must be included in any subsequent click or add-to-cart events so they can be attributed to this exact result set in the training data. Without this attribution, the training signal is noisy and the LTR model degrades over time.

```
GET  /api/v1/search/suggest
Params:  q (partial), session_id
Returns: { suggestions: [{ text, type: "query"|"product"|"category" }] }
```

The suggest endpoint powers the search-as-you-type dropdown and must return in under 50ms — much tighter than the full search endpoint. It returns query completions (Elasticsearch completion suggesters), direct product title matches, and category-level navigational suggestions.

```
POST /api/v1/search/image
Body:    { image_data: base64 }
Returns: same shape as GET /api/v1/search
```

```
POST /api/v1/events/search-click
Body:    { query_id, product_id, position, session_id }
Returns: 204 No Content
```

Click events are fire-and-forget — the client sends them asynchronously and does not wait. The server enqueues to Kafka immediately and returns 204.

### 2. Internal Service APIs

These run inside the private VPC, authenticated via service tokens, not user session tokens.

**Query Understanding Service**

```
POST /internal/v1/understand
Body:    { query, session_id, user_id }
Returns: {
  corrected_query: string,
  intent: "browse" | "find" | "compare" | "navigational",
  hard_filters: { price_max?, brand?, size?, color? },
  expanded_terms: [string],
  confidence: float
}
```

**Ranking Service**

```
POST /internal/v1/rank
Body:    { query, candidates: [{product_id, retrieval_score, metadata}],
           user_profile, experiment_variant }
Returns: { ranked: [{ product_id, final_score, score_breakdown }] }
```

The `score_breakdown` field shows the individual contribution of relevance, personalization, inventory, and boost signals to each product's final score — essential for debugging ranking regressions.

**Embedding Service**

```
POST /internal/v1/embed/text
Body:    { text: string, model?: string }
Returns: { vector: [float], model, dimensions }

POST /internal/v1/embed/image
Body:    { image_data: base64 }
Returns: { vector: [float], model, dimensions }
```

Centralizing embedding behind a single service ensures the same model version is used for both indexing and query time. This service is the single enforcement point for model version consistency — the most common and most damaging silent failure in production vector search systems.

### 3. Admin API

```
POST /admin/v1/boosts
Body:    { query, product_id, position, start_time, end_time, reason }

POST /admin/v1/experiments
Body:    { name, variants: [{id, traffic_pct, ranking_model_id}], start_time }

GET  /admin/v1/zero-results
Params:  date_range, min_frequency
Returns: { queries: [{ query, count, date }] }
```

The zero-results report is among the most actionable monitoring outputs — queries that consistently return no results point to either a catalog gap or a query understanding failure worth investigating immediately.

### Keeping Latency Low

The 200ms budget requires parallelizing wherever possible. Query embedding and personalization profile loading are independent and run simultaneously — by the time the profile loads from Redis, the query is already embedded and retrieval can begin. BM25 and vector retrieval run in parallel against their respective indexes. Inventory reads from Redis during ranking are batched as a single pipeline call for all candidates rather than N individual lookups. Rate limiting is enforced at the gateway using a token bucket in Redis — each request atomically increments a counter with a 60-second TTL, and the counter is shared across all gateway instances so limits are globally consistent.

---

## API Gateway & Load Balancing

Every search request from web or mobile clients passes through the API gateway before touching application servers. The gateway handles SSL termination, session token validation, rate limiting, routing, and DDoS mitigation in one place. The gateway validates session tokens on every inbound request and forwards the extracted user ID and session ID as trusted headers to application servers, which never re-validate. This keeps auth logic centralized and means rotating signing keys requires a change in exactly one place.

Request routing separates external search endpoints from internal service endpoints — `/internal/v1/*` is blocked entirely from public ingress at the gateway level, not by application-layer guards. The admin API requires a separate elevated-privilege token that the gateway validates against a different signing key. Rate limiting enforces two limits simultaneously using a token bucket in Redis: per-user limits (60 requests/minute for anonymous, 120 for authenticated) and per-integration-partner limits for API consumers. The suggest endpoint carries its own higher rate limit since rapid keystrokes naturally generate many requests. When limits are exceeded, the gateway returns `429 Too Many Requests` with a `Retry-After` header. For planned peak events like Black Friday, rate limits are raised via a configuration change at the gateway without code deployment.

Load balancing uses a least-connections strategy for the search endpoint specifically because response time varies widely — a cache hit returns in under 10ms while a full pipeline request takes 150-180ms. Least-connections avoids pile-ups on instances stuck waiting for slow LTR inference or vector index responses. Health checks poll `/health` every 10 seconds with a 2-failure threshold for removal and 3-success threshold for re-addition. All query service instances are fully stateless — session state lives in Redis and the databases — so any instance handles any request and failover is seamless.

TLS 1.3 is enforced for all external connections. TLS 1.3 reduces the handshake to a single round trip (saving 50ms on first connections versus TLS 1.2), offers forward secrecy by default, and removes deprecated cipher suites. TLS session resumption via session tickets ensures returning users within a browser session pay zero additional TLS overhead after the first handshake. TLS terminates at the gateway; backend services communicate over HTTP within the private VPC. For regulated environments, mutual TLS between internal services is enforced by Istio's service mesh without requiring application code changes. Certificate management uses ACM for AWS deployments or cert-manager for Kubernetes, with automated renewal and expiry alerts at 30, 14, and 7 days before expiration.

Circuit breakers wrap every downstream call in the query pipeline. The LTR ranking service has a fallback to retrieval-score-based ordering. The personalization cache has a fallback to demographic defaults. The vector retrieval channel has a fallback to BM25-only results. No single service failure returns an error to the user — a slightly degraded result set is always better than an error page on a shopping platform.

---

## Key Design Decisions & Trade-offs

**Hybrid search over pure vector search.** Pure vector search failed noticeably on exact product queries — someone searching a precise model number received semantically similar but wrong products. BM25 handles exact matches perfectly. The overhead of maintaining a dual index (Qdrant and Elasticsearch both need to stay in sync with the product catalog) is real, but the retrieval quality improvement is non-negotiable for any real product catalog. The merging step via RRF is simple and adds negligible latency.

**Learning-to-rank over embedding similarity as the primary ranking signal.** Embedding cosine similarity is a good retrieval signal but a weak ranking signal. It does not account for conversion rate, review quality, seller reliability, price competitiveness, or inventory urgency. A gradient-boosted LTR model trained on click and purchase data incorporates all of these signals naturally and produces rankings that are meaningfully more commercially relevant. The trade-off is bootstrapping — the model requires enough behavioral data to train, so the cold-start strategy is to use retrieval-score-based ranking initially and switch to LTR once sufficient click data has accumulated.

**Real-time inventory as a soft demotion signal rather than a hard filter.** Hard-filtering out-of-stock products before ranking could leave users with very few results when inventory is low and felt jarring when products they had seen before disappeared. Using a soft demotion — scoring out-of-stock products near zero without removing them — preserves result count and allows users to waitlist. The trade-off is that users may see results they cannot immediately purchase, which requires clear UI labeling of availability status.

**A/B testing at the ranking model level.** Shipping a new ranking model without A/B testing is too risky — ranking changes have direct revenue impact. The experiment framework assigns users to variants at session start, stores the assignment in Redis, and tags every search event with the variant. The ranking service reads the variant and applies the corresponding model. Multiple ranking model versions run simultaneously with controlled traffic splits, and ClickHouse provides the statistical analysis to declare winners. The operational cost is that all model versions must be deployed and memory-resident simultaneously.

**Separate text and image vector collections versus a joint multimodal index.** A joint multimodal index where text and image vectors share the same space (as CLIP natively provides) is architecturally elegant. But in practice, text search quality and image search quality have different optimization requirements — the text encoder can be upgraded to a higher-quality model without affecting image search, and vice versa. Separating the collections allows independent tuning and weighted merging of results at query time based on whether the user submitted a text query or an image query.

**Facet counts computed pre-filter rather than post-filter.** Computing facet counts over the candidate set before applying hard filters (what Elasticsearch calls "global aggregations" or "facet counts on the unfiltered set") is architecturally more expensive than simply counting the post-filter results. But it is what makes facets interactive and trustworthy — the user can see that "Brand X has 47 results in this category" before clicking the brand filter, which is a much better navigation experience than showing a brand with unknown count and discovering it returns zero results.

---

## Failure Modes & Mitigations

**Vector index unavailable.** If Qdrant is down, the system falls back to BM25-only retrieval through Elasticsearch. Results are less semantically precise for natural-language queries but fully functional for keyword queries. The circuit breaker detects Qdrant failures within seconds and routes to the fallback automatically. Alert on-call if the outage exceeds 2 minutes.

**Stale inventory data.** If the inventory streaming pipeline falls behind, the Redis inventory map becomes stale and users see out-of-stock products listed as available. Mitigation: add a freshness timestamp to each inventory record. If a product's `updated_at` is more than 5 minutes old, treat availability as uncertain and show a "check availability" label rather than a hard in-stock badge. Monitor streaming pipeline lag and alert when it exceeds 60 seconds.

**Embedding model version mismatch.** If indexing workers and the query service accidentally use different model versions during a rolling deployment, cosine similarity scores become meaningless. Mitigation: the Embedding Service is a single centralized service, used by both pipelines, with a single active version. Model upgrades require a full catalog re-index before the new version activates for query time. The model version is stored in vector index metadata and validated at startup.

**LTR model training data distribution shift.** If the product catalog changes significantly — a major new category, a platform-wide promotional period — the LTR model trained on historical data may produce poor rankings for the new distribution. Mitigation: monitor CTR and purchase-rate per experiment variant continuously. A drop in CTR of more than 10% over a 48-hour window triggers rollback to the previous model and investigation.

**Zero-result queries from overly strict filter combinations.** If a user applies multiple facet filters and the intersection is empty, returning nothing is a poor experience. Implement automatic filter relaxation: if the filtered candidate set is empty, drop the least-selective filter and retry, informing the user which filter was relaxed. Elasticsearch provides per-filter hit counts in the aggregation response, making it straightforward to identify which filter is most restrictive.

---

## Scaling Considerations

The vector index is the component most sensitive to scale. HNSW search quality degrades if the graph is partitioned too aggressively, so the strategy is to scale vertically first — more memory on a single Qdrant node — and add horizontal sharding only when the index cannot fit in memory. At 50 million products with 1536-dimensional float32 vectors, raw vector storage is approximately 300GB, which fits on a single high-memory node. When sharding becomes necessary, Qdrant's native sharding distributes the index across nodes and fans out queries transparently. Category-specific sub-indexes further reduce query scope — a search in the Electronics category only needs to scan the Electronics shard.

Elasticsearch scales horizontally via shard distribution. At tens of millions of products, a 5-shard 2-replica configuration handles both indexing throughput and query load. The facet aggregation step is the most memory-intensive operation — keep shard sizes under 50GB and allocate sufficient JVM heap. Elasticsearch's auto-scaling adjusts node count based on indexing queue depth and query latency on managed Elastic Cloud.

The LTR ranking service is stateless and CPU-bound. LightGBM inference is fast — under 10ms for 200 candidates — so a single CPU core handles hundreds of ranking requests per second. It scales horizontally by adding instances behind an internal load balancer. If a neural re-ranker (GPU-bound) is introduced for an A/B variant, that variant needs its own GPU-backed pool separate from the base ranker fleet.

Redis must be horizontally sharded via Redis Cluster once the inventory map and profile cache exceed single-node memory capacity. At millions of products and millions of active user sessions, a Redis Cluster of 6 nodes (3 primaries, 3 replicas) is a reasonable starting configuration. The inventory map update pattern — single-field hash updates from the streaming pipeline — maps cleanly to Redis Cluster's consistent hashing because each product's inventory record stays on a single shard with no cross-shard coordination.

---

## Tech Stack

**Languages:** Python is the primary language for the backend — the ML and embedding ecosystem (sentence-transformers, CLIP, LightGBM, transformers) is Python-first, and fighting it creates unnecessary friction. The query service can be implemented in Go or Rust if single-digit millisecond savings matter and Python's GIL is a measured bottleneck; otherwise async FastAPI is the pragmatic choice.

**API and web layer:** FastAPI with async endpoints for the query and indexing services. Next.js for the search front end — server-side rendering for the initial results page (important for SEO and first-load performance), client-side navigation for subsequent interactions. React Query handles client-side state management and result caching.

**Vector database:** Qdrant for self-hosted deployments — native hybrid dense-sparse search, strong payload filtering, straightforward horizontal sharding. Pinecone for teams that want zero operational overhead. Weaviate is a reasonable alternative with built-in CLIP multimodal support.

**Keyword search and faceting:** Elasticsearch or OpenSearch. Elasticsearch's completion suggesters, multi-field BM25, and aggregations pipeline are production-proven for e-commerce at scale. OpenSearch is the open-source fork with no vendor lock-in.

**Ranking model:** LightGBM for gradient-boosted LTR — fast to train, fast to serve on CPU, interpretable feature importance for debugging ranking behavior. PyTorch for training neural ranker variants used in A/B tests; ONNX Runtime for serving them at lower latency than a full PyTorch inference server.

**Embedding models:** CLIP for joint text-image embedding — the shared latent space enables multimodal search without separate index merging logic. BGE-large-en-v1.5 for text-only embedding if image search is out of scope. Both models are served via a centralized Embedding Service backed by Triton Inference Server on GPU.

**Streaming and events:** Kafka for the product update stream, user event stream, and inventory update stream. Faust or Kafka Streams for stream processing. ClickHouse for the search event analytics store — columnar, fast aggregations, high write throughput suitable for training data pipelines.

**Infrastructure:** Kubernetes for container orchestration. Argo Workflows for the batch indexing pipeline. Prometheus and Grafana for metrics dashboards. Jaeger for distributed tracing across the query pipeline steps.

---

## Cost Considerations

Embedding is the largest one-time indexing cost. For a catalog of 50 million products, self-hosted GPU embedding (A10 GPU on Kubernetes spot instances) is the practical choice — running embedding through a hosted API like OpenAI would cost several thousand dollars for a full re-index. On an A10 GPU at roughly 1,000 embeddings per second, embedding 50 million products takes about 14 hours, costing $30-50 on spot pricing. Incremental re-indexing is much smaller — a catalog with 5% daily product churn means roughly 2.5 million updates per day, under an hour of GPU time.

Elasticsearch and Qdrant cluster costs at tens of millions of products are the largest ongoing infrastructure expenses. A production Elasticsearch cluster of 3 data nodes at 32GB RAM each runs approximately $1,500-2,000/month on managed cloud. Qdrant of similar capacity is comparable. These costs scale roughly linearly with catalog size, which makes it worth monitoring and right-sizing regularly.

The LTR ranking model is CPU-based and very cheap to serve. A small fleet of CPU instances handles the ranking workload at a fraction of the cost of GPU-based inference. The neural re-ranker variant (used only during A/B experiments) requires GPU instances for the experiment period but reverts to CPU when the experiment concludes.

Result caching in Redis is the highest-leverage cost optimization. The top 1% of queries often account for 30-50% of search traffic. Caching these results with a 5-minute TTL reduces Elasticsearch, Qdrant, and ranking service load simultaneously. Measuring the cache hit rate for popular queries and optimizing the cache key (normalizing query spelling and whitespace before hashing) is among the highest-return cost work available.

---

## Monitoring & Observability

**Search quality metrics** are the most important and the hardest to collect automatically. Mean Reciprocal Rank (MRR) and Normalized Discounted Cumulative Gain (NDCG) are approximated in production using click and purchase signals as relevance proxies — a click at position 1 is assumed relevant, a purchase even more so. Track these metrics per experiment variant. A drop in MRR of more than 5% over a 24-hour rolling window should trigger an alert and pause any active ranking experiments.

**Zero-result rate** is a direct signal of search system health. Any query returning zero results is a failure — either the catalog lacks the product or query understanding failed. Track the zero-result rate globally and per category. An increase after a deployment is a strong regression signal. The zero-results report (surfaced in the admin API) should be reviewed weekly as a routine search quality task.

**Latency distribution** across pipeline stages identifies bottlenecks before they become user-visible. Track P50, P95, and P99 latency for the full response and for each internal step: query understanding, embedding, vector retrieval, BM25 retrieval, ranking, and response serialization. P99 on the full search endpoint should be under 200ms under normal load. Alert when P99 exceeds 250ms for more than 2 consecutive minutes.

**Index freshness** measures the lag between a product change in PostgreSQL and the updated vector appearing in Qdrant and Elasticsearch. Track the 95th percentile of indexing lag per product update event. The target is under 60 seconds. An increase in indexing lag means the Kafka consumer is falling behind — check the consumer group lag metric and scale the indexing worker pool.

**Click-through rate per position** reveals ranking quality trends. If CTR on position 1 is declining while CTR on positions 3-5 is stable, the top result quality has degraded specifically. Track CTR per position per category and per query intent type. Sudden shifts in CTR pattern are early warning signals that often precede explicit user complaints by hours.

**Inventory accuracy** — the fraction of results displayed as in-stock that were actually purchasable at the time of display — catches stale inventory data. Sample a subset of in-stock results shown to users and verify against the warehouse system. A discrepancy rate above 2% triggers investigation into the streaming pipeline lag and the Redis inventory map update frequency.
