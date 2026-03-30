# How Do You Design a RAG System That Handles Conflicting Information Across Sources?

## Overview

A RAG system that handles conflicting sources must do more than retrieve relevant chunks and pass them to a model — it must evaluate the relative trustworthiness and recency of what it retrieves, detect when sources disagree, and communicate that disagreement transparently rather than synthesizing a false consensus. A typical request through this system flows like this: the user asks a question, the system retrieves relevant chunks from multiple sources, scores each chunk for source credibility and recency, runs a conflict detection step to identify claims across chunks that are mutually contradictory, routes to an LLM that is explicitly prompted to present multiple perspectives when conflict exists and single-source answers when it does not, and returns a response that cites each claim with its source, date context, and a confidence indicator. The goal is to surface disagreement as useful information rather than silently resolving it in a way that might be wrong.

---

## Requirements

### Functional

The system retrieves and answers questions over a heterogeneous corpus — academic papers, news articles, technical documentation, regulatory filings, internal reports — where sources can and do contradict each other. It scores each source for credibility (peer-reviewed vs blog post, authoritative institution vs unknown author) and recency (a 2024 study supersedes a 2018 one in fast-moving fields). When retrieved chunks contain conflicting claims, the system explicitly detects the conflict and presents the competing perspectives rather than choosing one. Each claim in the response is attributed to its source with date context. When sources are in high agreement, the system synthesizes a confident response with supporting citations. When sources conflict significantly, the system acknowledges the conflict, explains the nature of the disagreement, presents each perspective with its source, and optionally recommends which source to trust for what reason. Users can configure a preference for authoritative sources (government agencies, peer-reviewed journals) over general sources, which shifts the confidence weighting accordingly.

### Non-Functional

The conflict detection step must not add more than 500ms to the query path — it should be a fast classification pass, not a deep reasoning step. The system must handle corpora of millions of documents across many source domains. Source credibility scores must be configurable and auditable — users should understand why one source is ranked more credible than another. The system must avoid hallucination specifically in the context of conflict resolution: the LLM should not manufacture a false synthesis when sources disagree, even if that would produce a neater-sounding answer. Confidence scores on claims should be calibrated — a 0.9 confidence score should correspond to a high agreement rate in practice, not just high model confidence in generating that answer.

---

## High-Level Architecture

```
  Documents (multi-source heterogeneous corpus)
            │
            ▼
     Ingestion Pipeline
   (parse, enrich with source
    metadata + credibility score)
            │
            ▼
   Vector DB + Metadata Index
   (chunks with source scores,
    recency timestamps, domains)
            │
            ▼

  User Query
       │
       ▼
  Query Pipeline
       │
       ▼
  Hybrid Retrieval
  (vector + BM25 + source filter)
       │
       ▼
  Source Scorer
  (credibility × recency weight
   per retrieved chunk)
       │
       ▼
  Conflict Detector
  (classify chunk pairs as
   supporting / contradicting)
       │
       ▼
  Response Router
  (high agreement → synthesis
   conflict detected → multi-perspective)
       │
       ▼
  LLM (with appropriate prompt
   per routing decision)
       │
       ▼
  Response + Citations
  + Confidence Scores
  + Conflict Disclosure
```

---

## Key Components

**Source Credibility Scorer** assigns a base credibility score to each source domain in the corpus at ingestion time. This score is stored in the chunk metadata and used to weight the influence of retrieved chunks during response generation. The scoring model is hierarchical: at the top are primary sources — peer-reviewed journals (MEDLINE, Nature, IEEE), government publications (FDA, CDC, NIST), official regulatory filings. Below that are reputable secondary sources — major newspapers, well-known industry analysts, established technical documentation. At the lower tier are general web sources, blogs, forums, and unverified content. The exact scores (e.g., peer-reviewed journal = 0.95, Reuters = 0.80, personal blog = 0.40) are configurable in the source registry and can be adjusted by domain experts. Crucially, these scores represent epistemic authority for factual claims — a personal blog might be the best source for an opinion but a poor source for a medical claim.

