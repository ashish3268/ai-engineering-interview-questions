# Design a Document Q&A System for Enterprise Use

## Overview

An enterprise Document Q&A system lets employees ask natural language questions over a company's internal knowledge base and get accurate, cited answers in return. The system runs two independent pipelines: an offline ingestion pipeline that parses documents, splits them into chunks, embeds them, and stores them in a vector database; and an online query pipeline that handles live user requests. When a user asks a question, the query is rewritten for better retrieval, semantically searched against the vector index (filtered by the user's permissions), re-ranked for precision, and then passed with the top matching chunks as context to an LLM that generates a grounded, cited response. The whole round trip — from question to answer — typically takes 2–4 seconds.

---

## Requirements

### Functional

The system lets employees ask natural language questions over a company's internal document corpus — think HR policies, engineering runbooks, legal contracts, product documentation, and financial reports. It returns accurate, cited answers with source attribution so users can verify what they're reading. It supports follow-up questions that build on prior turns in the conversation. Users can upload new documents and have them searchable within minutes. Access control is enforced per document — a contractor shouldn't be able to query documents they're not permitted to see. Admins can manage which document collections exist and configure who can access them.

### Non-Functional

The system needs to handle hundreds of concurrent users without noticeable latency degradation. Response time should feel conversational — first token under 1 second, full response within 5 seconds for most queries. The document corpus can reach millions of pages across thousands of documents. The system must support multi-tenancy if the company has distinct business units that should be isolated from each other. Answers must be auditable — every response should be traceable to the exact document chunks it was grounded in. The system should degrade gracefully when the LLM provider is unavailable rather than returning errors to the user. Data residency requirements may mean the system needs to run on-premises or in a specific cloud region.

---

## High-Level Architecture

The system has two major pipelines that operate independently: the **ingestion pipeline**, which runs offline whenever documents are added or updated, and the **query pipeline**, which handles live user requests.

```
                        INGESTION PIPELINE

  Documents (S3/SharePoint/Drive)
            │
            ▼
     Document Processor
   (parse, extract, clean)
            │
            ▼
       Text Chunker
  (recursive / semantic)
            │
        ┌───┴───┐
        ▼       ▼
   Embedding   Metadata
    Model      Extractor
        │       │
        └───┬───┘
            ▼
      Vector Database
   (vectors + metadata)
            │
            ▼
      Document Store
   (full text + source)


                        QUERY PIPELINE

  User (Web / Slack / API)
            │
            ▼
       Auth & ACL Layer
            │
            ▼
    Conversation Manager
    (history + context)
            │
            ▼
     Query Transformer
   (rewrite / decompose)
            │
            ▼
   Hybrid Retriever
 (vector + BM25 + filter)
            │
            ▼
       Re-ranker
            │
            ▼
     Prompt Builder
  (context + history + query)
            │
            ▼
          LLM
            │
            ▼
   Response + Citations
```

---

## Key Components

**Document Processor** handles the messy reality of enterprise documents. PDFs with complex layouts, Word documents, Excel sheets, PowerPoint decks, Confluence pages, Notion exports — each needs a different parser. Layout-aware parsing tools like Unstructured.io handle the heavy lifting, extracting clean text while preserving structural context like section headings, table content, and list items. The processor also extracts metadata: document title, author, last modified date, source system, and the access control list that governs who can see this document. That metadata gets stored alongside every chunk that comes out of this document.

**Text Chunker** splits the cleaned document into retrievable units. For most enterprise documents, recursive chunking at 512 tokens with 10% overlap is a solid starting point — it respects paragraph and section boundaries while keeping chunks focused enough to produce precise embeddings. For long-form documents like legal contracts or technical specifications, parent-child chunking is worth the extra indexing complexity: small child chunks (128 tokens) for precise retrieval, larger parent chunks (1024 tokens) passed to the LLM for richer context.

**Vector Database** stores each chunk's embedding vector alongside its full text, source document reference, and metadata. The metadata includes the document's ACL — a list of groups or user IDs permitted to see it. This is what makes per-document access control enforceable at retrieval time. Qdrant, Weaviate, and Pinecone all support this metadata filtering natively. The vector index uses HNSW for fast approximate nearest neighbor search at scale.

**Hybrid Retriever** runs both dense vector search and BM25 sparse keyword search in parallel, then merges results via Reciprocal Rank Fusion. The dense search handles semantic meaning — "what is the vacation policy" finds relevant chunks even if they talk about "annual leave" rather than "vacation." The keyword search handles exact terms — product codes, legal clause references, specific acronyms that embedding models may not represent well. Critically, every retrieval query is filtered by the current user's permissions before similarity scoring happens — the user can never see a chunk from a document they're not authorized to access.

**Re-ranker** takes the top 40-50 hybrid retrieval candidates and scores each one more precisely as a (query, chunk) pair using a cross-encoder model. This step reduces the candidate set down to the 5-8 chunks that actually go into the LLM's context window. The quality improvement is significant, especially when the query is ambiguous and the initial retrieval grabs a mix of relevant and plausible-but-wrong chunks.

**Conversation Manager** maintains the session history for multi-turn conversations. For short sessions this is straightforward — append each turn to the context. For longer conversations that approach the context window limit, a sliding window keeps the last N turns, optionally with a summarized version of earlier turns prepended so the model retains the overall thread of the conversation.

**Query Transformer** sits between the conversation manager and the retriever. Its job is to rewrite the user's question into a better retrieval query. In multi-turn conversations this is especially important — "what about for contractors?" is not a searchable query on its own, but if you know the previous turn was about vacation policy, you can rewrite it as "vacation policy for contractors." The transformer uses an LLM call to produce this rewritten query. For complex questions it can also decompose them into sub-questions to be retrieved independently.

---

## Data Flow

**Ingestion (async, event-driven):**
1. A document is uploaded or modified in the source system (S3, SharePoint, Google Drive)
2. An event triggers the ingestion pipeline — a webhook, a queue message, or a scheduled scan
3. The document processor downloads the file, parses it with the appropriate parser, cleans the extracted text, and extracts metadata and the ACL
4. The chunker splits the document into chunks, each tagged with the document ID, position, and inherited metadata
5. The embedding model converts each chunk to a vector in batch
6. The old vectors for this document ID are deleted from the vector database, and the new vectors are inserted
7. The full text of each chunk is stored in a document store (PostgreSQL or Elasticsearch) keyed by chunk ID for fast retrieval at response time

