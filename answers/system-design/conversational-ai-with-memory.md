# Design a Conversational AI System with Memory Across Sessions

## Overview

A conversational AI system with persistent memory maintains coherent context about a user not just within a single conversation, but across all conversations over time — building up a persistent model of who the user is, what they care about, what they've discussed before, and what they prefer. A typical request flows like this: when a user sends a message, the system retrieves relevant memories from three distinct memory layers — episodic memory (what happened in past conversations), semantic memory (stable facts about the user), and working memory (the current in-progress conversation) — selects and compresses the most relevant cross-session context to inject into the prompt, calls the LLM with this enriched context, and generates a response that feels coherent with the full history of the relationship, not just the last few turns. After the response, the system extracts new facts and experiences worth remembering, scores their relevance for future retrieval, and writes them to the appropriate memory store. Over time, the system also compresses older episodic memories into summaries, and users can view, edit, or delete their memory profile to maintain privacy control.

---

## Requirements

### Functional

The system maintains three distinct memory types: episodic memory (specific past conversations and events, answerable as "what did we discuss last Tuesday?"), semantic memory (persistent facts about the user: preferences, name, location, recurring topics, stated goals), and working memory (the current session's in-progress context). It retrieves relevant cross-session memories based on the current conversation context, not just the most recent sessions. It compresses older memories to prevent unbounded growth while preserving important information. It scores memory relevance so the most pertinent context is injected first when the context window is constrained. Users can view, edit, and delete stored memories at any time — this is both a privacy requirement and a usability feature. It also respects explicit user instructions about what not to remember ("don't remember my medical history") and applies forgetting controls based on configurable retention windows.

### Non-Functional

The system must retrieve and inject cross-session context within the normal query latency budget — memory retrieval cannot add more than 200ms to the end-to-end latency. Memory storage must scale to millions of users, each with potentially hundreds of conversations and thousands of stored facts. Memory privacy is a hard requirement: one user's memories must never be accessible to another user, even in a multi-tenant deployment. The memory store must be resilient to data loss — a user who has been using the system for a year expects their history to persist reliably. Memory operations must be idempotent: if a fact is extracted from a conversation twice (due to a retry), it should not be stored twice. The system must handle the user explicitly correcting previously stored information: "Actually, I live in Seattle now, not Portland."

---

## High-Level Architecture

The system has three memory layers with different storage backends and access patterns, coordinated by a Memory Manager that sits between the conversation pipeline and the storage tier.

```
  User (Web / Mobile / API)
            │
            ▼
       API Gateway
       JWT Validation
            │
            ▼
   Conversation Orchestrator
            │
        ┌───┴────────────────────┐
        ▼                        ▼
  Memory Retrieval           Working Memory
  (cross-session context)    (current session)
        │                        │
    ┌───┴────┐                   │
    ▼        ▼                   │
Episodic  Semantic               │
Memory    Memory                 │
(vector   (key-value             │
 + time)   facts DB)             │
        │                        │
        └──────────┬─────────────┘
                   ▼
           Context Assembler
       (relevance rank + compress)
                   ▼
              LLM Call
                   ▼
              Response
                   ▼
       Memory Extraction Worker
       (async, after response)
                   │
          ┌────────┴────────┐
          ▼                 ▼
   Episodic Memory    Semantic Memory
   Writer             Updater
   (embed + store)    (upsert facts)
```

---

## Key Components

**Conversation Orchestrator** is the central coordinator. It receives the user's message, triggers memory retrieval in parallel with session loading, assembles the enriched context, calls the LLM, streams the response to the user, and asynchronously triggers memory extraction after the response is sent. The orchestrator's job is to keep the request on the critical path fast — memory retrieval and working memory load happen in parallel, and memory extraction never blocks the response.

**Episodic Memory** stores specific experiences and conversations as timestamped, embedded records. Think of it as the system's "diary" for each user — not the full transcript, but meaningful summaries of past conversations: "User mentioned they are preparing for a job interview at a startup," "User was frustrated with the onboarding flow of Product X," "User asked for help writing a thank-you note for a job they got." Each episodic memory has an embedding (for semantic retrieval), a timestamp (for recency scoring), a source session ID, and an importance score assigned by the extraction LLM. Episodic memories degrade in retrieval priority over time unless they're referenced again in a new conversation (which refreshes their relevance score). Older episodic memories that haven't been referenced in a configurable window are candidates for compression — multiple related episodes are summarized into a single higher-level memory.

**Semantic Memory** stores stable facts about the user in a structured key-value format: name, location, occupation, preferences, goals, recurring topics, and any other user-specific attributes the system has inferred or been explicitly told. Unlike episodic memory, semantic memory doesn't degrade with time — the fact that the user prefers concise answers doesn't become less relevant just because it was learned a year ago. Semantic memory is updated rather than appended — when the user says they moved from Portland to Seattle, the location fact is overwritten, not duplicated. The system also stores the provenance of each semantic fact (which conversation it was learned from) and the confidence level (explicitly stated by the user versus inferred from context).

**Working Memory** is the current session's in-progress state: the full conversation history for this session, any temporary context the user has established ("for the rest of this conversation, assume I'm talking about Python 3"), and any short-lived preferences expressed in this session. Working memory lives entirely in Redis with a sliding TTL (typically 30–60 minutes of inactivity). When the session ends or expires, the working memory becomes the raw material for the episodic memory extraction step.

**Memory Retrieval** operates as a hybrid retrieval system that pulls from all three memory layers simultaneously. For episodic memory, it runs a semantic similarity search against the user's stored episode embeddings using the current conversation context as the query, filtered to that user's namespace in the vector database, and applies a recency-weighted reranking so recent and highly referenced episodes score higher. For semantic memory, it does a targeted fetch of all stored facts for the user — semantic memory is compact enough that loading all of it is usually practical, and a filtering step prunes facts that aren't relevant to the current topic. Working memory is a direct Redis fetch.

**Context Assembler** takes the retrieved memories from all three layers and assembles them into a structured context block that gets injected into the LLM prompt. The challenge is prioritization: if the user has 200 episodic memories and 50 semantic facts, only the most relevant subset fits in the context window alongside the current conversation. The assembler ranks all retrieved memories by a composite score (semantic similarity to current query, recency, importance, and how often the memory has been referenced in past conversations) and selects the top-N that fit within the available context budget. The memory context is formatted as a structured block that clearly distinguishes memory types — "What I know about you: [semantic facts]. What we've discussed before: [episodic summaries]." — so the LLM can reason about the reliability and staleness of each piece of context.

**Memory Extraction Worker** runs asynchronously after the response is sent, analyzing the completed conversation turn (or session, at session end) for new information worth storing. It runs two passes: one for episodic memories (significant events, decisions, emotional content, explicit statements about past or future), and one for semantic memory updates (new facts about the user, corrections to existing facts, changes in stated preferences). The extraction uses an LLM with a focused prompt that returns structured JSON, making the output directly upsertable into the memory stores without additional parsing. The extraction worker is idempotent — it checks for existing memories with matching content before writing, preventing duplicates from retries.

---

## Data Flow

1. The user sends a message. The API gateway validates their JWT, extracts `user_id`, and forwards the request to the Conversation Orchestrator.
2. In parallel, the orchestrator fires two operations: (a) load the working memory session from Redis for this user, and (b) embed the current message using the embedding model and submit a memory retrieval query against the user's episodic memory namespace in the vector database.
3. The semantic memory service fetches all stored facts for this user from the key-value store (typically a fast operation since the facts are compact and indexed by user ID).
4. Memory retrieval returns the top-K most semantically similar episodes along with their recency and importance scores. The context assembler reranks these combined with the semantic facts and selects the top-N that fit within the context budget.
5. The context assembler builds the enriched prompt: system instructions, structured memory context block (semantic facts + episodic summaries), the conversation history from working memory, and the user's current message.
6. The LLM generates a response, which is streamed back to the user as tokens arrive.
7. After the final token is sent, the orchestrator asynchronously enqueues a memory extraction job for this turn, appends the turn to the working memory in Redis (extending the TTL), and returns.
8. The memory extraction worker processes the turn: it identifies new facts and episodes worth storing, upserts new semantic facts (overwriting stale ones if a correction is detected), and writes new episodic memory records to the vector database with embeddings. Memory records that are duplicates of existing ones are discarded.
9. At the end of the session (idle timeout), the Memory Compression Scheduler evaluates whether any of the user's older episodic memories have crossed the compression threshold (age + low recent-reference count) and, if so, runs the memory summarizer to collapse related episodes into a single higher-level memory.

---

## Workflow Orchestration

Memory retrieval is on the critical path and must complete within the latency budget. The orchestrator fires all three memory retrieval operations simultaneously — episodic vector search, semantic fact fetch, and working memory load — rather than sequentially, and waits for all three to return before context assembly begins. For episodic retrieval, the p99 target is 150ms; for semantic retrieval, 20ms (it's a direct key lookup); for working memory, 5ms (Redis). The LLM call starts as soon as context assembly is complete, which happens the moment all three retrieval operations return.

The memory extraction and compression workflows are fully asynchronous and invisible to the user. They run as background jobs in a queue (Celery or SQS), triggered after the response is delivered. This design is essential: memory extraction requires an LLM call (to analyze what's worth remembering from the conversation), and blocking the response on this LLM call would nearly double perceived latency. The trade-off is that memory from the just-completed turn is not available for retrieval on the very next message if messages arrive in rapid succession — a minor edge case that is acceptable in practice since the working memory (current session) already contains all recent context.

Memory compression is a scheduled background job, not a per-request operation. A job runs nightly (or on a configurable schedule) that queries for episodic memories older than the compression threshold that haven't been referenced recently, groups related memories by topic using a lightweight clustering step, and summarizes each cluster into a single compressed episode. This keeps the episodic memory store from growing without bound while preserving the substance of older experiences. The full uncompressed memories are retained in cold storage (S3) for a configurable period before being permanently deleted, giving users the ability to retrieve detailed history for the retention window.

---

## Database Design

The memory system requires five distinct storage layers, each chosen for the specific query pattern it needs to serve.

**Vector Database — Qdrant or pgvector** stores episodic memories as embedding vectors with associated metadata. Every episodic memory record is an embedding of the memory summary text, tagged with: user ID (in a per-user namespace for security isolation), session ID, timestamp, importance score, reference count, and the memory summary text itself. The primary query is: "given the current conversation context, find the K most relevant episodic memories for this user." This is ANN search over high-dimensional vectors filtered by user namespace — exactly what a purpose-built vector database is optimized for. HNSW indexing makes this sub-linear in the number of memories even as a user accumulates thousands. The per-user namespace isolation is critical: the vector database must enforce that a query from user A can only return memories from user A's namespace. This is enforced at the metadata filter level — every query includes a mandatory `user_id` filter, and the application layer treats this as a security invariant, not a convenience.

**Key-Value Store — Redis (primary) + DynamoDB (persistent backup)** stores semantic memory facts. Semantic memory for a user is a dictionary of fact keys to fact values: `{"name": "Alex", "location": "Seattle", "occupation": "software engineer", "prefers_concise_answers": true, ...}`. The access pattern is almost always "get all facts for user X" or "update fact Y for user X" — a key-value model where the key is `user_id` and the value is the fact dictionary. Redis serves the hot path (fast reads on every conversation start), and DynamoDB (or PostgreSQL JSONB) serves as the persistent backing store that survives Redis failures. When Redis is cold (cache miss on user startup), semantic facts are loaded from DynamoDB and written to Redis. TTL on the Redis cache is the user's expected session window; DynamoDB has no TTL (semantic facts persist until explicitly deleted).

**Relational Database — PostgreSQL** handles the structured, auditable aspects of the memory system: the memory audit log (which memories were retrieved for which conversation, which new memories were extracted, which were deleted by the user), the memory provenance records (which conversation produced which semantic fact, with the session ID and timestamp), user memory preferences (retention windows, topics to not remember, explicit deletion requests), and the compression job history. PostgreSQL is the right home for this because these are normalized records with foreign key relationships, and the audit log needs ACID guarantees — a user who requests deletion of a memory needs certainty that the deletion was committed. The memory audit log also serves as the GDPR audit trail: who accessed what, when, and what was retained.

**Session Store — Redis** holds working memory for active sessions: the full conversation turn history for the current session, any temporary context injections for this session, and the session metadata (start time, last activity, session UUID). Redis with a sliding TTL (30–60 minutes of inactivity) is the right choice because working memory is read and written on every turn, needs sub-millisecond access, and is ephemeral by design — when the TTL expires, the session's relevant content has already been extracted into episodic memory. The data model is a Redis sorted set (turns ordered by timestamp) per session, plus a Redis hash for session metadata.

**Cold Storage — S3** stores full conversation transcripts and pre-compression episodic memory records for the configurable retention window. This is the backup layer: if a user wants to see the full text of a specific past conversation, S3 is the source. Compressed episodic memories in the vector database contain summaries; the original full transcript is in S3. After the retention window expires, S3 objects are permanently deleted (via S3 lifecycle policies), honoring the user's data retention settings and GDPR right to erasure.

---

## Caching Strategy

The **semantic memory cache in Redis** is the most critical performance cache. Semantic facts are loaded on every conversation start and are accessed on every retrieval call. Without caching, this would be a database round-trip on every message. Redis holds the full semantic fact dictionary for each user keyed by `user_id`, with a TTL that resets on any write. When a semantic fact is updated (the Memory Extraction Worker upserts a new value), the Redis cache is updated in the same transaction — write-through caching ensures the cache is never stale relative to the backing store.

**Episodic memory embedding cache** avoids re-embedding the current query on every retrieval call when the same or similar query is issued in rapid succession. Within a single conversation session, the semantic similarity of consecutive messages often overlaps significantly. The embedding cache in Redis (keyed by the hash of the normalized message text) with a short TTL (5 minutes) covers repeated queries within a session without any cross-session staleness risk.

**Memory retrieval result cache** is a session-scoped cache for the retrieved episodic memories. Within a single conversation turn, the context doesn't change, so there's no reason to re-query the vector database between the context assembly step and any downstream steps that also need the retrieved memories. A per-session in-memory cache (no Redis, just in-process dictionary in the orchestrator) stores the last retrieval result until the turn completes. This is a micro-optimization but eliminates duplicate vector DB queries within a turn.

What deliberately has no cache is the LLM response output. Memory-augmented conversations are highly personalized — the same question from two different users produces different responses because their memory contexts differ. A semantic cache that matched on the question text alone would return wrong cached responses. Caching the LLM response keyed on (user_id, message_hash, memory_context_hash) is theoretically possible but has near-zero hit rate in practice since memory context changes every turn.

---

## Session Management

Session management in a memory-augmented conversational system has two distinct layers: the short-lived working memory session (Redis-backed, expires in 30–60 minutes of inactivity) and the long-lived user identity and memory profile (PostgreSQL + DynamoDB-backed, persists indefinitely). The design goal is that the user always experiences a seamless conversation, whether they're in the same session they started an hour ago, returning after a week, or starting a brand-new conversation on a topic they've never discussed before.

**New user flow:** When a user first registers, the system creates a user profile in PostgreSQL and an empty semantic memory record in DynamoDB. The first session is created in Redis on their first message. Memory extraction starts immediately from the first conversation — even the user's first interaction may reveal facts worth remembering (their name if they introduce themselves, their goal for the conversation).

**Active session:** Every turn appends to the Redis session record and resets the TTL. The orchestrator is fully stateless — it reads and writes session state from Redis on every request, so any server instance can handle any session. After each turn, the new message and response are asynchronously flushed to the cold storage transcript in S3 so the full record is preserved even before the session ends.

**Returning user — session still active in Redis:** Direct Redis fetch. The full working memory is available, and the conversation resumes as if uninterrupted.

**Returning user — session expired:** The Redis TTL has passed. When the user starts a new message, the system: (a) creates a fresh working memory session in Redis, (b) fetches their semantic facts from Redis (warm) or DynamoDB (cold miss), and (c) runs episodic retrieval to surface relevant context from past conversations. The new session starts with the benefit of full cross-session memory even though the working memory session is new.

**Correcting stored memories:** When the user says something that contradicts a stored semantic fact ("Actually I work at a different company now"), the Memory Extraction Worker detects the correction, updates the semantic fact in both Redis and DynamoDB, and logs the correction with provenance. The old value is retained in the audit log so there's a full history of how each fact evolved over time. The system can also acknowledge the correction explicitly in the response ("Got it, I've updated your company") though this is a product decision, not an architectural one.

**User memory deletion:** GDPR and user trust require that users can delete any stored memory at any time. The API exposes endpoints for deleting specific memories, all memories of a type, or all memories entirely. Deletion is synchronous for the Redis and DynamoDB layers (immediate effect), and queued for the vector database (episodic memory deletion) since vector DB deletes can take a moment to propagate. The PostgreSQL audit log records the deletion event but does not retain the deleted content. S3 lifecycle policies handle deletion of full transcripts after the retention window, but a user-triggered deletion request marks the S3 objects for immediate deletion rather than waiting for the lifecycle policy.

---

## Flow Diagrams

### Conversation Request with Memory Retrieval

```mermaid
flowchart TD
    A([User sends message]) --> B[API Gateway\nValidate JWT\nExtract user_id]
    B --> C{Auth valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E[Conversation Orchestrator\nFire parallel operations]

    E --> F[Load working memory\nRedis session fetch]
    E --> G[Embed current message\nEmbedding model]
    E --> H[Fetch semantic memory\nRedis cache or DynamoDB]

    G --> I[Episodic memory retrieval\nVector ANN search\nuser_id namespace filter\ntop-20 candidates]
    I --> J[Recency-weighted rerank\nImportance score blend\nSelect top-8 episodes]

    F --> K[Context Assembler\nWait for all retrieval to complete]
    H --> K
    J --> K

    K --> L{Context budget remaining\nafter working memory?}
    L -->|Plenty of space| M[Include all semantic facts\n+ top episodic episodes]
    L -->|Tight budget| N[Prioritize semantic facts\n+ top-3 episodes by score\nTruncate older history]

    M --> O[Build enriched prompt:\nSystem instructions\n+ Memory context block\n+ Conversation history\n+ Current message]
    N --> O

    O --> P[LLM call\ne.g. GPT-4o or Claude]
    P --> Q[Stream response tokens\nto user via SSE]
    Q --> R([User sees response])

    Q --> S[Async: append turn\nto Redis session\nReset TTL]
    S --> T[Async: enqueue\nMemory Extraction job]
    T --> U[Async: flush turn\nto S3 transcript]
```

---

### Memory Extraction After Conversation Turn

```mermaid
flowchart TD
    A([Memory Extraction job dequeued]) --> B[Load conversation turn\nfrom Redis session]
    B --> C[Run extraction LLM call:\nIdentify new episodic memories\nIdentify semantic fact updates\nIdentify corrections to existing facts]
    C --> D{Extraction result}

    D --> E[Parse structured JSON output\nEpisodic candidates + Semantic updates]
    E --> F{New episodic\nmemories found?}
    F -->|Yes| G[Check for near-duplicates\nSemantic similarity vs existing\nuser episodic store]
    G --> H{Near-duplicate exists\nSim > 0.92?}
    H -->|Yes - duplicate| I[Skip: discard candidate\nIncrement reference count\non existing memory]
    H -->|No - novel| J[Embed episodic memory summary\nWrite to vector database\nwith importance score + timestamp]

    F -->|No| K[Skip episodic write]
    I --> K
    J --> K

    K --> L{Semantic fact\nupdates found?}
    L -->|Yes| M{Correction of\nexisting fact?}
    M -->|Yes - correction| N[Update existing fact\nin Redis + DynamoDB\nLog provenance change\nto PostgreSQL]
    M -->|No - new fact| O{Fact already exists\nwith same value?}
    O -->|Yes - idempotent| P[Skip write]
    O -->|No - new| Q[Write new fact\nto Redis + DynamoDB\nLog provenance to PostgreSQL]

    L -->|No| R[Memory extraction complete\nLog to audit trail]
    N --> R
    P --> R
    Q --> R
```

---

### Memory Compression (Background Job)

```mermaid
flowchart TD
    A([Compression job runs nightly]) --> B[Query PostgreSQL\nfor users with episodes\nolder than 90 days\nwith reference_count < 2]
    B --> C{Episodes to compress?}
    C -->|None| D([Skip - no compression needed])
    C -->|Yes| E[Fetch candidate episodes\nfrom vector database\nfor each eligible user]
    E --> F[Cluster related episodes\nby semantic similarity\ne.g. group by topic embedding centroid]
    F --> G{Cluster has\n>= 3 episodes?}
    G -->|Too few to compress| H[Leave as-is\nExtend compression deadline]
    G -->|Enough to compress| I[LLM: Summarize cluster\ninto single compressed episode\nPreserve key facts + dates]
    I --> J[Write compressed episode\nto vector database\nwith higher importance score]
    J --> K[Archive original episodes\nto S3 cold storage\nwith user_id + session IDs]
    K --> L[Delete original episodes\nfrom vector database]
    L --> M[Log compression event\nto PostgreSQL\ncompressed_count + archived_ids]
    H --> N{More users to process?}
    M --> N
    N -->|Yes| E
    N -->|No| O([Compression run complete\nUpdate compression metrics])
```

---

## API Design

The system exposes four API layers: the external user-facing conversation and memory management API, internal service APIs for memory operations, a privacy API for user control over their data, and a memory tool calling API for agentic memory operations.

### 1. External API (User-Facing)

All external endpoints require a JWT in `Authorization: Bearer`. User data is strictly scoped to the authenticated user — no user can access another user's memories.

**Conversation**

```
POST /api/v1/conversations/message
Body:    { session_id?, message, include_memory_debug?: bool }
Returns: SSE stream
  event: token     data: { token: "..." }
  event: done      data: { session_id, memory_used: { episodic_count, semantic_count },
                           latency_ms }

POST /api/v1/conversations/sessions              — create new session
GET  /api/v1/conversations/sessions              — list past sessions with previews
GET  /api/v1/conversations/sessions/{id}/history — full turn history for a session
DEL  /api/v1/conversations/sessions/{id}         — delete session + trigger transcript deletion
```

**Memory Management**

```
GET  /api/v1/memory/semantic                     — all stored semantic facts for this user
PUT  /api/v1/memory/semantic/{fact_key}          — update a specific fact
DEL  /api/v1/memory/semantic/{fact_key}          — delete a specific fact

GET  /api/v1/memory/episodic                     — paginated list of episodic memories
GET  /api/v1/memory/episodic/{id}                — single episode detail
DEL  /api/v1/memory/episodic/{id}                — delete a specific episode
DEL  /api/v1/memory/episodic                     — delete all episodic memories (GDPR erasure)

GET  /api/v1/memory/preferences                  — user's memory preferences (retention, exclusions)
PUT  /api/v1/memory/preferences                  — update preferences
```

**Memory Preferences**

```
PUT /api/v1/memory/preferences
Body: {
  retention_days: 365,
  excluded_topics: ["medical", "financial"],   — never store memories about these topics
  auto_forget_after_days: 90,                  — episodic memories older than this
  enable_compression: true
}
```

### 2. Internal Service APIs

These run inside the private network, authenticated via service-to-service tokens.

**Episodic Memory Service**

```
POST /internal/v1/memory/episodic/search
Body:    { user_id, query_embedding, top_k: 20, min_similarity: 0.7 }
Returns: { episodes: [{ id, summary, importance, timestamp, reference_count, score }] }

POST /internal/v1/memory/episodic/write
Body:    { user_id, summary, embedding, importance_score, session_id, timestamp }
Returns: { episode_id, deduplicated: bool }

DEL  /internal/v1/memory/episodic/{episode_id}
```

**Semantic Memory Service**

```
GET  /internal/v1/memory/semantic/{user_id}
Returns: { facts: { key: value, ... }, last_updated }

POST /internal/v1/memory/semantic/{user_id}/upsert
Body:    { updates: { key: value, ... }, provenance_session_id }
Returns: { updated_keys, inserted_keys }

DEL  /internal/v1/memory/semantic/{user_id}/{fact_key}
```

**Memory Extraction Service**

```
POST /internal/v1/memory/extract
Body:    { session_id, user_id, turn: { message, response }, user_preferences }
Returns: {
  episodic_candidates: [{ summary, importance, should_store: bool }],
  semantic_updates: [{ key, value, is_correction: bool, confidence }]
}
```

### 3. MCP Server Routing

Memory tools are exposed via MCP for integration with AI-capable host applications (Claude Desktop, custom agents) that want to leverage the user's persistent memory store from within their own workflows.

```
GET  /mcp/v1/tools
POST /mcp/v1/tools/call
  name: "search_user_memory"
  arguments: { query, memory_types?: ["episodic", "semantic"], top_k?: 5 }
  Returns: { content: [{ type: "text", text: "relevant memory context..." }] }

  name: "store_user_memory"
  arguments: { summary, importance?: "low" | "medium" | "high", memory_type: "episodic" }
  Returns: { content: [{ type: "text", text: "Memory stored: {id}" }] }

  name: "get_user_profile"
  arguments: {}
  Returns: { content: [{ type: "text", text: "Known facts: name=..., location=..." }] }
```

---

## API Gateway & Load Balancing

The API gateway is the single enforcement point for user data isolation — the most critical security property of a memory system. Before any request reaches the application layer, the gateway validates the JWT and extracts `user_id`. All application layer services are stateless and treat the `user_id` header forwarded by the gateway as authoritative. The memory services add a second enforcement layer: every query to the vector database for episodic memories includes a mandatory `user_id` namespace filter, and every semantic memory read/write is keyed by `user_id`. Defense in depth means a bug in one layer (say, a missing filter in an application service) is caught by the storage layer's namespace enforcement.

The conversation endpoint is the only latency-critical external endpoint. It uses SSE (Server-Sent Events) for streaming, which requires the gateway to support long-lived connections without aggressive idle timeouts. The gateway's keepalive configuration needs to allow at minimum 60 seconds for a response, accounting for slow LLM generation plus memory retrieval time.

**Throttling** uses a token bucket per user in Redis: 60 conversation messages per minute (covering burst typing behavior), 10 memory management API calls per minute (memory reads and writes are less frequent). The memory extraction background jobs are throttled separately by their queue dispatch rate — the queue processes jobs at a rate tuned to the LLM provider's rate limit allocation for background operations, separate from the interactive conversation allocation.

**Circuit breakers** wrap the vector database (episodic retrieval), the LLM provider (both conversation and memory extraction), and the DynamoDB backing store for semantic memory. The vector database fallback is graceful degradation: if episodic retrieval is unavailable, the conversation continues with only working memory and semantic facts — the response quality is slightly lower but the system remains functional. The semantic memory circuit breaker falls back to the Redis cache if DynamoDB is temporarily unavailable. The LLM circuit breaker for the conversation path is more severe — without an LLM, there's no response — so it routes to a secondary provider before returning an error.

**TLS 1.3** is enforced at the gateway with session resumption enabled. Memory management API calls (which users make periodically, not continuously) benefit from session tickets that avoid full handshake overhead on returning calls within the 24-hour ticket validity window. Internal services communicate over mTLS (Istio), with short-lived certificates from HashiCorp Vault PKI. HSTS is set on all responses with a one-year max-age.

---

## Key Design Decisions & Trade-offs

**Three separate memory types rather than a single undifferentiated store.** It's tempting to put everything in one vector database and retrieve all of it with a single similarity search. The problem is that semantic facts (your name, your location) need to be retrieved reliably every time — they shouldn't miss due to poor semantic similarity with the current query. Episodic memories are more selective — only the relevant ones should be retrieved. Keeping them separate allows semantic facts to be loaded exhaustively (they're compact) while episodic memories are retrieved selectively (they can be numerous). The separation also allows different TTL and retention policies per type.

**Relevance-weighted recency scoring for episodic retrieval rather than pure semantic similarity.** A pure similarity search would always return episodes that are semantically close to the current message regardless of how old they are. A conversation about Python programming from three years ago that's semantically similar to today's question is less useful than a conversation about the user's current project from last week. The recency weighting reflects the intuition that recent context is generally more relevant than old context, but semantic similarity can override recency when the old context is highly relevant (the user asking about a topic they've never discussed since an initial deep dive). The weighting is a tunable hyperparameter.

**Async memory extraction over synchronous.** Making memory extraction synchronous would double the latency of every conversation turn (you'd need to wait for the extraction LLM call to complete before the next turn can start). The cost is that memory extracted from turn N is not immediately available for retrieval in turn N+1 if the turns arrive in rapid succession. In practice, the working memory (current session) already contains turn N's context for turn N+1, and episodic memory is primarily for cross-session context rather than within-session context. The async design is the right trade-off.

**Memory compression as a background operation rather than a real-time limit.** An alternative design would enforce a hard limit on episodic memory count per user and compress on insertion when the limit is reached. This creates unpredictable latency spikes when the compression LLM call runs during a live conversation. Background compression runs during off-peak hours, keeps the episodic store within manageable bounds over time, and never affects the live conversation path.

**User control as a first-class feature rather than an afterthought.** The memory management API (view, edit, delete, set preferences) is as important as the conversation API. Users who don't trust that they can control their memory profile won't use the system's memory features. Making memory transparent and editable also helps with the system's accuracy — users who see an incorrect fact stored about them can correct it, which improves future responses. This is also required for GDPR compliance (right to erasure, right to access personal data).

**Forgetting and exclusion controls to build trust.** Some users want memory for some topics but not others. A user might be comfortable with the system remembering their professional context but not their health discussions. The `excluded_topics` preference list triggers a post-extraction filter: if the Memory Extraction Worker identifies a memory about an excluded topic, it discards rather than stores it. This is implemented as a filter step after the LLM extraction pass (the LLM doesn't know about the user's preferences) and the exclusion check is applied before any write to the storage tier.

---

## Failure Modes & Mitigations

**Incorrect or stale facts in semantic memory leading to wrong responses.** If the system has stored an incorrect fact (e.g., the user's name from a typo in their introduction), it will use that wrong fact in every future response. Mitigation: the system should acknowledge when it's using stored facts ("Based on what you've told me, you're a software engineer in Seattle...") rather than silently baking them in, so the user can correct errors. The memory preferences API gives users a clear path to correct stored facts. Confidence scores on semantic facts (high confidence for explicitly stated facts, lower for inferred ones) help the LLM weigh them appropriately.

**Vector database failure blocking memory retrieval.** If the vector database is unavailable, episodic memory retrieval fails. The conversation should degrade gracefully: continue with working memory and semantic facts only, flag to the user that cross-session context is temporarily unavailable (or handle silently for low-profile degradations), and queue pending retrieval queries for when the database recovers. The circuit breaker trips after sustained failures and stops hammering the unavailable service.

**Memory extraction LLM hallucinating facts.** The extraction LLM might infer a fact about the user that wasn't actually stated or implied — it could "hallucinate" a semantic memory. Mitigation: the extraction prompt is written conservatively ("only extract facts that were explicitly stated or clearly implied by the user, not inferences or assumptions"), confidence scores are attached to extracted facts, and low-confidence facts are not surfaced in responses until they're reinforced by additional evidence. The memory management UI shows users their stored facts so they can delete hallucinated ones.

**User deletes all memory and expects the system to start fresh.** This is expected behavior, not a failure. When a user triggers full memory deletion, all episodic and semantic memory is deleted, all S3 transcripts are queued for deletion, and the next conversation starts with no cross-session context. The system must handle the empty-memory state gracefully — no errors, no references to non-existent past conversations.

**Privacy data leak between users.** If a namespace filter is accidentally omitted from a vector database query, one user could receive another user's memories in their context. This is a catastrophic failure. Defense in depth: mandatory `user_id` filter enforced at both the application layer (the episodic retrieval service always sets the filter) and validated at the vector database query level (a query without a `user_id` filter is rejected by the storage layer). Regular automated tests that verify cross-user memory isolation.

---

## Scaling Considerations

Episodic memory retrieval is the performance bottleneck at scale because it's on the critical path and involves ANN search over a vector database that grows as users accumulate memories. The key optimization is namespace isolation per user — since all episodic memory queries filter to a single user's namespace, each user's index effectively behaves as a small independent shard. The ANN search for a single user with 1,000 episodic memories is fast regardless of how many other users are in the system. The vector database scales horizontally across nodes, and per-user namespace sharding means adding nodes linearly increases capacity without cross-node fan-out overhead per query.

Semantic memory is cheap to store and fast to retrieve because it's compact (a few dozen key-value pairs per user) and accessed via a direct key lookup. DynamoDB handles hundreds of millions of users with consistent single-digit millisecond reads. The Redis cache in front of DynamoDB means the database only sees cold-start loads (first message in a new session), not the per-turn access pattern.

The Memory Extraction Worker pool is a straightforward scaling problem: workers are stateless, pull from a queue, and process one extraction job per job. Adding workers scales throughput proportionally. The constraint is LLM provider rate limits for the extraction calls — the queue dispatch rate should be capped below the provider's rate limit allocation for background processing so extraction jobs don't starve the interactive conversation path.

Memory compression is a batch job that runs nightly. At millions of users, the nightly compression job needs to be parallelized across users rather than running sequentially. Sharding the user space into batches and running multiple compression workers simultaneously keeps the nightly run within a few hours even at large scale. The compression job itself is idempotent — if a user's episodes have already been compressed (checked via the PostgreSQL compression log), they are skipped.

---

## Tech Stack

**Languages:** Python for the backend — LLM SDKs, vector database clients, and the extraction/analysis pipeline are all Python-first. FastAPI for the async API layer, which is essential given the high concurrency of SSE streaming connections. TypeScript/Next.js for the conversational UI.

**UI:** Next.js (React) for the web interface, including the memory management UI where users can view, edit, and delete stored facts and episodes. A dedicated memory explorer view that shows a timeline of stored episodic memories and the current semantic fact profile builds user trust by making memory transparent.

**AI frameworks:** Direct OpenAI SDK and Anthropic SDK for conversation and memory extraction calls — the prompts are carefully engineered and change frequently during development, so LangChain abstractions would add friction without adding value here. For the memory retrieval and context assembly logic, a thin custom orchestration layer is cleaner and more debuggable than an opaque framework.

**Embedding model:** text-embedding-3-small (OpenAI) for episodic memory embedding — 1536 dimensions, good semantic quality, fast. Consistent across the extraction (embedding new memories) and retrieval (embedding the current query) paths so similarity scores are meaningful.

**Vector database:** Qdrant for self-hosted deployments — native per-namespace filtering, fast HNSW, straightforward horizontal scaling. Pinecone as a managed alternative. pgvector on PostgreSQL for small deployments where simplifying the stack matters more than raw performance.

**Storage:** Redis (ElastiCache) for working memory and semantic memory hot cache. DynamoDB for persistent semantic memory (consistent low-latency reads at scale, no operational overhead). PostgreSQL (RDS) for audit logs, provenance, and memory preferences. S3 for full conversation transcripts and pre-compression episode archives.

**LLM models:** GPT-4o or Claude 3.5/3.7 Sonnet for conversation generation — the memory context injection benefits from the longest context windows and strongest instruction following. GPT-4o mini or Claude Haiku for memory extraction (a more structured, less creative task that doesn't need the full frontier model).

---

## Cost Considerations

The dominant costs are LLM inference for conversation generation and memory extraction, and vector database storage and query costs as users accumulate episodic memories. Memory extraction adds roughly one LLM call per conversation turn (the extraction call), effectively doubling LLM inference costs compared to a memoryless system. Routing extraction to a smaller, cheaper model (GPT-4o mini at roughly 10x cheaper per token than GPT-4o) while using the full model only for conversation generation is the primary cost optimization — extraction is a structured information extraction task that smaller models handle well.

Memory compression, by reducing the number of stored episodic memories over time, also reduces vector database storage and retrieval costs. Without compression, a user with 1,000 conversations might have 10,000 episodic memories; with compression, that might reduce to 1,000–2,000 higher-quality compressed episodes, cutting storage and retrieval costs proportionally. At scale, compression is both a quality improvement (compressed memories have more signal) and a cost optimization.

Vector database costs scale with total stored embeddings. At text-embedding-3-small dimensions (1536 floats per vector), each episodic memory record costs roughly 6KB. A user with 2,000 episodic memories stores 12MB of vector data. At 1 million users, that's 12TB of vector data — a non-trivial storage cost. Aggressive compression policies and retention window enforcement keep per-user episode counts bounded and prevent the vector database from growing unboundedly.

---

## Monitoring & Observability

Memory retrieval quality is the most important ongoing metric. Track the distribution of episodic retrieval similarity scores — if the top retrieved episodes have low similarity scores (below 0.7), the episodic store isn't returning useful context. Track how often the context assembler hits the context budget limit and has to drop memories — frequent budget exhaustion suggests the episodic store is accumulating too many undifferentiated memories and compression thresholds should be lowered. User feedback signals (explicit memory deletions, memory corrections, negative reactions to responses that incorrectly reference past context) are the highest-quality quality signal and should be tracked per memory type.

Memory extraction recall is hard to measure directly but important to approximate. A proxy is the rate at which the system surfaces relevant past context when users reference topics from past conversations ("as I mentioned before..."). If retrieval hit rates are low when users reference past context, extraction quality (not enough relevant memories are being stored) or retrieval quality (they're stored but not being found) is the culprit. Distinguishing between these requires knowing whether the memory was stored, which the extraction audit log provides.

Privacy compliance metrics — deletion request processing time (must be near-instant for Redis and DynamoDB, queued for vector database), audit log completeness, and cross-user isolation test results — should be monitored continuously. Any privacy regression (a cross-user isolation test failure, an audit log gap) should trigger an immediate high-severity alert and investigation.

Latency tracking should capture the contribution of each memory layer to end-to-end latency: episodic retrieval time (target p99 150ms), semantic memory fetch time (target p99 20ms), context assembly time (target p99 50ms), and total memory overhead as a fraction of end-to-end latency. A sudden increase in episodic retrieval time often precedes a broader system issue with the vector database.
