# Design an AI Resume Screening System That Handles 100K Applications Per Week

## Overview

An AI resume screening system ingests job applications at high throughput — in this case 100,000 per week — and uses a combination of structured extraction, semantic matching, and scoring models to help recruiters prioritize their pipeline. The system operates as two loosely coupled subsystems: an async batch processing pipeline that runs after each application submission, and a real-time recruiter-facing interface that surfaces ranked candidates, explainability details, and flags for EEOC compliance concerns. When a candidate submits a resume, it enters a durable message queue, gets parsed and structured by an LLM-based extraction step, scored against the target job description using a multi-factor matching model, checked for potential bias signals, and placed into either an auto-advance pool, a human-review queue, or a rejection pool depending on where the score lands relative to configured thresholds. Recruiters interact with ranked shortlists, see natural-language explanations for each score, and can push qualified candidates directly into an ATS like Greenhouse or Workday. The whole path from submission to scored result in the recruiter queue typically completes within 60–90 seconds.

---

## Requirements

### Functional

The system accepts resumes in any common format — PDF, DOCX, plain text — from a web upload form, ATS webhooks, or email parsing. It extracts structured data from each resume: work experience with dates and roles, education, skills, years of experience, certifications, and contact information. For each application it scores the candidate against the job description using semantic matching of the candidate's profile against the role's requirements, producing an overall score and dimension-level subscores covering technical skills match, experience level alignment, and education fit. Scores above a high-confidence threshold automatically advance candidates to recruiter review. Scores below a low-confidence threshold produce a rejection with an explainable, EEOC-safe reason. Scores in the middle band route to a human-review queue where a recruiter makes the final call. Recruiters can filter, sort, and search the shortlist, view the explanation behind each score, and push candidates into the ATS with one click. Admins can configure thresholds, adjust scoring dimension weights per job, and view aggregate pipeline statistics. The system integrates bidirectionally with ATS platforms — ingesting job descriptions from the ATS and pushing disposition decisions back.

### Non-Functional

The throughput target of 100,000 applications per week translates to roughly 600 per hour sustained, with spikes during deadline windows that can reach 5,000–10,000 per hour. The system handles this through horizontal scaling of worker processes driven by queue depth, not by pre-provisioning for peak. Scoring latency should be under 2 minutes from submission to scored result — fast enough to feel near-real-time without requiring synchronous LLM calls in the request path. Every scoring decision must carry a human-readable rationale for recruiter trust and legal defensibility under EEOC guidelines. Bias detection is not optional — it runs on every application and flags any case where legally protected attribute proxies (inferred race via name, gender, age via graduation year) may have influenced the score. The system must maintain an immutable audit trail of every decision for at least 7 years to meet recordkeeping requirements. Availability needs are moderate — the system is inherently async, so brief outages do not block recruiters; applications queue and process once the system recovers.

---

## High-Level Architecture

```
                        INGESTION PIPELINE

  Applications (web / ATS webhook / email)
              │
              ▼
        API Gateway
    (auth, dedup, enqueue)
              │
              ▼
        Message Queue
          (SQS/Kafka)
              │
              ▼
      Resume Parser Worker
    (extract structured data)
              │
              ▼
      Bias Signal Detector
    (flag protected attributes)
              │
              ▼
    Matching & Scoring Engine
   (embedding + scoring model)
              │
         ┌────┴────┐
         ▼         ▼
   Score Thresholds  Explainability
     (auto / review /  Generator
       reject tiers)
              │
              ▼
       Decision Writer
   (PostgreSQL + Audit Log)
              │
              ▼
    ATS Integration Layer
    (push status + metadata)


                      RECRUITER INTERFACE

  Recruiter (Web UI / ATS)
              │
              ▼
   Ranked Candidate Dashboard
   (shortlists / review queue)
              │
              ▼
     Candidate Detail View
    (score, explanation, resume)
              │
              ▼
     Action Layer
  (advance / reject / override)
              │
              ▼
     ATS Sync + Audit Write
```

---

## Key Components

**Resume Parser** handles the messy diversity of real-world resume formats. Candidates submit PDFs with complex layouts, DOCX files with tables and columns, scanned images, and occasionally plain text. Layout-aware extraction tools like Unstructured.io or Azure Document Intelligence handle the raw file-to-text step. Once clean text is available, an LLM (GPT-4o or a fine-tuned Llama variant) performs structured extraction using a JSON schema prompt — it pulls out work experience entries with dates, company, and role; education entries; a normalized skills list; total years of relevant experience; and certifications. The critical design choice here is extracting into a canonical schema before any downstream steps rather than passing raw resume text to the scoring model. Normalized structured data makes scoring consistent across all candidate formats and makes explainability straightforward — the score is derived from explicit named fields, not opaque similarity over free text.