**Recency Weighter** adjusts the effective credibility of a chunk based on how old it is relative to the state of knowledge in its domain. A 2015 clinical guideline should be superseded by a 2024 one; a 1995 physics textbook may still be authoritative for its topic. The recency decay function is domain-specific: for fast-moving fields (AI research, drug approvals, financial regulations), a document older than 2 years gets meaningfully discounted; for stable fields (classical mathematics, established engineering standards), age is a weak signal. Domain categories and their decay rates are configured in the source registry. The effective score for retrieval weighting is `credibility_score × recency_multiplier(domain, document_date, query_date)`.

**Conflict Detector** is the most novel component. It takes a set of retrieved chunks that all appear relevant to the query and classifies pairs of chunks as: supporting (they make compatible claims), complementary (they address different aspects without contradiction), or conflicting (they make mutually exclusive claims about the same fact or event). This classification uses a small fine-tuned cross-encoder or a call to a fast LLM (GPT-4o mini or similar) with a tightly constrained classification prompt. The detector does not need to resolve the conflict — it only needs to flag that one exists and identify which claims are in opposition. Conflict detection does not run over all pairwise combinations (too expensive for large candidate sets) but over the top-K chunks ranked by source score after deduplication of near-identical claims.

**Response Router** takes the conflict detection result and selects the appropriate response strategy. If all retrieved chunks are supporting or complementary and the aggregate source scores are high, the router sends to the synthesis path: a standard RAG prompt asking for a grounded, cited answer. If the conflict detector finds significant opposing claims, the router sends to the multi-perspective path: a prompt that explicitly instructs the LLM to present each perspective separately, attribute each to its source, explain why sources differ, and refrain from synthesizing a single answer. If retrieved chunks are few, low-scored, or highly uncertain, the router sends to the low-confidence path with a prompt that instructs the model to express appropriate epistemic humility and recommend consulting primary sources.

**Confidence Scorer** produces claim-level confidence scores in the final response. Rather than a single confidence score for the whole answer, each major factual claim is scored based on: the number of supporting sources, the aggregate credibility score of those sources, the recency of the evidence, and the presence of counter-evidence. A claim supported by three recent high-credibility sources with no contradictions scores near 1.0. A claim supported by a single old low-credibility source that is contradicted by a recent high-credibility source scores much lower. These scores are displayed to the user alongside the citations to help them decide how much weight to give each claim.

---

## Data Flow

**Ingestion:**
1. A document is ingested. The Document Processor extracts text, metadata (title, author, publication date, URL, source domain), and structural information.
2. The Source Registry is queried for the domain's base credibility score and domain category. The score and domain are stored in the chunk metadata alongside the publication date.
3. The document is chunked and embedded. Each chunk stores: the chunk text, its source document metadata, the base credibility score, the publication date, and the domain category.
4. Chunks are upserted to the vector database with all metadata as filterable payload fields.

**Query:**
1. User submits a question. Query understanding runs: intent classification, query rewriting for retrieval.
2. Hybrid retrieval returns the top-50 candidate chunks, each carrying their source metadata and credibility scores.
3. The Source Scorer applies the recency multiplier to each chunk's credibility score, producing an effective_score per chunk. Chunks are reordered by effective_score as a pre-ranking step.
4. The top-20 chunks by effective_score are passed to the Conflict Detector.
5. The Conflict Detector evaluates pairs of claims and returns a conflict map: which chunk pairs have opposing claims and what the opposing claims are.
6. The Response Router reads the conflict map and the aggregate effective scores and selects a response strategy.
7. The appropriate prompt variant is constructed and sent to the LLM, along with the retrieved chunks (labeled with their source, date, and effective_score), and the conflict map if the multi-perspective path was selected.
8. The LLM generates a response following the prompt strategy — synthesis, multi-perspective, or low-confidence.
9. The Confidence Scorer annotates individual claims in the response with per-claim scores based on supporting evidence.
10. The response, citations (with source, date, credibility score, and claim-level confidence), and conflict disclosures are returned to the user.

---

## Workflow Orchestration

The ingestion pipeline is orchestrated by Prefect or Airflow. The critical difference from a standard RAG ingestion pipeline is the source metadata enrichment step — each document must be tagged with its domain credibility score from the source registry before embedding. If a new source domain is added to the corpus before it has been registered in the source registry, it should receive a conservative default score and be flagged for human review rather than silently receiving a high score. The pipeline includes a validation step that checks every document's source domain against the registry and quarantines unregistered domains for review.

