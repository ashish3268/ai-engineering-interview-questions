# Design an AI-Powered Legal Document Review System

## Overview

An AI-powered legal document review system helps attorneys and legal operations teams analyze contracts faster by extracting key clauses, scoring risk, flagging deviations from standard templates, generating redlines, detecting privilege-sensitive content, and producing a structured review summary — all without replacing the attorney's final judgment. A typical review request flows like this: a contract is uploaded to the system, the document is parsed and segmented into individual clauses, each clause is classified by type (indemnification, limitation of liability, payment terms, governing law) and scored for risk against the organization's playbook, the system compares the clause language to standard templates and highlights deviations with proposed alternatives, a redline is generated showing recommended changes, and the whole package is delivered as a review memo that the attorney can read, modify, and act on in minutes rather than hours. Multi-jurisdiction support means the playbook can vary by governing law, and audit trails ensure every review action is defensible in discovery.

---

## Requirements

### Functional

The system accepts contracts and legal documents in PDF, Word, and plain text formats, segments them into individual clauses, classifies each clause by type, scores overall document risk and per-clause risk against a configurable playbook, compares clauses to the organization's standard template library and highlights deviations, generates redlines with proposed language changes, detects attorney-client privileged content and flags it separately to prevent inadvertent disclosure, supports multiple jurisdictions so playbook rules can vary by governing law or geography, integrates with contract lifecycle management (CLM) systems for document ingestion and status updates, and produces a structured review memo summarizing findings. For large documents or document sets (due diligence reviews, M&A data rooms), the system supports batch processing with a consolidated summary across all documents.

### Non-Functional

The system must treat all document content as highly sensitive — attorney-client privileged, confidential, and often subject to data retention and residency requirements. This means audit trails for every access, strict data handling policies, and support for on-premise or private cloud deployment. Response time for a single contract review should be under two minutes for documents up to 50 pages, and under 10 minutes for documents up to 200 pages. Accuracy is non-negotiable in the legal context: the system must be conservative — it is far better to flag something for attorney review than to silently miss a risk. The attorney is always the final decision-maker; the system's role is to accelerate their review, not to automate their judgment. The system must be auditable end to end: every AI-generated finding should be traceable to the exact clause text that produced it.

---

## High-Level Architecture

The system has two major pipelines: the **ingestion and analysis pipeline** that processes documents as they arrive, and the **review and collaboration pipeline** that supports attorneys working through the findings.

```
                  INGESTION & ANALYSIS PIPELINE

  Document Upload (PDF / Word / CLM webhook)
            │
            ▼
      Document Processor
   (parse, extract, segment)
            │
            ▼
     Clause Segmenter
  (structure extraction)
            │
            ▼
    Clause Classifier
   (type + jurisdiction)
            │
        ┌───┴──────────────────┐
        ▼                      ▼
  Risk Scorer             Template Comparator
  (per-clause +           (deviation detection
   document-level)         + redline gen)
        │                      │
        └──────────┬────────────┘
                   ▼
        Privilege Detector
        (attorney-client flag)
                   │
                   ▼
          Review Memo Builder
          (structured summary)
                   │
                   ▼
          Review Package Store
          (PostgreSQL + S3)


                  REVIEW & COLLABORATION PIPELINE

  Attorney (Web UI / CLM integration)
            │
            ▼
     Review Workspace
  (clause navigator + redline)
            │
        ┌───┴───┐
        ▼       ▼
   Accept /   Comment /
   Reject     Escalate
        │       │
        └───┬───┘
            ▼
     Audit Log + CLM Sync
```

---

## Key Components

**Document Processor** handles the messy reality of legal documents: PDFs scanned from physical documents (requiring OCR), PDFs with complex table and exhibit structures, Word documents with track changes already applied, and redlined documents where the markup needs to be parsed separately from the base text. Layout-aware parsing tools like Azure Document Intelligence or AWS Textract handle the heavy lifting for complex layouts. Unstructured.io handles standard formats. The processor extracts not just the text but the document structure — article headers, section numbering, defined terms (which appear in quotation marks with initial capitals and are typically found in the definitions section), and exhibits or schedules referenced in the main body. Preserving this structure is critical because clause risk often depends on cross-references: a limitation of liability clause that refers to the defined term "Damages" needs to be evaluated in light of how that term is defined elsewhere.

**Clause Segmenter** takes the cleaned, structured document text and splits it into individually analyzable units. Legal contracts don't segment cleanly by fixed token count — the natural unit is a clause or subsection. The segmenter uses a combination of structural signals (numbered sections, header hierarchy, paragraph breaks) and an LLM pass to identify clause boundaries and assign each segment to its containing article. Each clause is tagged with its section reference (e.g., Section 8.2(a)), its position in the document, and its parent section for context. This structured representation is what allows the system to later say "Clause 8.2(a) — Indemnification" rather than "chunk 47 of the document."

