# Design a Fraud Detection System Powered by LLMs

## Overview

A fraud detection system for financial transactions combines three complementary approaches: a real-time rule engine and ML ensemble that scores each transaction within milliseconds to meet the latency requirement, an LLM layer that generates plain-English explanations for flagged transactions and identifies complex fraud narratives that pattern-based models miss, and a feedback loop that continuously incorporates confirmed fraud cases and false positive corrections to improve all three layers over time. When a transaction arrives, the rule engine runs deterministic checks in microseconds (velocity limits, blacklist lookups, geographic anomalies), the ML ensemble computes a risk score in under 10ms using precomputed feature vectors from the customer's transaction history, and the combined score determines the action: allow, flag for review, or decline. For high-risk flagged transactions, the LLM layer generates an explanation and performs pattern analysis — searching for coordinating signals across accounts, devices, and behavioral sequences that the ML features may have encoded numerically but cannot articulate. The entire automated scoring path stays under 100ms. The LLM analysis, which is richer and slower, happens asynchronously and routes results to fraud analysts for manual review cases.

---

## Requirements

### Functional

The system scores every incoming transaction in under 100ms, returning a risk score, a disposition (allow/flag/decline), and a brief machine-generated reason code. It evaluates transactions against a rule engine covering velocity rules (too many transactions in a time window), behavioral anomalies (transaction at unusual hour, unusual merchant category, unusual amount for this customer), geographic rules (card present in two locations simultaneously), blacklists (known fraudulent merchants, compromised card numbers), and device fingerprint checks. An ML ensemble (gradient boosting + neural network) scores each transaction using a feature vector assembled from the customer's historical transaction patterns. For transactions flagged for human review, an LLM generates a detailed narrative explanation for the fraud analyst, highlighting the specific signals that triggered the flag and patterns across related accounts or devices. A feedback loop ingests analyst decisions (fraud confirmed, false positive, suspicious but allowed) and confirmed fraud chargebacks to retrain models and update rules. False positive rate is tracked as a first-class metric alongside detection rate — a system that flags everything is useless because analysts cannot process the volume.

### Non-Functional

The automated scoring path must complete in under 100ms end-to-end — this is a hard latency requirement because it sits in the payment authorization path. The system must handle burst load during peak shopping hours (Black Friday, holidays) without latency degradation. False positive rates must be kept below 0.5% of transactions (legitimate transactions incorrectly flagged), because false positives frustrate good customers and are directly measurable as declined legitimate sales. The system must provide complete audit trails for every fraud decision to support chargeback dispute processes and regulatory compliance. Model drift must be actively monitored since fraudsters adapt their tactics continuously; a model that worked last quarter may miss new attack patterns this quarter.

---

## High-Level Architecture

```
                    REAL-TIME SCORING PATH (< 100ms)

  Incoming Transaction
            │
            ▼
     API Gateway
   (auth, rate limit)
            │
            ▼
  Transaction Enrichment
 (feature assembly, device,
  geolocation, account state)
            │
       ┌────┴──────────────┐
       ▼                   ▼
  Rule Engine         Feature Store
  (deterministic,      (Redis - precomputed
   microseconds)        customer features)
       │                   │
       └────────┬──────────┘
                ▼
         ML Ensemble
   (gradient boosting + NN)
                │
                ▼
         Score Aggregator
       (combine rule + ML)
                │
                ▼
         Decision Engine
    (allow / flag / decline)
                │
                ▼
    Return decision to issuer
        (< 100ms total)


                    ASYNC LLM ANALYSIS PATH

  Flagged transactions
            │
            ▼
     LLM Analysis Queue
     (SQS / Kafka)
            │
            ▼
   Pattern Analyzer (LLM)
   (narrative, cross-account
    pattern detection)
            │
            ▼
  Fraud Analyst Dashboard
  (review queue + explanations)


                    FEEDBACK LOOP

  Analyst decisions + chargebacks
            │
            ▼
    Feedback Processor
            │
     ┌──────┴──────┐
     ▼             ▼
  Rule Updates   Model Retraining
  (near real-time) (nightly)
```

---

## Key Components

**Transaction Enrichment** is the first step after the gateway receives a transaction. It augments the raw transaction (card number, merchant, amount, timestamp, device ID, IP address) with derived context that the scoring models need: the customer's 30-day transaction velocity, their typical spending patterns by merchant category and time of day, the device's history, geolocation of the IP versus the billing address, whether this merchant has had recent fraud activity, and the account's current alert state. This enrichment is where latency is most vulnerable — if it requires synchronous database calls on the critical path, it can easily blow the 100ms budget. The solution is a feature store with precomputed vectors in Redis that are updated incrementally as transactions complete.