The query pipeline orchestration is synchronous and sequential for the conflict detection and routing steps — conflict detection must complete before the router can decide on the response path, and the router must decide before the LLM prompt is constructed. The one place where parallelism applies is the hybrid retrieval step (vector and BM25 run simultaneously) and the claim confidence scoring step (which can run in parallel with streaming the response to the user, updating the confidence scores as the response renders). LangChain or LlamaIndex can express this pipeline declaratively, but the conflict detection and response routing logic is custom and not well-served by standard RAG chain abstractions — this is one of those cases where building the orchestration directly with the LLM SDK and a few custom classes is cleaner than bending a framework to fit.

---

## Database Design

This system needs the standard RAG storage layers plus some additional structures to support conflict detection and source management.

**Vector Database (Qdrant)** stores all chunk embeddings with rich metadata payload: source domain, publication date, base credibility score, author information, document URL, chunk position, and document ID. The metadata must support filtering at retrieval time — for example, a user who has configured a preference for peer-reviewed sources can pass a filter that restricts retrieval to chunks with `credibility_score >= 0.8`. The ability to filter on effective credibility at retrieval time is a key capability that justifies storing the score in the vector index metadata rather than only in PostgreSQL.

**PostgreSQL** stores the source registry — the authoritative record of domain credibility scores, domain categories, and recency decay parameters. It also stores document metadata (source URL, ingestion date, last verified date, who uploaded it), conflict log entries (when a conflict was detected between which documents, what the opposing claims were, what the resolution strategy was), and user configuration (whether a user has configured preferences for certain source types). The source registry is a small but critical table that is read on every ingestion and (through caching) on every query — it deserves careful schema design and change management.

**Redis** caches the source registry for fast lookups during both ingestion and query time, caches semantic query results with a short TTL (the conflict-detection-aware cache must be more conservative than a standard RAG cache, since a cached response might suppress a conflict that newly added contradictory evidence would reveal), and stores active session state for multi-turn conversations where the user may be following up on a previous conflict disclosure.

**NoSQL Document Store (MongoDB)** stores conversation histories. Multi-turn conversations about contested topics are particularly important to persist accurately — if a user asked about a topic where two sources conflicted and was told about the disagreement, their follow-up question ("which of those is more reliable?") needs full context about what the previous conflict detection found. MongoDB's document model handles variable-length turn arrays with embedded conflict metadata naturally.

---

## Caching Strategy

Caching in a conflict-aware RAG system requires more care than in standard RAG because a cached response that was generated under no-conflict conditions might become wrong if a new contradictory document is later ingested. This means cache TTLs must be shorter and cache invalidation must be more active.

**Semantic query cache (Redis)** still applies — if two users ask the same question and the corpus has not changed since the first was answered, the second user can receive the cached response. The critical addition is that the cache entry stores not just the response but the `effective_date` — the timestamp of the most recently ingested document that contributed to the answer. When validating a cache hit, the system checks whether any new documents in relevant domains have been ingested since that `effective_date`. If new documents exist, the cache entry is stale and must be recomputed. This turns semantic caching into a freshness-aware operation rather than a simple TTL expiry.

**Conflict detection result cache** stores the conflict map for a given set of chunk IDs. If the same combination of retrieved chunks is encountered for a semantically similar query (which the semantic query cache would detect), the conflict detection step can be skipped and the cached conflict map used. Since conflict is a property of the specific chunk pair combination, this cache is keyed on the sorted set of chunk IDs. The TTL is tied to ingestion freshness — if any of the chunks in the key have been updated or if new overlapping chunks have been added, the conflict map is invalidated.

The key difference from standard RAG caching is that here, a "miss" is not just about the query being novel — it also occurs when the evidence landscape has changed. Stale cached responses that silently omit newly discovered conflicts are worse than no caching at all in domains where accuracy matters.

---

## Session Management

Session management here carries the additional responsibility of maintaining context about previously disclosed conflicts across conversation turns. If the system told a user in turn 1 that sources A and B disagree about claim X, and in turn 2 the user asks "which one should I trust?", the session context must include the specific conflict that was identified — not just the general conversation history.

