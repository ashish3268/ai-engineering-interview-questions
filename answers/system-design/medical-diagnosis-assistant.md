# Design a Medical Diagnosis Assistant Using AI

## Overview

A medical diagnosis assistant helps clinicians generate differential diagnoses, surface relevant clinical decision support rules, check for drug interactions, and suggest ICD-10 codes based on the patient's structured EHR data and the physician's narrative notes. The system never replaces physician judgment — it is a decision support tool that augments the clinical workflow with evidence-based suggestions, surfaced with explicit confidence scores and uncertainty quantification so the physician understands when the model is confident versus when it is speculating. A typical workflow looks like this: the physician opens a patient encounter in the EHR, the assistant pulls structured data via FHIR APIs (demographics, problem list, medications, labs, vitals), runs differential diagnosis generation using a clinical LLM, and returns a ranked list of candidate diagnoses with confidence intervals, supporting evidence drawn from the patient's record, relevant clinical decision support alerts, and drug interaction flags — all within the physician's existing EHR interface. Every suggestion is logged to an immutable audit trail, and the physician's accept/reject/modify decisions flow back as a feedback signal for continuous quality evaluation. HIPAA compliance is non-negotiable: all PHI is encrypted, access is logged, and the system is deployed in a HIPAA-eligible cloud infrastructure.

---

## Requirements

### Functional

The system connects to EHR systems via FHIR R4 APIs to pull structured patient data including demographics, active problem list, current medications, recent lab results, vitals, allergy list, and relevant clinical history. Given this context plus optionally a physician's free-text clinical note, it generates a ranked differential diagnosis list of 3–10 candidate conditions, each with a confidence score, key supporting evidence mapped back to specific data points in the patient record, and recommended next steps (additional labs, imaging, specialist referral). It checks all active medications against a drug interaction database and surfaces clinically significant interactions as prioritized alerts. It suggests ICD-10 diagnosis codes for the most likely diagnoses to support documentation and billing. A physician-in-the-loop design means every suggestion is explicitly marked as AI-generated, requires physician acknowledgment, and logs whether the physician accepted, rejected, or modified the suggestion. Clinical decision support rules (severity triggers, care pathway adherence checks, preventive care reminders) fire alongside differential generation. For cases where the model's confidence falls below a configurable threshold, the system flags them for mandatory physician review before any suggestion is surfaced in the workflow.

### Non-Functional

HIPAA compliance governs the entire system: PHI is encrypted in transit (TLS 1.3) and at rest (AES-256), access to patient data requires role-based authentication, every PHI access is logged to an immutable audit trail, and Business Associate Agreements cover every third-party service that processes patient data. The system must integrate with existing EHR workflows via SMART on FHIR for authentication and HL7 FHIR for data exchange, avoiding the need for physicians to context-switch to a separate tool. Latency must be low enough to fit within the clinical workflow — differential generation should complete within 5 seconds for a typical patient record. The audit trail must be tamper-proof and queryable for compliance and quality assurance. Model drift must be monitored continuously since the clinical value of the system depends on sustained accuracy, not just accuracy at launch.

---

## High-Level Architecture

```
                    EHR INTEGRATION LAYER

  EHR System (Epic, Cerner, etc.)
            │
            ▼
     FHIR R4 API Adapter
    (OAuth2 / SMART on FHIR)
            │
            ▼
     Patient Context Builder
  (normalize, enrich, structure)
            │
            ▼
     Patient Context Cache
         (Redis)


                    CLINICAL AI PIPELINE

  Patient Context + Physician Note
            │
            ▼
     Clinical Context Assembler
            │
       ┌────┴──────────────────┐
       ▼                       ▼
  Differential               Drug Interaction
  Diagnosis Engine           Checker
  (LLM + RAG)                (DB lookup + LLM)
       │                       │
       ▼                       ▼
  Confidence Scorer      ICD-10 Code Suggester
  + Uncertainty          (structured output)
  Quantification
       │
       ▼
  Clinical Decision
  Support Engine
  (rule evaluation)
            │
            ▼
  Response Assembler
  (audit log + format)
            │
            ▼
  Physician-in-the-Loop UI
  (EHR-embedded via SMART)


                    COMPLIANCE & AUDIT LAYER

  Every request → Immutable Audit Trail
                  (PostgreSQL append-only)
```

---

## Key Components

**FHIR R4 API Adapter** authenticates to the EHR system using SMART on FHIR OAuth2 — the industry-standard protocol for EHR app authorization. It fetches the patient's FHIR bundle: Patient, Condition (problem list), MedicationRequest, Observation (labs, vitals), AllergyIntolerance, DiagnosticReport, and Encounter resources. The adapter normalizes these into a clean internal representation, stripping FHIR's verbose envelope structure while preserving the clinical content and provenance. FHIR is used specifically because it is the regulatory standard for EHR interoperability — using proprietary EHR APIs would limit the system to a single EHR vendor.

