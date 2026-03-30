# Design an AI-Powered Customer Support Chatbot

## Overview

An AI-powered customer support chatbot is a multi-channel conversation system that handles customer inquiries across web, email, and SMS, resolving as many issues autonomously as possible while escalating complex or high-emotion cases to human agents. When a customer sends a message — whether through a chat widget, an inbound email, or an SMS — it arrives at a channel adaptor layer that normalizes it into a unified message format and routes it into the core processing pipeline. The pipeline runs intent classification and sentiment analysis in parallel, checks the knowledge base for relevant policy and product information via RAG retrieval, and then routes the conversation: straightforward questions go to the LLM for response generation, emotionally escalated or high-stakes situations go to a human agent queue with full context pre-loaded. Every conversation generates a structured CSAT measurement at close, and the entire history — turns, classifications, escalation decisions, and satisfaction scores — is persisted for analytics, training data, and audit purposes. The whole round trip from customer message to first response token targets under 500ms on the web channel.

---

## Requirements

### Functional

The system must accept customer messages across at least three channels — a web chat widget, inbound email, and SMS — and maintain conversation continuity whether a customer switches channels mid-session or returns to a prior conversation days later. For each incoming message, it must classify the customer's intent (billing inquiry, order status, technical support, account change, complaint, and so on) and assess the emotional sentiment of the message. Based on that classification, it retrieves relevant content from the company's knowledge base — product documentation, return policies, shipping information — and for transactional data like order status and account details, executes tool calls against live operational systems. It generates accurate, on-brand responses grounded in that retrieved context. When it cannot resolve an issue, when the customer is clearly frustrated, or when the customer has explicitly asked for a human, the system must escalate seamlessly to a live agent queue — passing the full conversation transcript, intent classifications, and sentiment scores so the agent never asks the customer to repeat themselves. At the end of a resolved conversation it triggers a CSAT survey and records the response. It must also be able to create, update, and query support tickets in the backend ticketing system (Zendesk, Salesforce Service Cloud, Jira) on behalf of the customer or agent.

### Non-Functional

Response latency must feel conversational on the web channel — first token under 500ms and full response under 3 seconds for typical queries. SMS responses have a looser budget (under 10 seconds) because SMS is not a real-time interactive medium. The system must handle several thousand concurrent conversations without degradation — during product launches or service outages, support volume can spike 10–20x above baseline and the system must absorb that without collapse. All conversation content is sensitive customer data and must be encrypted at rest and in transit. For regulated industries like finance or healthcare, the system may need to avoid logging certain PII fields and must comply with configurable data retention policies. The intent classifier must maintain accuracy above 90% on the core intent taxonomy — below that threshold, misrouting becomes a customer experience problem serious enough to drive escalation rates up. Escalation must complete in under 2 seconds from the routing decision — a customer told "let me connect you with an agent" must not wait 30 more seconds for the handoff to register.

---

## High-Level Architecture

```
                        CHANNEL INGESTION

  Web Chat           Email (IMAP/SMTP)        SMS (Twilio)
      │                      │                      │
      └──────────────────────┼──────────────────────┘
                             ▼
                    Channel Adaptor Layer
                (normalize to unified format)
                             │
                             ▼
                       API Gateway
                  (auth, rate limiting,
                   routing, TLS term.)
                             │
                             ▼
                    Conversation Manager
               (load / create session + history)
                             │
               ┌─────────────┼─────────────┐
               ▼             ▼             ▼
        Intent          Sentiment       Input
     Classifier          Analyzer     Guardrails
               │             │             │
               └─────────────┼─────────────┘
                             ▼
                    Routing Decision Engine
               ┌─────────────┼──────────────┐
               ▼             ▼              ▼
         Auto-resolve    Escalate       Out-of-scope
          pipeline        pipeline        response
               │             │
               ▼             ▼
          RAG Retrieval   Human Agent
          (KB + tool      Queue + Ticket
           calls)         Creation
               │
               ▼
          LLM Response
          Generation
               │
               ▼
          Output Guardrails
          (PII redaction,
           brand safety)
               │
               ▼
          Channel Adaptor
          (format per channel)
               │
               ▼
        Response to Customer
               │
               ▼
     CSAT Survey (on conversation close)
```

---

## Key Components

