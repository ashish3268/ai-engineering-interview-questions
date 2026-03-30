# Design a Real-Time AI Recommendation System

## Overview

A real-time AI recommendation system delivers personalized content, product, or media recommendations to users within milliseconds of each interaction. The system runs two distinct pipelines: an offline pipeline that trains collaborative filtering and content-based models, builds user and item embedding tables, and precomputes candidate sets for known users; and an online pipeline that responds to live user events — a page view, a click, a purchase, a search — and assembles a ranked list of recommendations in under 100ms. When a user arrives on the platform, the recommendation service retrieves their precomputed candidate set, re-ranks it using fresh real-time signals (what the user was just doing, their current session context), applies business rules (filtering out items the user already purchased, enforcing diversity constraints, respecting ad inventory requirements), and returns a ranked list. The system supports A/B testing across recommendation strategies at the request layer, cold-start handling for new users and new items via content-based fallbacks, and a feature store that bridges offline-trained features with real-time event signals, making both available at serving time without separate infrastructure.

---

## Requirements

### Functional

The system must produce item recommendations for a given user in response to explicit API calls and in response to streaming user events. It must support at least three recommendation surfaces: a homepage feed, a "more like this" panel for item detail pages, and a "customers also bought" surface for the checkout flow. For each surface, it must combine collaborative filtering signals (users with similar behavior liked these items), content-based signals (items with similar attributes to what the user has engaged with), and popularity signals (trending items for this category in the current time window) into a single ranked recommendation list. The system must handle cold-start for new users (no interaction history) and new items (just added to the catalog) without returning empty or purely popularity-based recommendations. It must support A/B testing frameworks so that different recommendation algorithms or model versions can be evaluated against each other with proper traffic splitting and holdout groups. The feature store must expose both batch-computed user features (historical preference embeddings, long-term behavioral signals) and real-time features (current session actions, time of day, current cart contents) to the ranking model at serving time.

### Non-Functional

Recommendation latency must be under 100ms at P99 for the homepage feed and under 50ms for the item detail "more like this" panel (which is called frequently enough to be on the hot path of every product page view). The system must handle tens of thousands of recommendation requests per second during peak traffic. Recommendation freshness must be high enough to reflect user actions within the current session — a user who just added a product to their cart should see recommendations that reflect that action within seconds, not an hour later. The offline training pipeline must support daily model updates at minimum, with the capability to push emergency model updates in under 30 minutes when a model is producing poor recommendations. The A/B testing framework must support proper randomization at the user level so a user consistently sees the same experience across multiple sessions within the same experiment.

---

## High-Level Architecture

```
                    OFFLINE PIPELINE (batch / daily)

  Interaction Logs (S3 / data warehouse)
            │
            ▼
     Feature Engineering
  (user features, item features,
   interaction matrix)
            │
         ┌──┴──┐
         ▼     ▼
   Collab.   Content-
  Filtering   Based
  Training    Training
         │     │
         └──┬──┘
            ▼
    Embedding Tables
  (user vectors, item vectors)
            │
            ▼
    Candidate Generation
  (ANN index per surface)
            │
            ▼
     Feature Store
  (batch features published)


                    ONLINE PIPELINE (real-time)

  User Request / Event (HTTP / Kafka)
            │
            ▼
     API Gateway + A/B Router
  (route to correct experiment arm)
            │
            ▼
  Recommendation Service
            │
      ┌─────┼─────────────┐
      ▼     ▼             ▼
  Feature  Candidate   Real-time
   Store    Retrieval   Event Feed
  Lookup   (ANN index)  (Kafka)
      │     │             │
      └─────┼─────────────┘
            ▼
     Ranking Model
   (score each candidate)
            │
            ▼
    Business Rules Layer
  (filter, diversify, dedup)
            │
            ▼
   Ranked Recommendation List
            │
            ▼
      Cache + Serve
```

---

## Key Components

**Feature Store** is the central infrastructure piece that makes both offline and online recommendation pipelines share the same feature representations. It has two layers: a batch feature store (low-latency reads, updated daily from the offline training pipeline) and a streaming feature store (updated in near-real-time from live user events). The batch layer holds long-horizon user features — historical preference embedding, lifetime interaction count per category, average price sensitivity, preferred device type. The streaming layer holds short-horizon features — actions taken in the current session, items viewed in the last 30 minutes, current cart contents, real-time engagement score. At serving time, the ranking model fetches both from a single API call to the feature store. Without a proper feature store, offline training uses features that are impossible to reproduce at serving time (training-serving skew), which is one of the most common and hardest-to-diagnose failure modes in recommendation systems.