Each session stores conflict disclosures as structured metadata alongside the turn text: which document IDs were in conflict, what the opposing claims were, what the source scores were, and what recommendation (if any) was made. When the user asks a follow-up, the query transformer includes these conflict disclosures in the retrieval query context so the system can retrieve additional evidence to help adjudicate the conflict if needed. The session is stored in Redis (active) and MongoDB (persistent) using the same two-tier pattern as a standard conversational RAG system — Redis for low-latency active session reads, MongoDB for permanent record and recovery on session expiry.

---

## Flow Diagrams

### Query Pipeline with Conflict Detection

```mermaid
flowchart TD
    A([User submits question]) --> B[API Gateway\nValidate JWT\nExtract user_id + preferences]
    B --> C[Load session history\nRedis → MongoDB fallback\nInclude prior conflict disclosures]
    C --> D[Embed query + rewrite\nfor retrieval]
    D --> E{Semantic cache hit?\nFreshness check: new docs since cached?}
    E -->|Fresh cache hit| F([Return cached response])
    E -->|Miss or stale| G[Hybrid Retrieval\nVector + BM25\nOptional: credibility filter\nif user preference set]

    G --> H[Source Scorer\nApply recency multiplier\nCompute effective_score per chunk\nReorder by effective_score]
    H --> I[Select top-20 chunks\nby effective_score]
    I --> J[Conflict Detector\nClassify chunk pairs:\nsupporting / complementary / conflicting\nFast LLM or cross-encoder call]

    J --> K{Conflict level?}
    K -->|No conflict\nall supporting or complementary| L[High aggregate score?\nAll sources credible?]
    L -->|Yes - strong consensus| M[Synthesis prompt\nGrounded confident answer\nwith citations]
    L -->|Low credibility sources\nor sparse evidence| N[Low-confidence prompt\nExpress uncertainty\nRecommend primary sources]

    K -->|Conflict detected\nbetween high-score sources| O[Multi-perspective prompt\nPresent each view\nAttribute to source + date\nExplain disagreement]
    K -->|Conflict detected\nbetween low-score sources| P[Prefer high-score source\nNote dissenting low-score view\nPartial synthesis]

    M --> Q[LLM generates response]
    N --> Q
    O --> Q
    P --> Q

    Q --> R[Confidence Scorer\nAnnotate claims with\nper-claim confidence\nbased on supporting evidence]
    R --> S[Citation builder\nAttach source + date + score\nto each cited chunk]
    S --> T[Stream response + citations\n+ confidence scores\n+ conflict disclosure if applicable]
    T --> U[Async: write turn to session\nflush to MongoDB\nupdate semantic cache with freshness marker]
    U --> V([User sees answer with\ntransparent source context])
```

---

### Source Credibility and Conflict Detection Detail

```mermaid
flowchart TD
    A([Retrieved chunks with metadata]) --> B[For each chunk:\nLookup domain in source registry\nApply recency decay by domain category]
    B --> C[Effective score =\ncredibility × recency_multiplier]
    C --> D[Sort chunks by effective_score\nSelect top-20]

    D --> E[Conflict Detector Input:\ntop-20 chunks as text + metadata]
    E --> F[Fast classification call\nGPT-4o mini with\nclassification prompt\nor fine-tuned cross-encoder]

    F --> G{For each chunk pair\nthat address same claim...}
    G -->|Same claim, compatible facts| H[Label: SUPPORTING\nBoth chunks cite same direction]
    G -->|Different aspects, no overlap| I[Label: COMPLEMENTARY\nNo conflict, both pass to LLM]
    G -->|Mutually exclusive claims| J[Label: CONFLICTING\nRecord opposing claim pair]

    H --> K[Aggregate conflict map]
    I --> K
    J --> K

    K --> L{Any CONFLICTING pairs\ninvolving high-score chunks?}
    L -->|No| M[Route to synthesis path]
    L -->|Yes - both sides credible| N[Route to multi-perspective path\nInclude conflict map in prompt]
    L -->|Yes - one side clearly\nlower credibility| O[Route to partial synthesis\nFavor high-score\nDisclose dissent]
```

---

### Multi-Perspective Response Path