**Channel Adaptor Layer** normalizes the wide variety of inbound message formats into a single internal message schema. A web chat message is a JSON payload over a WebSocket connection; an inbound email is a MIME-encoded document with HTML formatting, threading headers, and potentially attachments; an SMS is a plain-text string from a Twilio webhook. The adaptor strips the channel-specific envelope and produces a unified message object: `{ customer_id, channel, message_text, attachments, thread_id, timestamp }`. On the outbound side it does the reverse — a generated response is formatted appropriately for each channel. Email responses get proper threading headers and HTML wrapping; SMS responses get split at 160-character boundaries if needed; web responses stream as Server-Sent Events so the customer sees tokens arrive progressively.

**Intent Classifier** maps a customer message to one of a predefined intent taxonomy — typically 20–50 intents depending on the product surface area. It needs to be fast (under 100ms on GPU, under 300ms on CPU) because it is in the critical path of every message. For most deployments, a fine-tuned small encoder model (DistilBERT, DeBERTa-small) trained on the company's historical ticket data outperforms a general-purpose LLM call for this task — it is faster, cheaper, and produces more calibrated confidence scores. The confidence score matters: a low-confidence classification (below 0.6) should route to a clarification handler or a more conservative escalation path rather than committing to a potentially wrong intent and generating a mismatched response.

**Sentiment Analyzer** runs in parallel with the intent classifier and produces a continuous sentiment score and a discrete escalation signal. Most customer messages are neutral to slightly positive, but the system needs to detect frustration, anger, or distress reliably since these are routing signals independent of intent. A customer asking about order status can be calm or furious — the intent is identical but the appropriate response is very different. Sentiment is tracked per-turn and aggregated across the conversation; a session where sentiment has declined consistently over three or more turns should trigger an escalation review even if no single message crossed the individual threshold.

**RAG Retrieval** is the knowledge access layer for the auto-resolve pipeline. The knowledge base contains product documentation, FAQ content, return and refund policies, shipping information, and any other relatively static content that answers common questions. A vector database indexes this content and retrieves the most relevant chunks against the customer's rewritten query at runtime. But the knowledge base alone is not enough — for order status, account information, subscription details, or payment history, the system also needs access to transactional operational systems. These are accessed via tool calls in an agent loop: the LLM emits a structured call like `get_order_status(order_id="ORD-12345")`, the agent runtime executes it against the order management API, and the result is fed back into the next generation step. This combination of RAG for unstructured static knowledge and tool calls for live transactional data is what enables the chatbot to answer "why is my order late?" accurately without stale cached data.

**Human Agent Queue** is the escalation sink. When the routing engine triggers escalation — due to low classifier confidence, a high frustration signal, an explicit customer request, or a policy requiring human handling for certain intent types — the system packages the full conversation transcript with turn-level intent and sentiment annotations, the current ticket details, and a short LLM-generated summary of what has been tried so far. This context package is written to the agent queue database and surfaced in the agent desktop application so the agent sees full context the moment they open the conversation. The transition from bot to human must be declared to the customer: "I'm connecting you with a support specialist now. They'll have the full context of our conversation." The bot then goes silent for the remainder of that session.

**CSAT Tracker** fires a satisfaction survey at conversation close — either when the customer says goodbye or when the session expires after inactivity. For web chat, this is an inline rating widget (1–5 stars) with an optional text field. For email, a reply with a simple rating link. For SMS, a follow-up text with a numeric reply code. CSAT scores, verbatim comments, conversation IDs, intent classifications, and whether the conversation was escalated are all written to the analytics store so teams can track satisfaction trends by intent, channel, bot version, and escalation path.

---

## Data Flow

1. Customer sends a message via web chat, email, or SMS
2. The channel adaptor receives the inbound message via WebSocket, IMAP polling, or Twilio webhook, normalizes it into the unified message schema, and publishes it to the internal message bus
3. The conversation manager resolves the customer identity, loads the active session from Redis (within TTL) or reconstructs it from MongoDB (if expired), and creates a new session if none exists
4. The intent classifier, sentiment analyzer, and input guardrails run in parallel on the normalized message text
5. The routing decision engine evaluates intent confidence, sentiment score, escalation policy rules, and explicit escalation triggers to produce a routing decision
6. If routing to auto-resolve: the query transformer rewrites the customer message into a retrieval-optimized query using conversation history; RAG retrieval fetches relevant KB chunks; transactional data needs are filled via tool calls against live APIs
7. The LLM generates a response grounded in retrieved context and tool results, with internal citations logged but suppressed from the customer-facing output
8. Output guardrails check for PII leakage, off-brand language, and hallucinated policy claims before the response is delivered
9. The channel adaptor formats the response for the target channel and delivers it
10. The turn (message, response, intent, sentiment, retrieved chunks, tool calls, latency) is written to Redis and asynchronously flushed to MongoDB
11. If routing to escalation: the context package is assembled, a ticket is created or updated in the ticketing system, and the customer receives a handoff message
12. On conversation close, the CSAT survey is triggered and the response is recorded in the analytics database