**Patient Context Builder** enriches the raw FHIR data into a structured context document optimized for the LLM. This involves converting coded values (SNOMED codes, LOINC codes, RxNorm codes) into human-readable text, normalizing lab values against reference ranges with flagging for abnormal results, ordering the problem list by recency and relevance, and stripping historical data that is unlikely to be relevant to the current encounter (problems resolved more than 5 years ago, for example). The quality of this structured context directly determines the quality of the differential — garbage in, garbage out is especially true when the LLM is reasoning about clinical evidence.

**Differential Diagnosis Engine** is the core clinical AI pipeline. It takes the structured patient context plus the optional physician note and generates a differential diagnosis using a clinical LLM. The prompt is carefully engineered to produce structured output: a ranked list where each candidate includes the diagnosis name, ICD-10 code, confidence score, key supporting evidence mapped to specific data points from the patient record, and contraindications (patient data that argues against this diagnosis). Clinical-domain-specific retrieval augments the LLM with relevant clinical literature, guidelines, and case-based evidence to reduce hallucination and ground the response in evidence-based medicine.

**Confidence Scorer and Uncertainty Quantification** adds epistemic transparency to the differential. A raw LLM response with a differential diagnosis is not directly trustworthy as a confidence score — LLMs are notoriously miscalibrated. Instead, the system uses a combination of techniques: multiple sampling (run the differential 5 times with temperature > 0 and measure the variance in rankings), consistency checking (do different prompt formulations produce the same top diagnosis?), and a calibration model trained on historical cases where the ground truth diagnosis is known. When confidence is high (model consistently picks the same top diagnosis across multiple samples), this is surfaced clearly. When confidence is low (high variance across samples, conflicting evidence in the patient record), the system flags the case and reduces the prominence of AI suggestions in the UI, deferring more strongly to physician judgment.

**Drug Interaction Checker** queries a clinical drug interaction database (DrugBank, RxNorm + NDF-RT, or a commercial CDSS like First Databank) with the patient's complete medication list and flags interactions by severity: contraindicated, major, moderate, minor. For complex polypharmacy scenarios where multiple interactions compound each other, an LLM generates a plain-English clinical narrative explaining the interaction mechanism and clinical significance, which is more actionable than a list of raw interaction flags. The checker runs in parallel with differential generation so it does not add to the critical path latency.

**Clinical Decision Support Engine** evaluates a rule library against the patient context. Rules cover things like: "if patient has diabetes and no HbA1c in last 6 months, recommend order"; "if systolic BP > 180 and no recent cardiology note, escalate"; "if patient is on warfarin and INR is not recent, flag." Rules are stored as a structured rule library in PostgreSQL, managed by clinical informatics staff, and evaluated deterministically — they do not go through the LLM. This is intentional: high-stakes safety rules should be deterministic and auditable, not subject to LLM variability.

**Physician-in-the-Loop UI** is embedded directly in the EHR via SMART on FHIR's embedded app protocol, so the physician sees AI suggestions inside the clinical workflow without leaving the EHR. Every suggestion is visibly labeled as AI-generated. The physician must take an explicit action (accept, reject with reason, or modify) for each suggestion before it flows into the clinical record. These decisions are logged and feed back into quality evaluation pipelines.

---

## Data Flow

1. The physician opens a patient encounter in the EHR
2. The EHR launches the SMART on FHIR embedded app, passing the patient ID and encounter ID with an OAuth2 access token
3. The FHIR adapter fetches the patient's FHIR bundle from the EHR's FHIR server
4. The Patient Context Builder normalizes the FHIR data into a structured clinical context document
5. The context is cached in Redis keyed by patient ID and encounter ID with a 15-minute TTL (enough for the encounter duration without holding stale data)
6. The physician optionally types a clinical note or chief complaint into the assistant interface
7. The Clinical Context Assembler combines the structured patient context with the physician note
8. The Differential Diagnosis Engine and Drug Interaction Checker run in parallel
9. The Differential Diagnosis Engine calls the clinical LLM with the assembled context; confidence scoring runs via multiple sampling
10. The Drug Interaction Checker queries the interaction database and optionally calls the LLM for a narrative summary of significant interactions
11. The ICD-10 Code Suggester generates structured ICD-10 codes for the top 3 diagnoses via a separate structured output call
12. The Clinical Decision Support Engine evaluates the rule library against the patient context
13. The Response Assembler combines all outputs into a structured response and logs every component to the audit trail
14. The physician sees the differential, drug interaction alerts, CDS rules, and ICD-10 suggestions in the EHR-embedded UI
15. The physician accepts, rejects, or modifies each suggestion; each decision is logged to the audit trail and to the feedback database

---

## Workflow Orchestration

