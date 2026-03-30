# Design an AI Dynamic Pricing Engine

## Overview

An AI dynamic pricing engine continuously adjusts product prices in response to demand signals, competitor price changes, inventory levels, and elasticity estimates — while enforcing business guardrails that prevent prices from going below margin floors or above customer trust ceilings. When a user lands on a product page or initiates checkout, the engine returns a price recommendation within 50 milliseconds based on pre-computed signals and cached model outputs; this is the latency requirement that shapes the entire architecture. The system runs two parallel processes: an online serving layer that returns prices in real time from a cache and feature store, and an offline modeling pipeline that updates demand forecasts, retrains elasticity models, monitors competitor prices, and runs A/B tests on pricing strategies. The pricing logic is never a black box to the business — every price recommendation is accompanied by an explanation (demand index high, competitor 12% above, inventory 83% full) that business stakeholders can review, and any price change requires implicit approval via the guardrail system before it goes live.

---

## Requirements

### Functional

The system computes price recommendations for individual SKUs in response to real-time demand signals, inventory levels, competitor prices, time-of-day and day-of-week patterns, and user segment characteristics. Prices update at configurable intervals — some categories need per-minute updates (airline seats, hotel rooms) while others update hourly or daily (apparel, consumer electronics). The system enforces floor prices (minimum margin requirements) and ceiling prices (maximum price relative to MSRP or competitor prices) as hard constraints that no model output can override. An A/B testing framework allows different pricing strategies to be tested across product or user cohorts, with statistical significance computed automatically and a kill switch to revert bad experiments immediately. Prices sync with the inventory management system so stock-outs and near-stock-out states factor into pricing (scarcity pricing). An explainability layer provides business stakeholders with human-readable justifications for every price recommendation. Historical pricing decisions, outcomes (did the price result in a conversion or an abandonment?), and competitive context are stored for model retraining and audit.

### Non-Functional

Price retrieval at checkout must be under 50 milliseconds — this is the hard latency requirement that shapes the serving layer architecture. Price computation (the modeling pipeline that generates new recommendations) runs offline and doesn't need to be fast, but its output must be available in the serving layer before the next price update window. The system must handle tens of thousands of concurrent price lookups per second during peak shopping periods (Black Friday, holiday sales events). Price updates must be atomic — a user should never see a price mid-update, and all instances of the serving layer should see the same current price within a 100ms window of the update being pushed. The audit trail for every price served must be stored — regulatory compliance in some jurisdictions and business accountability both require knowing exactly what price was shown to which user at what time.

---

## High-Level Architecture

The system has two distinct halves that operate independently: an **offline modeling pipeline** that computes price recommendations on a scheduled basis, and an **online serving layer** that returns prices in real time with sub-50ms latency.

```
                        OFFLINE MODELING PIPELINE

  Data Sources:
  - Transaction DB (historical sales)
  - Competitor price feeds (crawlers/APIs)
  - Inventory system (stock levels)
  - Web analytics (demand signals, page views)
            │
            ▼
     Feature Engineering Pipeline
   (demand index, elasticity features,
    competitor relative price,
    inventory scarcity score)
            │
            ▼
   ┌────────┼──────────────┐
   ▼        ▼              ▼
Demand   Elasticity    Competitor
Forecast  Model        Price Monitor
Pipeline  (per-SKU)    (continuous)
   │        │              │
   └────────┴──────────────┘
            │
            ▼
   Price Recommendation Engine
  (combine signals + guardrails +
   A/B experiment logic)
            │
            ▼
   Price Recommendation Cache
   (Redis: per-SKU recommended prices
    with guardrail-applied values)


                        ONLINE SERVING LAYER

  User request (product page / checkout)
            │
            ▼
     Price API (sub-50ms target)
            │
            ▼
     Redis Cache lookup
   (pre-computed price for SKU + segment)
            │
            ▼
     Guardrail enforcement
   (floor/ceiling re-check in serving layer)
            │
            ▼
     Return price + experiment variant
   + explainability summary
```

---

## Key Components

**Demand Forecast Pipeline** uses historical transaction data, current inventory levels, web traffic signals (page views, cart additions, wishlist additions), and temporal features (day of week, time of day, seasonality, proximity to holidays) to produce a demand index for each SKU: a normalized score from 0 to 1 indicating how hot demand is right now relative to baseline. The pipeline runs on a 15-minute cycle for high-velocity SKUs and hourly for slow-moving inventory. Facebook Prophet and XGBoost are the workhorses here — Prophet handles the seasonality decomposition cleanly, and XGBoost captures the interaction between demand signals that linear models miss. The demand index is the primary input to the price recommendation, though it's not sufficient alone.