---

## Workflow Orchestration

The auto-resolve pipeline is a synchronous request/response chain that must complete in under 3 seconds, so it is orchestrated in application code as a sequential chain with parallel fan-out where steps are independent. Intent classification and sentiment analysis always run in parallel since they have no dependency on each other — firing both simultaneously typically saves 100–300ms per message. The RAG retrieval and tool call steps are sequential because tool calls often depend on entities (an order ID, account ID) that need to be identified from the retrieved KB content or from a prior turn in the conversation before the correct transactional API can be called.

For the tool-calling agent loop, orchestration follows the standard LLM-tool execution pattern: the LLM generates a response, the orchestrator checks whether it contains a tool call, executes the tool if so, appends the result to the context, and calls the LLM again. A maximum iteration cap (4–5 rounds) prevents runaway loops. LangChain or LlamaIndex provide this loop out of the box with correct message formatting for each LLM provider. For teams that prefer minimal abstraction, the loop is roughly 50 lines of Python using the provider SDK directly and is substantially easier to debug.

The escalation pipeline is event-driven rather than synchronous. When an escalation decision is made, the system publishes an escalation event to an internal queue; a context assembler worker picks it up, assembles the transcript package, and writes it to the agent queue; a ticket is created or updated in the ticketing system. This decoupling means the customer-facing path is not blocked by the time it takes to notify the agent platform. The customer gets the handoff message within milliseconds; the agent sees the full context package appear in their queue within a few seconds.

---

## Database Design

The system needs four distinct storage layers, each with a different data model and access pattern that justifies its technology choice.

**Vector Database (Qdrant or Pinecone)** holds the embeddings for the knowledge base — product documentation, FAQs, policy documents — indexed for semantic similarity search. The knowledge base is queried using ANN search over dense floating-point vectors, which is exactly the workload a purpose-built vector database with an HNSW index is designed for. The metadata filter layer is also used to scope retrieval to the correct product line or customer tier — a query from a business-tier account customer should search the enterprise-tier documentation rather than the consumer FAQ. Qdrant's payload-based filtering handles this without degrading search latency.

**PostgreSQL** is the operational relational store. It holds customer profile records (customer ID, email, phone, account tier, linked CRM IDs), the intent taxonomy definition (intent name, routing rules, human-required flag), ticket records (ticket ID, status, priority, assigned agent, resolution notes), CSAT survey responses, and audit logs of every escalation decision. These are structured, transactional records with foreign key relationships — CSAT scores linked to tickets linked to customers linked to intents — and the relational model is what makes analytics queries like "average CSAT for billing escalations in the last 30 days" performant without an ETL pipeline.

**MongoDB** is the natural home for conversation history and session documents. A conversation is a variable-length array of turns, each containing the customer message, bot response, intent label, sentiment score, retrieved chunk references, tool calls made, and latency breakdown. The schema varies by turn type and evolves over the conversation's life. There are no joins needed — queries are always "all turns for conversation ID X." MongoDB's document model handles this naturally, and TTL indexes automatically expire old conversations per the data retention policy. User preference data (preferred language, accessibility settings, prior escalation history) also lives here, co-located with conversation history so both are fetched in a single lookup.

**Redis** is the hot-path ephemeral store: active session state (conversation turns within the current TTL window), the semantic query cache for knowledge base lookups, and rate-limiting token buckets per customer and per channel. Redis is the right choice for session state because it provides sub-millisecond reads and writes with built-in key expiry — a sliding 30-minute TTL on session keys means an idle conversation expires cleanly without any cron job. The semantic query cache stores embeddings and responses for recently answered questions so that when hundreds of customers all ask "what is your return policy?" within the same hour, KB retrieval and LLM generation only run once per unique question and Redis serves the rest.

---

## Caching Strategy

The most valuable cache layer is the **semantic query cache** for knowledge base responses. Before running retrieval and generation, the system embeds the incoming query and compares it via cosine similarity against a cache of recently answered queries stored in Redis. If a query is within a similarity threshold (0.92–0.95) of a cached query — "what is your return policy?" and "how do I return something?" should both hit the same cache entry — the cached response is returned directly. This bypasses RAG retrieval and LLM generation entirely, cutting the response time from 2–3 seconds to under 50ms. In customer support, the same questions are asked hundreds of times per day, so hit rates of 30–50% are realistic on FAQ-heavy topics. The TTL on cache entries should match how often the underlying policies change — weekly-updated policy documents might justify a 24-hour TTL, while dynamically changing content (promotions, outage-related FAQs) needs a much shorter window.

