# Design an AI System for Automated Code Migration

## Overview

An automated code migration system takes source code written in one language, framework, or API version and produces semantically equivalent code in a target language or version — with high enough confidence that a human reviewer can approve it rather than rewrite it from scratch. A typical request flows like this: the developer submits a repository along with a migration target (e.g., Python 2 to Python 3, Java 8 to Java 17, REST SDK v1 to v2), the system parses the source into an abstract syntax tree, runs static analysis to identify constructs that need transformation, calls an LLM with structured prompts for each translation unit, generates test scaffolding to validate behavioral equivalence, and packages the result as a pull request for human review. Complex cases — ambiguous semantics, large functions with many side effects, dependency conflicts — are flagged for human review rather than passed through automatically. The whole workflow integrates into CI/CD so migration happens incrementally, file by file, with a rollback path at every step.

---

## Requirements

### Functional

The system accepts a source repository, a source language or version, and a migration target. It produces semantically equivalent code in the target language, generates unit and integration tests for every migrated unit, creates human-readable migration reports that explain what changed and why, identifies migration blockers where automated translation is unsafe and routes them to human review, supports incremental migration so large codebases can move module by module without a flag day, integrates with CI/CD pipelines so migrated code is validated automatically before review, and tracks migration progress across a repository over time. Dependency compatibility resolution is part of the core functionality — if the source code depends on a library that has a different name or API shape in the target, the system maps those dependencies and updates import statements accordingly.

### Non-Functional

The system needs to handle repositories ranging from a few thousand lines to millions of lines. Latency for individual file migrations should be under 30 seconds for most files, fast enough to not block a developer's workflow. Bulk migration throughput for a 500,000-line codebase should complete within hours, not days, which requires heavily parallelizing the translation worker pool. Accuracy is the critical quality dimension: migrated code must preserve the original behavior, and any case where the system is uncertain must surface clearly rather than silently producing incorrect code. Security matters equally — source code is proprietary IP, and the system must support air-gapped or on-premise deployment for organizations that cannot route their code to external LLM APIs. Every migration action must produce a complete audit trail: who requested what migration, when, what the AI produced, and who approved it.

---

## High-Level Architecture

The system has three major pipelines that coordinate across a shared state store: the **analysis pipeline** (offline, per-repository) that builds a structural understanding of the codebase and dependency graph, the **translation pipeline** (parallel, per-translation-unit) that performs the AI-powered migration, and the **validation pipeline** (async) that runs generated tests and reports behavioral equivalence.

```
                        ANALYSIS PIPELINE

  Source Repository (Git)
            │
            ▼
      Repository Fetcher
     (clone / fetch diff)
            │
            ▼
       AST Parser
  (language-specific parser)
            │
        ┌───┴───────────┐
        ▼               ▼
  Dependency         Call Graph
   Resolver           Builder
        │               │
        └───────┬───────┘
                ▼
     Migration Plan Generator
      (order, batch, flag)
                │
                ▼
         Job Queue (SQS / Kafka)


                        TRANSLATION PIPELINE

  Job Queue
       │
       ▼
  Translation Worker Pool
  (parallel, N workers)
       │
   ┌───┴──────────────┐
   ▼                  ▼
 AST-guided         LLM Translation
 Transform          (per translation unit)
   │                  │
   └────────┬─────────┘
            ▼
     Test Generator
     (unit + regression)
            │
            ▼
      Output Packager
  (PR / diff / report)
            │
            ▼
      Human Review Queue


                        VALIDATION PIPELINE

  Generated Code + Tests
            │
            ▼
     CI/CD Runner
  (sandbox environment)
            │
        ┌───┴───┐
        ▼       ▼
     Tests   Static
      Run    Analysis
        │       │
        └───┬───┘
            ▼
    Equivalence Reporter
    (pass / fail / partial)
```

---

## Key Components

**Repository Fetcher** connects to Git hosting systems (GitHub, GitLab, Bitbucket) via their APIs or direct clone, and pulls the source tree. For large repositories it fetches incrementally — only files changed since the last migration run. It tracks which commit SHA was last processed so it produces accurate diffs rather than treating every file as new. The fetcher is also where data handling policy is enforced: it can run in an air-gapped environment where code never leaves the corporate network, routing to an on-premise LLM rather than a cloud API.

**AST Parser** is the foundation of the system. Rather than treating source code as text and asking the LLM to translate it string by string, the parser builds a structured abstract syntax tree that makes the code's semantics explicit. Pure text-based translation misses semantic structure — it can't reliably distinguish an identifier from a keyword, or understand that two syntactically different constructs are semantically equivalent. Language-specific parsers (tree-sitter for broad language coverage, Python's built-in ast module, TypeScript's compiler API) produce normalized ASTs that the system can reason over deterministically, before the LLM is ever involved. The AST is the source of truth for identifying what needs to change; the LLM handles expressing those changes correctly in the target language.

