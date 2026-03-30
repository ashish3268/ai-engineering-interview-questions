# Design an AI-Powered Email Assistant

## Overview

An AI-powered email assistant connects to a user's inbox via OAuth, continuously monitors for new messages, and provides intelligent capabilities on top of the raw email stream: classifying and prioritizing incoming mail, surfacing threads that need follow-up, generating contextually aware draft replies, and integrating with calendar systems to resolve scheduling requests inline. When a new message arrives, the system indexes it into a thread-aware store, runs a lightweight classification model to score urgency and category, and optionally triggers a draft generation pipeline that streams a reply suggestion back to the user. The user can accept, edit, or discard the draft. For replies that involve scheduling, the system queries the calendar service via a tool call, checks availability, and weaves specific time slots directly into the suggested response. The whole flow — from email arrival to draft ready — typically completes in 3–6 seconds for most reply types, with streaming ensuring the user sees text appearing rather than waiting for the full draft.

---

## Requirements

### Functional

The system connects to Gmail, Outlook, and other IMAP-compatible mail providers via OAuth 2.0, reading messages and sending replies only with explicit user permission. It classifies each incoming email into categories (action required, FYI, newsletter, internal, urgent) and computes a priority score that reorders the inbox beyond naive chronological sorting. It generates contextual draft replies that incorporate the full thread history, the user's name and role, and any relevant prior conversation context. It detects scheduling requests in email body text and, when found, queries the connected calendar to propose specific available slots rather than vague suggestions. It tracks threads that have received no reply past a user-configurable threshold and surfaces follow-up reminders. Smart reply chips — short one-tap responses — are generated for common reply patterns so users can respond without opening a composition UI. PII in outbound drafts is flagged for review before sending. All of these capabilities operate across multiple mail accounts for users who have connected both work and personal inboxes.

### Non-Functional

OAuth tokens must be stored encrypted at rest and refreshed transparently without requiring re-authentication. PII handling must be explicit: email content is never used for model training without opt-in, content is processed ephemerally in memory rather than persisted in plaintext, and the system must support data residency controls for enterprise customers. The assistant must work with mailboxes of all sizes — a user with 200,000 emails should not experience degraded latency. Draft generation should produce a first token within 1 second and complete within 5 seconds for typical reply lengths. The classification pipeline should be low enough latency that it completes before the user opens the inbox notification. The system must gracefully degrade if the connected mail provider is temporarily unavailable — buffering incoming sync events rather than dropping them.

---

## High-Level Architecture

```
                    OAUTH & SYNC LAYER

  Gmail / Outlook / IMAP Provider
            │
            ▼
     OAuth Token Manager
    (refresh, encrypt, store)
            │
            ▼
     Mail Sync Service
   (poll / push webhooks)
            │
            ▼
    Inbound Email Queue
     (SQS / Pub/Sub)


                    PROCESSING PIPELINE

  Inbound Email Queue
            │
            ▼
    Email Processor
  (thread assembly, PII scan)
            │
        ┌───┴───────────┐
        ▼               ▼
  Classifier        Thread Store
  (priority,         (MongoDB)
   category)
        │
        ▼
  Draft Generator
  (LLM + tools)
        │
        ▼
  Draft Store + Push
  (stream to UI)


                    USER-FACING LAYER

  Web UI / Mobile App
            │
            ▼
     API Gateway
   (JWT, rate limit)
            │
     ┌──────┴──────┐
     ▼             ▼
  Query API    Draft API
  (inbox view) (generate,
               stream, send)
            │
            ▼
     Calendar Integration
    (Google Cal / Outlook Cal)
```

---

## Key Components

**OAuth Token Manager** handles the full OAuth 2.0 authorization code flow for connecting mail providers and stores the resulting access and refresh tokens encrypted in PostgreSQL using AES-256. It transparently refreshes tokens before they expire, retrying with exponential backoff if the provider is temporarily unavailable. This is security-critical infrastructure — the access tokens grant read and write access to users' inboxes, so they must never appear in logs or be stored in anything less than encrypted, access-controlled storage.

**Mail Sync Service** maintains a persistent connection to each linked mail account, using provider push webhooks (Gmail Pub/Sub, Outlook Change Notifications) where available and falling back to polling every 60 seconds for IMAP accounts. When a new message or thread update arrives, it normalizes the message into a canonical envelope format (from, to, cc, subject, body text, html body, attachment metadata, thread ID, provider message ID) and publishes it to the inbound email queue. This normalization is important — downstream components should not need to know whether a message came from Gmail or Outlook.

