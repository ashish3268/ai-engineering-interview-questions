# Design an AI-Powered Document Processing Pipeline for Financial Institutions

## Overview

An AI-powered document processing pipeline for financial institutions ingests high-stakes financial documents — SEC filings (10-K, 10-Q, 8-K), annual reports, financial statements, loan agreements, and regulatory submissions — and extracts structured data that flows into downstream data warehouses, risk systems, and compliance databases. The pipeline runs each document through a parsing stage (handling PDFs with complex layouts, tables, and multi-column sections), an extraction stage (LLM-based extraction of financial figures, ratios, risk factors, and material disclosures), a validation stage (cross-checks extracted figures against internal consistency rules and prior-period data), and a human review queue for extractions below a confidence threshold or flagged as anomalous. Every step produces an immutable audit trail — what was extracted, by which model version, at what timestamp, reviewed by whom — because SOX compliance requires traceability for every figure that reaches a financial report. Version control on extracted data ensures that when the extraction model improves and re-processes a filing, both the old and new extraction versions are preserved with their provenance.

---

## Requirements

### Functional

The system ingests financial documents from multiple sources: SEC EDGAR (via the EDGAR full-text search API and SGML/XBRL feeds), financial data vendors, and direct upload from analysts. It processes PDFs with complex financial layouts — dense tables, footnotes, cross-references across sections, and multi-column formats — and extracts structured financial data: income statement line items (revenue, EBITDA, net income), balance sheet figures, cash flow statements, key financial ratios, risk factor disclosures, and forward-looking guidance language. Table extraction is a first-class concern — financial statements live in tables, and extracting a number without its context (is this quarterly or annual? is it in millions or billions?) is worse than not extracting at all. Low-confidence extractions are routed to human reviewers with the evidence highlighted. Approved extractions flow to a data warehouse (Snowflake or BigQuery) as structured records. Extraction history is versioned so that model updates that re-process a document produce a new version without overwriting the old one.

### Non-Functional

Accuracy requirements are stringent. Financial figures that reach downstream systems drive investment decisions, regulatory filings, and risk calculations — a wrong revenue number in the data warehouse has material consequences. The system should target extraction accuracy above 98% for numeric financial figures after human review, with the AI achieving 90-95% accuracy on initial extraction (the gap is covered by human review of low-confidence items). Processing latency should be fast enough that analysts can upload a filing and receive structured data within 15 minutes. The system must maintain full compliance with SOX Section 302 and 906 (audit trail requirements), GDPR (for documents containing personal data of EU individuals), and any applicable data residency requirements. The audit trail must be tamper-evident — records of what was extracted, reviewed, and approved cannot be modified after the fact.

---

## High-Level Architecture

The system has three major pipelines operating in coordination: a **document ingestion and parsing pipeline**, an **extraction and validation pipeline** with human review, and a **warehouse export pipeline** that delivers approved data to downstream systems.

```
                        INGESTION & PARSING PIPELINE

  Sources: SEC EDGAR / Vendors / Direct Upload
            │
            ▼
     Document Intake API
   (validate, classify, version, store in S3)
            │
            ▼
     Document Parser
  (layout-aware PDF parsing,
   table detection and extraction)
            │
            ▼
     Structured Document Store
  (parsed sections + tables + metadata)


                        EXTRACTION & VALIDATION PIPELINE

  Parsed Document
            │
            ▼
     LLM Extraction Service
  (financial figures, risk factors,
   disclosures - with confidence scores)
            │
            ▼
     Validation Engine
  (internal consistency checks,
   cross-period validation,
   regulatory format validation)
            │
        ┌───┴──────────────────┐
        ▼                      ▼
  High-confidence          Low-confidence /
  extractions              flagged anomalies
        │                      │
        ▼                      ▼
  Auto-approve queue      Human Review Queue
        │                  (analyst dashboard)
        └───────┬───────────┘
                ▼
     Approved Extraction Record
     (versioned, with audit trail)


                        WAREHOUSE EXPORT PIPELINE

  Approved Extraction Record
            │
            ▼
     Export Service
  (transform to warehouse schema)
            │
            ▼
     Snowflake / BigQuery Data Warehouse
```

---

## Key Components

**Document Intake API** is the entry point for all document submissions. It accepts raw files (PDF, XBRL, SGML, HTML), extracts basic metadata from the filename and submission context (SEC filer CIK, form type, period of report, fiscal year end), assigns a document UUID, stores the original file immutably in S3 with versioned bucket configuration (versions are never overwritten or deleted), and enqueues a parsing job. The immutability of the original file is not optional — the system must be able to re-derive all subsequent extractions from the source document if a processing bug is discovered years later.