The **agent context cache** stores pre-computed handoff packages in Redis with a 10-minute TTL. When the bot escalates a conversation, it generates a suggested resolution summary using a brief LLM call. That summary is cached so when the agent opens the conversation in their desktop, the context loads instantly rather than triggering a new LLM call at the moment the agent needs it most.

Intent classification results are cached per-message-hash in Redis with a short TTL (5 minutes) to handle the case where a frustrated customer quickly resends the same message twice — a common pattern during high-emotion conversations. The embedding model output is cached indefinitely keyed by the SHA-256 of the normalized input text, since the same string always produces the same embedding from the same model version. Transactional tool call results — order status, account balance, shipping location — must never be cached beyond a few seconds, as serving stale transactional data to a customer asking about a live shipment is worse than the latency of a fresh lookup.

---

## Session Management

Session management has two layers: a fast ephemeral layer in Redis for active conversations and a permanent layer in MongoDB for conversation history that survives beyond the Redis TTL.

When a customer starts a new conversation — identified by their authenticated JWT on web, or by their normalized phone/email on SMS and email channels — the system resolves their customer ID, creates a session UUID, and writes an empty session document to Redis with a 30-minute sliding TTL. Simultaneously a session anchor is written to MongoDB so the permanent record exists even if Redis expires the session mid-conversation. Each turn updates the Redis document and resets the TTL; an actively running conversation stays in Redis indefinitely. At the end of each turn, the new message and response are asynchronously flushed to MongoDB so the persistent record is current within a few seconds without blocking the response path.

Cross-channel session continuity is one of the more complex aspects. If a customer opens a web chat, the session is JWT-authenticated and trivially linked to their account. When an SMS or email arrives, the channel adaptor resolves the customer ID from the phone number or email address and finds any existing active session or recent session history. If the customer was chatting on web 20 minutes ago and sends a follow-up SMS, the SMS response should be aware of the prior web conversation. The conversation manager handles this by checking MongoDB for any session linked to the resolved customer ID in the last N hours, and loading that context into the new channel session.

When a session expires from Redis and the customer returns, the conversation manager loads the last N turns from MongoDB and reconstructs a session context in Redis. The customer sees a "you were chatting with us earlier about X — would you like to continue?" prompt rather than starting from scratch. Long conversation management applies the same summarization strategy used in document Q&A systems: when turn count approaches the LLM's context window limit, older turns are summarized into a compressed context block and trimmed from the active turn list.

---

## Flow Diagrams

### Message Processing Pipeline

```mermaid
flowchart TD
    A([Customer sends message]) --> B[Channel Adaptor\nNormalize to unified format\nExtract customer_id, channel, text]
    B --> C[API Gateway\nValidate JWT / HMAC webhook sig\nExtract customer_id]
    C --> D[Conversation Manager\nLoad session: Redis → MongoDB fallback\nResolve cross-channel identity]
    D --> E{Session exists?}
    E -->|New customer| F[Create customer profile\nPostgreSQL + MongoDB\nGenerate session UUID]
    E -->|Returning customer| G[Load conversation history\nfrom Redis or MongoDB]

    F --> H
    G --> H

    H[Parallel: Intent Classification\n+ Sentiment Analysis\n+ Input Guardrails]

    H --> I{Input guardrails pass?}
    I -->|Blocked: PII / injection| J([Redact and log\nReturn safe error message])
    I -->|Pass| K[Routing Decision Engine\nEvaluate: intent confidence\nsentiment score\nescalation policy rules\nexplicit human request]

    K --> L{Route decision?}
    L -->|Escalate| M[Assemble context package\nFull transcript + intent + sentiment\nSuggested resolution summary LLM call\nCreate / update ticket]
    L -->|Out of scope| N([Return: cannot help with that\nSuggest contact info])
    L -->|Auto-resolve| O[Query Transformer\nRewrite query using conversation history]

    M --> P[Write to Agent Queue\nReturn handoff message to customer]

    O --> Q[RAG Retrieval\nVector search over KB\nACL filter by customer tier]
    Q --> R{KB results sufficient?}
    R -->|Need live data| S[Tool Call Agent Loop\nget_order_status\nget_account_info\nget_ticket_status\nmax 4 iterations]
    R -->|KB sufficient| T[Re-rank candidates\nSelect top 5 chunks]

    S --> T

    T --> W[LLM Response Generation\nGrounded in KB chunks + tool results\nCitation refs logged internally]

    W --> X{LLM emits tool call?}
    X -->|Yes| Y[Execute tool call\nAppend result to context\nLoop back to LLM]
    Y --> W
    X -->|No| Z[Output Guardrails\nPII redaction\nBrand safety\nHallucinated policy detection]

    Z --> AA{Output safe?}
    AA -->|PII found| AB[Redact PII spans\nContinue]
    AA -->|Policy hallucination| AC[Flag for review\nReturn safe canned response]
    AA -->|Pass| AD[Channel Adaptor\nFormat for target channel\nSSE for web / SMS split / email HTML]

    AB --> AD
    AC --> AD

    AD --> AE[Deliver response to customer]
    AE --> AF[Async: write turn to Redis + MongoDB\nUpdate CSAT trigger timer]
    AF --> AG{Conversation closed?}
    AG -->|Yes| AH[Trigger CSAT survey\nRecord score + verbatim in PostgreSQL]
    AG -->|No| AI([Wait for next message])
```