**Bias Signal Detector** runs immediately after extraction and before scoring. Its job is to identify fields in the extracted data that could serve as proxies for protected attributes under EEOC law. Names can correlate with race and national origin. Graduation years can reveal approximate age. Certain institutions or addresses carry demographic correlations. The detector flags these fields and applies one of two mitigations depending on configuration: redaction mode strips the flagged fields before passing to the scoring model; warning mode keeps the fields but annotates the decision record with a bias-risk flag so human reviewers can scrutinize borderline cases more carefully. The detector running before the scoring model is the architectural guarantee that biased signals cannot influence the score without explicit oversight — this is more legally defensible than post-hoc fairness auditing.

**Matching and Scoring Engine** takes the structured candidate profile and the structured job description (parsed with the same extractor when the role is opened) and produces a multi-dimensional score. The primary approach uses dense embedding similarity — the candidate's skill summary, experience narrative, and qualifications are embedded and compared against embeddings of the job description's requirements sections. This semantic approach handles synonymy that keyword matching misses: "built REST APIs" and "developed web services" score similarly. On top of the embedding baseline, a learned ranking model trained on historical recruiter decisions adjusts scores using structural features: years of experience relative to requirements, education level match, presence of required certifications. The two signals combine via a weighted sum with configurable weights per job category.

**Explainability Generator** produces the human-readable rationale that accompanies every decision. It receives the candidate's structured profile, the job's requirements, and the score breakdown, and generates a plain-language explanation of why the score landed where it did. A rejection might read: "Candidate has 2 years of backend experience; the role requires 5+ years with production Kubernetes exposure, which was not present in the resume." An advance might read: "Strong match on required skills — Python, ML, distributed systems. Seven years of relevant experience exceeds the minimum. AWS certifications align with the tech stack." These explanations are generated by an LLM with a structured prompt that explicitly forbids referencing any protected attribute, even indirectly. The explanations are what recruiters read, what candidates may eventually see in adverse action notices, and what compliance auditors review — they must be factual, grounded in the extracted data, and free of discriminatory framing.

**Human Review Queue** holds borderline applications — those whose scores fall in a configured middle band, typically the 35th to 65th percentile of the score range. This is intentional: the system is calibrated to be confident at the tails and uncertain in the middle, routing genuinely ambiguous cases to human judgment rather than algorithmically deciding them. The queue UI shows the candidate's profile, the score, the dimension breakdown, and the explanation. Recruiter decisions are logged as human decision records, and override patterns (cases where the recruiter reverses an auto-advance or auto-reject) become training signal for improving the scoring model on the cases it genuinely struggles with.

**ATS Integration Layer** handles bidirectional sync with Applicant Tracking Systems. Inbound: job requisitions are pulled via API or webhook when a new role opens — the job description is parsed and embedded at that point. Outbound: when a recruiter makes a disposition decision, the result is written back to the ATS with the decision status and a reference to the explainability record. This keeps the ATS as the system of record for hiring workflow while the AI screening layer functions as an intelligence overlay — if the AI system is unavailable, the ATS still works independently.

---

## Data Flow

1. A candidate submits a resume via the web portal or via the ATS's application form, which webhooks to the ingestion API.
2. The API validates the submission, deduplicates (a candidate applying multiple times to the same role within a short window gets only one processed application), and enqueues a job to SQS with the application ID, S3 resume URL, and job ID.
3. A parser worker dequeues the job, downloads the file from S3, runs layout-aware extraction to get raw text, and sends the text to the LLM extraction service, which returns a structured JSON candidate profile.
4. The bias signal detector runs on the structured profile, flags any protected-attribute proxy fields, and applies the configured mitigation — redacting fields or annotating with a warning.
5. The job description embedding for the target role is fetched from the Redis cache. If not present, it is fetched from PostgreSQL, embedded, and written to Redis.
6. The scoring engine embeds the candidate profile, computes cosine similarities for each dimension against the job description embeddings, applies the learned ranking model adjustments, and produces an overall score and dimension subscores.
7. The score is compared against configured thresholds: above the advance threshold, below the reject threshold, or in between.
8. The explainability generator produces a plain-language rationale grounded in the candidate profile and job requirements, with a compliance check ensuring no protected attributes are referenced.
9. The decision record is written to PostgreSQL (profile, score, subscores, decision, explanation, bias flags, timestamps) and an immutable entry is appended to the audit log.
10. Auto-advance and auto-reject decisions are pushed to the ATS via the integration layer using the outbox pattern for reliable delivery. Human review cases appear in the recruiter queue with score and explanation pre-populated.
11. When a recruiter takes action, the decision is logged as a human record (possibly an override) and synced to the ATS.