**Query (synchronous, user-facing):**
1. The user submits a question via the web UI or API
2. The auth layer validates the user's identity and resolves their group memberships and document permissions
3. The conversation manager retrieves the session history
4. The query transformer rewrites the question using conversation context into a clean retrieval query
5. The hybrid retriever runs vector search and BM25 simultaneously, filtered to only the documents the user is permitted to see, then merges results via RRF
6. The re-ranker scores the top candidates and selects the best 5-8 chunks
7. The prompt builder constructs the final prompt: system instructions, retrieved chunks labeled with source references, conversation history, and the user's question
8. The LLM generates a response with inline citations like `[1]`, `[2]` mapped to the source chunks
9. The response, citations, and chunk sources are returned to the UI
10. The turn is appended to the session history

---

## Workflow Orchestration

The ingestion pipeline and the query pipeline have different orchestration needs and typically use different tools for each.

The **ingestion pipeline** is a multi-step batch/async workflow: fetch document → parse → chunk → embed → upsert to vector DB. Each step can fail independently, steps need to be retried on transient errors, and large corpora need parallel processing across many documents simultaneously. Tools like **Prefect** or **Airflow** work well here — they give you DAG-based orchestration, retry policies, visibility into pipeline runs, and alerting when ingestion jobs fail silently. For simpler setups, a queue-based approach with **SQS + Lambda** or **Celery + Redis** handles the fan-out without the overhead of a full orchestration platform.

The **query pipeline** is a synchronous request/response chain that needs to complete in under a few seconds. Full workflow orchestration tools are overkill here. Instead, this is where **LangChain** or **LlamaIndex** add value — they provide composable abstractions for the query rewriting → retrieval → re-ranking → generation chain, with built-in support for conversation memory, prompt templates, and output parsers. LangChain's LCEL (LangChain Expression Language) lets you compose the chain declaratively and swap components without rewriting the wiring. LlamaIndex is particularly strong if your retrieval needs are complex — it has first-class support for parent-child retrieval, query decomposition, and sub-question engines.

For teams that want more control and less magic, building the query pipeline directly with the OpenAI SDK and a vector DB client is a perfectly valid choice — the abstractions these frameworks provide are not difficult to implement, and skipping them reduces debugging complexity.

---

## Database Design

This system needs five distinct storage layers, each serving a fundamentally different purpose — which is why no single database type covers all of them.

**Vector Database (Qdrant / Pinecone / pgvector)** is the core retrieval store. It holds the embedding vectors for every document chunk alongside metadata (document ID, ACL, timestamps, source path) and the chunk text itself. The reason a purpose-built vector database is needed rather than a general-purpose one is the query pattern: ANN (approximate nearest neighbor) search over high-dimensional floating-point vectors. Traditional B-tree indexes are useless here. Qdrant's HNSW index makes this search sub-linear even at tens of millions of vectors. If your document corpus is modest (under 5M vectors), pgvector on PostgreSQL can consolidate this with the relational store, simplifying operations.

**Relational Database — PostgreSQL** handles everything structured and transactional: user accounts, group memberships, document registry (document ID, name, source URL, version, ACL definition, indexed_at), ingestion job history, audit logs (who retrieved what and when), and user feedback on responses. The relational model is the right fit because these are normalized records with foreign key relationships. Audit logs in particular benefit from PostgreSQL's ACID guarantees — you need to know definitively which document was retrieved for which user at what time, and that record must be tamper-proof.

**NoSQL Document Store — MongoDB or DynamoDB** is the right home for two things that don't belong in a relational database: persistent conversation history and user profiles. Conversation history is naturally a document — a user ID with an array of variable-length turns, each containing a message, response, cited chunk IDs, and metadata. The schema varies by turn type (regular Q&A vs clarification vs follow-up), and there are no joins needed — the query is always "give me all turns for session X" or "give me all sessions for user Y." MongoDB's document model handles this naturally and scales horizontally. DynamoDB is the managed alternative if you're on AWS and want zero operational overhead. This is also where user profiles live: whether the user is new or returning, their last active timestamp, preferred response language, query history summary, and any personalization signals. A relational schema for this would be unnecessarily rigid given how variable user profile attributes can be.

**Document Store — PostgreSQL (JSONB) or Elasticsearch** holds the full text of each chunk, keyed by chunk ID. When the query pipeline retrieves chunk IDs from the vector database, it fetches the actual text from here for use in the prompt and for displaying source snippets in the UI. For most deployments PostgreSQL JSONB is sufficient. If you also need full-text search as part of the BM25 hybrid retrieval, Elasticsearch doubles as both the BM25 index and the document store, avoiding a separate system.

**Cache — Redis** serves as the hot-path in-memory store: active session state, semantic query cache, embedding cache, and LLM response cache. Redis is the right choice because all of these are key-value access patterns that need sub-millisecond reads with TTL-based expiry. The critical distinction from the MongoDB conversation store is that Redis holds the *active, in-flight* session for the current conversation window — it is ephemeral by design. MongoDB holds the *permanent* record. When a session in Redis expires, the conversation data has already been flushed to MongoDB.

---

## Caching Strategy

There are three distinct caching layers in this system, each targeting a different part of the request path and a different cost.

**Semantic Query Cache (Redis + vector similarity)** is the highest-value cache layer. Before running retrieval and calling the LLM, embed the incoming query and compare it against a cache of recently answered queries. If a query is within a cosine similarity threshold (typically 0.92–0.95) of a cached query, return the cached answer directly. This short-circuits the entire pipeline — no retrieval, no re-ranking, no LLM call. In enterprise settings where hundreds of employees ask variations of the same questions ("what's the PTO policy?" / "how many vacation days do I get?"), hit rates of 20–40% are realistic. The cache key is the query embedding; the value is the response, citations, and the timestamp of when it was cached. TTL should be tied to how often your documents change — a weekly-updated policy corpus might use a 48-hour TTL.

**LLM Response Cache (Redis, exact match)** caches responses for byte-for-byte identical queries and identical retrieved context. This is cheaper to implement than semantic caching but has a much lower hit rate in practice since even minor phrasing differences miss the cache. It's most useful for templated or programmatic queries where the same exact string is issued repeatedly — API integrations, automated report generation, scheduled summaries.

**Embedding Cache (Redis or in-memory)** caches the embedding vector for a query string so repeated queries don't hit the embedding API again. This is a micro-optimization but adds up at scale — embedding API calls are cheap but not free, and they add 20–50ms to the query path. An LRU in-memory cache on the API server handles this well for high-frequency repeated queries. TTL is effectively indefinite since the same string always produces the same embedding from the same model version.

**What not to cache:** Retrieved chunks should not be cached independently of the query — ACL filtering is applied at retrieval time, and caching retrieved chunks could allow a stale cache hit to bypass permission checks if a user's access was revoked after the cache was populated.

---

## Session Management

Session management in this system has two distinct layers — an ephemeral hot layer in Redis for active conversations and a persistent cold layer in MongoDB for long-term recall — which is what makes returning user support possible without compromising performance.