**Feature Store (Redis)** holds precomputed customer feature vectors that are updated asynchronously after each transaction. A customer feature vector might include: average transaction amount over 7/30/90 days, variance of transaction amounts, most frequent merchant categories, typical transaction hours, average number of transactions per day, last known device ID and IP, geographic centroid of transactions. Assembling these features from scratch for each transaction would require scanning the customer's entire history — too slow for the critical path. Instead, features are updated incrementally (a running average is updated by one computation, not a full scan) and stored in Redis for sub-millisecond reads. When a new transaction arrives, the feature vector is loaded from Redis and the current transaction's features are computed relative to the stored baseline.

**Rule Engine** runs deterministic, auditable checks in microseconds. Rules are evaluated in priority order and short-circuit on high-confidence blocks (if the card is on the confirmed stolen card blacklist, decline immediately without running ML). Common rules include: transaction velocity (more than X transactions in Y minutes from this card), impossible geography (same card used in New York and London within 2 hours), new device + new country + high amount (a risky combination), transaction amount exactly matching a known fraud pattern amount, and merchant category mismatch (cardholder has never transacted in this category, amount is very high). Rules are stored in a rule library in PostgreSQL and hot-loaded into the rule engine's memory so rule updates don't require a deployment.

**ML Ensemble** consists of two models whose scores are combined: a gradient boosting model (XGBoost or LightGBM) that is strong on tabular transaction features and fast at inference, and a sequence neural network (LSTM or Transformer-based) that captures temporal patterns in the customer's recent transaction history — detecting the "account takeover preparation" pattern where a fraudster makes a series of small test transactions before a large one. The two models' outputs are combined via a calibrated ensemble weight tuned to maximize detection rate at a fixed false positive budget. The ensemble runs in under 10ms for a single transaction.

**LLM Analysis Layer** runs asynchronously for flagged transactions. It receives the transaction details, the customer's recent history, similar flagged transactions from the same device or IP range, and any cross-account signals. It generates a narrative explanation: "This transaction shows characteristics of a card-not-present fraud pattern. The IP address is associated with three other flagged transactions in the past 48 hours. The amount ($847.23) is atypical for this cardholder who has a median transaction of $32. The merchant is a high-risk category with elevated chargeback rates this month." This explanation is attached to the fraud analyst review queue item. The LLM also performs pattern analysis across flagged transactions to surface coordinated fraud rings — multiple accounts showing similar behavioral patterns often indicate organized fraud.

**Feedback Processor** is the learning loop that keeps the system from degrading over time. It receives three input streams: confirmed fraud chargebacks (the transaction was fraudulent — the model should have caught this), analyst decisions on manual review items (this was a false positive — the model over-flagged), and model accuracy labels from batch processing of resolved cases. These inputs update the feature store for affected customers, trigger rule effectiveness evaluation, and feed labeled data into the nightly model retraining pipeline.

---

## Data Flow

**Real-time scoring path:**
1. Payment authorization request arrives from the card network (Visa, Mastercard) or payment processor
2. The API gateway validates the request format and applies concurrency limits
3. Transaction Enrichment pulls the customer feature vector from Redis (sub-millisecond) and computes transaction-level features
4. The Rule Engine evaluates deterministic rules in priority order, producing a rule score and any triggered rule IDs
5. If a hard-block rule triggers (stolen card, blacklisted merchant), the transaction is immediately declined without running ML
6. Otherwise, the ML Ensemble scores the transaction against the feature vector, producing a continuous risk score (0.0–1.0)
7. The Score Aggregator combines the rule score and ML score using weighted combination into a final risk score
8. The Decision Engine applies the risk score against configurable thresholds: above 0.85 is decline, 0.5–0.85 is flag for review, below 0.5 is allow
9. The decision (allow/flag/decline), risk score, and triggered rule IDs are returned to the caller within 100ms
10. The transaction and scoring metadata are written to the transaction database asynchronously (not on the critical path)

**LLM analysis path (async, for flagged transactions):**
1. Flagged transaction is published to the LLM Analysis Queue
2. The LLM Analysis Worker dequeues the transaction and fetches full context: recent transaction history, related accounts (same device, IP, email), recent fraud patterns in the same geography and merchant category
3. The LLM generates a fraud narrative and pattern analysis
4. The analysis result is stored and attached to the manual review queue item in the Fraud Analyst Dashboard
5. If the LLM detects a coordinated fraud ring pattern (multiple accounts flagged with similar signatures), an alert is escalated to the fraud investigations team

**Feedback loop:**
1. Confirmed fraud chargeback arrives from the card network
2. The Feedback Processor updates the customer's fraud label in the training database
3. The false positive flag (analyst marked as legitimate) updates the model calibration data
4. Nightly model retraining runs using the accumulated labeled data from the past 30 days
5. The new model version is validated against a holdout set before being promoted to production
6. Rule effectiveness metrics are updated: rules with high false positive rates and low true positive rates are candidates for tuning

---

## Workflow Orchestration