---

## Workflow Orchestration

The ingestion pipeline is an async, multi-step workflow with branching logic and failure recovery requirements — which makes proper orchestration essential at this throughput. Silent failures, where a resume parses successfully but fails to score and is never retried, are a real business risk. Missing qualified candidates due to a dropped processing job is unacceptable.

At the infrastructure level, SQS with a dead letter queue provides the durability and retry mechanics automatically. If a worker crashes mid-processing, the message becomes visible again after the visibility timeout and another worker picks it up. Messages that fail after a configured number of attempts land in the DLQ for manual inspection. Kafka is the alternative if stronger ordering guarantees or exactly-once semantics are needed — for instance, if you want to guarantee that re-score events for a job update are processed after all in-flight initial scorings for that job complete.

Within each worker, the processing steps are orchestrated as a linear chain with per-step retry wrappers rather than a full DAG framework like Airflow. The parse → detect → score → explain → write sequence is simple enough that Prefect or Airflow would add infrastructure overhead without meaningful benefit at this scale. Celery with Redis as the broker is the self-hosted standard; SQS with ECS Fargate workers auto-scales with queue depth without any broker infrastructure to manage. A backfill job that re-queues applications stuck in "processing" status for over 10 minutes is an important operational safety net against partially-processed records.

---

## Database Design

Four distinct storage layers are needed here, each chosen for a specific access pattern. Using a single database for everything would create serious performance and compliance problems.

**Relational Database — PostgreSQL** is the primary operational store. It holds every record that needs transactional guarantees: the application record (candidate info, job ID, resume S3 reference, current status), the scoring record (overall score, dimension subscores, threshold decision), the decision record (human or automated, decision type, timestamp, actor), and the job description registry (job ID, ATS source ID, parsed requirements, embedding IDs). The relational model is the right fit because these are normalized records with foreign key relationships and the queries are structured and predictable: "show all applications for job X in human review, sorted by score descending" is a simple indexed query. Partitioning the applications table by created_at month keeps query performance predictable as the table grows into tens of millions of rows over time.

**Append-Only Audit Log — PostgreSQL with object store backup** deserves to be a separate concern even if the same PostgreSQL instance holds it. Every action that changes an application's state gets an immutable entry here. The audit trail must be tamper-proof and retained for 7 years for EEOC compliance. In PostgreSQL this is enforced by granting only INSERT — never UPDATE or DELETE — on the audit table. For belt-and-suspenders compliance, each audit entry is also written as a signed JSON record to an S3 bucket with object lock (WORM storage), so even a compromised database cannot silently alter history.

**Vector Database — Qdrant or pgvector** stores the embedding representations used for semantic matching. Two types of embeddings live here: job description requirement embeddings (pre-computed per dimension when the role is opened) and candidate profile embeddings (written once at scoring time, read once, then retained for re-scoring workflows). The job description embeddings are the more performance-critical set — they are read for every application to a given role and benefit from HNSW indexing. pgvector on the same PostgreSQL instance is a reasonable choice that avoids a separate operational component for teams whose vector workload stays under 5M vectors; Qdrant is the choice when dedicated HNSW performance becomes necessary.

**Redis** serves the hot-path caching layer: job description embeddings keyed by job ID so the scoring engine never re-fetches and re-embeds the same job for every application, rate limiting counters for ATS webhook ingestion, recruiter session state, and the Celery task broker queue if using Celery for orchestration. The job description embedding is the most valuable cache entry — a single job posting might receive thousands of applications, and caching its embedding avoids thousands of redundant embedding API calls per job. TTL is tied to job description update events: when a recruiter edits the requirements, the cache entry is invalidated and synchronously refreshed before the next application is scored.

---

## Caching Strategy

The highest-value cache in this system is the job description embedding cache. Each job description is embedded once per dimension when the role opens, and then every application to that role reuses those cached embeddings for scoring. Without this cache, a job receiving 10,000 applications would trigger 10,000 redundant embedding API calls for the same content. The cache key is the job ID plus a hash of the job description content to detect edits. TTL is indefinite until a job-updated event invalidates and refreshes the entry.

Candidate resume extraction results are cached at the content level — keyed by the S3 ETag or content hash of the uploaded file. If the same resume file is submitted again (a candidate re-applying, or a dedup scenario), the structured extraction result comes from cache rather than re-running the LLM call. This also pays off during re-scoring workflows: when a recruiter changes a job's dimension weights and triggers a re-score of existing applications, only the scoring step runs — extraction results come from cache at no LLM cost.