**Document Parser** handles the messy reality of financial PDFs. SEC filings in particular have complex layouts: tables that span multiple pages, footnote references that link numbers to qualifications buried in other sections, XBRL inline tags that provide structured data alongside human-readable text, and multi-column financial statement formats. The parser uses a combination of tools: pdfminer.six or PyMuPDF for text extraction with layout preservation, AWS Textract or Azure Document Intelligence for complex table extraction (specifically for cases where column headers and row labels require visual understanding), and a custom section classifier that identifies which part of the document each extracted block belongs to (MD&A, Risk Factors, Financial Statements, Notes to Financial Statements). Every parsed element is tagged with its source page number, bounding box coordinates in the original PDF, and section classification — this metadata is essential for human reviewers who need to verify extractions against the source document.

**LLM Extraction Service** receives the parsed and structured document and runs extraction prompts against each section using an LLM with structured output mode. The extraction is document-type-aware: a 10-K extraction prompt includes instructions to find all income statement line items, balance sheet figures, and EBITDA reconciliation tables; a 10-Q extraction prompt focuses on quarterly figures and changes from prior quarters. The service returns structured JSON with each extracted field, its value, the unit (millions USD, billions EUR), the period it applies to (Q3 2024, FY 2023), a confidence score, and the source passage that supports the extraction. Confidence scoring is based on whether the extraction required interpretation (low confidence) or was an explicit labeled figure in the document (high confidence). Multi-period documents require care — a 10-K typically presents three years of income statement data side by side, and the extraction must correctly associate each figure with the right period.

**Validation Engine** applies deterministic checks to the extracted data before it reaches human review or auto-approval. These checks include internal consistency (does revenue minus COGS approximately equal gross profit? does the sum of operating expenses approximately match total operating expenses?), cross-period consistency (has revenue declined by more than 50% year-over-year? If so, flag for review even if the extraction was high-confidence), format validation (are all currency figures in the expected unit? are period labels in the expected format?), and cross-reference validation (if an 8-K references figures from a prior 10-K, do the referenced figures match what the system extracted from that 10-K?). Validation failures create structured flags that accompany the extraction record into the human review queue, with the specific check that failed and the supporting evidence.

**Human Review Interface** presents analysts with the extraction results alongside the source document, with the extracted values highlighted in the PDF via bounding box coordinates. For each flagged item, the analyst sees the extracted value, the confidence score, the validation flags, and a diff view if this is a re-extraction after a model update (showing what changed between versions). Analysts can approve the extraction as-is, correct a specific field, reject the entire extraction and trigger re-extraction, or escalate to a senior reviewer. Every analyst action is recorded in the audit log with a timestamp and user ID.

---

## Data Flow

1. A document arrives via EDGAR feed, vendor API, or analyst upload. The intake API validates the file format, checks for duplicate processing (has this document UUID been processed before?), stores the file in S3, and enqueues a parsing job with a message to SQS.
2. The parser worker dequeues the job, downloads the file from S3, runs layout-aware extraction to produce a structured representation (sections, tables, paragraphs) with page coordinates, and stores the parsed output in MongoDB.
3. The extraction service picks up the parsing-complete event, fetches the parsed document, runs type-specific extraction prompts against each relevant section, and produces an extraction record with confidence scores for each field.
4. The validation engine runs deterministic checks against the extraction record and appends validation results (passed/failed checks, specific anomalies found).
5. The routing service evaluates the extraction: if all fields are above the confidence threshold and all validation checks pass, it routes to the auto-approve queue; otherwise, it routes to the human review queue with the flags attached.
6. Human reviewers work through the review queue. Each approved or corrected extraction creates a new versioned extraction record in PostgreSQL, linked to the document version, the model version that produced it, the reviewer who approved it, and the timestamp.
7. Approved extraction records are picked up by the export service, which transforms them into the warehouse schema and loads them into Snowflake or BigQuery via the respective loading APIs.
8. The data warehouse table holds the structured financial data with a `source_extraction_id` foreign key linking each row back to the extraction record in PostgreSQL, ensuring full lineage from warehouse row to source document.

---

## Workflow Orchestration

The document processing pipeline is a multi-step, stateful workflow where each stage can fail and must be retried independently. A document that fails at the table extraction step should not require re-running the text extraction step when retried. Prefect or Airflow handle the orchestration cleanly: each document submission is a workflow run with individual tasks for parse, extract, validate, route-to-review, approve, and export. Task-level retries with exponential backoff handle transient failures (LLM API timeout, Textract throttling). Task-level state is persisted so the workflow resumes from the failed task, not from the beginning.

Temporal is a strong alternative for this use case because of its durable execution guarantees — a document workflow that takes 20 minutes end-to-end (including human review time, which could be hours for complex documents) must survive worker crashes and system restarts without losing progress. Temporal's workflow history is persisted in a replicated database, so the workflow state is recoverable even if the worker that was running it is terminated.

