# Design an AI Meeting Summarizer System

## Overview

An AI meeting summarizer ingests recordings from platforms like Zoom, Microsoft Teams, and Google Meet, then produces structured outputs — a concise prose summary, a speaker-attributed transcript, a list of action items with owners and due dates, and a log of key decisions — within minutes of the meeting ending. The pipeline is almost entirely asynchronous: when a meeting ends, the recording is posted to a message queue, a worker picks it up, sends the audio through a transcription service (Whisper or Deepgram), runs speaker diarization to attribute turns to individuals, then passes the structured transcript through an LLM to extract the summary, action items, and decisions. The finished output is stored in a database, pushed to the user via a notification, synced to their calendar, and indexed for full-text and semantic search so past meetings can be queried later. End-to-end latency from meeting end to delivered summary is typically two to five minutes for an hour-long recording.

---

## Requirements

### Functional

The system connects to calendar providers (Google Calendar, Outlook) and meeting platforms (Zoom, Teams, Google Meet) via OAuth so it can automatically pull recordings when a meeting ends. It transcribes the audio, identifies who said what through speaker diarization, and produces a structured output that includes a prose summary of the meeting's key points, a bulleted action item list with the owner and deadline for each item, a decision log capturing what was agreed on and any alternatives that were considered, and a full speaker-attributed transcript. All outputs are searchable — users can query "what did we decide about the API contract in last Tuesday's architecture review" and get a cited, grounded answer. The system integrates with task management tools like Jira, Asana, and Linear so action items can be pushed directly to the right project board. Users can edit and correct the AI's output, and corrections are stored to improve future extraction quality.

### Non-Functional

The summarization pipeline needs to handle hundreds of concurrent meetings completing in overlapping windows, since most organizations cluster their calls between 10am and 3pm. Transcription accuracy must be high enough that the output is credible — WER (word error rate) below 10% for standard English meeting audio is a reasonable bar; speaker attribution accuracy should exceed 90%. The structured extraction layer must be reliable: missing an action item is a meaningful quality failure, not just an inconvenience. The system must handle audio from 15-minute standups all the way to four-hour all-hands calls without timing out or degrading. Data privacy is critical — meeting content is highly sensitive and must be encrypted at rest and in transit, with access scoped strictly to meeting participants. Processing time should scale with recording length but not linearly — a 60-minute meeting should not take 60 minutes to process.

---

## High-Level Architecture

The system has three major pipelines: an **ingestion and processing pipeline** that runs asynchronously when recordings arrive, a **query pipeline** that handles search over past meeting content, and an **integration layer** that syncs outputs to external tools.

```
                        INGESTION & PROCESSING PIPELINE

  Meeting Platform (Zoom/Teams/Meet)
            │  webhook on recording ready
            ▼
     Webhook Handler
   (validate, enqueue job)
            │
            ▼
     Message Queue (SQS/Kafka)
            │
            ▼
     Transcription Worker
    (Whisper / Deepgram API)
            │
            ▼
     Diarization Engine
  (speaker identification + attribution)
            │
            ▼
     Structured Extraction LLM
  (summary + action items + decisions)
            │
        ┌───┴───────────┐
        ▼               ▼
   Document Store    Vector DB
  (structured output) (embeddings for search)
        │
        ▼
  Notification Service ──► Calendar / Task Tool Integration
  (push / email alert)


                        QUERY PIPELINE

  User (Web UI / Slack)
            │
            ▼
     Query API
            │
            ▼
  Embedding + Hybrid Retrieval
   (vector + BM25 over transcripts)
            │
            ▼
  Re-ranker + LLM Answer
            │
            ▼
  Cited Response + Source Transcript
```

---

## Key Components

**Webhook Handler** receives events from Zoom, Teams, and Google Meet when a recording becomes available. Each platform has a slightly different payload shape — Zoom sends a recording-completed webhook with a download URL and meeting metadata; Teams requires polling the Graph API after a calendar event ends; Google Meet uses Push Notifications via the Calendar API. The handler validates the platform's HMAC signature, fetches the recording metadata, writes a job record to PostgreSQL (status: queued), and enqueues a processing job to SQS. It returns 200 immediately — meeting platform webhooks have short timeout windows and a slow handler causes duplicate retries.