The real-time scoring path cannot use a traditional workflow orchestration tool — Airflow and Prefect are designed for batch pipelines, not microsecond-latency scoring. Instead, the scoring path is a linear in-process pipeline: enrichment → rules → ML → aggregation → decision. Each step is a function call, not an inter-service call, to minimize latency. The entire pipeline runs within a single API server process. The only async behavior is the write to the transaction database, which is fired-and-forgotten after the decision is returned.

The LLM analysis path, which is decoupled from the real-time path, uses Kafka as the message queue. Kafka is chosen over SQS here because the fraud investigation use case benefits from Kafka's log-retention semantics — analysts can replay the event stream for a time window to re-analyze transactions with updated context, or to run a new pattern detection model over historical flagged transactions. Consumer groups allow both the LLM analyst explanation worker and the pattern detection worker to process the same events independently.

The nightly model retraining pipeline is orchestrated by Prefect or Airflow: pull labeled data from the feedback database, join with the transaction feature store, train XGBoost and the sequence model, validate against holdout, run A/B comparison with the production model, promote if quality improves, alert and roll back if it regresses. This pipeline needs human-approval gate for model promotion in production — the output of the automated pipeline is a candidate model with validation metrics, and a human fraud scientist approves the promotion rather than having it happen fully automatically.

---

## Database Design

The system requires five storage layers, each serving a different part of the transaction lifecycle.

**Feature Store — Redis** is the most latency-critical store in the system. It holds precomputed customer feature vectors that the ML model needs to score each transaction. Redis provides sub-millisecond reads that are essential for keeping the scoring path under 100ms. Feature vectors are structured as Redis hashes: one key per customer, with fields for each feature (avg_30d_amount, transaction_count_7d, last_device_id, geographic_centroid, etc.). Features are updated incrementally after each transaction completes using Lua scripts for atomic multi-field updates. The feature store also holds blacklists as Redis Sets for O(1) membership checks and velocity counters as Redis counters with sliding window TTLs. TTLs on velocity counters match the velocity rule window (e.g., a counter for "transactions in the last 5 minutes" has a 5-minute TTL, with each increment resetting the TTL or using a sorted set with timestamp-based cleanup).

**Transaction Database — PostgreSQL** stores the durable record of every transaction and its scoring outcome. Columns include: transaction ID, card hash (never the raw PAN — card numbers are one-way hashed for storage), merchant, amount, timestamp, risk score, triggered rule IDs, ML model version, decision, fraud label (null until confirmed), and analyst review outcome. This table is the ground truth for model evaluation, audit trails, and chargeback dispute resolution. It is partitioned by month since fraud investigations almost always operate within a recent time window. An index on card hash enables fast per-card history lookup. The table is append-only for completed transactions — updates are only made to the fraud_label and review_outcome columns as feedback arrives.

**Pattern Analysis Store — Cassandra or DynamoDB** handles the wide-row access pattern needed for cross-account and cross-device fraud ring detection. When the LLM pattern analyzer wants to find all transactions associated with a given IP range in the past 48 hours, or all accounts that have transacted at a specific merchant in the past week, it needs to look up these associations quickly. The access pattern is "give me all transaction IDs for IP prefix X in time range T" — exactly the wide-row, time-series query pattern that Cassandra handles efficiently with compound partition keys. A relational database can answer these queries but struggles with them at scale. Cassandra tables are designed around the query pattern: one table partitioned by IP prefix, one by device fingerprint, one by merchant ID, each with a time-ordered clustering key.

**Model Registry — MLflow + S3** stores trained model artifacts (serialized XGBoost and neural network weights), training metadata (training data date range, feature list, hyperparameters), evaluation metrics (precision, recall, F1 by risk threshold, false positive rate, AUC), and deployment history (which model version was in production from when to when). MLflow provides the UI and API for model versioning; S3 stores the binary artifacts. This registry is the single source of truth for what model is running in production and its lineage back to training data.

**Feedback Database — PostgreSQL** stores labeled training examples as they accumulate: confirmed fraud cases (from chargebacks), confirmed legitimate cases (from analyst false positive decisions), and suspicious-but-allowed cases. Each record includes the full feature vector at the time of the transaction (not just the transaction metadata) so retraining can use the exact feature representation the model saw. This is a subtlety that is easy to miss: storing only the transaction metadata and recomputing features at retraining time can produce inconsistencies if the feature computation logic changes.

---

## Caching Strategy

**Customer feature cache (Redis, no TTL — invalidated on update)** is the core of the real-time scoring path. Customer features are not cached with a TTL because they need to reflect the current state of the account. Instead, features are updated atomically every time a transaction completes. The "cache" is really a continuously maintained feature store, not a read-through cache. The atomic update ensures that a high-velocity attack (many transactions in rapid succession) is accurately reflected in the feature vector by the time the third or fourth transaction arrives.