```mermaid
flowchart TD
    A([Multi-perspective path selected\nconflict map available]) --> B[Build structured prompt:\n- System: present competing views\n  do not synthesize false consensus\n  cite each claim to its source with date\n- Context: labeled chunks grouped\n  by their conflict cluster\n- Instruction: explain WHY sources differ\n  if inferable]
    B --> C[LLM generates response\nPerspective 1: [Source A, date]\nPerspective 2: [Source B, date]\nNote on disagreement]

    C --> D[Post-generation validation:\nDid LLM inadvertently synthesize?\nAre all cited sources in the retrieved set?]
    D --> E{Validation pass?}
    E -->|Synthesis detected - LLM ignored instructions| F[Regenerate with\nstronger grounding prompt\nand explicit no-synthesis constraint]
    F --> C
    E -->|Citation hallucination - cited\nsource not in retrieved set| G[Redact hallucinated citation\nAdd warning: citation unverifiable]
    G --> H[Confidence Scorer\nMark conflicting claims with\nlower confidence due to disagreement]
    E -->|Pass| H

    H --> I[Format response:\n- Perspective section per view\n- Source + date + credibility tier label\n- Conflict disclosure summary\n- Recommendation if one source\n  is significantly more credible]
    I --> J([Return to user])
```

---

## API Design

The API surface is similar to a standard RAG system with extensions to expose conflict metadata, source preferences, and confidence scores.

### 1. External API (User-Facing)

**Query**

```
POST /api/v1/query
Body:    {
  session_id,
  question,
  collection_id?,
  source_preferences?: {
    prefer_authoritative: boolean,   -- bias toward high-credibility sources
    min_credibility_score: float,    -- filter out sources below this threshold
    max_source_age_years: int        -- ignore documents older than N years
  }
}
Returns: SSE stream
  event: token   data: { token: "..." }
  event: done    data: {
    answer,
    citations: [{
      chunk_id, source_url, source_domain, publication_date,
      credibility_score, effective_score, relevant_claim
    }],
    conflict_disclosure?: {
      conflict_detected: true,
      opposing_pairs: [{
        claim_a: { text, source_url, date },
        claim_b: { text, source_url, date }
      }],
      resolution_strategy: "multi_perspective" | "favored_high_credibility" | "synthesis"
    },
    claim_confidence: [{ claim_text, confidence, supporting_source_count }],
    session_id
  }
```

The `conflict_disclosure` field is only present when conflict was detected. The `claim_confidence` array provides per-claim confidence scores so UI clients can visually distinguish high-confidence claims from low-confidence ones — for example, showing uncertain claims with a different visual treatment.

```
GET  /api/v1/sources                   — list ingested sources with credibility scores
GET  /api/v1/sources/{domain}          — get credibility metadata for a domain
POST /api/v1/sources/feedback          — user reports a source as unreliable (feeds review queue)
```

### 2. Internal Service APIs

**Conflict Detector**

```
POST /internal/v1/conflict/detect
Body:    { chunks: [{ chunk_id, text, source_domain, publication_date,
                      effective_score }] }
Returns: {
  conflict_map: [{
    chunk_a_id, chunk_b_id,
    relation: "supporting" | "complementary" | "conflicting",
    claim_a?: string,
    claim_b?: string,
    confidence: float
  }],
  has_significant_conflict: boolean,
  high_score_conflict: boolean
}
```

**Source Scorer**

```
POST /internal/v1/source/score
Body:    { chunks: [{ chunk_id, source_domain, publication_date }],
           query_date: string }
Returns: { scored: [{ chunk_id, base_score, recency_multiplier, effective_score }] }
```

**Confidence Scorer**

```
POST /internal/v1/confidence/score
Body:    { claims: [string], supporting_chunks: [...], conflict_map: {...} }
Returns: { claim_scores: [{ claim, confidence, reasoning }] }
```

### 3. Admin API

```
GET  /admin/v1/source-registry          — list all domain credibility scores
PUT  /admin/v1/source-registry/{domain} — update credibility score for a domain
POST /admin/v1/source-registry          — register a new domain with score and category

GET  /admin/v1/conflict-log
Params:  date_range, domain, min_conflict_count
Returns: { conflicts: [{ query, opposing_docs, resolution_strategy, date }] }
```