The clinical AI pipeline has two parallelism opportunities that matter for latency: the Differential Diagnosis Engine and Drug Interaction Checker can run in parallel (they both depend on the patient context but not on each other), and the ICD-10 Code Suggester can run as a second LLM call immediately after the top diagnosis is determined without waiting for the full differential to be ranked. Using Python's `asyncio` with `asyncio.gather` handles this parallelism cleanly — the FHIR fetch, cache check, and any pre-warm operations can also be parallelized at the start of the request.

For the multiple-sampling confidence estimation, the five differential generation calls can be fanned out in parallel and then aggregated. This adds meaningful confidence information at the cost of five times the LLM inference cost — for a safety-critical application this trade-off strongly favors accuracy over cost. The aggregation step runs after the parallel calls complete and computes variance in rankings, which feeds the confidence score surfaced to the physician.

Celery or a dedicated task queue handles asynchronous post-request work: writing to the audit trail, computing quality metrics, triggering feedback pipeline updates, and sending low-confidence flagging notifications. These must not be on the critical path — the physician cannot wait for audit writes before seeing the differential. But they must be guaranteed to complete eventually — the audit trail is non-optional for HIPAA compliance, so the async task queue must have at minimum one retry and dead-letter queue monitoring.

---

## Database Design

The system requires four distinct storage layers, driven by the different compliance, performance, and access pattern requirements of clinical AI.

**Clinical Knowledge Base — PostgreSQL + pgvector** stores the clinical literature, guidelines, and evidence base that RAG retrieval augments the LLM with. Each clinical knowledge document is chunked and embedded using a biomedical embedding model (BioMedBERT or PubMedBERT, which are significantly better than general-purpose models for clinical text). The vector store enables retrieval of clinically relevant evidence during differential generation — when the patient has an unusual lab pattern, the system retrieves relevant clinical guidelines and similar case patterns to ground the LLM's reasoning. PostgreSQL with pgvector is chosen here rather than a standalone vector database because the clinical knowledge base needs to be versioned and managed by clinical informatics staff, and the relational layer provides the governance controls (who approved this guideline, what version, what was the previous version) that a pure vector store does not provide.

**Patient Data Cache — Redis** holds the normalized patient context for the duration of an encounter. Patient FHIR data is fetched once per encounter and cached with a 15-minute TTL — long enough to serve multiple requests during the encounter (physician opening the assistant, rerunning with updated notes, checking drug interactions again) without redundant FHIR fetches. The cache is keyed by a hash of the patient ID, encounter ID, and the FHIR data version (based on the last-updated timestamp of the most recent resource). If any resource is updated during the encounter (a new lab result arrives), the cache key changes and the context is refetched. Importantly, PHI in Redis is encrypted at the application layer using AES-256 before being written — Redis at rest encryption alone is not sufficient for HIPAA compliance; the data must be encrypted before it reaches the cache.

**Audit Trail — PostgreSQL (append-only)** is the compliance backbone of the system. Every request, every AI suggestion surfaced to a physician, and every physician decision (accept/reject/modify) is written to an append-only audit log table. The table has an insert trigger that prevents updates and deletes at the database level. Audit records include: timestamp, physician user ID, patient ID (stored as a hash for the audit index, with full ID in an encrypted column), encounter ID, the exact prompt sent to the LLM, the exact response received (including confidence scores), the action taken by the physician, and the model version. This level of detail is required for post-hoc review of AI recommendations, regulatory audits, and malpractice review. The audit table is partitioned by month for query performance. For long-term retention, audit records older than 7 years are archived to an immutable storage service (AWS S3 with Object Lock or GCS with retention policies).

**Relational Database — PostgreSQL** stores the structured operational data: user accounts and roles (physicians, nurses, administrators), FHIR connection configurations per EHR system, clinical decision support rules (stored as structured JSON with a rule ID, version, clinical category, severity, and rule logic), drug interaction cache (to reduce redundant calls to the interaction database for common medication combinations), physician feedback on AI suggestions (with the full context needed for evaluation), and model evaluation results. The feedback table is particularly important — every physician decision with its context becomes a labeled training example for evaluating model quality over time.

---

## Caching Strategy

**Patient context cache (Redis, 15-minute TTL)** is the most impactful cache for latency. FHIR API calls to EHR systems can take 500ms–2 seconds depending on the EHR vendor and network. Caching the assembled patient context means that within a single encounter the first request pays the FHIR latency and all subsequent requests (additional queries, re-runs with updated notes) are served from cache. The 15-minute TTL balances freshness (lab results can arrive during an encounter) against latency. Cache invalidation is event-driven where possible — if the FHIR server supports change notifications, a webhook invalidates the cache when patient resources are updated.

**Drug interaction result cache (Redis, 24-hour TTL)** caches interaction check results for specific medication combinations. Drug interactions between a fixed set of medications do not change day-to-day; the same patient on the same medications will produce the same interaction result. Keying on a sorted hash of the medication list means the cache is medication-combination-specific, not patient-specific, which maximizes the hit rate. A 24-hour TTL ensures the interaction database can be updated (when a new interaction is discovered) and reflected in results within a day.

