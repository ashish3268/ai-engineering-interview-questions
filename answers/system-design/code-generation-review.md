# Design a Code Generation and Review System

## Overview

A code generation and review system augments the software development workflow at two distinct integration points: real-time code completion inside the developer's editor and automated PR review triggered when a pull request is opened. On the completion side, the editor extension captures the developer's current file context — the code before and after the cursor, open tabs in the workspace, and relevant project files — and sends a streaming completion request to the backend which returns token-by-token suggestions within 150–300ms to feel instantaneous. On the PR review side, a webhook from GitHub or GitLab triggers a review pipeline that fetches the diff, retrieves relevant context from the broader codebase via semantic search, runs static analysis and security scanning, and uses an LLM to generate line-level comments, summary assessments, and suggested test cases — all posted directly to the pull request within a few minutes of it being opened. Both pipelines share a common layer for context management, because the hardest problem in both is deciding which parts of a large codebase are actually relevant to the code being completed or reviewed, given that even large LLM context windows cannot hold an entire production repository.

---

## Requirements

### Functional

The system must provide real-time code completions in at least the five most common languages (Python, TypeScript/JavaScript, Java, Go, Rust) with correctness, style, and security awareness. Completions should range from single-line suggestions to full function implementations, and must respect the project's existing conventions by learning from the surrounding codebase rather than generating generic idioms. For PR review, the system must process a diff, retrieve relevant context from the affected modules, generate structured review comments at the line and file level, identify security vulnerabilities (SQL injection, hardcoded credentials, insecure deserialization, common OWASP issues), flag deviations from project style conventions, suggest missing test cases with runnable scaffolding, and post the results as a summary comment plus inline annotations on the pull request. It must handle diffs across multiple files and multiple languages in a single PR without confusing context across language boundaries.

### Non-Functional

Completion latency is the most sensitive non-functional requirement — developers abandon completions that take more than 400ms and feel jarring above 200ms. The system must target P95 first-token latency under 200ms for completion requests. PR review has a far more generous budget (2–5 minutes for a medium-sized diff of under 500 lines) since it runs asynchronously in the background. The system must handle repositories up to tens of gigabytes with millions of lines of code — context retrieval must work even when the full codebase cannot fit in any context window. Security scanning results must have a low false positive rate (under 10% on a representative benchmark) or developers will begin ignoring alerts. The review pipeline must be idempotent — if the webhook fires twice for the same PR event, the system must not post duplicate review comments.

---

## High-Level Architecture

```
                    COMPLETION PIPELINE (real-time)

  Developer IDE (VS Code / JetBrains / Neovim)
            │
            ▼
     Editor Extension
  (capture cursor context,
   open files, trigger)
            │
            ▼
       API Gateway
  (auth, rate limit, routing)
            │
            ▼
    Context Manager
  (select relevant files,
   truncate to budget)
            │
         ┌──┴──┐
         ▼     ▼
   Semantic   Local
   Retrieval  Context
   (codebase  (open tabs +
    index)    cursor window)
         │     │
         └──┬──┘
            ▼
     Completion LLM
  (streaming, fast model)
            │
            ▼
      SSE stream → IDE


                    PR REVIEW PIPELINE (async)

  GitHub / GitLab Webhook (PR opened / updated)
            │
            ▼
     Webhook Handler
  (validate sig, enqueue)
            │
            ▼
     Review Orchestrator
            │
   ┌────────┼────────────────┐
   ▼        ▼                ▼
 Diff    Codebase         Static Analysis
Parser  Context           + Security Scan
        Retrieval         (Semgrep, Bandit,
                           CodeQL)
   │        │                │
   └────────┼────────────────┘
            ▼
      LLM Review Model
  (line-level comments,
   summary, test suggestions)
            │
            ▼
   GitHub / GitLab API
   (post review comments)
```

---

## Key Components

**Editor Extension** is the thin client that lives inside the developer's IDE. It listens for a configurable trigger — a pause in typing, a keyboard shortcut, or a comment describing the intended function — and assembles the completion request. The request payload is carefully constructed: the code immediately before the cursor (up to the token budget, prioritizing the current function and class), the code immediately after the cursor (so the model knows what it is completing *into*), the file path and language, and the names of open editor tabs which are used by the context manager to fetch relevant cross-file context. The extension renders streaming tokens inline as ghost text and accepts on Tab or another configurable key. Latency from keystroke to first ghost-text character is the metric developers feel most acutely.