---

### Escalation and Human Handoff Flow

```mermaid
flowchart TD
    A([Escalation triggered]) --> B{Escalation reason?}
    B -->|Low classifier confidence| C[Clarification handler\nAsk customer to rephrase]
    B -->|High frustration sentiment| D[Escalate: priority = high]
    B -->|Customer requested human| D
    B -->|Intent policy: always human| D
    B -->|Bot failed after 3 turns| E[Escalate: priority = medium]

    C --> F{Customer rephrased?}
    F -->|Yes: reclassify| G([Return to main pipeline])
    F -->|No after 2 attempts| D

    D --> H[LLM: Generate 2-3 sentence\ncontext summary of issue\nand what bot has tried]
    E --> H

    H --> I[Assemble handoff package\nFull transcript\nIntent + sentiment per turn\nContext summary\nTransactional data fetched so far]

    I --> J[Create / update ticket\nin Zendesk / Salesforce\nPriority: high or medium\nStatus: waiting for agent]

    J --> K{Agents available?}
    K -->|Agent available| L[Assign ticket to agent\nPush notification to agent desktop\nAgent sees full context package]
    K -->|Queue full| M[Estimate wait time\nOffer: email callback\nor schedule callback]

    L --> N([Customer: connecting you now\nBot goes silent])
    M --> O([Customer: reference #X\nWe will respond within Y])

    N --> P[Agent responds to customer\nUpdates ticket as resolved]
    O --> Q([Async agent response via email / SMS])

    P --> R[Conversation close\nCSAT survey triggered]
    Q --> R
```

---

## API Design

The system exposes four API layers: the external channel-facing API consumed by the web widget, email processor, and SMS adapter; internal service APIs for the pipeline components; a tool calling API for the agent loop; and a management API for admins.

### 1. External Channel API

All inbound messages from the web widget use WebSocket for bidirectional streaming. REST endpoints handle async channels and session management.

```
WebSocket  /ws/v1/chat
  Client → { session_id, message, attachments? }
  Server → { event: "token", data: { token: "..." } }
  Server → { event: "done", data: { response, intent, sentiment,
              escalated: bool, ticket_id?, latency_ms } }

POST /api/v1/messages                         — inbound from email / SMS adaptors
Body:    { customer_id, channel, message_text, thread_id?, attachments? }
Returns: { message_id, session_id, status: "processing" }

GET  /api/v1/sessions/{session_id}/history    — paginated conversation turns
POST /api/v1/sessions                         — create new session
GET  /api/v1/sessions/{session_id}/status     — current session state + ticket_id

POST /api/v1/csat                             — record CSAT rating at conversation close
Body:    { session_id, rating: 1-5, verbatim?: "..." }
Returns: { recorded: true }
```

JWT authentication is required for web channel users. For SMS and email channels, HMAC-signed webhook payloads from Twilio and the email processor substitute for JWT — the signature is validated at the channel adaptor layer using a shared secret, and only the resolved `customer_id` is passed downstream.

### 2. Internal Service APIs

These run inside the private VPC, authenticated via service-to-service tokens.

```
POST /internal/v1/classify/intent
Body:    { message_text, session_history }
Returns: { intent: "order_status", confidence: 0.94, secondary_intent?: "..." }

POST /internal/v1/classify/sentiment
Body:    { message_text, session_history }
Returns: { score: -0.7, label: "frustrated", escalation_signal: true }

POST /internal/v1/retrieve
Body:    { query_text, query_embedding, customer_tier, top_k: 20 }
Returns: { chunks: [{ chunk_id, text, source, score }] }

POST /internal/v1/escalate
Body:    { session_id, reason, priority }
Returns: { ticket_id, queue_position, estimated_wait_seconds }
```