**Clinical knowledge retrieval cache (Redis, 1-hour TTL)** caches the retrieved clinical literature chunks for common clinical contexts. When the same or similar patient presentation appears (a common set of symptoms and lab patterns), the retrieved evidence is likely to be the same. Cosine similarity matching at a 0.93 threshold on the query embedding enables semantic cache hits across similar presentations. TTL is 1 hour to balance hit rate against the need to reflect newly added guidelines.

**ICD-10 suggestion cache (Redis, 7-day TTL)** caches the ICD-10 code suggestions for specific diagnosis names. ICD-10 codes are stable (updated annually, not daily), so the mapping from a diagnosis to its code can be cached aggressively. This eliminates a redundant LLM call for the structured output extraction when the same diagnosis appears repeatedly.

---

## Session Management

Session management in the medical diagnosis assistant operates under the strictest security constraints in the system because every session involves PHI access.

**Physician authentication** uses SMART on FHIR OAuth2, which delegates authentication to the EHR's identity provider. The physician logs into the EHR (their normal workflow) and the EHR issues a SMART on FHIR access token when the assistant app is launched. This token is short-lived (typically 1 hour) and scoped to the specific patient context. The assistant never manages physician passwords or credentials — it delegates entirely to the EHR's identity infrastructure, which is already HIPAA-compliant and managed by the hospital's IT team.

**Request authorization** checks happen on every request without exception. The JWT from the SMART on FHIR token is validated, the physician's role permissions are checked against a role-based access control table (physicians can view and act on suggestions; read-only roles can view audit logs; administrators can manage configuration), and the patient context access is validated against the EHR's authorization context in the token. A physician who is not the treating physician for a patient encounter is blocked from accessing that patient's context — this is enforced at the API layer before any PHI is fetched.

**PHI access logging** is part of the session lifecycle, not an afterthought. Every time the system accesses a patient's FHIR data, the access is logged immediately to the audit trail — before processing, not after — so that even if the request fails halfway through, the access is on record. This is a HIPAA requirement: covered entities must log all PHI access regardless of whether the access produced a result.

**Session expiry** follows the SMART on FHIR token lifetime. The assistant does not issue its own session tokens — it relies on the SMART token's expiry. When the token expires, the physician must re-authenticate through the EHR. The patient context cache TTL (15 minutes) is intentionally shorter than the token lifetime so cache entries expire on their own even if the physician leaves the encounter without formally closing it.

---

## Flow Diagrams

### Differential Diagnosis Pipeline

```mermaid
flowchart TD
    A([Physician opens encounter\nSMART on FHIR launch]) --> B[API Gateway\nValidate SMART on FHIR JWT\nExtract physician_id + patient_id]
    B --> C{Auth + RBAC valid?}
    C -->|No| D([Return 401 / 403])
    C -->|Yes| E[Log PHI access to audit trail\nIMMEDIATELY before any fetch]

    E --> F{Patient context\nin Redis cache?}
    F -->|Cache hit - context current| G[Load patient context from Redis]
    F -->|Cache miss or stale| H[Fetch FHIR bundle from EHR\nPatient + Conditions + Medications\n+ Labs + Vitals + Allergies]

    H --> I[Normalize FHIR to clinical context\nDecode SNOMED/LOINC/RxNorm\nFlag abnormal lab values]
    I --> J[Cache patient context in Redis\n15 min TTL - encrypted at app layer]
    G --> K[Assemble clinical prompt\nContext + physician note]
    J --> K

    K --> L[Run in parallel]
    L --> M[Differential Diagnosis Engine\nMultiple sampling - 5 calls\ntemperature > 0]
    L --> N[Drug Interaction Checker\nQuery interaction database\nConcurrent with differential]
    L --> O[Clinical Decision Support Rules\nDeterministic rule evaluation]

    M --> P[Aggregate 5 samples\nCompute ranking variance\nCalibrate confidence scores]

    P --> Q{Confidence level?}
    Q -->|High confidence\nlow variance across samples| R[Surface full differential\nto physician]
    Q -->|Low confidence\nhigh variance| S[Flag case for mandatory review\nReduce AI suggestion prominence\nSurface uncertainty explicitly]

    R --> T[ICD-10 Code Suggester\nStructured output call\nTop 3 diagnoses]
    S --> T

    N --> U{Drug interactions found?}
    U -->|Contraindicated or major| V[LLM: Generate interaction\nclinical narrative\nSurface as high-priority alert]
    U -->|Minor or none| W[Include in summary or suppress]
    V --> X[Assemble final response]
    W --> X

    O --> X
    T --> X

    X --> Y[Write full response to audit trail\nPrompt + response + model version\n+ confidence scores]
    Y --> Z[Physician-in-the-loop UI\nAll suggestions labeled AI-generated\nRequires explicit physician action]

    Z --> AA{Physician decision}
    AA -->|Accept suggestion| AB[Log: accepted\nUpdate feedback database]
    AA -->|Reject with reason| AC[Log: rejected + reason\nUpdate feedback database]
    AA -->|Modify and accept| AD[Log: modified + diff\nUpdate feedback database]

    AB --> AE([Suggestion flows to clinical record])
    AC --> AF([Suggestion dismissed])
    AD --> AE
```