**Context Manager** is the most architecturally important component of the completion pipeline. Given a fixed token budget (typically 4,000–8,000 tokens for completion), it must decide which code from the broader project is most relevant to include alongside the immediate cursor context. It runs semantic search against the codebase index to find function definitions, class declarations, and interface contracts that the code being written is likely to call or implement. It also uses import graph analysis — if the current file imports `UserService`, the context manager includes the `UserService` class definition and its most-used public methods. The result is a ranked list of context snippets that fill the remaining token budget after the cursor window is allocated, prioritizing semantic relevance over recency.

**Codebase Index** is a vector database populated with embeddings of code chunks from the repository. Each chunk represents a meaningful unit — a function, a class, or a logically coherent block — rather than fixed-size byte splits, because code has natural semantic boundaries that fixed-size chunking ignores. The embedding model for code needs to understand code semantics, not just text similarity. `text-embedding-3-large` (OpenAI) works surprisingly well for many languages, but specialized code embedding models like `voyage-code-2` produce better cross-language and cross-file retrieval quality. The index is updated incrementally on every commit via a post-commit webhook or CI pipeline step, so the context retrieval is always working from a near-current snapshot of the codebase.

**Diff Parser** is the entry point for the PR review pipeline. It parses the raw unified diff from the GitHub API into a structured representation: which files changed, what was added and removed on which lines, and what the surrounding unchanged context looks like. This structured diff is the primary input to both the codebase context retrieval step and the LLM. The parser handles edge cases — binary file changes, renamed files, submodule updates — that should be reported as informational rather than sent to the LLM for code review.

**Static Analysis and Security Scanner** runs tool-based analysis on the changed code in parallel with the LLM review. Tools like Semgrep (language-agnostic pattern matching for security and correctness rules), Bandit (Python-specific security), and CodeQL (deep semantic analysis for complex vulnerability patterns) produce structured findings — vulnerability type, severity, CWE identifier, file path, line number, and rule description. These findings are passed to the LLM as structured context rather than having the LLM attempt to replicate them from scratch. The LLM adds value by synthesizing findings, explaining exploitability in the context of this specific codebase, and suggesting concrete fixes — the static analysis tools provide the reliable signal, the LLM provides the human-readable context.

**Review Orchestrator** is the async coordination layer for the PR review pipeline. It fans out the diff parser, context retrieval, and static analysis steps in parallel (since they are all independent of each other), then combines their outputs and calls the review LLM in a single well-structured prompt. It tracks idempotency — each PR event is hashed (repository, PR number, commit SHA) and the hash is stored in Redis with a 24-hour TTL. If the same event arrives twice (webhook retry, duplicate delivery), the orchestrator skips processing and returns 200 immediately.

---

## Data Flow

**Completion pipeline (synchronous):**
1. The developer triggers a completion in the IDE; the editor extension captures cursor context (code before/after cursor, file path, open tabs) and sends it to the completion API
2. The context manager receives the request, allocates the token budget, and simultaneously fetches semantic retrieval results from the codebase index and resolves import-graph context for referenced modules
3. Retrieved context snippets are ranked, deduplicated, and truncated to fit the remaining token budget after the cursor window
4. The assembled prompt (system instructions, retrieved context, cursor window with before/after marker) is sent to the completion LLM
5. The LLM streams tokens back via SSE; the API server forwards them to the editor extension as they arrive
6. The editor renders ghost text; the developer accepts or dismisses
7. Accepted completions and their context fingerprints are logged for later telemetry and model improvement

**PR review pipeline (asynchronous):**
1. A PR is opened or updated on GitHub/GitLab; the webhook fires to the review webhook handler
2. The webhook handler validates the HMAC signature, checks idempotency (Redis), and enqueues a review job
3. The review orchestrator dequeues the job and fans out three parallel operations: diff parsing via the GitHub API, codebase context retrieval via the semantic index, and static analysis + security scanning on the changed files
4. Results from all three converge at the orchestrator, which constructs a structured prompt: diff with line numbers, retrieved context from related files, static analysis findings, and review instructions
5. The LLM generates a structured review response: an overall summary assessment, file-level observations, and a list of line-level comments each with a severity, explanation, and suggested fix
6. The orchestrator posts the summary as a PR review comment and the line-level comments as inline annotations via the GitHub/GitLab Reviews API
7. Test generation runs as a separate lower-priority job, producing scaffolded test cases for uncovered code paths and posting them as a separate comment