**Elasticity Model** estimates the price sensitivity of demand for each SKU: how much does a 1% price increase reduce conversion rate? Elasticity varies significantly across product categories, price points, and user segments. A consumer paying $12 for a coffee mug is more elastic than a business buying $500 enterprise software seats. The model is trained on historical price experiments and organic price variation data using causal inference techniques (difference-in-differences, propensity score matching) to estimate the true causal effect of price on conversion rather than the correlational signal that naive models would capture. Elasticity estimates are updated weekly using the previous week's conversion and pricing data. Per-SKU elasticity estimates are regularized toward category-level averages to handle the cold-start problem for new SKUs with insufficient price experiment history.

**Competitor Price Monitor** runs a combination of web scrapers and API integrations to collect competitor prices on comparable products in near-real time. Structured product APIs (Amazon Product Advertising API, Walmart's affiliate API) provide clean price feeds for exact product matches. For competitors without APIs, headless browser scrapers (Playwright) collect prices from competitor product pages on a 30-minute polling cycle. The monitor maintains a relative price score for each SKU: how does the current price compare to the median competitor price? This score is a key input to the pricing recommendation — if competitors are 20% above current price, there is headroom for a price increase without risking demand loss to competitors.

**Price Recommendation Engine** synthesizes the demand index, elasticity estimate, competitor relative price, and inventory scarcity signal into a recommended price, then applies the guardrail constraints. The core pricing formula is a constrained optimization: find the price that maximizes expected revenue (price × predicted conversion rate) subject to floor and ceiling constraints. For each SKU, the predicted conversion rate is a function of the recommended price and the elasticity model. The price that maximizes price × conversion_rate is the optimum within the feasible price range. The guardrail application is deterministic and runs in the serving layer as well as in the offline engine — if the model somehow outputs a price outside the guardrails (due to data drift or a bug), the serving layer enforces the constraints as a final safety check before any price is returned to a user.

**A/B Experiment Manager** maintains the current experiment assignments and strategies. Each experiment defines a set of variants (different pricing strategies, different elasticity weightings, different guardrail configurations), the product or user cohort the experiment applies to, the traffic split, and the success metrics (revenue per visitor, conversion rate, average order value). The experiment manager assigns users to variants on their first request and maintains that assignment consistently (a user should always see the same price strategy within an experiment). Experiment results are computed as running statistical tests (Bayesian A/B testing with Thompson sampling for adaptive traffic allocation) that update continuously as new data arrives.

---

## Data Flow

1. Every 15 minutes (for high-velocity SKUs), the demand forecast pipeline runs, reading recent transaction data, current inventory levels, and web analytics signals from their respective source systems.
2. The elasticity model applies the latest per-SKU elasticity estimates (updated weekly) alongside the demand index to compute price sensitivity-adjusted demand.
3. The competitor price monitor writes the latest competitor price observations to the feature store (updated every 30 minutes via scraping, more frequently for categories with live API feeds).
4. The price recommendation engine reads the assembled feature vector for each SKU (demand index, elasticity, competitor relative price, inventory scarcity) from the feature store, runs the optimization, applies the guardrails, and writes the recommended price to the Redis price cache.
5. When a user requests a price (on a product page load or at checkout), the price API reads the pre-computed price from Redis, re-applies the floor/ceiling guardrails as a safety check, applies the user's experiment variant if applicable, and returns the price along with an explainability payload.
6. The served price, the user's session context (segment, experiment variant), and the timestamp are logged to Kafka for downstream analytics.
7. When the user converts (purchases) or abandons, the outcome event is published to Kafka. The outcome is joined with the price event in the data warehouse (Redshift or BigQuery) for elasticity model retraining and A/B test analysis.
8. The inventory system pushes stock level changes to the feature store via a webhook. If a SKU reaches a scarcity threshold (under 10% of initial stock remaining), the scarcity signal triggers a priority re-run of the price recommendation for that SKU without waiting for the next scheduled cycle.

---

## Workflow Orchestration

The offline modeling pipeline runs on a schedule, but different components run at different frequencies and have complex dependencies on each other. Prefect or Airflow is the right tool here: the demand forecast task runs every 15 minutes per product category, the elasticity model retraining runs weekly on Sundays when compute resources are less contested, the competitor price collection runs continuously as a streaming service with results aggregated into the feature store every 30 minutes, and the price recommendation computation runs every 15 minutes after the demand forecast task completes.

The dependency management matters: the price recommendation engine cannot run until the demand forecast for the current window is complete, but it doesn't need to wait for the elasticity model update (which runs weekly) or the competitor price update (which runs on its own 30-minute cycle). Prefect's task dependency graph handles this: the recommendation task depends on the demand forecast task (same 15-minute window) and reads the latest available values from the feature store for elasticity and competitor prices without waiting for those to update.

The A/B testing framework introduces an additional orchestration concern: experiments have a minimum runtime before results are valid (at least one week for weekly-seasonal products), and stopping an experiment early on early positive results inflates false positive rates. The experiment manager runs a daily job that evaluates experiment maturity (has it collected enough samples? has it run long enough?), computes stopping criteria (Bayesian credible intervals on the relative improvement), and either extends the experiment, declares a winner, or triggers a rollback if the variant is performing significantly worse than control.

---

## Database Design

The pricing engine has distinct storage needs across multiple time horizons and access patterns, and the right database choice differs dramatically for real-time serving versus offline analytics.

**Redis** is the heart of the real-time serving layer. The price recommendation cache stores the current recommended price, the guardrail-applied final price, the explainability payload, and the experiment variant assignment for every SKU. Redis is the only database that can reliably serve price lookups in under 5ms, which is necessary to stay within the 50ms total budget that also includes network, application logic, and competitor fallback time. The cache is pre-populated by the offline modeling pipeline rather than on demand — there are no cache misses in the hot path (if a SKU doesn't have a pre-computed price in Redis, the serving layer falls back to the floor price rather than computing on the fly). Redis Cluster with read replicas handles the serving throughput at peak load. Price updates are written to the primary Redis node and replicated to read replicas — replication lag of under 100ms meets the consistency requirement.

**PostgreSQL** stores the authoritative records for guardrails, experiment configurations, pricing rules, and the audit log. The guardrail table holds floor prices and ceiling prices per SKU (or per category, with SKU-level overrides), along with the business justification for each constraint and the approver who set it. Guardrail records are versioned and append-only — when a floor price changes, the old record is preserved with its effective dates so the system can reconstruct what guardrail was in effect at any historical timestamp. This is essential for audit purposes: if a competitor files a predatory pricing complaint, you need to prove that your floor price prevents below-cost selling. Experiment configurations (variant definitions, traffic splits, success metrics) are also in PostgreSQL, because experiments have complex relational structure (an experiment has many variants, each variant has many metric targets, some experiments have dependencies on other experiments).

**Cassandra (or DynamoDB)** handles the high-volume write path for pricing events and outcome logs. Every price served generates a log record: SKU ID, user ID, session ID, experiment variant, recommended price, final price, timestamp, and the context signals used to compute it. At 50,000 price serves per second during peak load, this is hundreds of millions of rows per day — a write volume that PostgreSQL cannot sustain without severe operational complexity. Cassandra's write throughput is effectively unlimited with horizontal scaling. The access pattern is always by (user_id, session_id) for session analysis or by (sku_id, time_range) for pricing performance analysis — both are efficient partition key access patterns. Data older than 90 days is archived to S3 and the Cassandra table is truncated, keeping the operational dataset bounded.

**Feature Store (Redis online + Feast/Hive offline)** manages the feature vectors that the price recommendation engine reads. The online feature store in Redis holds the latest feature values for each SKU: demand_index, elasticity_estimate, competitor_relative_price, inventory_scarcity_score, and a handful of other real-time signals. These are updated by the respective pipeline components as they complete their runs. The offline feature store (materialized to S3, queryable via Hive or Spark) holds the feature history used for model training. Feast, the open-source feature store, manages the synchronization between the online Redis store and the offline historical store, ensuring that the features used in training match the features available at inference time — the classic training-serving skew problem.

**Snowflake / BigQuery (Data Warehouse)** receives the enriched pricing event stream (price served + user context + outcome: converted/abandoned) via Kafka and is the platform for all retrospective analysis: A/B test result computation, elasticity model training data preparation, revenue impact measurement, and competitive pricing trend analysis. The warehouse holds years of pricing history, and the heavy analytical queries (compute conversion rate by price bucket for SKU X over the last 6 months) are offloaded here rather than against the operational databases.

---

## Caching Strategy

The pre-computed price cache in Redis is the caching strategy — it is the serving strategy itself. The entire design is built around the principle that the sub-50ms price serving requirement cannot be met by computing prices on demand; it can only be met by serving pre-computed prices from an in-memory store. The offline modeling pipeline's job is to keep the cache fresh enough that served prices reflect current conditions without the serving layer needing to touch any modeling logic.

Cache freshness is the primary tension in this design. Prices cached 15 minutes ago may not reflect a competitor price change that happened 5 minutes ago. The acceptable staleness depends on the competitive dynamics of the category: for fast-moving categories like consumer electronics where competitors update prices frequently, 15 minutes may be too stale. For stable categories like branded apparel where prices change rarely, an hour of staleness is perfectly acceptable. Per-category cache TTLs allow this to be tuned without changing the architecture.

High-velocity events trigger priority cache invalidation: when inventory crosses a scarcity threshold (under 10% remaining), the competitor price monitor detects a large price move (competitor drops price by more than 10%), or a flash sale or promotion is activated, a cache invalidation event is published to a high-priority channel. The price recommendation engine re-computes the affected SKUs immediately and pushes updated prices to Redis without waiting for the next scheduled cycle. This keeps the cache responsive to market events without requiring continuous recomputation across the full catalog.

The explainability cache is a secondary cache alongside the price cache. The explainability payload (a human-readable string summarizing why this price was recommended) is generated by the offline pipeline alongside the price and stored in Redis as a separate key. Generating the explainability payload for every price lookup on demand would require an LLM call, which is too expensive and too slow. The pre-generated string is retrieved from the Redis cache as part of the same price lookup. The LLM only needs to regenerate the payload when the pricing model's output changes.

---

## Session Management

The pricing engine interacts with users implicitly (serving prices on product pages and at checkout) rather than through a conversational interface. The session management concern is ensuring a user sees consistent prices throughout their shopping session and is correctly assigned to their A/B experiment variant for the duration of their session.

Experiment variant assignment is stored in the user's session. When a user first encounters a product in an active experiment, the experiment manager assigns them to a variant (using deterministic hashing on user_id + experiment_id for logged-in users, or session_id for anonymous users) and writes the assignment to Redis with a 24-hour TTL. All subsequent price lookups for that user in that session read the assignment from Redis and apply the variant's pricing strategy. This ensures a user doesn't see different prices on multiple visits within the same session due to random variant assignment drift.

Anonymous user sessions require a session token (stored in a cookie by the frontend) that proxies for a user ID in the experiment assignment. The session token is passed to the price API on each request and used as the experiment cohort key. If the same anonymous user later authenticates (creates an account or logs in), their anonymous session experiment assignment is migrated to their user ID so pricing remains consistent across the authentication boundary.

The price audit log requires capturing the user identifier (user_id or anonymous session_id), the specific price served, the experiment variant, and the timestamp for every price retrieval. This record is written asynchronously to Cassandra on every price serve — it doesn't block the price response. The audit record is the evidence trail that answers "what price did user X see for product Y at time Z?" — a question that comes up in price guarantee disputes, regulatory audits, and personalization fairness reviews.

---

## Flow Diagrams

### Price Serving (Online Path)

```mermaid
flowchart TD
    A([User requests price\nproduct page / checkout]) --> B[Price API\nValidate request\nExtract: sku_id, user_id, context]
    B --> C[Check experiment assignment\nRedis: user_id + experiment_id]
    C --> D{Experiment assignment\nexists in Redis?}
    D -->|No - first visit| E[Assign variant\nDeterministic hash\nuser_id + experiment_id\nWrite to Redis TTL 24h]
    D -->|Yes| F[Load existing assignment]

    E --> G[Look up pre-computed price\nRedis: sku_id + variant_key]
    F --> G

    G --> H{Price found\nin cache?}
    H -->|Cache miss\nSKU not yet priced| I[Fallback: return floor price\nLog: cache miss for monitoring]
    H -->|Cache hit| J[Load price + explainability payload]

    J --> K[Guardrail re-check\nFloor price enforcement\nCeiling price enforcement]
    K --> L{Price within\nguardrails?}
    L -->|Outside guardrails\nbad cache entry| M[Clamp to nearest guardrail\nLog: guardrail override alert]
    L -->|Within guardrails| N[Assemble response]

    M --> N
    I --> O([Return floor price\nLog miss])

    N --> P[Async: write price audit log\nCassandra: user, sku, price, variant, timestamp]
    N --> Q([Return price response\n{ price, currency, experiment_variant,\nexplainability: string }])
```

---

### Offline Price Update Pipeline

```mermaid
flowchart TD
    A([Scheduled trigger\nevery 15 minutes]) --> B[Demand Forecast Task\nRead: recent transactions\npage views, cart adds\nfor each product category]
    B --> C[Prophet + XGBoost\nCompute demand index\nper SKU: 0.0 to 1.0]

    C --> D[Feature Assembly\nJoin: demand index\nelasticity estimate from feature store\ncompetitor relative price\ninventory scarcity score]

    D --> E[Price Recommendation Engine\nFor each SKU:\nOptimize price = argmax price * conversion_rate(price, elasticity)]

    E --> F[Apply A/B experiment logic\nFor SKUs in active experiments:\napply variant pricing strategy]

    F --> G[Apply guardrails\nFloor price: max(recommended, floor)\nCeiling price: min(recommended, ceiling)]

    G --> H{Price changed from\nlast recommendation?}
    H -->|No change| I[Skip cache update\nLog: stable price]
    H -->|Changed| J[Generate explainability payload\nLLM call: summarize\nprice change rationale\nbased on signal deltas]

    J --> K[Write to Redis\nprice + explainability\nper SKU + variant key]
    I --> K

    K --> L{Scarcity or competitor\nalert triggered?}
    L -->|Yes: high-priority event| M[Immediate invalidation\nfor affected SKUs\nRe-run recommendation now]
    L -->|No| N([Cache updated\nNext run in 15 minutes])

    M --> E
```

---

### Competitor Price Monitoring

```mermaid
flowchart TD
    A([30-minute competitor\nmonitoring cycle]) --> B[Competitor Price Monitor\nFor each tracked SKU:\nfetch competitor prices]

    B --> C{Price source type?}
    C -->|Structured API\nAmazon / Walmart| D[Call product API\nExtract current price]
    C -->|Web scraper needed| E[Playwright headless browser\nNavigate to product URL\nExtract price element]

    D --> F[Normalize price\nHandle currency, units, bundles]
    E --> F

    F --> G[Compute relative price\ncurrent_price / median_competitor_price]
    G --> H{Significant competitor\nprice change detected?\nDelta > 10%}

    H -->|No| I[Update feature store\ncompetitor_relative_price]
    H -->|Yes - large move| J[Publish priority event\nto Kafka: competitor-alerts]

    J --> K[Alert: Pricing team\nSlack notification]
    J --> L[Trigger priority re-computation\nfor affected SKUs]

    I --> M([Feature store updated\nIncorporated in next\nprice recommendation cycle])
    L --> M
```

---

## API Design

The pricing engine has three API layers: the price serving API (sub-50ms, called at checkout), the pricing management API (for business users to configure guardrails and view recommendations), and internal service APIs within the modeling pipeline.

### 1. Price Serving API (Latency-Critical)

This is the only latency-critical external endpoint. Called by the e-commerce frontend on product page load and at checkout initiation. Stateless; every request is independent.

```
GET /api/v1/prices/{sku_id}
Headers: X-User-ID, X-Session-ID, X-User-Segment
Returns: {
  sku_id: "...",
  price: 29.99,
  currency: "USD",
  experiment_variant: "control" | "variant_a" | ...,
  price_valid_until: "2024-03-30T14:15:00Z",  -- TTL for frontend caching
  explainability: "High demand (+32% vs baseline), competitor median 8% above",
  floor_price: 19.99,
  price_type: "dynamic" | "static" | "floor_applied"
}
```

**Batch Price Lookup** is essential for category pages and search results that need prices for many SKUs simultaneously. Rather than N individual requests, the frontend calls this endpoint once:

```
POST /api/v1/prices/batch
Body:    { sku_ids: ["sku1", "sku2", ...], user_id, session_id, user_segment }
Returns: { prices: [{ sku_id, price, experiment_variant, price_valid_until }] }
```

The batch endpoint serves all prices from Redis in a single pipeline call (Redis MGET) — the round-trip cost is the same as a single lookup regardless of the number of SKUs in the batch.

### 2. Pricing Management API (Business Users)

```
GET  /api/v1/guardrails/{sku_id}             — current floor + ceiling for a SKU
PUT  /api/v1/guardrails/{sku_id}             — update floor or ceiling (requires pricing_admin role)
GET  /api/v1/guardrails/overrides            — list all active guardrail overrides

GET  /api/v1/recommendations/{sku_id}        — current recommended price + signals
GET  /api/v1/recommendations/{sku_id}/history — price recommendation history with timestamps
POST /api/v1/recommendations/{sku_id}/override — manually override recommended price (temporary)

GET  /api/v1/experiments                     — list active experiments
POST /api/v1/experiments                     — create new pricing experiment
GET  /api/v1/experiments/{id}/results        — current results: lift, significance, revenue impact
POST /api/v1/experiments/{id}/conclude       — declare winner or kill experiment
```

The guardrail update endpoint requires an approval workflow for changes that widen the feasible pricing range significantly (lowering a floor price by more than 20% or raising a ceiling by more than 30% requires a second approver). This approval workflow is enforced in the API — a PUT that requires approval returns `202 Accepted` with a `pending_approval_id`, and the change is applied only when the approver calls the approval endpoint.

### 3. Internal Service APIs

**Feature Store API**

```
GET  /internal/v1/features/{sku_id}
Returns: {
  demand_index: 0.73,
  elasticity_estimate: -1.4,
  competitor_relative_price: 0.92,
  inventory_scarcity_score: 0.18,
  last_updated: "..."
}

POST /internal/v1/features/{sku_id}          — write updated feature values
```

**Recommendation Engine API**

```
POST /internal/v1/recommend
Body:    { sku_ids: [...], include_explainability: true }
Returns: {
  recommendations: [{
    sku_id, recommended_price, floor_price, ceiling_price,
    final_price, signals_used, explainability
  }]
}
```

### 4. Tool Calling API (Agent Layer)

The LLM-powered business intelligence layer allows pricing analysts to query the system in natural language. MCP server exposes these tools to LLM clients.

```
GET  /mcp/v1/tools                           — tool discovery
POST /mcp/v1/tools/call
```

Available tools include `get_price_history` (retrieve price changes and outcomes for a SKU over a date range), `get_competitor_prices` (competitor price comparison for a SKU with trend), `estimate_revenue_impact` (estimate revenue impact of a guardrail change or pricing strategy shift), `get_experiment_summary` (LLM-summarized experiment results with significance), and `simulate_price` (given a target price, estimate expected conversion rate and revenue impact based on elasticity model).

---

## API Gateway & Load Balancing

The price serving API is the highest-throughput endpoint in the system — 50,000 requests per second during peak is realistic for a large e-commerce platform. The API gateway enforces rate limits per client: the frontend receives high limits (100,000 req/minute for the web client), while third-party integrations (partner APIs, marketplace feeds) receive lower limits (10,000 req/minute) to protect capacity for checkout traffic. Rate limits use token buckets in Redis — the rate limit counter increments atomically and resets on the TTL. At this throughput, the rate limit check itself must be fast: a single Redis INCR call with TTL (using Redis pipelining) adds under 1ms to each request.

JWT validation at the gateway handles the management API. The price serving API is often called without a user JWT (anonymous users on product pages) — in this case, the gateway passes the session ID from the request header as a trusted proxy identifier. The serving layer treats both anonymous (session-based) and authenticated (user-based) requests identically, just using different identifiers for experiment assignment.

The load balancer for the price serving API uses least-connections routing — a cache miss (which requires fallback computation) takes longer than a cache hit, so pile-up prevention is important. In practice, cache hit rates should be above 99% (every valid SKU has a pre-computed price in Redis), so the variance in response time is small and round-robin would also work. The serving API instances are intentionally thin (they do very little computation — just a Redis lookup, a guardrail check, and a log write) so even a small pool of instances can handle enormous throughput.

Circuit breakers protect the Redis dependency. If Redis is unavailable, the circuit opens immediately and the serving layer switches to a fallback mode: return the SKU's floor price from a local in-memory cache (loaded from PostgreSQL at startup). This means the business loses dynamic pricing capability but checkout continues working — revenue is more important than optimal pricing during a Redis outage. The local fallback cache is refreshed from PostgreSQL every 5 minutes, so it stays current under normal conditions.

SSL/TLS terminates at the gateway using TLS 1.3. TLS session resumption is critical for the price serving API — browsers and mobile apps make rapid successive price lookups during category browsing, and each would otherwise require a new TLS handshake adding 50ms+ of overhead. With session resumption, the TLS overhead after the first request is effectively zero. Internal service communication uses HTTP within the VPC (no overhead from TLS termination in the hot path). The management API uses mTLS for the internal service calls between the recommendation engine and the feature store, enforced by Istio, preventing lateral movement if any internal service is compromised.

---

## Key Design Decisions & Trade-offs

**Pre-computed prices vs on-demand computation.** The 50ms serving latency requirement makes on-demand price computation infeasible — even a fast model inference call takes 20-50ms alone, leaving no budget for Redis lookup, network transit, or application logic. Pre-computing prices for all SKUs in the offline pipeline and serving from Redis is the only viable architecture at this latency requirement. The trade-off is price staleness: a price computed 14 minutes ago may not reflect a competitor's price change from 2 minutes ago. Accepting this staleness (with priority re-computation for significant market events) is the right trade-off for the latency requirement.

**Per-SKU elasticity models vs global models.** Training a separate elasticity model per SKU produces more accurate estimates for high-volume products with rich pricing experiment history, but suffers from cold-start problems for new products and low-volume SKUs with sparse data. The right architecture uses a hierarchical model: per-SKU estimates for products with sufficient data, regularized toward category-level elasticity for products with sparse data. This gives you the best of both worlds — personalized estimates where data supports it, and sensible defaults where it doesn't.

**Causal vs correlational elasticity estimation.** Naive regression of conversion rate on price gives a correlational estimate that conflates price elasticity with confounders (high-demand periods often have both high prices and high conversion rates, which makes prices appear to increase conversion in a correlational model). The system must use causal inference methods — exploiting A/B price experiments and discontinuities in pricing (when a price changes due to a rule change rather than demand signals) to estimate the true causal effect. This requires more sophisticated modeling but produces elasticity estimates that can be trusted for pricing decisions.

**Guardrail enforcement: offline only vs serving layer re-check.** Applying guardrails only in the offline pipeline (and trusting the cache to always contain compliant prices) is simpler, but a bug in the caching pipeline could write an out-of-guardrail price to Redis. Applying guardrails in the serving layer as a final check adds ~1ms of computation but provides a hard safety guarantee — no matter what is in the cache, the serving layer will never return a price outside the configured guardrails. Given the business and legal consequences of serving below-cost prices (predatory pricing claims) or above-ceiling prices (consumer trust and regulatory exposure), the serving-layer re-check is worth the 1ms overhead.

**A/B testing at user level vs session level.** User-level assignment (a logged-in user is always in the same variant) produces cleaner experiment results for registered users but is unavailable for anonymous users. Session-level assignment (deterministic hash on session ID) works for both, but anonymous users in different sessions are in different variants, which introduces noise if the same person shops anonymously in multiple sessions during the experiment. For the purposes of pricing experiments, the recommendation is user-level assignment for logged-in users and session-level assignment for anonymous users with a minimum session duration filter (sessions under 2 minutes are excluded from analysis to remove bots and accidental visits).

**Explainability: pre-generated vs on-demand LLM.** Generating a human-readable explanation of each price recommendation could be done on demand at serving time by calling an LLM. But this would add 500ms-1 second to every price request — completely incompatible with the 50ms SLA. Pre-generating explanations in the offline pipeline (where latency doesn't matter) and caching them alongside the price in Redis adds zero latency to the serving path. The explanation updates whenever the price recommendation changes. The only downside is that explanations may be slightly stale if market conditions change between pipeline runs, but they accurately describe the signals that drove the current cached price, which is what matters.

---

## Failure Modes & Mitigations

**Redis failure (serving layer loses access to price cache).** This is the most critical failure mode — without Redis, the price serving API cannot function. The mitigation is a fallback to floor prices from an in-memory local cache loaded from PostgreSQL at startup. Floor prices are stable (they change rarely), so a local in-memory cache that's refreshed every 5 minutes is sufficiently fresh. The business impact is losing dynamic pricing capability (prices revert to floor prices) but checkout continues working. Alert immediately on Redis cluster health and auto-scale the Redis cluster before hitting memory limits.

**Guardrail misconfiguration.** If a floor price is set incorrectly (too low, allowing below-cost pricing) or a ceiling price is set too high (allowing prices that damage customer trust), the system will dutifully apply the misconfigured guardrails. Mitigations: require a second approver for guardrail changes beyond a threshold magnitude, audit guardrail changes in a dedicated log reviewed daily by pricing operations, and run a daily job that flags any SKUs where the current price is within 5% of the floor (indicating the floor might be too close to the optimal price) or ceiling (indicating the ceiling might be binding unnecessarily).

**Demand spike not captured by 15-minute forecast cycle.** A viral social media post, a flash sale from a competitor, or a sudden news event can spike demand for a specific SKU in minutes, not the 15-minute forecast cycle. The mitigation is real-time web analytics signals (page view rate, add-to-cart rate) that are written to the feature store on a 1-minute cadence. These signals are available to the price recommendation engine between full demand forecast runs. A 5x spike in page views for a SKU triggers a priority re-computation without waiting for the next scheduled cycle.

**Competitor scraper failure.** Web scrapers are brittle — competitor websites change their HTML structure, implement bot detection, or add CAPTCHAs. A scraper failure means competitor prices become stale. The mitigation is monitoring scraper success rates per competitor per SKU category, alerting when a competitor's data hasn't been updated in more than 2 hours, and falling back to the last known competitor price with increased uncertainty weighting in the recommendation engine (a stale competitor price should contribute less to the recommendation than a fresh one). Scraper diversity (using both direct scraping and structured API feeds where available) reduces the risk of a single point of scraper failure.

**Model drift in elasticity estimates.** Consumer price sensitivity changes over time — economic conditions, competitive landscape changes, and consumer behavior shifts all affect elasticity. An elasticity model trained on 2020 data may produce incorrect estimates in 2025. The mitigation is continuous model monitoring: compare predicted conversion rates from the elasticity model against actual conversion rates for recent price changes. A persistent gap (model predicts 5% conversion rate, actual is 2%) indicates model drift. Trigger automated retraining when the prediction error exceeds a threshold, and alert the pricing team to review whether the elasticity model's training data is still representative of current conditions.

---

## Scaling Considerations

The price serving API scales horizontally with stateless serving instances behind a load balancer. Because all state is in Redis (pre-computed prices) and all serving instances read from the same Redis Cluster, adding serving instances is frictionless. Redis Cluster with read replicas is the critical scaling lever — at 50,000 requests per second, even fast Redis reads add up. Redis read replicas distribute the read load across multiple nodes. The MGET command (used for batch price lookups) pipelines multiple reads into a single round trip regardless of batch size, so category pages that need 50 prices pay the same Redis round-trip cost as a single price lookup.

The offline modeling pipeline scales differently — it's batch/scheduled compute rather than request-serving. Demand forecast computation for 1 million SKUs in a 15-minute window requires parallel processing. Spark or Dask handles the SKU-level parallel computation, distributing the demand feature computation across a cluster of workers. The elasticity model training is a weekly batch job that can run on a large ephemeral Spark cluster (EMR, Dataproc) and terminate after training completes.

Competitor price monitoring at scale (tracking 500,000 SKU-competitor pairs at 30-minute intervals) requires a distributed scraper fleet. The scrapers are stateless workers that pull scraping tasks from a SQS queue and write results to the feature store. Each scraper worker is independently autoscaling. Rotating IP addresses (via a proxy pool) and randomizing scraping patterns are necessary at this scale to avoid bot detection by competitor websites.

The data warehouse (Snowflake or BigQuery) handles the analytical workload for elasticity model training and A/B test analysis. These queries are computationally expensive (joining hundreds of millions of price events with conversion outcomes) but run offline and can tolerate long query times. Snowflake's query concurrency scaling (automatically adding compute clusters when multiple heavy queries run simultaneously) handles the peaks without manual intervention.

---

## Tech Stack

Python is the primary language for the modeling pipeline — scikit-learn, XGBoost, and Prophet are Python-first, and the feature engineering code benefits from the pandas/polars data manipulation ecosystem. The price serving API uses Go or Rust — both handle the extreme throughput requirements more efficiently than Python under concurrency due to Go's goroutine model and Rust's zero-cost abstractions. FastAPI in Python is acceptable if serving throughput is below 10,000 requests per second per instance; for higher throughput, the Go/Rust advantage is real.

The offline pipeline uses Prefect for orchestration (clear task dependency management, retry semantics, monitoring). Spark (PySpark) handles the distributed computation for demand forecasting across large SKU catalogs. XGBoost handles SKU-level demand forecasting. Prophet handles category-level seasonality decomposition. A causal inference library (EconML, CausalML) handles the elasticity estimation.

Redis Cluster (ElastiCache for AWS, Redis Enterprise for more demanding deployments) is the price cache and feature store online layer. Cassandra (managed via Astra DB) handles the pricing event log. PostgreSQL handles guardrails, experiments, and the audit trail. Snowflake is the data warehouse for analytics and model training data. Feast manages the feature store with Redis as the online store and Hive/S3 as the offline store.

The competitor monitoring uses Playwright (Node.js) for headless browser scraping, deployed as a Docker container fleet on Kubernetes with autoscaling. Scrapy is an alternative for structured HTML scraping without JavaScript rendering requirements. Structured product APIs (Amazon, Walmart) are accessed via their respective Python SDK clients.

---

## Cost Considerations

Redis Cluster infrastructure is the largest fixed cost. At 1 million SKUs, storing a price record, experiment assignment, and explainability payload for each SKU in Redis uses approximately 1-2 GB of memory — well within a standard Redis cluster. With read replicas for serving throughput, a 3-primary 6-replica Redis cluster costs approximately $2,000-$5,000 per month depending on instance sizes and region. This is the cost of the sub-50ms SLA.

LLM cost for explainability generation is bounded by the number of SKUs with price changes per recommendation cycle. If 10% of SKUs change price in each 15-minute cycle (100,000 SKUs out of 1 million), and each explainability generation uses 500 tokens, that's 50 million tokens per cycle, 24 cycles per hour — approximately $5 per hour at GPT-4o mini pricing, or $3,600 per month. Using a smaller, cheaper model for explainability (which doesn't need the reasoning capability of GPT-4o, just clear summarization) reduces this cost by 10x. Caching explainability and only regenerating when the price changes (not on every cycle) also helps.

Competitor scraping infrastructure costs depend on the proxy pool used for IP rotation and the cloud infrastructure running the scrapers. Scraperapi and similar proxy-rotation services charge $0.001-$0.005 per request. At 500,000 SKU-competitor pairs checked every 30 minutes, that's 1 million scraper requests per hour — $1,000-$5,000 per hour in proxy costs, which dominates at this scale. Structured product APIs (Amazon's Product Advertising API is free for affiliates) and partnerships with price intelligence vendors (Wiser, Prisync) can replace scraping for major competitors at a fraction of the cost.

---

## Monitoring & Observability

**Price serving latency** is the most critical operational metric. Track p50, p95, and p99 latency for the price serving API at every serving instance. Alert when p99 exceeds 40ms (leaving only 10ms headroom before the SLA breach) and when p50 exceeds 10ms (indicating Redis latency is higher than expected, often a precursor to p99 SLA breaches). Redis cluster latency, cache hit rate, and memory utilization should be correlated with price serving latency so the source of latency increases is immediately apparent.

**Price distribution health** checks that the price recommendations being served are reasonable. Track the distribution of prices per category over time — a sudden shift in the price distribution (all SKUs in a category at floor price, or all at ceiling price) indicates either a modeling problem or a market event worth investigating. Guardrail application rate (what fraction of recommended prices were clamped to floor or ceiling) is a particularly useful signal: a high ceiling clamping rate indicates the model thinks prices should be higher than the ceiling allows, which may warrant reviewing the ceiling configuration.

**Experiment health** requires monitoring both the traffic split (are variants receiving their configured share of traffic?) and the metric convergence (are we seeing enough samples to detect the minimum effect size we care about?). A/B test monitoring dashboards should show the running Bayesian estimate of relative uplift per variant with credible intervals, and alert when a variant shows statistically significant negative performance before the pre-planned minimum experiment duration is reached — early stopping for harm prevention, not for benefit.

**Elasticity model accuracy** is tracked by comparing the model's predicted conversion rates for recent price changes against actual observed conversion rates in the next 24-48 hours. A calibration plot showing predicted vs actual conversion rate by price decile should be reviewed weekly. When the calibration degrades (systematic over-prediction or under-prediction in a price range), it indicates the elasticity model needs retraining on more recent data. Alert when the mean absolute prediction error exceeds a threshold for any product category.

**Revenue impact attribution** measures whether dynamic pricing is actually improving revenue compared to static pricing. The A/B experiment framework provides direct measurement via holdback groups (a control group that receives static prices). But the steady-state measurement (after all experiments conclude and dynamic pricing is fully rolled out) requires a different approach: compare revenue per visitor in the dynamic pricing period against the comparable period in the prior year using a difference-in-differences analysis. Track this as a monthly metric with statistical uncertainty, reviewed by the pricing team and shared with finance stakeholders to justify the system's cost.
