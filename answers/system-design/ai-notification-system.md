# Design an AI Notification System That Prioritizes Instead of Broadcasting

## Overview

An AI notification system that prioritizes doesn't send every notification the moment it's generated — it acts as an intelligent intermediary that scores each notification against the user's current context, batches low-urgency items, enforces quiet hours, selects the right delivery channel, and learns from user behavior over time to calibrate its scoring model. When a notification is created by any source system (a comment on a document, an alert from a monitoring system, a new message from a colleague), it flows into a scoring pipeline that computes an urgency-relevance-context score in under 50 milliseconds, routes the notification to the appropriate delivery decision (send immediately, batch for later, hold during quiet hours, or suppress), and delivers it through the right channel — push notification, email digest, SMS, or Slack message. The system tracks every delivery and interaction outcome, and that signal feeds back into the model so the system learns each user's actual responsiveness patterns rather than relying solely on static preferences.

---

## Requirements

### Functional

The system accepts notifications from any source service via a simple publish API, then scores and routes each one based on a combination of the notification's intrinsic urgency (is this a production incident or a document comment?), the user's relevance to it (are they the author, the mentioned person, or just subscribed to a channel?), and the user's current context (are they in a meeting, actively using the app, or offline?). Low-priority notifications are batched into digests delivered at configurable intervals rather than one at a time. Quiet hours are enforced per user (with configurable emergency overrides for critical alerts), and notifications that arrive during quiet hours are either held or dropped based on their score. Users can set channel preferences (push vs email vs SMS vs Slack) with fallback rules for when the primary channel is unavailable. The system supports unsubscribe, snooze, and mute controls that are respected immediately. An A/B testing framework allows different notification strategies to be tested across user cohorts, with engagement metrics determining the winning variant.

### Non-Functional

The scoring pipeline must be fast — a notification that needs to be sent immediately cannot wait 500ms for a model inference call. The target is under 50ms for scoring and routing decisions, which means the heavy ML model cannot be in the hot path. The system needs to handle tens of thousands of notifications per second during peak periods (think a major incident triggering thousands of alerts simultaneously) without dropping notifications or introducing unbounded latency. Delivery must be at-least-once: it is better to deliver a notification twice than to drop it entirely. The user preference and interaction history store must be queryable in real time — the scoring model reads feature vectors for each user on every notification. The A/B testing framework must be rigorous enough to produce statistically valid results and prevent a bad variant from permanently degrading user experience before being caught.

---

## High-Level Architecture

The system has a **scoring and routing pipeline** that handles every notification in near-real time, a **delivery layer** that manages channel-specific sending, a **feedback loop** that ingests interaction signals and retrains the scoring model, and an **experimentation layer** that manages A/B test cohort assignments.

```
                        NOTIFICATION PIPELINE

  Source Systems (App Events / Monitoring / Messaging)
            │
            ▼
     Notification Ingestion API
   (validate, enrich, publish to queue)
            │
            ▼
     Kafka Topic: raw-notifications
            │
            ▼
     Scoring Service
  (urgency × relevance × user context)
            │
        ┌───┴──────────────┐
        ▼                  ▼
  Routing Engine       Experiment
  (send / batch /      Assignment
   hold / suppress)    (A/B variant)
        │
        ▼
  Delivery Scheduler
  (immediate vs batched vs quiet-hold)
        │
   ┌────┴────────────────────┐
   ▼        ▼        ▼       ▼
 Push     Email     SMS    Slack
(APNs/   (SES/    (Twilio) (API)
 FCM)   SendGrid)
        │
        ▼
  Delivery Event Stream
  (sent / delivered / opened / dismissed)
        │
        ▼
  Feature Store Update +
  Model Retraining Pipeline
```

---

## Key Components

**Notification Ingestion API** is the single entry point for all source systems. It accepts a notification payload (source service, notification type, affected user IDs, content, and a raw urgency hint from the source), validates it, enriches it with metadata from the user profile service (current context, channel preferences, quiet hours config), and publishes it to a Kafka topic. The API is intentionally dumb — it doesn't make routing decisions; it just validates, enriches, and enqueues. Keeping this thin means source systems can fire-and-forget without worrying about routing logic.