### 3. Tool Calling API

The LLM's tool calls are dispatched through a unified endpoint. Each tool has a JSON schema the LLM uses to generate correct parameters; the dispatcher validates parameters against the schema before execution and returns a structured error the LLM can handle gracefully if a tool call is malformed.

```
GET  /internal/v1/tools                       — list tools + schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, session_id, customer_id }
Returns: { result, error?, execution_ms }
```

Registered tools include `get_order_status`, `get_account_info`, `get_ticket_status`, `create_ticket`, `update_ticket`, `get_return_policy`, `get_shipping_estimate`, and `send_email_followup`.

### 4. Admin Management API

```
GET  /admin/v1/intents                        — list intent taxonomy + routing rules
POST /admin/v1/intents                        — add new intent
PUT  /admin/v1/intents/{id}/rules             — update routing rules (auto / escalate / human)
GET  /admin/v1/analytics/csat                 — CSAT trends by intent / channel / period
GET  /admin/v1/analytics/escalation-rate      — escalation rate breakdown by intent
POST /admin/v1/kb/documents                   — add / update KB document
GET  /admin/v1/conversations/{id}             — full conversation replay for QA
```

---

## API Gateway & Load Balancing

Every external message — WebSocket from the web widget, Twilio SMS webhook, or email ingestion service — passes through the API gateway before reaching any application server. The gateway handles JWT validation for authenticated web users and HMAC signature verification for channel webhooks. Application servers never touch raw tokens — the gateway forwards only a trusted `customer_id` header downstream, so auth logic is centralized in one place. Rotating the signing key or switching auth providers requires a change in exactly one component.

Rate limiting is enforced at the gateway using a token bucket per customer ID in Redis: 30 messages per minute per customer (enough for an active support conversation while blocking scripted abuse) and 10,000 messages per minute per channel. During load spikes — a service outage driving 10x normal volume — the rate limiter protects the LLM inference layer from being overwhelmed. Requests exceeding the limit receive a `429` with `Retry-After` so the channel adaptor can surface a meaningful delay message to the customer rather than showing an error.

WebSocket connections for web chat require special gateway handling. Standard HTTP load balancers can break WebSocket sessions if they route different requests from the same session to different backend instances. The correct approach is to route WebSocket connections by `session_id` hash (consistent hashing) so a given session always reaches the same API server for its connection lifetime — while storing all session state in Redis so that if that instance goes down and the client reconnects, any other instance can pick up the session transparently.

Circuit breakers wrap every downstream dependency — the intent classifier, sentiment analyzer, vector database, LLM provider, and ticketing system. When the LLM provider circuit is open, the system falls back to a pre-computed response library keyed by the top predicted intent — quality is lower but the customer gets a coherent response rather than an error. When the ticketing system circuit is open, ticket creation is queued locally and replayed when connectivity restores. When the sentiment analyzer is open, routing defaults to conservative escalation for messages containing negative-sentiment keywords rather than dropping sentiment signals entirely.

TLS 1.3 is enforced at the gateway. The single round-trip handshake reduces connection establishment latency, and TLS session resumption eliminates handshake overhead for returning users whose browser holds a valid session ticket. mTLS is configured between internal services using short-lived certificates from an internal CA managed by HashiCorp Vault. Internal services reject connections without a valid client certificate, which prevents any traffic that breaches the VPC perimeter from reaching internal endpoints. HSTS is set with a one-year max-age so browsers always connect over HTTPS and SSL-stripping attacks are prevented at the protocol level.

---

## Key Design Decisions & Trade-offs

**Fine-tuned classifier vs. LLM-based classification.** Using a fine-tuned small encoder model for intent classification rather than routing through the main LLM saves 100–300ms of latency on every message at a fraction of the per-call cost. The trade-off is that the classifier requires a labeled training dataset and periodic retraining as new intents emerge. The recommended approach is to use the fine-tuned classifier for the stable core intents and a zero-shot LLM classification step for the long tail of unusual intents that appear rarely enough that labeled training data does not exist.

**Separate sentiment model vs. embedding sentiment in the intent classifier.** Running intent and sentiment as separate models adds infrastructure complexity but is the right call because the two signals are independent and have different update cycles. The sentiment model benefits from fine-tuning on company-specific language patterns (your customers may express frustration differently from a generic training corpus), while the intent model is updated when new product features or categories require new intents. Decoupling them means either can be retrained and deployed independently without touching the other.