**Candidate Retrieval** generates a set of 200–1,000 candidate items from the full catalog (which may contain millions of items) that are worth considering for a given user. Retrieval uses approximate nearest neighbor (ANN) search over the item embedding space, querying with the user's embedding vector to find the most similar items. ANN search is necessary because exact nearest neighbor search over millions of item vectors is too slow at serving time. The retrieval layer also handles multiple retrieval strategies simultaneously — collaborative filtering retrieval (items liked by similar users), content-based retrieval (items similar to what this user has engaged with), trending retrieval (currently popular items in this user's preferred categories) — and unions them before ranking. The candidate set is intentionally over-retrieved (200–1,000 items) because ranking is much cheaper per item than retrieval and can score a large set quickly.

**Ranking Model** takes the candidate set from retrieval and scores each candidate against the user's current context, producing a final ranking. This is where the nuanced user context is applied — features that are too expensive to use during ANN retrieval (current session behavior, contextual features like time of day and device) are fully incorporated at the ranking stage. The ranking model is typically a gradient-boosted tree (LightGBM, XGBoost) or a neural network (a two-tower model with cross-features) trained on historical click and conversion data. The ranker must complete in under 30ms (leaving budget for the rest of the serving stack) which constrains model complexity — transformer-based models that take 200ms+ per inference are too slow for this use case.

**Kafka Event Bus** is the real-time nervous system connecting user events to the recommendation engine. Every user action — page view, click, add to cart, purchase, dwell time exceeding a threshold — is published as an event to Kafka. Two consumers are subscribed: the real-time feature store updater (which updates the streaming feature layer for that user within seconds of the event) and the A/B test logging consumer (which records which users are in which experiment and what actions they took). Kafka's log compaction ensures that even if a consumer falls behind, it can catch up and process all events in order.

**A/B Testing Framework** is embedded in the API gateway and recommendation service. Every recommendation request is assigned to an experiment arm based on a deterministic hash of the user ID and experiment ID — the same user always sees the same arm within an experiment, ensuring consistent user experience. Experiment configurations are loaded from a feature flag service (LaunchDarkly, or a home-built Redis-backed flag store) and cached locally on the API server. Experiment assignments, request features, recommendation outputs, and downstream conversion events are all logged with the experiment ID and arm, enabling proper causal analysis of experiment outcomes in the data warehouse.

**Cold Start Handler** is a specialized component that activates when there is insufficient interaction history to generate personalized recommendations. For new users (cold start on the user side), the handler returns a combination of platform-trending items in the user's stated preference category (if captured during onboarding) and globally popular items. For new items (cold start on the item side), the handler uses the item's content embedding to find similar existing items and injects the new item into recommendation lists where similar items already appear — seeding early interactions that allow collaborative filtering to take over as engagement accumulates.

---

## Data Flow

**Offline pipeline (runs daily):**
1. Raw interaction logs (clicks, purchases, dwell times, ratings) are aggregated from the data warehouse into a user-item interaction matrix
2. Feature engineering computes user features (category preferences, engagement rate, price range, recency-weighted interaction history) and item features (content embeddings from product descriptions and images, category tags, price tier, historical CTR)
3. The collaborative filtering model (ALS or a two-tower neural model) trains on the interaction matrix and produces user and item embedding vectors
4. The content-based model (trained on item attributes) produces a separate set of item content embeddings
5. ANN indexes are built for each recommendation surface, indexing item vectors optimized for each retrieval strategy
6. Computed features are published to the batch layer of the feature store; embedding tables are published to the model serving layer
7. The new model version goes through an offline evaluation pass (metrics: nDCG, recall@K on a held-out test set) before being promoted to staging

**Online pipeline (per request):**
1. User request arrives at the recommendation API with user ID, surface ID, and context (current item ID for "more like this", current cart for checkout recommendations)
2. The A/B router assigns the request to an experiment arm based on a user-ID hash
3. The feature store is queried in parallel for batch features (user embedding, historical preferences) and streaming features (current session events)
4. The ANN index for the relevant surface is queried with the user's embedding vector plus any context item embeddings, returning 200–500 candidate items
5. The ranking model scores each candidate using the user features, item features, and context features
6. Business rules apply: filter out items the user already purchased, filter out out-of-stock items, enforce category diversity constraints, inject sponsored items at configured positions
7. The final ranked list (typically top 20–50 items) is returned to the caller
8. The request context, candidates considered, and final ranked list are logged asynchronously to Kafka for experiment analysis and model retraining