**Dependency Resolver** analyzes the import graph and maps each dependency to its equivalent in the target environment. This is one of the hardest parts of migration — a library in Python 2 may have been renamed, rewritten from scratch, or deprecated in Python 3. The resolver maintains a curated mapping database of known dependency translations (populated by the team and augmented by the LLM for less common packages) and flags unmapped dependencies as migration blockers that require human input. It also handles transitive dependencies — if a migrated package pulls in a different version of a transitive dependency that breaks another part of the codebase, the resolver surfaces that conflict before translation begins.

**Migration Plan Generator** takes the AST and dependency graph and produces an ordered migration plan. The ordering respects the call graph — leaf functions (those with no dependencies on other unmigrated code) migrate before their callers. This enables incremental migration: you can merge a set of migrated leaf functions while their callers remain in the source language, using thin compatibility shims where needed. The generator also categorizes each unit by estimated complexity: straightforward mechanical transformations (print statement syntax, range vs xrange, division semantics) batch differently from complex cases (threading models, async/await semantics, third-party API shape changes). Complex cases get flagged for human review before the LLM even attempts them.

**Translation Worker Pool** is where the AI-powered translation happens. Each worker picks a translation unit from the job queue, runs AST-guided transformation passes for constructs that can be handled deterministically (rather than burning LLM tokens on mechanical syntax changes), and calls the LLM for the semantically complex transformations that require understanding intent. The LLM prompt includes the source code with full AST context, the list of identified constructs that need changing, examples of how similar constructs are handled in the target language, and any dependency mapping notes. Workers run in parallel — a pool of 20–50 workers is typical for large migration jobs.

**Test Generator** creates behavioral equivalence tests for every migrated unit. For functions with well-defined inputs and outputs, it uses the LLM to generate input/output test cases based on the source code's behavior, then validates that the migrated code produces identical outputs. For more complex cases with side effects or external dependencies, it generates mock-based unit tests and flags that human-written integration tests are needed. The generated tests are not a substitute for the existing test suite — they are a safety net specifically for the migration, checking that the new code behaves like the old code.

**Human Review Queue** collects cases the system is not confident enough to auto-approve: functions that exceed a complexity threshold, cases where the LLM's confidence score is low, constructs with no known target-language equivalent, and any case where generated tests fail. Human reviewers see the source code, the proposed translation, a diff, the LLM's explanation of what changed, and the test results. They can approve, reject, or edit the translation before it flows into the pull request.

---

## Data Flow

1. A developer or CI trigger submits a migration job via the API: source repository URL, source language and version, target language and version, scope (whole repository or specific paths).
2. The Repository Fetcher clones the repo at the specified commit SHA and stores the source tree in object storage (S3).
3. The AST Parser runs over every file in scope, producing normalized ASTs stored in the migration database alongside metadata: file path, language, detected constructs, token count, and complexity score.
4. The Dependency Resolver reads the import graph, builds a dependency mapping report, flags unresolvable dependencies as blockers, and stores the resolved mappings.
5. The Migration Plan Generator reads the call graph, dependency mapping, and complexity scores to produce an ordered list of translation units, each with a difficulty category (simple / moderate / complex) and a list of prerequisite jobs. This plan is stored in PostgreSQL as a set of migration jobs.
6. Jobs are enqueued to the job queue in dependency order. The queue enforces that a job is not dequeued until all prerequisite jobs have completed successfully.
7. Each translation worker dequeues a job, fetches the source AST from the database, applies deterministic AST-guided transforms for mechanical changes, constructs an LLM prompt with the remaining translation task, calls the LLM, and stores the generated code and confidence scores.
8. The Test Generator runs over the newly generated code, produces test scaffolding, and enqueues a validation job.
9. The Validation Pipeline runs the generated tests in a sandboxed CI environment. Results — pass, fail, or partial — are stored back in the migration database.
10. Jobs that pass validation at or above the confidence threshold are packaged into a pull request against the target branch. Jobs below the threshold move to the Human Review Queue.
11. Human reviewers approve, reject, or edit translations in the review UI. Approved translations are merged into the pull request.
12. The pull request runs the full existing CI test suite. Failures are reported back to the migration job with specifics.

---

## Workflow Orchestration

The migration pipeline has fundamentally different orchestration needs at its two layers. The outer layer — repository analysis, plan generation, and job scheduling — is a classic DAG-based batch workflow that needs to respect dependency ordering across potentially thousands of translation units. Prefect or Airflow handle the dependency-respecting job scheduling, retry policies (LLM calls fail transiently), parallel fan-out across the worker pool, and visibility into which jobs are in flight, completed, or blocked. For AWS-native deployments, Step Functions provides the same guarantees with less operational overhead.