**Hybrid RAG plus tool calls vs. pure RAG.** A pure RAG approach — attempting to embed everything including live transactional data into the knowledge base — fails for order status and account data because that data changes in real time. An order indexed yesterday may have shipped this morning. Tool calls against live APIs are the correct pattern for real-time transactional data, while RAG handles the static policy and documentation corpus. The complexity cost is a more sophisticated agent loop with a maximum-iteration guard, but the accuracy benefit on order-related queries makes this architecture clearly correct.

**Escalation policy as database configuration vs. hardcoded rules.** Rather than encoding escalation rules in application code, the routing decision engine reads policy rules from PostgreSQL at startup and polls periodically for changes. This lets support operations managers adjust which intents require human handling, what sentiment threshold triggers escalation, and which customer tiers get priority queue positioning — without an engineering deployment. The trade-off is slightly more complex routing logic and a need to cache the policy rules in Redis to avoid a database lookup on every message.

**Conversation continuity across channels.** Treating each channel as a separate identity silo is operationally simpler but produces a poor customer experience — a customer who escalates from web chat to phone should not have to re-explain their issue. Implementing cross-channel identity resolution (resolving customer ID from phone number, email, or authenticated session) adds complexity to the channel adaptor and conversation manager but is the correct default for any system that handles multi-channel interactions at scale.

---

## Failure Modes & Mitigations

**Intent classifier returns low confidence across all intents.** This happens when customers write in an unsupported language or when a new product issue generates messages unlike anything in the training distribution. Mitigation: a confidence floor threshold (0.5) below which the routing engine defaults to a clarifying question or conservative escalation. Monitor the classifier's confidence distribution as a time series — a sudden shift toward low-confidence outputs often precedes a major customer-impacting event (a new outage, a product change) by minutes and is a useful early warning signal.

**LLM generates a response that contradicts current company policy.** The LLM may have internalized outdated policy from training data and state it confidently in a response. Mitigation: output guardrails run a consistency check between the generated response and the retrieved KB chunks. If the response makes a policy claim not supported by any retrieved chunk, it is flagged and replaced with a conservative fallback that points the customer to the official policy page. The underlying fix is ensuring KB content is always current via event-driven re-indexing on document update.

**Escalation queue overwhelmed during a service outage.** A major outage can drive 10–20x normal escalation volume, filling the agent queue and leaving customers waiting indefinitely. Mitigation: an overflow mode activates when queue depth exceeds a threshold — new escalations enter a callback scheduling flow rather than a live queue, and the bot continues attempting resolution with a higher patience tolerance. The agent queue platform must support priority lanes so high-value customers reach agents before lower-priority escalations regardless of arrival order.

**Customer PII leaks through the response.** The LLM might repeat back sensitive account details or payment information from the tool call context. Mitigation: output guardrails run PII detection using a dedicated model (Microsoft Presidio or a fine-tuned NER model) and redact detected PII spans before the response is delivered. Input guardrails also scrub PII from the context before it reaches the LLM, reducing the risk at the source. Certain PII fields (full credit card numbers, social security numbers) are never included in the LLM context at all — a strict allow-list controls what tool call results can be passed downstream.

**Transactional tool call times out.** The order management system or account API may be slow or unavailable. The agent loop wraps every tool call with a per-tool timeout (3 seconds) and treats a timeout as a structured error. The LLM is prompted to handle tool errors gracefully: "I was unable to retrieve your order status at the moment. Your order reference is X — our team will follow up via email within 24 hours." This is a far better customer experience than returning a generic error or hallucinating an order status.

---

## Scaling Considerations

The web chat service scales horizontally at the API layer with one important caveat: WebSocket connections are stateful at the connection level, so the load balancer must route by session ID hash (consistent hashing) to maintain connection affinity without splitting a session across instances. Since all session state lives in Redis, this is a connection management concern rather than a data consistency concern — any instance can reconstruct the session from Redis in milliseconds if a connection is lost and re-established.

The intent classifier and sentiment analyzer become bottlenecks as message volume grows because they are called on every message with non-trivial inference latency. Both models are served via a model serving framework (TorchServe or Triton Inference Server) with dynamic batching enabled — multiple concurrent messages are batched into a single GPU forward pass, dramatically increasing throughput per GPU. Horizontal scaling of the model server pool adds capacity proportionally. GPU spot instances reduce cost by 60–70% versus on-demand for inference workloads that can tolerate occasional preemption.