**Blacklist and whitelist cache (Redis Sets, refreshed every 5 minutes)** holds the lists used by the rule engine: confirmed stolen card hashes, high-risk merchant IDs, flagged device fingerprints, and verified legitimate customers (who should have reduced scrutiny). Refreshes happen every 5 minutes via a background job that pulls from PostgreSQL. During the 5-minute window, a newly added blacklist entry may not yet be in the cache — this is an accepted trade-off for the latency benefit of in-memory lookups. Critical high-confidence blacklist entries (known card fraud patterns with active attacks) can be pushed directly to Redis with a publish/subscribe invalidation signal.

**Rule evaluation result cache (Redis, 1-minute TTL)** caches the rule engine output for identical transaction fingerprints. This is a narrow optimization for account-testing attacks where the same fraudster sends many near-identical transactions — the rule evaluation for the second and subsequent transactions is served from cache rather than re-evaluated. Cache key is a hash of the features that influence rule decisions. TTL is 1 minute — short enough to reflect changing velocity counters.

**LLM explanation cache (Redis, 24-hour TTL)** caches generated fraud narratives for specific transaction and context hashes. If the same fraud pattern recurs (same device, same merchant, same amount pattern), the LLM explanation for the second occurrence can reuse the first with only contextual updates. This reduces LLM spend for high-volume fraud patterns that trigger many analyst review items.

---

## Session Management

Fraud detection does not have user sessions in the traditional sense — the scoring path is stateless and transactional. But there are three session-like constructs that need to be managed carefully.

**Fraud analyst sessions:** Analysts who review flagged transactions authenticate via the internal identity provider and receive a JWT with a 4-hour expiry (longer than a typical consumer app because analysts run long review sessions). The JWT carries the analyst's role and team assignment, which determines which fraud queues they can access (credit card fraud vs. account takeover vs. merchant fraud are different specialties). Session activity is logged for compliance — every item an analyst views, approves, or rejects is tied to their session.

**Customer behavioral session tracking:** The system tracks a customer's transactional session — the sequence of transactions from a single device or IP within a time window. This is not an application session; it is a fraud analysis construct. A "session" in this context might be: device first seen at 2:00pm, three low-value transactions between 2:00–2:15pm (testing), then a large transaction at 2:17pm. Detecting this pattern requires remembering the earlier transactions in the same device session. The feature store maintains a "recent_session_transactions" list per device fingerprint in Redis with a 30-minute TTL, storing the last 10 transaction IDs and amounts. The ML model can use this sequence as input to the sequence model component.

**Investigation sessions:** When a fraud analyst opens an investigation into a suspected fraud ring, they create an investigation record in PostgreSQL that groups related transactions, accounts, and devices. This investigation remains open until the analyst closes it, potentially spanning days or weeks. Investigation state is stored in PostgreSQL (not Redis) because it needs to persist long-term and be shared across the analyst team.

---

## Flow Diagrams

### Real-Time Transaction Scoring

```mermaid
flowchart TD
    A([Transaction authorization request]) --> B[API Gateway\nValidate request format\nApply concurrency limit\nExtract card hash + device + IP]
    B --> C{Request valid?}
    C -->|No| D([Return 400 - malformed])
    C -->|Yes| E[Transaction Enrichment\nLoad customer features from Redis\nCompute transaction features\nDevice fingerprint + geolocation]

    E --> F{Customer features\nfound in Redis?}
    F -->|No - new customer| G[Build minimal feature vector\nfrom transaction alone\nHigh uncertainty flag set]
    F -->|Yes| H[Merge historical features\nwith current transaction]
    G --> I
    H --> I

    I[Rule Engine\nEvaluate rules in priority order]
    I --> J{Hard block rule triggered?\ne.g. confirmed stolen card\nblacklisted merchant}
    J -->|Yes| K([Decline immediately\nReturn reason code\nLog to transaction DB async])
    J -->|No| L{Soft rules triggered?}

    L -->|High-risk rule combination\ne.g. new device + new country + high amount| M[Boost risk score\nContinue to ML]
    L -->|No rules triggered| N[Baseline risk from rules = low\nContinue to ML]
    M --> O
    N --> O

    O[ML Ensemble\nXGBoost: tabular features\nLSTM: transaction sequence\nCombine scores - calibrated weights]
    O --> P[Score Aggregator\nCombine rule score + ML score\nFinal risk score: 0.0 to 1.0]

    P --> Q{Risk score threshold}
    Q -->|Score > 0.85| R[Decline\nPublish to LLM queue async\nReturn decline + reason code]
    Q -->|0.5 < Score ≤ 0.85| S[Flag for review\nPublish to LLM queue async\nReturn approve with flag OR step-up auth]
    Q -->|Score ≤ 0.5| T[Approve\nReturn approval]

    R --> U[Log to transaction DB async\nUpdate velocity counters async]
    S --> U
    T --> U
    U --> V([Response returned to caller\nTotal latency target: < 100ms])
```

---

### LLM Fraud Analysis and Feedback Loop