---

### HIPAA Audit Trail and Model Drift Monitoring

```mermaid
flowchart TD
    A([Every API request]) --> B[Audit Writer Service\nAsync - not on critical path\nBut guaranteed delivery via queue]
    B --> C[Write to append-only audit log\nPostgreSQL - insert only\nNo updates allowed by trigger]

    C --> D[Audit fields stored:\nphysician_id + patient_id hash\nencounter_id + timestamp\nexact prompt sent to LLM\nexact response received\nconfidence scores\nmodel_version\nphysician action]

    D --> E{Audit record age}
    E -->|Less than 7 years| F[Stay in PostgreSQL\nPartitioned by month\nQueryable for compliance]
    E -->|Over 7 years| G[Archive to S3 with Object Lock\nImmutable - cannot be deleted\nCompliant with HIPAA retention]

    A --> H[Quality Evaluation Pipeline\nRuns nightly on past-day feedback]
    H --> I[Compute acceptance rate by\ndiagnosis category + model version\nphysician + patient population]

    I --> J{Model performance metrics}
    J -->|Acceptance rate drops\nbelow threshold| K[Alert: model drift detected\nPage clinical informatics team]
    J -->|Confidence calibration degrades| L[Alert: recalibration needed\nQueue calibration model retraining]
    J -->|Drug interaction miss rate rises| M[Alert: interaction DB may be stale\nTrigger interaction DB update check]
    J -->|Metrics stable| N[Log to dashboard\nNo action needed]

    K --> O[Incident review\nBlock model version if safety risk\nRollback to previous version]
    L --> P[Retrain calibration model\non recent labeled data]
    M --> Q[Refresh drug interaction DB\nFrom primary source e.g. FDB, DrugBank]
```

---

## API Design

The system exposes four API layers: the external SMART on FHIR-integrated API that the EHR launches, internal service APIs for the pipeline components, the tool calling API for clinical data lookup during generation, and the audit and admin APIs for compliance and management.

### 1. External API (EHR-Integrated, SMART on FHIR)

These are called by the EHR-embedded SMART app. All require a valid SMART on FHIR JWT in `Authorization: Bearer`. Every request is logged to the audit trail.

**Clinical Suggestions**

```
POST /api/v1/suggest/differential
Body:    { patient_id, encounter_id, physician_note?: "45yo male with..." }
Returns: {
  request_id,            — used to track audit trail entry
  differential: [{
    rank, diagnosis, icd10_code, confidence: 0.0–1.0,
    confidence_interval: { low, high },
    supporting_evidence: [{ data_point, value, relevance }],
    contradicting_evidence: [...],
    recommended_next_steps: [...]
  }],
  uncertainty_flag: bool,   — true if model confidence is low
  drug_interactions: [{
    drug_a, drug_b, severity: "contraindicated"|"major"|"moderate"|"minor",
    clinical_narrative
  }],
  cds_alerts: [{ rule_id, description, severity, action_required }],
  icd10_suggestions: [{ code, description, confidence }],
  model_version, latency_ms
}
```

**Physician Feedback**

```
POST /api/v1/feedback
Body:    { request_id, suggestion_type: "differential"|"drug_interaction"|"cds",
           suggestion_id, action: "accepted"|"rejected"|"modified",
           rejection_reason?: "incorrect_diagnosis"|"not_applicable"|"other",
           modified_value?: "..." }
Returns: { logged: true }
```

**Drug Interaction Check (standalone)**

```
POST /api/v1/check/drug-interactions
Body:    { patient_id, encounter_id, additional_medications?: [...] }
Returns: { interactions: [...], checked_medications: [...] }
```

### 2. Internal Service APIs

**Differential Engine**

```
POST /internal/v1/differential
Body:    { patient_context, physician_note, num_samples: 5 }
Returns: {
  raw_samples: [{ differential: [...] }],   — one per LLM sample
  aggregated: [{ diagnosis, confidence, variance, supporting_evidence }]
}
```

**ICD-10 Suggester**

```
POST /internal/v1/icd10/suggest
Body:    { diagnosis_text: "Type 2 Diabetes with peripheral neuropathy" }
Returns: { suggestions: [{ code: "E11.40", description: "...", confidence }] }
```

**Clinical Knowledge Retrieval**

```
POST /internal/v1/retrieve/clinical
Body:    { query_embedding, patient_context_summary, top_k: 10 }
Returns: { chunks: [{ text, source, guideline_id, last_updated, score }] }
```

### 3. Tool Calling API (Agent Layer)

During differential generation, the clinical LLM may emit tool calls for additional evidence lookup. The tool registry is queried once at startup.

