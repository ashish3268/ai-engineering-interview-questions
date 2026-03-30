# Design an AI-Powered Data Extraction Pipeline from Unstructured Documents

## Overview

An AI-powered data extraction pipeline takes unstructured documents — PDFs, scanned images, Word files, spreadsheets, handwritten forms — and transforms them into structured, validated records conforming to a defined JSON schema. The pipeline runs in two modes: real-time for documents that need results within seconds (an invoice uploaded through a portal), and batch for high-volume overnight processing runs (thousands of insurance claims processed every night). When a document arrives, a classifier determines its type (invoice, contract, medical form, identity document) and routes it to the appropriate extraction configuration. A vision-capable LLM extracts the target fields — handling both machine-printed and handwritten content — and returns a structured JSON object. The extracted data is validated against the target schema, and extractions with low confidence scores are routed to a human review queue rather than written directly to the output store. A human reviewer corrects low-confidence fields, and those corrections feed back into the system to improve future extractions. The whole pipeline is observable at every stage — every extraction decision, every confidence score, and every human correction is logged for audit and quality tracking purposes.

---

## Requirements

### Functional

The pipeline accepts documents in PDF, JPEG, PNG, TIFF, DOCX, and XLSX formats from multiple ingestion points: an HTTP file upload API, an S3/GCS event trigger for bulk drops, and email attachments via IMAP polling. It classifies each document into a configured document type and selects the extraction schema for that type. It extracts all configured fields using a combination of LLM-based extraction, structured OCR, and table parsing, returning a JSON object that matches the target schema. Each extracted field includes a confidence score. Fields below a configurable confidence threshold are flagged, and documents with too many low-confidence fields are routed to the human review queue rather than auto-committed. The pipeline validates extracted values against schema-level constraints: required fields, data type checks, regex patterns (a date field must match a date pattern), business rules (invoice total must equal sum of line items), and cross-field dependencies. For documents with tables, table structure and cell values are extracted separately and nested appropriately in the output JSON. Handwriting recognition handles handwritten form fields, with lower confidence thresholds and higher human review rates for handwritten content. Processed documents and their extracted data are stored together so the extraction can be audited against the source document.

### Non-Functional

The real-time path should return extracted data within 15 seconds for a typical single-page document and within 60 seconds for a multi-page document. The batch path processes at least 1,000 documents per hour per pipeline configuration at steady state, with linear scale-out. The human review queue surfaces items within 5 minutes of extraction completion so review turnaround does not become a bottleneck. The system must be observable at every stage — every document's processing history from ingestion through extraction through validation through human review must be traceable. The feedback loop from human corrections to improved extraction should measurably improve accuracy over time. The system must handle documents with low image quality (scanned at 72 DPI, wrinkled forms, coffee-stained pages) without crashing — it should degrade gracefully by returning lower confidence scores and routing to review rather than failing outright.

---

## High-Level Architecture

```
                    INGESTION LAYER

  Upload API / S3 Drop / Email
            │
            ▼
     Document Ingestion Service
    (normalize, store, queue)
            │
            ▼
     Processing Queue
  (SQS / Kafka - real-time & batch)


                    PROCESSING PIPELINE

  Processing Queue
            │
            ▼
   Document Type Classifier
   (image + text classification)
            │
            ▼
   Pre-processor
 (quality check, deskew,
  denoise, page segmentation)
            │
        ┌───┴────────────────────┐
        ▼                        ▼
  LLM Extractor              Table Extractor
 (fields + handwriting)     (rows, columns, cells)
        │                        │
        └───────────┬────────────┘
                    ▼
           Schema Validator
         (type, regex, rules)
                    │
                    ▼
         Confidence Assessor
                    │
              ┌─────┴──────┐
              ▼            ▼
     Auto-commit       Human Review
     (high confidence)  Queue
                            │
                            ▼
                    Reviewer UI
                   (corrections)
                            │
                            ▼
                   Feedback Store
                  (training data)


                    OUTPUT LAYER

  Validated records → Output Store
  (PostgreSQL / S3 / downstream API)
```

---

## Key Components

**Document Ingestion Service** handles the diversity of ingestion paths. File uploads arrive via the HTTP API; the service stores the original file in S3, generates a document ID, creates a processing record in PostgreSQL, and publishes a processing job to the queue. S3 bucket event triggers handle bulk drops — when a file lands in the intake bucket, an S3 notification triggers the same ingestion flow without requiring a direct API call. Email attachments are pulled via IMAP polling on a 60-second interval, with attachments extracted, stored in S3, and enqueued like any other document. All ingestion paths write the original document to S3 with the document ID as the key — this is the immutable source of record that every downstream component can reference.