```mermaid
flowchart TD
    A([Flagged transaction from real-time path]) --> B[LLM Analysis Queue\nKafka - retained for 7 days]
    B --> C[LLM Analysis Worker\nDequeue message\nFetch full context]

    C --> D[Context assembly\nCustomer 90-day transaction history\nSame-device transactions\nSame-IP transactions\nMerchant recent fraud rate\nGeographic fraud concentration]

    D --> E[LLM - GPT-4o\nGenerate fraud narrative\nIdentify key risk signals\nAssess coordination pattern]

    E --> F{Pattern suggests\ncoordinated fraud ring?}
    F -->|Yes - multiple accounts\nsame device or IP pattern| G[Cross-account analysis\nQuery Cassandra for related accounts\nLLM: generate ring summary]
    F -->|No - isolated transaction| H[Individual case narrative]

    G --> I[Escalate to fraud\ninvestigations team\nCreate investigation record]
    H --> J[Attach narrative to\nanalyst review queue item]
    I --> J

    J --> K([Fraud analyst reviews item\nin dashboard])
    K --> L{Analyst decision}

    L -->|Confirmed fraud| M[Update transaction label\nfeed to feedback DB\nInitiate chargeback if needed]
    L -->|False positive - legitimate| N[Update transaction label\nFeed negative example to feedback DB\nUpdate customer risk profile - lower score]
    L -->|Suspicious but allow| O[Mark as suspicious\nIncrease monitoring for this account\nFeed weak positive to feedback DB]

    M --> P[Feedback Processor\nNightly model retraining trigger]
    N --> P
    O --> P

    P --> Q[Pull last 30 days labeled data\nFrom feedback DB\nJoin with feature store snapshots]
    Q --> R[Retrain XGBoost + LSTM\nValidate against holdout set\nCompare to production model AUC]

    R --> S{New model better?}
    S -->|Yes - AUC improvement > threshold\n+ false positive rate stable| T[Stage new model version\nHuman approval required\nBlue-green deployment]
    S -->|No improvement| U[Retain current model\nLog evaluation results\nCheck for data quality issues]

    T --> V([Promoted to production\nOld model archived])
```

---

## API Design

The system exposes three distinct API layers: the real-time scoring API (called by payment processors on the critical path), the async analysis API (internal, for LLM and pattern analysis workers), and the analyst-facing management API.

### 1. Real-Time Scoring API

This is the highest-stakes API in the system — it is called synchronously in the payment authorization path.

```
POST /api/v1/score
Body:    {
  transaction_id,          — idempotency key
  card_hash,               — one-way hash of PAN
  merchant_id,
  merchant_category_code,
  amount,
  currency,
  timestamp,
  device_fingerprint?,
  ip_address?,
  billing_zip?,
  is_card_present: bool
}
Returns: {
  transaction_id,
  decision: "approve" | "decline" | "review" | "step_up_auth",
  risk_score: 0.0–1.0,
  reason_codes: ["velocity_exceeded", "new_device_high_amount", ...],
  latency_ms
}
```

The endpoint is synchronous and its latency SLA is 100ms p99. The decision enum includes `step_up_auth` as a fourth option for moderate-risk transactions where step-up authentication (3DS challenge, SMS OTP) is preferred over outright decline or analyst review — this reduces false positives for borderline cases.

**Batch scoring for non-real-time use cases:**

```
POST /api/v1/score/batch
Body:    { transactions: [...], priority: "standard"|"high" }
Returns: 202 Accepted, { batch_id }

GET  /api/v1/score/batch/{batch_id}/results
Returns: { results: [{transaction_id, decision, risk_score, ...}], status }
```

Batch scoring is used for ACH and check transactions that are not in the real-time authorization path, for periodic risk rescoring of existing accounts, and for retrospective analysis of historical transactions.

### 2. Internal Analysis APIs

**LLM Pattern Analysis**

```
POST /internal/v1/analyze/narrative
Body:    { transaction_id, context_window_hours: 96 }
Returns: {
  narrative,
  risk_signals: [{ signal, evidence }],
  coordination_score: 0.0–1.0,
  related_transaction_ids: [...],
  recommended_action: "close_case" | "escalate" | "monitor"
}
```

**Feature Store Management**

```
GET  /internal/v1/features/{customer_id}      — current feature vector
PUT  /internal/v1/features/{customer_id}      — update features after transaction
POST /internal/v1/features/bulk-update        — batch update for model retraining warmup
```

### 3. Analyst Dashboard API

```
GET  /api/v1/review-queue
Query:   { analyst_id?, queue_type, risk_score_min, date_range, status, page }
Returns: { items: [{transaction_id, risk_score, reason_codes, narrative,
                    customer_summary, created_at}], total_count }

POST /api/v1/review-queue/{transaction_id}/decision
Body:    { decision: "confirmed_fraud"|"false_positive"|"suspicious_allow",
           reason?: "...", notes?: "..." }

POST /api/v1/investigations
Body:    { name, transaction_ids[], notes }
Returns: { investigation_id }

GET  /admin/v1/model-performance
Returns: { auc, detection_rate, false_positive_rate, avg_latency_ms, model_version }

PUT  /admin/v1/rules/{rule_id}
Body:    { threshold?, enabled?: bool, action?: "decline"|"flag"|"step_up" }
```