Rate limiting counters for the public ingestion API and ATS webhook endpoints are maintained in Redis with a token bucket pattern. Each endpoint has a per-source limit enforced via Redis atomic increment with TTL. A single ATS integration source is capped at 200 requests per minute. This prevents a malfunctioning ATS integration from flooding the processing queue with duplicate submissions during an incident.

Recruiter-facing shortlist data (the ranked list of candidates for a job) is cached with a short TTL of 30 seconds. The shortlist is a moderately expensive PostgreSQL query with scoring joins and ordering, and multiple recruiters may be refreshing the same job's pipeline simultaneously. A 30-second cache eliminates redundant queries without meaningfully staling the data for a fast-moving pipeline.

---

## Session Management

The recruiter-facing interface requires session management with careful attention to authorization scope. A recruiter at a company is typically permitted to view only their team's open requisitions — the session must carry both identity and the list of job IDs the recruiter is authorized to access.

When a recruiter authenticates via SSO, the identity provider issues an OIDC token. The API exchanges this for a short-lived JWT with a 60-minute TTL containing the user ID, email, and the list of authorized job IDs resolved at login time by querying the permissions store in PostgreSQL. Embedding the authorization scope in the JWT means downstream services enforce access control without a database lookup per request — the API trusts the JWT's claims and filters results accordingly.

Active recruiter sessions are tracked in Redis with a 30-minute sliding TTL. Each action in the UI resets the TTL so a recruiter actively working a pipeline never gets unexpectedly logged out. The Redis session record holds a minimal footprint — user ID, JWT reference, current job filter state — rather than full candidate data, which is fetched per-request from PostgreSQL. Persistent session records for audit purposes are written to PostgreSQL at login and logout and referenced in the audit log for any decision made during the session.

API servers are fully stateless. Any instance can handle any recruiter request because all session state lives in Redis and all authorization data lives in the JWT. There is no sticky routing requirement.

---

## Flow Diagrams

### Application Processing Pipeline

```mermaid
flowchart TD
    A([Candidate submits resume]) --> B[API Gateway\nAuth + dedup check\nEnqueue to SQS]
    B --> C{Duplicate\napplication?}
    C -->|Yes| D([Return 409 / skip processing])
    C -->|No| E[Enqueue job\nSQS with S3 resume URL + job_id]

    E --> F[Parser Worker dequeues]
    F --> G[Download resume from S3]
    G --> H{File type?}
    H -->|PDF - simple| I[PyMuPDF extraction]
    H -->|PDF - complex / scanned| J[Azure Document Intelligence]
    H -->|DOCX| K[Unstructured.io]

    I --> L[LLM Structured Extraction\nGPT-4o or fine-tuned model\nOutput: JSON candidate profile]
    J --> L
    K --> L

    L --> M{Extraction\nsucceeded?}
    M -->|Failed| N[Retry with backoff\nmax 3 attempts → DLQ]
    M -->|Success| O[Bias Signal Detector\nFlag protected-attribute proxies\nApply redaction or warning annotation]

    O --> P[Fetch job description embedding\nfrom Redis cache]
    P --> Q{Cache hit?}
    Q -->|Miss| R[Fetch JD from PostgreSQL\nEmbed with embedding model\nWrite to Redis cache]
    Q -->|Hit| S[Score candidate\nEmbedding similarity per dimension\n+ learned ranking model adjustments]
    R --> S

    S --> T[Compute overall score\n+ dimension subscores]
    T --> U{Score vs\nconfigured thresholds?}
    U -->|Above advance threshold| V[Auto-advance decision]
    U -->|Below reject threshold| W[Auto-reject decision]
    U -->|Between thresholds| X[Human review queue]

    V --> Y[Explainability Generator\nLLM produces plain-language rationale\nCompliance check: no protected attributes]
    W --> Y
    X --> Y

    Y --> Z[Write to PostgreSQL\napplication + score + decision + explanation]
    Z --> AA[Append to Audit Log\nimmutable entry + S3 WORM backup]
    AA --> AB{Decision type?}
    AB -->|Auto-advance or auto-reject| AC[Push to ATS via outbox pattern]
    AB -->|Human review| AD([Appears in recruiter review queue])
    AC --> AE([ATS updated\nPipeline proceeds])
```

---

### Human Review and Override Flow