**New user flow:** When a user opens the chat interface for the first time, the system creates a user profile in MongoDB (user ID, first seen timestamp, preferences defaulted) and issues a signed JWT containing the user ID. No session exists yet in Redis.

**First message in a conversation:** The first query creates a new session UUID. A session record is written to Redis with a 30-minute sliding TTL containing the user ID, session start time, and an empty turns array. A lightweight session record is also written to MongoDB referencing this session UUID — this is the permanent anchor that survives Redis expiry.

**Active conversation:** Each subsequent turn appends to the Redis session record and resets the TTL. The API server is fully stateless — it reads and writes session state from Redis on every request, so any server instance can handle any session. At the end of each turn, the new message and response are asynchronously flushed to MongoDB so the persistent record stays current without blocking the response.

**Returning user — session still active in Redis:** If the user returns within the TTL window, Redis still has the full session. Load it directly. Fast path, no MongoDB lookup needed.

**Returning user — session expired from Redis:** The Redis TTL has passed but the conversation history is in MongoDB. The system loads the last N turns from MongoDB, reconstructs a session context, writes it back to Redis, and the conversation resumes naturally. The user experience is seamless — from their perspective, the conversation never ended.

**Returning user — new conversation:** The system checks MongoDB for previous sessions for this user ID. It can surface past conversation summaries, show recently accessed documents, or pre-warm the context with relevant background from prior sessions. This is what enables "you asked about the vacation policy last week — here's what we discussed" type continuity.

**Long conversation management:** When a session's turn count approaches the LLM's context window limit, the conversation manager summarizes the oldest turns into a compressed context block and trims them from the active turns list. Both the summary and the verbatim recent turns are stored in Redis and flushed to MongoDB. This keeps the active context window bounded while preserving the full history permanently.

**Session expiry and cleanup:** Redis handles active session expiry automatically via TTL. MongoDB retains conversation history indefinitely unless a retention policy is configured (e.g., delete sessions older than 90 days for GDPR compliance). PostgreSQL holds the audit trail of which documents were accessed in each session, separately from the conversation content.

---

## Flow Diagrams

### Query Pipeline

This diagram shows every decision point, model call, and conditional branch in the query pipeline — from the moment a request arrives to the response being streamed back.

```mermaid
flowchart TD
    A([User sends query]) --> B[API Gateway\nValidate JWT\nExtract user_id + groups]
    B --> C{Auth valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E[Load session\nRedis → MongoDB fallback]

    E --> F[Embed query\nEmbedding Model\ne.g. text-embedding-3-small]
    F --> G{Semantic cache hit?\nCosine sim ≥ 0.93}
    G -->|Hit| H([Return cached response\nStream to UI])
    G -->|Miss| I[Input Guardrails\nClassification Model\nCheck: prompt injection\nPII in query\nPolicy violation]

    I --> J{Guardrails pass?}
    J -->|Blocked| K([Return 400\nReason: policy violation])
    J -->|Pass| L[Query Classifier\nSmall LLM e.g. GPT-4o mini\nClassify: simple / complex / multi-hop\nneeds tools / out of scope]

    L --> M{Query type?}
    M -->|Out of scope| N([Return: outside knowledge base])
    M -->|Needs tool call| O[Agent Loop\nTool: SQL lookup\nTool: calculator\nTool: external API]
    M -->|Simple / Complex| P[Query Transformer\nLLM call: rewrite query\nusing conversation history]

    O --> P
    P --> Q[Hybrid Retrieval\nVector search ANN + HNSW\nBM25 keyword search\nACL metadata filter]

    Q --> R{Results found?}
    R -->|No chunks match| S([Return: no information found\nin accessible documents])
    R -->|Candidates found| T[Re-ranker\nCross-encoder model\ne.g. bge-reranker-v2-m3\nScore top-50 → select top-5]

    T --> U{Query type from classifier}
    U -->|Simple factual| V[Small LLM\ne.g. GPT-4o mini\nFaster + cheaper]
    U -->|Complex / multi-hop| W[Large LLM\ne.g. GPT-4o\nStronger reasoning]

    V --> X[LLM generates response\nwith citations]
    W --> X

    X --> Y{Tool call in response?}
    Y -->|Yes| Z[Execute tool call\nFetch result\nFeed back into LLM]
    Z --> X
    Y -->|No| AA[Output Guardrails\nClassification Model\nCheck: hallucination score\nPII in response\noff-topic content]

    AA --> AB{Output safe?}
    AB -->|PII detected| AC[Redact PII\nContinue]
    AB -->|Hallucination flagged| AD[Regenerate with\nstronger grounding prompt]
    AB -->|Pass| AE[Citation verifier\nValidate cited chunks\nsupport the claims]
    AC --> AE
    AD --> AE

    AE --> AF[Stream response via SSE\nto UI]
    AF --> AG[Async: write turn to Redis\nAsync: flush to MongoDB\nAsync: update semantic cache]
    AG --> AH([User sees answer + citations])
```

---

### Document Ingestion Pipeline

```mermaid
flowchart TD
    A([Admin uploads document]) --> B[API Server\nPOST /api/v1/documents\nStore metadata in PostgreSQL\nStatus = processing]
    B --> C[Enqueue job\nSQS / Celery]
    B --> D([Return 202 Accepted\ndocument_id])

    C --> E[Ingestion Worker\nDequeue job]
    E --> F[Fetch file from S3\nor SharePoint / Drive]
    F --> G{Document type?}

    G -->|PDF - simple| H[PyMuPDF / pypdf\nText extraction]
    G -->|PDF - complex layout\ntables / forms| I[Azure Document Intelligence\nor AWS Textract]
    G -->|Word / PowerPoint| J[Unstructured.io]
    G -->|HTML / Confluence| K[BeautifulSoup\n+ Unstructured.io]

    H --> L[Clean extracted text\nRemove headers/footers\npage numbers]
    I --> L
    J --> L
    K --> L

    L --> M{Contains tables\nor images?}
    M -->|Tables| N[Serialize table rows\nto natural language\nor markdown]
    M -->|Images| O[Vision-language model\ne.g. GPT-4o vision\nGenerate caption per image]
    M -->|Text only| P[Proceed to chunking]
    N --> P
    O --> P

    P --> Q{Document length?}
    Q -->|Short < 2K tokens| R[Single chunk\nno splitting needed]
    Q -->|Medium| S[Recursive chunking\n512 tokens / 10% overlap]
    Q -->|Long / structured\ne.g. legal / technical| T[Parent-child chunking\n128 token child\n1024 token parent]

    R --> U[Embed chunks\nEmbedding Model\ntext-embedding-3-small\nor bge-large-en-v1.5\nin batches of 100]
    S --> U
    T --> U

    U --> V{Embedding succeeded?}
    V -->|Failed| W[Retry with backoff\nmax 3 attempts]
    W --> V
    V -->|Success| X[Upsert to Vector DB\nVectors + chunk text\n+ metadata + ACL]

    X --> Y[Update PostgreSQL\nStatus = indexed\nindexed_at = now]
    Y --> Z([Document searchable\nUI shows indexed status])
```