**Email Processor** consumes from the inbound queue, assembles the full thread context by fetching prior messages in the same thread from the Thread Store, runs a quick PII scan on the body, and routes to downstream services. Thread assembly is the critical operation here: when the LLM later generates a draft, it needs the full conversation history, not just the latest message in isolation. The processor is also responsible for deduplication — if the sync service accidentally delivers the same message twice, idempotency keys on the queue prevent it from being processed twice.

**Classifier** runs a small, fast model (a fine-tuned DistilBERT or a GPT-4o mini call with a tight classification prompt) to assign each email a category and urgency score. The category taxonomy covers action required, FYI, newsletter/marketing, scheduling request, internal team message, and external business. Urgency scoring combines signals from the sender (VIP list, manager, external customer), subject line keywords, and body text patterns. The classifier must be fast — it needs to complete before the user dismisses the push notification — so keeping it on a fine-tuned small model rather than a frontier LLM is the right trade-off here. Classification results feed back into the Thread Store as metadata and update the user's inbox priority ordering.

**Draft Generator** is the most sophisticated component. When a user requests a draft reply (or when auto-draft is enabled and urgency is above threshold), it assembles a prompt containing the full thread history, the user's name, role, writing style examples from past sent emails, any relevant calendar context, and the assistant's persona instructions. For scheduling requests detected by the classifier, the generator issues a tool call to the Calendar Integration service to fetch available slots before writing the draft. The response streams back to the UI via SSE so the user sees the draft build in real time rather than waiting for the complete text.

**Calendar Integration** is exposed as a tool the Draft Generator can call. It connects to Google Calendar or Outlook Calendar using the user's OAuth-linked calendar credentials, fetches free/busy windows for the next two weeks filtered to working hours, and returns a structured list of available slots. The generator uses this to propose concrete meeting times directly in the draft rather than writing "let me know what works for you," which turns one email into a scheduling chain.

---

## Data Flow

**Inbound email sync:**
1. The mail provider sends a push notification or the sync service polls and detects a new message
2. The sync service fetches the full message content using the provider's API with the stored access token
3. The message is normalized into canonical format and published to the inbound email queue
4. The email processor dequeues the message, fetches thread history from the Thread Store, and stores the new message
5. The classifier runs on the new message and updates priority score and category metadata in the Thread Store
6. If the user has auto-draft enabled and urgency is above threshold, a draft generation job is enqueued
7. The UI is notified via WebSocket push that the inbox view has changed and a new message is available

**Draft generation request:**
1. User opens a thread in the UI and clicks "Generate Draft" (or auto-draft kicks in from the queue)
2. The API server fetches the full thread from the Thread Store
3. If the classifier detected a scheduling request, the Draft Generator calls the Calendar Integration tool to fetch available slots
4. The Draft Generator assembles the full prompt: system persona, thread history, user writing style, available slots if applicable
5. The LLM generates the reply, streaming tokens back via SSE
6. The UI renders the draft token by token
7. The draft is stored in the Draft Store (Redis for active edits, PostgreSQL for persistence) with a pending status
8. The user edits, approves, and sends — or discards the draft
9. On send, the API server calls the mail provider's send API using the stored access token
10. The sent message is logged with the thread ID, draft ID, and timestamp for follow-up tracking

**Follow-up reminder:**
1. A scheduled job (runs every hour) scans the Thread Store for threads where the user sent the last message, urgency was marked as action-required, and no reply has been received in N days
2. Eligible threads are surfaced as reminders in the UI with a pre-generated one-liner summarizing what the thread was about

---

## Workflow Orchestration

Draft generation is an orchestrated pipeline with conditional branches — not a single LLM call — and the orchestration logic determines the quality of the output. The high-level flow is: detect scheduling intent → conditionally fetch calendar → assemble context → call LLM with optional tool calls → post-process and stream. For teams building this in Python, LangChain's LCEL or a direct implementation using the OpenAI function-calling API handles the tool call loop cleanly. The scheduling tool call is the most common conditional branch and needs to be tight — a calendar API roundtrip adds latency before the first token appears, so it should be parallelized with any other context-fetching work wherever possible.