**Scoring Service** consumes from the Kafka topic and computes a priority score for each notification in real time. The scoring model computes three sub-scores that are combined multiplicatively: an urgency score based on the notification type and source (a production alert has baseline urgency 0.9; a weekly newsletter has 0.1), a relevance score based on how closely the notification content and sender relate to the user's recent activity, role, and stated interests, and a context score based on the user's current state. The context score is the most dynamic component — it reads from a Redis feature store that holds the user's inferred state (in-meeting, actively using the app, offline, driving) with a short TTL. The full ML model runs in the scoring service and is loaded into memory — inference on the pre-computed feature vector takes under 5ms.

**Routing Engine** takes the composite score and applies the routing rules. Notifications with scores above the "immediate" threshold are sent right away. Notifications in the "batch" range are added to the user's pending batch queue in Redis. Notifications below the "suppress" threshold are dropped (and logged). Notifications for users currently in quiet hours are held in a "quiet hold" queue unless their score exceeds the critical override threshold. The routing rules themselves are configurable per user and per organization — a user who sets "only contact me during quiet hours for P0 incidents" has a custom override threshold that the routing engine respects.

**Delivery Scheduler** manages the timing of batch deliveries. Each user has a configured digest schedule — hourly, every 4 hours, or once per day at a specific time. The scheduler runs as a cron-like service that, on each trigger, pulls the accumulated batch queue from Redis for each user due for delivery, formats a digest, and hands it off to the appropriate delivery channel. The scheduler is also responsible for re-attempting quiet-hold notifications when quiet hours end: at the start of the user's active window, it drains the quiet-hold queue and delivers anything that still has a score above the minimum threshold (some notifications that were generated hours ago may now be stale and can be dropped).

**User Preference Learning** is the feedback loop that makes the system intelligent over time. Every notification interaction (opened, dismissed, snoozed, marked as spam, clicked through to content) is published to a Kafka topic, consumed by a feature pipeline that updates the user's feature vector in the feature store, and accumulated for periodic model retraining. The feature vector tracks patterns like "what notification types does this user typically open within 5 minutes?", "what time of day are they most responsive to Slack messages vs email?", and "have they been consistently dismissing notifications from source X?" Over time, the scoring model becomes personalized to each user's actual behavior rather than their stated preferences.

---

## Data Flow

1. A source system generates a notification event — a new comment on a document, a monitoring alert, a direct message — and calls `POST /api/v1/notifications/publish` with the notification payload and the target user ID (or list of user IDs for broadcast notifications).
2. The ingestion API validates the payload, fetches the user's current preferences and context signals from Redis, enriches the notification, and publishes it to the `raw-notifications` Kafka topic.
3. The scoring service consumes the message, loads the user's pre-computed feature vector from the Redis feature store, runs model inference to compute urgency, relevance, and context sub-scores, and produces a final priority score.
4. The routing engine applies the user's routing rules to the score and places the notification into one of four queues: immediate delivery, batch queue, quiet-hold queue, or suppressed (logged only).
5. For immediate delivery, the notification is forwarded to the delivery scheduler, which selects the primary channel based on user preferences and current channel availability, then sends via the appropriate provider (APNs/FCM for push, SES/SendGrid for email, Twilio for SMS, Slack API for Slack).
6. For batched notifications, they accumulate in Redis. The delivery scheduler fires on the user's digest schedule and consolidates pending items into a single formatted digest.
7. The delivery provider emits delivery events (sent, delivered, bounced, opened, clicked). These events flow back into the feedback Kafka topic.
8. The feature pipeline consumes the feedback topic, updates the user's feature vector in the Redis feature store, and accumulates signals for the next model retraining run.
9. The A/B testing framework tags each notification with the user's current experiment variant before delivery. Engagement metrics (open rate, click-through rate, snooze rate) are computed per variant and surfaced in the experimentation dashboard.

---

## Workflow Orchestration

The scoring and delivery pipeline is a streaming pipeline rather than a batch workflow, and that changes the orchestration model significantly. Kafka is the backbone — notifications flow through a series of consumer groups (scoring service, routing engine, delivery scheduler) where each stage produces to a downstream topic and the next stage consumes from it. This gives natural backpressure: if the delivery scheduler is slow, the routing engine's topic fills up and consumer lag increases rather than the system dropping notifications.

The delivery scheduler for batched notifications is the one component that needs cron-like scheduling behavior. Celery beat handles this well — it fires a periodic task for each user digest window, which pulls from Redis and dispatches to the delivery layer. For very large deployments (millions of users with digest schedules), a custom scheduler that maintains a time-indexed sorted set in Redis (ZADD with the next delivery timestamp as the score) is more efficient than firing individual Celery tasks — the scheduler polls the sorted set for entries due in the next window and processes them in bulk.