The inner layer — each individual translation job — is where the AI orchestration happens. Each worker runs a mini-pipeline: fetch AST context, apply deterministic transforms, build prompt, call LLM, parse structured output, generate tests, store results. This inner loop doesn't need heavy orchestration tooling — it's a function with a well-defined input and output. What it needs is robust error handling: LLM calls that time out, produce malformed JSON, or return code that fails to parse in the target language all need to be caught, logged, and retried with modified prompts before falling back to the human review queue. The system uses structured outputs (JSON mode or function calling) with the LLM to get reliably parseable translations rather than raw text.

The validation pipeline is asynchronous and decoupled from translation. Translation workers don't wait for tests to run — they write generated code, enqueue a validation job, and move on. This parallelism is essential for throughput: a large codebase might produce thousands of translation units, and waiting for each one's tests to pass before proceeding would make bulk migrations impractically slow. Validation results write back to the migration database and trigger the review or packaging step independently.

---

## Database Design

The system needs four storage layers, each serving a distinct purpose that justifies the choice of database type.

**Relational Database — PostgreSQL** is the source of truth for all structured migration state: migration jobs (source file, target file, status, complexity category, LLM confidence score, created_at, completed_at), the dependency graph between jobs (which jobs must complete before a given job can start), the migration plan itself, human review decisions with reviewer ID and timestamp, and the overall migration run metadata. This data is highly relational — jobs reference files, files reference repositories, reviews reference jobs, and ordering constraints form a DAG stored as edges between job records. PostgreSQL's foreign key relationships, ACID transactions (critical when marking jobs complete and unblocking their dependents atomically), and rich querying over job state make it the right fit. Indexed lookups by status, dependency resolution queries, and reliable concurrent writes are exactly what a relational database excels at.

**Object Storage — S3 or GCS** holds the large binary artifacts: source code files, generated code files, ASTs (which can be large JSON blobs), test files, and migration reports. These objects are not queried — they are fetched by key when a worker or reviewer needs them. Keeping large binary payloads out of the relational database keeps PostgreSQL fast and avoids row size issues. Everything in object storage is referenced from PostgreSQL by its storage key, so the relational database remains the consistent index.

**NoSQL Document Store — MongoDB or DynamoDB** stores the per-file translation artifacts that don't fit well into a relational schema: LLM prompts with full context, raw LLM responses, multiple translation candidates when the system generates alternatives, test case input/output pairs, and the migration explanation text shown to human reviewers. These documents have variable structure depending on the translation type and are accessed by job ID — no joins needed. The dependency mapping database also lives here: each package maps to a variable-length array of target-environment alternatives with notes, confidence scores, and known issues — a schema that would be awkward in a relational model.

**Cache — Redis** serves the hot path for active migration runs: the current job queue state (which workers are active, which jobs are in flight, which are blocked), LLM response cache for identical or structurally similar translation units (when a large codebase has many similar utility functions, caching saves significant cost), and worker heartbeats so the orchestrator can detect crashed workers and re-enqueue their jobs. Redis's atomic operations are essential here — incrementing a completion counter and checking whether all prerequisites for a dependent job are met needs to be atomic to avoid race conditions in a parallel worker pool.

---

## Caching Strategy

The most impactful cache in this system is the **LLM translation cache in Redis**, and it works differently from a typical semantic cache because the inputs are code rather than natural language. Two functions that look different but are semantically identical — same AST structure, different variable names — shouldn't necessarily get the same cached translation (variable naming matters in the output). The cache key is a hash of the normalized AST with identifiers replaced by canonical placeholders. On a cache hit, the system substitutes the actual identifier names back into the cached translation template. This approach achieves hit rates of 20–40% in large codebases with many similar utility functions, saving both time and LLM cost.

**Dependency resolution cache** is a second important layer. The resolver queries package registries (PyPI, npm, Maven) to check whether target-language equivalents of source packages exist. These lookups are slow, and the answers are stable — a package's compatibility status doesn't change minute to minute. Redis caches resolution results with a 24-hour TTL, so bulk migrations over many repositories don't hammer the registry APIs.

**AST parse cache** handles retried translation jobs. Re-parsing a file's AST is deterministic and expensive for large files, so the parse result is cached in Redis (keyed by file path and content hash) for the duration of the migration run. TTL is set to the expected run duration plus a buffer. This is an in-run optimization rather than a cross-run one since code content can legitimately change between runs.

What the system explicitly does not cache is validation results. Generated code must be re-tested every time the translation changes, and caching test outcomes from a previous translation attempt would give false confidence. The validation pipeline always runs fresh against the current generated output.

---

## Session Management