The background processing pipeline — email sync, classification, and deferred draft generation — is orchestrated through a queue-based system rather than a DAG tool like Airflow. The reason is that these are event-driven, short-lived tasks that arrive continuously and need to be processed quickly. SQS or Google Pub/Sub handles the fan-out naturally. Celery or Lambda functions handle the workers. Each step is independently retriable, which matters for transient failures like the classifier API being momentarily unavailable. The key orchestration invariant is that every inbound email must eventually be classified and stored, even if draft generation fails — classification is non-optional, draft generation is best-effort.

For the more complex multi-step pipelines (user onboarding, where you need to fetch the last 90 days of sent emails to build a writing style profile), a Prefect or Airflow workflow handles the one-time fan-out across potentially thousands of messages gracefully, with visibility into progress and retry on partial failure.

---

## Database Design

The system needs five distinct storage layers, each chosen for a specific access pattern.

**Thread Store — MongoDB** is the primary store for email threads and messages. Email threads are naturally document-shaped: a thread has a variable array of messages, each with different participants, attachments, metadata, and text content. Joins are never needed — the access pattern is always "give me all messages in thread X" or "give me threads for user Y sorted by priority." MongoDB's document model handles this naturally, and it scales horizontally if a user's corpus grows very large. Thread documents store the normalized message text, provider-specific IDs for deduplication, classification metadata (category, urgency, detected intents), draft IDs if drafts have been generated, and follow-up state (awaiting reply, reminded). The text of email bodies is stored here rather than in a relational database because the schema is variable — some messages have HTML bodies, some are plain text, some have attachment references, some have quoted reply blocks that need to be stripped for the LLM context.

**Vector Store — pgvector on PostgreSQL or Qdrant** stores embeddings of email thread summaries and body text for semantic search. This powers two features: the "search my email" capability where a user can ask a natural language question and find relevant threads, and the writing style retrieval where the system finds examples of past emails to similar recipients or on similar topics to inform the draft generator's style. The corpus size per user is manageable (most users have under 100,000 emails), which means pgvector is a practical choice that avoids adding a separate vector database to the stack. For enterprise deployments with heavy search load across many users, a dedicated Qdrant instance is better.

**PostgreSQL** holds the structured, transactional data: user accounts, linked mail account credentials (encrypted), OAuth tokens (encrypted with per-user keys), draft history (draft ID, thread ID, model used, accepted/rejected/edited outcome), follow-up reminders, and audit logs. OAuth tokens are the most security-sensitive data in the entire system — they are stored in a dedicated table with column-level encryption and accessed only through a dedicated token service, never joined or exposed through general-purpose queries. The draft outcome data (accepted, rejected, edited before sending) is gold for fine-tuning and quality evaluation, so it is persisted with care.

**Redis** serves the active session layer and several caches. Active draft editing sessions are held in Redis with a 30-minute TTL — when a user is actively editing a generated draft, the current state lives in Redis for low-latency reads and updates. The semantic cache stores query embeddings and results for inbox search, since many users search for the same types of email repeatedly. The classification result cache stores category and urgency scores keyed by message hash, so if the sync service delivers a duplicate message, classification is not re-run. Redis Streams can serve as the internal message queue for lower-volume deployments as an alternative to SQS.

**Draft Store — Redis (active) + PostgreSQL (persistent)** is a two-tier design for drafts specifically. While a user is actively editing a generated draft, the current text lives in Redis for instant reads. On save or send, it is flushed to PostgreSQL. This prevents the common scenario where a user is editing a draft and a page refresh causes them to lose their changes — Redis has the live state, PostgreSQL has the durable record.

---

## Caching Strategy

The most valuable cache layer is the **writing style cache**. The system needs writing style examples from the user's sent mail to personalize drafts. Fetching, embedding, and retrieving these examples for every draft request would add significant latency. Instead, a per-user style profile is built asynchronously when the account is first connected and refreshed nightly. It stores the 20 most representative sent-email examples indexed by recipient relationship (manager, colleague, customer, vendor) in Redis with a 24-hour TTL. Draft generation reads from this cache synchronously with a fallback to a generic style if the cache is cold.

**Semantic search cache (Redis)** stores the embedding and result set for inbox search queries. Enterprise users often run the same search repeatedly ("find all emails from legal," "emails about contract renewal"). Cosine similarity matching at a 0.93 threshold means minor rephrasing still hits the cache. TTL is 15 minutes — short enough to reflect new incoming mail without holding stale results too long.