The model retraining pipeline runs on a 24-hour cadence using Prefect or Airflow. It reads accumulated interaction events from a data warehouse (the feedback Kafka topic is streamed to S3 via Kinesis Firehose or Kafka Connect), trains or fine-tunes the scoring model on recent interaction data, validates the new model against a holdout set, and promotes it to the feature store if it improves on the baseline. The model is served in-process within the scoring service (loaded from S3 or a model registry like MLflow), so promotion means the scoring service fetches the new model weights at the next refresh interval (every 15 minutes) without restarting.

---

## Database Design

This system needs five distinct storage layers, each optimized for its specific access pattern.

**Redis** is the most heavily used store in the hot path. It holds three distinct things: the user context cache (current state of each user — in-meeting, active, offline — with a 2-minute TTL, refreshed by the context service as signals arrive), the user feature vector cache (pre-computed feature vectors for the scoring model, refreshed every 15 minutes and on significant interaction events), and the batch notification queues (pending notifications per user, stored as Redis lists with the notification payload as JSON). The reason Redis is right for all three is the same: they're all key-value access patterns that need sub-millisecond reads, benefit from TTL-based expiry, and must be consistent across all scoring service instances. Redis Cluster provides horizontal scalability as the number of users grows.

**PostgreSQL** is the source of truth for user preferences, experiment configurations, and audit-grade records. User notification preferences (channel priorities, quiet hours, do-not-disturb windows, per-source-type overrides), snooze and unsubscribe records, A/B test assignments, and the notification delivery log (what was sent, to which channel, at what time, with what score) all live here. The reason the delivery log belongs in PostgreSQL rather than a NoSQL store is auditability — the delivery log is the authoritative record for regulatory compliance, user dispute resolution ("I never received that alert"), and experiment analysis. PostgreSQL's ACID guarantees and its support for complex aggregation queries make it the right home for data that needs to be analyzed, not just fetched.

**Cassandra (or DynamoDB)** handles user interaction history at write-heavy scale. Every open, dismiss, snooze, click, and spam report generates a row in the interaction history table. At tens of thousands of notifications per second with high interaction rates, this is a write volume that PostgreSQL's WAL cannot sustain without significant operational complexity. Cassandra's write throughput is excellent, and the access pattern is always by user ID (give me the last N interactions for user X) — a partition key on user ID makes this a single-partition read. DynamoDB is the managed equivalent with similar write throughput characteristics and no operational overhead. This data feeds the model retraining pipeline, which reads it in batch via export, not in real time.

**Feature Store (Redis + offline store in S3 or Feast)** manages the model's input features at two timescales. The online feature store in Redis holds the pre-computed feature vector for each user — the real-time slice of features the scoring model needs within the 50ms latency budget. The offline feature store (materialized to S3 or a dedicated Feast deployment) holds the historical feature snapshots used for model training. Keeping these two layers synchronized is the hard problem in feature engineering: the features used at training time must match the features available at inference time, or the model's offline metrics won't reflect its live performance. Using Feast as the feature platform manages this synchronization explicitly.

**Kafka** is the event bus that holds the pipeline together. Four topics are central: `raw-notifications` (all inbound notifications), `scored-notifications` (notifications with scores and routing decisions attached), `delivery-events` (outcomes from each delivery attempt), and `interaction-events` (user engagement with delivered notifications). Kafka's durability and replay capability make it safe — if the scoring service goes down briefly, notifications accumulate in the topic and are processed when the service recovers without loss. Consumer group offsets track exactly where each pipeline stage is in the stream.

---

## Caching Strategy

The user context cache is the most latency-sensitive cache in the system. The scoring model needs to know whether the user is currently in a meeting, driving, or actively using the app when computing the context sub-score. This state must be current (stale context produces wrong scores) but doesn't need to be perfectly real-time — a 2-minute lag is acceptable. Context signals from the calendar API (meeting status), the mobile app (active session), and the connectivity monitor (online/offline) are aggregated into a single context object stored in Redis with a 2-minute TTL, refreshed whenever a new signal arrives. The TTL prevents stale context from persisting when signal updates stop arriving (for example, when a user logs out of the mobile app).