The conflict log is one of the most valuable admin views — it surfaces which document pairs are frequently in conflict, which can indicate outdated documents that should be retired from the corpus or domains where the source credibility scores need adjustment.

### Keeping Latency Low

The conflict detection step is the most novel latency addition compared to a standard RAG pipeline. It must complete in under 200ms to keep the total query time reasonable. Using a small fine-tuned cross-encoder (rather than a full LLM call) for conflict classification on the top-20 chunk pairs is the right trade-off — it is fast, deterministic, and the task (classify whether two short texts make opposing claims) is well within the capability of a small cross-encoder. The LLM call for conflict detection (GPT-4o mini) is a fallback for cases where the cross-encoder is unavailable, with a strict token budget to keep it fast.

---

## API Gateway & Load Balancing

The API gateway configuration for this system follows the same patterns as a standard enterprise RAG system — JWT validation at the gateway edge, routing to stateless application servers, rate limiting per user and tenant via token buckets in Redis. The specific additions are around the source preference headers: `x-source-min-credibility` and `x-source-max-age` can be passed as gateway-level headers that the gateway forwards to the application without modifying, enabling per-request source filtering without changing the request body schema.

Circuit breakers wrap the conflict detector service independently of the main LLM call. If the conflict detector is unavailable, the system falls back to the synthesis path with a note in the response that conflict detection was skipped — an honest acknowledgment that the source comparison was not performed rather than a silent omission. The fallback behavior is designed so that the system remains useful even when the conflict detection service is degraded, degrading gracefully rather than failing entirely.

SSL/TLS follows the same pattern as other systems in this architecture — TLS 1.3 at the gateway edge, HTTP within the private VPC, mTLS between services in regulated environments. The source credibility data in transit is not particularly sensitive, but the user queries and retrieved document content may be — all of which are encrypted in transit regardless of TLS configuration for the internal network.

---

## Key Design Decisions & Trade-offs

**Configurable credibility scores versus automatically learned scores.** An automatic credibility scoring system — learning source reliability from feedback signals and prediction accuracy — is more principled than a manually configured registry. But it requires ground truth (which sources turned out to be right when sources conflicted?) and takes time to accumulate enough signal. For most deployments, starting with a manually configured registry based on domain expert judgment and supplementing with a feedback mechanism that escalates systematic disagreements to human review is the practical approach. Automatic learning can be layered on top once enough labeled conflict data exists.

**Conflict detection on pairs versus holistic multi-document reasoning.** Pairwise conflict detection (classify each pair of chunks as supporting or conflicting) is computationally tractable and produces an interpretable conflict map. The alternative — passing all retrieved chunks to an LLM and asking it to identify all conflicts holistically — produces more nuanced conflict detection but is slower, more expensive, and harder to verify. Pairwise detection also has a clear failure mode (it misses multi-document patterns where A, B, and C each partially contradict each other but no single pair obviously conflicts) while holistic detection has a less predictable failure mode. Pairwise detection on the top-20 chunks is the right default.

**Presenting conflict versus hiding it to avoid confusing users.** The alternative to transparent conflict disclosure is to silently pick the highest-credibility source and present only that view. This produces cleaner, more confident-sounding responses but hides genuine uncertainty that users need to make good decisions. In use cases where users are making high-stakes decisions — medical, legal, financial — hiding conflicts is worse than disclosing them, even if disclosure is harder to present clearly. The system defaults to disclosure and lets teams configure whether to include the full conflict detail or a simplified summary.

**Claim-level confidence scores versus document-level credibility scores.** Document-level credibility scores (this source is generally reliable) are easier to compute and explain than claim-level confidence scores (this specific claim is well-supported). But document-level scores applied uniformly miss the case where a generally reliable source makes an error on a specific claim, or a generally low-credibility source happens to be correct. Claim-level confidence, while more complex, is more useful to users because it tells them specifically which parts of the response to scrutinize. The cost is that computing claim-level scores requires the confidence scorer to analyze each claim individually against the evidence, adding latency and complexity.

**Source age as a proxy for reliability in dynamic fields.** Using document date as a recency signal is a useful heuristic but an imperfect one. A 2020 clinical study may still be the best available evidence on a topic even if newer studies exist, because the newer studies might address a different population or use a different methodology. The recency decay function is calibrated at the domain level to avoid over-penalizing legitimately current older documents. For high-stakes domains, the recency weighting is exposed to users in the citation metadata so they can evaluate it themselves rather than relying entirely on the system's weighting.