---

## Workflow Orchestration

The completion pipeline is a synchronous chain that must complete in under 200ms to feel instantaneous, which means every step is latency-budgeted and the orchestration is in-process rather than using an external workflow engine. Context retrieval and the import graph resolution run as parallel coroutines in asyncio — both are I/O-bound operations (vector DB query and a Redis graph lookup), so they complete in 30–80ms combined. The completion LLM call dominates the latency budget at roughly 100–150ms to first token for a fast model like GPT-4o mini or a self-hosted Codestral instance. There is no room for retries or fallback chains in the critical completion path — if the primary model times out, the extension returns an empty result gracefully rather than showing an error.

The PR review pipeline uses an async worker architecture (Celery + Redis or SQS + Lambda) because it has no latency SLA other than "complete within a few minutes." The orchestrator is a Celery task that spawns three parallel subtasks (diff parsing, context retrieval, static analysis), waits for all three, and then calls the LLM. For large PRs with hundreds of changed files, the review is chunked — each file or logical group of files is reviewed independently and the results are synthesized in a final pass. This chunking is necessary because even a 200K-token context window cannot hold a large diff plus full codebase context without degrading review quality through attention dilution.

Prefect or Temporal are worth considering for the PR review pipeline once the complexity grows — they provide visibility into pipeline run history, retry policies with backoff, and dead-letter queuing for PRs that fail review repeatedly. For initial deployments, Celery with structured task chaining handles the same workflow with less operational overhead.

---

## Database Design

The system needs five storage layers, each serving a distinct purpose that drives its technology choice.

**Vector Database (Qdrant or Weaviate)** stores embeddings of code chunks from the codebase, indexed for semantic similarity search. Code retrieval has some quirks compared to document retrieval: function definitions, class declarations, and type signatures often need to be retrieved based on what they *do* rather than what they are *named*, which is exactly the semantic search use case. The metadata stored alongside each embedding includes the file path, language, function/class name, start and end line numbers, and the commit SHA at the time of indexing — the commit SHA allows stale entries to be identified and purged during incremental re-indexing. Namespacing by repository is critical for multi-tenant deployments where the same instance serves multiple organizations — a retrieval request for one repository must never surface results from another.

**PostgreSQL** stores structured operational data: user and organization accounts, repository configurations (which repositories are enrolled, what review policies apply), PR review records (PR ID, repository, commit SHA, review status, posted comment IDs), static analysis finding records, and usage telemetry (completions triggered, accepted, dismissed, with language and file type breakdowns). The relational model is appropriate because these records have foreign key relationships that analytics queries need to traverse: "what is the acceptance rate for Python completions versus TypeScript completions for this organization over the last 30 days?"

**Object Storage (S3 or GCS)** stores the raw artifacts that are too large for a relational database: full repository snapshots used for initial indexing, large diff files for complex PRs, and the serialized outputs of static analysis runs for audit purposes. The vector database holds the searchable representations; object storage holds the originals. For very large repositories, storing a compressed snapshot in object storage and streaming it to the indexing worker on demand is more operationally manageable than trying to clone the repository on every indexing job.

**Redis** serves three roles: the completion context cache (recently assembled context for file paths that are being actively edited, with a 5-minute TTL to avoid re-running retrieval on every keystroke), the PR review idempotency store (hashes of processed PR events with 24-hour TTL), and the rate-limiting token buckets per API key. The completion context cache is the most latency-critical — a cache hit on the context assembly step means the completion API receives context in under 5ms rather than running a full vector database query, which is the difference between 100ms and 200ms total latency.

**Graph Database or Adjacency Store (PostgreSQL with JSONB or a lightweight Neo4j instance)** stores the import and call graph for each repository. Knowing that file A imports from file B, and file B calls functions from file C, allows the context manager to retrieve transitive dependencies automatically rather than relying solely on semantic similarity. For most deployments, storing the adjacency lists as JSONB in PostgreSQL is sufficient and avoids a separate graph infrastructure dependency. A full Neo4j deployment adds value once the import graph traversal queries become complex (multi-hop dependency lookups, cycle detection for circular import analysis).