Migration sessions in this system are long-lived — a run over a large repository can take hours or days — which makes them fundamentally different from the typical sub-minute user session in a web application. All durable state lives in PostgreSQL, and Redis holds only the ephemeral runtime state for active jobs.

When a migration run is created via the API, the system generates a run UUID and writes a run record to PostgreSQL with the requester's user ID, start time, configuration, and status. The JWT the developer used to authenticate is validated at the API gateway; subsequent worker actions within the run are authenticated by the run UUID and an internal service token, not the user's JWT (which may expire long before the run completes). The run UUID is the session identifier for everything downstream.

Human reviewers accessing the review queue authenticate with their own JWTs. The review UI shows only migration jobs for the current run that are in the human-review status. Reviewer actions — approve, reject, edit — are written to PostgreSQL with the reviewer's user ID and timestamp, creating an audit trail of every human decision in the migration. Because review sessions are short (a reviewer typically spends 10–20 minutes on a batch of flagged files), standard JWT-based sessions with a 60-minute lifetime and refresh tokens work well, managed by the API gateway.

Long-running migration jobs also need failure recovery. If the orchestration service restarts mid-run, the system recovers by reading all in-progress jobs from PostgreSQL (jobs in running or queued status), checking which workers are still alive via their Redis heartbeats, and re-enqueueing any jobs whose workers are gone. The run resumes without human intervention and without restarting work that was already completed.

---

## Flow Diagrams

### Translation Pipeline — Per Translation Unit

```mermaid
flowchart TD
    A([Worker dequeues job]) --> B[Fetch source AST\nfrom database]
    B --> C[Apply deterministic\nAST transforms\ne.g. print syntax, range, division]
    C --> D{Remaining\ncomplexity?}
    D -->|Trivial - no LLM needed| E[Generate code\ndirectly from AST]
    D -->|Non-trivial| F[Build LLM prompt\nAST context + dependency map\n+ target language examples]

    F --> G{Translation cache hit?\nhash of normalized AST}
    G -->|Hit| H[Apply cached translation\nwith identifier substitution]
    G -->|Miss| I[Call LLM\nStructured output / JSON mode\nwith confidence score]

    I --> J{LLM response valid?}
    J -->|Parse error / malformed| K[Retry with\ncleaner prompt\nmax 2 retries]
    K --> J
    J -->|Still failing| L[Flag for human review\nstore raw LLM output]
    J -->|Valid| M[Parse generated code\nrun target language AST validation]

    M --> N{Generated code\nparses cleanly?}
    N -->|Syntax error| O[Retry with\nerror context appended\nto prompt]
    O --> M
    N -->|Fails after retries| L
    N -->|Passes| P[Store translation in S3\nStore to cache in Redis]

    E --> P
    H --> P

    P --> Q[Generate test cases\nLLM: input/output pairs\nbased on source semantics]
    Q --> R[Write tests to S3\nEnqueue validation job]
    R --> S{LLM confidence score}
    S -->|High >= 0.85| T[Mark as auto-approve candidate]
    S -->|Medium 0.6 to 0.85| U[Mark as needs human review\nLow confidence flag]
    S -->|Low < 0.6| L

    L --> V([Job enters human review queue])
    T --> W([Package into PR candidate])
    U --> V
```

---

### Validation Pipeline

```mermaid
flowchart TD
    A([Validation job dequeued]) --> B[Fetch generated code\nfrom S3]
    B --> C[Fetch generated tests\nfrom S3]
    C --> D[Spin up sandbox\nCI environment\ntarget language runtime]

    D --> E[Install dependencies\nfrom resolved dependency map]
    E --> F{Dependencies\ninstall cleanly?}
    F -->|Dependency conflict| G[Log conflict details\nFlag as dependency blocker]
    G --> H([Human review: dependency resolution])

    F -->|Success| I[Run generated tests]
    I --> J{All tests pass?}
    J -->|Pass| K[Run static analysis\nlint + type check]
    K --> L{Static analysis clean?}
    L -->|Warnings only| M[Record warnings\nMark passed with notes]
    L -->|Errors| N[Append errors\nto human review context]
    N --> O([Job enters human review queue])
    L -->|Clean| P[Mark job as validated]

    J -->|Some tests fail| Q[Capture failure output\nFeed back to LLM\nfor targeted fix]
    Q --> R[LLM generates\ncorrected code]
    R --> S{Retry count < 2?}
    S -->|Yes| I
    S -->|No| O

    M --> P
    P --> T{All jobs in batch validated?}
    T -->|No| U([Continue waiting])
    T -->|Yes| V[Package pull request\nwith migration report]
    V --> W([PR created against target branch])
```

---

### Human Review Workflow

