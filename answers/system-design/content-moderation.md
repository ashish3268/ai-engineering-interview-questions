# Design a Content Moderation System Using AI

## Overview

A content moderation system is the enforcement layer between user-generated content and the platform's community standards. When a user submits content — a text post, an image, or a video upload — the system must evaluate it against the platform's policy across multiple harm categories (hate speech, violence, sexual content, spam, misinformation) and decide in real time whether to publish, suppress, or queue it for human review. The core architectural tension is between pre-publication moderation (blocking harmful content before it goes live, at the cost of latency and false-positive suppression of legitimate speech) and post-publication moderation (letting content go live immediately and removing it reactively, at the cost of exposure time for harmful content). Most production systems operate both modes simultaneously — a fast lightweight classifier makes a pre-publication decision for high-confidence cases, while a slower, more thorough async pipeline handles borderline cases and video content where real-time classification is not feasible. A human review queue handles cases where classifier confidence falls below a threshold or where policy interpretation requires judgment that automated systems consistently get wrong. An appeal system allows creators to contest decisions and provides a feedback loop for improving classifiers over time.

---

## Requirements

### Functional

The system must classify text, images, and video content submitted to the platform against the platform's content policy. Text classification must complete within the pre-publication path (under 300ms) for posts that are below a configurable length threshold. Image classification must complete within 1–2 seconds for typical consumer images. Video requires asynchronous processing — keyframe extraction followed by per-frame classification — with results available within a few minutes of upload for short videos and up to 30 minutes for long-form content. The classifier ensemble must support at least five harm categories simultaneously per piece of content: hate speech and harassment, violence and graphic content, sexual and adult content, spam and coordinated inauthentic behavior, and misinformation. Classification results must include per-category confidence scores, not just binary decisions, so that downstream routing logic can apply different thresholds for different severity levels. The system must maintain a human review queue with an internal SLA (typically 24 hours for standard priority, 1 hour for escalated violations). Creators must be able to appeal moderation decisions; appeals must be reviewable by a human within the appeal SLA and must generate a decision record. Content policies must be versionable so that policy updates can be applied to new content without re-classifying all historical content.

### Non-Functional