The user feature vector cache in Redis is refreshed every 15 minutes in the background by a feature computation job rather than on-demand in the scoring hot path. This pre-computation approach ensures the scoring service never has to compute features inline — it always reads a cached vector. The 15-minute refresh cadence is a trade-off: longer cadences save compute but mean the model reacts more slowly to behavioral changes; shorter cadences are more responsive but increase feature computation load. For most users, feature vectors don't change meaningfully in 15 minutes, so the trade-off is reasonable.

The batch notification queue in Redis doubles as a cache — it accumulates pending notifications that will be included in the next digest. This is ephemeral by design: once the digest is delivered, the queue is drained and those entries are gone (they're preserved in the PostgreSQL delivery log). The TTL on batch queue entries is set to slightly longer than the maximum digest interval (say, 25 hours for a daily digest) so notifications don't disappear from the queue before they can be delivered, even if the digest scheduler has a brief hiccup.

---

## Session Management

The notification system doesn't have user sessions in the traditional sense — it operates as a background service rather than an interactive application. But it does maintain per-user state that serves a similar function. Each user has a context record in Redis that represents their "session state" for notification purposes: their current activity state, their last-seen channel availability (did the push token last succeed?), and their active snooze windows. This context record is created the first time the user is enrolled in the system and expires after 30 days of inactivity (if no new notifications arrive and no interactions occur, the context record is cleaned up).

For the web dashboard where users manage their notification preferences, standard session management applies: JWT-based authentication with a 30-minute token TTL, short-lived sessions maintained in Redis with a 2-hour sliding expiry, and MongoDB for the persistent preference record. The preference update flow is important to get right — when a user changes their quiet hours or channel preference, the change must propagate to the routing engine immediately, not on the next feature vector refresh. Preference changes are published as a high-priority event that invalidates the user's cached preferences in Redis before the next notification arrives.

---

## Flow Diagrams

### Notification Scoring and Routing

```mermaid
flowchart TD
    A([Source system fires notification]) --> B[Ingestion API\nValidate payload\nEnrich with user metadata]
    B --> C{User exists\nand subscribed?}
    C -->|No| D([Drop notification\nLog: unknown user])
    C -->|Yes| E[Publish to Kafka\nraw-notifications topic]

    E --> F[Scoring Service\nLoad user feature vector\nfrom Redis feature store]
    F --> G[Run scoring model\nUrgency score\nRelevance score\nContext score]
    G --> H[Compute composite score\nurgency x relevance x context]

    H --> I{A/B test\nassignment?}
    I -->|Control: standard rules| J[Apply standard routing thresholds]
    I -->|Variant A: aggressive batching| K[Apply lower immediate threshold]
    I -->|Variant B: channel reordering| L[Reorder delivery channel preference]

    J --> M{Route notification}
    K --> M
    L --> M

    M -->|Score > 0.8| N[Immediate delivery queue]
    M -->|0.3 < Score <= 0.8| O[Batch queue\nAdd to Redis pending list]
    M -->|Score <= 0.3| P([Suppress\nLog for analytics])

    N --> Q{User in quiet hours?}
    Q -->|Yes AND score < override threshold| R[Quiet-hold queue\nDeliver when hours end]
    Q -->|Yes AND score >= override threshold| S[Override quiet hours\nSend immediately]
    Q -->|No| S

    S --> T[Select delivery channel\nPrimary preference\ncheck channel availability]
    T --> U{Channel available?}
    U -->|Push token valid| V[Send via APNs/FCM]
    U -->|Push unavailable| W[Fallback: email\nvia SES/SendGrid]
    U -->|Email suppressed| X[Fallback: Slack\nif connected]

    V --> Y[Delivery event\nto feedback Kafka topic]
    W --> Y
    X --> Y
    Y --> Z([User receives notification])
```

---

### Batch Digest Delivery and Feedback Loop

```mermaid
flowchart TD
    A([Digest schedule triggers\nfor user]) --> B[Delivery Scheduler\nPull batch queue from Redis\nfor this user]
    B --> C{Any pending\nnotifications?}
    C -->|Empty| D([Skip - nothing to send])
    C -->|Has items| E[Sort by score descending\nGroup by source/type]

    E --> F{Number of items?}
    F -->|1-3 items| G[Inline format\nshow full content]
    F -->|4+ items| H[Digest format\ngroup + summarize with LLM\ntop 3 expanded, rest collapsed]

    G --> I[Select digest channel\nbased on user preference]
    H --> I

    I --> J[Send digest via channel]
    J --> K[Drain batch queue\nfrom Redis]
    K --> L[Log delivery to PostgreSQL\nwith item list + scores]

    L --> M([User receives digest])
    M --> N{User opens digest?}

    N -->|Opened| O[Emit: open event\nto interaction Kafka topic]
    N -->|Dismissed| P[Emit: dismiss event]
    N -->|Clicked item| Q[Emit: click event\nwith notification_id]
    N -->|Snoozed| R[Emit: snooze event\nDuration captured]

    O --> S[Feature pipeline\nUpdate user feature vector\nin Redis feature store]
    P --> S
    Q --> S
    R --> S

    S --> T{Retraining threshold\nmet?}
    T -->|Enough new data| U[Trigger model retraining\nPrefect workflow]
    T -->|Not yet| V([Wait for next cycle])

    U --> W[Train on accumulated\ninteraction events\nfrom data warehouse]
    W --> X[Validate new model\non holdout set]
    X --> Y{New model better\nthan current?}
    Y -->|Yes| Z[Promote to model registry\nScoring service fetches\nat next refresh]
    Y -->|No| AA([Discard - keep current model])
```

---

## API Design

The system has four distinct API layers: the publish API used by source systems to submit notifications, the preference API used by users to manage their settings, internal service APIs used within the pipeline, and the experimentation API used by product teams to manage A/B tests.

### 1. Notification Publish API (Source Systems)

This is what every team that wants to send notifications integrates with. Authenticated via API key — source systems don't have user JWTs.

```
POST /api/v1/notifications/publish
Body: {
  type: "alert" | "mention" | "digest_item" | "reminder" | ...,
  source_service: "monitoring" | "docs" | "messaging" | ...,
  target_user_ids: [user_id, ...],          -- or target_segment for broadcast
  title: "...",
  body: "...",
  deep_link_url?: "...",
  urgency_hint: 0.0-1.0,                   -- source's own urgency estimate
  deduplication_key?: "..."                -- optional idempotency key
}
Returns: { notification_ids: [...], accepted: true }
```

The `urgency_hint` from the source is treated as one input to the scoring model, not the final score. A monitoring system claiming urgency 1.0 for every alert would quickly lose credibility in the model's feature weighting. The `deduplication_key` allows source systems to prevent duplicates when their own retry logic fires the same notification twice.

### 2. User Preference API (User-Facing)

```
GET  /api/v1/preferences                    -- full preference profile
PUT  /api/v1/preferences                    -- update preferences (quiet hours, channels, etc.)
POST /api/v1/preferences/snooze             -- snooze all notifications for N minutes
POST /api/v1/preferences/unsubscribe        -- unsubscribe from a source or type
GET  /api/v1/notifications/history          -- paginated delivery history with outcomes
POST /api/v1/notifications/{id}/feedback    -- explicit feedback: spam, irrelevant, etc.
```

Preference changes are processed synchronously and take effect immediately — the API invalidates the user's cached preferences in Redis before returning 200. Users who snooze or unsubscribe should see that respected on the very next notification, not on the next feature vector refresh.

### 3. Internal Service APIs

**Scoring Service**

```
POST /internal/v1/score
Body:    { notification_id, user_id, notification_type, source_service, urgency_hint }
Returns: {
  composite_score: 0.0-1.0,
  urgency_score: 0.0-1.0,
  relevance_score: 0.0-1.0,
  context_score: 0.0-1.0,
  routing_decision: "immediate" | "batch" | "quiet_hold" | "suppress",
  experiment_variant: "control" | "variant_a" | ...
}
```

**Context Service**

```
POST /internal/v1/context/update
Body:    { user_id, signal_type: "calendar" | "app_activity" | "location", state, expires_at }
Returns: 200 OK

GET  /internal/v1/context/{user_id}
Returns: { activity_state: "in_meeting" | "active" | "idle" | "offline", updated_at }
```

### 4. Experimentation API

```
POST /api/v1/experiments                    -- create new A/B test with variants + traffic split
GET  /api/v1/experiments/{id}/results       -- engagement metrics per variant
POST /api/v1/experiments/{id}/conclude      -- declare winner, roll out to 100% or abandon
```

Experiments are defined as routing rule modifications (different scoring thresholds, different channel priority orderings, different batching windows). The experimentation framework randomly assigns users to variants at enrollment time and stores the assignment in PostgreSQL. The scoring service reads the variant assignment when processing notifications and applies the variant-specific routing rules.

---

## API Gateway & Load Balancing

The notification publish API must handle burst traffic gracefully — a single production incident can trigger thousands of notifications in seconds. The API gateway enforces rate limits per source service using a token bucket in Redis: a well-behaved monitoring service gets 10,000 notifications/minute; an untrusted new integration gets 100/minute until trust is established. Requests exceeding the limit receive `429 Too Many Requests` and should implement exponential backoff with jitter on their retry logic.

JWT validation happens at the gateway for user-facing endpoints (preferences, history). Source system authentication uses API key validation instead — the gateway validates the key against a lookup table cached in Redis and forwards the resolved service identity as a trusted header. This keeps the application layer free of auth logic while supporting both auth models at the gateway level.

The scoring service sits behind an internal load balancer using round-robin — scoring is compute-bound and stateless, so all instances are equivalent. The delivery services (push, email, SMS) are separately scaled pools. Least-connections routing is used for email delivery since SES has rate limits that cause some requests to take longer, and least-connections avoids piling new work onto instances waiting for slow SES responses.

Circuit breakers on each delivery channel protect the system when a downstream provider degrades. If APNs starts returning errors, the circuit opens and push deliveries fall back to email immediately rather than waiting for timeouts. Each channel circuit has independent open/closed state so a failure in SMS doesn't affect push delivery. The fallback chain per channel is push → email → Slack → in-app (lowest latency requirement). For critical notifications that have no fallback, the circuit breaker's open state triggers a page to the ops team rather than silently dropping the notification.

SSL/TLS terminates at the gateway using TLS 1.3. Internal services use HTTP within the private VPC. For the webhook endpoints that receive context signals from external calendar APIs (Google Calendar push notifications, for example), mTLS is enforced — the calendar provider's certificate is pinned to prevent spoofed context signals that could artificially suppress legitimate urgent notifications. Certificate management uses AWS ACM for cloud deployments with automated renewal. TLS session resumption is enabled to minimize handshake overhead for source services that publish high volumes of notifications over persistent connections.

---

## Key Design Decisions & Trade-offs

**Scoring in the hot path vs pre-computing scores.** Computing a score when a notification arrives (hot-path scoring) is the right choice for most notifications because relevance depends on the user's context at delivery time — a notification about a document you're currently editing is more relevant than the same notification when you're in a meeting. Pre-computing scores makes sense only for scheduled or predicted notifications where you know the content and timing in advance. The 50ms latency budget for hot-path scoring is achievable by pre-computing feature vectors and loading the model in-process, so inference is just a matrix multiplication rather than an API call.

**Multiplicative vs additive scoring.** Combining urgency, relevance, and context scores multiplicatively (score = u × r × c) rather than additively ensures that a score of zero on any dimension collapses the final score to zero. A perfectly relevant, high-context notification about something of zero urgency should score near zero — the multiplicative formula produces this behavior naturally. An additive formula would give the same notification a mid-range score, which might push it past the immediate delivery threshold incorrectly.

**When to suppress vs hold.** Suppressing a notification (dropping it entirely) is appropriate when the score is very low and the notification type is explicitly non-critical. Holding a notification (delivering it later, during quiet hours exit or at the next digest) is appropriate when the notification has moderate value but bad timing. The failure mode to avoid is suppressing notifications that turn out to be important. The system should err toward holding over suppressing when in doubt, and the user's feedback signal (marking held notifications as spam vs engaging with them) trains the model to calibrate the suppress threshold appropriately.

**Personalization via learning vs static preferences.** Static preferences (user explicitly says "never send me notifications after 9pm") should be respected absolutely. But most users don't configure preferences in detail, and their stated preferences often diverge from their actual behavior. The learning layer fills the gap — it discovers that a user never opens email digests but consistently opens Slack messages, and shifts the channel preference accordingly without requiring the user to update their settings. The constraint is that user-explicit preferences take precedence and cannot be overridden by the learned model.

**A/B testing at the user level vs notification level.** Assigning experiment variants at the user level (a user is always in the same variant for the duration of the experiment) produces cleaner metrics because the user's behavior is consistent within their variant. Notification-level assignment (each notification is randomly assigned to a variant) introduces variance from individual notification quality that obscures the effect of the routing strategy being tested. User-level assignment is the right default.

**Kafka vs direct queue per service.** Using Kafka as the event bus rather than pushing notifications directly from the ingestion API to the scoring service provides durability (notifications survive a scoring service restart), replay capability (if the scoring model is buggy, you can replay the topic with a fixed model), and decoupling (the ingestion API doesn't need to know where the scoring service is or whether it's healthy). The cost is added infrastructure. For small deployments, SQS can replace Kafka at the cost of losing replay capability.

---

## Failure Modes & Mitigations

**Scoring service unavailability.** If the scoring service goes down, the `raw-notifications` Kafka topic fills with unprocessed messages. The recovery path is natural: when the scoring service recovers and resumes consuming, it processes the backlog in order. Critically, no notifications are lost — they're held in Kafka until processing resumes. The tradeoff is notification delay during the outage. For this to work acceptably, Kafka retention on the raw-notifications topic must be long enough to absorb the outage duration (24 hours is a reasonable minimum).

**Context service staleness.** If the context service stops updating user states (for example, the calendar API is unavailable), the context cache TTL expires and users fall back to a neutral context score (0.5). Neutral context means routing decisions are made purely on urgency and relevance — not ideal, but functional. The risk is that notifications are delivered during what would have been recognized as a meeting had the context been fresh. Monitoring the context cache hit rate and the age of the last context update per user surfaces this failure quickly.

**Delivery channel failures.** Each delivery channel (APNs, SES, Twilio, Slack) can fail independently. Circuit breakers open on sustained failure rates, and notifications fall back to the next channel in the user's preference chain. The specific failure mode to watch for is silent failure — some providers return 200 but don't actually deliver the notification (expired push tokens, email bounces). These should be treated as failures for circuit breaker purposes, which requires consuming delivery receipts and tracking per-provider delivery rates, not just API call success rates.

**Model degradation.** The scoring model can degrade over time if user behavior shifts in ways the training data doesn't capture, or if a retraining run promotes a model that performs worse in production despite passing offline validation. Shadow scoring — running the new model in parallel with the production model for 24 hours, comparing their routing decisions, and alerting when they diverge significantly — provides an early warning before the new model is promoted to production.

**Snooze and unsubscribe not respected immediately.** If preference changes are queued asynchronously and take 15 minutes to propagate to the scoring service, a user who snoozes for 30 minutes may receive 3-4 more notifications before the snooze takes effect. Preference changes must invalidate the cached preferences in Redis synchronously in the API handler, before returning 200, so the next notification (seconds later) sees the updated preferences.

---

## Scaling Considerations

The scoring service is the most compute-intensive stage in the pipeline. The good news is that scoring is embarrassingly parallel — each notification is scored independently, with no state shared between scoring decisions except the user feature vectors in Redis. Horizontal scaling adds capacity linearly: doubling the number of scoring service instances doubles throughput. The bottleneck at scale is the Redis reads for feature vectors — at 100,000 notifications/second, even 1ms Redis reads require careful pipeline optimization. Redis pipelining (batching multiple GET commands per round trip) and local in-process LRU caching of recently accessed feature vectors (with a 30-second TTL) reduce Redis load substantially.

The Kafka pipeline has natural backpressure — consumer lag increases when downstream services are slow, which is visible and alertable. The failure mode to avoid is Kafka retention running out before services catch up after an outage. Sizing Kafka retention generously (24-48 hours) and monitoring consumer lag continuously keeps the system recoverable from any realistic outage window.

Delivery channels scale independently based on their throughput requirements. Push delivery scales with APNs/FCM throughput limits — both support high-concurrency HTTP/2 connections that allow thousands of simultaneous push deliveries per client. Email at scale requires managing SES send rates, which are configurable via account limits, and using SES's event publishing to S3 for delivery receipt analysis. SMS (Twilio) has per-account rate limits that need to be scaled up contractually before high-volume campaigns.

The preference and delivery log in PostgreSQL will grow steadily. Partition the delivery log by month and set up a retention policy to offload records older than 90 days to S3 for cold storage and compliance archival. The active PostgreSQL tables (current preferences, active experiments) stay small regardless of system scale. Connection pooling via PgBouncer is essential when the number of delivery service instances grows.

---

## Tech Stack

Python is the primary language for the scoring service and feature pipeline — scikit-learn, XGBoost, and PyTorch all have first-class Python support, and the feature engineering code needs to stay in the same language as the model training code to avoid feature computation divergence. FastAPI handles the ingestion API and preference API. Go is a strong alternative for the ingestion API layer if throughput is the primary concern — Go's concurrency model handles 50,000+ requests/second per instance without the GIL limitations that affect Python under extreme concurrency.

Kafka (MSK on AWS, Confluent Cloud managed, or self-hosted) is the event bus. Redis Cluster handles the feature store hot path, batch queues, and rate limiting counters. PostgreSQL handles preferences and the delivery log. Cassandra (or DynamoDB) handles interaction history writes.

For the scoring model, XGBoost is the right choice — it's fast to train, interpretable enough for debugging, and produces well-calibrated probabilities. A neural model (BERT-based) is overkill for this feature set and adds unnecessary inference latency. The model is serialized and stored in MLflow or S3, loaded into the scoring service in-process at startup.

Push delivery uses the official APNs HTTP/2 client library and FCM v1 API. Email uses AWS SES or SendGrid — both provide high throughput, delivery analytics, and bounce/complaint handling. SMS uses Twilio. Slack delivery uses the Slack Web API. The delivery service abstracts each channel behind a common interface so adding a new channel (Teams, WhatsApp) is a new adapter, not a new service.

---

## Cost Considerations

At scale, SMS is by far the most expensive delivery channel — Twilio charges $0.0079 per outbound SMS in the US. A system sending 100,000 SMS notifications per day costs $790/day in Twilio costs alone. The scoring model should be calibrated to set a high bar for SMS delivery (reserve it for truly critical notifications) and prefer push or email for everything else. Email via SES costs $0.10 per 1,000 messages — cheap enough that the threshold for email delivery can be low.

The model inference cost is essentially free once the model is loaded in-process — XGBoost inference on a pre-computed feature vector takes microseconds. The real compute cost is feature vector computation: reading interaction history from Cassandra, joining with notification metadata, and computing feature statistics. This runs on a 15-minute schedule for all active users, which at 10 million users means processing 666,000 users per minute. Incremental feature updates (only recomputing features for users who had new interactions) reduces this cost by 80-90% since most users don't interact with notifications every 15 minutes.

LLM cost for digest summarization (when batching 4+ notifications into a formatted digest) is the one AI-specific cost in the system beyond the scoring model. Summarizing a batch of 10 notifications into a concise digest uses roughly 500 input tokens and 150 output tokens — about $0.001 at GPT-4o mini pricing. At 1 million digest deliveries per day, that's $1,000/day in LLM costs. Caching digest summaries for users who receive identical notification batches (common in broadcast scenarios) and using the cheaper mini model for all digest summarization keeps this cost manageable.

---

## Monitoring & Observability

**Notification funnel metrics** are the top-level health indicators: notifications published per minute, notifications scored per minute, routing distribution (what fraction are sent immediately vs batched vs suppressed), delivery success rate per channel, and end-to-end latency from publish to delivery. A drop in delivery success rate on one channel (while others are healthy) immediately points to a provider issue. A sudden shift in the routing distribution (more suppressions than usual) could indicate a model regression.

**Scoring model performance** requires tracking relevance in production, which is hard to measure directly. The proxy metrics are engagement rates per notification type and per score decile: notifications with scores in the 0.8-1.0 range should have higher open rates than notifications with scores in the 0.3-0.5 range. If the model is well-calibrated, this gradient should be strong. When the gradient flattens, it indicates the model is losing predictive power and retraining is needed.

**A/B experiment monitoring** needs to track not just the primary engagement metric (open rate) but also downstream effects: does the variant with more aggressive batching reduce notification fatigue (measured by unsubscribe rate) even if it slightly reduces immediate open rates? Does a channel reordering variant improve email engagement without hurting users' response time to critical notifications? Set up dashboards for each live experiment and alert when a variant shows statistically significant harm on any metric before it shows benefit on the target metric.

**Kafka consumer lag** is the most important operational metric for pipeline health. Each consumer group (scoring, routing, delivery) should have its lag tracked and alerted: lag under 1,000 messages is healthy, lag over 10,000 indicates a processing bottleneck that needs investigation, and sustained lag over 100,000 means notifications are being delayed by minutes and auto-scaling should trigger. The lag metric also reveals uneven partition consumption — if one consumer instance is falling behind while others are idle, that indicates a partition assignment problem rather than a capacity problem.

**User preference feedback loops** should track the ratio of explicit negative signals (spam reports, snooze rate, unsubscribe rate) to positive signals (open rate, click-through rate) per notification type and per source service. A source service with a rising spam report rate is generating low-quality notifications that the model hasn't caught up with yet. Surfacing this to the source team allows them to improve their notification quality rather than waiting for the model to learn to suppress their output.