```mermaid
flowchart TD
    A([Reviewer opens review queue]) --> B[Load flagged jobs\nfor this migration run\npaginated by status]
    B --> C[Display side by side:\nSource + Generated code\n+ Diff + LLM explanation\n+ Test results]
    C --> D{Reviewer decision}

    D -->|Approve as-is| E[Mark job approved\nRecord reviewer_id + timestamp\nPostgreSQL audit log]
    D -->|Edit and approve| F[Reviewer edits code\nin Monaco editor]
    F --> G[Re-run validation\nin sandbox]
    G --> H{Validation passes?}
    H -->|Yes| E
    H -->|No| I[Show new failure\nallow further editing]
    I --> D
    D -->|Reject| J[Mark job rejected\nRecord rejection reason]
    J --> K{Mark as\nmigration blocker?}
    K -->|Yes| L([File excluded from PR\nBlocker report generated])
    K -->|No| M([Re-queue for different approach])

    E --> N{All jobs in batch resolved?}
    N -->|No| B
    N -->|Yes| O([Merge approved jobs into PR])
```

---

## API Design

The system exposes four API layers: the external developer-facing API, internal service APIs for the worker pipeline, a CI/CD integration API for automated triggers, and a webhook system for async event notifications.

### 1. External API (Developer-Facing)

All external endpoints require a JWT in `Authorization: Bearer`. Rate limited per user and per organization at the gateway.

**Migration Runs**

```
POST /api/v1/migrations
Body:    {
  repository_url, source_branch, target_branch,
  source_language, source_version,
  target_language, target_version,
  scope: { paths?: [...], exclude_paths?: [...] },
  options: { auto_approve_threshold: 0.85, max_parallel_workers: 20 }
}
Returns: { migration_id, status: "initializing", estimated_files }

GET  /api/v1/migrations/{id}                 — run status, progress, metrics
GET  /api/v1/migrations/{id}/plan            — ordered migration plan with complexity breakdown
GET  /api/v1/migrations/{id}/jobs            — paginated list of translation jobs + statuses
GET  /api/v1/migrations/{id}/report          — full migration report (JSON or PDF)
POST /api/v1/migrations/{id}/cancel          — cancel in-progress run
```

**Review Queue**

```
GET  /api/v1/migrations/{id}/review          — flagged jobs awaiting human review (paginated)
POST /api/v1/migrations/{id}/jobs/{job_id}/approve
Body:    { edited_code?: "..." }             — empty body = approve as-is

POST /api/v1/migrations/{id}/jobs/{job_id}/reject
Body:    { reason, mark_as_blocker: bool }
```

**Pull Requests**

```
POST /api/v1/migrations/{id}/pr             — package approved jobs into a PR
Returns: { pr_url, files_changed, jobs_included, blockers_excluded }
```

### 2. Internal Service APIs

These run inside the private network, authenticated via service-to-service tokens. Each is independently scalable.

**AST Service**

```
POST /internal/v1/ast/parse
Body:    { file_path, content, language }
Returns: { ast_json, constructs_detected: [...], token_count, complexity_score }

POST /internal/v1/ast/transform
Body:    { ast_json, transforms: ["print_to_function", "range_rename", ...] }
Returns: { transformed_ast, changes_applied: [...] }
```

**Translation Service**

```
POST /internal/v1/translate
Body:    { job_id, source_ast, dependency_map, target_language, options }
Returns: { generated_code, confidence_score, explanation, model_used, latency_ms }
```

**Dependency Resolver Service**

```
POST /internal/v1/dependencies/resolve
Body:    { packages: [{ name, version }], source_ecosystem, target_ecosystem }
Returns: {
  resolved: [{ source_package, target_package, confidence, notes }],
  unresolved: [{ package, reason }]
}
```

**Test Generator Service**

```
POST /internal/v1/tests/generate
Body:    { job_id, source_code, generated_code, language }
Returns: { test_file_content, test_cases_count, coverage_estimate }
```

### 3. CI/CD Integration API

Designed to be called from GitHub Actions, GitLab CI, or Jenkins.

```
POST /api/v1/ci/trigger
Body:    { repository, commit_sha, migration_config_path: ".migration.yaml" }
Returns: { migration_id, status_url }

GET  /api/v1/ci/status/{migration_id}
Returns: { status, pass_rate, blocker_count, pr_url? }
-- Returns non-200 if migration has blockers, allowing CI to gate the pipeline
```

### 4. MCP Server Routing

The translation tools are exposed as an MCP server for integration with AI-capable IDEs (Cursor, VS Code, Claude Desktop), allowing developers to trigger targeted migrations for individual files or functions directly from their editor without running a full migration job.