### MCP Server Routing

The fraud pattern analysis tools are exposed as an MCP server for internal security tooling that supports the Model Context Protocol. A security analyst using an LLM-powered investigation tool can call `lookup_transaction_pattern` or `get_fraud_ring_summary` directly through the MCP interface without custom API integrations, enabling ad-hoc investigation workflows.

---

## API Gateway & Load Balancing

The real-time scoring API is the most latency-sensitive endpoint in any payment system. The API gateway for this endpoint is configured for minimal overhead: JWT validation is pre-computed and cached, routing rules are compiled to memory, and the gateway instance is co-located in the same availability zone as the scoring service to minimize network latency. The target is to spend no more than 5ms in gateway overhead on a 100ms SLA.

SSL/TLS uses TLS 1.3 with pre-shared session tickets — returning payment processors skip the full handshake using cached session state. For high-volume integrations (major processors sending thousands of requests per second), HTTP/2 connection multiplexing allows multiple authorization requests to share a single TLS connection. Mutual TLS (mTLS) is required for all callers — payment processors must present client certificates, and the gateway validates them against a pre-authorized issuer list. This is a higher security requirement than user-facing APIs warrant, because the scoring API is called by financial infrastructure.

Rate limiting for the scoring API is implemented differently from consumer APIs. Payment processors are authenticated partners with contractual SLAs, so they are not subject to hard per-request rate limits. Instead, the concurrency control is at the resource level: the scoring service maintains a semaphore-based cap on simultaneous in-flight scoring requests (tied to the number of CPU cores and ML model inference threads). Requests that exceed concurrency are queued for up to 20ms before returning `503 Service Unavailable`. This protects the ML inference pipeline from overload without arbitrarily declining legitimate traffic.

Circuit breakers wrap the feature store Redis reads and the ML model inference. If Redis is unavailable, the circuit opens and the scoring path falls back to rule-engine-only scoring — no ML features, higher false positive rate, but the payment system remains functional. If the ML model inference circuit opens, the same fallback applies. The rule engine is the backstop that keeps the payment system running even when the AI layer is degraded. This asymmetric fallback design means the AI layer enhances detection quality but its availability is not a single point of failure for the payment flow.

DDoS protection is handled at the edge (Cloudflare or AWS Shield) before traffic reaches the gateway, since a volumetric DDoS attack against the scoring API would directly affect payment authorization capacity. Bot detection identifies automated transaction testing attacks (fraudsters probing which card numbers pass) based on request velocity, IP diversity, and transaction pattern regularity — a bot testing cards will show a statistical distribution of transaction amounts and merchants that looks nothing like human behavior.

---

## Key Design Decisions & Trade-offs

**Rule engine + ML ensemble vs. LLM-only scoring.** An LLM could theoretically score transactions end-to-end with human-like reasoning. But LLMs take 500ms–2 seconds to generate a response, which is catastrophically too slow for real-time payment authorization. The architecture separates concerns: the rule engine and ML ensemble handle the sub-100ms scoring requirement with deterministic and statistical methods, and the LLM handles the explainability and complex pattern analysis in an async path where latency is not a constraint. This is not a compromise — LLMs genuinely add more value on explanation and pattern narratives than they would add on raw scoring.

**Precomputed feature vectors over real-time feature computation.** Computing a customer's 30-day transaction history on the fly for each transaction would require a database scan that takes 50–200ms — more than half the total latency budget. Precomputed feature vectors in Redis shift this computation to the post-transaction path (where latency is irrelevant) and give the scoring path sub-millisecond access to the features it needs. The trade-off is that features are slightly stale — they reflect the state as of the previous transaction, not including the current one. For fraud detection this is acceptable; detecting the second suspicious transaction in a sequence is almost as good as detecting the first.

**Nightly batch retraining vs. online learning.** Online learning systems update the model in real time as labels arrive. This sounds appealing but has serious operational risks in fraud detection: a sophisticated adversary who knows the system learns online can craft a feedback loop to manipulate the model (submitting labeled fraud reports to push specific transaction patterns below the detection threshold). Nightly batch retraining with human-gated promotion (a fraud scientist reviews the new model before it goes to production) is slower but safer and more auditable. The lag between new fraud patterns appearing and the retrained model catching them is partially addressed by the rule engine, which can be updated in near real-time without a model retrain.