The LLM is the hardest component to scale because provider rate limits are outside your control. The mitigations are: the semantic query cache reduces LLM calls by 30–50% on FAQ-heavy traffic, model routing sends routine factual lookups to a cheaper and faster model (GPT-4o mini, Claude Haiku), and multi-provider routing (primary plus secondary provider plus a self-hosted vLLM fallback) ensures that hitting one provider's rate limit does not take the service down. The self-hosted fallback is the guaranteed capacity floor — traffic fails over to it automatically when all providers are rate-limited.

---

## Tech Stack

Python is the primary application language — the ML ecosystem (Transformers, sentence-transformers, LangChain) is Python-first and using a consistent language throughout avoids context-switching cost. FastAPI handles the HTTP and WebSocket API layer with async support so thousands of in-flight concurrent LLM calls do not block each other. The channel adaptors for email and SMS are lightweight async workers consuming from an internal message bus (Kafka or SQS depending on deployment environment).

Twilio handles SMS delivery and inbound webhook forwarding with minimal integration surface area. For email ingestion, an IMAP listener on a dedicated service account handles inbound parsing, and SendGrid handles outbound transactional email. Both are abstracted behind the channel adaptor interface so switching providers requires only the adaptor implementation to change. The intent classifier is a fine-tuned DeBERTa-v3-small model served via TorchServe — small enough to run on a modest GPU or even CPU for lower-volume deployments, and fast enough to stay under the 100ms latency budget. The sentiment analyzer uses a similar architecture.

For the LLM layer, GPT-4o handles complex multi-turn conversations and GPT-4o mini handles routine factual responses. Claude 3.5 Sonnet is the secondary provider for automatic failover. A self-hosted Llama 3.1 70B via vLLM is the last-resort fallback. Qdrant is the vector database for the knowledge base. PostgreSQL on RDS is the relational store for structured operational data. MongoDB Atlas handles conversation history. Redis on ElastiCache handles session state and caching.

---

## Cost Considerations

LLM inference is the dominant cost. A typical support message exchange might involve 1,500–3,000 input tokens (system prompt, KB chunks, conversation history, tool results) and 200–400 output tokens. At GPT-4o pricing this is roughly $0.008–$0.02 per message. At 100,000 messages per day, that is $800–$2,000 per day in LLM costs alone. The two most effective levers are the semantic query cache (30–50% hit rate on FAQ-heavy topics, each hit saving the full LLM cost) and model routing (directing routine order status queries through GPT-4o mini at roughly one-tenth the cost). Together these typically reduce LLM spend by 60–70% versus a naive single-model approach.

Twilio SMS costs per message segment add up at scale — $0.0079 per outbound segment in the US. For chatbot-heavy SMS traffic, monitoring average response length and trimming verbose responses to minimize message segments is a meaningful cost lever. A response that spans three SMS segments costs three times a one-segment response. Email delivery via SendGrid is negligible at typical support volumes. Infrastructure costs (API servers, model serving, vector database, Redis) typically run $1,000–$3,000/month at moderate scale (100,000 messages/day) depending on whether managed services or self-hosted deployments are used for the ML components.

---

## Monitoring & Observability

The most important business metric for this system is the **containment rate** — the percentage of conversations fully resolved by the bot without escalating to a human. This is the primary metric the system is optimized for and should be tracked daily by intent category, channel, and bot version. A drop in containment rate on a specific intent category is an early signal that either the classifier is misfiring on new message patterns or the KB content for that topic has gone stale.

**CSAT by containment path** tells you whether bot-resolved conversations are actually satisfying customers. A high containment rate with low CSAT means the bot is technically closing conversations but customers do not feel helped — this requires reviewing verbatim CSAT comments alongside conversation transcripts to understand where responses feel unhelpful or off-brand.

Every conversation produces a trace that captures: original message, intent and confidence, sentiment score, routing decision and reason, retrieved chunk scores, tool calls made and their results, LLM first-token latency, LLM total completion time, and end-to-end round-trip time. Langfuse or Arize Phoenix capture LLM call traces automatically. Alert when P95 web-channel message round-trip latency exceeds 5 seconds — empirically this is the threshold at which customers begin abandoning conversations. Track the intent classifier's confidence distribution as a time series; a shift toward lower confidence scores is an early warning of distribution drift driven by new customer behavior or a new product issue generating unfamiliar message patterns.

**Escalation rate by reason** is critical for diagnosing specific failure modes. Escalations with reason "low confidence" suggest a classifier gap that a retraining run can fix. Escalations with reason "high frustration after 3+ bot turns" suggest the bot is letting conversations degrade before escalating — the threshold should be tightened or the routing policy revised.