```
GET  /mcp/v1/tools                           — tool discovery
POST /mcp/v1/tools/call
  name: "migrate_function"
  arguments: { source_code, source_language, target_language, context? }
  Returns: { content: [{ type: "text", text: "...generated code and explanation..." }] }

  name: "explain_migration"
  arguments: { source_code, generated_code }
  Returns: { content: [{ type: "text", text: "...semantic change explanation..." }] }
```

The MCP router translates MCP protocol calls into internal translation service calls, keeping the internal API unaware of the MCP protocol. Any MCP-compatible client can discover and invoke translation capabilities by pointing at `/mcp/v1/tools`.

---

## API Gateway & Load Balancing

Every inbound request passes through the API gateway before reaching any application service. For a code migration system, the gateway carries a particularly important role because the payloads are large (source code files), the requests are long-running (migration runs take minutes to hours), and the endpoints have very different security profiles (the external developer API versus the CI/CD integration endpoint).

The gateway validates JWTs on every external request, extracts `user_id` and `org_id` from the token payload, and forwards them as trusted headers to application servers. Internal service APIs are blocked at the gateway from any public-facing route — they are reachable only from within the private VPC, authenticated via service-to-service tokens with short TTLs issued by the internal auth service. The CI/CD integration API uses API key authentication (a long-lived key issued per integration) rather than JWTs, since CI systems can't perform OAuth flows. API keys are validated at the gateway and translated to `org_id` and `service_identity` headers before forwarding. Large file uploads bypass the standard API gateway payload limit via pre-signed S3 URLs — the developer's client uploads directly to S3, and the migration job record in PostgreSQL references the S3 key rather than sending raw code through the gateway.

**Throttling** uses a token bucket per organization in Redis: 10 concurrent migration runs per organization (to prevent one team from monopolizing the worker pool), and 100 API requests per minute per user for status polling and review actions. LLM translation calls at the worker level have their own throttle tied to the provider's rate limits — workers back off with exponential jitter when provider rate limits are hit rather than crashing or dropping jobs.

**Circuit breakers** wrap every external dependency. The LLM provider circuit breaker is the most critical: if it opens (error rate exceeds 20% over a 60-second window), in-flight translation workers pause their LLM calls and wait rather than failing their jobs. This is different from a typical web request where you'd fail fast and return an error — in a migration pipeline, waiting and retrying is preferable to marking thousands of jobs as failed during a transient provider outage. The dependency resolution circuit breaker is less critical: if package registry APIs are unavailable, the resolver falls back to its cached resolution database.

**SSL/TLS** terminates at the gateway with TLS 1.3 enforced. TLS 1.3's single-round-trip handshake is important for CI/CD systems that frequently open fresh connections without session resumption. TLS session tickets with a 24-hour validity window allow repeated CI runs within a day to skip the handshake overhead. Internal services communicate over mTLS enforced by the service mesh (Istio), with short-lived certificates (48-hour TTL) issued by an internal CA (HashiCorp Vault PKI). Certificate expiry monitoring alerts at 30, 14, and 7 days for all external-facing certificates; the HSTS header is set on all responses with a one-year max-age.

---

## Key Design Decisions & Trade-offs

**AST-guided translation rather than pure text translation.** The system could be simpler if it sent raw source code to the LLM and asked for a translation. In practice this produces worse results — the LLM loses track of structure in large files, makes inconsistent decisions about identifier mapping, and sometimes produces syntactically incorrect output in the target language. By parsing to an AST first and applying deterministic transforms for mechanical changes, we constrain the LLM's job to only the genuinely ambiguous transformations. This significantly improves output quality at the cost of maintaining language-specific parsers for every supported source language. The trade-off is worth it: tree-sitter covers most languages with mature grammars, and the quality improvement for large or complex files is substantial.

**Incremental migration over flag-day migration.** An alternative design would migrate the entire repository atomically and produce one massive PR. This is simpler to implement but creates enormous risk: a single regression in any part of the codebase blocks the entire migration, and the PR is too large for any human to meaningfully review. The incremental approach — migrating leaf functions first, using compatibility shims to allow mixed codebases during the transition — is harder to orchestrate but dramatically reduces risk. It also lets teams integrate migration with their normal development workflow rather than freezing the codebase during a migration window.

**Human review queue for complex cases rather than full automation.** It's tempting to build a fully autonomous migration system. In practice, code migration is not a task where "good enough" is acceptable — incorrect code that passes tests in CI but has subtle behavioral differences in production causes serious bugs. The right design keeps humans in the loop for complex cases and frames the AI's role as dramatically accelerating review rather than replacing it. The confidence score threshold for auto-approval is configurable per organization — teams with strong test coverage might raise it; teams migrating safety-critical code should lower it.