---

## Caching Strategy

The **completion context cache** is the highest-value cache in this system. When a developer is actively writing code in a file, the context manager assembles relevant snippets from the codebase on the first trigger and caches the assembled context keyed by a hash of (repository, file path, top-level import list). Subsequent completions in the same editing session reuse this cached context with a short TTL (5 minutes), refreshing only when the import list changes or the TTL expires. This transforms the context assembly step from a 50–80ms vector database query into a sub-millisecond Redis read, directly reducing first-token latency.

**LLM response cache** is applicable for the PR review pipeline but not the completion pipeline. PR review runs asynchronously, so latency is not the concern — but caching means that if the same commit is re-reviewed due to a forced push that produces an identical diff (common when squashing commits), the review is served from cache rather than burning another LLM call. The cache key is the hash of (repository, base commit SHA, head commit SHA). TTL is 7 days.

**Static analysis result cache** avoids re-running Semgrep or Bandit on files that have not changed since the last review. The cache key is (repository, file path, file content hash). If a file is unchanged in a new PR, the static analysis results from the prior run are reused directly. Static analysis is CPU-intensive and can take 30–60 seconds on large files, so this cache can cut the review pipeline's wall-clock time significantly on iterative PRs that change one or two files per commit.

What not to cache: the actual code being reviewed must never be cached in a way that allows cross-organization access. Every cache key must include an organization ID namespace, and cache lookups must validate that the requesting organization matches the namespace before returning a result.

---

## Session Management

The code generation and review system does not have traditional conversational sessions the way a chatbot does, but it does have a concept of an **editing session** for the completion pipeline and a **review context** for the PR review pipeline.

An editing session is created implicitly when a developer first triggers a completion from an IDE extension. The session is identified by a short-lived token the extension holds in memory (not persisted to disk) linked to the developer's authenticated user ID and the active repository. The session holds the cached context assembly for the current file and a rolling 5-minute activity window. If no completions are triggered for 5 minutes, the session is considered idle and the cached context is eligible for eviction. This session model exists primarily to support the context cache — consecutive completions in the same editing session reuse the same assembled context without re-querying the vector database.

For the PR review pipeline, the "session" is the review run record in PostgreSQL — identified by the PR's globally unique identifier (repository + PR number + head commit SHA). This record tracks the review state (pending, running, completed, failed), the IDs of comments posted to the PR (for deduplication on re-runs), and the component results (diff parse output, static analysis findings, LLM review text). If a developer pushes a new commit to an open PR, a new review run record is created for the new head SHA; the prior review run record is retained for history. The GitHub PR review API handles threading so all bot comments appear under the bot's identity in the PR review UI.

---

## Flow Diagrams

### Completion Pipeline

```mermaid
flowchart TD
    A([Developer triggers completion in IDE]) --> B[Editor Extension\nCapture: code before + after cursor\nfile path, language, open tabs]
    B --> C[API Gateway\nValidate API key / JWT\nExtract user_id, org_id]
    C --> D{Rate limit check\nToken bucket in Redis}
    D -->|Exceeded| E([Return 429\nNo completion])
    D -->|OK| F[Context Manager\nAllocate token budget\ncursor window + retrieval budget]

    F --> G{Completion context\ncached for this file?}
    G -->|Cache hit - Redis| H[Load cached context\nSkip vector DB query]
    G -->|Cache miss| I[Parallel:\nSemantic search codebase index\n+ Import graph resolution]

    I --> J[Rank and deduplicate\ncontext snippets\nTruncate to token budget]
    J --> K[Write context to cache\nTTL: 5 min]
    H --> L
    K --> L

    L[Assemble completion prompt\nSystem instructions\nRetrieved context\nCode before cursor\n--- INSERT HERE ---\nCode after cursor]

    L --> M{Language classification\nComplexity estimate}
    M -->|Simple: single line / import| N[Fast model\ne.g. GPT-4o mini\nor Codestral small]
    M -->|Complex: function / class impl| O[Strong code model\ne.g. GPT-4o or Codestral]

    N --> P[Stream tokens via SSE\nback to editor extension]
    O --> P

    P --> Q[IDE renders ghost text]
    Q --> R{Developer action?}
    R -->|Accept - Tab| S[Log: accepted, context fingerprint\nlanguage, file type, token count]
    R -->|Dismiss - Esc / continue typing| T[Log: dismissed\nPartial accept tracking]

    S --> U([Completion logged for telemetry])
    T --> U
```