---

### New vs Returning User Session Flow

```mermaid
flowchart TD
    A([User opens chat UI]) --> B[GET /api/v1/users/me\nValidate JWT]
    B --> C{User exists\nin PostgreSQL?}

    C -->|New user| D[Create user profile\nPostgreSQL + MongoDB\nfirst_seen = now\ndefault preferences]
    D --> E[Show onboarding\nfresh chat interface]

    C -->|Returning user| F[Load user profile\nfrom PostgreSQL]
    F --> G[Fetch last 5 sessions\nfrom MongoDB]
    G --> H[Show past conversations\nin sidebar]

    E --> I([User starts conversation])
    H --> I

    I --> J[POST /api/v1/sessions\nCreate session UUID]
    J --> K{Recent active session\nin Redis?}

    K -->|Yes - within TTL| L[Load session from Redis\nRestore conversation history]
    K -->|No - expired| M{Session exists\nin MongoDB?}

    M -->|Yes| N[Load last N turns\nfrom MongoDB\nReconstruct context\nWrite back to Redis]
    M -->|No - new session| O[Create empty session\nin Redis + MongoDB]

    L --> P([Resume or start conversation\nQuery pipeline])
    N --> P
    O --> P
```

---

## API Design

The system has four distinct API layers: the external user-facing API, internal service APIs that the query pipeline calls at runtime, the tool/MCP layer that agents use to execute actions, and webhook endpoints for async events. Each has different latency requirements, auth models, and scaling concerns.

---

### 1. External API (User-Facing)

These are the endpoints the UI, Slack bot, or any external integrator calls. All require a JWT in `Authorization: Bearer`. Rate limited at the gateway.

**Query**

```
POST /api/v1/query
Body:    { session_id, question, collection_id? }
Returns: SSE stream
  event: token   data: { token: "The" }
  event: done    data: { answer, citations: [{chunk_id, source, page, score}],
                         session_id, model_used, latency_ms }
```

This is the only latency-critical endpoint in the system. Returns a Server-Sent Events stream so the UI can render tokens as they arrive rather than waiting for the full response. The `model_used` and `latency_ms` fields in the done event are useful for debugging and monitoring.

```
GET  /api/v1/sessions/{session_id}/history   — paginated turn history
POST /api/v1/sessions                        — create new session
GET  /api/v1/sessions                        — list user's past sessions with previews
DEL  /api/v1/sessions/{session_id}           — delete session (GDPR erasure)
```

**Documents**

```
POST /api/v1/documents                       — upload doc, returns { document_id, status: "processing" }
GET  /api/v1/documents/{id}/status           — poll ingestion status: processing | indexed | failed
GET  /api/v1/documents                       — list docs filtered by user ACL
DEL  /api/v1/documents/{id}                  — soft delete, remove from vector index
```

Uploads are async — the API immediately returns `202 Accepted` with a `document_id`. The client polls `/status` or subscribes to a webhook for completion.

**Auth**

```
POST /api/v1/auth/refresh                    — exchange refresh token for new JWT
GET  /api/v1/users/me                        — current user profile + accessible collections
```

JWTs are short-lived (15–60 min). Refresh tokens are stored in HTTP-only cookies — never exposed to JavaScript. The JWT payload carries `user_id` and `groups[]` so document ACL checks happen without a DB lookup on every request.

---

### 2. Internal Service APIs

These are called within the query pipeline, not by external clients. They run inside the private network, authenticated via service-to-service tokens (not user JWTs). Each is a separate microservice that can be scaled independently.

**Classifier API**

The classifier runs two calls per request — one on the input, one on the output. It's a dedicated service because it needs to be fast, separately deployable, and swappable without touching the query pipeline.

```
POST /internal/v1/classify/input
Body:    { query, session_history }
Returns: {
  query_type: "simple" | "complex" | "multi_hop" | "tool_required" | "out_of_scope",
  guardrail: "pass" | "blocked",
  block_reason?: "prompt_injection" | "pii_detected" | "policy_violation",
  confidence: 0.0–1.0
}
```

```
POST /internal/v1/classify/output
Body:    { query, answer, context_chunks }
Returns: {
  guardrail: "pass" | "flag",
  issues?: ["hallucination" | "pii_in_response" | "off_topic"],
  pii_spans?: [{ start, end, type }],   — for targeted redaction
  hallucination_score: 0.0–1.0
}
```

The input classifier uses a small fine-tuned model (or GPT-4o mini with a tight classification prompt) — it must return in under 100ms to not noticeably affect perceived latency. The output classifier can afford slightly more time since it runs in parallel with the streaming response prep.

**Retrieval API**

Encapsulates the hybrid search + re-ranking logic. Keeping this as a separate internal service means the retrieval strategy can be updated without redeploying the main API.

```
POST /internal/v1/retrieve
Body:    { query_embedding, query_text, user_id, groups[], collection_id?, top_k: 50 }
Returns: { chunks: [{ chunk_id, text, source, score, metadata }] }
```

```
POST /internal/v1/rerank
Body:    { query, candidates: [{ chunk_id, text }], top_n: 5 }
Returns: { ranked: [{ chunk_id, text, rerank_score }] }
```

**Embedding API**

Centralizes embedding so the model version is consistent across ingestion and query time. A mismatch between the model used to embed documents and the model used to embed queries silently destroys retrieval quality.

```
POST /internal/v1/embed
Body:    { texts: ["..."], model?: "text-embedding-3-small" }
Returns: { embeddings: [[0.12, -0.34, ...]], model, dimensions }
```

Results are cached in Redis by `hash(text + model)` so repeated embeds of identical strings (common for cached queries) are free.

---

### 3. Tool Calling API (Agent Layer)

When the query classifier routes a request to the agent path — queries that need to look up structured data, do calculations, or call external systems — the LLM emits tool calls that the agent runtime executes. Each tool is a registered handler behind a unified dispatch endpoint.

**Tool Registry and Dispatch**

```
GET  /internal/v1/tools                      — list registered tools with schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, session_id, user_id }
Returns: { result, error?, execution_ms }
```

The `tool_name` maps to a registered handler. The LLM never calls tools directly — it emits a structured JSON tool call, the agent runtime validates the parameters against the tool's JSON schema, calls this endpoint, and feeds the result back into the next LLM turn.