---

## Workflow Orchestration

The offline training pipeline runs on a daily schedule orchestrated by Apache Airflow. The DAG structure is: data ingestion → feature engineering → model training (collaborative filtering and content-based in parallel) → offline evaluation → index building → feature store update → model version promotion. Each step has retry policies for transient failures (Spark job failures, data quality checks) and alerts on failure to the ML engineering team. The critical path is model training, which for a production collaborative filtering model on hundreds of millions of interactions can take 2–4 hours. Incremental training approaches (training from the prior checkpoint rather than from scratch each day) reduce this to 30–60 minutes on most days.

The real-time feature store update is event-driven, orchestrated by Kafka consumers that process each user event stream in near-real-time. Each consumer maintains a stateful processor (using Flink or a Kafka Streams application) that maintains rolling aggregates — "user X has viewed items in category Y 3 times in the last 30 minutes" — and writes updates to Redis. These processors are horizontally partitioned by user ID so each consumer handles a distinct subset of users without cross-partition coordination. The latency from a user action to the updated feature being available in Redis is typically 1–3 seconds.

The model serving layer is deployed as a stateless service behind a load balancer with blue-green deployment support. A new model version is deployed to the green environment and receives 1% of traffic initially; if offline and online metrics look healthy over 24 hours, it receives progressive traffic increases (5%, 25%, 100%) with automated rollback if latency or quality metrics regress.

---

## Database Design

The system requires six storage layers, each with a specific access pattern that determines the technology choice.