---

### PR Review Pipeline

```mermaid
flowchart TD
    A([GitHub / GitLab webhook: PR opened / updated]) --> B[Webhook Handler\nValidate HMAC signature\nParse event payload]
    B --> C{Idempotency check\nRedis: hash of repo + PR + SHA}
    C -->|Already processed| D([Return 200 - skip duplicate])
    C -->|New event| E[Write idempotency key\nTTL: 24h\nEnqueue review job]

    E --> F[Review Orchestrator\nDequeue job\nFetch diff via GitHub API]
    F --> G{Diff size?}
    G -->|> 500 changed lines| H[Split into chunks\nper file or logical group\nProcess each independently]
    G -->|<= 500 lines| I[Process as single unit]

    H --> J
    I --> J

    J[Parallel fan-out:\nDiff parsing\n+ Codebase context retrieval\n+ Static analysis + security scan]

    J --> K[Diff Parser\nStructure: file → hunk → line changes\nTag added / removed / context lines]
    J --> L[Context Retrieval\nEmbed changed functions\nQuery codebase index\nFetch related files + definitions]
    J --> M[Static Analysis\nSemgrep: security patterns\nBandit: Python-specific\nCodeQL: deep semantic\nReturn: findings with CWE + severity]

    K --> N[Merge all inputs\nDiff + context + findings]
    L --> N
    M --> N

    N --> O[LLM Review Model\nGenerate structured review:\n- Overall summary + verdict\n- File-level observations\n- Line-level comments with severity\n- Suggested fixes]

    O --> P{Review verdict}
    P -->|Changes required| Q[Post review: REQUEST_CHANGES\nPost inline comments\nPost summary comment]
    P -->|Minor suggestions| R[Post review: COMMENT\nPost inline suggestions]
    P -->|Approved| S[Post review: APPROVE\nPost summary comment]

    Q --> T[Enqueue lower-priority:\nTest generation job]
    R --> T
    S --> T

    T --> U[Test Generator\nIdentify untested code paths\nGenerate scaffolded test cases]
    U --> V[Post test suggestions\nas separate PR comment]

    V --> W[Update PostgreSQL\nStatus = completed\nStore comment IDs for deduplication]
    W --> X([Review complete])
```

---

## API Design

The system exposes three API layers: an external API consumed by the IDE extensions and CI/CD integrations, internal service APIs for the pipeline components, and a tool calling API that the review LLM uses to look up additional context on demand.

### 1. External API

```
POST /api/v1/complete                         — real-time code completion
Body:    { file_path, language, code_before, code_after,
           open_tabs: [{ path, language }], max_tokens: 256 }
Returns: SSE stream
  event: token  data: { token: "..." }
  event: done   data: { full_completion, model_used, latency_ms,
                        context_sources: [{ path, relevance_score }] }

POST /api/v1/complete/accept                  — log accepted completion for telemetry
Body:    { completion_id, accepted_tokens, language }
Returns: { recorded: true }

GET  /api/v1/review/{repo}/{pr_number}        — get review status and results
Returns: { status: "pending"|"running"|"completed"|"failed",
           summary?, comments?, posted_at? }

POST /webhooks/github                         — GitHub PR event webhook
POST /webhooks/gitlab                         — GitLab MR event webhook
Body:    GitHub / GitLab webhook payload
Returns: 200 OK (enqueues processing)
```

All completion requests require a JWT or API key in `Authorization: Bearer`. Webhooks are authenticated via HMAC-SHA256 signature in `X-Hub-Signature-256` (GitHub) or `X-Gitlab-Token` headers. The webhook handler validates signatures before any payload processing.

### 2. Internal Service APIs

```
POST /internal/v1/context/assemble
Body:    { file_path, language, code_before, code_after,
           open_tabs, token_budget: 4096, org_id }
Returns: { context_snippets: [{ path, content, relevance_score }],
           tokens_used, cache_hit: bool }

POST /internal/v1/index/search
Body:    { query_embedding, language?, file_path_prefix?, org_id, top_k: 20 }
Returns: { results: [{ chunk_id, path, content, score, language }] }

POST /internal/v1/review/analyze
Body:    { diff, context_snippets, static_findings, language_breakdown }
Returns: { summary, verdict, file_comments, line_comments, test_suggestions }

POST /internal/v1/scan/static
Body:    { files: [{ path, content, language }], ruleset: "default"|"security" }
Returns: { findings: [{ path, line, severity, cwe, rule, message }] }
```