```
GET  /internal/v1/tools                       — tool list + JSON schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, physician_id, patient_id, encounter_id }
Returns: { result, error?, execution_ms }
```

Registered tools: `lookup_clinical_guideline` (retrieve relevant clinical guidelines by condition), `get_lab_reference_range` (fetch normal ranges for a given lab test by patient demographics), `check_drug_dosing` (validate current medication doses against weight/renal function), `query_similar_cases` (retrieve de-identified similar cases from the knowledge base).

### MCP Server Routing

The tool layer is also exposed as an MCP server for EHR vendors and clinical decision support platforms that support the Model Context Protocol. `GET /mcp/v1/tools` returns the discovery manifest and `POST /mcp/v1/tools/call` dispatches to the internal tool execution layer. This allows third-party clinical AI platforms to integrate with the knowledge base without custom API integrations.

### Audit and Admin APIs

```
GET  /admin/v1/audit-log
Query:   { physician_id?, patient_id_hash?, date_range, action_type?, page }
Returns: { records: [...], total_count }   — PHI fields require elevated permissions

GET  /admin/v1/model-performance
Query:   { date_range, diagnosis_category? }
Returns: { acceptance_rate, rejection_rate, modification_rate, confidence_calibration }

PUT  /admin/v1/cds-rules/{rule_id}          — update clinical decision support rule
POST /admin/v1/cds-rules                    — create new CDS rule
GET  /admin/v1/model-versions               — list deployed model versions + performance
```

---

## API Gateway & Load Balancing

The API gateway enforces SMART on FHIR JWT validation on every request, extracting the physician ID, patient context, and scope claims and forwarding them as trusted headers. The gateway also validates that the patient ID in the request matches the patient context in the JWT — a check that prevents a physician from using a valid SMART token for one patient to query data for a different patient. This check must happen at the gateway before any PHI is touched.

SSL/TLS uses TLS 1.3 exclusively with a strict cipher suite (ECDHE + AES-256-GCM). TLS 1.2 is explicitly disabled. The HIPAA Security Rule requires encryption in transit; TLS 1.3 with strong ciphers satisfies this requirement and is faster than TLS 1.2 due to the single round-trip handshake. For internal service communication, mTLS is enforced — internal services exchange short-lived certificates (24-hour TTL) issued by HashiCorp Vault PKI. Istio at the mesh layer handles certificate rotation transparently. This ensures that even internal network traffic carrying PHI is encrypted and mutually authenticated.

Rate limiting uses a token bucket in Redis at both the per-physician level (30 differential requests per hour — a high limit unlikely to be hit in clinical practice) and at the system level to protect the LLM provider from burst traffic during shift-change hours when many physicians are opening encounters simultaneously. HIPAA does not specify rate limiting, but operational stability of a clinical decision support tool is itself a patient safety concern — a system that falls over during peak load is a safety issue.

Circuit breakers are configured with clinical-context fallback behavior. If the differential engine circuit opens, the system does not return an error — it returns a graceful degradation response: "AI suggestions temporarily unavailable, please rely on clinical judgment and standard references." If the drug interaction checker circuit opens, a static alert is surfaced: "Drug interaction checking is temporarily unavailable — please verify interactions manually." Clinical decision support rules (deterministic) run regardless of LLM availability since they are evaluated locally.

DDoS protection and anomalous access pattern detection are handled at the gateway layer. Attempts to enumerate patient records (rapidly iterating patient IDs), access patterns inconsistent with clinical workflow (accessing hundreds of patient records from a single account in minutes), and requests from IP addresses outside the health system's network range are flagged and escalated to the security team rather than just rate-limited.

---

## Key Design Decisions & Trade-offs

**Multiple sampling for confidence estimation over single-pass confidence scores.** LLMs are poorly calibrated — when asked to provide a confidence score for their own output, they tend to be overconfident. A single forward pass producing a self-reported "85% confidence" is not reliable. Running 5 samples with temperature > 0 and measuring the variance in rankings is a more honest signal of actual uncertainty. The cost is 5x the LLM inference spend per request. For a safety-critical clinical application, this trade-off clearly favors accuracy. The samples run in parallel so the latency cost is the cost of one sample plus network overhead, not 5x sequential calls.

**Physician-in-the-loop as a hard requirement, not a default.** It is technically possible to build a system that automatically codes ICD-10 diagnoses or places orders based on AI suggestions. This would be faster. But the regulatory environment (FDA classification of clinical decision support software), liability concerns, and the fundamental importance of physician judgment in clinical medicine all argue strongly for making physician confirmation mandatory for every AI action that affects the clinical record. The system is explicitly designed to augment physician reasoning, not replace it.

**Deterministic CDS rules vs. LLM for rule evaluation.** High-stakes safety rules (drug contraindications, critical lab value alerts, care pathway triggers) are implemented as deterministic rules evaluated against structured data rather than as LLM inference. This choice sacrifices flexibility for reliability — a rule is either triggered or it is not, and the trigger is auditable and testable. LLM-based rule evaluation would allow more nuanced natural-language rules but would introduce non-determinism and make auditing nearly impossible. Nuanced clinical reasoning is delegated to the LLM; safety rules are delegated to deterministic logic.