**Test generation as part of the migration output.** Some systems produce only translated code and leave validation entirely to the existing test suite. Existing tests are necessary but not sufficient — they test designed functionality, not behavioral equivalence under the specific semantic changes the migration introduced. Generating purpose-built equivalence tests (even imperfect ones) catches regressions that would otherwise slip through. The generated tests are migration-specific safety checks that can be deleted after the migration is stable, separate from the production test suite.

**Dependency mapping database as a shared organizational asset.** Every organization doing code migration encounters the same set of common library mappings (requests to httpx, urllib2 to urllib.request, etc.). Rather than having each migration discover these from scratch via LLM calls, maintaining a curated mapping database that all migrations share reduces cost, improves consistency, and compounds over time as teams encounter new cases. The trade-off is that the database needs maintenance, but it becomes more valuable with each migration run.

**On-premise LLM option for sensitive codebases.** Source code is often the most sensitive IP a company has. Some organizations will not route it to external LLM APIs regardless of data handling agreements. The system is designed with pluggable LLM backends — cloud APIs for organizations where that's acceptable, self-hosted code models (CodeLlama, Qwen Coder, DeepSeek Coder) via vLLM for organizations requiring on-premise deployment. The trade-off is quality: self-hosted code models are meaningfully behind frontier models for complex semantic transformations. The confidence scoring system helps surface cases where the on-premise model isn't confident enough, routing more work to human review as a compensating control.

---

## Failure Modes & Mitigations

**LLM produces code that compiles but is semantically wrong.** This is the most dangerous failure mode — generated code passes syntax checks and unit tests but behaves differently from the original in edge cases. Mitigations include generating semantically-focused test cases that specifically exercise the constructs that were transformed, requiring high confidence scores before auto-approval, and strongly encouraging organizations to run their full integration test suite against migrated code before merging. No automated system can guarantee semantic equivalence for all programs — this is why human review remains essential for complex cases.

**LLM provider rate limiting during large migrations.** Large codebases generate thousands of LLM calls in a short window, easily triggering provider rate limits. The worker pool implements exponential backoff with full jitter on 429 responses, and the orchestrator throttles job dispatch dynamically based on observed provider latency. Multi-provider routing sends overflow to a secondary provider, and a self-hosted model handles simpler jobs while the primary recovers.

**Repository state changes during a long migration run.** If the source repository receives commits during a migration run, in-progress translations may be based on older code. The system locks to the commit SHA recorded at run start — all workers operate on that version. When the migration PR is opened, CI merges the latest changes and runs the full test suite, revealing any conflicts introduced by concurrent development.

**Worker crashes mid-translation.** Workers write a heartbeat to Redis every 30 seconds. The orchestrator polls for heartbeat timeouts and re-enqueues any job whose worker has been silent for 90 seconds. Because job state is stored in PostgreSQL rather than the worker's memory, recovering a crashed job is straightforward — a new worker picks up from the stored state. The LLM response cache ensures that if the crash happened after the LLM returned but before the result was written to S3, the cache hit on retry avoids re-billing the LLM call.

**Dependency conflicts that block migration.** Some source packages have no acceptable equivalent in the target environment — they may be deprecated, the API may have changed fundamentally, or the functionality needs rewriting rather than translation. These blockers surface in the dependency resolution phase before translation begins, giving teams a clear inventory of manual work before committing to a migration run. The system generates a blocker report with specific recommendations to help teams scope the manual effort.

---

## Scaling Considerations

The translation worker pool is the primary scaling lever. Workers are stateless and pull from the job queue independently, so scaling is simply adding more worker instances. The key constraint is LLM provider throughput — scaling workers beyond the provider's rate limit just results in more workers sitting in backoff. Horizontal scaling should be calibrated to the provider's tokens-per-minute limit divided by the average tokens per translation job. For very large migrations, using multiple provider accounts or a mix of providers allows higher aggregate throughput.

The AST parsing service scales independently from translation workers. Parsing is CPU-bound and happens in a burst at the start of the run that subsides before translation begins. Autoscaling on CPU utilization (scale up at 70%, scale down when idle) handles this burst pattern efficiently. Parsed ASTs are cached in Redis for the duration of the run, so scaling down after the initial burst doesn't lose parse results.

PostgreSQL handles migration state well at moderate scale (thousands of concurrent jobs), but the job events and audit log tables grow quickly. Partition the job events table by month and archive older partitions to a data warehouse. PgBouncer handles connection pooling for the hundreds of short-lived worker connections that would otherwise exhaust PostgreSQL's connection limit. At extreme scale, audit logs can be offloaded to BigQuery or Redshift via streaming so the transactional database isn't burdened by analytical queries.

The human review UI must remain responsive even when a migration run has thousands of flagged files. The review queue API returns paginated results (50 at a time) with stable cursor-based pagination rather than offset-based, since new jobs can be added to the queue while a reviewer is working through it. Individual job detail pages load source and generated code from S3 via pre-signed URLs so the API server doesn't proxy large payloads.