### 3. Tool Calling API for Review LLM

When reviewing complex PRs, the LLM may need additional context that was not included in the initial prompt — for example, the full definition of a function that is called in the diff but not defined there. The review LLM can issue tool calls to fetch this on demand.

```
GET  /internal/v1/tools                       — list tools + schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, review_id, org_id }
Returns: { result, error?, execution_ms }
```

Registered tools for the review LLM include `get_function_definition(file_path, function_name)`, `get_file_history(file_path, num_commits)`, `search_codebase(query, language)`, `get_test_coverage(file_path)`, and `get_dependency_usages(function_name)`. Each tool call is logged with the review ID so the full reasoning chain is auditable. Tool calls are capped at 5 per review to prevent the LLM from issuing an unbounded number of lookups on a complex diff.

---

## API Gateway & Load Balancing

The completion API is among the most latency-sensitive workloads in the system — a 400ms response is the boundary between a helpful completion and one that feels broken. The API gateway must add no more than 5ms of overhead, which means JWT validation must use in-process token verification (the gateway caches the JWKS public key and validates locally) rather than a round-trip to an auth service. Rate limiting is enforced via a token bucket in Redis keyed by API key: completion requests are limited to 60 per minute per developer and 10,000 per minute per organization. When a developer accepts a completion, their bucket refills faster (accepted completions consume half a token vs dismissed completions) — this reward mechanic incentivizes the model serving team to optimize acceptance rate rather than just response rate.

The review webhook handler must be idempotent by design since GitHub retries webhooks on non-200 responses and can deliver the same event multiple times during network partitions. The handler returns 200 immediately after enqueuing the job (within 5ms of receiving the webhook) to avoid GitHub's 10-second webhook timeout. All actual processing happens asynchronously in the worker tier. The idempotency key in Redis prevents the same PR event from being processed twice even if the webhook is delivered twice.

Circuit breakers protect the completion pipeline from vector database timeouts. If the codebase index query times out (circuit open), the context manager falls back to a reduced context prompt using only the cursor window (code before/after cursor) with no retrieved cross-file context. This degraded completion is lower quality but better than no completion. The fallback activates in under 10ms (the circuit breaker check is synchronous) so the developer sees a prompt completion rather than a timeout. The circuit closes automatically after a probe request succeeds, which happens automatically every 30 seconds when the circuit is open.

TLS 1.3 with session resumption is critical for the IDE extension, which opens new connections frequently as the developer switches files and the extension reconnects. Session tickets mean subsequent connections after the first avoid the TLS handshake entirely, which saves 30–50ms per new connection on typical internet RTTs. mTLS between internal services (API server to codebase index, API server to context manager) uses short-lived certificates rotated every 24 hours by Vault PKI. The HSTS header is set on all external endpoints with a one-year max-age.

---

## Key Design Decisions & Trade-offs

**Semantic retrieval vs. full file context.** A naive approach to completion context is to include the entire current file and a few nearby files. This works for small codebases but degrades as repositories grow — the context window fills up with irrelevant code that dilutes the relevant signal. Semantic retrieval from the codebase index is more complex to implement but produces dramatically better completions in large codebases by surfacing only the most relevant function definitions and type contracts. The trade-off is that the codebase index needs to be kept current, which requires a reliable incremental indexing pipeline.

**LLM for review vs. pure static analysis.** Static analysis tools like Semgrep and CodeQL are excellent at detecting known vulnerability patterns reliably with near-zero false negatives on the patterns they cover. LLMs are better at understanding intent, context, and architectural concerns that tools cannot express as rules. The right architecture uses both together: static analysis provides reliable, auditable signals; the LLM synthesizes and contextualizes those signals and identifies issues in the space between tool rules. Running the LLM alone without static analysis produces higher false positive rates and misses known vulnerability patterns the tools catch with certainty.