Pre-publication text classification must complete in under 300ms at P95 to avoid perceptibly delaying post submission. The system must process millions of new pieces of content per day without degrading latency as volume scales. False positive rate — incorrectly removing legitimate content — must be kept below 1% in the mainstream categories (the platform's user trust and safety team will have a more specific target per category). True positive rate — catching actual violations — must be above 90% for severe categories (child sexual abuse material, credible threats of violence) and above 80% for more context-dependent categories like hate speech. The system must be auditable: every moderation decision must be traceable to a specific policy version, classifier version, and confidence score so that decisions can be reviewed and challenged. Human reviewer capacity planning must be based on projected queue depth metrics, not surprises.

---

## High-Level Architecture

```
                    CONTENT SUBMISSION

  User submits content (text / image / video)
                    │
                    ▼
              API Gateway
        (auth, rate limit, routing)
                    │
                    ▼
            Content Intake Service
        (validate, store raw content,
         extract metadata, enqueue)
                    │
         ┌──────────┼──────────┐
         ▼          ▼          ▼
      Text        Image      Video
    Moderation  Moderation  Moderation
    (sync path) (sync path) (async path)
         │          │          │
         └──────────┼──────────┘
                    ▼
           Classifier Ensemble
       (per-category confidence scores)
                    │
                    ▼
           Decision Engine
      (thresholds + policy rules)
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       Approve    Human     Suppress
       content    Review    content
                  Queue
                    │
                    ▼
              Human Reviewer
              (review tool UI)
                    │
                    ▼
              Appeal System
              (creator contest)
                    │
                    ▼
             Policy Feedback
             (classifier training data)
```

---

## Key Components

**Content Intake Service** is the entry point for all submitted content. It validates that the content meets basic platform requirements (size limits, format support, account standing), stores the raw content in object storage, extracts metadata (creator ID, account age, prior violation history, device fingerprint, IP reputation), and dispatches it to the appropriate moderation pipeline. The metadata enrichment step is important because it provides the classifier ensemble and decision engine with signals beyond the content itself — a newly created account submitting high-volume content is a stronger spam signal than the content alone might indicate. The intake service returns a `content_id` to the submitting API and an initial status (`pending_moderation`) which transitions to `approved` or `suppressed` once the moderation pipeline completes.

**Classifier Ensemble** is the core of the moderation system. Rather than using a single monolithic model, the system uses a layered ensemble: a fast, lightweight first-stage classifier and a slower, more accurate second-stage classifier that only runs when the first stage returns intermediate confidence scores. For text, the first stage might be a fine-tuned DistilBERT or a small LLM (Llama 3.2 1B or Gemma 2B) fine-tuned on the platform's labeled moderation data; it produces per-category confidence scores across all harm dimensions in under 50ms. The second stage is a larger, more capable model (GPT-4o, Claude Haiku, or a 7B fine-tuned model) that runs only on the 20–30% of content that falls in the confidence gray zone — neither clearly safe nor clearly violating. For image content, a specialized vision model (fine-tuned CLIP, Amazon Rekognition, or Google Cloud Vision SafeSearch) handles the visual harm categories.

**Decision Engine** converts the ensemble's confidence scores into actionable decisions using configurable policy rules. Each category has configurable thresholds — for example, a sexual content score above 0.95 triggers automatic suppression, a score between 0.7 and 0.95 routes to human review, and a score below 0.7 is approved. Thresholds differ by harm category based on the cost of false positives vs false negatives: for CSAM, the threshold for automatic suppression is extremely low (any score above 0.3 triggers review or suppression); for spam, a higher threshold is acceptable because false-positive suppression of legitimate promotional content is less catastrophic than false-positive suppression of a user's personal expression. Policy rules are stored in the database and loaded at startup, allowing trust-and-safety teams to adjust thresholds without an engineering deployment.

**Human Review Queue** is the escalation layer for borderline and context-dependent cases. Content that falls in the threshold gray zone, content that received an appeal, or content flagged by user reports is queued for human review. The queue is prioritized: content with high estimated harm (near-threshold scores on severe categories) is reviewed within 1 hour; standard-priority content is reviewed within 24 hours. The review tool shows the reviewer the content, the classifier scores, the specific policy sections relevant to the decision, the creator's account history, and similar examples of prior decisions for consistency calibration. Reviewer decisions are written back as ground truth labels and fed into the classifier retraining pipeline.

**Appeal System** allows creators to contest a moderation decision. A creator submits an appeal with an optional written explanation. The appeal is routed to a senior reviewer or a separate review tier (not the same reviewer who made the original decision). The reviewer sees the original decision, the classifier scores, the creator's explanation, and relevant policy context. If the appeal is upheld, the content is restored, the original decision is marked as an error, and the case is added to the false positive training set. If rejected, the creator is notified with the specific policy section cited. Appeals provide the highest-quality ground truth labels for training data because they are deliberated decisions, not quick-pass queue reviews.

**Policy Versioning Service** maintains the history of content policy definitions — what each harm category covers, what threshold values apply, and when each policy version became effective. Every moderation decision is stored with a reference to the policy version active at the time of the decision. This matters for appeals (the content must be evaluated against the policy in effect when it was submitted, not a later version) and for audits (explaining why a decision was made requires knowing what rules were in effect at the time).

---

## Data Flow

**Text content (synchronous pre-publication):**
1. Creator submits a text post; the API validates the request and calls the content intake service
2. The intake service stores the raw text, enriches with account metadata, and synchronously invokes the text moderation classifier
3. The first-stage classifier produces per-category confidence scores in under 50ms
4. The decision engine evaluates scores against thresholds; clear approvals and clear suppressions are resolved immediately
5. Borderline scores route to the second-stage classifier which runs in under 200ms
6. The decision engine evaluates the second-stage scores; most borderline cases are resolved here
7. Content in the residual gray zone (or content that triggered a second-stage borderline) is approved with low confidence (published with a hold for async review) or sent to the human queue
8. The decision (approved / suppressed / approved-pending-review) and all classifier scores are written to the decision log
9. The submitting API returns the decision to the client within the latency SLA

**Image content (synchronous, 1–2 second budget):**
Similar to text but with a vision model classifier as the first stage. Image hashing (pHash) is run in parallel to detect known-bad content against a hash database (PhotoDNA or equivalent) for CSAM and known terrorist content — a hash match triggers immediate suppression regardless of classifier confidence.

**Video content (asynchronous):**
1. Creator uploads video; the intake service stores it in object storage and returns a `content_id` immediately
2. The video is enqueued for async processing
3. A keyframe extractor samples frames at configurable intervals (1 per second for content under 5 minutes, 1 per 5 seconds for longer content, always including the first and last frame)
4. Each keyframe is classified as an image using the image moderation pipeline
5. Audio is transcribed and classified as text using the text moderation pipeline
6. The video-level decision aggregates keyframe decisions — a single keyframe above the severe violation threshold suppresses the video; a configurable percentage above the soft threshold routes to human review
7. The decision is written and the content status is updated from `pending_moderation` to the final decision
8. The creator is notified asynchronously

---

## Workflow Orchestration

The text pre-publication pipeline is a synchronous chain that must complete in under 300ms — orchestrated in-process with parallel coroutines for the first-stage classifier and the metadata enrichment step, which can run simultaneously. The second-stage classifier is only invoked for borderline cases, so it does not add latency to the clear-approve or clear-suppress paths that constitute the majority of content.

The video processing pipeline uses an async worker architecture (Celery + Redis, or a managed workflow engine like Temporal for complex state management). Each video processing job fans out to multiple parallel tasks: keyframe extraction, audio transcription, and metadata enrichment. The orchestrator waits for all tasks to complete and then runs the aggregation logic to produce a video-level decision. Temporal is particularly well-suited here because video processing can take minutes, can fail partway through (keyframe extraction may succeed but audio transcription may fail), and needs to be retried with proper state persistence so completed subtasks are not repeated.

The human review queue is a priority queue backed by PostgreSQL with a background poller that feeds the reviewer UI. High-priority items (escalated violations, items near the severe threshold) go to a dedicated high-priority lane with a 1-hour SLA; standard items go to the main queue with a 24-hour SLA. Queue depth, time-in-queue, and projected completion time based on reviewer throughput are surfaced on a monitoring dashboard so the trust-and-safety operations team can add reviewer capacity before queue depth causes SLA breaches.

---

## Database Design

The system requires five distinct storage layers, each chosen for the access patterns specific to its role.

**Object Storage (S3 or GCS)** stores the raw content submitted by creators — images, videos, and text that exceeds a certain length threshold. Raw content is never stored in a relational database because the blob sizes are too large and the access pattern is write-once, read-rarely (typically only for human review or appeal). Object storage is cheap, durable, and scales to any volume. Content is stored with a retention policy appropriate to the platform's legal obligations — CSAM must be preserved for law enforcement reporting; standard violations may be deleted after 90 days for storage cost and privacy reasons.

**PostgreSQL** is the operational relational store for structured data: creator accounts, content submission records (content ID, creator ID, submission timestamp, content type, final decision, policy version, classifier version), decision records (per-category confidence scores, decision engine output, reviewer ID and decision if human-reviewed), appeal records, policy versions, and threshold configurations. The relational model enables the analytics queries that trust-and-safety operations need — "what is the false positive rate for text content in the hate speech category for the last 30 days?" requires joining submission records, decision records, and appeal outcomes. Decision records are append-only and never updated after creation; the final state of a piece of content is the most recent decision record.

**Redis** holds the hot-path caches: image perceptual hash (pHash) lookups for known-bad content (the hash index is small enough to fit entirely in Redis memory for most platforms, enabling sub-millisecond hash lookups), rate-limiting token buckets per creator and per IP address for spam detection, and the review queue's real-time depth and priority counters used by the reviewer UI to show queue status. Redis is also used for idempotency keys on the video processing pipeline — a video that has already been processed should not be enqueued again if the webhook fires twice.

**Hash Database (custom Redis structure or PhotoDNA)** is a specialized component for known-bad content detection. Perceptual hashing (pHash for images, video hash for video) allows the system to detect near-exact copies of known violating content even if the file has been slightly re-encoded or cropped. For CSAM specifically, the platform is legally obligated to use an industry-standard hash database (PhotoDNA, operated by Microsoft in partnership with NCMEC). Matching a known hash triggers immediate suppression and automated reporting to NCMEC regardless of any other classifier score.

**NoSQL Document Store (MongoDB)** stores the serialized classifier outputs — the full vector of per-category confidence scores for every piece of content. This data is too wide and variable for a relational schema (the number of categories and their names change with policy updates) but needs to be stored for audit purposes and for retrospective analysis when classifiers are retrained. MongoDB's flexible document schema handles the variability of the classifier output format across different model versions. Time-series analysis of classifier score distributions is run directly against this collection to detect classifier drift or bias introduced by model updates.

---

## Caching Strategy

The **perceptual hash cache** is the most latency-critical cache in the system. The hash index for known-bad images and video keyframes lives entirely in Redis, enabling sub-millisecond lookups on every piece of image or video content submitted. This is a set-membership check — is the hash of this image in the known-bad set? — that resolves the clear-suppress case before any ML classifier runs. The hash set is updated when new known-bad content is confirmed (by human review or by NCMEC reporting) and propagated to Redis in near-real-time. TTL does not apply — hash entries are permanent for CSAM and active violations, and are manually retired when content is found to no longer warrant suppression.

The **classifier output cache** stores the per-category scores for content that has been classified within the last hour, keyed by a content hash. This handles the case where the same image or text string is submitted multiple times — a common pattern in spam campaigns where the same content is posted by many accounts simultaneously. The cache hit rate on spam-wave content is extremely high, turning a 50–200ms classifier call into a sub-millisecond lookup. TTL is 1 hour — long enough to catch coordinated campaigns, short enough that legitimate re-posts by different creators are classified independently rather than inheriting a prior decision.

The **policy threshold cache** stores the current decision thresholds in Redis so the decision engine does not need a database lookup on every content evaluation. Policy thresholds change rarely (at most a few times per week), so a 5-minute TTL with background refresh on change is appropriate. The trust-and-safety team's ability to adjust thresholds at the database level and have them take effect within 5 minutes without a deployment is operationally critical — especially during active crises where a threshold needs to be tightened rapidly.

---

## Session Management

Content moderation does not have user sessions in the conventional sense, but the system has two important stateful interactions that require careful tracking: the **reviewer session** in the human review queue and the **creator decision state** across appeals.

A reviewer session is created when a trust-and-safety team member logs into the review tool. The session is authenticated via SSO (Okta, Google Workspace) and grants access to the review queue scoped to the reviewer's team and assignment. Review items are optimistically locked when a reviewer opens them — a 15-minute Redis TTL lock prevents two reviewers from simultaneously deciding on the same piece of content. If the reviewer closes the item without submitting a decision, the lock expires and the item returns to the queue. This optimistic locking model is simpler than pessimistic locking (no coordinator needed) and handles the common case of reviewers accidentally navigating away from an item gracefully.

The creator decision state tracks the full lifecycle of a moderation action: initial decision, appeal submission, appeal decision, and any subsequent escalations. This state machine is persisted in PostgreSQL as a sequence of decision records linked by `content_id`. The state machine is simple (submitted → moderated → appealed → appeal_decided → final) but must be enforced — a creator should not be able to appeal a decision that was already upheld on appeal, and a reviewer should not be able to re-open an appeal once a final decision is recorded. The state transitions are enforced by the API layer using optimistic locking on the decision record.

---

## Flow Diagrams

### Pre-Publication Moderation (Text and Image)

```mermaid
flowchart TD
    A([Creator submits content]) --> B[Content Intake Service\nValidate content\nStore in object storage\nExtract metadata: account age, prior violations, IP rep]
    B --> C{Content type?}
    C -->|Text| D[Text Moderation Pipeline]
    C -->|Image| E[Image Moderation Pipeline]
    C -->|Video| F[Enqueue async video job\nReturn 202 Accepted]

    D --> G[Stage 1: Fast text classifier\ne.g. fine-tuned DeBERTa or small LLM\nReturn: per-category confidence scores\nTarget: < 50ms]

    E --> H[Parallel:\npHash lookup → known-bad hash DB\n+ Stage 1: vision classifier\ne.g. CLIP fine-tuned / Rekognition]

    H --> I{pHash match?}
    I -->|CSAM / terrorism hash match| J([Suppress immediately\nReport to NCMEC / law enforcement\nLog with policy version])
    I -->|No match| K[Evaluate vision classifier scores]

    G --> L[Decision Engine\nEvaluate scores vs thresholds]
    K --> L

    L --> M{Confidence level?}
    M -->|All categories clearly safe\nall scores < low threshold| N([Approve content\nPublish])
    M -->|Any category > high threshold| O([Suppress content\nNotify creator with policy reason])
    M -->|Any category in gray zone\nbetween thresholds| P[Stage 2: Strong classifier\ne.g. GPT-4o mini / Claude Haiku\nWith policy context in prompt\nTarget: < 200ms]

    P --> Q[Decision Engine - Stage 2\nEvaluate refined scores]
    Q --> R{Confidence after stage 2?}
    R -->|Resolved: clearly safe| N
    R -->|Resolved: violation| O
    R -->|Still borderline| S{Harm severity?}

    S -->|High severity category| T[Suppress with hold\nEscalate to priority human review\nSLA: 1 hour]
    S -->|Standard severity| U[Approve with hold\nRoute to standard human review\nSLA: 24 hours]

    T --> V[Write decision record\nPolicy version + classifier version\n+ all confidence scores]
    U --> V
    N --> V
    O --> V

    V --> W([Return decision to API\nContent published or suppressed])
```

---

### Human Review and Appeal Flow

```mermaid
flowchart TD
    A([Content enters human review queue]) --> B{Priority lane?}
    B -->|Escalated: near severe threshold\nor user-reported| C[Priority queue\nSLA: 1 hour]
    B -->|Standard: borderline classifier| D[Standard queue\nSLA: 24 hours]

    C --> E[Assign to reviewer\nOptimistic lock: Redis 15-min TTL]
    D --> E

    E --> F[Reviewer sees:\nContent + classifier scores\nRelevant policy sections\nCreator account history\nSimilar prior decisions for calibration]

    F --> G{Reviewer decision?}
    G -->|Violates policy| H[Record violation decision\nSpecify policy section violated\nSet severity: minor / major / severe]
    G -->|Does not violate| I[Record safe decision\nContent published if suppressed]
    G -->|Needs escalation| J[Escalate to senior reviewer\nor legal team]

    H --> K[Notify creator\nPolicy section + appeal rights]
    I --> L[Update content status\nPublish if was suppressed]
    J --> M[Re-queue at high priority\nwith escalation flag]

    K --> N{Creator appeals?}
    N -->|No: accept decision| O([Decision final\nRecord as ground truth])
    N -->|Yes: submit appeal| P[Creator submits appeal\nwith written explanation]

    P --> Q[Route to senior reviewer\nnot the original reviewer]
    Q --> R[Senior reviewer sees:\nOriginal decision + reasoning\nCreator explanation\nPolicy context\nClassifier scores]

    R --> S{Appeal verdict?}
    S -->|Appeal upheld: false positive| T[Restore content\nMark original as error\nAdd to false positive training set\nNotify creator: content restored]
    S -->|Appeal rejected: violation confirmed| U[Notify creator: decision stands\nRecord policy section cited]

    T --> V([Appeal closed\nTraining data updated])
    U --> V
    O --> V
```

---

### Video Moderation Pipeline (Async)

```mermaid
flowchart TD
    A([Video upload complete]) --> B[Video stored in S3\nEnqueue processing job\nStatus: pending_moderation]
    B --> C[Video Moderation Worker\nDequeue job]
    C --> D{Video length?}
    D -->|< 5 minutes| E[Keyframe: every 1 second]
    D -->|5-30 minutes| F[Keyframe: every 5 seconds]
    D -->|> 30 minutes| G[Keyframe: every 15 seconds\n+ scene change detection]

    E --> H[Parallel processing]
    F --> H
    G --> H

    H --> I[Image classifier on each keyframe\nper-category scores]
    H --> J[Audio transcription\nWhisper or cloud STT\nText classification on transcript]
    H --> K[Metadata: title + description\nText classification]

    I --> L[Keyframe decision aggregation\nMax score per category across all frames\nCount of frames above soft threshold]

    J --> M[Text decision: audio transcript]
    K --> N[Text decision: metadata]

    L --> O[Video-level decision engine]
    M --> O
    N --> O

    O --> P{Aggregate decision?}
    P -->|Any keyframe > severe threshold| Q([Suppress video\nEscalate to priority review\nNotify creator])
    P -->|> 10% of frames > soft threshold| R([Suppress with hold\nRoute to human review])
    P -->|All signals clearly safe| S([Approve video\nPublish])
    P -->|Low-confidence borderline| T([Approve with hold\nAsync human review 24h SLA])

    Q --> U[Write decision record\nAll component scores]
    R --> U
    S --> U
    T --> U

    U --> V[Update content status\nNotify creator of outcome]
```

---

## API Design

The system exposes four API layers: the content submission API (the public-facing intake), the internal moderation service APIs, the human reviewer API, and an admin API for policy and threshold management.

### 1. Content Submission API

```
POST /api/v1/content
Body:    { content_type: "text"|"image"|"video",
           content: "<text>" | null,
           media_url?: "<presigned S3 URL for image/video>",
           creator_id, session_token }
Returns: { content_id, status: "approved"|"suppressed"|"pending_moderation",
           decision_reason?: "policy_section_X",
           review_sla?: "24h" }

GET  /api/v1/content/{content_id}/status
Returns: { content_id, status, decision_at?, policy_version? }

POST /api/v1/content/{content_id}/appeal
Body:    { creator_id, explanation: "...", additional_context? }
Returns: { appeal_id, status: "submitted", review_sla: "48h" }

GET  /api/v1/content/{content_id}/appeal/{appeal_id}
Returns: { status: "pending"|"upheld"|"rejected",
           decision_reason?, decided_at? }
```

### 2. Internal Moderation Service APIs

```
POST /internal/v1/classify/text
Body:    { text, creator_metadata, policy_version }
Returns: { categories: { hate_speech: 0.03, violence: 0.12,
           sexual: 0.01, spam: 0.89, misinformation: 0.05 },
           model_version, latency_ms }

POST /internal/v1/classify/image
Body:    { image_url, creator_metadata, policy_version }
Returns: { categories: {...}, phash, known_bad_match: bool, model_version }

POST /internal/v1/classify/text/stage2
Body:    { text, first_stage_scores, policy_context, creator_metadata }
Returns: { categories: {...}, reasoning_summary, model_version }

POST /internal/v1/decision
Body:    { content_id, classifier_scores, creator_metadata, policy_version }
Returns: { decision: "approve"|"suppress"|"human_review",
           priority: "standard"|"escalated", reason, category }
```

### 3. Human Reviewer API

```
GET  /review/v1/queue                         — fetch next item from queue
Body:    { reviewer_id, priority_lane?: "standard"|"escalated" }
Returns: { review_id, content_id, content, classifier_scores,
           policy_sections, creator_history, similar_decisions }

POST /review/v1/queue/{review_id}/decision
Body:    { reviewer_id, verdict: "violates"|"safe"|"escalate",
           policy_section?: "...", severity?: "minor"|"major"|"severe",
           notes? }
Returns: { recorded: true, next_review_id? }

GET  /review/v1/appeals                       — fetch next appeal
POST /review/v1/appeals/{appeal_id}/decision  — submit appeal verdict
```

### 4. Admin Policy API

```
GET  /admin/v1/policy/versions               — list policy versions
POST /admin/v1/policy/versions               — create new policy version
PUT  /admin/v1/thresholds/{category}          — update decision thresholds
Body:    { suppress_threshold: 0.95, review_threshold: 0.7,
           approve_threshold: 0.4 }
Returns: { updated: true, effective_at: "now" }

GET  /admin/v1/analytics/accuracy            — precision / recall by category
GET  /admin/v1/analytics/queue-depth         — current queue depth + SLA risk
```

---

## API Gateway & Load Balancing

The content submission API handles a mix of synchronous (text, small images) and async (video) requests with very different latency profiles. The API gateway routes by content type: text submission requests go to the low-latency synchronous moderation cluster, video upload completion events go to the async worker queue via the intake service. This routing prevents long-running video jobs from blocking the connection pool that serves synchronous text submissions.

Rate limiting at the gateway protects the classifier ensemble from abuse. Per-creator rate limits are enforced using token buckets in Redis: a typical limit is 60 text posts per minute per creator (sufficient for legitimate use, blocking bot-driven bulk posting). Per-IP limits are more aggressive for unsigned requests (content submitted from accounts created in the last 24 hours). New accounts post at a lower rate limit — a pattern that limits the damage a spam wave can do before detection.

The reviewer tool has a separate internal gateway with its own SSO-authenticated endpoints. Reviewer traffic is completely isolated from public content submission traffic — the internal gateway uses mTLS with client certificates issued to reviewer workstations, ensuring that only approved devices can access the review queue. The reviewer API is never exposed to the public internet; it is accessible only through the corporate VPN or ZTNA (Zero Trust Network Access) system.

Circuit breakers protect against ML service outages. If the first-stage classifier circuit is open (the model server is down), the decision engine routes all content to the human review queue rather than failing open (approving everything) or closed (suppressing everything). Failing into the human queue is the safest degradation mode because it preserves all moderation decisions while adding human review latency. The circuit opens after 5 consecutive failures and closes after a single probe success, with exponential backoff on probe intervals.

TLS 1.3 is enforced at the gateway with HSTS headers set on all external endpoints. For the content submission API specifically, which receives uploads of potentially harmful content (the system is designed to handle CSAM, violent imagery, etc.), all traffic is logged with full request metadata at the gateway for law enforcement reporting purposes — this is a legal requirement in many jurisdictions.

---

## Key Design Decisions & Trade-offs

**Pre-publication vs. post-publication moderation.** Pre-publication moderation (blocking content before it goes live) prevents harm exposure time but adds latency to the submission flow and increases false-positive suppression of legitimate content. Post-publication moderation (publishing and removing reactively) eliminates submission latency but means harmful content is briefly visible. The right answer depends on the harm category — CSAM and credible threats of violence should always be pre-publication; contextual policy violations like borderline political speech are often better handled post-publication where the cost of suppressing legitimate speech during the pre-publication window is unacceptable. Most systems run pre-publication for high-severity categories and post-publication with rapid removal SLAs for lower-severity categories.

**Classifier ensemble vs. single large model.** A single powerful LLM can classify content across all harm categories in a single call, but at 200–500ms per call it cannot meet the sub-100ms budget required for pre-publication text moderation at scale. A two-stage ensemble — a fast, purpose-built first-stage classifier followed by a stronger second-stage only for borderline cases — achieves the best of both: the fast path (70–80% of traffic) resolves in under 50ms, while the slow path (20–30% of borderline cases) uses a stronger model and still completes in under 300ms total. The trade-off is operational complexity — two models to maintain, two classifiers to retrain, and a routing layer to tune.

**Confidence thresholds and their operational implication.** Every threshold value is a policy decision with direct business consequences, not just a technical parameter. Lowering the auto-suppress threshold catches more violations but increases false positives — legitimate creator content gets suppressed, which drives appeals, reviewer burden, and creator trust erosion. Raising the threshold reduces false positives but increases exposure of harmful content. Trust-and-safety and policy teams must jointly own threshold values; treating them as engineering tuning knobs is a mistake. The appeal system provides the feedback mechanism that allows the policy team to empirically measure the consequences of threshold changes.

**Policy versioning and retroactive application.** When a content policy changes (a new harm category is added, or the definition of an existing category is refined), the platform must decide whether to retroactively re-classify historical content under the new policy. In most cases, retroactive re-classification is the wrong choice — it requires re-running the entire history through the new classifier at significant cost, and moderation decisions made in good faith under the prior policy should stand under the prior policy. New policies apply to new content going forward. The exception is newly discovered severe violations (a new CSAM detection method, for example) where retroactive removal is legally required.

**False positive management as a first-class concern.** Systems optimized purely for recall (catching all violations) will have high false positive rates that erode creator trust and generate excessive appeal volume. False positives should be tracked and reported alongside recall — a classifier with 95% recall and 5% false positive rate on a billion-piece-per-day platform generates 50 million incorrect suppressions per day, which is an enormous operational and trust problem. Monitoring both precision and recall per category, and alerting when either degrades after a model update, is essential.

---

## Failure Modes & Mitigations

**ML model service outage.** If the classifier API goes down, the decision engine cannot produce a confidence score. Failing open (approving all content) is unacceptable for high-harm categories. Failing closed (suppressing all content) creates a denial-of-service on creators. The correct degradation is to route all new content submissions to the human review queue with a status of `pending_moderation` and tell creators their content is under review. The queue depth spike is a planned degradation mode, not an emergency — provision reviewer capacity for this scenario.

**Hash database update failure.** If the known-bad hash database fails to receive updates (NCMEC pushes new CSAM hashes regularly), the platform may miss newly reported CSAM that has not yet been indexed. Mitigation: the hash database update pipeline is monitored with a freshness alert — if the last successful update was more than 6 hours ago, an alert fires. The platform also participates in industry-wide hash sharing programs that provide redundant coverage.

**Classifier drift after model update.** A new model version may have different calibration — the same content that scored 0.85 on the old model may score 0.65 on the new one, pushing it from auto-suppress to human review and dramatically increasing queue depth overnight. Mitigation: A/B test new classifier versions on a fraction of traffic and measure decision distribution changes before full rollout. Alert on any sudden change in the fraction of content routed to the human review queue — this is a leading indicator of calibration shift.

**Reviewer inconsistency.** Different reviewers make different decisions on identical or similar content, which undermines policy consistency and produces inconsistent training data. Mitigation: a calibration program where reviewers periodically review benchmark cases (content with known ground truth), measuring inter-rater agreement. The review tool surfaces "similar prior decisions" for each review item so reviewers can see how comparable content was handled historically.

**Appeal volume surge.** A classifier update with higher false positive rates can trigger a surge in creator appeals. The appeals queue has a fixed reviewer capacity, so a surge directly degrades appeal SLA. Mitigation: appeal volume is a monitored metric with alerts at 2x normal rate. If appeal volume surges immediately after a model update, that is a strong signal of a false positive regression and should trigger rollback evaluation.

---

## Scaling Considerations

The text moderation path is a pure compute scaling problem. The first-stage classifier runs on GPU instances and benefits from dynamic batching — 50 concurrent text submissions are processed as a single batched forward pass at the same latency cost as one. GPU autoscaling (Kubernetes HPA on GPU utilization) handles the daily traffic pattern where submission volume peaks in the afternoon and evenings. At extreme scale, moving the first-stage classifier to a specialized inference chip (AWS Inferentia, NVIDIA Triton with quantized models) reduces per-unit inference cost by 3–5x.

The video moderation pipeline is the most resource-intensive component. Keyframe extraction and per-frame classification at scale requires a large worker fleet. Using spot/preemptible instances for video workers cuts costs by 60–70% — a video moderation job that is interrupted midway simply resumes from the last completed keyframe when it is re-assigned to a new worker, as long as intermediate results are written to the database after each keyframe.

The human review queue is the hardest scaling constraint because reviewer capacity is a human resource problem, not an infrastructure one. When classifier models improve and the gray zone narrows, the review queue naturally shrinks. When policy scope expands (adding new harm categories) or classifier accuracy degrades, the queue grows. Queue depth and SLA compliance are the key metrics for headcount planning. Building the classifier retraining pipeline to continuously improve accuracy on the most common reviewer escalation patterns is the long-term strategy for keeping queue depth manageable as the platform grows.

---

## Tech Stack

Python is the primary language for the moderation backends, given that all the ML inference tooling (Transformers, vLLM for self-hosted models, the AWS and Google Cloud ML SDKs) has first-class Python support. FastAPI handles the synchronous content intake and moderation APIs. Celery with Redis manages the async video processing worker queue. For very large deployments, Temporal provides more robust state management for the multi-step video pipeline with built-in retry, versioning, and failure recovery.

For the classifier ensemble, the first-stage models are typically fine-tuned small encoder models (DeBERTa-v3-small, Gemma 2B) or API-accessible classifiers (Perspective API for toxicity, AWS Rekognition for image safety, Google Vision SafeSearch). The second-stage model is GPT-4o mini or Claude Haiku called with a structured policy-grounded prompt. For organizations with data residency requirements that prevent sending content to external APIs, a self-hosted 7B or 13B instruction-tuned model (Llama 3.1 8B, Mistral 7B) fine-tuned on the platform's labeled data is the alternative.

PostgreSQL on RDS stores the operational data. MongoDB Atlas stores the full classifier output documents. Redis on ElastiCache handles the hot-path caches and the review queue locks. S3 stores all raw content.

---

## Cost Considerations

The dominant cost driver depends on whether the platform self-hosts classifiers or uses API-based classifiers. For API-based approaches (AWS Rekognition, Google Vision, GPT-4o mini for second-stage), costs scale directly with content volume — typically $0.001–$0.01 per piece of content depending on the modality and model used. At 10 million pieces of content per day, that is $10,000–$100,000 per day in API costs, which motivates moving to self-hosted models above a certain scale.

Self-hosted classifiers require GPU infrastructure. A fleet of GPU instances running the first-stage text classifier with batching can handle millions of classifications per hour at a fixed monthly cost that becomes cheaper per-unit than API calls above roughly 100–200 million classifications per day. The transition point from API to self-hosted is a function of volume growth and makes for a clear infrastructure architecture review trigger at scale.

Human review is the most opaque cost because it is a human labor cost rather than an infrastructure cost. Reviewer salaries, training, psychological support programs (mandatory for trust-and-safety reviewers who view harmful content regularly), and management overhead are real costs that scale with queue depth. Every percentage point of classifier accuracy improvement at the borderline threshold directly reduces reviewer hours required and has a measurable dollar value. Investing in continuous classifier improvement and training data quality is not just a product quality decision — it has a direct ROI in reduced reviewer headcount.

---

## Monitoring & Observability

The two most important operational metrics are **precision and recall per category**, tracked in production via ground truth labels from human review decisions and appeal outcomes. Precision (what fraction of suppressed content was actually a violation) measures false positive rate. Recall (what fraction of actual violations were suppressed or reviewed) measures miss rate. Both degrade after model updates if the new model was not adequately calibrated against the platform's specific content distribution. Alert when either metric changes by more than 3% day-over-day for any category — this typically indicates a calibration shift from a model update.

**Queue depth and SLA compliance** are the operational health metrics for the human review tier. Track queue depth in real time, projected time-to-empty based on current reviewer throughput, and the percentage of items that have already breached their SLA threshold. These metrics are the primary inputs to trust-and-safety operations staffing decisions.

**Decision latency** for the synchronous pre-publication path should be tracked at P95 and P99 per content type. Alert when P95 text moderation latency exceeds 250ms — this is the leading indicator of classifier service degradation before it starts failing outright. Track latency separately for the first-stage and second-stage classifiers to pinpoint which is slow.

**Appeal rate by category and by creator cohort** is a proxy for false positive rate when direct ground truth is not available. A spike in appeal rate after a model update is an early signal of a false positive regression, often appearing before the formal precision metric catches up because appeals lag decisions by hours to days. Appeal uphold rate (appeals that are decided in the creator's favor) is a direct measure of false positive rate from the human review perspective and should be tracked per classifier version.