---

## Tech Stack

**Languages:** Python is the primary backend language — AST manipulation libraries (tree-sitter Python bindings, ast module), LLM client SDKs, and worker infrastructure all have strong Python support. FastAPI handles the async API layer. For the AST parsing service specifically, a Go or Rust service can handle the CPU-intensive tree-sitter parsing at higher throughput if Python becomes a bottleneck.

**UI:** Next.js (React) for the review interface — the side-by-side diff view, inline editing, and real-time progress updates need a capable frontend framework. Monaco Editor (the VS Code editor component) embedded in the review UI gives reviewers a full code editor experience when editing generated code before approving.

**AI frameworks:** Direct OpenAI SDK and Anthropic SDK calls rather than LangChain for the translation service — the prompts are carefully engineered and LangChain's abstractions would obscure rather than help here. For the test generator, structured output parsing from LlamaIndex or instructor is useful for reliably extracting test cases from LLM responses.

**AST parsing:** tree-sitter with language-specific grammars for broad language coverage. Python's built-in ast module for Python. TypeScript compiler API for TypeScript and JavaScript. Roslyn for C#. Each parser runs in the AST service, which abstracts language-specific details from the rest of the system.

**LLM models:** GPT-4o and Claude 3.5/3.7 Sonnet for complex semantic translations — both perform well on code. GPT-4o mini or Claude Haiku for mechanical transformations where a smaller model suffices. CodeLlama 70B or DeepSeek Coder V2 via vLLM for on-premise deployments.

**Queue:** SQS with visibility timeout on AWS. Kafka if the system needs to support multiple consumer types (workers, monitoring, audit stream) reading from the same job events.

**Storage:** S3 for source and generated code artifacts. PostgreSQL (RDS on AWS) for structured migration state. MongoDB Atlas for translation artifacts and the dependency mapping database. Redis (ElastiCache) for worker coordination and caching.

---

## Cost Considerations

LLM inference is the dominant cost. A typical function migration might use 2,000–6,000 input tokens (source code, context, examples) and produce 500–1,500 output tokens. At GPT-4o pricing, that's roughly $0.04–$0.15 per function. A 500,000-line codebase might have 10,000 functions, putting LLM translation cost in the range of $400–$1,500 per migration run. The AST cache is the most effective cost reduction — codebases with many repetitive utility functions can achieve 30–40% cache hit rates. Routing simple mechanical transformations to GPT-4o mini (roughly 1/10th the cost) and reserving GPT-4o for genuinely complex semantic transformations cuts the blended cost significantly.

Test generation adds a second LLM cost that's often underestimated. Generating meaningful input/output test cases requires understanding a function's semantics — a non-trivial LLM task. Batching test generation across multiple related functions in a single prompt reduces per-function cost while maintaining quality.

Infrastructure costs for the worker pool are variable. Workers run during active migration jobs and can be scaled to zero otherwise — spot instances on AWS significantly reduce the per-instance cost during large migration runs. The AST parsing service can also use spot instances since parsing is stateless and tolerates interruption (the orchestrator re-queues interrupted jobs automatically).

---

## Monitoring & Observability

Translation quality is the most important metric to track over time, and it requires more than pass/fail counts. Track the distribution of LLM confidence scores across all translation jobs — a shift toward lower confidence often signals a new type of code pattern the system is encountering for the first time. Track the human review approval rate: what fraction of flagged jobs are approved as-is versus edited before approval versus rejected? A high edit rate suggests the LLM is producing plausible but wrong translations that need significant correction, which points to prompt improvement or a lower auto-approve threshold.

Pipeline latency tracing should capture end-to-end time from job enqueue to job complete, with breakdown by phase: AST parse, LLM call, test generation, validation run. The LLM call is typically the largest contributor, but validation runs on slow CI environments can dominate for jobs with large test suites. Per-job traces stored in Langfuse or LangSmith allow post-hoc analysis of which jobs took longer than expected and why.

Semantic accuracy is harder to measure continuously but essential. A sample of completed migrations should be periodically evaluated by engineers to check for subtle semantic errors that passed tests but are behaviorally incorrect. Maintaining a golden set of known-correct translation pairs lets the system run automated accuracy regression tests when LLM models or prompts change. A drop in accuracy on the golden set is an early warning before quality degradation reaches production migrations.

Cost per migration run should be tracked per organization and migration type. Unexpected cost spikes often indicate prompt engineering issues (unusually long context being sent to the LLM), cache misses on codebases where caching was expected to help, or a surge in complex cases requiring more LLM calls per job. Alerting on cost-per-job exceeding a threshold catches these issues before they become expensive.