**Chunked review vs. whole-diff review.** For large PRs, sending the entire diff plus full codebase context in a single LLM call exceeds any practical context window and produces lower-quality reviews due to attention dilution. Chunking by file or logical module and reviewing each independently before synthesizing produces better per-file reviews, but risks missing cross-file issues (a change in file A that breaks an assumption in file B). The mitigation is a synthesis pass after per-chunk reviews: a final LLM call that receives only the per-chunk summaries and asks specifically about cross-file consistency issues.

**Diff-aware context retrieval.** Context retrieval for PR review must be diff-aware, not just codebase-aware. The relevant context for a code change is not the code most semantically similar to the diff in general — it is the interfaces the changed code calls, the callers of the changed functions, and the tests that cover the changed behavior. Import graph traversal and call graph analysis are necessary complements to pure semantic search for retrieving the actually relevant context.

**Acceptance rate as a quality signal.** Rather than evaluating completion quality offline against synthetic benchmarks, tracking real developer acceptance rate (completions accepted / completions triggered) in production is the most honest quality signal. A completion that a developer overwrites immediately or dismisses is a bad completion regardless of how it scores on HumanEval. Logging acceptance, partial acceptance, and dismissal per completion allows the model serving team to continuously measure quality in production and detect regressions after model updates.

---

## Failure Modes & Mitigations

**Context window overflow on large files.** A single file may be 5,000+ lines in a large codebase, which exceeds the token budget for cursor context alone. Mitigation: the context manager applies a windowing strategy — it includes the current function in full, then adjacent functions truncated from the bottom, then class-level context, and finally retrieved cross-file context in the remaining budget. The truncation is always from the least relevant end so the most proximate code is always present in full.

**Stale codebase index after a large merge.** If a large merge commit adds thousands of new functions, the codebase index is temporarily stale until re-indexing completes. During this window, completions for code that references newly merged functionality will have lower quality. Mitigation: high-priority re-indexing for merges to main/master, triggered by the post-merge webhook. The indexing pipeline processes changed files first (identified from the commit diff) and only re-processes unchanged files in a background sweep. This means the most recently changed code — the code most relevant to active development — is indexed first.

**False positive security finding causing developer fatigue.** If the security scanner produces too many false positives, developers begin ignoring all findings including true positives. Mitigation: the LLM review layer explicitly reasons about exploitability in the context of this specific codebase before surfacing a static analysis finding as a review comment. Findings that the LLM determines are not exploitable in context (for example, a SQL injection pattern in a function that only accepts data from a trusted internal API) are surfaced with low severity and an explanation rather than a blocking "changes required" verdict.

**Webhook delivery failure.** GitHub retries webhooks for up to 72 hours on non-2xx responses, so a temporary outage of the webhook handler will result in delayed but eventual delivery. The idempotency key in Redis ensures delayed retries do not produce duplicate reviews. For outages longer than 72 hours, a backfill job that queries the GitHub API for PRs opened in the affected time window and enqueues review jobs for any that were not reviewed is the recovery path.

**LLM generates a review comment on an incorrect line number.** The LLM sometimes misaligns its line-level comments with the actual diff line numbers, especially for large diffs. Mitigation: the review orchestrator validates every line-level comment against the diff structure before posting. Comments referencing lines not in the diff are converted to file-level comments with the context preserved in the body text.

---

## Scaling Considerations

The completion API is the most latency-sensitive scaling target. As developer count grows, the vector database query for context retrieval becomes the bottleneck before the LLM does, because vector search latency increases with index size. The mitigation is a two-tier index: a hot in-memory index for recently changed files (the last 30 days of commits) and a cold disk-based index for the full history. Most completions only need context from recently active code, so the hot index has a high hit rate and sub-10ms query latency. The cold index handles rare cases where context from older, stable code is needed.

The review worker tier scales independently of the completion tier via the async queue. During business hours when developers are actively opening PRs, the queue depth grows and additional workers are added by autoscaling. Off-hours and on weekends, the worker tier scales down to minimum. The review pipeline's tolerance for a few minutes of latency makes it an ideal workload for spot or preemptible instances — a worker that is preempted mid-review loses the job, which is re-queued and retried by another instance.

The codebase index must be partitioned by organization in multi-tenant deployments and may need to be sharded by repository for very large organizations with multi-gigabyte codebases. Qdrant's collection-level isolation provides the multi-tenant boundary cleanly. For the largest codebases (millions of functions), approximate search with an HNSW index at the appropriate ef_search setting balances recall against query latency — a recall of 0.95 at under 50ms is the right operating point for completion context retrieval.