**PHI encrypted at the application layer before Redis.** Redis at-rest encryption alone is not sufficient for HIPAA compliance in a shared cloud environment. Application-layer encryption means that even if Redis access is compromised, the attacker gets encrypted blobs they cannot read without the application-layer keys. Per-patient encryption keys (derived from a master key + patient ID using HKDF) ensure that a compromised key for one patient does not expose all patients. The trade-off is operational complexity: key management needs to be handled carefully, and key rotation requires re-encrypting cached data.

**SMART on FHIR for auth vs. custom auth.** Building custom authentication for a healthcare application means building, maintaining, and auditing a custom auth system — and being responsible for its HIPAA compliance. Delegating authentication to the EHR's existing identity infrastructure via SMART on FHIR means the system inherits the EHR's compliance posture, integrates naturally into the clinical workflow (no separate login), and avoids the physician having to manage yet another set of credentials. The trade-off is a dependency on the EHR's SMART implementation quality, which varies across vendors.

**Biomedical embedding models over general-purpose models.** General-purpose embedding models like `text-embedding-3-small` are trained on general text and encode clinical concepts poorly — "MI" might not be strongly linked to "myocardial infarction" in the same way a clinical specialist embedding model would link them. BioMedBERT and PubMedBERT are trained on clinical and biomedical text and produce much better embeddings for clinical concepts. The trade-off is that these models are not available via an API (you run them locally), which adds infrastructure complexity but is the right call for clinical retrieval quality.

---

## Failure Modes & Mitigations

**LLM hallucinated diagnoses.** The LLM generates a plausible-sounding but incorrect diagnosis with high confidence. This is the most dangerous failure mode. Mitigations include: grounding every diagnosis with evidence mapped to specific patient data points (hallucinated diagnoses tend to not have grounding), multiple sampling to detect inconsistency, and the physician-in-the-loop review which is the final backstop. The system never silently inserts AI suggestions into the clinical record — physician confirmation is mandatory.

**Drug interaction database staleness.** A new drug interaction is discovered and published but the interaction database has not been updated. The checker misses the interaction. Mitigation: the drug interaction database is updated on a defined schedule (at minimum weekly), with an automated check against the primary source for critical updates. The system surfaces the database version and last-updated date alongside interaction results so physicians can judge staleness.

**FHIR API unavailability.** If the EHR's FHIR server is unavailable, the system cannot fetch patient data. Mitigation: the patient context cache provides a buffer for patients currently in encounter (their data was fetched at encounter start). For new encounters during a FHIR outage, the system gracefully degrades: the physician can still type a clinical note and receive a differential based on the note alone, without structured patient data. The response is clearly labeled "based on note only — structured patient data unavailable."

**Model drift from population shift.** The patient population's demographics, disease prevalence, and treatment patterns change over time. A model that was well-calibrated at launch may produce biased or miscalibrated suggestions for an evolving patient population. Mitigation: continuous monitoring of acceptance rate and calibration metrics per diagnosis category, physician specialty, and patient demographics, with automated alerts when drift is detected. The feedback database provides the labeled data needed to detect drift before it becomes a patient safety issue.

**PHI exposure through logs or error messages.** Debugging a complex clinical AI system generates extensive logs. If PHI appears in logs, it violates HIPAA and creates a breach. Mitigation: all log statements are reviewed to ensure PHI fields (patient ID, name, date of birth, diagnosis) are either excluded or replaced with non-identifying handles (a random encounter-scoped UUID rather than the actual patient ID). Error messages returned to clients are sanitized before transmission. A log scanning tool runs in CI to catch accidental PHI in log statements.

---

## Scaling Considerations

The differential generation pipeline is the primary scaling bottleneck because it runs 5 parallel LLM inference calls per request. Horizontal scaling of the API servers is straightforward (stateless). The real constraint is the LLM provider's token rate limit. At peak clinical hours (morning rounds, shift changes), many physicians are opening encounters simultaneously and triggering differential generation. A multi-provider routing strategy (primary provider plus at least one fallback) with load distributed between them based on current rate limit headroom is essential for production reliability at a multi-hospital health system.

The FHIR adapter layer can become a bottleneck if the EHR's FHIR server has strict per-application rate limits. Caching patient contexts aggressively (the 15-minute TTL) and batching FHIR resource fetches into a single bundle request rather than individual resource calls minimizes the number of FHIR API calls. For large health systems with millions of patient encounters per year, the FHIR layer may need to maintain a replicated cache of frequently accessed patient data rather than fetching from the EHR in real time.