```mermaid
flowchart TD
    A([Recruiter opens review queue]) --> B[GET /api/v1/jobs/:id/review-queue\nValidate JWT + check job in authorized scope]
    B --> C[Load paginated candidates\nPostgreSQL query: status=review\nfor this job_id ordered by score]
    C --> D([Recruiter views candidate:\nscore + explanation + resume preview])

    D --> E{Recruiter decision?}
    E -->|Advance| F[POST /api/v1/applications/:id/decision\nbody: advance + optional note]
    E -->|Reject| G[POST /api/v1/applications/:id/decision\nbody: reject + optional note]
    E -->|Override score| H[Recruiter enters adjusted score\n+ override reason required]

    F --> I[Write human decision to PostgreSQL\nAppend to audit log]
    G --> I
    H --> I

    I --> J{Was this an override\nof an auto-decision?}
    J -->|Yes| K[Log override record\noriginal score + new decision\nfor model retraining signal]
    J -->|No| L[Standard audit entry]

    K --> M[Write to ATS outbox\nfor reliable sync]
    L --> M
    M --> N([ATS sync worker pushes decision\nPipeline continues])
```

---

### Bias Detection Flow

```mermaid
flowchart TD
    A([Structured candidate profile\nfrom extraction]) --> B[Bias Signal Detector]
    B --> C{Protected attribute\nproxies detected?}

    C -->|Name → race / national origin proxy| D[Flag: name proxy]
    C -->|Graduation year → age proxy| E[Flag: age proxy]
    C -->|Address → demographic cluster| F[Flag: location proxy]
    C -->|No flags detected| G[Pass to scoring engine\nno modification]

    D --> H{Configured\nmitigation mode?}
    E --> H
    F --> H

    H -->|Redaction mode| I[Remove flagged fields\nfrom scoring input\nPass sanitized profile]
    H -->|Warning mode| J[Pass full profile\nAnnotate decision record\nwith bias risk flags]

    I --> K[Scoring engine\noperates on sanitized profile]
    J --> K

    K --> L[Explainability generator\nchecks output text for\nprotected attribute references]
    L --> M{Explanation references\nprotected attribute?}
    M -->|Yes| N[Regenerate explanation\nwith stricter constraint prompt]
    M -->|No| O[Append bias flags to audit log\nDecision record written with\nfull compliance annotation]
    N --> O
    O --> P([Proceed to decision write])
```

---

## API Design

The system exposes four API layers: the external recruiter-facing API, internal service APIs for pipeline components, a tool calling layer for LLM agents, and webhook endpoints for ATS event integration.

### External API (Recruiter-Facing)

All external endpoints require a JWT in `Authorization: Bearer`. Recruiters only see applications for jobs within their authorized scope, enforced by filtering on job IDs embedded in the JWT.

```
POST /api/v1/applications                     — submit a new application
Body:    { job_id, source: "web"|"ats"|"email" }
         + resume_file (multipart)
Returns: 202 Accepted, { application_id, status: "queued" }

GET  /api/v1/jobs/:id/shortlist               — ranked advance candidates
     ?page=1&limit=25&min_score=0.7
Returns: { candidates: [{ application_id, score, subscores, explanation, profile_summary }] }

GET  /api/v1/jobs/:id/review-queue            — borderline candidates for human review
Returns: { candidates: [...], total_pending }

GET  /api/v1/applications/:id                 — full candidate detail
Returns: { profile, score, subscores, explanation, bias_flags, decision, resume_url }

POST /api/v1/applications/:id/decision        — recruiter action
Body:    { decision: "advance"|"reject", note?, override_score? }
Returns: 200 OK, { decision_id, ats_sync_status }

GET  /api/v1/jobs/:id/analytics               — pipeline stats for a job
Returns: { total_received, auto_advanced, auto_rejected, in_review, avg_score, score_distribution }
```

### Internal Service APIs

These run inside the private network, authenticated via mTLS with short-lived service certificates. External traffic cannot reach these endpoints.

The extraction service accepts raw resume text and returns a structured candidate profile. Keeping this as a dedicated internal service lets the team swap the underlying model without touching the pipeline worker code.

```
POST /internal/v1/extract
Body:    { raw_text, schema_version: "v2" }
Returns: { profile: { experience: [...], education: [...], skills: [...] }, model_used, tokens_used }

POST /internal/v1/bias-check
Body:    { profile }
Returns: { flags: [{ field, proxy_type, severity }], mitigation: "redaction"|"warning"|"none", sanitized_profile }

POST /internal/v1/score
Body:    { application_id, profile, job_id }
Returns: { overall_score, subscores: { skills_match, experience_match, education_match }, decision: "advance"|"review"|"reject" }

POST /internal/v1/explain
Body:    { profile, job_requirements, score, subscores, decision }
Returns: { explanation, compliance_check: "pass"|"fail", flagged_phrases?: [...] }
```

### Tool Calling API (LLM Agent Layer)