**Registered tools in this system:**

```
document_search    — search the vector DB for a specific sub-query
                     (used for multi-hop: search within a search)
sql_lookup         — translate NL to SQL, execute against structured DB
                     (for queries over tabular data)
calculator         — evaluate arithmetic expressions safely
summarize_document — summarize a full document by document_id
                     (for "give me a summary of X" queries)
get_document_metadata  — return title, author, last updated for a doc_id
```

Each tool definition includes a JSON schema for its parameters so the LLM knows exactly what inputs to provide, reducing parameter extraction errors.

---

### 4. MCP Server Routing

If the system uses the Model Context Protocol to expose its tools to external LLM clients (Claude Desktop, Cursor, other MCP-compatible hosts), the tool layer doubles as an MCP server. This means the same tools registered internally can be discovered and called by any MCP-compatible LLM host without custom integration.

```
GET  /mcp/v1/tools                           — MCP tool discovery (returns tool list + schemas)
POST /mcp/v1/tools/call
Body:    { name, arguments: {} }             — MCP-standard tool call format
Returns: { content: [{ type: "text", text: "..." }] }
```

The MCP router sits in front of the tool dispatch layer and translates MCP protocol calls into internal tool execution calls. This separation means the internal tool API doesn't need to speak MCP — only the router does. When a new MCP-compatible client wants to integrate, it points at `/mcp/v1/tools` for discovery and calls tools through the standard MCP interface.

---

### 5. Webhook Endpoints (Async Events)

For document source integrations (SharePoint, Google Drive, Confluence) and for notifying downstream systems when ingestion completes.

```
POST /webhooks/document-changed              — called by SharePoint/Drive on file update
Body:    { event: "created"|"updated"|"deleted", file_id, source_url }
Returns: 200 OK (enqueues ingestion job)

POST /webhooks/ingestion-complete            — called by ingestion worker when done
Body:    { document_id, status, indexed_at }
Returns: 200 OK (notifies UI via WebSocket push or polling)
```

---

### Keeping Latency Low

The query endpoint is the only externally visible endpoint that is truly latency-critical. The target is first token under 1 second, full response under 5 seconds.

**Stateless API servers** behind a load balancer mean any instance handles any request. Async FastAPI handles hundreds of concurrent in-flight requests per instance without thread-per-request overhead — critical because each query spends most of its time blocked on I/O (Redis, vector DB, LLM).

**Connection pooling** is essential. Without it, every request pays 10–50ms to open fresh connections to Redis, PostgreSQL, and the vector DB. An async connection pool per API instance keeps connections warm and reused. PgBouncer handles PostgreSQL at the infrastructure level.

**Parallelizing independent steps** cuts latency meaningfully. The session load from Redis and the query embedding call are independent — fire both simultaneously. By the time the session history returns, the query embedding is already done and retrieval can start immediately. This saves 30–50ms on every request.

**Semantic cache** is the biggest single win. A cache hit costs 5–10ms total versus 2–4 seconds for the full pipeline. At a 30% hit rate, nearly a third of users get sub-50ms responses, and the remaining cache misses are faster because load on the vector DB and LLM is lower.

**Internal service latency budgets** keep the pipeline on track. The classifier must return in under 100ms, the retrieval API under 200ms, and the re-ranker under 200ms. If any internal service breaches its budget, the orchestrator can time out and fall back to a degraded mode — skip re-ranking and use the raw retrieval results, or skip the output classifier and return the response with a lower confidence flag.

**Rate limiting** at the API gateway (token bucket per user: 10 req/min; per tenant: 1000 req/min) prevents noisy users from degrading the experience for others and protects the LLM provider from burst traffic that would trigger provider-side rate limits. Return `429` with `Retry-After` so clients back off gracefully rather than hammering the gateway.

**Chunking strategy vs retrieval quality.** There is no universally correct chunk size. The right answer is determined empirically by evaluating retrieval recall on a representative set of questions from your specific document types. Starting with recursive 512-token chunks and iterating from there is a practical approach. Parent-child chunking adds operational complexity but pays off for document types where context around the matched chunk matters significantly.

**Hybrid search vs pure vector search.** Pure vector search is simpler to implement but consistently underperforms hybrid search in enterprise settings. Enterprise documents are full of exact terminology — product names, legal clause identifiers, policy codes — that embedding models don't represent well but BM25 handles perfectly. The overhead of maintaining a BM25 index alongside the vector index is minimal compared to the retrieval quality improvement.

**Re-ranking cost vs quality.** Running a cross-encoder over 40-50 candidates adds roughly 100-200ms to the query path, but the improvement in answer quality is significant enough to justify it in most cases. The cases where you might skip re-ranking are extremely latency-sensitive applications where even 100ms matters, or low-stakes queries where the initial retrieval quality is already high.

**On-premise vs cloud LLM.** Many enterprise customers have data residency or data classification requirements that prohibit sending document content to external APIs. In these cases, the LLM needs to run on-premise or in a private cloud deployment. This significantly narrows the model options to open-weight models like Llama 3, Mistral, or Qwen, served via vLLM or TGI. The answer quality is lower than frontier models, but the gap has narrowed considerably. For organizations without these constraints, routing to a cloud API is simpler and produces better answers.

**Access control at the retrieval layer vs the application layer.** ACL enforcement must happen at the retrieval layer, not in application logic after retrieval. If you retrieve documents first and then filter, you risk accidentally surfacing restricted content in edge cases — especially if the filtering logic has bugs or race conditions during permission updates. The metadata filter in the vector database is the single enforcement point, and it should be treated as a security boundary, not a convenience feature.

**Citation accuracy.** LLMs sometimes cite incorrectly — referencing a chunk number that doesn't actually support the specific claim being made. In production it's worth adding a lightweight verification step after generation that checks whether each cited chunk is semantically consistent with the sentence it's cited for. Structured output — asking the LLM to return JSON with each claim mapped to its source chunk — makes this verification automatable.

---

## API Gateway & Load Balancing

Every request from the outside world passes through the API gateway before it touches any application server. The gateway is not just a proxy — it is the single enforcement point for auth, rate limiting, throttling, routing, and observability at the network edge.

### API Gateway

The gateway handles JWT validation on every inbound request so application servers never deal with raw tokens. It extracts `user_id` and `groups[]` from the validated token and forwards them as trusted headers to the API server — the app layer trusts these headers and never re-validates. This keeps auth logic centralized and means rotating the signing key or switching auth providers requires a change in one place, not across every service.