**OAuth token cache (Redis, per-account)** stores the current access token in memory so that every mail API call does not need to decrypt the database-stored token. The cached token has a TTL 5 minutes shorter than the actual token expiry, ensuring a refresh happens before the live token becomes invalid. This is a performance optimization and a security boundary: the in-memory token is never written to disk and vanishes when the instance restarts.

**LLM response cache (Redis, by thread hash + user ID)** is a narrow cache for cases where the same thread in the same state is requested multiple times — a user who opens a thread, looks at the draft, closes it, and reopens it should not trigger a second LLM call. The cache key is a hash of the thread content and user ID, with a 10-minute TTL. This mostly covers the impatient-double-click case rather than generating significant savings, but it prevents redundant LLM spend and feels snappy to the user.

---

## Session Management

Session management in the email assistant covers two distinct contexts: the user's authenticated API session (who you are and what accounts you can access) and the draft editing session (what draft you're currently working on and its current state).

**Authentication session:** The user authenticates via the application's identity provider (Auth0, Cognito, or similar), which issues a JWT with a 15-minute expiry. The JWT payload carries the user ID and a list of linked mail account IDs so the API layer knows which accounts to query. Refresh tokens are stored in HTTP-only cookies and exchanged for new JWTs silently in the background. The API server is fully stateless — it validates the JWT signature on every request and trusts the payload without a database lookup, which means any instance can serve any user without affinity routing.

**Linked account session:** Each linked mail account has its own OAuth session, tracked in PostgreSQL. The token manager maintains a background refresh loop per account, refreshing access tokens 5 minutes before expiry. If a refresh fails (user revoked access, token invalidated), the account is marked as disconnected and the user is notified through an in-app banner on their next login. Failed refresh attempts are retried three times with exponential backoff before marking as disconnected.

**Draft editing session:** When a user opens a draft for editing, a draft session record is created in Redis with the draft ID, thread ID, current draft text, and a 30-minute sliding TTL. Every keystroke (debounced to 500ms) sends a PATCH request that updates the Redis record. On close, navigate away, or TTL expiry, the draft is flushed to PostgreSQL with whatever state it had at that point. If the user returns within the TTL window, the active state is in Redis and loads instantly. If the TTL has expired, the last saved state from PostgreSQL is loaded.

---

## Flow Diagrams

### Draft Generation Pipeline

```mermaid
flowchart TD
    A([User requests draft / auto-draft triggered]) --> B[API Gateway\nValidate JWT\nExtract user_id + account_ids]
    B --> C{Auth valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E[Fetch thread from MongoDB\nAssemble full message history]

    E --> F{Draft already cached\nin Redis - same thread hash?}
    F -->|Cache hit| G([Return cached draft\nStream to UI])
    F -->|Cache miss| H[PII Scanner\nScan thread content\nFlag sensitive spans]

    H --> I{PII sensitivity level?}
    I -->|High - SSN, medical, financial| J[Redact before sending to LLM\nFlag for user review]
    I -->|Low or none| K[Continue]
    J --> K

    K --> L[Load writing style cache from Redis\n20 style examples for this recipient type]
    L --> M{Style cache warm?}
    M -->|Cold cache| N[Fetch style examples from Vector Store\nWarm cache async]
    M -->|Warm| O[Proceed]
    N --> O

    O --> P{Scheduling intent\ndetected by classifier?}
    P -->|Yes| Q[Call Calendar Tool\nFetch free/busy next 14 days\nFilter to working hours]
    P -->|No| R[Skip calendar fetch]
    Q --> S[Available slots returned]
    R --> S

    S --> T[Build prompt\nThread history + style examples\n+ slots if applicable + persona]
    T --> U[LLM - GPT-4o\nGenerate draft reply\nStream tokens via SSE]

    U --> V{LLM emits tool call?}
    V -->|Yes| W[Execute tool call\nFetch result\nContinue generation]
    W --> U
    V -->|No - generation complete| X[Output guardrail\nCheck: PII in draft\nCheck: hallucinated facts\nCheck: tone alignment]

    X --> Y{Issues found?}
    Y -->|PII in draft| Z[Redact PII spans\nFlag for user review]
    Y -->|Clean| AA[Stream final draft to UI via SSE\nCache in Redis - 10 min TTL]
    Z --> AA

    AA --> AB[Store draft in PostgreSQL\nstatus = pending_review]
    AB --> AC([User sees draft\nEdit / Accept / Discard])

    AC --> AD{User action?}
    AD -->|Accept and send| AE[POST to mail provider API\nLog outcome = accepted]
    AD -->|Edit then send| AF[Log outcome = edited\nDiff original vs final for quality eval]
    AD -->|Discard| AG[Log outcome = discarded\nStore for quality eval]
```