**Document Type Classifier** determines the document category, which governs everything downstream: which extraction schema to use, which pre-processing steps to apply, what confidence thresholds to enforce, and which validation rules to run. The classifier runs on a combination of visual features (page layout, presence of logos, table density, form field structure) and text features (header text, key phrases) using either a fine-tuned vision-language model or a simpler multi-modal classifier. The output is a document type label (invoice, purchase_order, medical_claim, identity_document, contract) with a confidence score. Low-confidence classifications either fall back to a generic extraction schema or are routed to a human to assign the correct type before extraction proceeds.

**Pre-processor** improves document quality before extraction. For scanned documents, this involves deskewing (correcting a scan that was placed at an angle on the scanner), denoising (removing scan artifacts and speckle), contrast enhancement, and resolution upsampling for low-DPI scans. For PDFs, it renders each page as a high-resolution image even if the PDF contains digital text — using the rendered image rather than extracted PDF text ensures visual context (field positions, table borders, checkbox state) is available to the vision model. Page segmentation splits multi-page documents into individual pages and groups related pages (e.g., identifying that pages 3–5 form a table that spans multiple pages).

**LLM Extractor** is the core extraction component. It takes the pre-processed document image(s) and the target extraction schema (a JSON schema describing the fields to extract) and returns a structured JSON object with extracted values and per-field confidence scores. The system prompt instructs the model to extract each defined field, return null for fields not present in the document, and express uncertainty explicitly via the confidence score rather than guessing at partially visible fields. For handwritten content, the same vision model handles OCR and extraction in a single pass — asking the model to first transcribe the handwritten content and then extract the structured field from the transcription improves accuracy compared to trying to extract the structured field directly from an ambiguous image.

**Table Extractor** handles tabular data separately from the LLM extractor because tables require different handling — the structure (rows, columns, headers) matters as much as the cell values, and multi-page tables need to be reassembled. A specialized table detection model (Microsoft Table Transformer or a custom YOLO-based model) identifies table regions in the page, and a separate extraction pass gets the row-column structure and cell values. The table extractor output is a normalized 2D array that the schema validator can map to the appropriate nested structure in the target JSON schema.

**Schema Validator** applies deterministic validation rules after extraction. Type validation checks that extracted dates are parseable as dates, amounts are valid numbers, phone numbers match expected formats. Regex validation checks field-specific patterns. Business rule validation checks cross-field constraints: invoice total must equal the sum of line items within a tolerance, medical claim dates must be in chronological order, quantity times unit price must equal extended amount. Validation failures are categorized as errors (blocking — the field cannot be auto-committed) or warnings (the field is committed but flagged for downstream review).

**Human Review Queue** routes low-confidence extractions and validation errors to a human reviewer. Items in the queue are displayed with the original document image alongside the extracted values, so the reviewer can see the source and correct specific fields without reprocessing the whole document. Reviewers correct values and confirm or override confidence flags. Each correction is stored in the Feedback Store as a labeled training example: the field image region, the incorrect extracted value, and the correct value.

---

## Data Flow

**Real-time processing path:**
1. A document is uploaded via the HTTP API
2. The Ingestion Service stores the original file in S3 and publishes a real-time processing job to the high-priority SQS queue
3. A processing worker dequeues the job and fetches the file from S3
4. The Document Type Classifier classifies the document and selects the extraction schema
5. The Pre-processor applies quality improvements and renders the document as images
6. The LLM Extractor and Table Extractor run in parallel (table extraction on table-region images, LLM extraction on the full document image)
7. Outputs are merged: LLM-extracted scalar fields and table-extracted tabular data are assembled into a single extraction result
8. The Schema Validator runs all type, regex, and business rule checks
9. The Confidence Assessor computes a document-level confidence score and identifies which fields are below the per-field confidence threshold
10. High-confidence documents are auto-committed to the output store and the processing record updated to "complete"
11. Low-confidence documents or documents with validation errors are written to the Human Review Queue with the original image for side-by-side review

**Batch processing path:**
1. Files land in the S3 intake batch bucket; S3 notifications trigger the batch ingestion function
2. Jobs are published to the standard-priority SQS queue (lower priority than real-time)
3. Batch workers (more numerous, potentially spot instances) process the queue — same pipeline as real-time
4. Completed extractions are accumulated and written to the output store in bulk inserts
5. A batch summary is written to PostgreSQL when all documents in the batch are complete

**Human review path:**
1. A reviewer opens the Review UI and claims an item from the review queue
2. The UI displays the original document image and the extracted fields side-by-side
3. The reviewer corrects any incorrect fields directly in the UI
4. On submission, the corrections update the extraction record and trigger an async feedback job
5. The feedback job writes the correction as a labeled training example to the Feedback Store
6. The processing record is updated to "reviewed" and the corrected extraction is committed to the output store

---

## Workflow Orchestration