When the extraction LLM needs to look up reference data — normalizing a job title to a canonical taxonomy or verifying a certification — it calls registered tools via the tool dispatch endpoint. The LLM emits structured tool calls; the agent runtime validates parameters and executes them.

```
GET  /internal/v1/tools                       — list tools with JSON schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {} }
Returns: { result, error?, execution_ms }
```

Registered tools include `normalize_job_title` (maps free-text titles to a canonical taxonomy for consistent scoring), `verify_certification` (checks whether a named credential is recognized), and `resolve_institution` (normalizes university names to canonical identifiers for fair education comparison across naming variants).

### MCP Server Routing

If the system exposes its capabilities to external LLM hosts via the Model Context Protocol, the same tool registry doubles as an MCP server. Recruiter productivity tools built on MCP-compatible hosts can query candidate pools, fetch shortlists, and submit decisions through the standard MCP interface.

```
GET  /mcp/v1/tools                            — tool discovery with schemas
POST /mcp/v1/tools/call
Body:    { name, arguments: {} }
Returns: { content: [{ type: "text", text: "..." }] }
```

### ATS Webhook Endpoints

```
POST /webhooks/ats/application-received       — ATS sends new application
Body:    { ats_application_id, job_id, resume_url, candidate_metadata }
Returns: 200 OK (enqueues processing job)

POST /webhooks/ats/job-updated                — job description created or changed
Body:    { job_id, event: "created"|"updated"|"closed" }
Returns: 200 OK (invalidates JD cache, triggers re-indexing)
```

---

## API Gateway & Load Balancing

Every inbound request — from the recruiter UI, from ATS webhook calls, from candidate resume submissions — passes through the API gateway before touching application logic. The gateway is the single enforcement point for authentication, routing, throttling, and observability.

JWT validation at the gateway extracts user ID and authorized job IDs from the token and forwards them as trusted headers to the API servers, which never re-validate. This centralization means signing key rotation or payload schema changes require a single-point change. Internal services use mTLS with short-lived certificates issued by an internal CA (HashiCorp Vault PKI) — service-to-service calls within the VPC are mutually authenticated at the TLS layer without application-level token overhead.

Routing at the gateway is clean: `/api/v1/*` routes to the recruiter-facing FastAPI cluster, `/webhooks/*` routes to the webhook handler service (which scales independently — it is I/O-light but needs to absorb ATS burst traffic during peak submission periods), and `/internal/v1/*` is blocked from the public internet with an IP allowlist. SSL/TLS terminates at the gateway with TLS 1.3 enforced. TLS session resumption tickets reduce handshake overhead on repeated ATS webhook calls from the same source. Certificate management uses AWS Certificate Manager for cloud deployments or Let's Encrypt with cert-manager for self-hosted Kubernetes.

Load balancing for the stateless API servers uses least-connections routing. Resume submission requests that trigger background jobs return quickly; shortlist fetch requests that join across large candidate sets take longer. Least-connections distributes work to actually-available instances rather than blindly round-robining into instances occupied by slow queries. Health checks every 10 seconds remove degraded instances within 30 seconds.

Throttling uses a token bucket in Redis. Webhook endpoints are capped at 200 requests per minute per ATS source — preventing a malfunctioning integration from flooding the processing queue. Recruiter-facing endpoints are capped at 60 requests per minute per user. LLM provider rate limits are handled at the internal extraction service with exponential backoff, a secondary provider fallback, and a SQS buffer to absorb traffic that exceeds provider limits.

Circuit breakers wrap every downstream dependency. If the LLM extraction API degrades, the circuit opens and applications queue without attempting failed calls — they process once the circuit closes. If the ATS integration layer degrades, decisions accumulate in the local outbox and are pushed when connectivity recovers. The recruiter shortlist endpoint serves cached data with a staleness timestamp rather than an error if the scoring service is unhealthy.

---

## Key Design Decisions & Trade-offs

**Async processing over synchronous scoring.** Making candidates wait for their score before receiving a confirmation would require sub-second LLM inference at high concurrency — expensive and brittle. The async queue approach decouples submission from scoring: candidates get immediate confirmation, scoring completes within 90 seconds in the background. Given typical recruiter review cadences — daily or twice daily — 90-second scoring latency is operationally imperceptible. The trade-off is that pipeline state requires polling or a push notification to the recruiter rather than being immediately consistent.

**Redaction-first bias mitigation over post-hoc fairness adjustment.** Some systems apply fairness constraints after scoring — adjusting scores to achieve demographic parity. This is legally risky because it explicitly uses protected attributes in the decision, which is what EEOC law prohibits. Removing protected-attribute proxies before the scoring model sees them is the legally defensible approach. The trade-off is that some contextual information is removed, but this is the appropriate trade-off for a system where compliance risk is high.