The gateway also handles **request routing** — `/api/v1/*` routes to the main FastAPI cluster, `/internal/v1/*` is blocked from the public internet entirely (internal services communicate over a private VPC), `/mcp/v1/*` routes to the MCP server, and `/webhooks/*` routes to the webhook handler. This routing table is the single source of truth for what is externally reachable.

**SSL termination** happens at the gateway. Backend services communicate over HTTP within the private network, which is simpler and faster than end-to-end TLS everywhere inside the cluster.

**Tool choices:** AWS API Gateway + Lambda Authorizer for AWS-native deployments. Kong or Traefik for self-hosted or Kubernetes-based deployments. Cloudflare's API Gateway for managed SSL, DDoS protection, and rate limiting in one service with no infrastructure to operate.

### Load Balancing

The load balancer sits between the API gateway and the pool of stateless FastAPI instances. Because the API servers are stateless — all session state lives in Redis and MongoDB — any instance can handle any request. Round-robin works as a default. For the query endpoint specifically, where response time varies significantly (cache hit vs full pipeline), **least-connections** routing is preferable — it sends new requests to the instance with the fewest active connections, avoiding pile-ups on instances stuck waiting on slow LLM calls.

**Health checks** ping each instance's `/health` endpoint every 10 seconds. An instance that fails two consecutive checks is removed from rotation. It is added back after passing three consecutive checks. This prevents routing to instances that are overloaded, have lost their connection pool, or are stuck on a hung downstream call.

**Sticky sessions are explicitly not used.** All state is external, so there is no benefit, and sticky sessions create hot spots that undermine the distribution load balancing is designed to achieve.

The same pattern applies to internal services — classifier, retrieval, re-ranker each run as their own pool behind their own internal load balancer DNS name. Adding or removing instances is transparent to callers.

### Request Throttling

Throttling operates at multiple levels, each protecting a different resource.

**Gateway-level rate limiting** is the outermost defense, enforced before a request touches application logic. Two limits apply simultaneously using a token bucket in Redis — each request atomically increments a counter with a 60-second TTL, making limits consistent across all gateway instances:

- *Per-user:* 10 query requests/minute with a burst allowance of 5. Prevents a single user from monopolizing LLM capacity.
- *Per-tenant:* 1,000 query requests/minute. Prevents one business unit from degrading others in a multi-tenant deployment.

Both return `429 Too Many Requests` with a `Retry-After` header so clients back off gracefully.

**Concurrency limiting at the API server** controls simultaneous in-flight requests per instance, independent of the rate limit. A semaphore-based cap (e.g., 50 concurrent query requests per instance) ensures the server does not take on more work than its connection pools and memory can support. Requests exceeding this cap receive `503 Service Unavailable` immediately rather than queuing indefinitely behind slow LLM calls.

**LLM provider throttling** is a special case — provider rate limits are outside your control. When the provider returns `429`, the system applies exponential backoff with full jitter on retries, queues burst traffic that exceeds provider limits, and routes to a secondary provider or self-hosted fallback if the primary is sustained-rate-limited.

**Ingestion pipeline throttling** is separate from the query path. The ingestion worker pulls jobs from the queue at a controlled rate — typically capped at a fixed number of concurrent embedding jobs — to avoid overwhelming the embedding API during bulk document uploads.

### Circuit Breaker Pattern

Every downstream call in the query pipeline — classifier, retrieval, re-ranker, LLM — is wrapped in a circuit breaker with three states: **closed** (normal traffic flows, failures are counted), **open** (requests fail immediately without attempting the call, protecting the downstream from being hammered while degraded), and **half-open** (a single probe request tests recovery; success closes the circuit, failure keeps it open).

The fallback behavior differs per service based on how critical it is to the response:

- **LLM open:** Fall back to secondary provider, then self-hosted model. If both unavailable, return a graceful error.
- **Classifier open:** Skip classification, treat as standard retrieval query, skip guardrails. Log for review. Availability over safety — a deliberate trade-off.
- **Re-ranker open:** Skip re-ranking, use raw retrieval results. Slightly lower quality, fully functional.
- **Retrieval open:** Cannot serve the query without retrieval. Return a graceful degradation message.

Tools: **tenacity** (Python), **Resilience4j** (JVM), or Istio service mesh circuit breaking at the infrastructure level without application code changes.

### SSL/TLS, Handshake, and Certificates

SSL/TLS is the security layer that encrypts all communication between clients and the system. Understanding where it terminates, how the handshake works, and how certificates are managed matters both for security and for latency.

**TLS Termination at the Gateway**

TLS is terminated at the API gateway or load balancer, not at the application servers. This means the gateway decrypts inbound HTTPS traffic, inspects and routes the request over plain HTTP within the private VPC, and re-encrypts only if traffic needs to cross a trust boundary. Within the VPC, service-to-service calls (API server → classifier, API server → vector DB) run over HTTP — the internal network is a trusted zone and the overhead of full end-to-end TLS is not justified for most deployments. For regulated environments (healthcare, finance) that require encryption in transit everywhere, **mutual TLS (mTLS)** between internal services is the appropriate choice — Istio's service mesh can enforce this transparently at the infrastructure level without application changes.

**TLS Versions and Cipher Suites**

Enforce TLS 1.2 as the minimum, with TLS 1.3 preferred. TLS 1.3 removes weak cipher suites, reduces the handshake to a single round trip (versus two in TLS 1.2), and offers forward secrecy by default. Disable TLS 1.0 and 1.1 entirely — both are deprecated and have known vulnerabilities. Configure the gateway to only accept strong cipher suites (ECDHE key exchange, AES-GCM or ChaCha20-Poly1305 for bulk encryption, SHA-256 or SHA-384 for MAC).

**The TLS Handshake and Its Latency Impact**

A full TLS 1.3 handshake adds one round trip to the first connection — the client sends a `ClientHello` with supported cipher suites and a key share, the server responds with its chosen cipher, its certificate, and its own key share, and the connection is then established. In TLS 1.2 this was two round trips. On a connection with 50ms RTT, this is 50ms of added latency on the very first request from a new client.

The mitigation is **TLS session resumption**. After a successful handshake, the server issues a session ticket (an encrypted blob the client stores). On subsequent connections within the ticket's validity window (typically 24 hours), the client presents the ticket and the handshake is skipped entirely — the connection goes straight to sending application data. For returning users whose browser already has a valid session ticket, TLS overhead on repeated queries is effectively zero.

For the SSE streaming response on the query endpoint, TLS adds overhead at connection establishment but has negligible per-token cost once the connection is open — the stream is continuous over a single TLS connection.

**Certificate Management**

The gateway needs a valid TLS certificate for the domain (e.g., `api.yourcompany.com`). The options differ in operational overhead:

*AWS Certificate Manager (ACM)* is the zero-maintenance option for AWS deployments. ACM issues and automatically renews certificates, attaches them to the load balancer or CloudFront distribution, and handles expiry silently. No manual rotation needed.

*Let's Encrypt via Certbot or cert-manager (Kubernetes)* is the standard for self-hosted deployments. Certificates are free and auto-renewed every 60–90 days. cert-manager in Kubernetes handles the full lifecycle — issuance, renewal, secret rotation — without manual intervention.

*Internal CA for mTLS* — for internal service-to-service mTLS, you run a private Certificate Authority (HashiCorp Vault PKI or AWS Private CA). Each internal service gets a short-lived certificate (24–72 hour TTL) issued by the internal CA. Short TTL means a compromised certificate becomes invalid quickly without needing explicit revocation. Istio's service mesh handles certificate issuance and rotation for each service pod automatically when integrated with the CA.

**Certificate Rotation and Expiry Monitoring**

A certificate that expires silently takes down the entire public-facing API with no warning. Monitor certificate expiry across all domains and alert at 30 days, 14 days, and 7 days before expiry. For manually managed certificates, set calendar reminders independently of automated alerts — the consequence of missing expiry is severe enough to justify redundant reminders. For ACM or cert-manager managed certificates, expiry monitoring is still worth adding as a safety net since automation can fail.

**HSTS (HTTP Strict Transport Security)**

The gateway should set the `Strict-Transport-Security` header on all responses with a `max-age` of at least one year and `includeSubDomains`. This instructs browsers to only connect to the domain over HTTPS for the specified period, even if the user types `http://`. This prevents SSL-stripping attacks where a network attacker downgrades the connection to HTTP before the server can redirect. Once deployed, be certain about the domain and subdomain scope before setting HSTS — it cannot be undone within the max-age window, and a misconfiguration (e.g., a subdomain that legitimately needs HTTP) will break that subdomain for all users who have seen the header.

---

## Failure Modes & Mitigations

**LLM hallucination despite correct context.** The model generates an answer that isn't grounded in the retrieved chunks. Usually caused by too many irrelevant chunks diluting the context, or the model not following the grounding instruction strongly enough. Fix: tighten the re-ranker to reduce noise, strengthen the system prompt to require citation for every claim, add a faithfulness verification step.

**Retrieval misses the relevant document.** The answer exists in the corpus but the retrieval doesn't surface it. This is the most common failure in practice. Diagnosis: check context recall on a sample of queries. Fix: improve chunking, add hybrid search if not present, use query transformation to better align query phrasing with document phrasing.

**Access control misconfiguration.** A user retrieves a document they shouldn't have access to because the ACL metadata is incorrect or stale. Mitigation: treat ACL updates as high-priority pipeline events that re-index affected documents immediately. Audit logs for every retrieval. Regular ACL consistency checks that compare the vector database metadata against the source system's permissions.

**Stale answers from outdated documents.** The index hasn't been updated after a document was changed, so the retrieved chunks reflect an old version. Mitigation: event-driven re-indexing on document modification rather than periodic batch re-indexing. Store `indexed_at` on every chunk and monitor for drift between source system modification timestamps and index timestamps.

**LLM provider outage.** If the system depends on a single external LLM API, any outage takes the product down. Mitigation: implement a fallback to a secondary provider or a self-hosted model. For the fallback model, it's acceptable to trade some quality for availability — returning a slightly worse answer is better than returning nothing. Circuit breaker pattern at the LLM client layer so failures fail fast rather than hanging.

**Context window exhaustion on long documents.** Multi-turn conversations with many retrieved chunks can exceed the model's context limit. Mitigation: monitor total token count before sending to the LLM. Apply conversation summarization when history grows too long. Reduce the number of retrieved chunks if the conversation history is already large.

---

## Scaling Considerations

The ingestion pipeline and the query pipeline scale independently, which is one of the architectural advantages of separating them. But as the system grows to millions of users, every database layer has its own scaling ceiling — and each needs a different strategy.

**Vector Database** is the first to feel pressure as the document corpus grows. The most important optimization is keeping the index in memory — disk-based ANN search is orders of magnitude slower. When a single node can no longer hold the index in memory, shard the index across multiple nodes and fan out queries to all shards, merging results at the retriever layer. Managed services like Pinecone handle this transparently. For self-hosted Qdrant, horizontal sharding is supported natively. For multi-tenant deployments, namespace-level isolation ensures each tenant's index is independent — one tenant's growing corpus doesn't slow another's queries.