**Transcription Worker** is the compute-intensive heart of the pipeline. It downloads the audio file from the platform's temporary URL, optionally pre-processes it (stereo to mono, noise reduction via a lightweight filter), and sends it to a transcription service. Deepgram's Nova-2 model is the production choice for real-time accuracy and speed — it processes audio faster than real-time and returns word-level timestamps, confidence scores, and channel-level speaker hints if the audio is multi-channel. OpenAI's Whisper (via the API or self-hosted) is the fallback and the better choice for heavily accented English or non-English meetings, since Whisper's multilingual coverage is broader. The worker segments the audio into 5-minute chunks before sending, both to stay within API payload limits and to enable parallelism across chunks.

**Diarization Engine** takes the timestamped transcript and assigns speaker labels. The baseline approach uses Deepgram's native diarization, which returns speaker IDs (Speaker 0, Speaker 1) based on voice characteristics. A higher-fidelity layer enriches this by cross-referencing meeting participant metadata — the meeting platform returns a list of attendees with their join/leave times and display names, and those time windows are used to map voice-based speaker IDs to actual people. When ambiguity exists (two participants with similar voices, or someone who called in without video), the system marks turns as "Unknown Speaker" rather than guessing wrong.

**Structured Extraction LLM** receives the full speaker-attributed transcript and produces three structured outputs in a single call using structured output mode (JSON schema enforcement). The summary is a prose paragraph of 150-300 words capturing the meeting's purpose and key outcomes. Action items are extracted as a JSON array where each item has a description, an owner matched to a participant name, a due date if mentioned, and a priority inferred from language cues like "urgent" or "by EOD." Decisions are extracted similarly — each decision captures the question that was being decided, the outcome, and any dissenting views mentioned. A secondary validation call checks the extraction for completeness and flags cases where the meeting contained explicit decision language but no decision was extracted.

**Integration Service** handles the push to external systems. When action items are confirmed, it creates tasks in the connected task management tool (Jira, Asana, Linear) using the platform's API. It adds a meeting summary link to the corresponding calendar event via the Calendar API. It posts a formatted summary to the designated Slack channel for team meetings. Each integration is idempotent — if the webhook fires twice (a real occurrence with Zoom), the second run detects that the task or summary already exists and skips creation rather than duplicating it.

---

## Data Flow

1. A meeting ends on Zoom/Teams/Meet. The platform fires a recording-ready webhook to the handler endpoint within 1-5 minutes of meeting completion.
2. The webhook handler validates the signature, records the job in PostgreSQL (status: queued), and pushes the job to SQS with the recording URL, meeting ID, participant list, and platform type.
3. A transcription worker dequeues the job, downloads the audio file to ephemeral local storage, splits it into chunks, and sends each chunk to Deepgram in parallel. Chunks are stitched back together in order using timestamp offsets.
4. The diarization engine receives the raw transcript with speaker IDs and the participant list with join/leave times. It merges these signals to produce a speaker-attributed transcript where each segment is labeled with the participant's name and timestamp.
5. The speaker-attributed transcript is formatted as a structured prompt and sent to the LLM for extraction. The model returns a JSON object with the summary, action items array, and decisions array.
6. A validation step checks the extraction for basic completeness and flags anomalies for human review.
7. The structured output is written to PostgreSQL (summary, action items, decisions) and the full transcript text is written to MongoDB. The transcript chunks are embedded and upserted to the vector database for search.
8. The notification service pushes a summary notification to each participant via their preferred channel (email, Slack DM, or in-app). The integration service syncs action items to the task tool and updates the calendar event.
9. The job status in PostgreSQL is updated to complete and the ephemeral audio file is deleted.

---

## Workflow Orchestration

The transcription and extraction pipeline is a multi-step async workflow with fan-out at the transcription stage (parallel chunk processing) and fan-in before extraction (all chunks must complete before the transcript is assembled). This dependency structure makes a simple queue inadequate — you need explicit fan-in coordination. Prefect or Temporal handle this well: each job is a workflow with individual tasks for download, transcription of each chunk, diarization, extraction, and integration. Temporal's durable execution model is particularly valuable here because audio processing jobs are long-running (5-20 minutes for a one-hour meeting) and need to survive worker crashes without restarting from scratch.

For simpler deployments, a SQS-based approach with AWS Step Functions handles the fan-out and fan-in without requiring a full workflow orchestration platform. The transcription worker sends chunk results to a result aggregator that waits for all chunks to complete before triggering the next stage. A DynamoDB counter (atomically decremented per chunk completion) signals when fan-in is ready.