**Structured extraction over raw text retrieval.** Rather than treating resumes as RAG documents and retrieving relevant sections at scoring time, the system extracts into a canonical schema first. This makes scoring consistent — every candidate is evaluated on the same set of named dimensions — and makes explainability straightforward. The trade-off is that extraction quality is bounded by LLM parsing accuracy, and non-standard resume formats may extract imperfectly.

**Human review for the middle band.** Auto-deciding every application is more efficient but creates liability when the model is uncertain. Routing borderline cases to human judgment preserves the value of automation at the confident tails while ensuring genuinely ambiguous cases get proper attention. The threshold width is configurable per job, allowing recruiters to tune how much they trust the model for niche versus high-volume roles.

**ATS as system of record.** The AI screening layer is designed as an intelligence overlay, not a replacement for the ATS. Job descriptions flow in from the ATS; disposition decisions flow back. If the AI system is unavailable, the ATS still functions. This architectural deference to the ATS lowers adoption friction and reduces the blast radius of AI system failures.

**Immutable audit log with WORM backup.** Compliance with 7-year recordkeeping requirements demands that audit records cannot be altered or deleted by any means, including database access. The combination of a PostgreSQL append-only table and an S3 object-lock backup provides two independent immutable stores. The operational overhead is a simple write after each decision event — the compliance value is high.

---

## Failure Modes & Mitigations

**Extraction failure on unusual resume formats.** Resumes with heavy graphics, poor OCR quality from scanned images, or non-English text may fail structured extraction or produce a malformed profile. The mitigation is quality checks on the extraction output before passing to the scorer — if required fields are missing or confidence is low, the application routes to human review with an "extraction uncertain" flag rather than auto-rejecting a potentially qualified candidate.

**LLM provider outage creating queue backlog.** At 100K applications per week, an LLM outage quickly creates thousands of unprocessed applications. SQS provides durable buffering — applications do not drop, they queue. The mitigation is dual-provider configuration: fall back to a secondary provider automatically. Workers also apply exponential backoff and circuit breaking at the extraction client layer so they do not hammer an unavailable provider, allowing queue depth to grow at a controlled rate while the outage resolves.

**Score calibration drift over time.** The learned ranking model was trained on historical recruiter decisions, but preferences and role requirements change. A model trained six months ago may score candidates by outdated criteria. The leading indicator is the override rate — a rising fraction of AI decisions reversed by recruiters signals drift. Mitigation: continuously log override decisions as labeled feedback, run monthly retraining evaluation experiments, and alert when the override rate for a job category exceeds a threshold.

**Bias detector missing a new proxy signal.** New demographic proxy signals may emerge as resume conventions evolve. Mitigation: run quarterly bias audits on a sample of scored applications, measuring score distribution differences across demographic groups using candidate self-disclosed EEO survey data. Audit results inform updates to the bias detector's rules and classifier training data.

**ATS sync failure causing decision records to diverge.** If the ATS push fails after a local decision write, the two systems are out of sync. The outbox pattern prevents this: decisions are written to a local outbox table in the same PostgreSQL transaction as the decision record, and a sync worker polls the outbox and pushes to the ATS with retries. The decision is removed from the outbox only after the ATS confirms receipt.

---

## Scaling Considerations

The processing pipeline scales horizontally with queue depth — adding worker instances directly increases throughput. Auto-scaling groups driven by the SQS queue depth metric spin up additional workers during deadline-day spikes without manual intervention. The actual bottleneck is LLM API rate limits, not worker capacity. The mitigation is reserved capacity from the LLM provider, multi-provider routing, and optionally a locally-served fine-tuned extraction model that handles the structured extraction step at lower per-call cost while the frontier model is reserved for explanation generation where language quality matters more.

PostgreSQL handles the relational workload well into the tens of millions of application records, but requires thoughtful indexing from the start: composite indexes on `(job_id, status, score)` for recruiter queue queries, and monthly partitioning on `created_at` so queries against current applications do not scan years of history. PgBouncer connection pooling is essential — dozens of worker instances plus API servers can exhaust PostgreSQL's connection limit quickly without a pooler in front.

Redis scales via Redis Cluster as the job description cache and rate limiting counters grow. The job description cache is inherently small — hundreds of active jobs at any time — but the rate limiting counters scale linearly with the number of active ATS integration sources. Redis Cluster with three primary nodes provides comfortable headroom. The main Redis scaling concern at high load is the Celery broker (if used): large numbers of enqueued tasks can saturate a single Redis instance, making a separate broker Redis instance the right separation for high-throughput deployments.