**Clause Classifier** assigns each clause to one of the standard legal clause types: indemnification, limitation of liability, intellectual property ownership, confidentiality, payment terms, termination, governing law, dispute resolution, representations and warranties, data privacy, force majeure, and so on. The classifier also determines the applicable jurisdiction from the governing law clause so that playbook rules can be applied correctly — a clause that is standard and acceptable under New York law may be problematic under English law. Classification uses a fine-tuned model (or GPT-4o with a well-engineered prompt and few-shot examples from the organization's playbook) and returns a classification label with a confidence score. Low-confidence classifications are flagged for attorney review.

**Risk Scorer** evaluates each clause against the organization's configured playbook — a set of rules that define what language is acceptable, what language is concerning, and what language is unacceptable for each clause type. The playbook is the codification of the legal team's institutional knowledge: "We never accept uncapped indemnification obligations. We prefer mutual limitation of liability caps at 12 months of fees. We require data breach notification within 48 hours." The risk scorer compares extracted clause text against these rules and produces a per-clause risk score (Low / Medium / High / Unacceptable) with a structured explanation of which playbook rules the clause violates and why. Document-level risk is an aggregate that highlights the single highest-severity issue alongside a summary of all findings.

**Template Comparator** takes each classified clause and compares it against the organization's standard template for that clause type. The comparison goes beyond exact text matching — it identifies semantic deviations (language that means something different from the standard, even if differently worded), missing protections (provisions that appear in the standard but are absent from the incoming contract), and additions (provisions in the incoming contract that are not in the standard). For each detected deviation, it generates a proposed alternative using the organization's preferred language. These proposed alternatives, together with the identified changes, form the basis of the redline.

**Privilege Detector** is a specialized component that runs over the full document looking for indicators of attorney-client privilege: legal advice language, communications between attorney and client that have been inadvertently included in the contract text (this happens in M&A contexts where emails or memos get embedded), and work product doctrine markers. Privileged content is flagged separately and access-controlled so that only the originating attorney or designated reviewers can see it. This is particularly important in due diligence contexts where a large data room may contain documents with embedded privileged communications that should not be disclosed to the other party.

**Review Memo Builder** assembles the findings from all components into a structured review memo that the attorney can read in 5–10 minutes rather than reviewing the full contract. The memo includes an executive summary with overall risk level and the top three issues, a clause-by-clause analysis table showing risk scores and playbook violations, the full redline as a separate document, a privilege flag summary, and recommended next steps.

---

## Data Flow

1. A document is uploaded via the web UI, via the CLM integration webhook, or via the direct API. The document is stored in S3 with a unique document ID. A review job is created in PostgreSQL with status "processing."
2. The Document Processor downloads the file from S3, runs OCR if needed, extracts clean text with structural metadata, and writes the parsed content back to S3 in a normalized JSON format. It also extracts document-level metadata: parties, effective date, contract type, and any defined terms.
3. The Clause Segmenter processes the parsed content and produces a list of clause segments, each with section reference, parent section, and raw text. These are stored in the review database as clause records with document ID.
4. The Clause Classifier runs over each clause segment, assigning a clause type and jurisdiction confidence score. Low-confidence clauses are immediately flagged for attorney review.
5. The Risk Scorer retrieves the organization's playbook for the detected clause types and governing jurisdiction, evaluates each clause against the applicable rules, and writes risk scores and violation details to the clause records.
6. The Template Comparator retrieves the standard template for each clause type, runs the semantic comparison, identifies deviations and missing provisions, and generates proposed alternative language for each deviation.
7. The Privilege Detector scans the full document for privilege indicators and tags any sensitive passages with a privilege flag, storing them in a privilege-access-controlled partition of the database.
8. The Review Memo Builder aggregates all clause findings into a structured review memo, generates the redline document (applying the proposed changes to the original), and packages both into the review package stored in S3.
9. The review package is marked as ready in PostgreSQL. If a CLM integration is configured, a webhook is called to notify the CLM system that the review is complete and the review package URL is available.
10. The attorney opens the review workspace in the UI, which loads the structured findings, the side-by-side clause comparison view, and the generated redline. They review each finding, accept or reject proposed changes, add comments, escalate specific clauses for team discussion, and mark the review complete.
11. Every attorney action — view, accept, reject, comment, escalate — is written to the audit log in PostgreSQL with user ID and timestamp. The final approved redline and review memo are stored as the permanent record of the review.

---

## Workflow Orchestration

The document analysis pipeline involves multiple sequential stages with significant parallelism opportunities: clause segmentation must complete before classification can begin, but once classification is complete, risk scoring, template comparison, and privilege detection can all run in parallel across clauses. This pipeline structure calls for explicit orchestration. Prefect or Celery with Redis as the broker work well here — Prefect's DAG-based orchestration allows defining the dependency between steps clearly, handles retries for LLM calls that fail transiently, and provides visibility into which step is processing a given document. For AWS-native deployments, Step Functions expresses the pipeline as a state machine without operational overhead.

The parallelism within the pipeline is where orchestration adds the most value. Once a document is segmented into N clauses, the classifier can process all N clauses simultaneously in a fan-out pattern, collapsing back to a single result set when all are complete. The same fan-out applies to risk scoring and template comparison. For a 50-page contract with 80 clauses, processing clauses in parallel cuts analysis time from 8–10 minutes (sequential) to under 90 seconds (parallel). The orchestrator manages the fan-out and fan-in, tracks which clauses have completed processing, and triggers the review memo builder only when all upstream steps are complete.

LLM calls are the primary source of orchestration complexity. Each clause evaluation is an LLM call, and a 200-clause document might generate 600+ LLM calls (classifier, risk scorer, template comparator for each clause). The orchestrator batches these calls intelligently — grouping multiple clause evaluations into single prompts where the task is consistent (classify 10 clauses of similar type in one call) while keeping task-specific evaluations separate. Retry logic with exponential backoff is applied at the individual LLM call level, not at the document level, so a single failed call doesn't restart the entire document analysis.

---

## Database Design

The system requires five storage layers, each chosen for how it handles the specific query patterns and schema requirements of legal document review.

**Relational Database — PostgreSQL** is the core structured store. It holds documents (document ID, upload timestamp, uploader user ID, contract type, parties, governing jurisdiction, status, playbook version used), clauses (clause ID, document ID, section reference, clause type, risk score, playbook violations, template comparator findings, privilege flag), review jobs (job ID, document ID, status, processing steps completed, created_at, completed_at), and the complete audit log. The audit log is the most critical table in the entire system from a legal and compliance standpoint: every access, every view, every attorney action is a row with a user ID, action type, timestamp, and the exact object being acted upon. PostgreSQL's ACID guarantees mean the audit log is tamper-evident — a committed row cannot disappear. Partitioning the audit log by month prevents it from becoming a performance bottleneck as it grows.

**Object Storage — S3 or GCS** holds all document artifacts: raw uploaded documents, parsed structured JSON representations, generated redline documents, review memo PDFs, and extracted clause segments as individual files. The legal sector's retention requirements often mandate keeping original documents for 7–10 years or longer — S3's lifecycle policies and Glacier archival tier make long-term cost-effective retention straightforward. Privilege-flagged document extracts are stored in a separate, access-controlled S3 bucket with its own IAM policy that restricts access to attorneys with the "privilege_access" permission, separate from the general "reviewer" permission.

**Vector Database — Qdrant or pgvector** stores embeddings of every clause segment alongside its clause type and risk metadata. This serves two purposes: first, it enables semantic search across the contract library so attorneys can ask "show me all indemnification clauses where we accepted uncapped liability" and get relevant results even if the exact wording varies; second, it powers the template comparison by enabling similarity search against the template clause library to find the most relevant standard template for comparison. pgvector on PostgreSQL is a reasonable choice here since the clause corpus starts modest (millions rather than billions of vectors) and consolidating with the relational store simplifies operations.

**NoSQL Document Store — MongoDB** stores the playbook definitions and template libraries. A playbook is a complex, hierarchical document: organized by contract type, then jurisdiction, then clause type, each with a set of rules that are themselves structured objects with conditions, preferred language alternatives, and risk scoring weights. This schema is variable — a new jurisdiction or clause type can be added without migrating a relational schema. Templates are similarly structured documents with variable fields depending on clause type. MongoDB's document model handles this heterogeneous, deeply nested structure more naturally than a relational schema would. Playbook versions are stored as separate documents so the system can show which version of the playbook was used for a given review (important for consistency in multi-year contract negotiations).

**Cache — Redis** serves two roles: the active review session state (which clauses an attorney has viewed, scrolled through, or acted on during the current session, enabling the "resume where you left off" experience) and an LLM response cache for clause analysis. The clause analysis cache is particularly effective for due diligence reviews over large data rooms where many documents use nearly identical boilerplate clauses — the cache key is a hash of the clause text and playbook version, and cache hits return the pre-computed risk score and template comparison instantly. TTL on the clause cache is tied to the playbook version: when the playbook is updated, all cache entries that used the old playbook version are invalidated, ensuring re-analysis reflects the current rules.

---

## Caching Strategy

The **clause analysis cache in Redis** is the most impactful caching layer in this system. Legal documents, especially in M&A due diligence, contain large amounts of boilerplate language that is identical or near-identical across many contracts. Force majeure clauses, standard governing law clauses, boilerplate representations — these appear in hundreds of contracts with minimal variation. When a clause's text (normalized, lowercased, and whitespace-collapsed) hashes to a key already in the cache, and the applicable playbook version matches, the cached risk score and template comparison result is returned without any LLM call. In a typical M&A data room with 500 contracts, cache hit rates for boilerplate clauses often reach 50–60%, cutting analysis time and LLM cost proportionally.

The **semantic similarity cache** is a layer above the exact hash cache. When an exact hash misses, the system embeds the clause text and checks whether any existing cache entry's embedding is within a similarity threshold (around 0.94 cosine similarity) and shares the same clause type and playbook version. If a near-identical clause was analyzed before, the cached result is returned with a flag indicating it was served from a semantic cache rather than a fresh analysis. Attorneys can see this flag and request a fresh analysis if the semantic similarity isn't close enough for their confidence level. This layer adds meaningful additional cache coverage for clauses that are the same in substance but differ in minor phrasing (different date formats, party name substitutions).

**Template and playbook cache in Redis** stores the resolved playbook rules and template text for each active jurisdiction and clause type combination. Fetching and parsing playbook documents from MongoDB on every clause evaluation would be slow — the playbook rarely changes, so caching the parsed representation in Redis with a 1-hour TTL keeps it fast. When a playbook is updated, the cache is explicitly invalidated for the affected clause types and jurisdictions so the new rules take effect immediately rather than waiting for TTL expiry.

---

## Session Management

Legal document review sessions have a unique security requirement that goes beyond typical web application sessions: a session must not leak any document content between different law firms or between a law firm and its client, even in a multi-tenant deployment. Session isolation is a hard security boundary.

When an attorney opens the review workspace for a document, the system creates a session in Redis keyed by a session UUID, storing the attorney's user ID, the document ID, the organization ID, and the timestamp of last activity. The JWT the attorney uses for authentication must carry both their user ID and their organization ID; the gateway validates that the document being accessed belongs to the same organization before the session is created. This prevents cross-tenant access even if an attorney somehow guesses a document ID from another organization.

Each review session tracks the attorney's progress: which clauses they have viewed, which findings they have acted on, which comments they have left. This progress state is stored in Redis during the active session (with a 4-hour inactivity TTL, longer than the typical 30-minute web session because legal review is a sustained work activity) and flushed to PostgreSQL asynchronously after each significant action. When the attorney resumes a review after the Redis TTL has expired, the progress state is loaded from PostgreSQL, and the session is reconstructed. From the attorney's perspective, the review workspace restores exactly where they left off — same scroll position, same filter state, same pending actions.

Privilege-flagged content requires elevated session permissions. When a session attempts to access privilege-flagged passages, the system checks the attorney's privilege_access permission in their JWT claims and, if present, logs a privilege access event to the audit log (separate from normal access logs, with additional metadata required for privilege protection records). If the permission is absent, the content is hidden and the attorney sees only the flag indicator with an escalation path to request access.

---

## Flow Diagrams

### Document Analysis Pipeline

```mermaid
flowchart TD
    A([Document uploaded]) --> B[API Server\nStore to S3\nCreate review job in PostgreSQL\nStatus = processing]
    B --> C[Enqueue analysis job\nSQS / Celery]
    B --> D([Return 202 Accepted\ndocument_id])

    C --> E[Document Processor\nPDF / Word parsing\nOCR if needed\nExtract structure + defined terms]
    E --> F{Document type?}
    F -->|Simple text PDF| G[PyMuPDF extraction]
    F -->|Scanned PDF| H[Azure Document Intelligence\nOCR + layout analysis]
    F -->|Word with track changes| I[python-docx\nExtract base + markup separately]

    G --> J[Clause Segmenter\nStructure-aware splitting\nSection reference tagging]
    H --> J
    I --> J

    J --> K[Fan out: N clause workers\nin parallel]
    K --> L[Clause Classifier\nGPT-4o / fine-tuned model\nClause type + jurisdiction\nconfidence score]
    L --> M{Confidence >= 0.8?}
    M -->|Low confidence| N[Flag clause for\nattorney review\nSkip downstream AI steps]
    M -->|High confidence| O[Risk Scorer\nLoad playbook rules\nfor clause type + jurisdiction]

    O --> P{Playbook rule\nviolations found?}
    P -->|No violations| Q[Risk = Low\nNo redline needed]
    P -->|Violations found| R[Score: Medium / High / Unacceptable\nGenerate violation explanation]

    R --> S[Template Comparator\nFetch standard template\nSemantic deviation detection]
    Q --> T[Fan-in: all clauses complete]
    S --> U[Generate proposed\nalternative language]
    U --> T
    N --> T

    T --> V[Privilege Detector\nScan full document\nFlag sensitive passages]
    V --> W[Review Memo Builder\nExec summary + clause table\nRedline document generation]
    W --> X[Store review package\nto S3\nUpdate PostgreSQL status = ready]
    X --> Y{CLM integration\nconfigured?}
    Y -->|Yes| Z[Webhook to CLM system\nwith review package URL]
    Y -->|No| AA([Attorney notified\nReview workspace available])
    Z --> AA
```

---

### Attorney Review Workflow

```mermaid
flowchart TD
    A([Attorney opens review workspace]) --> B[Load session from Redis\nor reconstruct from PostgreSQL]
    B --> C{Privilege-flagged\ncontent present?}
    C -->|Yes| D{Attorney has\nprivilege_access permission?}
    D -->|No| E[Show privilege flag only\nHide content\nOffer escalation path]
    D -->|Yes| F[Log privilege access\nto audit log\nShow flagged content]
    C -->|No| G[Load review package\nfrom S3]
    E --> G
    F --> G

    G --> H[Display: Executive summary\n+ Risk score + Clause navigator]
    H --> I[Attorney selects clause\nto review]
    I --> J[Show: Original clause + Risk score\nPlaybook violations + Proposed redline\nTemplate comparison]
    J --> K{Attorney action}

    K -->|Accept proposed change| L[Mark clause accepted\nAdd to approved redline\nLog to audit trail]
    K -->|Reject proposed change| M[Mark clause rejected\nRecord rejection reason\nLog to audit trail]
    K -->|Edit proposed language| N[Attorney edits\nproposed language\nin browser]
    N --> O[Mark clause edited\nStore edited language\nLog edit to audit trail]
    K -->|Escalate for team discussion| P[Create comment thread\nNotify assigned colleagues\nMark clause escalated]
    K -->|Request fresh analysis| Q[Re-queue clause\nfor new LLM analysis\nBypass cache]
    Q --> J

    L --> R{More clauses\nto review?}
    M --> R
    O --> R
    P --> R

    R -->|Yes| I
    R -->|No| S[Mark review complete\nGenerate final redline\nwith all approved changes]
    S --> T[Store final redline\nto S3\nUpdate CLM system]
    T --> U([Review complete\nAudit trail sealed])
```

---

## API Design

The system exposes four API layers: the external attorney-facing API, internal service APIs for the analysis pipeline, integration APIs for CLM systems, and a tool calling layer for agentic review capabilities.

### 1. External API (Attorney-Facing)

All external endpoints require a JWT in `Authorization: Bearer` and enforce organization-level data isolation. Rate limited per user and per organization at the gateway.

**Document Review**

```
POST /api/v1/documents
Body:    { filename, contract_type?, governing_jurisdiction?,
           playbook_id?, notify_on_complete: bool }
         -- Body is multipart/form-data with file + metadata
Returns: { document_id, status: "processing", estimated_completion_sec }

GET  /api/v1/documents/{id}                  — document status + metadata
GET  /api/v1/documents/{id}/review           — full review package (findings + risk scores)
GET  /api/v1/documents/{id}/redline          — generated redline document (DOCX or PDF)
GET  /api/v1/documents/{id}/memo             — review memo (PDF or structured JSON)
GET  /api/v1/documents/{id}/clauses          — paginated clause list with risk scores
GET  /api/v1/documents/{id}/clauses/{cid}    — single clause detail with full analysis
```

**Review Actions**

```
POST /api/v1/documents/{id}/clauses/{cid}/accept
Body:    { proposed_language?: "..." }       — empty = accept AI proposal as-is

POST /api/v1/documents/{id}/clauses/{cid}/reject
Body:    { reason, custom_language?: "..." }

POST /api/v1/documents/{id}/clauses/{cid}/comments
Body:    { text, mention_user_ids?: [...] }

POST /api/v1/documents/{id}/complete         — mark review complete, generate final redline
Returns: { final_redline_url, memo_url }
```

**Batch Review (Due Diligence)**

```
POST /api/v1/batches
Body:    { document_ids: [...], batch_name, output_format: "summary" | "full" }
Returns: { batch_id, status: "processing" }

GET  /api/v1/batches/{id}                    — batch status + per-document summary
GET  /api/v1/batches/{id}/report             — consolidated DD report across all documents
```

### 2. Internal Service APIs

These run inside the private network, authenticated via service-to-service tokens. Each service is independently deployable and scalable.

**Classifier API**

```
POST /internal/v1/classify
Body:    { clause_text, document_context: { contract_type, parties } }
Returns: {
  clause_type: "indemnification" | "limitation_of_liability" | "confidentiality" | ...,
  jurisdiction: "new_york" | "english" | "delaware" | ...,
  confidence: 0.0–1.0,
  needs_human_review: bool
}
```

**Risk Scorer API**

```
POST /internal/v1/risk/score
Body:    { clause_text, clause_type, jurisdiction, playbook_id }
Returns: {
  risk_level: "low" | "medium" | "high" | "unacceptable",
  risk_score: 0.0–1.0,
  violations: [{ rule_id, rule_description, severity, clause_excerpt }],
  summary: "..."
}
```

**Template Comparator API**

```
POST /internal/v1/templates/compare
Body:    { clause_text, clause_type, jurisdiction, playbook_id }
Returns: {
  deviations: [{ type: "missing" | "modified" | "added", description, standard_language }],
  proposed_redline: "...",          -- proposed alternative language
  deviation_severity: "minor" | "material" | "fundamental"
}
```

**Privilege Detector API**

```
POST /internal/v1/privilege/detect
Body:    { document_text, document_metadata }
Returns: {
  has_privileged_content: bool,
  flagged_spans: [{ start, end, privilege_type: "ac_privilege" | "work_product",
                    confidence, excerpt }]
}
```

### 3. CLM Integration API

```
POST /webhooks/clm/document-added           — CLM sends document on upload
Body:    { clm_document_id, file_url, contract_type, parties, metadata }
Returns: 200 OK (enqueues review job, maps to internal document_id)

POST /webhooks/clm/review-status-request    — CLM polls for review completion
GET  /api/v1/integrations/clm/documents/{clm_id}
Returns: { internal_document_id, status, review_package_url?, completed_at? }
```

### 4. MCP Server Routing

The clause analysis and redline generation tools are exposed as an MCP server for integration with LLM-capable clients used by attorneys (Claude for Enterprise, custom legal AI tools), allowing targeted clause analysis directly from within their existing workflow tools.

```
GET  /mcp/v1/tools                           — tool discovery
POST /mcp/v1/tools/call
  name: "analyze_clause"
  arguments: { clause_text, clause_type?, jurisdiction?, playbook_id? }
  Returns: { content: [{ type: "text", text: "risk analysis and proposed redline..." }] }

  name: "compare_to_template"
  arguments: { clause_text, clause_type, jurisdiction }
  Returns: { content: [{ type: "text", text: "deviations and proposed language..." }] }

  name: "search_contract_library"
  arguments: { query, contract_type?, date_range? }
  Returns: { content: [{ type: "text", text: "relevant clauses from past contracts..." }] }
```

---

## API Gateway & Load Balancing

Legal document content is among the most sensitive data a company handles, which makes the API gateway's security enforcement role as important as its traffic management role. Every request passes through the gateway before reaching any application service.

The gateway validates JWTs on every inbound request and enforces a two-part authorization check: the standard `user_id` and `org_id` validation, plus a check that the `org_id` in the JWT matches the organization that owns the requested document. This document-level authorization check at the gateway means even a valid JWT from attorney at Firm A cannot access a document belonging to Firm B — the gateway rejects the request before it touches the application layer. All internal service APIs (`/internal/v1/*`) are blocked from any public route — they communicate over a private VPC, authenticated via mTLS between services.

**Throttling** for legal document review is shaped differently than a typical API. Review submissions are throttled by document count per organization per day (preventing one firm from overloading the system during an M&A sprint) rather than by request rate, since a single large document might take minutes to process. Status polling and review UI calls (which are frequent and cheap) are throttled separately at 200 requests per minute per user using a token bucket in Redis. Batch due diligence submissions are queued and rate-limited to prevent them from starving interactive single-document reviews — the queue has two priority lanes and interactive single-document reviews get priority over batch jobs.

**Circuit breakers** wrap the LLM providers (the most common failure point), the OCR services, and the CLM integration webhooks. For the LLM circuit breaker, the fallback is particularly important: if the primary LLM provider is unavailable, the system queues the analysis job and retries when the provider recovers, rather than returning an error. Legal reviews have longer acceptable latency (minutes, not seconds) compared to interactive applications, so waiting for provider recovery is preferable to returning partial results. The CLM webhook circuit breaker falls back gracefully — if the CLM system is unavailable when a review completes, the webhook is queued for retry rather than dropped. CLM integration is important but not on the critical path for the attorney's review workflow.

**SSL/TLS** terminates at the gateway with TLS 1.3 enforced and TLS 1.0/1.1 disabled. Internal service-to-service communication uses mTLS enforced by Istio, with short-lived certificates (48-hour TTL) from an internal CA (HashiCorp Vault PKI). This is not just a best practice in the legal context — many law firm clients have contractual or regulatory requirements that mandate encryption in transit everywhere, including internal service communication. Certificate expiry monitoring alerts at 30, 14, and 7 days; HSTS is set with a one-year max-age and includeSubDomains.

---

## Key Design Decisions & Trade-offs

**Structured clause segmentation over raw document chunking.** It would be simpler to chunk documents at fixed token intervals and run each chunk through the LLM. In the legal context this is inadequate — a clause that spans a chunk boundary produces an incomplete analysis, and the LLM can't properly evaluate risk without seeing the full clause text. By segmenting at legal structure boundaries (sections, subsections, defined term references), we give the LLM complete, coherent units of analysis. The cost is a more complex segmentation step that requires understanding legal document structure, but the quality improvement in risk scoring and template comparison is substantial and necessary.

**Conservative flagging over autonomous decision-making.** The system could be designed to make definitive recommendations: "Accept this clause" or "Reject this clause." Doing so in a legal context would be inappropriate — the system is not an attorney, cannot be held legally responsible for its recommendations, and lacks the full context of the business deal that an attorney has. The right design surface risk, deviations, and proposed language for attorney review rather than making decisions. This conservative stance also means the system is more useful in practice: attorneys are more likely to trust and rely on a system that surfaces information rather than one that makes autonomous recommendations they need to second-guess.

**Playbook versioning as a first-class concept.** Legal playbooks change over time — standards evolve, negotiating positions shift, regulations change. If a dispute arises about a contract negotiated two years ago, the legal team needs to know which version of the playbook was applied during that review. Storing the playbook version ID with every review and every clause analysis makes this audit trail unambiguous. The alternative — just using the current playbook for all analysis — would make historical reviews inconsistent and unreliable for evidentiary purposes.

**Privilege detection as a separate, access-controlled component.** Attorney-client privilege and work product doctrine are legal protections that must not be inadvertently waived. Running privilege detection as a separate analysis step with its own access-controlled storage tier means that privileged content identified in a document is never displayed to unauthorized users, even if they have access to the rest of the document. Making this a separate component (rather than mixing privilege flags into the general clause analysis output) also makes it easier to audit access to privileged content separately from general document access.

**On-premise deployment for the most sensitive matters.** For regulatory filings, M&A transactions, and litigation-related document review, law firms often cannot route client documents to cloud LLM APIs due to confidentiality obligations and bar association rules. The system is designed with pluggable LLM backends — cloud APIs for matters where that's acceptable, self-hosted models (Llama 3 70B, Mixtral) via vLLM for air-gapped deployment. The trade-off in quality (self-hosted models are weaker at legal reasoning than frontier models) is mitigated by using them as the first-pass analysis layer and routing low-confidence cases to attorney review, which is the right approach anyway.

**Semantic search over the contract library as a long-term value driver.** Every reviewed contract adds to the organization's institutional knowledge: "How did we handle uncapped indemnification in the three SaaS agreements we signed last quarter? What was the outcome?" This institutional knowledge is valuable for future negotiations, and it compounds over time. By vectorizing every clause and storing it alongside its review outcome, the system becomes a queryable repository of negotiation history. This takes longer to deliver value than the core review workflow, but it's the feature that makes the system an ongoing strategic asset rather than a one-time productivity tool.

---

## Failure Modes & Mitigations

**Incorrect clause classification leading to wrong playbook rules.** If the classifier misidentifies a limitation of liability clause as a payment clause, it applies the wrong playbook rules and produces a misleading risk score. Mitigations: confidence threshold gates (clauses below 0.8 confidence are flagged for attorney review rather than automatically analyzed), maintaining a human feedback loop where attorneys can correct misclassifications (which feeds back into improving the classifier), and including the clause type in the review memo so attorneys can spot misclassifications quickly.

**Redline generation that misses a material deviation.** The template comparator might identify syntactic differences but miss a semantic deviation — two clauses that look similar but mean different things due to how defined terms are used. Mitigation: the template comparator explicitly checks for defined terms and their definitions, evaluates the clause in the context of how the key terms are defined in that specific contract, and errs toward flagging potential deviations (false positives) rather than missing material ones (false negatives).

**LLM hallucination in risk explanation text.** The LLM might generate a risk explanation that references a playbook rule that doesn't actually apply, or mischaracterizes the clause's meaning. Mitigation: all risk explanations include the specific clause text they are based on and the specific playbook rule they reference, both displayed in the UI so the attorney can verify the reasoning directly. The system treats LLM output as a draft for attorney review, not as a final determination.

**Privilege content inadvertently included in outputs.** If the privilege detector fails to flag a privileged passage, it could appear in the review memo or redline sent to the other party. Mitigation: the privilege detector runs as a pre-processing step before any other analysis, and its output gates what can appear in any downstream artifact. A missed detection is a serious failure, so the detector is calibrated conservatively — it flags anything that could plausibly be privileged for attorney review, erring toward over-flagging.

**CLM integration outage blocking review completion.** If the CLM system is unavailable when the review completes, the attorney needs the review package regardless. Mitigation: the CLM notification is asynchronous and queued for retry — the review package is immediately available via the direct API and UI regardless of CLM status. The CLM sync is an enhancement to the workflow, not a prerequisite for accessing results.

---

## Scaling Considerations

The clause analysis fan-out is the primary scaling mechanism. Each clause is an independent LLM call, so a document with 100 clauses and a worker pool of 100 can be analyzed in the time it takes to process a single clause. In practice, LLM provider rate limits constrain this — the optimal fan-out width is the provider's requests-per-minute limit divided by the expected clause analysis time. At scale, routing overflow to a secondary provider doubles the effective throughput. For organizations processing hundreds of documents per day, running a dedicated document processing cluster with its own rate limit allocation (separate from the interactive user-facing API) prevents batch document processing from affecting interactive response times.

Vector search over the contract library scales predictably with the size of the clause corpus. At millions of clauses, the vector index needs to stay in memory for fast ANN search — when a single instance can no longer hold it, horizontal sharding across multiple Qdrant instances with query fan-out handles the growth. Indexing new clauses from reviewed documents is a background write that happens after the review is complete, so it doesn't affect the latency of the active review workflow.

PostgreSQL's audit log table is the highest-growth table in the system and needs explicit scaling attention. Partitioning by month and archiving partitions older than one year to a data warehouse (BigQuery, Redshift) keeps the active table small and fast while preserving the full audit history for compliance. At high document volume, the document metadata table and clause table also benefit from partitioning by created_at date.

---

## Tech Stack

**Languages:** Python for the backend — the document parsing ecosystem (Unstructured.io, python-docx, PyMuPDF), LLM client SDKs, and the analysis pipeline all have strong Python support. FastAPI handles the async API layer. TypeScript/Next.js for the review workspace UI.

**UI:** Next.js (React) for the attorney-facing review workspace. The side-by-side clause comparison view, inline redline markup, and comment threads need a rich frontend framework. The redline display can use a library like diff2html or a Monaco Editor instance with tracked-changes rendering.

**Document parsing:** Unstructured.io for standard PDF and Word formats. Azure Document Intelligence or AWS Textract for complex layouts, tables, and scanned documents. python-docx for extracting and preserving Word track-changes markup.

**AI frameworks:** Direct OpenAI SDK and Anthropic SDK calls for the analysis services — the prompts are carefully engineered for legal context and the LangChain abstractions don't add enough value here to justify the debugging overhead. For semantic similarity search in the contract library, LlamaIndex's retrieval primitives are useful.

**LLM models:** GPT-4o or Claude 3.5/3.7 Sonnet for clause analysis — both have strong performance on legal text understanding. For on-premise deployment, Llama 3 70B or Mixtral 8x7B via vLLM. A fine-tuned smaller model for clause classification where classification latency matters more than general reasoning quality.

**Vector database:** pgvector on PostgreSQL for the clause library (keeping the stack simple for clause volumes in the millions). Qdrant for larger deployments or organizations with tens of millions of historical clauses.

**Storage:** S3 for all document artifacts with separate access-controlled buckets for privilege-flagged content. PostgreSQL (RDS) for structured review state and audit logs. MongoDB Atlas for playbooks, templates, and jurisdiction-specific rule sets. Redis (ElastiCache) for session state and clause analysis cache.

---

## Cost Considerations

LLM inference is the dominant cost, and it scales with the number of clauses rather than the number of documents. A 50-page contract might have 80–120 clauses; analyzing each with the classifier, risk scorer, and template comparator generates roughly 250–350 LLM calls per document. At GPT-4o pricing, a single document review costs $2–$5 in LLM inference. The clause analysis cache is the most effective cost reduction: boilerplate clauses (force majeure, standard governing law, boilerplate representations) appear in hundreds of contracts and can achieve 50–60% cache hit rates, cutting per-document cost substantially.

OCR and document parsing costs are significant for large document volumes. Azure Document Intelligence charges per page; for a 200,000-page due diligence data room, this can reach $20,000–$40,000. Identifying which documents truly need OCR (scanned PDFs) versus which can be text-extracted directly reduces this cost. Pre-processing to detect whether a PDF has embedded text before routing to OCR saves cost without affecting quality.

Vector embedding costs are modest but non-trivial at scale. Embedding every clause in a large contract library (millions of clauses) at text-embedding-3-small pricing ($0.02/million tokens) costs a few hundred dollars for the initial indexing and incremental amounts for new documents. The value of semantic search over the contract library typically justifies this easily.

---

## Monitoring & Observability

Clause analysis accuracy is the most important metric to track continuously. A sample of completed reviews should be evaluated weekly by attorneys to check whether risk scores match their assessment. Tracking the rate at which attorneys override AI recommendations (accept a clause scored High risk, reject a clause scored Low risk) is a proxy for accuracy — a high override rate signals the risk scoring is miscalibrated for the organization's actual risk tolerance. This feedback loop should feed directly into playbook tuning.

Pipeline latency should be tracked end-to-end (document upload to review package ready) and per stage (parse, segment, classify, risk score, template compare, privilege detect). Target latency for a 50-page contract is under 2 minutes from upload to review-ready. Degradation in any stage — typically the LLM calls — shows up as stage-level latency increases before end-to-end latency is affected, allowing proactive response.

Privilege detection recall is a particularly sensitive metric. A false negative (missed privileged content) has serious legal consequences. Track the rate at which attorneys manually flag privilege on content the system missed, and treat each miss as a high-priority incident to diagnose and address. Over time, missed detections inform improvements to the privilege detector prompt and classification logic.

Audit log completeness should be verified automatically. Every document access, every attorney action, every AI analysis step should produce an audit log entry. A monitoring job that checks for documents in completed state without corresponding audit log entries for their analysis steps catches logging failures before they become compliance issues.