**MongoDB** handles millions of user profiles and conversation histories well, but only if the data model is designed with sharding in mind from the start. The natural shard key is `user_id` — all of a user's sessions and profile data live on the same shard, which means queries for a specific user never need to fan out across shards. Without a good shard key, MongoDB will distribute data randomly and cross-shard queries become expensive. TTL indexes are important here too: configure a TTL index on conversation documents older than your retention window (e.g., 90 days) so MongoDB automatically expires old data and the collection doesn't grow unboundedly. Replica sets provide read scalability — route read-heavy operations like session history lookups to read replicas to offload the primary. At millions of users, Atlas (MongoDB's managed service) handles the operational complexity of sharding and replication automatically.

**Redis** has a memory ceiling that becomes a real constraint at scale. A single Redis instance can hold gigabytes of session and cache data, but millions of concurrent sessions will exhaust it. **Redis Cluster** solves this by sharding data across multiple nodes using consistent hashing — session keys are automatically routed to the right node. The cache layer benefits from read replicas as well: cache reads (semantic query lookups, session fetches) can be distributed across replicas while writes go to the primary. Importantly, Redis is not designed for durability by default — if the Redis Cluster goes down, active session state is lost. The mitigation is the MongoDB layer: since every turn is asynchronously flushed to MongoDB, a Redis failure means users lose the last few seconds of their session at most, not their entire conversation history. Backfilling from MongoDB on reconnect is the recovery path.

**PostgreSQL** (audit logs, user accounts, document registry) is the most predictable database to scale because it's a well-understood relational workload. Connection pooling via **PgBouncer** is essential at scale — without it, thousands of API server instances each holding open connections will exhaust PostgreSQL's connection limit. Read replicas handle the audit log query load, which is read-heavy. For audit logs specifically, consider partitioning the table by month — querying last month's audit logs should not require scanning years of history. At extreme scale, audit logs can be offloaded to a data warehouse (BigQuery, Redshift) via streaming so the transactional database isn't burdened by analytical queries.

**Application layer** scaling is straightforward since the API servers are stateless — session state lives in Redis and MongoDB, so you can add API instances behind a load balancer freely. The LLM call is the primary latency bottleneck per request, so horizontal scaling of the API layer improves throughput proportionally without diminishing returns until the LLM provider becomes the bottleneck, at which point multi-provider routing and a self-hosted fallback model become necessary.

---

## Tech Stack

**Languages:** Python is the primary language for the backend — the entire AI/ML ecosystem (LangChain, LlamaIndex, sentence-transformers, vLLM, Unstructured) is Python-first, so fighting that with another language creates unnecessary friction. The API layer can be **FastAPI** (async, fast, automatic OpenAPI docs) or **Flask** for simpler setups. TypeScript/Node.js works for the API layer too if your team is more comfortable there, especially since most LLM provider SDKs have first-class TypeScript support.

**UI:** **Next.js** (React) is the standard choice for the web frontend — server-side rendering, easy deployment on Vercel, and the ecosystem around chat UIs (streaming, markdown rendering) is mature. For internal enterprise tools, **Streamlit** or **Gradio** let you ship a functional UI in hours without a frontend engineer. For Slack/Teams integration, native bot SDKs handle the interface layer entirely.

**API layer:** FastAPI with async endpoints handles the query pipeline well — the LLM call is I/O-bound so async matters. Expose a REST API for the UI and a WebSocket or SSE endpoint for streaming responses. Document the API with OpenAPI specs so other teams can integrate.

**AI frameworks:** LangChain or LlamaIndex for the query pipeline orchestration — both provide query rewriting, retrieval, re-ranking, and memory abstractions. LlamaIndex has stronger retrieval primitives (parent-child, sub-question engine); LangChain has a wider ecosystem of integrations. For teams that want minimal abstraction, the OpenAI SDK + vector DB client directly is cleaner to debug.

**Document parsing:** Unstructured.io for general enterprise documents (PDFs, Word, Excel, PowerPoint, HTML). Azure Document Intelligence or AWS Textract for PDFs with complex tables and forms. LlamaParse for mixed-content documents where tables and images need to be understood together.

**Embedding model:** `text-embedding-3-small` (OpenAI) is a strong default — 1536 dimensions, good MTEB retrieval scores, cheap at $0.02/million tokens. For on-premise, `bge-large-en-v1.5` (BAAI) is the best open-weight option.

**Vector database:** Qdrant for self-hosted (native hybrid search, good filtering, straightforward to operate). Pinecone for fully managed. pgvector on PostgreSQL for smaller deployments where simplifying the stack is worth more than raw performance.

**BM25 / keyword search:** Built-in with Qdrant's sparse vector support or Weaviate's BM25 module. Elasticsearch or OpenSearch for teams that need a dedicated keyword search cluster.

**Re-ranker:** Cohere Rerank API for the easiest path. `bge-reranker-v2-m3` (BAAI) for self-hosted.

**LLM:** GPT-4o for cloud deployments. Claude 3.5 Sonnet as an alternative. Llama 3.1 70B or Qwen 2.5 72B via vLLM for on-premise.

**Session / cache storage:** Redis for conversation history and semantic cache — fast reads, built-in TTL.

**Ingestion queue:** SQS + Lambda for cloud-native. Celery + Redis for self-hosted. Kafka for high-throughput multi-consumer pipelines.

---

## Cost Considerations

The two dominant cost drivers are **LLM inference** and **embedding generation**, and they have very different profiles.

LLM inference is the largest ongoing cost. A typical Q&A response might consume 2,000–4,000 input tokens (system prompt + retrieved chunks + conversation history) and 300–500 output tokens. At GPT-4o pricing, that's roughly $0.01–$0.02 per query. At 10,000 queries per day, that's $100–$200/day in LLM costs alone. The most effective lever for reducing this is semantic caching — in enterprise settings where many users ask the same questions, cache hit rates of 20–40% are realistic, directly cutting LLM spend proportionally. Model routing is the second lever: classify query complexity and route simple factual questions to GPT-4o mini (10x cheaper) and reserve the full model for reasoning-heavy queries.

Embedding costs are mostly a one-time indexing cost with small ongoing incremental costs for new documents. At `text-embedding-3-small` pricing ($0.02/million tokens), embedding a 1-million-page corpus costs roughly $400 upfront. Re-embedding on document updates is incremental — only changed documents need re-indexing. Query-time embedding is negligible: embedding a single query costs a fraction of a cent.

Vector database costs depend on whether you self-host or use managed services. Pinecone at 10 million vectors runs around $70–$100/month. A self-hosted Qdrant instance on a memory-optimized VM can hold the same index for less, but you pay for the operational overhead. For most teams early in growth, managed is worth it.

Re-ranking via the Cohere API costs $1 per 1,000 searches. At 10,000 queries/day that's $10/day — well worth the quality improvement. Self-hosting a re-ranker model eliminates this cost but requires a GPU-backed instance.

The total cost of a well-optimized system at 10,000 queries/day is typically in the range of $150–$300/month with smart caching and model routing in place.

---

## Monitoring & Observability

**Query pipeline tracing** is the foundation. Every user query should produce a trace that captures: the original query, the rewritten query after transformation, the top-k retrieved chunks with their similarity scores, the re-ranked ordering, the full prompt sent to the LLM (token count included), the response, latency at each stage, and the total cost of the request. Tools like LangSmith, Langfuse, or Arize Phoenix are purpose-built for LLM tracing and surface this without requiring custom instrumentation.

**RAG quality metrics** need to be tracked continuously in production, not just at launch. Faithfulness (is the answer grounded in the context?) and context recall (did we retrieve the relevant chunks?) should be computed on a sample of production queries using an LLM judge. A drop in faithfulness often signals a change in LLM behavior after a model update. A drop in context recall often signals index drift — documents have changed but haven't been re-indexed.

**Latency breakdowns** should be tracked per stage: document embedding latency, vector search latency, re-ranker latency, LLM TTFT (time to first token), and total end-to-end latency. This makes it possible to pinpoint exactly where latency is degrading when response times increase. Alert on p95 end-to-end latency exceeding your SLA threshold.

**Cost monitoring** should track spend per query, total daily/monthly spend, cache hit rate, and model routing distribution. A sudden spike in cost per query usually means the cache is cold, model routing has shifted to the expensive model, or prompt sizes have grown unexpectedly. Set budget alerts so cost regressions are caught before they compound.

**Index health** metrics are easy to overlook but important. Track the lag between document modification time and index time — if documents are being updated but the ingestion pipeline is backed up, users get stale answers and may not realize it. Also monitor for failed ingestion jobs that silently drop documents from the index.

**User feedback signals** are the ground truth for quality. A thumbs up/down on each response, or a "was this helpful?" prompt, gives you labeled data you can use to identify failure patterns and build regression tests. Even a 1% response rate on these signals generates hundreds of labeled examples per day at moderate query volumes, which is enough to run meaningful quality evaluations.