**False positive rate as an explicit budget constraint.** Many fraud systems optimize purely for detection rate. This produces models that flag aggressively and saddle fraud analyst teams with unworkable review volumes while frustrating legitimate customers with declined transactions. Building false positive rate as an explicit constraint in the model training objective (maximize AUC subject to FPR < 0.5%) forces the system to balance detection quality against operational cost. The threshold parameters per risk band are tunable by the fraud operations team, not hardcoded — different product lines (debit vs. credit, consumer vs. business) have different FPR tolerances.

**Cassandra for cross-account pattern queries.** The fraud ring detection use case requires efficient queries like "find all transactions from devices in IP range X.X.X.* in the past 48 hours." In PostgreSQL this query requires a table scan over millions of rows filtered by time and IP prefix — possible but slow. Cassandra's partition key design allows the IP prefix to be the partition key and time to be the clustering key, making this query a targeted partition read rather than a full table scan. The trade-off is operational complexity of running Cassandra alongside PostgreSQL and the learning curve of its data modeling constraints.

**LLM explanation quality over deterministic reason codes alone.** Machine-generated reason codes ("VELOCITY_EXCEEDED", "NEW_DEVICE") are auditable and fast but opaque to analysts reviewing complex fraud cases. An LLM narrative that synthesizes: "This transaction is part of a probable account takeover. The device fingerprint has been associated with 7 other accounts in the past week. The login pattern 4 hours before this transaction showed typing speed inconsistencies with the account holder's historical behavior," gives an analyst immediately actionable context. The trade-off is the LLM cost and latency for each flagged transaction. At a reasonable flag rate (say 0.5% of transactions), this is manageable.

---

## Failure Modes & Mitigations

**Feature store unavailability.** If Redis is down, the real-time scoring path loses precomputed features and must score using only transaction-level features and rules. Detection quality degrades significantly because many of the most predictive features (velocity, historical patterns) are unavailable. Mitigation: a secondary Redis replica provides read failover. For a brief Redis outage, the scoring path falls back to rules-only mode with a higher false positive rate — it is safer to over-flag than to under-flag during a degraded period. A Redis outage alert fires immediately and is treated as a P1 incident.

**Model drift from adversarial adaptation.** Fraudsters study which transaction patterns get declined and adjust their tactics. If the model's signal for "new device + high amount" becomes well-known in fraud communities, attackers will use established device fingerprints they have previously tested. Mitigation: model performance is monitored per fraud vector (card testing, account takeover, synthetic identity). Declining detection rate on a specific vector while overall metrics look fine is a sign of adversarial adaptation. The feature set must evolve — adding new signals (behavioral biometrics, merchant risk scoring) as old signals are learned by adversaries.

**Label noise in training data.** Not all chargebacks are fraud — some are friendly fraud (customer claims a legitimate charge is fraudulent). Training on chargeback data without cleaning introduces label noise that degrades model calibration. Mitigation: labels from multiple sources are cross-referenced (chargeback plus analyst confirmation carries higher confidence than chargeback alone). Friendly fraud patterns are modeled separately rather than being mixed into the genuine fraud label.

**Flash mob attacks during model update.** If a sophisticated attacker knows the model is retrained nightly, they can concentrate their attack in the hours between the attack pattern appearing and the model update incorporating it. Mitigation: the rule engine can be updated in near real-time (within minutes) when an attack pattern is manually identified, providing a faster response than the nightly retrain cycle. The fraud operations team maintains a process for emergency rule deployment.

**LLM explanation quality degradation.** If the LLM provider updates their model and the explanations become less actionable or start hallucinating signals that aren't in the data, analyst trust in the system erodes. Mitigation: LLM explanations include a factual grounding section that explicitly maps each claim to a specific data point in the transaction context. Analyst feedback on explanation quality is tracked as a metric separate from the fraud decision accuracy.

---

## Scaling Considerations

The real-time scoring service scales horizontally — each scoring server instance is stateless (all state is in Redis and the database), so adding instances directly increases throughput. The ML inference component is the computational bottleneck per instance. Serving the ML models with ONNX Runtime or TorchServe achieves 1–2ms inference time per transaction on CPU, supporting thousands of transactions per second per instance. For Black Friday scale (10x–50x normal transaction volume), auto-scaling based on queue depth and CPU utilization provides burst capacity within 2–3 minutes.

Redis Cluster handles the feature store and blacklist at scale. Velocity counters and customer feature vectors shard naturally across the cluster by customer ID. Read replicas serve the read-heavy feature fetch path. The primary concern at very high scale is Redis write throughput — every completed transaction triggers a feature vector update. Batching feature updates (accumulate 100ms of transactions, then batch-update) reduces write load at the cost of slightly stale features, which is acceptable.

Kafka handles the LLM analysis queue with high durability and replay capability. Consumer groups for the LLM analysis workers scale independently of the real-time scoring path — during a high-fraud-rate period, more LLM analysis workers are added to keep the analyst review queue manageable. The LLM provider's rate limit is the ultimate constraint on how fast flagged transactions can be analyzed; a secondary LLM provider handles overflow.