The human review step is an explicit workflow pause — the workflow reaches the "awaiting human review" state and stays there until the review is completed. The Temporal `signal` pattern handles this: the workflow waits on a named signal (`review_completed`), and the review UI sends this signal (via the Temporal API) when an analyst approves or corrects the extraction. This keeps the review step as part of the workflow graph rather than as an external side channel, which means the audit trail is captured at the orchestration layer.

---

## Database Design

Financial document processing requires a database architecture that prioritizes auditability, immutability, and version control above query performance — the requirements are fundamentally different from a consumer application.

**S3 (Object Store with Versioning)** is the immutable archive for all source documents and all intermediate processing artifacts. Every file written to S3 — source PDFs, parsed JSON, extraction JSON — is stored in a versioned bucket with object lock enabled on source documents (WORM: Write Once Read Many). Object lock means source documents cannot be deleted or overwritten for the configured retention period (typically 7 years for SEC filings under SOX record retention requirements). Intermediate artifacts (parsed document JSON, extraction outputs before human review) are stored in a separate bucket without object lock but with versioning enabled, so the full processing history can be reconstructed for any document.

**PostgreSQL** is the authoritative store for extraction records, audit logs, and the human review trail. The extraction record table is append-only by design — updates are not permitted, only new versions are inserted. Each extraction record has a version number, a document ID, the model version that produced the extraction, the extraction timestamp, the reviewer ID (null for auto-approved extractions), the review timestamp, and the approval status. This append-only design implements immutable audit trail as a database constraint rather than an application-level policy. PostgreSQL's JSONB column holds the full extraction payload (the map of field names to extracted values, confidence scores, and source passages) while the relational columns hold the indexable metadata. Foreign key constraints link each extraction record to the document registry and the model version registry. Row-level security policies ensure that extraction records for documents in a given regulatory scope are only readable by users with the appropriate clearance.

**MongoDB** stores the parsed document intermediary representation — the structured JSON output of the parsing stage, including sections, tables, paragraphs, and their bounding box coordinates in the source PDF. This data has variable structure (a 10-K has different sections than a loan agreement), is large (a complex 10-K parsing output can be several MB of JSON), and is accessed by document ID rather than by relational joins. The query pattern is always "give me the parsed representation for document X so the extraction service can process it" — a direct document fetch with no joins needed. MongoDB's document model handles the variable-structure parsing output naturally.

**Snowflake / BigQuery (Data Warehouse)** is the downstream destination for approved extractions. The warehouse schema is designed for analytical queries — financial analysts querying revenue trends across 500 companies need fast aggregations, not single-record lookups. The fact tables hold individual financial figures (one row per extracted field per document per period), with dimension tables for companies, filing types, periods, and data sources. Each fact row carries the `source_extraction_id` from PostgreSQL, creating full lineage. Snowflake's COPY INTO command handles bulk loads from S3 in the export pipeline; BigQuery's Storage Write API is the equivalent for GCP.

**Redis** serves the hot path for the review dashboard and the workflow state cache. The review queue is materialized in Redis as a sorted set ordered by document submission priority (10-Ks from large-cap issuers score higher than small-cap 10-Qs for time-sensitive workflows). Active workflow states (documents currently being processed, their current pipeline stage, estimated completion time) are cached in Redis with a 30-minute TTL, refreshed by the orchestration system as stages complete. This means the dashboard can show "processing: 47 documents" without hitting PostgreSQL on every page load.

---

## Caching Strategy

The extraction prompt cache is the highest-value cache layer. Financial documents from the same company and filing type have very similar structures from year to year. The section-level prompts (extract income statement from this section) are expensive LLM calls — 5,000-15,000 input tokens per section. If the same section structure was processed successfully for the prior year's filing, the extraction logic can be templated: use the same field mapping from the prior year as the extraction schema, which dramatically reduces the number of fields the LLM needs to discover from scratch. Section-structure similarity is detected via embedding comparison — if the semantic similarity between this year's income statement section and last year's is above 0.95, the prior year's extraction schema is used as a strong prior. This reduces extraction cost and improves accuracy for repeat filers.

The validation rule cache reduces repeated computation in the validation engine. Validation rules are loaded from PostgreSQL at startup and cached in memory with a 15-minute refresh interval. Given that validation rules change rarely (only when regulatory requirements change or when analysts add new rules based on discovered edge cases), this cache has a near-100% hit rate and nearly eliminates validation rule DB queries.

The human review assignment cache in Redis tracks which analyst is currently working on which document. When an analyst opens a document for review, a lock is set in Redis with the analyst's user ID and a 30-minute TTL. If the TTL expires without the review being completed (the analyst stepped away), the lock is released and the document becomes available for reassignment. This prevents two analysts from reviewing the same document simultaneously and producing conflicting approvals.