The query pipeline is a synchronous request-response chain and doesn't need heavy orchestration. LangChain's LCEL handles the embed-retrieve-rerank-generate sequence cleanly, with conversation memory maintained in Redis for multi-turn search sessions.

---

## Database Design

This system needs four distinct storage layers, and getting the division of responsibility right between them prevents both data loss and expensive queries against the wrong database type.

**Vector Database (Qdrant or Pinecone)** holds embeddings of transcript chunks and the structured extraction outputs. The query pattern — "find meetings where we discussed API versioning" — is fundamentally a semantic similarity search, and no traditional index supports that efficiently. Each chunk is stored with metadata: meeting ID, date, participants, speaker label, timestamp offset, and the owning organization. The metadata filters are essential: when a user searches their meeting history, the query should only surface meetings they attended, and that ACL enforcement happens at the retrieval layer via metadata filter. Chunk size for transcripts works best at roughly 200-300 words because meeting dialogue is naturally segmented — a speaker rarely continues a single coherent thought for more than a few hundred words before there's an interruption or topic shift.

**PostgreSQL** is the source of truth for structured data: meeting records (meeting ID, title, date, duration, platform, participants, processing status), action items (ID, meeting ID, description, owner, due date, status, task tool ID), decisions (ID, meeting ID, description, outcome), and audit logs (who accessed which meeting summary and when). The relational model is exactly right here because action items have foreign keys to meetings, participants are normalized and join to users, and you need ACID guarantees when an action item is marked complete in the task tool and needs to be reflected back in the database. PostgreSQL's JSONB columns handle the variable-shape metadata from each meeting platform without needing a schema migration every time Zoom changes their webhook payload.

**MongoDB** stores the full speaker-attributed transcripts. Transcripts are large, variable-length documents that don't have a fixed schema — each segment has a speaker, start time, end time, text, and confidence score, and meetings range from a dozen segments to thousands. MongoDB's document model fits naturally: the query is always "give me the full transcript for meeting X," which is a direct document fetch by meeting ID. There are no joins needed across transcript documents. Because transcripts can be several hundred KB of JSON for long meetings, storing them in PostgreSQL as JSONB would bloat the relational database with data that never participates in relational queries. MongoDB also makes it straightforward to add new fields to the transcript schema (like sentiment scores per turn) without a migration.