The nightly model retraining pipeline scales by parallelizing feature computation across a distributed processing cluster (Spark or Dask). As the labeled training dataset grows (more transactions, more feedback), retraining time grows — partitioning by recent data (retraining on the last 90 days rather than all historical data) bounds the training time while keeping the model current.

---

## Tech Stack

**Backend:** Python for the ML and LLM components (scikit-learn, XGBoost, PyTorch for the sequence model, Hugging Face Transformers). Go or Rust for the rule engine and scoring service gateway — the rule evaluation loop is performance-critical and benefits from a compiled language rather than Python's GIL constraints. The rule engine can process hundreds of thousands of rules per second in Go with simple in-memory data structures.

**ML:** XGBoost for the gradient boosting ensemble component (fast inference, well-understood, excellent tabular performance). PyTorch LSTM or a lightweight Transformer for the sequence model. ONNX Runtime for serving both models in production (cross-language, optimized for CPU inference). MLflow for model registry and experiment tracking.

**LLM:** GPT-4o for fraud narrative generation (strong reasoning, consistent structured output). The LLM prompt includes explicit grounding instructions and a structured output schema so explanations always include evidence citations.

**Storage:** Redis Cluster for the feature store, blacklists, and velocity counters. PostgreSQL for the transaction record, feedback database, and rule library. Cassandra for cross-account pattern analysis queries. S3 + MLflow for model artifacts.

**Message queue:** Kafka for the LLM analysis queue and the feedback event stream (replay-capable, durable, high-throughput). SQS for simpler async tasks within the feedback processor.

**Infrastructure:** Kubernetes for service orchestration. Deployed in multiple availability zones for high availability. Auto-scaling groups for the real-time scoring service and LLM analysis workers.

---

## Cost Considerations

The LLM analysis cost is the largest variable cost driver. At a 0.5% flag rate on 1 million daily transactions, that is 5,000 flagged transactions per day requiring LLM analysis. Each analysis call uses roughly 3,000–5,000 input tokens (transaction context, history, pattern data) and generates 400–700 tokens of narrative. At GPT-4o pricing, that is $0.03–$0.05 per analysis, or $150–$250/day for LLM analysis. The LLM explanation cache reduces this for recurring patterns. Routing clear-cut fraud cases (very high risk score, well-known pattern) to GPT-4o mini for a cheaper explanation reduces cost without losing quality for the simple cases.

The ML model inference cost is negligible — running XGBoost and a small LSTM on CPU costs a fraction of a cent per thousand transactions and runs on commodity compute. This is a major reason to keep the real-time scoring path entirely within the rule engine + ML ensemble and reserve the LLM for async analysis.

Feature store (Redis) infrastructure cost scales with customer base size. At 10 million customers with feature vectors of ~50 float32 fields each, the feature store requires roughly 2GB of Redis memory — modest by modern standards. Velocity counters add another few GB. A single Redis Cluster handles this at low cost.

---

## Monitoring & Observability

**Detection rate and false positive rate** are the two headline metrics and need to be tracked in near real-time, not just via nightly reports. Detection rate is measured against confirmed fraud chargebacks (transactions that were approved but turned out to be fraud — these are the misses). False positive rate is measured against analyst false positive decisions. Both rates should be segmented by fraud type, customer segment, and merchant category. A sudden drop in detection rate for a specific fraud vector often means an adversarial adaptation is happening.

**Scoring latency breakdown** tracks every stage of the real-time path: feature store read latency, rule engine evaluation latency, ML inference latency, and total end-to-end latency. Alert on p99 latency exceeding 90ms (leaving a 10ms buffer before the 100ms SLA). Latency spikes in the feature store read latency are the most common cause of SLA breaches and indicate Redis contention.

**Model calibration monitoring** checks whether the model's risk scores are actually predictive — a risk score of 0.7 should correspond to roughly 70% of those transactions eventually being confirmed as fraud. Calibration drift (the model becomes overconfident or underconfident) is detected by comparing scored distributions against eventual labels on a weekly basis.

**Analyst queue health** tracks queue depth (how many items are waiting for analyst review), time-to-review (how long flagged items sit before an analyst touches them), and analyst throughput (items reviewed per analyst per hour). A growing queue depth with insufficient analyst capacity either means the flag rate is too high (false positive rate needs to come down) or analyst headcount needs to grow. LLM explanation quality is tracked via analyst satisfaction scores — analysts can rate the explanation quality on a 1–5 scale, providing feedback for prompt iteration.

**Feedback loop health** monitors the pipeline that feeds labeled examples back into retraining. Track: chargeback ingestion latency, analyst label volume per day, label distribution (ratio of fraud to legitimate in labeled data), and retraining pipeline success/failure rate. A broken feedback loop means the model stops learning from new fraud patterns even while the data is accumulating — catching this requires explicit pipeline health metrics rather than just outcome metrics.