---

## Session Management

Analysts interacting with the review dashboard are authenticated via SSO (corporate identity provider), which issues JWTs that the API gateway validates on every request. Session state (current review queue filters, documents currently in review, annotation state for partially completed reviews) is stored in Redis with a 4-hour sliding TTL. Because review work can be interrupted and resumed, the Redis session must survive browser refreshes — the session ID is stored in a signed HTTP-only cookie rather than in sessionStorage so it persists across tab closures.

A critical session management concern is the review lock: when an analyst starts reviewing a document, no other analyst should be able to start reviewing the same document simultaneously. The lock is a Redis key with a 30-minute TTL and the analyst's user ID as the value. The review lock is refreshed every 5 minutes while the analyst is actively interacting with the document (JavaScript pings a keepalive endpoint). When the analyst completes the review, the lock is explicitly released. When the TTL expires naturally (analyst closed the browser without completing), the document returns to the review queue automatically. This prevents both double-review waste and documents getting stuck in "in review" state indefinitely.

Service-to-service authentication within the pipeline uses short-lived tokens issued by the internal auth service (valid for 15 minutes, refreshed automatically by each service). The export service that writes to Snowflake uses a Snowflake service account with the minimum necessary permissions — INSERT on the fact tables and dimensions, nothing more. This principle of least privilege is enforced at the database layer, not just the application layer, which matters for SOX compliance.

---

## Flow Diagrams

### Document Ingestion and Extraction Pipeline

```mermaid
flowchart TD
    A([Document submitted\nEDGAR / vendor / upload]) --> B[Intake API\nValidate format\nExtract metadata\nCheck for duplicate]
    B --> C{Duplicate document?}
    C -->|Already processed| D[Return existing extraction ID\nLink to prior version]
    C -->|New document| E[Store in S3\nversioned + immutable\nAssign document UUID]

    E --> F[Enqueue parsing job\nSQS with document ID]
    F --> G[Parser Worker\nDequeue job\nDownload from S3]

    G --> H{Document type?}
    H -->|Simple PDF text| I[PyMuPDF / pdfminer\nText + layout extraction]
    H -->|Complex tables + forms| J[AWS Textract\nor Azure Doc Intelligence\nTable + form extraction]
    H -->|XBRL / inline XBRL| K[XBRL parser\nExtract structured tags\ndirectly]

    I --> L[Section classifier\nMD&A / Risk Factors /\nFinancial Statements / Notes]
    J --> L
    K --> L

    L --> M[Store parsed document\nin MongoDB\nwith page coordinates]
    M --> N[LLM Extraction Service\nType-specific prompts\nper section]

    N --> O{Prior year extraction\navailable for same filer?}
    O -->|Yes - high similarity| P[Use prior schema\nas extraction template\nReduced LLM cost]
    O -->|No or low similarity| Q[Full discovery extraction\nfind all fields from scratch]

    P --> R[Extract fields with\nconfidence scores + source passages]
    Q --> R

    R --> S[Validation Engine\nInternal consistency checks\nCross-period checks\nFormat validation]
    S --> T{Validation result?}

    T -->|All checks pass\nconfidence all > 0.90| U[Auto-approve queue]
    T -->|Any check fails OR\nany field < 0.90| V[Human review queue\nwith flags attached]

    U --> W[Create approved extraction record\nv1 in PostgreSQL\nAudit: auto-approved\nby model version X]
    V --> X[Analyst review\nvia dashboard]
    X --> Y{Analyst decision}
    Y -->|Approve as-is| W
    Y -->|Correct fields| Z[Create corrected extraction\nv1 in PostgreSQL\nAudit: corrected by analyst ID]
    Y -->|Reject - re-extract| AA[Trigger re-extraction\nwith different prompt strategy]
    AA --> N

    W --> AB[Export to data warehouse\nSnowflake / BigQuery]
    Z --> AB
    AB --> AC([Data available in warehouse\nwith lineage to source document])
```

---

### Version Control and Re-Processing

```mermaid
flowchart TD
    A([Model update deployed\nor analyst requests re-extraction]) --> B[Re-extraction Request\nSpecify: document_id\nmodel_version_override?]
    B --> C[Check extraction history\nin PostgreSQL\nWhat versions exist?]

    C --> D[Fetch parsed document\nfrom MongoDB\nOriginal parsing output]
    D --> E{Re-parse needed?\nParser also updated?}
    E -->|Yes| F[Re-run parser\non original S3 file\nNew parsing version]
    E -->|No| G[Use existing parsed document]

    F --> H[Store new parsed version\nin MongoDB\nParsing v2]
    G --> H

    H --> I[Run LLM extraction\nwith updated model/prompts]
    I --> J[Run validation engine]
    J --> K{Diff against prior\napproved extraction}

    K --> L{Significant differences\nfound?}
    L -->|No significant change| M[Auto-approve new version\nLink to prior version\nas superceded]
    L -->|Material differences| N[Route to human review\nShow diff view:\nv1 vs v2 values]

    N --> O{Analyst reviews diff}
    O -->|Approve v2| P[Create extraction v2\nMark v1 as superceded\nAudit: superceded at timestamp]
    O -->|Reject v2 - keep v1| Q[Create rejection record\nv2 rejected by analyst ID\nv1 remains current]

    M --> R[Export updated values\nto data warehouse\nUpdate with new extraction ID]
    P --> R
    R --> S([Warehouse reflects\nlatest approved extraction\nFull history preserved])
```