The extraction pipeline for a single document is a sequential, conditional workflow with two parallel sub-tasks (LLM extraction and table extraction). Managing this as a direct chain of function calls within a single worker process is fine for simple cases, but as the pipeline gains steps and branches (pre-processing variants, conditional table extraction, multi-page assembly), it benefits from a lightweight orchestration layer. LangChain's LCEL handles the extraction pipeline composably, allowing steps to be swapped (e.g., replacing the LLM extractor with a different model) without rewiring the whole pipeline. For teams that prefer less abstraction, a simple class-based pipeline with a `process(document)` method and explicit step calls is equally valid and easier to debug.

The batch processing pipeline has a different orchestration profile — it is a fan-out over many documents rather than a deep sequential pipeline per document. Celery with a priority queue handles this well: real-time jobs go to a high-priority queue processed by dedicated workers, batch jobs go to a standard queue processed by a larger pool of workers that can scale with spot instances. Each document is an independent unit of work with no dependencies on other documents in the same batch, which makes fan-out parallelism natural.

The feedback loop — collecting corrections, processing them into training examples, and triggering model fine-tuning — is orchestrated by Prefect or Airflow on a nightly schedule. The pipeline pulls corrections from the Feedback Store that have accumulated since the last run, prepares training data, fine-tunes the relevant extraction model (or updates the prompt examples for few-shot learning), validates the fine-tuned model against a holdout set, and promotes it if quality improves. Human gate on model promotion ensures a fine-tuned model that learned from systematically incorrect corrections is not automatically deployed.

---

## Database Design

The system needs five storage layers, each suited to a different part of the pipeline's data requirements.

**Document Store — S3** holds the original documents and rendered page images. Every original file is stored immutably in S3 with the document ID as the key prefix. Rendered page images (the pre-processed, high-resolution images used for extraction) are stored alongside the originals so the extraction can be reproduced without re-rendering. S3's durability (11 nines) makes it the right store for document archives that may need to be referenced years later for audit purposes. Lifecycle policies move documents older than the configured retention window to Glacier for cost management.

**Processing State — PostgreSQL** tracks every document's current state through the pipeline: ingested, classified, preprocessing_complete, extraction_complete, validation_complete, human_review, committed, or failed. Each state transition is recorded with a timestamp. This table is the operational backbone for monitoring pipeline health and investigating stuck documents. It also stores the extraction schema version used for each document (important for reproducibility — a document extracted with schema version 2.3 may produce different results than the same document with schema version 3.0). The status table is kept lean (state + timestamps + document ID + schema version); the full extraction result lives in the Extraction Result Store.

**Extraction Result Store — PostgreSQL (JSONB)** stores the full extraction output: the extracted JSON, per-field confidence scores, validation results, and any human corrections. PostgreSQL JSONB is the right choice here because the schema varies across document types (an invoice extraction has different fields than a medical claim extraction), but the operations needed (query by document ID, update specific fields after human review, filter by confidence score) are well-served by JSONB with GIN indexing. A dedicated NoSQL store would be overkill for the scale most extraction pipelines operate at. For pipelines that need to run aggregate analytics over extracted data at scale (e.g., "what is the average invoice amount by vendor across all extracted invoices?"), the JSONB records can be flattened into a dedicated analytical table or streamed to a data warehouse.

**Human Review Queue — PostgreSQL + Redis** has a two-tier design. The durable queue lives in PostgreSQL (items are written when they enter the review queue, updated when a reviewer claims them, and deleted when review is complete). Redis holds the active claim state — when a reviewer claims an item, a Redis key with a 10-minute TTL prevents two reviewers from working on the same item simultaneously. If the reviewer's session expires without submission, the Redis key expires and the item becomes claimable again. This is simpler than building a distributed lock and works well for the review queue access pattern.

**Feedback Store — PostgreSQL + S3** stores labeled training examples from human corrections. Each record includes: the document ID, the field name, the image region of the field (stored as a reference to a cropped image in S3), the incorrect extracted value, the correct value provided by the reviewer, and the extraction configuration version. The image region reference is important — the field crop is what gets used for fine-tuning a vision model or building few-shot examples, not the full page image. S3 holds the cropped images; PostgreSQL holds the structured metadata linking each correction to its source.

---

## Caching Strategy

**Extraction schema cache (Redis, refreshed on schema update)** holds the compiled extraction schemas for each document type. Schema compilation involves parsing the JSON schema, pre-computing validation rule objects, and loading example few-shot prompts for the extraction. This compilation is done once per schema version and cached, so each processing request does not repeat it. Schema version is a function parameter in the cache key, ensuring that a schema update invalidates the cached compiled schema for that document type without affecting others.