**Feature Store — Redis (streaming layer)** holds the real-time user features that change within a session: session actions (encoded as a compressed event sequence), current cart contents, last N items viewed, current engagement score. Redis is the right choice because these features need sub-millisecond reads at serving time and are written frequently (every user action updates the user's feature row). The data model is a Redis hash per user ID containing JSON-serialized feature values. TTL is set to the session inactivity timeout (30 minutes) so stale session features are automatically evicted.

**Feature Store — PostgreSQL or Bigtable (batch layer)** holds the long-horizon features computed by the offline pipeline: historical preference embeddings, lifetime behavioral statistics, user segmentation labels, and long-term engagement scores. These are updated once per day (more often for premium features) and read at serving time as one component of the full feature set. PostgreSQL handles this well for moderate user counts (under 50 million); Bigtable or DynamoDB is appropriate for hundreds of millions of users where PostgreSQL's row-level locking and connection count limits become constraints.

**Vector Database — Faiss (self-hosted) or Pinecone (managed)** stores the item embedding vectors and serves the ANN candidate retrieval queries. The item index is rebuilt nightly by the offline pipeline and hot-swapped at serving time without downtime. Faiss with an IVF-HNSW index structure is the standard self-hosted choice — it achieves sub-10ms retrieval on indexes of 10–50 million items on a single GPU or large-memory CPU instance. Pinecone or Qdrant are managed alternatives that handle index sharding and serving infrastructure automatically. The item index is namespaced by recommendation surface so that "homepage" and "more like this" use different index configurations tuned for their respective recall requirements.

**PostgreSQL (operational store)** manages the structured operational data: item catalog metadata (item ID, category, price, stock status, content embedding ID), user account data (user ID, account creation date, geographic region, experiment assignments), A/B experiment configurations (experiment ID, arm definitions, traffic allocation), and the recommendation request audit log (user, surface, candidates, final ranking, latency). This data is OLTP — the item catalog is updated frequently as new products are added and stock statuses change, and those updates must be reflected in the recommendation filters within seconds.

**Kafka** is the event streaming layer for the entire system. User interaction events (clicks, views, purchases) flow from the web/app tier to Kafka topics, which are consumed by the real-time feature store updater, the A/B test event logger, and the model training data collector. Kafka's durability and replay capability are critical: if the real-time feature store consumer falls behind or restarts, it replays events from the committed offset and catches up without losing any events.

**Redis (serving cache)** caches the final recommendation lists for anonymous users and recently computed lists for authenticated users. For anonymous users (especially on landing pages), the recommendation is purely popularity-based and can be cached by geographic region and time-of-day bucket with a 5-minute TTL. For authenticated users, the recommendation is personalized and cached with a 1–2 minute TTL — stale enough to serve multiple page views in a session from cache, fresh enough that a purchase immediately affects subsequent recommendations.

---

## Caching Strategy

The **precomputed recommendation cache** is the primary latency lever for the system. For known users who are not currently in a session, a background job precomputes the top-100 recommendation candidates and stores them in Redis. When the user returns, the first page recommendation is served from cache in under 5ms rather than running the full retrieval-and-ranking pipeline. The background precomputation job runs on the top-N most active users (by prior session frequency) and on all users who have had activity in the last 7 days. Cache entries are invalidated on a purchase (the user should not see what they just bought) and on a significant real-time feature update (more than K new session events).

The **candidate retrieval cache** stores ANN query results for popular item embeddings. Many users have similar embeddings (users who have engaged primarily with the same category will have similar vectors), so the ANN retrieval results for common embedding neighborhoods are cached and reused. Cache key is a bucketed embedding vector (the nearest centroid in a k-means index) with a 15-minute TTL. Hit rates on this cache are surprisingly high — 30–50% for platforms with narrow content categories — and each hit saves a 10–20ms ANN index query.

The **item feature cache** in Redis holds item-level features that are expensive to re-fetch from the feature store on every request — content embeddings, category labels, price tier, stock availability. Items in the recommendation candidate sets are pre-fetched in batch at the start of the ranking step and cached in the local process memory for the duration of the request. Popular items (high-traffic products) are warmed in Redis at startup and refreshed every 5 minutes to reflect stock status changes.

What not to cache: conversion-critical features like stock availability and price must never be served stale. A recommendation for an out-of-stock item at the wrong price is a poor user experience and a business problem. These fields are fetched from the item catalog store with a maximum 30-second TTL and refreshed on cache miss — a tradeoff between recommendation freshness and catalog load.

---

## Session Management

The recommendation system uses a lightweight session concept to track within-session user behavior and provide short-horizon context to the ranking model.

When a user opens the platform, the frontend creates a session token and sends it with every recommendation request. The recommendation service maps the session token to a user ID (for authenticated users) or to an anonymous ID (for guests). For authenticated users, the session is loaded from Redis by user ID — the session holds the streaming features accumulated since the user started the current session (page views, clicks, current cart). For anonymous users, the session ID is the primary key and the session is purely ephemeral with a 30-minute TTL.

The streaming feature store is updated on every user action — a Kafka consumer receives the event and writes the updated feature values to the user's Redis session entry within 1–3 seconds. The recommendation service reads the current session features from Redis on every request, ensuring that the ranking model has access to the most recent user actions in the current session. This is what enables "session-aware" recommendations — if the user has been clicking on products in the sports category for the last 10 minutes, the recommendations adapt immediately rather than waiting for the daily batch feature update.

Session data is never stored permanently. Redis TTL handles session expiry (30-minute inactivity window). When a user's session expires, the accumulated session events have already been published to Kafka and will be incorporated into the next offline training run. The long-horizon user features in the batch layer reflect all prior sessions; Redis only needs to hold the current session context.

---

## Flow Diagrams

### Online Recommendation Serving

```mermaid
flowchart TD
    A([User request: GET /recommendations\nuser_id, surface, context]) --> B[API Gateway\nValidate JWT\nExtract user_id]
    B --> C[A/B Router\nDeterministic hash: user_id + experiment_id\nAssign to experiment arm\nLoad arm config from Redis]

    C --> D{User type?}
    D -->|Anonymous / new user| E[Cold Start Handler\nPopularity-based candidates\nby region + category]
    D -->|Known user| F{Precomputed cache hit?\nRedis: user_id + surface}

    F -->|Cache hit < 2 min old| G[Load precomputed candidates\nSkip retrieval step]
    F -->|Cache miss| H[Parallel:\nFeature Store - batch features\n+ Feature Store - streaming features\n+ ANN Retrieval: query item index\nwith user embedding]

    E --> I
    G --> I
    H --> I

    I[Merge candidates\nCollab filtering + content-based\n+ trending items\nDeduplicate: 200-500 candidates]

    I --> J[Ranking Model\nScore each candidate:\nbatch features + streaming features\n+ context features\n+ item features\nTarget: < 30ms]

    J --> K[Business Rules Layer\nFilter: out-of-stock items\nFilter: already-purchased\nFilter: user-excluded categories\nEnforce: category diversity\nInject: sponsored items at positions]

    K --> L{Sufficient candidates after filtering?}
    L -->|< 10 items remain| M[Fallback: inject trending items\nto fill minimum list size]
    L -->|Sufficient| N[Return top-N ranked items\nwith scores and reasoning metadata]

    M --> N

    N --> O[Async: log request to Kafka\nexperiment_id + arm + user_id\ncandidates + final ranking + latency]

    O --> P([Return recommendations to caller])
```

---

### Real-Time Feature Update Flow

```mermaid
flowchart TD
    A([User action: click / view / purchase / cart]) --> B[Frontend / App\nPublish event to Kafka\n{ user_id, action_type, item_id,\n  session_id, timestamp }]

    B --> C[Kafka Topic: user-events]
    C --> D[Flink / Kafka Streams consumer\nPartitioned by user_id]

    D --> E{Action type?}
    E -->|Page view| F[Update: views_this_session++\nUpdate: category_views_last_30m\nUpdate: last_item_viewed = item_id]
    E -->|Click / engagement| G[Update: clicks_this_session++\nUpdate: item_click_history\ncompute engagement score delta]
    E -->|Add to cart| H[Update: current_cart_items\nUpdate: cart_value\nInvalidate precomputed cache]
    E -->|Purchase| I[Update: purchased_items set\nInvalidate precomputed cache\nPublish to training data topic]

    F --> J[Write to Redis\nuser feature hash\nTTL: 30 min sliding]
    G --> J
    H --> J
    I --> J

    J --> K[Kafka consumer commit\nOffset advanced]
    K --> L([Feature available in < 3 seconds\nfrom user action])

    I --> M[Training data collector\nAppend (user, item, action, context)\nto S3 training buffer]
    M --> N([Daily batch training picks up new data])
```

---

### Cold Start Flow

```mermaid
flowchart TD
    A([Recommendation request\nfor new user or new item]) --> B{Cold start type?}

    B -->|New user: no history| C[Check onboarding signals:\nstated preferences\ngeographic region\ndevice type\nreferral source]

    B -->|New item: just added to catalog| D[Compute item content embedding\nfrom description + images\nQuery ANN index: find similar items]

    C --> E{Onboarding signals available?}
    E -->|Stated category preferences| F[Retrieve top trending items\nin stated preference categories\nweight by popularity + recency]
    E -->|No signals at all| G[Return globally trending items\nin user's region\nstratified by category diversity]

    D --> H[Identify users who engaged\nwith similar items recently\nvia ANN lookup on item embedding]
    H --> I[Inject new item into recommendation\nlists for those similar-item engagers\nwith a small exploration boost weight]

    F --> J[Serve cold-start recommendations]
    G --> J
    I --> K[Track early engagement on new item\nonce 50+ interactions: graduate to\nmain collaborative filtering model]

    J --> L([Log cold start path in request\nfor analysis and model improvement])
    K --> L
```

---

## API Design

The system exposes three API layers: an external API for recommendation consumers (the web and app clients), an internal feature store API, and an internal model serving API.

### 1. External Recommendation API

```
GET  /api/v1/recommendations
Query: user_id, surface: "homepage"|"more_like_this"|"checkout",
       context_item_id?: "item_123",
       count?: 20, session_id
Returns: {
  recommendations: [{
    item_id, score, rank,
    retrieval_strategy: "collaborative"|"content"|"trending",
    experiment_arm
  }],
  experiment_id, arm, latency_ms, cached: bool
}

POST /api/v1/events                           — ingest user interaction event
Body:    { user_id, session_id, action_type, item_id, context? }
Returns: { received: true }

GET  /api/v1/recommendations/similar/{item_id}
Query: count?: 10, user_id?
Returns: { similar_items: [{ item_id, similarity_score, basis }] }
```

All endpoints require JWT or API key authentication. The `GET /recommendations` endpoint is the latency-critical path — P99 must be under 100ms. The event ingestion endpoint is fire-and-forget from the client's perspective; the server acknowledges receipt and processes asynchronously.

### 2. Internal Feature Store API

```
POST /internal/v1/features/batch
Body:    { user_ids: ["u1", "u2", ...], feature_set: "batch"|"streaming"|"all" }
Returns: { features: { "u1": { embedding: [...], categories: {...}, session: {...} } } }

POST /internal/v1/features/items/batch
Body:    { item_ids: ["i1", "i2", ...] }
Returns: { features: { "i1": { embedding: [...], category, price_tier, in_stock } } }
```

Batch lookup is critical — fetching features one user at a time would add 100+ Redis round trips for a 200-candidate ranking pass. A single batch call fetches all needed features in one network round trip.

### 3. A/B Experiment API

```
GET  /internal/v1/experiments/assignment
Body:    { user_id, experiment_id }
Returns: { arm: "control"|"treatment_A"|"treatment_B",
           config: { model_version, retrieval_strategy, ranking_weights } }

POST /internal/v1/experiments/metrics
Body:    { experiment_id, arm, user_id, metric: "click"|"purchase"|"dwell_time",
           item_id, timestamp }
Returns: { recorded: true }
```

---

## API Gateway & Load Balancing

The recommendation API is called on nearly every page view, making it among the highest-QPS endpoints in the platform stack. The gateway must handle tens of thousands of requests per second with a latency target under 5ms at the gateway layer itself (leaving the remaining budget for the recommendation service). Kong or Envoy proxy is appropriate here — both support sub-millisecond routing overhead and can handle the JWT validation inline using cached JWKS public keys.

Rate limiting at the gateway is important not because of user-driven abuse (recommendation requests come from the platform's own frontend, not from arbitrary users) but because of traffic amplification during client-side bugs — a JavaScript error that triggers an infinite request loop could otherwise take down the recommendation service. Per-user-ID rate limiting (100 recommendation requests per minute) and per-service-token rate limiting (100,000 requests per minute per service account) protect against both client bugs and misconfigured callers.

The recommendation service instances are stateless (all state is in Redis, Kafka, and the feature store) so any instance can serve any request. Least-connections load balancing is preferred over round-robin because recommendation requests have high variance in duration — a cache hit completes in 5ms while a full ranking pass takes 80ms, and round-robin would overload instances that happen to get a run of cache misses. Consistent hash routing on user ID is worth considering if the precomputed recommendation cache has warm-up overhead — routing the same user to the same instance increases cache locality, though the distributed Redis cache largely eliminates this benefit.

Circuit breakers protect the recommendation service from the ANN index and the feature store. If the ANN index circuit is open, the recommendation service falls back to serving precomputed candidates from Redis without re-ranking — quality is slightly lower but the response is still personalized and fast. If the feature store circuit is open, ranking falls back to collaborative filtering scores only (dropping the real-time session features) — the recommendations are less fresh but still coherent. These degraded modes are preferable to returning errors on every page view.

TLS 1.3 with session resumption is critical for the recommendation API given the very high request rate. Session tickets eliminate handshake overhead for repeated callers (the platform's own services), and with HTTP/2 multiplexing, multiple recommendation requests from the same frontend session share a single TLS connection. The HSTS header is set on all external endpoints.

---

## Key Design Decisions & Trade-offs

**Two-stage retrieve-and-rank vs. single-stage scoring.** Scoring every item in the full catalog (potentially millions of items) against a user's features with a complex ranking model is computationally infeasible at sub-100ms latency. The two-stage architecture — fast ANN retrieval to get 200–500 candidates, then accurate ranking across that small set — is the standard production approach. The trade-off is that items that are not retrieved in the first stage can never appear in the final ranking, so retrieval recall is the binding constraint on overall recommendation quality. The retrieval model and ranking model must be tuned as a system, not independently.

**Collaborative filtering vs. content-based signals.** Collaborative filtering (users who behaved like you also liked X) captures patterns that content-based methods cannot — it can recommend items that a user would not have predicted they would like, enabling serendipitous discovery. Content-based methods (this item is similar to items you have engaged with) are more interpretable, work for cold-start items, and are not subject to the popularity bias that collaborative filtering can exhibit (popular items accumulate more interaction data, which makes them easier to recommend, which makes them more popular). The right production system combines both signals in the ranking model rather than choosing one.

**Personalization vs. popularity trade-off.** Fully personalized recommendations are optimal for engagement but can create filter bubbles and are ineffective for cold-start users. Mixing trending / popular items into the recommendation set serves multiple purposes: it provides safe fallbacks for cold-start, introduces diversity, and ensures that viral or time-sensitive content reaches users who have not explicitly expressed interest in it. The mix ratio (fraction of the ranked list that is trending vs. personalized) is typically tuned by the product team and varies by surface — the checkout "customers also bought" surface can be more personalized, while the homepage benefits from a higher trending mix.

**Online vs. offline feature computation.** Computing all features offline (precomputed nightly) is fast at serving time but produces stale recommendations that don't reflect the user's current session. Computing all features online (computing everything fresh on each request) is accurate but too slow. The feature store with a dual batch + streaming layer is the standard solution — batch features handle the computationally expensive historical aggregates, while the streaming layer handles the session-specific real-time features that change with each click. This hybrid architecture is more complex to maintain but is worth the engineering investment for platforms where session context significantly improves recommendation relevance.

**A/B testing at the user level vs. request level.** Randomizing at the request level (each request independently goes to control or treatment) is simpler but produces noisy experiments because the same user sees inconsistent experiences. Randomizing at the user level (a user is consistently in the same arm for the experiment's duration) produces cleaner statistical estimates of the true effect and gives users a consistent experience. The trade-off is that user-level randomization requires storing experiment assignments, which adds infrastructure complexity. For recommendation experiments, user-level randomization is always the right choice because recommendation quality is a long-horizon outcome — a single-session measurement is too noisy to distinguish signal from variance.

---

## Failure Modes & Mitigations

**Training-serving feature skew.** The offline training pipeline uses features computed one way (batch aggregates from a data warehouse) while the online serving pipeline uses features from the feature store (computed via a different code path). If the two computations differ — different time window, different normalization, different handling of null values — the model sees distribution-shifted features at serving time and its predictions degrade. Mitigation: define all features in a single feature definition library shared by both the offline training job and the online feature store. Audit feature distributions weekly by comparing offline training distributions against online serving distributions.

**Popularity bias amplification.** Recommendation systems tend to amplify popularity — popular items get recommended more, which generates more interactions, which makes them appear even more popular in the training data. Over time this creates a feedback loop that reduces diversity and hurts long-tail item discovery. Mitigation: add an inverse popularity weight to the training data so rare interactions are upweighted relative to popular-item interactions. Monitor long-tail item exposure rate as a health metric — if the fraction of recommendations pointing to the top-1% of items by popularity keeps growing, the bias is getting worse.

**Cold start items never graduating to collaborative filtering.** A new item added to the catalog starts in the cold-start content-based regime and should gradually transition to collaborative filtering as it accumulates interactions. If the cold-start injection mechanism is too conservative (the item gets very few impressions because it appears in few recommendation lists), it never accumulates enough interactions to become part of the main model's training data. Mitigation: explicit exploration budget for new items — a small fraction of every recommendation request deliberately includes one new item from the catalog to ensure cold-start items accumulate interactions at a minimum rate.

**Model regression after daily training update.** The new model trained on yesterday's data may perform worse than the prior model if there was a data quality issue, a training bug, or an anomalous event in the interaction data. Mitigation: automated offline evaluation gating before production promotion. The new model must beat the current production model on nDCG@10 and recall@50 on the held-out test set before it is promoted to any traffic. The deployment is progressive (1% → 5% → 25% → 100%) with automated rollback if online quality metrics (CTR, session length) decline.

**Feature store latency spike.** If Redis latency spikes due to a GC pause, memory pressure, or a connection pool exhaustion, the feature fetch step in the serving pipeline is directly delayed, blowing the 100ms latency budget. Mitigation: the recommendation service maintains a local LRU cache of the most recently fetched user features (a 30-second TTL in-process cache) so a brief Redis spike does not immediately degrade all requests. Precomputed recommendation cache entries remain fully usable during a feature store outage — they are the last line of defense against user-facing latency spikes.

---

## Scaling Considerations

The ANN index is the first component to hit scaling limits as the item catalog grows. A single Faiss index node can hold roughly 50–100 million item vectors in memory, which is sufficient for most platforms. Above this, the index must be sharded — either by item category (each shard holds one category's items, and queries only go to the relevant shards) or by random partition (queries fan out to all shards and merge results). Category-based sharding is preferable because it avoids the fan-out overhead and aligns naturally with how recommendation surfaces are already scoped by category.

The Kafka event bus is the second scaling pressure point. At tens of thousands of active concurrent users each generating multiple events per minute, Kafka topic throughput requirements grow quickly. Kafka scales horizontally by adding partitions to the user-events topic — more partitions allow more Flink or Kafka Streams consumer instances to process events in parallel. Partition count should be set high at topic creation (128 or 256 partitions) because reducing partition count later requires topic recreation.

The recommendation service itself is stateless and scales by adding instances behind the load balancer. The precomputed recommendation cache in Redis is the most effective scaling lever — as cache hit rate grows, each instance handles more requests without adding load to the ANN index or feature store. Profiling the cache hit rate by surface and time-of-day and adjusting TTLs to maximize hit rate during peak hours is a high-ROI optimization.

---

## Tech Stack

Python is the primary language for the offline training pipeline and the recommendation service backends — the ML training libraries (PyTorch for two-tower models, LightGBM for tree-based rankers, Faiss for ANN index building) are all Python-first. FastAPI handles the recommendation serving API. For the highest-QPS deployments where Python's GIL becomes a throughput constraint, Go or Java-based serving layers with the ML model loaded via ONNX runtime (which has first-class Java and Go bindings) eliminate the GIL bottleneck while keeping the training pipeline in Python.

Apache Kafka handles the event bus. Apache Flink or Kafka Streams handles the real-time feature computation consumers. Apache Spark handles the offline batch feature engineering and training data preparation. Apache Airflow orchestrates the daily training pipeline. Faiss (Meta) is the ANN index for self-hosted deployments; Pinecone or Qdrant for managed. Redis Cluster (AWS ElastiCache) handles the serving cache and streaming feature store. PostgreSQL (RDS) handles the operational metadata and item catalog. BigQuery or Snowflake is the data warehouse for interaction logs and experiment analytics.

---

## Cost Considerations

The most expensive components are the ML training infrastructure and the ANN serving infrastructure. Daily model training on a large interaction matrix using Spark on an EMR or Dataproc cluster can cost $200–$500 per training run depending on cluster size. Optimizing cluster configuration (spot instances for the core workers, minimizing the training window by using incremental training from checkpoints) can reduce this to $50–$150 per run.

The ANN index serving infrastructure requires memory-optimized instances. A Faiss index over 50 million item vectors at 1,536 dimensions takes roughly 300GB of memory, requiring a high-memory instance class ($1,500–$3,000/month for dedicated instances). This cost is unavoidable for sub-10ms retrieval — disk-based ANN is orders of magnitude slower. Sharding the index across smaller instances can reduce the per-instance memory requirement at the cost of fan-out complexity.

The real-time feature store in Redis is cost-effective per user because session data is lightweight — a few hundred bytes per active user. At 10 million concurrent active users, the total Redis memory requirement for session features is under 5GB. The Redis cost is dominated by the recommendation cache entries (which can be 1–5KB per user for the precomputed candidate list), putting total Redis memory at 50–100GB for a large platform — manageable on a Redis Cluster.

---

## Monitoring & Observability

The primary quality metrics are **CTR (click-through rate)** and **conversion rate** broken down by recommendation surface, experiment arm, and user segment. A drop in CTR that is not explained by a product change or seasonal effect is a recommendation quality regression and should trigger investigation. Track these metrics with a 24-hour lag (to allow for purchase conversions that happen after a recommendation session) and a 1-hour lag for click-only metrics.

**Candidate retrieval recall** measures whether the ANN retrieval step is returning relevant items — specifically, what fraction of items the user ultimately engaged with were in the retrieved candidate set for that request. Low recall here indicates the ANN index is not aligned with user preferences and the training pipeline needs attention. Alert when retrieval recall drops below 0.7 on the held-out evaluation set.

**Feature freshness** measures the age of the streaming features at serving time — specifically, how many seconds elapsed between the last user event and when those features were available in Redis for the next recommendation request. Alert when P95 feature freshness exceeds 10 seconds; this means the Kafka consumer is lagging and real-time personalization is degrading. Track consumer lag as a Kafka metric directly and alert at 30 seconds of lag.

**Cache hit rate** by surface and time-of-day is a key operational metric. A sudden drop in cache hit rate increases ANN index and feature store load and will drive up serving latency. This can happen when user behavior shifts (a viral event drives a new cohort of users whose precomputed caches have not been warmed) or when a cache TTL configuration was changed inadvertently. Track it hourly and alert when it drops more than 15 percentage points from the rolling 7-day average.