---

## API Design

The system has three API layers: the intake API for document submission, the review dashboard API for analyst workflows, and internal service APIs within the processing pipeline.

### 1. Document Intake API

Source systems (EDGAR feed consumers, vendor integrations, analyst tools) use this API. Authenticated via API key for machine integrations, JWT for direct analyst uploads.

```
POST /api/v1/documents/submit
Body: {
  file: (multipart/form-data) OR source_url: "...",
  document_type: "10-K" | "10-Q" | "8-K" | "annual_report" | ...,
  filer_id: "...",        -- CIK for SEC filings, internal ID for others
  period_of_report: "2024-12-31",
  fiscal_year_end: "12-31",
  source: "edgar" | "vendor" | "upload",
  priority: "high" | "normal" | "low"
}
Returns: { document_id, status: "queued", estimated_completion_minutes: 15 }

GET  /api/v1/documents/{id}/status            -- processing status + current pipeline stage
GET  /api/v1/documents/{id}/extraction        -- latest approved extraction record
GET  /api/v1/documents/{id}/extraction/history -- all extraction versions with provenance
GET  /api/v1/documents/{id}/source            -- signed S3 URL for original source file
```

### 2. Review Dashboard API

Used by the analyst UI. All endpoints require a JWT with an `analyst` or `senior_analyst` role.

```
GET  /api/v1/review/queue                     -- pending review items, sorted by priority
GET  /api/v1/review/{document_id}             -- extraction + source doc URL + flags
POST /api/v1/review/{document_id}/lock        -- claim document for review (returns 409 if locked)
PUT  /api/v1/review/{document_id}             -- submit review decision
Body: {
  action: "approve" | "correct" | "reject" | "escalate",
  corrections?: { field_name: { value, unit, period, source_passage } },
  notes?: "...",
  escalation_reason?: "..."
}

GET  /api/v1/review/{document_id}/diff        -- diff between current and prior version
POST /api/v1/review/{document_id}/keepalive  -- refresh review lock TTL
```

**Audit Log API**

```
GET  /api/v1/audit/documents/{id}             -- full audit trail for a document
GET  /api/v1/audit/extractions/{extraction_id} -- provenance for a specific extraction version
GET  /api/v1/audit/exports/{export_id}        -- what data warehouse rows were updated by this export
```

The audit log API is read-only and returns immutable records. These endpoints are callable by compliance and internal audit teams with appropriate roles, separate from the analyst role.

### 3. Internal Service APIs

**Extraction Service**

```
POST /internal/v1/extract
Body: {
  document_id, parsed_document_id,
  document_type, filer_id, period_of_report,
  extraction_schema?: {...}    -- if using prior-year template
}
Returns: {
  extraction_id,
  fields: [{ field_name, value, unit, period, confidence, source_passage, page_number }],
  model_version, extracted_at
}
```

**Validation Service**

```
POST /internal/v1/validate
Body:    { extraction_id, extraction_fields, prior_period_extraction_id? }
Returns: {
  overall_status: "pass" | "review_required",
  checks: [{ check_name, status: "pass" | "fail", severity, detail }],
  flags: [{ field, flag_type, message }]
}
```

**Export Service**

```
POST /internal/v1/export
Body:    { extraction_id, target_warehouse: "snowflake" | "bigquery" }
Returns: { export_id, rows_written, warehouse_table, warehouse_run_id }
```

### 4. Tool Calling API (Agent Layer)

Analysts can query the system via natural language using a conversational interface backed by tool-calling. The MCP server exposes these tools to LLM clients.

```
GET  /mcp/v1/tools                            -- tool discovery
POST /mcp/v1/tools/call
```

Available tools include `search_filings` (find documents by filer, form type, date range), `get_financial_figure` (retrieve a specific metric for a company and period, with lineage), `compare_periods` (compare extracted figures across multiple periods), and `get_audit_trail` (retrieve the full provenance chain for a specific data point in the warehouse).

---

## API Gateway & Load Balancing