---

### Email Inbound Processing

```mermaid
flowchart TD
    A([Mail provider push / polling detects new message]) --> B[Mail Sync Service\nFetch message via provider API\nNormalize to canonical format]
    B --> C{Message already processed?\nDedup check by provider message ID}
    C -->|Duplicate| D([Discard - idempotent])
    C -->|New message| E[Publish to Inbound Queue\nSQS / Pub/Sub]

    E --> F[Email Processor\nDequeue message\nFetch thread history from MongoDB]
    F --> G[Upsert message to Thread Store\nMongoDB - append to thread document]

    G --> H[Run Classifier\nGPT-4o mini or fine-tuned DistilBERT\nCategory + urgency score + intents]

    H --> I{Classification result}
    I -->|Newsletter / marketing| J[Mark low priority\nNo draft generation]
    I -->|Action required - high urgency| K[Update priority score\nConsider auto-draft]
    I -->|Scheduling request detected| L[Flag scheduling intent\nUpdate priority score]
    I -->|FYI / internal| M[Update priority score\nNo auto-draft]

    J --> N[Notify UI via WebSocket\nInbox refresh]
    M --> N
    K --> O{Auto-draft enabled\nfor this user?}
    L --> O
    O -->|Yes| P[Enqueue Draft Generation Job\nCelery / SQS]
    O -->|No| N
    P --> N

    N --> Q{Follow-up tracking needed?}
    Q -->|User last to reply\nno response received| R[Set follow-up timer\nin Thread Store metadata]
    Q -->|Reply received| S[Clear follow-up timer\nif one was set]
    R --> T([Processing complete])
    S --> T
```

---

## API Design

The system has three distinct API layers: the external user-facing API that the web and mobile clients call, internal service APIs for the processing pipeline components, and the tool calling API that the Draft Generator uses during generation.

### 1. External API (User-Facing)

All external endpoints require a JWT in `Authorization: Bearer`. Rate limited at the gateway. Draft generation returns a Server-Sent Events stream.

**Drafts**

```
POST /api/v1/drafts/generate
Body:    { thread_id, account_id, style?: "formal"|"casual"|"brief" }
Returns: SSE stream
  event: token     data: { token: "Hi Sarah," }
  event: done      data: { draft_id, draft_text, calendar_slots_used: bool,
                           pii_flagged: bool, model_used, latency_ms }

GET  /api/v1/drafts/{draft_id}           — fetch saved draft state
PATCH /api/v1/drafts/{draft_id}          — update draft text (autosave, debounced)
POST /api/v1/drafts/{draft_id}/send      — send draft via mail provider API
DEL  /api/v1/drafts/{draft_id}           — discard draft, log outcome
```

**Inbox**

```
GET  /api/v1/inbox
Query:   { account_id, filter: "all"|"action_required"|"unread",
           sort: "priority"|"date", cursor, limit }
Returns: { threads: [{thread_id, subject, participants, urgency_score,
           category, unread_count, latest_snippet, follow_up_due_at}],
           next_cursor }

GET  /api/v1/threads/{thread_id}         — full thread with all messages
POST /api/v1/inbox/search                — semantic search over linked mailboxes
Body:    { query, account_ids[], date_range? }
Returns: { threads: [matching thread summaries with relevance scores] }
```

**Accounts (OAuth)**

```
POST /api/v1/accounts/connect
Body:    { provider: "gmail"|"outlook"|"imap", auth_code }
Returns: { account_id, email, sync_status: "initializing" }

GET  /api/v1/accounts                    — list linked accounts + sync status
DEL  /api/v1/accounts/{account_id}       — disconnect, revoke tokens, delete data
```

### 2. Internal Service APIs

These run inside the private VPC and are not reachable from the public internet. Service-to-service authentication uses short-lived mTLS certificates rather than user JWTs.

**Classifier Service**