The API servers are stateless and scale horizontally behind the load balancer without any state migration concerns. LLM inference cost grows linearly with throughput, making model routing — using a smaller, cheaper model for extraction and the frontier model only for explanation — the primary lever for keeping costs proportional to scale.

---

## Tech Stack

Python is the primary language for the backend. The AI/ML ecosystem — Unstructured.io, sentence-transformers, OpenAI SDK, the Anthropic SDK — is Python-first, and fighting that with another language creates unnecessary friction on the AI components. FastAPI handles the async API layer with concurrent in-flight requests without thread-per-request overhead, which matters because the API servers block on Redis, PostgreSQL, and LLM calls simultaneously for different requests.

For the worker tier, Celery with Redis as broker is the self-hosted standard; SQS with ECS Fargate workers is the cloud-native path with less operational overhead. At 100K applications per week the cost difference between these is not the deciding factor — operational simplicity usually is. GPT-4o handles extraction and explanation in cloud deployments. For organizations with GDPR or CCPA requirements that prohibit sending candidate resume content to third-party APIs, a fine-tuned Llama 3 or Mistral model served via vLLM on-premise is the compliant path at slightly lower extraction quality.

Qdrant handles vector storage for job description and profile embeddings. pgvector on PostgreSQL is the simpler alternative for deployments where the vector workload stays small. The recruiter dashboard frontend is Next.js — server-side rendering, good TypeScript support, and a mature ecosystem for data-heavy table and list UIs that recruiters work in all day.

---

## Cost Considerations

The dominant cost is LLM inference for extraction and explanation. Each application requires two LLM calls: extraction (1,000–3,000 input tokens of resume text) and explanation (800–1,200 tokens). At GPT-4o pricing, each application costs approximately $0.01–$0.03. At 100,000 applications per week that is $1,000–$3,000 per week in LLM costs. The most effective lever is routing extraction to a cheaper model — a fine-tuned GPT-4o mini or a self-hosted Llama model handles structured extraction at 5–10x lower cost per call. Reserve the frontier model for explanation generation where nuanced language quality has the most recruiter-visible impact.

Embedding costs are modest. Embedding a candidate profile costs a fraction of a cent, and job description embeddings are computed once and cached for all subsequent applications. At 100,000 applications per week, total embedding cost is under $50/week. Document parsing infrastructure for complex PDFs — Azure Document Intelligence or AWS Textract — adds meaningful cost for scanned resumes. A tiered approach that uses free text extraction first and falls back to expensive OCR only for files that fail text extraction keeps this proportional to actual need.

Storage costs are predictable. At 100K applications per week with average resume files of 200KB, S3 storage grows by roughly 20GB per week. Twelve months of resumes stored at $0.023/GB-month costs under $100/month. PostgreSQL on a managed RDS instance runs $200–$500/month depending on instance size and IOPS requirements. Redis on ElastiCache adds $50–$200/month. Total infrastructure cost with LLM optimization in place lands in the range of $5,000–$10,000 per month, with LLM inference being the primary variable.

---

## Monitoring & Observability

Pipeline throughput and latency are the most operationally critical metrics. Track SQS queue depth, the processing rate in applications per minute, and the end-to-end latency from submission to scored result. Alert when queue depth exceeds a 15-minute processing backlog — this indicates a worker capacity shortfall or upstream LLM API degradation. Track per-step latency: extraction time, scoring time, explanation time, ATS sync time. A spike in extraction latency is usually an LLM API slowdown; a spike in scoring time is often the vector store under memory pressure.

Scoring quality metrics catch model drift before it becomes a recruiter problem. Track the override rate — the fraction of AI decisions reversed by recruiters — broken down by job category and score band. Track the distribution of scores per job: a healthy distribution has spread across the range; a degenerate distribution where 90% of candidates score above 0.8 or below 0.2 suggests threshold misconfiguration or model drift. Alert when the override rate for any job category exceeds a configurable threshold, as this is the leading indicator that the model has drifted from recruiter preferences.

Bias monitoring is a compliance-critical metric layer that runs as a weekly batch report rather than real-time alerts. For each job with sufficient volume, compute score distribution differences across demographic groups using candidate self-disclosed EEO data. Flag jobs where distributions differ by more than a statistically significant margin. Retain these reports as evidence of ongoing fairness monitoring for compliance audits.

LLM cost per application should be tracked as a first-class metric. Budget alerts catch regressions where a prompt grew unexpectedly, a fallback to a more expensive model stayed active after the primary recovered, or a caching failure caused redundant re-extraction. Audit log completeness should be verified daily — a check that every application in "scored" or "decided" status has a corresponding audit log entry. Gaps are a compliance issue requiring immediate remediation.