The document intake API handles burst traffic during EDGAR filing deadlines — most 10-K filings cluster around the 90-day post-fiscal-year-end deadline. Rate limits per API key (source system) are enforced via token bucket in Redis: a registered EDGAR feed consumer gets 1,000 documents per hour; an analyst upload client gets 50 documents per hour. During earnings season when filings cluster, queuing is preferable to rejection — the intake API accepts documents up to a configurable queue depth before returning `503 Service Unavailable`.

JWT validation at the gateway extracts the user ID, role, and permitted filer scopes from the token — an analyst at a bank may only have permission to process filings for specific filer IDs, and the gateway forwards these scope claims as trusted headers to the backend services. The extraction and export services check the filer scope on every request without needing to query the auth service.

All communication between internal services uses mTLS via Istio. The extraction service calling the LLM provider is the one external call with special handling: the LLM API key is stored in AWS Secrets Manager and injected into the extraction service at runtime via environment variable — it is never stored in the database, never logged, and never appears in extraction records. The extraction service's outbound requests to the LLM API go through a dedicated egress proxy that logs request metadata (model version, token counts, latency) without logging the document content — this preserves the audit trail for cost and performance tracking while keeping document content out of proxy logs.

SSL/TLS uses TLS 1.3 with TLS session resumption for the intake API (vendor integrations make frequent batch submissions and benefit from session reuse). The review dashboard requires client certificate authentication in addition to JWT for senior analysts with access to the most sensitive filings (M&A documents, pre-announcement earnings) — this two-factor authentication model is the enterprise standard for high-value financial data access. Certificate management uses AWS ACM for public-facing endpoints with automated renewal, and HashiCorp Vault PKI for the internal CA that issues service certificates.

---

## Key Design Decisions & Trade-offs

**Layout-aware parsing vs text-only parsing.** Financial statements live in tables with specific visual structure — column headers, row labels, subtotals. A text-only extraction that treats the PDF as a stream of characters loses the table structure and produces ambiguous extractions ("102,345" without knowing which row and column it belongs to). Layout-aware parsing (Textract, Azure Document Intelligence) preserves the table structure and associates each number with its row and column context. This is more expensive and slower than text-only parsing but is not optional for financial document processing — the cost of incorrect table structure understanding is a wrong figure in the warehouse.

**LLM extraction vs XBRL parsing.** SEC filings submitted after 2009 are required to include XBRL tags that structurally label financial figures with standard taxonomy identifiers. XBRL parsing can extract labeled figures with perfect accuracy — no LLM needed. The limitation is that XBRL coverage is incomplete: only GAAP-standard line items are tagged, while non-GAAP metrics (adjusted EBITDA, free cash flow, same-store sales), risk factor language, and forward guidance are not in the XBRL taxonomy. The right architecture uses XBRL parsing for GAAP-tagged figures (fast, accurate, no LLM cost) and LLM extraction for unstructured sections (MD&A, risk factors, forward guidance). Many older filings and non-SEC documents have no XBRL tags at all, requiring LLM extraction for everything.

**Confidence thresholds and human review volume.** The confidence threshold that routes extractions to human review is the central quality/cost trade-off. A low threshold (route everything above 0.70 to auto-approve) reduces review work but risks more incorrect data reaching the warehouse. A high threshold (route everything below 0.95 to human review) ensures near-perfect accuracy but creates a large review queue that slows throughput. The right threshold depends on the business stakes of the downstream use case and the cost of reviewer time. Setting different thresholds per field type (exact numeric figures have higher threshold than qualitative text extractions) and per document type (M&A disclosures have higher threshold than routine quarterly filings) gives finer control than a single global threshold.

**Append-only extraction records vs mutable records.** Making extraction records append-only (new versions rather than updates) increases storage requirements and query complexity (you always need to find the latest approved version). The justification is SOX compliance: any modification to a financial figure that reached a regulatory filing must be traceable, and an UPDATE to a database record destroys the prior value. Append-only records with version numbers, `superceded_by` links, and timestamps satisfy the audit trail requirement by construction. The query complexity is managed by a materialized view (or a `current_extraction` view in PostgreSQL) that always returns the latest approved version per document.

**Re-processing on model updates.** When the extraction model improves, should all historical documents be re-processed? Re-processing provides better data quality but generates new extraction versions that require human review and create data discontinuities in the warehouse (figures that changed due to model improvement rather than actual changes in the underlying filing). The right approach is selective re-processing: re-process documents where the model change specifically addressed a known extraction error pattern, and flag the re-processed documents for priority review rather than auto-approving. Broad re-processing of all historical documents should be reserved for significant model improvements, not routine updates.