---

## Tech Stack

Python is the primary backend language for the same reason it dominates the AI/ML ecosystem — the tooling (LangChain for prompt orchestration, sentence-transformers for local embedding, semgrep-python for static analysis integration) is Python-first. FastAPI handles the synchronous completion API with async endpoint handlers. Celery with Redis as the broker handles the asynchronous review worker queue. The IDE extensions are written in TypeScript for VS Code (the dominant IDE) and Kotlin for JetBrains IDEs — both use the respective platform's extension APIs for ghost text rendering and streaming completion display.

For the LLM layer, Codestral (Mistral's code-specialized model) is the strongest option for pure code completion with an excellent speed/quality tradeoff. GPT-4o handles complex PR reviews where broad language understanding matters alongside code. A self-hosted Codestral or DeepSeek Coder deployment via vLLM is the cost-effective option for high-volume completion workloads where cloud API costs become significant. The embedding model for the codebase index is `voyage-code-2` (Voyage AI) for the best code retrieval quality, with OpenAI's `text-embedding-3-large` as a viable alternative.

Qdrant is the vector database for the codebase index — its collection-level namespacing is a clean fit for multi-tenant repository isolation and its filtering performance handles the language and repository filters well. PostgreSQL stores the operational metadata. Redis handles caching, rate limiting, and the Celery broker. Semgrep is the primary static analysis tool given its language-agnostic rule engine and active security rule community.

---

## Cost Considerations

LLM inference costs split between completion calls and review calls with very different profiles. Completion requests are frequent (dozens per developer per hour) but use a smaller fast model and have a short max token length (256 output tokens) — at GPT-4o mini pricing, each completion costs roughly $0.0003–$0.001. At 100 developers making 20 completions per hour during an 8-hour workday, that is 160,000 completions per day at roughly $50–$150/day in LLM costs for completions. The completion context cache reduces this by avoiding redundant context assembly, but the LLM call itself is still made per trigger.

PR review calls are less frequent but expensive — a medium PR review might consume 10,000–50,000 tokens across the diff, context, and static analysis inputs plus a few thousand output tokens. At GPT-4o pricing, a single comprehensive review can cost $0.10–$0.50. At 200 PRs per day across a 100-developer organization, that is $20–$100/day in review LLM costs. The static analysis result cache and the review idempotency check prevent unnecessary re-reviews, which is the primary cost lever on the review side.

The codebase index storage in Qdrant scales with the number of code chunks indexed. A 1-million-function codebase produces roughly 5–10 million embeddings at 1,536 dimensions (text-embedding-3-large). At Pinecone pricing this is roughly $70–$100/month for the index alone. Self-hosted Qdrant on a memory-optimized VM (64GB RAM) can hold this index for roughly $300–$500/month including the instance cost, which becomes cost-effective above roughly 3–5 million vectors.

---

## Monitoring & Observability

**Completion acceptance rate** is the north-star quality metric — the fraction of shown completions that a developer accepts rather than dismisses. Track this by language, file type, IDE, and model version. A drop in acceptance rate after a model update is a quality regression that should trigger rollback. Target acceptance rate varies by team (typically 25–45% for AI completions in production systems), but the trend matters more than the absolute value.

**P95 and P99 first-token latency** for the completion API is the primary SLA metric. Alert at P95 > 300ms — this is the threshold at which developers begin consciously waiting for completions rather than having them feel instantaneous. Track latency separately for the context assembly step versus the LLM call to distinguish between index slowness and model inference slowness.

**PR review coverage and turnaround time** — what fraction of opened PRs received a bot review, and how long did it take from PR open to first review comment? Alert if turnaround time exceeds 10 minutes for medium PRs — reviews that arrive after the developer has already moved on provide less value. Coverage should be near 100%; dropped jobs due to parsing failures or webhook delivery issues show up as gaps here.

Trace every PR review with full latency attribution (diff fetch time, context retrieval time, static analysis time, LLM call time, comment post time) and log the finding counts from static analysis alongside the LLM verdict. This allows retrospective analysis: when developers override a "changes required" verdict, what were the findings that drove it, and was the override correlated with false positives from a specific Semgrep rule? That feedback loop is what drives rule refinement and reduces developer fatigue over time.