**Redis** serves the hot-path: active job status (so the polling endpoint for "is my summary ready?" doesn't hit PostgreSQL on every request), the semantic query cache for meeting search, and short-lived session state for multi-turn search sessions. Meeting summaries, once generated, are unlikely to change, which makes them excellent cache candidates — once the summary is cached in Redis, the vast majority of "show me last week's summary" reads never touch the database. TTL is set to 7 days for recently generated summaries and indefinite for pinned or starred meetings that users explicitly mark as important.

---

## Caching Strategy

The most valuable cache layer is the **summary cache in Redis**. When a participant views their meeting summary, the structured output (summary text, action items, decisions) is fetched from PostgreSQL once and cached in Redis keyed by meeting ID. TTL is 7 days. Given that most meeting summary accesses happen in the first 24 hours after the meeting, a 7-day TTL ensures the first viewer pays the database cost and everyone else gets a sub-millisecond Redis hit. For organizations where the same meeting summary is viewed dozens of times (large team meetings, all-hands calls), this eliminates substantial PostgreSQL read load.

The **semantic search cache** uses the same vector-similarity approach as other RAG systems: embed the incoming search query, check cosine similarity against recently answered queries (threshold around 0.93), and return the cached result if it's close enough. Meeting search queries tend to cluster heavily — "find the meeting where we decided on the pricing model" gets asked in slightly different phrasings by multiple attendees of the same meeting. Cache hit rates of 30-50% are realistic in this domain, and each hit saves a vector search, re-ranking, and an LLM call.

**Transcription result caching** is worth implementing at the chunk level during processing. If a chunk fails during diarization or extraction and needs to be reprocessed, the transcription output shouldn't need to be regenerated from the API. Chunks are keyed by a hash of the audio bytes and cached for 24 hours — long enough to cover any retry within the processing window. This saves both latency and transcription API cost during failure recovery.

---

## Session Management

Users interact with the system through a web UI that shows their meeting history and a search interface for querying past meetings. Authentication is handled via OAuth with the user's calendar provider (Google or Microsoft). The OAuth flow produces an access token and refresh token for the calendar and meeting platform APIs, stored encrypted in PostgreSQL. The system issues its own short-lived JWT (30-minute TTL) for the web UI, containing the user ID and their organization ID. The JWT is the access credential for all API calls — it flows through the API gateway which validates it and forwards the user identity as a trusted header to backend services.

Meeting search sessions in the web UI maintain state in Redis: the current search query, the page offset for pagination, and any active filters (date range, participant, meeting type). Session TTL is 2 hours. Because meeting search is stateless from the user's perspective — refreshing the page should return the same search state — the session is backed by a URL parameter that encodes the key state, with Redis holding heavy state like large result sets that would be expensive to recompute.

The system also manages **service-to-service credentials** for platform integrations. The Zoom, Teams, and Google Meet API tokens are stored encrypted in PostgreSQL (using pgcrypto or AWS Secrets Manager) and refreshed proactively before expiry. The integration service caches the current valid token in Redis with a TTL set to 5 minutes before the token's actual expiry, so it refreshes before the first request fails rather than on failure.

---

## Flow Diagrams

### Meeting Processing Pipeline

```mermaid
flowchart TD
    A([Meeting ends on platform]) --> B[Platform fires webhook\nZoom/Teams/Meet]
    B --> C[Webhook Handler\nValidate HMAC signature]
    C --> D{Signature valid?}
    D -->|No| E([Return 401\nDrop request])
    D -->|Yes| F[Write job to PostgreSQL\nStatus: queued\nReturn 200 OK immediately]

    F --> G[Enqueue to SQS\nwith recording URL + metadata]
    G --> H[Transcription Worker\nDequeue job]
    H --> I[Download audio file\nto ephemeral storage]
    I --> J{Audio duration?}

    J -->|Under 30 min| K[Send to Deepgram\nas single request]
    J -->|Over 30 min| L[Split into 5-min chunks\nSend in parallel]

    K --> M[Receive word-level\ntranscript with speaker IDs]
    L --> M

    M --> N{Confidence score\nbelow 0.85?}
    N -->|Yes| O[Re-transcribe with\nWhisper multilingual]
    N -->|No| P[Proceed to diarization]
    O --> P

    P --> Q[Diarization Engine\nCross-reference speaker IDs\nwith participant join/leave times]
    Q --> R{All speakers identified?}
    R -->|Some unknown| S[Mark turns as\nUnknown Speaker\nDo not guess]
    R -->|All identified| T[Produce speaker-attributed\ntranscript]
    S --> T

    T --> U[Structured Extraction LLM\nGPT-4o with JSON schema\nExtract: summary + action items + decisions]
    U --> V[Validation Call\nCheck extraction completeness\nFlag anomalies]

    V --> W{Extraction passes\nvalidation?}
    W -->|Issues found| X[Flag for human review\nQueue to review inbox]
    W -->|Passes| Y[Write to PostgreSQL\nsummary + action items + decisions]

    X --> Y
    Y --> Z[Embed transcript chunks\nUpsert to Vector DB]
    Z --> AA[Notification Service\nPush summary to participants]
    AA --> AB[Integration Service\nSync action items to task tool\nUpdate calendar event]
    AB --> AC[Delete ephemeral audio\nUpdate job status: complete]
    AC --> AD([Summary available to users])
```

---

### Meeting Search Query Pipeline

```mermaid
flowchart TD
    A([User submits search query]) --> B[API Gateway\nValidate JWT\nExtract user_id + org_id]
    B --> C{Auth valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E[Embed query\ntext-embedding-3-small]

    E --> F{Semantic cache hit?\nCosine sim >= 0.93\nSame user_id filter}
    F -->|Hit| G([Return cached results])
    F -->|Miss| H[Hybrid Retrieval\nVector search ANN + BM25\nMetadata filter: user_id in participants\nDate range filter if specified]

    H --> I{Results found?}
    I -->|No matches| J([Return: no meetings found\nfor this query])
    I -->|Matches found| K[Re-ranker\nbge-reranker-v2-m3\nScore top-30 -> select top-8]

    K --> L[LLM Answer Generation\nGrounded in retrieved\ntranscript chunks]
    L --> M[Stream cited response\nwith meeting links]
    M --> N[Async: update semantic cache\nAsync: log query for analytics]
    N --> O([User sees answer\n+ source meeting references])
```

---

## API Design

The system has three API layers: the external user-facing API, internal service APIs used within the processing pipeline, and webhook endpoints for platform integrations.

### 1. External API (User-Facing)

All user-facing endpoints require a JWT in `Authorization: Bearer`. Rate limiting is enforced at the gateway — 60 requests/minute per user for read endpoints, 10 requests/minute for search (to protect against expensive vector searches being abused).

**Meetings**

```
GET  /api/v1/meetings                          — paginated meeting list, filtered by date/participant
GET  /api/v1/meetings/{meeting_id}             — full summary, action items, decisions
GET  /api/v1/meetings/{meeting_id}/transcript  — paginated speaker-attributed transcript
PATCH /api/v1/meetings/{meeting_id}            — edit summary or action items (correction flow)
GET  /api/v1/meetings/{meeting_id}/status      — processing status: queued | transcribing | extracting | complete | failed
```

**Action Items**

```
GET   /api/v1/action-items                     — list action items owned by the user, filterable by status
PATCH /api/v1/action-items/{id}                — mark complete, update due date, reassign owner
POST  /api/v1/action-items/{id}/sync           — force re-sync to task management tool
```

**Search**

```
POST /api/v1/search
Body:    { query, date_from?, date_to?, participants?: [user_id], meeting_type? }
Returns: SSE stream
  event: token   data: { token: "..." }
  event: done    data: { answer, citations: [{meeting_id, title, date, segment_text}], latency_ms }
```

The search endpoint returns Server-Sent Events for streaming — the answer is generated incrementally over the retrieved transcript chunks, and users can start reading before the full answer is ready.

**Integrations**

```
POST /api/v1/integrations/connect              — OAuth flow initiation for Zoom/Teams/Jira/Asana
GET  /api/v1/integrations                      — list connected integrations + health status
DEL  /api/v1/integrations/{integration_id}     — disconnect integration, revoke tokens
```

### 2. Internal Service APIs

These are not reachable from the public internet — they run inside the private VPC and authenticate via service-to-service tokens.

**Transcription Service**

```
POST /internal/v1/transcribe
Body:    { audio_url, language?, num_speakers?, meeting_id }
Returns: { segments: [{ speaker_id, start_ms, end_ms, text, confidence }], duration_ms }
```

**Extraction Service**

```
POST /internal/v1/extract
Body:    { transcript: [...segments], participants: [{ name, email }], meeting_title, duration_ms }
Returns: {
  summary: "...",
  action_items: [{ description, owner, due_date?, priority }],
  decisions: [{ question, outcome, dissent? }],
  extraction_confidence: 0.0-1.0
}
```

**Notification Service**

```
POST /internal/v1/notify
Body:    { meeting_id, recipients: [user_id], channel: "email" | "slack" | "in_app" }
Returns: { sent: [user_id], failed: [user_id] }
```

### 3. Webhook Endpoints

```
POST /webhooks/zoom/recording-complete         — Zoom recording ready event
POST /webhooks/teams/recording-complete        — Teams Graph API notification
POST /webhooks/gcal/push                       — Google Calendar push notification
```

Each webhook endpoint validates the platform's HMAC signature before processing. A replay protection check (store the event ID in Redis for 24 hours) prevents duplicate processing from platform retry behavior.

### 4. Tool Calling API (Agent Layer)

When users ask complex questions over meeting history, the LLM can call tools to answer precisely.

```
GET  /internal/v1/tools                        — list available tools with schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, user_id, session_id }
Returns: { result, error?, execution_ms }
```

Registered tools include `search_meetings` (semantic search filtered to the user's meetings), `get_action_items` (retrieve open action items by owner or due date), `get_decision_log` (retrieve decisions from a specific meeting or date range), and `aggregate_topics` (LLM-summarize how a recurring topic has evolved across multiple meetings). The MCP routing layer exposes these same tools to external MCP-compatible clients — `GET /mcp/v1/tools` returns tool schemas in MCP format, and `POST /mcp/v1/tools/call` routes to the same internal dispatch handler.

---

## API Gateway & Load Balancing

Every external request passes through the API gateway before reaching any application server. The gateway handles JWT validation, request routing, rate limiting, DDoS protection, and SSL termination — keeping all of that logic out of individual services.

The gateway validates JWTs on every inbound request using the signing key cached in memory (fetched from the auth service at startup, refreshed every hour). Validated tokens have the user ID and org ID extracted and forwarded as trusted headers to the API server — the app layer trusts these headers and never re-validates. Public webhook endpoints use a different auth model: they validate the platform's HMAC signature rather than a JWT, since meeting platforms cannot present a user JWT.

Rate limiting uses a token bucket implemented in Redis. Each user gets 60 requests per minute for standard API calls and 10 requests per minute for search endpoints. Each organization gets a shared pool of 2,000 requests per minute. The Redis counter is atomic (via INCR with TTL), so limits are consistent across all gateway instances even under horizontal scaling. Requests that exceed limits receive `429 Too Many Requests` with a `Retry-After` header.

Circuit breakers wrap every downstream dependency. If the transcription service starts failing, the circuit opens and new transcription jobs are held in the queue with an extended timeout rather than immediately failed — audio processing is inherently async, so a brief transcription service outage can be absorbed by the queue rather than resulting in user-visible errors. If the LLM provider fails during extraction, the circuit opens and jobs are held in a waiting state for up to 15 minutes before routing to a fallback provider. If the notification service fails, notifications are retried with exponential backoff rather than dropped. The load balancer uses least-connections routing for the query API servers (where some requests are fast cache hits and others are slow pipeline runs) and round-robin for the transcription workers (where jobs are relatively uniform in compute profile per chunk).

SSL/TLS terminates at the gateway using TLS 1.3. Backend services communicate over HTTP within the private VPC. For webhook endpoints receiving calls from external meeting platforms, TLS 1.2 minimum is enforced for compatibility. Certificate management uses AWS ACM for cloud deployments (zero-maintenance auto-renewal) or cert-manager for Kubernetes self-hosted deployments. Internal service-to-service calls use mTLS via Istio's service mesh for regulated deployments — the transcription worker calling the extraction service proves its identity with a short-lived certificate issued by the internal CA. TLS session resumption via session tickets is enabled on public endpoints — participants checking their meeting summary immediately after a meeting ends will typically have an active TLS session from their recent calendar use, making the connection overhead effectively zero.

---

## Key Design Decisions & Trade-offs

**Deepgram vs Whisper for transcription.** Deepgram's Nova-2 is faster (processes audio 30-50x faster than real-time via API), has a better pricing model for high volume, and has better native diarization support. Whisper is superior for multilingual meetings and heavily accented speech. The right call is to use Deepgram as the primary path and route to Whisper when the Deepgram confidence score is below a threshold (typically 0.85) or when the meeting metadata indicates a non-English primary language. Running both in parallel and selecting the higher-confidence transcript is more expensive but produces the best accuracy for organizations with diverse linguistic contexts.

**Speaker diarization via voice vs calendar cross-reference.** Pure voice-based diarization works well in controlled environments but fails when multiple people have similar voices, when someone joins with a noisy connection, or when a participant speaks very briefly. Cross-referencing with participant join/leave times from the meeting platform is a significant accuracy improvement for most meetings because most people join and leave in a predictable pattern. The failure mode to handle gracefully is when someone joins late or leaves early — the join/leave metadata then constrains attribution to the wrong time window. Treating the metadata as a strong prior rather than a hard constraint (with voice as a tie-breaker) produces better overall accuracy than either signal alone.

**Synchronous vs asynchronous processing.** Processing transcription and extraction asynchronously (queue-based) rather than synchronously is the right call for several reasons: it allows retries on failure without the meeting platform re-sending the webhook, it handles load spikes (many meetings ending simultaneously) by absorbing them into the queue, and it lets processing time scale with recording length without any user-facing timeout. The trade-off is that users can't get their summary instantaneously — they receive a notification when processing completes. For a 60-minute meeting, a 2-5 minute processing delay is entirely acceptable.

**Single LLM call vs multi-call extraction.** Using a single structured output call to extract the summary, action items, and decisions simultaneously is faster and cheaper than three separate calls. The risk is that a single failure loses all three outputs rather than just one. Running a single primary call with a secondary lightweight validation call afterward gives the best balance — you get single-call speed with a sanity check that catches extraction failures early enough to retry.

**Storing full transcripts in MongoDB vs PostgreSQL.** Full meeting transcripts are large and have no relational structure that benefits from foreign keys or joins. Storing them in PostgreSQL JSONB would work but adds significant storage bloat to a database whose other tables are compact and transactional. MongoDB's document model and its ability to shard by meeting ID horizontally is the better operational choice as the meeting corpus grows to millions of records.

**Privacy model: process in cloud vs on-premise.** Meeting content is among the most sensitive data in an organization — discussions about unreleased products, personnel decisions, M&A activity. Some customers will require that audio and transcript data never leave their cloud environment. Supporting a self-hosted deployment mode (with on-premise Whisper and an open-weight LLM for extraction) is an architectural investment but unlocks the enterprise segment. The transcription and extraction services should be swappable via configuration — whether they call Deepgram's cloud API or a self-hosted Whisper instance should be a configuration parameter, not a code change.

---

## Failure Modes & Mitigations

**Transcription failure mid-meeting.** If the audio download fails or the transcription API returns an error partway through chunk processing, the entire job should not be restarted. Temporal's workflow model handles this naturally — completed chunks are checkpointed and only failed chunks are retried. For queue-based approaches, individual chunk results should be stored in Redis as they complete, and the fan-in step should only retry missing chunks.

**Speaker diarization misattribution.** When a speaker is assigned the wrong name, action items extracted from their turns will have the wrong owner — a meaningful business error. The mitigation is two-layered: first, add a confidence score to every speaker attribution and surface low-confidence turns in the human review queue; second, allow participants to correct attribution in the UI, and have those corrections trigger a re-extraction of action items for that meeting.

**LLM extraction misses an action item.** Informal language, vague commitments, and action items expressed as questions ("could you handle the vendor call?") are easy for the model to miss. The mitigation is prompt engineering (instruct the model to look for both explicit and implicit commitments), the validation call (which flags meetings with dense action language but sparse extracted items), and a user correction flow where participants can add missed action items manually.

**Meeting platform webhook retries.** All major meeting platforms retry their webhooks if they don't receive a 200 response. The handler stores the platform's event ID in Redis with a 24-hour TTL — if the same event ID arrives again, it returns 200 immediately without re-enqueuing. This makes webhook processing idempotent.

**Integration sync failures.** If Jira or Asana is unavailable when action items are ready to sync, the integration service writes sync status to PostgreSQL (status: pending, synced, failed) and retries failed syncs with exponential backoff. Users can see sync status in the UI and trigger a manual re-sync.

---

## Scaling Considerations

The transcription and extraction pipeline is the primary scaling bottleneck because it's compute-heavy and has a long processing duration per job. The queue absorbs meeting completion bursts naturally — if 200 meetings end simultaneously between 11:55am and noon, the queue holds them all and workers drain them in parallel. Adding transcription workers is the first scaling lever: each worker is stateless and can process jobs independently, so horizontal scaling is straightforward. At high volume, the Deepgram API rate limits become the constraint — the solution is either an enterprise API tier or adding a self-hosted Whisper cluster for overflow traffic.

The vector database scales with the meeting corpus size. As an organization accumulates years of meeting data (potentially tens of millions of transcript chunks), the vector index must stay in memory for acceptable search latency. Qdrant's horizontal sharding allows the index to be distributed across nodes, with queries fanning out and merging at the retrieval layer. Namespacing by organization ID ensures one organization's growing corpus doesn't slow another's searches in a multi-tenant deployment.

PostgreSQL is the most straightforward component to scale. The table sizes are modest — structured action items and decisions are small records, and the volume is bounded by the number of meetings rather than the number of words spoken. Read replicas handle the summary retrieval load, with writes going only to the primary. Connection pooling via PgBouncer is essential when the number of processing workers grows — 200 concurrent workers without pooling would exhaust PostgreSQL's connection limit.

The notification service needs to handle fan-out to potentially thousands of participants simultaneously when a large all-hands meeting summary is ready. SES, SNS, or a platform like SendGrid handles this natively — they accept a send job and manage the delivery queue internally. The notification service just needs to format the message and make the API call; the platform handles actual delivery parallelism.

---

## Tech Stack

Python is the right primary language for this system — the transcription, NLP, and LLM libraries are Python-first, and the async processing workers benefit from Python's extensive Celery/Temporal ecosystem. FastAPI handles the user-facing API layer with async endpoints and automatic OpenAPI documentation. Temporal is the workflow orchestration layer for the processing pipeline — its durable execution model, retry semantics, and visibility into long-running workflows make it the right tool for multi-step audio processing jobs.

For transcription, Deepgram Nova-2 is the production choice (faster than real-time, enterprise-grade diarization, word-level timestamps). Whisper (self-hosted via faster-whisper, which runs Whisper in CTranslate2 for a 4x speed improvement over the original implementation) serves as the multilingual fallback and the on-premise option for privacy-sensitive deployments. Speaker diarization beyond what Deepgram provides natively uses pyannote.audio — an open-source diarization library that produces high-quality speaker segments from audio.

The LLM for extraction is GPT-4o with structured output mode (JSON schema enforcement on the response). Claude 3.5 Sonnet is a strong alternative — its instruction following on extraction tasks is excellent. For on-premise deployments, Llama 3.1 70B via vLLM produces acceptable extraction quality, particularly for meetings with clear structure. The embedding model for search is `text-embedding-3-small` (OpenAI) for cloud deployments and `bge-large-en-v1.5` for self-hosted.

The vector database is Qdrant (self-hosted) for teams with data residency requirements, or Pinecone Serverless for cloud deployments where operational simplicity is the priority. MongoDB Atlas handles transcripts. PostgreSQL (RDS or Cloud SQL) handles structured data. Redis (ElastiCache or Upstash) handles caching and job status. The queue is SQS for AWS-native deployments or Kafka if the organization already runs it for other event streaming. The frontend is Next.js — the meeting summary view renders markdown, handles SSE streaming for search results, and embeds a transcript viewer with playback controls.

---

## Cost Considerations

Transcription is the dominant variable cost. Deepgram Nova-2 is priced at roughly $0.0043 per minute of audio. An organization with 1,000 hours of meetings per month pays approximately $260/month in transcription alone. At that volume, negotiating an enterprise contract makes sense — enterprise tiers are meaningfully cheaper per minute. For organizations running self-hosted Whisper on GPU instances, the transcription cost becomes a fixed infrastructure cost: a single A10G GPU instance ($0.75-1.00/hour) can process audio at 20-30x real-time, meaning it can handle the transcription load for hundreds of hours of meetings per day.

LLM extraction is the second major cost. A one-hour meeting produces roughly 8,000-12,000 words of transcript, which is 10,000-16,000 tokens of input. At GPT-4o pricing, each extraction costs approximately $0.05-0.08. At 100 meetings per day, that's $5-8/day in LLM costs. Using GPT-4o mini for extraction on shorter meetings (under 30 minutes) and routing only longer, more complex meetings to GPT-4o cuts this cost significantly without measurable quality difference for straightforward standups and check-ins.

The embedding cost for search indexing is small — embedding a full meeting transcript costs under $0.001. Storage costs dominate for organizations with multi-year meeting archives: transcript storage in MongoDB and vector storage in Qdrant or Pinecone grow linearly with meeting volume. A typical one-hour meeting generates roughly 50KB of structured data and 200-400 embedded vectors. At 10,000 meetings per month, that's 500K new vectors per month — manageable on any vector database tier, but worth monitoring for organizations that retain data indefinitely.

---

## Monitoring & Observability

The most important operational metric is **end-to-end processing latency**: the time from meeting end to summary delivery. This should be tracked as a p50 and p95 by meeting duration bucket (0-30 min, 30-60 min, 60+ min). Alerting when p95 exceeds 10 minutes for a standard one-hour meeting indicates queue backup or worker bottlenecks that need immediate attention.

**Transcription accuracy** should be measured continuously using a test set of reference transcripts with known ground truth. WER (word error rate) tracked per language, per meeting platform, and per audio quality level surfaces regressions when the transcription provider changes their model. A sudden WER spike on Teams recordings could indicate an audio codec change on the platform's end.

**Extraction quality** is harder to measure automatically. A weekly sample of 50 meetings should be human-reviewed for extraction completeness — are action items being missed? Are decisions being misclassified? User correction rate (how often participants edit the AI's output) is a lagging but reliable signal: a rising correction rate means extraction quality has degraded. Track this by meeting type, meeting size, and over time.

**Integration sync reliability** — the rate at which action items successfully reach Jira/Asana/Linear — is a critical business metric because missed syncs mean action items fall through the cracks. Monitor sync success rate per integration partner, alert on sustained failure rates above 1%, and track the age of pending (unsynced) action items as a leading indicator of integration health.

**Job queue depth and worker utilization** track whether the processing pipeline is keeping up with demand. A queue depth that grows during peak hours and drains during off-hours is healthy. A queue depth that grows without draining indicates a worker scaling or downstream service problem. Set auto-scaling triggers on queue depth so additional workers spin up automatically during peak meeting hours.