```
POST /internal/v1/classify
Body:    { message_text, subject, sender, thread_history_summary, user_id }
Returns: {
  category: "action_required"|"fyi"|"scheduling"|"newsletter"|"internal",
  urgency: 0.0–1.0,
  intents: ["scheduling_request", "question", "approval_needed"],
  is_reply_needed: bool,
  confidence: 0.0–1.0
}
```

The classifier must return in under 50ms to complete before the push notification is dismissed — this latency target is why it uses a fine-tuned small model rather than a frontier LLM call.

**Writing Style Service**

```
POST /internal/v1/style/profile
Body:    { user_id, recipient_type: "manager"|"colleague"|"customer"|"vendor" }
Returns: { examples: [{ subject, body_excerpt, tone_tags }], cached_at }
```

### 3. Tool Calling API (Agent Layer)

During draft generation, the LLM may emit tool calls that the orchestration layer executes and feeds back into the model context. The tool registry is loaded at startup and cached.

```
GET  /internal/v1/tools                  — list available tools + JSON schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, user_id, session_id }
Returns: { result, error?, execution_ms }
```

Registered tools: `get_calendar_availability` (fetch free/busy slots for the next N days), `get_contact_context` (fetch CRM relationship data for the sender), `lookup_thread_history` (sub-query into older email history for multi-hop context), `get_company_signature` (fetch the user's configured email signature for appending to the draft).

### MCP Server Routing

The tool layer also serves as an MCP server so external LLM clients (Claude Desktop, Cursor) can invoke email assistant capabilities directly. `GET /mcp/v1/tools` returns the discovery manifest and `POST /mcp/v1/tools/call` dispatches to the internal tool execution layer with standard MCP protocol translation. This means an external client can ask "draft a reply to Sarah's email about the contract" and the MCP integration handles thread fetch and draft generation without custom integration.

### Latency Optimization

Pre-fetching the thread from MongoDB and the style cache from Redis in parallel before the LLM call begins saves 200–400ms on most requests. The calendar availability fetch, when needed, is the largest potential latency spike at 300–800ms round-trip to the calendar provider. Where possible this is pre-fetched speculatively when the classifier marks an incoming email as a scheduling request, so by the time the user clicks "Generate Draft," the slots are already in Redis. The SSE stream ensures users see a first token within 1 second even when pre-fetching takes longer.

---

## API Gateway & Load Balancing

Every external request passes through the API gateway before reaching any application service. The gateway handles JWT validation, extracting `user_id` and `account_ids` from the validated payload and forwarding them as trusted headers so application servers never deal with raw tokens. Route-level rules enforce that `/internal/v1/*` is unreachable from the public internet — internal services communicate only over the private VPC. `/webhooks/*` routes to the webhook handler with a separate rate limit since mail provider notification traffic patterns are different from user-facing API traffic.

SSL/TLS terminates at the gateway using TLS 1.3 exclusively, which reduces the handshake to a single round trip. TLS session resumption via session tickets eliminates handshake overhead for returning users entirely. The SSE streaming endpoint runs over a persistent HTTP/2 connection — once established, the token stream flows with no additional handshake per token. Certificate management uses AWS ACM for cloud deployments (managed, auto-renewed) or cert-manager with Let's Encrypt for self-hosted Kubernetes. Certificate expiry alerts fire at 30, 14, and 7 days before expiry as a safety net on top of automation. The `Strict-Transport-Security` header is set with a 1-year max-age across all response paths.

Rate limiting uses a token bucket in Redis: draft generation is capped at 20 requests per hour per user (since each triggers an expensive LLM call), while inbox read and search endpoints allow 100 requests per minute. The gateway atomically decrements the token bucket via Redis INCR with a rolling TTL, returning `429 Too Many Requests` with a `Retry-After` header on exhaustion. Internal services behind the VPC have their own concurrency limits enforced by semaphore-based caps at the application layer.

Circuit breakers wrap every downstream dependency. If the mail provider API returns errors above threshold, the circuit for that account opens and sync pauses gracefully — the user sees a "sync paused" status rather than repeated timeout errors. If the LLM provider circuit opens, draft generation falls back to a secondary model (Claude Haiku or GPT-4o mini) at reduced quality, clearly labeled in the UI. The classifier circuit opening means emails are stored unclassified and reclassified when the service recovers — classification is best-effort for prioritization, so this degrades gracefully. For internal service-to-service communication, Istio enforces mTLS transparently with short-lived certificates (24-hour TTL) from the internal CA, rotating automatically at the mesh layer.

---

## Key Design Decisions & Trade-offs

**OAuth access vs. data privacy tension.** The system needs to read email bodies to provide value, but those bodies contain sensitive business and personal information. The design choice is to process content ephemerally — never store email body text in plaintext in a queryable database, never log it, and give users a clear data deletion path. This trades off some analytical capability (you cannot run aggregate analytics over body text) for the trust that is essential for users to connect their real inbox. Enterprise customers additionally get data residency controls that pin their data to a specific cloud region.

**Fine-tuned small classifier vs. frontier LLM for classification.** Running a frontier LLM for every classification call would be accurate but expensive and slow. The classifier runs on every inbound email, including newsletters that arrive in bulk. A fine-tuned DistilBERT or GPT-4o mini with a tight prompt classifies at under 50ms and costs a fraction of a cent per call. The trade-off is that edge cases (ambiguous tone, non-English email) are handled less gracefully. The mitigation is to route low-confidence classifications to GPT-4o mini for a second-pass, paying the frontier model cost only when the small model is uncertain.

**Auto-draft vs. on-demand generation.** Auto-generating drafts for every incoming email creates LLM spend for emails the user will never reply to, and creates a notification burden if the user gets many low-urgency emails. The design choice is to reserve auto-draft for emails the classifier marks as high urgency or scheduling requests, defaulting to on-demand draft generation for everything else. This dramatically reduces LLM spend while preserving the highest-value use case.

**Thread store in MongoDB vs. relational database.** Email threads are variable-structure documents with nested message arrays, attachment references, and evolving metadata. Modeling this in a relational schema creates unnecessary complexity for no gain — the access pattern is always "load the whole thread." MongoDB's document model matches the natural structure of an email thread and avoids join overhead. The trade-off is weaker ACID guarantees, but email thread writes are not transactional by nature.

**Streaming SSE for draft generation.** Waiting 4–6 seconds for a complete draft before showing anything creates a perception of sluggishness. Streaming tokens as they are generated makes the assistant feel responsive — users start reading and mentally processing the draft while it is still being written. The output guardrail that checks the full draft for PII or issues can only run after generation completes, so it triggers a warning overlay post-generation rather than blocking individual tokens. This is an accepted trade-off: slightly weaker safety enforcement in exchange for dramatically better perceived responsiveness.

**Writing style personalization as a background job.** Building a writing style profile requires processing the user's sent mail history, which can be thousands of emails. Doing this synchronously on first draft request would be unacceptable. Instead it runs as an async background job when the account is first connected and refreshes nightly. New users get a generic-style draft for their first few uses until the profile is built, with a progress indicator in the UI managing the expectation.

---

## Failure Modes & Mitigations

**OAuth token expiry or revocation.** If a user revokes access to their mail account from the provider side, the stored token becomes invalid. All mail provider API calls check for 401 responses and immediately mark the account as disconnected, notify the user in-app, and stop attempting sync. The system does not retry indefinitely against an invalid token.

**Mail provider rate limiting.** Gmail and Outlook have aggressive per-user API quotas. Bulk initial sync can easily hit these limits. The initial sync runs with exponential backoff and respects `Retry-After` headers. Ongoing sync is lightweight (push webhooks plus single-message fetches) and well within quota. Per-provider rate limit counters are tracked in Redis and checked before making API calls during bulk operations.

**LLM hallucinations in drafts.** The LLM might generate factually incorrect content — wrong meeting times, wrong contact names, fabricated commitments. Since drafts are user-reviewed before sending this is less catastrophic than in a fully autonomous system, but it damages trust. The output guardrail checks that specific facts in the draft (dates, names, times) are either grounded in the thread history or came from a tool call result. Uncertain drafts are flagged with a "please verify the details in this draft" notice.

**Calendar integration failures.** If the calendar API is unavailable when a scheduling request arrives, the draft generator handles missing slots gracefully by falling back to a vague scheduling suggestion ("let me know what works for you this week") with a note in the UI that calendar availability could not be fetched.

**Data sync gaps after provider outage.** If the mail provider's push notification system has an outage, the sync service falls back to polling. On reconnect after a failure, the sync service fetches all messages received since the last successful sync timestamp (stored in PostgreSQL per account) to backfill the gap.

---

## Scaling Considerations

The Mail Sync Service needs horizontal scaling once the number of linked accounts exceeds what a single instance can maintain. A consistent hash ring on account ID routes each account to a stable instance, with rebalancing handled on instance addition or removal. The sync queue naturally handles fan-out downstream regardless of how many sync service instances are producing messages.

The Draft Generator is the most expensive component per-request due to LLM costs. Horizontal scaling of the API servers is straightforward since they are stateless. The bottleneck at scale is the LLM provider's per-organization token rate limit. Mitigation strategies in order of preference: maximize semantic cache hit rate to reduce LLM calls, route low-complexity drafts to GPT-4o mini (10x cheaper, comparable quality for short replies), and implement a second-tier LLM provider as overflow capacity with automatic routing when the primary is rate-limited.

MongoDB scales horizontally via sharding on `user_id`. All of a user's threads and messages live on the same shard, so queries for a specific user never fan out. TTL indexes expire soft-deleted thread documents according to the user's retention policy. Redis Cluster handles session and cache data at scale, with aggressive TTL management (style caches expire after 7 days of inactivity, draft sessions after 30 minutes of inactivity) to bound memory usage.

---

## Tech Stack

**Backend:** Python with FastAPI for the async API layer — the LLM calls and mail provider API calls are all I/O-bound so async request handling is essential. Celery with Redis as the broker for background workers (classification, style building, deferred draft generation). The draft generation service uses the OpenAI Python SDK directly with the native function-calling API rather than LangChain — the orchestration logic is straightforward enough that the abstraction adds more complexity than it removes.

**AI layer:** GPT-4o for draft generation (best instruction-following and writing quality). GPT-4o mini for classification fallback. A fine-tuned DistilBERT for primary classification (local inference, no API cost). `text-embedding-3-small` for writing style similarity and inbox semantic search.

**Mail provider integration:** Google Gmail API via `google-auth` and `google-api-python-client`. Microsoft Graph API for Outlook. IMAPClient for generic IMAP providers.

**Storage:** MongoDB Atlas for the Thread Store. PostgreSQL (RDS) for structured data and audit logs. Redis (ElastiCache) for sessions and caching. pgvector on PostgreSQL for the embedding store, consolidating the vector search with the relational store at typical scale.

**UI:** Next.js (React) for the web application with the native `EventSource` API for consuming SSE streams. React Query for inbox data fetching with optimistic updates.

---

## Cost Considerations

Draft generation is by far the largest cost driver. A typical draft generation call uses 3,000–6,000 input tokens (thread history, style examples, system prompt) and generates 200–500 output tokens for a reply. At GPT-4o pricing, that is roughly $0.03–$0.06 per draft. The primary levers are model routing (short replies and smart chips via GPT-4o mini at roughly 10% the cost) and the LLM response cache (preventing duplicate generation for the same thread). Targeting these optimizations realistically cuts costs by 40–50%.

Classification costs are negligible because the fine-tuned small model runs locally with no per-call API cost. Calendar API calls are free within Google's and Microsoft's quota limits. The one-time style profile build at onboarding costs a few cents per user for the embedding step. Infrastructure costs (compute, MongoDB Atlas, Redis, PostgreSQL) typically exceed LLM costs at lower scale but are dominated by LLM costs above a few thousand daily active users.

---

## Monitoring & Observability

**Draft quality metrics** are the most important signals. Track acceptance rate (what fraction of generated drafts are sent without major edits), edit distance between generated draft and final sent email (lower is better), and discard rate. These metrics tracked per user segment and per email category give the clearest signal on whether the assistant is generating useful drafts. A sudden drop in acceptance rate often means a model update changed behavior or a specific email type is being handled poorly.

**Pipeline latency breakdown** should be tracked per stage: OAuth token fetch latency, thread load latency from MongoDB, style cache hit/miss rate, calendar tool call latency, LLM time to first token (TTFT), and total generation time. The TTFT is the metric users feel most directly. Alert on p95 TTFT exceeding 2 seconds.

**Sync health** is easy to overlook but critical. Track sync lag per account (time between message arrival at provider and message indexed in Thread Store), number of accounts in error state, and OAuth token refresh failure rate. A rising sync lag indicates the mail provider is throttling the sync service.

**Security events** deserve a dedicated alert channel: any OAuth token that fails validation after being successfully stored, any API call that returns 403 from the mail provider (scope violation), and any draft flagged with high-confidence PII detection. These are potential security incidents that need immediate attention rather than just metric dashboards.