**GDPR and PII handling.** Financial filings are largely public documents, but some (loan agreements, private placement memoranda) contain personal data of EU individuals. The system needs to detect PII in ingested documents (using a PII classifier at the parsing stage), flag documents that contain PII, apply data residency constraints to those documents (don't process in US data centers if the EU individual's rights require it), and support right-to-erasure requests (which for documents that are regulatory records may require a legal hold override process). This is a compliance interaction that must be designed in, not added later.

---

## Failure Modes & Mitigations

**Parser failure on complex table layouts.** Some financial PDFs have tables that span multiple pages, tables nested within cells, or tables with merged cells that defeat standard table extraction heuristics. The mitigation is a tiered fallback: first attempt PyMuPDF text extraction, then escalate to Textract if the table structure confidence is low, then fall back to LLM-based table extraction (passing the page image to a vision model) as a last resort. Each fallback increases cost and latency but reduces the rate of parsing failures. Documents that fail all three tiers are routed to manual parsing with a human annotation interface.

**LLM extraction hallucination.** An LLM might confidently extract a revenue figure that doesn't appear in the document. The mitigations are layered: require the extraction to include the source passage (if the model can't cite a passage, the confidence score is penalized), run the validation engine's internal consistency checks (if revenue - COGS doesn't match gross profit, flag it), compare against the same figure from the XBRL tags if available (discrepancy between XBRL and LLM extraction is a strong hallucination signal), and route to human review for any field where the source passage confidence is below threshold.

**Duplicate document submissions.** EDGAR feed consumers, vendor APIs, and analyst uploads can all submit the same document. Without deduplication, the same filing is processed multiple times, creating duplicate extraction records in the database and duplicate rows in the warehouse. The intake API generates a document fingerprint (SHA-256 hash of the normalized file content) and checks it against a Redis set of processed fingerprints before enqueuing. If the fingerprint is already in the set, the API returns the existing document ID rather than creating a new record.

**Export pipeline failure mid-load.** A partial export (some rows written to Snowflake before the connection fails) creates data integrity issues. The export service uses Snowflake's staged loading with COPY INTO — it writes all rows to an S3 stage file first, then executes the COPY INTO command, which is atomic. Either all rows load or none do. The export record in PostgreSQL is written only after the COPY INTO succeeds. On retry, the export service checks whether the export record already exists for this extraction ID and skips the re-export if it does.

**Human reviewer capacity bottleneck.** During earnings season (when hundreds of 10-Ks and 10-Qs arrive simultaneously), the human review queue can grow faster than reviewers can drain it. The mitigation is priority routing (process the most impactful documents first based on market cap, strategic importance, or deadline), escalating auto-approval thresholds temporarily during peak periods (increasing the threshold from 0.90 to 0.92 reduces the review queue by routing more to auto-approve at the cost of marginally higher error rate), and having a pool of on-demand reviewers who can be activated during peak periods.

---

## Scaling Considerations

The parsing and extraction pipeline is the main throughput bottleneck, particularly during EDGAR filing seasons. Both stages are embarrassingly parallel — each document is processed independently with no shared state between documents. The SQS queue absorbs burst arrivals, and adding parsing worker instances and extraction worker instances scales throughput linearly. The GPU instances running Textract-comparable models (or local document intelligence models for on-premise deployments) are the most expensive scaling lever — right-sizing the GPU fleet for peak demand and using spot instances for non-critical document types reduces costs significantly.

The human review bottleneck is the hardest to scale because it requires domain-expert human time. The investment in improving the initial extraction accuracy (higher confidence thresholds, better prompts, XBRL-first extraction) and the validation engine (catching more errors automatically) pays dividends precisely in review load reduction. Every 1% improvement in auto-approval rate reduces human review volume by 1% across all documents, which compounds across millions of filings.

PostgreSQL handles extraction records and audit logs. The audit log table grows steadily — millions of records per year at high document volumes. Monthly partitioning with a retention policy that moves old partitions to cold storage (S3 via pg_partman + pg_cron) keeps the active table small while preserving the full audit trail in cold storage. The data warehouse handles the analytical query load for financial analysis — routing analytical queries there rather than against the PostgreSQL extraction records prevents operational queries from interfering with analytical workloads.

The vector database for semantic search over extraction history and similar document retrieval grows with the document corpus. At 100,000 documents per year, the vector index grows by roughly 10-50 million vectors per year (depending on chunk size). Qdrant handles this well with horizontal sharding. For on-premise deployments with data residency requirements, pgvector on PostgreSQL is the simplest option that consolidates the vector search with the relational data in a single managed service.

---

## Tech Stack

Python is the primary language for the parsing and extraction pipeline — Apache Tika, PyMuPDF, pdfminer.six, and the xbrl package are Python-first libraries, and the LLM SDKs (OpenAI, Anthropic) have excellent Python support. FastAPI handles the intake and review APIs. Temporal handles workflow orchestration for the document processing pipeline.