**Hallucination risk is higher when sources conflict.** When the LLM is asked to synthesize across contradictory sources, it is more likely to generate claims that are not grounded in any specific source — it fills the gap between the contradictions with plausible-sounding but fabricated synthesis. The multi-perspective prompt strategy mitigates this by explicitly instructing the model to present views rather than synthesize, but it does not eliminate the risk. The citation verifier in the post-generation step checks that each cited source is in the retrieved set and that the cited text is consistent with what the chunk actually says — this catches the most egregious hallucinations.

---

## Failure Modes & Mitigations

**Conflict detector false negatives — missing a real conflict.** If the conflict detector fails to flag two chunks that do actually contradict each other, the system routes to the synthesis path and the LLM may produce a response that is wrong because it averaged conflicting facts. Mitigation: monitor the conflict detection recall rate against a labeled test set of known conflicts. Alert when recall drops below threshold. For the most consequential domains (medical, legal), run a second-pass validation LLM call that checks whether the generated synthesis is actually consistent with all cited sources.

**Credibility score gaming.** A bad actor who can contribute documents to the corpus might try to get their documents into a high-credibility source category to have them treated as authoritative. Mitigation: the source registry requires explicit registration and human review for any new domain entering the top credibility tiers. Source domains are registered against the organizational domain (e.g., `nejm.org` for the New England Journal of Medicine) and cannot be changed without audit. Documents from unregistered domains receive a low default score.

**LLM synthesizing false consensus despite the multi-perspective prompt.** Even with an explicit instruction not to synthesize, LLMs sometimes violate the instruction and produce a single merged answer. Mitigation: the post-generation validation step classifies whether the response contains a synthesis claim. If it does, the response is regenerated with a stronger constraint prompt (explicit negative instruction: "do not combine these views into a single statement"). After two failures to comply, the system falls back to returning the raw conflicting chunks with a template response that explains the disagreement without LLM generation.

**Stale source registry.** A source's credibility may change over time — a journal that was reputable may become predatory, a government agency's guidance may be superseded. If the registry is not updated, the system continues treating the source as high-credibility. Mitigation: the conflict log surfaces sources that are frequently on the losing side of conflicts with more recent high-credibility sources — a signal that the source's effective credibility should be reviewed. Quarterly review of the top-10 most-frequently-conflicted sources is a reasonable maintenance cadence.

**Retrieval missing the key conflicting source.** If retrieval does not surface the most important contradictory document, the conflict detector never sees it, and the response presents a false consensus. This is the standard RAG retrieval failure applied to the conflict case. Mitigation: hybrid search (vector + BM25) maximizes retrieval recall. Using a diverse retrieval strategy that samples from multiple source credibility tiers ensures that both high and low credibility perspectives are represented in the candidate set, not just the highest-scoring ones.

---

## Scaling Considerations

The conflict detector is the component with the most unusual scaling characteristics. At low query volumes, running the conflict detection as a synchronous LLM call is fine. At high query volumes (thousands of queries per minute), the conflict detection LLM calls become a bottleneck and a significant cost. The scaling strategy is to train a lightweight cross-encoder classifier specifically for the conflict detection task — this model can run on CPU at very high throughput (thousands of pair classifications per second) and replaces the LLM call for the routine case. The LLM call is reserved for edge cases where the cross-encoder's confidence is low.

The source registry and credibility score lookups are high-frequency, low-data-volume operations. Caching the full source registry in Redis memory (it is a small table — hundreds to a few thousand domains at most) means every lookup is a sub-millisecond in-memory read. The registry is updated infrequently (a few times per week at most), and a pub/sub invalidation on update keeps all instances fresh within seconds.

Vector and keyword index scaling follows the same patterns as any large-scale RAG system — shard by source domain or document category, fan out retrieval queries, merge at the application layer. The additional metadata (credibility scores, publication dates) adds modest overhead to index storage but does not change the fundamental scaling approach.

---

## Tech Stack