**Classification result cache (Redis, 15-minute TTL)** caches the document type classification result for a given perceptual hash of the first page. Many batch processing runs include the same document template (hundreds of invoices from the same vendor look nearly identical). Caching the classification result by document perceptual hash means the classifier runs once per template rather than once per document. The 15-minute TTL is short enough to handle schema updates affecting classification without a manual cache flush.

**LLM prompt cache (in-memory, LRU)** caches the constructed extraction prompt for each schema version and document type combination. Prompt construction is deterministic for a given schema (the prompt is built from the schema's field definitions and few-shot examples). Caching the constructed prompt avoids re-assembling it from the schema definition on every document, saving a few milliseconds of CPU time — a modest saving per document but meaningful at batch scale.

**Pre-processing result cache (S3 + Redis pointer, 7-day TTL)** stores the pre-processed page images in S3 and a Redis cache pointer with the S3 key. If the same document is reprocessed (e.g., re-extraction with an updated schema), the pre-processing step is skipped and the cached rendered images are used. This is a significant saving for multi-page documents where pre-processing (rendering, deskewing, denoising) can take several seconds. The cache key is a hash of the original document content, so re-uploads of the same document hit the pre-processing cache.

---

## Session Management

The extraction pipeline itself is stateless — documents are processed independently with no inter-document state. Session management is relevant primarily for the Human Review UI and the administrative configuration interface.

**Reviewer session:** Reviewers authenticate via the organization's identity provider and receive a JWT with a 4-hour expiry suitable for a work session. The JWT carries the reviewer's role (reviewer can correct extractions; supervisor can approve/reject schema changes; admin can manage configurations) and their team assignment (which document type queues they have access to). The API server validates the JWT on every request and enforces role-based access at the endpoint level.

**Item claim session:** When a reviewer claims a review queue item, the claim is recorded in Redis with a 10-minute TTL and linked to the reviewer's user ID. The Review UI sends a heartbeat every 2 minutes while the reviewer has the item open, resetting the TTL. If the heartbeat stops (browser closed, network drop, reviewer stepped away), the TTL expires and the item is released back to the queue for another reviewer to claim. The claim state in Redis is authoritative for concurrency control; the permanent audit record is in PostgreSQL.

**Batch processing job state:** Large batch jobs (thousands of documents) are tracked via a batch record in PostgreSQL that accumulates per-document status. An admin can query the batch record to see how many documents have completed, how many are in review, and how many have failed. The batch record is updated asynchronously as each document completes processing — it is a monitoring artifact, not a control structure. The Celery task queue is the actual control structure for distributing work across workers.

---

## Flow Diagrams

### Document Extraction Pipeline

```mermaid
flowchart TD
    A([Document uploaded / batch dropped]) --> B[Ingestion Service\nStore original in S3\nCreate processing record in PostgreSQL\nPublish to processing queue]
    B --> C{Priority?}
    C -->|Real-time upload| D[High-priority SQS queue\nDedicated fast workers]
    C -->|Batch / S3 drop| E[Standard SQS queue\nScalable spot workers]

    D --> F[Processing Worker\nDequeue job\nFetch document from S3]
    E --> F

    F --> G[Document Type Classifier\nVision + text features\nSelect extraction schema]
    G --> H{Classification confidence?}
    H -->|Low confidence| I[Route to manual classification\nHuman assigns document type]
    H -->|High confidence| J[Pre-processor\nDeskew + denoise\nRender pages as images\nCheck pre-processing cache]

    I --> J

    J --> K{Has tables?\nDetected by table model}
    K -->|Yes| L[Run in parallel:\nLLM Extractor - scalar fields\nTable Extractor - structured tables]
    K -->|No| M[LLM Extractor only\nExtract all fields from schema]

    L --> N[Merge outputs\nScalar fields + table data\ninto unified JSON]
    M --> N

    N --> O[Schema Validator\nType checks + regex\nBusiness rule checks\nCross-field validation]
    O --> P{Validation results?}
    P -->|Hard errors - blocking| Q[Flag document\nRoute to human review\nwith error details]
    P -->|Warnings only| R[Continue with warnings\nFlagged in output]
    P -->|Clean| R

    R --> S[Confidence Assessor\nPer-field confidence scores\nDocument-level confidence]
    S --> T{Confidence threshold met?}
    T -->|Document confidence high\nno low-confidence fields| U[Auto-commit to output store\nUpdate status = complete]
    T -->|Some fields below threshold| V[Route to human review queue\nHighlight low-confidence fields]
    T -->|Most fields low confidence| W[Route to human review\nFlag as likely extraction failure]

    Q --> X[Human Review Queue\nPostgreSQL + Redis claim lock]
    V --> X
    W --> X

    U --> Y([Extraction committed\nDownstream system notified])
    X --> Z([Reviewer corrects fields\nCorrections fed back to Feedback Store])
    Z --> Y
```

---

### Human Review and Feedback Loop

```mermaid
flowchart TD
    A([Reviewer opens Review UI]) --> B[GET /api/v1/review-queue\nFilter by document type\nSort by age + priority]
    B --> C[Reviewer claims item\nRedis: set claim lock - 10 min TTL\nLinked to reviewer_id]

    C --> D[Load review item\nOriginal document image from S3\nExtracted fields + confidence scores\nValidation errors]

    D --> E[Reviewer examines side-by-side\nDocument image vs extracted values]
    E --> F{Field correct?}
    F -->|All fields correct\nreviewer confirms| G[Submit confirmation\nno changes]
    F -->|Some fields wrong| H[Reviewer corrects specific fields\nTypes correct values]

    G --> I[Update extraction record\nstatus = confirmed\nreviewer_id + timestamp]
    H --> J[Update extraction record\nstatus = corrected\nStore diff - original vs corrected]

    I --> K[Commit corrected/confirmed extraction\nto output store]
    J --> K

    H --> L[Write to Feedback Store\nFor each corrected field:\n- Document type\n- Field name\n- Image crop of field region\n- Incorrect extracted value\n- Correct value\n- Extraction model version]

    L --> M[Nightly Feedback Pipeline\nPrefect / Airflow]
    M --> N[Pull accumulated corrections\nfrom Feedback Store]
    N --> O[Prepare training data\nfor affected field types]

    O --> P{Update strategy?}
    P -->|Enough corrections for fine-tuning\n> 100 examples for this field type| Q[Fine-tune extraction model\nValidate on holdout set]
    P -->|Few corrections\nbetter as few-shot examples| R[Add corrections as\nfew-shot examples in prompt]
    P -->|Systematic schema error| S[Alert: schema definition\nmay need updating\nHuman review of schema]

    Q --> T{Fine-tuned model better?}
    T -->|Yes - accuracy improved on holdout| U[Stage model for promotion\nRequire human sign-off]
    T -->|No improvement| V[Retain current model\nLog evaluation]
    R --> W[Update prompt config\nTake effect immediately on next run]
    U --> X([New model version deployed])
```

---

## API Design

The system has three distinct API layers: the document ingestion and processing API that external systems and users call, internal service APIs for pipeline components, and the review and administration API.

### 1. External API (Ingestion and Results)

All external endpoints require a JWT in `Authorization: Bearer`. File uploads are multipart/form-data.

**Document Submission**

```
POST /api/v1/documents
Body:    multipart/form-data
  file:              document file (PDF, PNG, JPEG, TIFF, DOCX, XLSX)
  document_type?:    override classifier (if caller knows the type)
  schema_version?:   pin to a specific schema version
  priority:          "realtime" | "batch"
  callback_url?:     webhook for completion notification
Returns: 202 Accepted
  { document_id, status: "queued", estimated_completion_sec }

GET  /api/v1/documents/{document_id}
Returns: {
  document_id, status, document_type, schema_version,
  extracted_data?: { ... },   — present when status = complete or reviewed
  confidence_scores?: { field: score, ... },
  validation_warnings?: [...],
  processing_history: [{ stage, timestamp, duration_ms }]
}

GET  /api/v1/documents/{document_id}/source
Returns: 302 redirect to signed S3 URL for original document

POST /api/v1/documents/batch
Body:    { s3_prefix, schema_version, priority: "batch", callback_url? }
Returns: { batch_id, document_count, estimated_completion_sec }

GET  /api/v1/batches/{batch_id}/status
Returns: { total, complete, in_review, failed, results_url }
```

**Schema Management**

```
GET  /api/v1/schemas                         — list document type schemas + versions
GET  /api/v1/schemas/{document_type}         — current active schema for type
POST /api/v1/schemas/{document_type}         — create or update schema (admin)
Body:    { fields: [...], validation_rules: [...], confidence_thresholds: {...} }
Returns: { schema_version, deployed_at }
```

### 2. Internal Service APIs

**Document Type Classifier**

```
POST /internal/v1/classify
Body:    { document_id, page_image_url, text_sample? }
Returns: {
  document_type,
  confidence: 0.0–1.0,
  alternative_types: [{ type, confidence }]
}
```

**LLM Extraction Service**

```
POST /internal/v1/extract
Body:    {
  document_id,
  page_images: [s3_url, ...],
  schema: { fields: [...] },
  handwriting_mode: bool
}
Returns: {
  extracted_fields: { field_name: { value, confidence, raw_text } },
  extraction_model_version,
  processing_ms
}
```

**Table Extraction Service**

```
POST /internal/v1/extract/tables
Body:    { document_id, page_image_url, expected_columns?: [...] }
Returns: {
  tables: [{
    page, bounding_box,
    headers: [...],
    rows: [[cell_value, ...], ...]
  }]
}
```

### 3. Human Review API

```
GET  /api/v1/review-queue
Query:   { document_type?, status: "pending"|"claimed", page, limit }
Returns: { items: [{document_id, document_type, queued_at, reason, confidence_scores}] }

POST /api/v1/review-queue/{document_id}/claim
Returns: { claim_token, expires_at }

POST /api/v1/review-queue/{document_id}/heartbeat
Body:    { claim_token }
Returns: { expires_at }   — reset TTL

POST /api/v1/review-queue/{document_id}/submit
Body:    {
  claim_token,
  corrections: { field_name: corrected_value, ... },
  confirmed_fields: [field_name, ...]
}
Returns: { document_id, status: "reviewed", corrections_count }
```

### MCP Server Routing

The extraction pipeline is exposed as an MCP server so that LLM-based workflow automation tools can trigger document extraction programmatically. `GET /mcp/v1/tools` returns the tool discovery manifest and `POST /mcp/v1/tools/call` dispatches to the internal API. Registered tools include `extract_document` (submit a document and poll for results), `get_extraction_schema` (retrieve the schema for a document type), and `query_extractions` (search extracted records by field value). This allows an LLM agent to pull extracted data from documents as part of a larger automated workflow without custom API integrations.

### Latency Optimization

Real-time document submissions target a 15-second response for single-page documents. The primary latency is the LLM extraction call (3–8 seconds for a vision model on a typical document page). Pre-processing (rendering, deskewing) can be parallelized with the classification call since neither depends on the other's output. The pre-processing cache eliminates this cost entirely for re-runs. For multi-page documents, pages can be processed in parallel up to the LLM provider's concurrency limit, with results assembled after all pages complete.

---

## API Gateway & Load Balancing

The API gateway handles JWT validation on every request, routing real-time document submissions to the high-priority processing queue and batch submissions to the standard queue. The gateway enforces file upload size limits (typically 50MB maximum per file) at the edge, rejecting oversized uploads before they reach the application servers. For batch ingestion via S3 event triggers, the gateway is not in the path — S3 notifications route directly to the ingestion Lambda or service.

SSL/TLS terminates at the gateway using TLS 1.3. File upload endpoints receive multipart request bodies over HTTPS — the TLS connection handles large file transfers efficiently with streaming encryption rather than buffering the entire file before transmitting. Session ticket resumption is particularly valuable for batch clients that upload many documents in sequence, eliminating handshake overhead after the first connection. `Strict-Transport-Security` is set on all responses.

Rate limiting is applied per API key (client organizations have their own API keys with configured rate limits based on their contract). A document processing pipeline that kicks off a bulk upload of 10,000 documents simultaneously would overwhelm both the ingestion API and the downstream processing workers. Rate limiting at the gateway (a token bucket per API key, e.g., 100 document submissions per minute) smooths the intake. Clients that exceed the limit receive `429 Too Many Requests` with a `Retry-After` header and should implement exponential backoff with jitter.

Circuit breakers wrap every downstream service: classifier, LLM extraction service, table extraction service. If the LLM extraction service is unavailable, the circuit opens and documents are queued for deferred processing rather than returning errors — the system accepts documents and promises eventual extraction rather than rejecting during an outage. If the table extraction service circuit opens, processing continues with LLM-only extraction and a warning is flagged in the output noting that table extraction was skipped.

Internal service communication uses mTLS enforced by Istio, with short-lived certificates (24-hour TTL) from the internal CA. The LLM extraction service exposes an internal API over HTTP within the VPC; mTLS ensures that only authorized services can call it, which matters because the LLM extraction call includes document image data that should not be accessible to unauthorized services.

---

## Key Design Decisions & Trade-offs

**LLM extraction over traditional OCR + template matching.** Traditional document processing uses template-based extraction: define a template that says "the invoice number is in a fixed position on the page, extract text from those coordinates." This works perfectly for rigidly formatted documents from the same vendor but fails immediately when the vendor changes their template, or when documents from different vendors need to be processed. LLM-based extraction uses natural language understanding to find fields regardless of their position — it understands that "Invoice No.", "Invoice #", and "Bill Number" all refer to the same field. The trade-off is higher latency and cost per document compared to template extraction, but the elimination of per-vendor template maintenance is worth it for any corpus with more than a handful of document formats.

**Per-field confidence scores over document-level pass/fail.** A document-level confidence score ("this extraction is 72% confident") is not actionable for a human reviewer — they would need to check every field anyway. Per-field confidence scores tell the reviewer exactly which fields need attention and which can be trusted. This requires the LLM to produce calibrated per-field confidence, which is implemented by asking the model to rate each field independently and post-hoc calibrating those ratings against historical human corrections. The calibration model is a simple logistic regression fit on the feedback store data.

**Batch mode using spot instances.** Batch processing has no real-time latency requirement — an overnight batch that finishes by 6 AM is perfectly acceptable regardless of how many spot instance interruptions occur. Running batch workers on spot instances cuts compute costs by 60–90% compared to on-demand. Interruption tolerance is built into the Celery job design: each document is an independent, idempotent unit of work, so a spot interruption simply causes that document to be re-queued without any state loss. The job's processing record in PostgreSQL tracks the stage reached before interruption, so interrupted jobs can resume from the pre-processing step (where the rendered page images are already cached in S3) rather than restarting from scratch.

**Human review as a training signal, not just a quality gate.** The human review step is often designed purely as a quality control gate that catches errors before they reach downstream systems. Treating reviewer corrections as labeled training data turns every correction into an investment in future accuracy. A correction on a medical form date field is not just fixing one record — it is a training example that improves date extraction on all future medical forms. This feedback loop requires a bit more infrastructure (the Feedback Store, the image crop pipeline, the nightly retraining workflow) but the compounding accuracy improvement over time makes it worth it.

**JSON schema as the contract between extraction and downstream.** Defining extraction outputs as versioned JSON schemas gives downstream systems a stable contract and gives the extraction pipeline a clear specification for what to extract. Schema evolution is managed with versioning: a schema change creates a new version, documents processed with the old schema are marked with the old version, and downstream systems can migrate at their own pace. Forcing the extraction output through a schema validator also catches extraction errors that would otherwise silently produce malformed records downstream — a null where a required field was expected is caught at extraction time, not discovered weeks later when a report breaks.

**Separation of real-time and batch queues.** Running real-time and batch workloads on the same queue means a sudden batch drop (1,000 documents arriving at once) would push real-time upload latency up dramatically as the workers drain the batch backlog first. Separate queues with dedicated worker pools for each priority level ensure real-time submissions always get processed immediately. The batch workers can be scaled aggressively with spot instances to drain the batch queue quickly without competing with real-time traffic.

---

## Failure Modes & Mitigations

**LLM extraction failure on poor image quality.** Heavily degraded documents (72 DPI scans, severe noise, handwriting that is nearly illegible) cause the LLM extractor to return very low confidence scores across all fields. The system should not auto-commit these extractions — they need to go to human review. The mitigation is that the confidence threshold routing handles this automatically: a document where every field is below the threshold is flagged as a likely extraction failure and routed to review with the original image and a note suggesting the document may need to be rescanned at higher resolution.

**LLM hallucination of field values.** The LLM may invent a plausible-looking invoice number or date when the field is not actually visible in the document (obscured, cut off, on a page not included in the extraction). The mitigation is two-fold: the extraction prompt explicitly instructs the model to return null for fields it cannot find rather than guessing, and the confidence score should be low for hallucinated fields since the model is less certain. Schema validation catches cases where a required field is null or where an invented value fails pattern checks (an invented date that is not a valid date format).

**Table structure misidentification.** The table extraction model may split a single merged table into two separate tables, or merge adjacent but distinct tables. This produces incorrect row counts and misaligned cell associations. Mitigation: the table extractor's bounding box output is validated against expected table structure (correct column count, no duplicate headers), and tables with structural anomalies are flagged in the confidence output. The human reviewer can then correct the table structure rather than just field values.

**Processing worker crashes mid-job.** If a worker crashes after starting pre-processing but before writing the extraction result, the document is left in a "processing" state indefinitely. Mitigation: a dead-letter reaper job runs every 5 minutes, scanning for processing records that have been in an intermediate state for longer than the maximum expected processing time (3 minutes for real-time, 10 minutes for batch). Stuck records are re-queued for processing from the last successfully cached stage.

**Schema version drift.** Over time, extraction schemas evolve. Documents processed with schema v1 have different extracted fields than documents processed with schema v2. Downstream systems that query the extraction database by field name across all historical documents will encounter inconsistencies. Mitigation: every extraction record is tagged with the schema version used. Downstream queries that need to span schema versions must handle version-specific field mappings explicitly or trigger re-extraction of older documents against the new schema.

---

## Scaling Considerations

The extraction workers scale horizontally — each worker handles one document at a time, and adding workers linearly increases throughput. The LLM extraction service is the throughput bottleneck because LLM inference calls are slow (3–8 seconds per page) and expensive. For batch processing, the limit is the LLM provider's token rate limit. Running with a pool of workers that is calibrated to stay just under the provider rate limit is the steady-state configuration; a secondary LLM provider handles overflow during peak batch periods.

The human review queue depth is a leading indicator of whether the extraction quality is meeting targets. If the queue grows faster than reviewers can drain it, either accuracy needs to improve (reducing the percentage of documents routed to review) or reviewer capacity needs to increase. Tracking the queue depth trend over time and tying it to model accuracy metrics gives early warning before a backlog becomes unmanageable.

PostgreSQL scales well for the processing state and extraction result stores at the volumes most extraction pipelines operate at (millions of documents per year). Partitioning the extraction result table by document type and year keeps queries fast as the table grows. For pipelines that need to run analytical queries over extracted data at large scale (aggregate statistics, audit queries spanning years), a data warehouse (BigQuery, Redshift, Snowflake) is the right home for the extracted records — the PostgreSQL store handles the operational use case, and an ETL pipeline replicates completed extractions to the warehouse for analytics.

---

## Tech Stack

**Backend:** Python with FastAPI for the API layer. Celery with Redis as the broker for the processing worker pool. Async processing workers pull from SQS (or directly from Redis for lower-volume deployments).

**AI layer:** GPT-4o Vision or Claude 3.5 Sonnet for LLM extraction — both handle complex document layouts, handwriting, and table content well. GPT-4o mini for document type classification when a full frontier model is unnecessary. Microsoft Table Transformer (DETR-based) for table region detection. Tesseract or AWS Textract as a pre-extraction OCR step for very low-quality images where the vision model struggles.

**Document pre-processing:** OpenCV for image pre-processing (deskewing, denoising, contrast enhancement). pdf2image / PyMuPDF for PDF rendering. Pillow for image manipulation.

**Storage:** S3 for document and image storage. PostgreSQL for processing state, extraction results, and feedback data. Redis for the review queue claim locks and caching. MLflow for extraction model versioning.

**Infrastructure:** Kubernetes for the API and processing workers. Separate autoscaling groups for real-time workers (on-demand instances, fast scale-out) and batch workers (spot instances, aggressive scaling). AWS Spot Instance interruption handling in the Celery worker configuration.

---

## Cost Considerations

LLM inference is the dominant cost for any non-trivial document corpus. A single-page document extraction costs roughly $0.02–$0.05 at GPT-4o pricing (3,000–6,000 input tokens for the image plus schema plus prompt, plus 500–1,000 output tokens for the extracted JSON). At 100,000 documents per month, that is $2,000–$5,000/month in LLM costs. The primary levers are: model routing (simple, clean documents with high confidence in classification can use GPT-4o mini at 10x lower cost), the pre-processing cache (eliminating redundant re-rendering for re-runs), and extraction schema tight constraints (smaller extraction schemas produce shorter prompts and outputs).

OCR as a pre-step for text-heavy documents reduces LLM vision token costs — passing text extracted by a cheaper OCR system rather than raw images uses far fewer tokens. For documents where the text layer is reliable (digitally generated PDFs), this is a significant cost reduction. For scanned documents where visual context matters (checkbox state, table borders, layout), the vision model needs the image.

Human review labor cost is significant and directly correlated with the false positive rate of the confidence threshold routing. A threshold set too low routes too many good extractions to review, wasting reviewer time. Calibrating the confidence threshold to minimize reviewer time while meeting the extraction accuracy target is as important as optimizing the model itself. Tracking reviewer time per document type and correlating it with the confidence threshold setting gives the data needed to tune this.

---

## Monitoring & Observability

**Extraction accuracy metrics** are the headline quality indicators. Track: field-level accuracy rate (percentage of fields that match ground truth — measured on a sample by reviewers or against known-correct test documents), auto-commit rate (percentage of documents committed without human review — higher is better, up to a quality ceiling), and false positive rate for the human review routing (documents sent to review that the reviewer confirmed were correct — these represent unnecessary work). Field-level accuracy broken down by document type, field type, and document quality is the most actionable segmentation.

**Pipeline throughput and latency** tracks documents per hour by processing stage, end-to-end latency distribution by document type and priority, queue depth for both the processing queue and the human review queue, and worker utilization. A sudden increase in processing queue depth often means the LLM provider is having a slow period or workers are stuck. The review queue depth trending upward over days is a signal that extraction quality is degrading or that reviewer capacity needs adjustment.

**Feedback loop effectiveness** measures whether corrections from human review are actually improving future extractions. This is tracked by field-type accuracy over time — if handwritten date field accuracy is improving week-over-week after corrections are incorporated into the prompt examples, the feedback loop is working. If accuracy is flat despite accumulated corrections, something in the feedback pipeline is broken (corrections are not reaching the prompt update step, or the corrections themselves contain errors).

**LLM call observability** captures: extraction model version, token count per call (input and output separately), latency per call, any provider errors, and a sample of actual prompts and responses for debugging. Token count per call is a cost and latency signal — if it grows over time, the prompts are getting longer (possibly due to accumulated few-shot examples) and need trimming. Provider error rates are an early warning for LLM provider degradation before it manifests as user-facing failures.