For document parsing, the tool selection depends on the document type: PyMuPDF for standard PDFs, AWS Textract for complex financial tables (invoices, balance sheets with merged cells), Azure Form Recognizer as an alternative, and a custom XBRL parser built on the python-xbrl library for EDGAR XBRL filings. LlamaParse (from LlamaIndex) is a managed document parsing service worth evaluating — it handles complex mixed-content documents well and abstracts the parsing tool selection.

The LLM for extraction is GPT-4o with structured output mode — the JSON schema enforcement is essential for reliable field-level extraction in a production financial system. Claude 3.5 Sonnet performs comparably for structured extraction tasks. For on-premise deployments (required by some financial institutions for regulatory compliance), Llama 3.1 70B or Mistral Large via vLLM produces acceptable extraction quality for structured financial figures, though it requires more careful prompt engineering than frontier models.

PostgreSQL (RDS for AWS deployments) handles extraction records and audit logs. MongoDB Atlas handles parsed document storage. Snowflake handles the downstream data warehouse (excellent support for financial data with built-in time travel for historical versioning). Redis (ElastiCache) handles caching and queue state. S3 with object lock handles immutable document storage. The review dashboard is built in React (Next.js) with a PDF viewer component (PDF.js) that overlays bounding box annotations on the source document.

---

## Cost Considerations

LLM extraction is the dominant variable cost. A complex 10-K filing has 100-200 pages and 50,000-100,000 words — processing the full document in a single LLM call is not practical. Instead, the extraction is done section-by-section (the financial statements section, the MD&A section, and the risk factors section each get separate focused calls). Each section call uses roughly 5,000-15,000 input tokens. A full 10-K extraction requires 10-20 LLM calls, costing $0.10-$0.50 per filing at GPT-4o pricing. At 10,000 filings per year, that's $1,000-$5,000 per year in LLM costs — modest compared to the analyst time saved. XBRL-first extraction (using XBRL tags for structured data and LLM only for unstructured sections) reduces LLM calls by 50-60% for recent EDGAR filings.

AWS Textract or Azure Document Intelligence costs approximately $0.015 per page for complex table extraction. A 100-page 10-K costs $1.50 in parsing. At 10,000 filings per year, that's $15,000/year — the biggest cost driver after LLM inference. For organizations processing large volumes of documents, evaluating self-hosted document intelligence models (LayoutLMv3, Donut) can significantly reduce parsing costs at the expense of engineering maintenance.

Human reviewer time is the largest cost overall. At 30 minutes per filing for review-required documents, with 30% of filings routed to human review, that's 1,500 analyst-hours per year for 10,000 filings. Improving the auto-approval rate by even 5 percentage points saves 150 analyst-hours per year. Every investment in extraction accuracy and validation completeness pays back in reduced reviewer time.

---

## Monitoring & Observability

**Extraction accuracy** is the primary quality metric. Track it at two levels: automated (what fraction of extractions pass all validation checks without flags?) and human-reviewed (what fraction of reviewed extractions are approved without correction?). The reviewed-approved-without-correction rate is the most meaningful signal — it measures whether the LLM's extractions are accurate enough to require no human intervention. Set alerts when this rate drops below 85% for any document type or filer industry, as this signals a prompt degradation or a change in document structure that the extraction service isn't handling correctly.

**Pipeline stage latency** should be tracked end-to-end and per stage: parsing (target under 3 minutes for a 100-page PDF), extraction (target under 5 minutes per filing), validation (target under 30 seconds), and total queue-to-warehouse time (target under 60 minutes for normal priority, 15 minutes for high priority). Latency regressions at the extraction stage often indicate LLM provider degradation or prompt length increases. Latency regressions at the parsing stage indicate Textract throttling or document complexity increases in the incoming corpus.

**Audit trail integrity** checks should run continuously. A daily job verifies that every extraction record in PostgreSQL has a corresponding source document in S3, that every data warehouse row has a corresponding extraction record, and that the extraction record's model version matches the model version registered at the extraction timestamp. Discrepancies in this lineage check indicate data integrity issues that need immediate investigation — a warehouse row that can't be traced back to a source document is a SOX compliance problem.

**Human review queue health** tracks queue depth, average time-in-queue (how long before a document gets reviewed after it's routed to human review), and reviewer throughput per analyst. A queue depth that grows during earnings season is expected — but it should drain between seasons. A queue that grows continuously indicates a structural capacity problem. Average time-in-queue above 4 hours for high-priority filings triggers escalation to senior management, as delayed processing can affect investment decisions.

**LLM extraction cost per document** should be tracked and alerted. A cost spike often indicates a prompt regression (someone added context that dramatically increased input token count) or a change in the document mix (more complex filings than usual). Setting a budget alert at 2x the baseline cost per document per document type provides early warning before cost anomalies compound.