**Languages and frameworks:** Python for the backend, FastAPI for the API layer. The conflict detection model and confidence scoring model are both Python-native, and the LangChain or LlamaIndex orchestration ecosystem is Python-first. The cross-encoder for conflict detection is served via a small FastAPI service backed by a CPU instance.

**Conflict detection model:** A fine-tuned `bge-reranker-v2-m3` or a similar cross-encoder, fine-tuned on pairs of text labeled as supporting/complementary/conflicting. Training data can be bootstrapped by using an LLM to generate labeled pairs from the existing corpus and then using human-reviewed conflicts from the conflict log to improve calibration. GPT-4o mini as a fallback for the classification when the cross-encoder confidence is below threshold.

**Vector database:** Qdrant, for its strong payload metadata filtering support — filtering by `credibility_score >= 0.8` or `publication_date >= 2022-01-01` at the ANN retrieval level is a first-class Qdrant feature. This is not equally well supported in all vector databases.

**Source registry:** PostgreSQL for the source of truth, Redis for in-memory caching of the full registry. The registry schema includes domain, base_credibility_score, domain_category, recency_decay_per_year, last_reviewed_date, and notes.

**LLM:** GPT-4o for the multi-perspective response path, where reasoning quality matters most. GPT-4o mini for the conflict detection classification call when the cross-encoder is unavailable. Llama 3.1 70B via vLLM for on-premise deployments where document content cannot leave the organization's network.

---

## Cost Considerations

The conflict detection step adds an incremental cost per query. If using a fine-tuned cross-encoder on CPU, the marginal cost is essentially zero beyond the CPU compute time. If using GPT-4o mini for conflict detection, the cost is approximately $0.001-0.003 per query (a short classification prompt over 20 chunk summaries). At 10,000 queries per day, this adds $10-30/day — modest but worth tracking. Training and maintaining the cross-encoder is the preferred long-term approach: the one-time training cost (a few hours of GPU time) amortizes very quickly over query volume.

The multi-perspective LLM calls are more expensive than standard synthesis calls because the prompt includes more context (multiple conflicting source chunks) and the response is longer (presenting multiple perspectives). Routing only genuinely conflicting queries to the more expensive path is important — if the conflict detector has high precision, most queries take the standard synthesis path and only a minority get the premium multi-perspective treatment.

Semantic caching is more conservative here than in standard RAG because of the freshness requirement, which reduces cache hit rates. Expect 10-20% cache hit rates rather than the 20-40% achievable in a more aggressively cached system. The lower hit rate is worth the improved accuracy guarantee.

---

## Monitoring & Observability

**Conflict detection rate** — the fraction of queries where conflict was detected — is an important system health metric. If it is consistently 0%, the conflict detector is likely misconfigured or failing silently. If it is consistently very high (80%+), the corpus may have too many low-quality sources that disagree with each other, or the detection threshold may be too sensitive. Track the conflict detection rate per corpus collection and per source domain to identify which parts of the knowledge base are most contested.

**Source coverage per response** — the distribution of source credibility tiers across retrieved chunks — reveals whether retrieval is systematically favoring certain source types. If responses consistently cite only high-credibility sources, the retrieval layer may be effectively over-filtering. If responses frequently cite low-credibility sources as primary evidence, the credibility weighting is not working as intended.

**Citation accuracy** — the fraction of cited sources that are actually in the retrieved set and whose cited text matches the original chunk — catches LLM hallucinations in the citation layer. This should be tracked per response and aggregated. A hallucinated citation in a conflict-aware system is particularly harmful because it can fabricate a consensus that does not exist or invent a conflict between sources that agree.

**User feedback on conflict disclosures** — when users respond to conflict disclosures by providing feedback (marking one source as more reliable, flagging a conflict as incorrect), these signals should be captured and fed back to the source registry review queue. Systematic patterns in user feedback are the most valuable signal for improving credibility scores over time, since they reflect actual user experience rather than theoretical domain authority.

**Confidence calibration** — the actual agreement rate for claims that scored, say, 0.9 confidence should be around 90%. Measure this by following up with users (or using an LLM judge) on a sample of high-confidence claims and checking whether they were accurate. If confidence scores are poorly calibrated (the system claims 0.9 confidence but is accurate only 60% of the time), the confidence scorer needs retraining.