The audit trail grows at roughly one record per AI interaction, which at high volume (tens of thousands of clinical encounters per day) accumulates quickly. Monthly partitioning keeps active queries fast. Archiving records older than 7 years to immutable cold storage automatically manages the PostgreSQL table size while meeting HIPAA retention requirements. The audit log is read-heavy (compliance queries, quality audits) but write-light (one insert per interaction), so a read replica handles audit query load without affecting the write path.

---

## Tech Stack

**Backend:** Python with FastAPI for the async API layer. The multiple-sampling parallel LLM calls and concurrent drug interaction checks are all async I/O-bound operations, making async Python the natural fit. Celery handles async post-request work (audit writes, quality metrics). The FHIR adapter uses the `fhirclient` Python library for SMART on FHIR authentication and FHIR resource handling.

**AI layer:** A clinical-specialized LLM for differential generation — either a fine-tuned version of GPT-4o on clinical data, a clinical-specific model (Med-PaLM 2, if accessible), or GPT-4o with a carefully engineered clinical reasoning system prompt and clinical RAG. For ICD-10 structured output, GPT-4o with JSON schema-enforced output. BioMedBERT or PubMedBERT for clinical knowledge retrieval embeddings. A small calibration model (scikit-learn logistic regression or a lightweight neural net) trained on physician feedback data for confidence calibration.

**EHR integration:** SMART on FHIR OAuth2 via `fhirclient`. HL7 FHIR R4 for all data exchange. The system integrates with Epic, Cerner, and MEDITECH via their FHIR servers without EHR-specific code in the application layer.

**Storage:** PostgreSQL for the audit trail, clinical decision support rules, and feedback data. Redis (encrypted) for patient context cache and drug interaction result cache. pgvector for the clinical knowledge base embeddings. All deployed in HIPAA-eligible cloud infrastructure (AWS with Business Associate Agreement).

**Compliance tools:** HashiCorp Vault for secrets management and the internal CA for mTLS certificates. AWS Macie or similar for automated PHI scanning in logs and storage. CloudTrail / equivalent for infrastructure-level audit logging.

---

## Cost Considerations

The multiple-sampling approach (5 LLM calls per differential request) is the single largest cost driver. A single differential with a full patient context might use 4,000–8,000 tokens of input and generate 500–1,000 tokens of output per sample. At GPT-4o pricing, 5 samples per request costs roughly $0.20–$0.40 per differential. At 10,000 clinical encounters per day, that is $2,000–$4,000/day in LLM costs. The primary cost levers are: routing straightforward cases (simple acute presentations with clear diagnosis) to a single sample rather than five, using GPT-4o mini for the ICD-10 structured output call (simpler task, 10x cheaper), and caching differential results for identical patient contexts within a short window.

The clinical knowledge base RAG retrieval adds embedding API costs that are modest compared to inference — embedding a query at `text-embedding-3-small` pricing adds a fraction of a cent per request. Running BioMedBERT locally for retrieval embeddings eliminates this cost entirely but requires maintaining a GPU-backed inference service.

Drug interaction database licensing is a significant non-LLM cost. Commercial databases (First Databank, Wolters Kluwer Gold Standard) run $50,000–$200,000/year for enterprise licensing. Open-source alternatives (RxNorm + NDF-RT, DrugBank academic) are free but require more validation work to meet clinical standards.

---

## Monitoring & Observability

**Clinical quality metrics** are the most important signals and the hardest to compute in real time. Track acceptance rate, rejection rate, and modification rate broken down by diagnosis category, model confidence band, physician specialty, and patient population. A model that is accepted 80% of the time for common presentations but only 30% of the time for complex multi-morbid patients is not failing — it is operating at different confidence levels in different contexts. Understanding these segments is what drives quality improvement.

**Confidence calibration tracking** measures whether the model's confidence scores are actually predictive of physician acceptance. A calibration curve that shows the model's 90% confidence suggestions are only accepted 60% of the time is a signal that the calibration model needs retraining on recent feedback data. This should be computed weekly and tracked over time.

**Audit trail completeness monitoring** verifies that every API request has a corresponding audit record. Any gap between request count (from API logs) and audit record count is a HIPAA compliance issue. An automated reconciliation job runs every 15 minutes comparing request logs to audit records and alerting on any discrepancy larger than the async processing window.

**FHIR integration health** tracks FHIR API latency and error rates per EHR system. EHR FHIR implementations have different performance characteristics and outage patterns. Per-EHR latency tracking makes it possible to detect EHR-specific degradation before it affects the physician experience. Cache hit rate per EHR is also tracked — a drop in hit rate may mean the cache TTL needs adjustment for that EHR's typical encounter duration.

**Model drift alerts** run nightly on the previous day's feedback. Alerts fire when acceptance rate drops more than 5 percentage points from the rolling 30-day baseline, when the variance across confidence bands widens significantly, or when a specific diagnosis category shows an anomalous spike in rejections. These alerts page the clinical informatics team rather than the engineering on-call team — interpreting a clinical AI quality regression requires clinical judgment, not just infrastructure debugging.
