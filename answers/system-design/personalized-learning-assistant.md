# Design a Personalized Learning Assistant

## Overview

A personalized learning assistant adapts to each learner's individual knowledge state, identifying what they understand, what they are confused about, and what they are ready to learn next. The system maintains a dynamic learner model — a structured representation of the student's mastery across concepts in a subject — and uses that model to drive three core loops: adaptive content selection (choosing the right concept and difficulty level for the current session), spaced repetition scheduling (deciding when to review previously learned concepts to maximize retention), and Socratic dialogue (engaging with the learner's responses to probe understanding and surface misconceptions rather than just confirming correct answers). When a learner answers a question, the system does more than score it right or wrong — it analyzes the response to detect specific misconceptions, updates the learner model accordingly, and uses an LLM to generate the next pedagogically appropriate prompt: a follow-up question, a clarifying explanation, a hint, or a worked example. Every session, question, and response is logged so progress can be tracked over time, parents or instructors can review it, and the system can identify patterns that single-session interactions cannot reveal.

---

## Requirements

### Functional

The system supports multiple subjects (mathematics, science, history, language learning) with subject-specific knowledge graphs that define the dependency relationships between concepts ("long division" requires "multiplication"). A learner's knowledge state is tracked as mastery estimates across all concepts in the current subject, updated after every response. The system selects the next concept to present based on the learner model — targeting the zone of proximal development, where the learner is ready to make progress rather than being overwhelmed or bored. It generates new questions for each concept at calibrated difficulty levels rather than serving questions from a fixed bank, providing effectively unlimited practice variation. Spaced repetition schedules reviews of mastered concepts at intervals calculated to intercept the forgetting curve before retention drops. A Socratic dialogue mode engages with the learner's reasoning through follow-up questions rather than immediately providing answers, developing deeper understanding. The system detects specific misconceptions from response patterns (e.g., consistently getting integer addition correct but making sign errors with negative numbers suggests a specific gap in negative number understanding) and surfaces them to instructors in a progress report. Learners can set goals (prepare for an exam in 2 weeks, focus on a weak area), and the system adjusts the session plan to work toward those goals.

### Non-Functional

The learner model update must complete fast enough to feel seamless — the next question should appear within 2 seconds of the previous response. The system should work for learners across a wide age range (elementary school through college) with tone and complexity adapted to the learner's age and proficiency level. Sessions should feel engaging rather than mechanical — the assistant's responses should be warm, varied, and responsive to the emotional tone of the learner's inputs (frustration, excitement, confusion). Progress data must be retained long-term — a learner returning after months should have their prior state fully restored, not starting from scratch. Multi-subject support should not degrade the experience for any single subject — a learner switching from math to science should get the same quality of adaptation in both.

---

## High-Level Architecture

```
                    SESSION LAYER

  Learner (Web / Mobile / Voice)
            │
            ▼
     API Gateway
    (JWT, rate limit)
            │
            ▼
     Session Manager
   (load/create session,
    learner model cache)


                    ADAPTATION ENGINE

  Session Manager
            │
            ▼
     Learner Model Service
   (mastery estimates,
    knowledge graph)
            │
       ┌────┴────────────────────┐
       ▼                         ▼
  Content Selector          Spaced Repetition
  (next concept,             Scheduler
   difficulty target)        (review queue)
       │                         │
       └──────────┬──────────────┘
                  ▼
          Question Generator
          (LLM + difficulty
           calibration)
                  │
                  ▼
          Learner Response
          Analysis Pipeline
       ┌──────────┴──────────┐
       ▼                     ▼
  Misconception           Mastery
  Detector                Updater
  (LLM + patterns)        (Bayesian update)


                    KNOWLEDGE LAYER

  Knowledge Graph per Subject
  (PostgreSQL + graph store)
  Content Library (S3)
  Learner Model Store (PostgreSQL + Redis)
  Progress Analytics (PostgreSQL + warehouse)
```

---

## Key Components

**Learner Model Service** maintains the core representation of what the learner knows. For each learner and subject, it stores a mastery estimate for every concept in the subject's knowledge graph — a probability in [0, 1] representing the system's estimate of the learner's current mastery. These estimates are updated using a Bayesian knowledge tracing model: each correct response increases the mastery estimate, each incorrect response decreases it, with the magnitude of the update depending on the difficulty of the question and the learner's prior estimate. The learner model also stores a forgetting decay parameter per concept — some learners forget concepts faster than others, and the spaced repetition scheduler uses this per-learner decay to calibrate review intervals. The learner model lives in Redis for fast reads during active sessions and is flushed to PostgreSQL after each session for durability.

**Knowledge Graph** defines the dependency structure between concepts for each subject. In mathematics, "solving linear equations" depends on "variable representation" and "arithmetic operations." You cannot teach a concept effectively until its prerequisites are sufficiently mastered. The knowledge graph is stored in a graph database (Neo4j or PostgreSQL with recursive CTEs) and is queried to determine which concepts are unlocked for the learner (prerequisites satisfied above a threshold), which are frontier concepts (next candidates for learning), and which are at risk of being forgotten (mastered but not recently reviewed). Knowledge graphs are curated by subject matter experts and are versioned — curriculum changes can be deployed without affecting current learner model states.

**Content Selector** chooses what concept to present next in a session. It combines three signals: the learner's current mastery estimates (what they are ready to learn), the spaced repetition schedule (what they need to review), and the learner's goals (what they want to learn). The zone of proximal development targeting means the content selector preferentially picks concepts where the learner's mastery is in the 0.4–0.7 range — above the "not ready" threshold and below the "already mastered" threshold. A concept with mastery 0.1 would be confusing (prerequisites may not be ready); a concept with mastery 0.95 would be boring (already well understood). The selector also surfaces spaced repetition review items with a priority proportional to how close the review interval is to expiring.

**Question Generator** produces questions for the selected concept at the target difficulty level using an LLM. Rather than serving from a fixed question bank (which has a finite size and learners can eventually memorize), the generator creates fresh questions on demand by prompting the LLM with the concept, the target difficulty, the learner's age/grade level, and recent questions asked (to avoid repetition). The output is a complete question with the expected answer, worked solution, and difficulty metadata. For mathematics, generated questions are validated by running the expected answer through a symbolic computation tool (SymPy) to catch cases where the LLM generates a question with an incorrect answer.

**Response Analysis Pipeline** handles the most sophisticated reasoning in the system: interpreting what a learner's response reveals about their understanding. A correct answer to an easy question reveals less than a correct answer to a hard question. An incorrect answer that reveals a specific misconception is more informative than a random incorrect answer. The pipeline classifies the response along several dimensions: correct/incorrect, the specific error type if incorrect (computational error vs. conceptual misunderstanding vs. incomplete understanding), and a misconception tag if the error matches a known misconception pattern for this concept. The LLM generates the analysis by comparing the learner's response against the expected answer and known misconception patterns, then produces the next conversational turn (follow-up question, hint, explanation, or affirmation) appropriate for the learner's state.

**Spaced Repetition Scheduler** computes review intervals for mastered concepts using a modified SM-2 algorithm adapted for the Bayesian learner model. As a concept's mastery estimate decays over time (the system models forgetting as exponential decay), the concept is added to the review queue with a priority inversely proportional to estimated current retention. The scheduler is not fixed-interval — it adapts the interval length based on how well the learner performed on the most recent review of each concept. Easier reviews extend the interval; difficult reviews shorten it. The result is a personalized review schedule that catches each concept just before the learner forgets it.

---

## Data Flow

**New session start:**
1. The learner opens the app and authenticates; the API server receives the request and loads the learner's session state
2. If an active session exists in Redis (within a 30-minute TTL window), it is restored; otherwise a new session is created
3. The learner model is loaded from Redis (if warm) or from PostgreSQL (if cold) into the session context
4. The Content Selector queries the knowledge graph for the learner's unlocked frontier concepts, checks the spaced repetition queue for due review items, and selects the first question topic for the session
5. The Question Generator generates a question for the selected concept at the calibrated difficulty level
6. The question is presented to the learner

**Response evaluation:**
1. The learner submits a response (text, numeric input, multiple choice selection, or voice)
2. The Response Analysis Pipeline runs: the response is compared against the expected answer, the LLM classifies the error type and detects any misconceptions, and the Socratic dialogue mode determines whether to ask a follow-up question or provide feedback
3. The mastery update is computed using Bayesian knowledge tracing and applied to the learner model in Redis
4. The spaced repetition scheduler updates the review interval for the concept based on response quality
5. The session record is updated: response logged, mastery update logged, any misconceptions flagged
6. The Content Selector picks the next concept based on the updated learner model
7. The Question Generator produces the next question and it is presented to the learner

**Session close:**
1. The session ends (learner closes the app or is inactive for 30 minutes)
2. The in-session learner model state in Redis is flushed to PostgreSQL as a durable session summary
3. A session analytics record is written: total questions answered, accuracy rate, concepts covered, mastery changes, any persistent misconceptions detected
4. Progress report data is updated for parent/instructor visibility

---

## Workflow Orchestration

The real-time session loop — content selection, question generation, response analysis, mastery update — runs synchronously within a single request/response cycle because latency matters directly to the learner experience. The Content Selector, Learner Model fetch, and spaced repetition queue check run in parallel at the start of each question selection step. Question generation is the dominant latency source (1–3 seconds for the LLM call) and runs after the topic is selected. For subjects where math question validation is required, the SymPy validation runs in parallel with the LLM call on the previous question so validation does not add to the critical path.

Background orchestration handles the computationally heavier batch processes: nightly spaced repetition queue rebuilds (recomputing due-review priorities for all learners based on accumulated mastery decay), progress report generation (weekly summaries for parents and instructors), and learner model calibration (re-estimating the forgetting decay parameter per concept per learner using the last 30 days of response data). These run as Celery tasks triggered by a nightly Celery Beat schedule. Prefect could handle the more complex multi-step calibration pipeline with better visibility into step-level failures.

Long-term content generation — creating a library of worked examples and misconception explanations for a new curriculum unit — is handled as a separate offline pipeline rather than on-demand generation. These are generated once per curriculum unit by an LLM with educator review, stored in the content library, and retrieved as needed rather than regenerated in real time. On-demand generation (for fresh questions) is reserved for the question variation case where the goal is avoiding repetition.

---

## Database Design

The system requires five storage layers, each addressing a distinct aspect of the learning experience.

**Learner Model Store — PostgreSQL + Redis** holds the mastery estimates and forgetting parameters for every learner-concept pair. Redis holds the active learner model during sessions for sub-millisecond reads on every question selection step. PostgreSQL holds the durable record. The learner model is a wide table: learner_id, subject_id, concept_id, mastery_estimate, last_practiced_at, forgetting_rate, review_interval_days, consecutive_correct, consecutive_incorrect. This table has millions of rows for a platform with thousands of learners and hundreds of concepts per subject, but the query pattern is always "give me all concept mastery for learner X in subject Y" — a single indexed lookup. PostgreSQL handles this well. The table is the single most important data in the system — if it is lost or corrupted, the entire personalization value proposition collapses. It is backed up continuously and replicated.

**Knowledge Graph — PostgreSQL with recursive CTEs (or Neo4j)** represents the concept dependency graph for each subject. The graph has nodes (concepts with a name, description, subject, difficulty level) and directed edges (prerequisites). Queries include: "give me all concepts unlocked for this learner" (concepts where all prerequisites are above the mastery threshold), "give me all ancestors of this concept" (prerequisite chain for diagnosing learning gaps), and "give me all descendants of this concept" (downstream concepts that will benefit from mastering this one). Recursive CTEs in PostgreSQL handle graph traversal adequately for knowledge graphs of typical size (hundreds of concepts per subject). If the graph grows to thousands of nodes with complex dependency paths, Neo4j's native graph traversal is faster. The graph is read-heavy and changes only when the curriculum is updated, making it an excellent candidate for Redis caching of frequently accessed traversal results.

**Session and Response Store — PostgreSQL** stores the durable record of every question asked and answered, along with the evaluation result and mastery update. Columns include: session_id, learner_id, question_id (or generated question hash), concept_id, difficulty_targeted, response_text, correct: bool, error_type, misconception_tag, mastery_before, mastery_after, response_time_seconds. This table is the ground truth for all progress reporting and for calibrating the learner model over time. It is append-only — each response is a new row, never updated. The table is partitioned by month. Aggregate queries over the session history (accuracy trend over time, most common misconception, time-to-mastery per concept) are expensive on the raw table and are precomputed nightly into a summary table for fast dashboard rendering.

**Content Library — S3 + PostgreSQL metadata** stores the curated worked examples, misconception explanations, concept overview texts, and hint libraries for each concept. The actual content is stored as markdown files in S3; PostgreSQL holds the metadata: content_id, concept_id, content_type (worked_example, misconception_explanation, hint, overview), difficulty_level, author, approved_at, version. When the question generator or response analyzer needs a worked example to show a learner, it queries PostgreSQL for the right content type and concept, then fetches the markdown from S3 via a signed URL. This separation keeps the metadata queryable (filtering by concept and difficulty) while keeping the text storage scalable in object storage.

**Progress Analytics — PostgreSQL + Data Warehouse** handles two kinds of analytics: operational (what did this learner do in the last session — needed by the parent dashboard in near real-time) and longitudinal (what is this learner's learning velocity over the past term — best computed in a warehouse). The summary tables in PostgreSQL serve the operational case. A nightly ETL exports session and mastery data to BigQuery or Redshift for longitudinal analytics, where cohort comparisons, time-to-mastery distributions, and curriculum effectiveness metrics are computed without loading the operational database.

---

## Caching Strategy

**Active learner model cache (Redis, per session, 30-minute sliding TTL)** is the most frequently accessed cache and the most latency-critical. The learner model is read on every content selection step (multiple times per session) and written after every response evaluation. Keeping it in Redis means these reads take under 1ms rather than the 10–50ms of a PostgreSQL query. The model is a flat hash in Redis: `learner:{learner_id}:subject:{subject_id}` → hash of concept_id → mastery_estimate. Partial updates (changing one concept's mastery) are done with `HSET` on the specific field rather than replacing the whole hash. The 30-minute sliding TTL ensures the cache is cleared for inactive learners while staying warm throughout a session.

**Knowledge graph path cache (Redis, 1-hour TTL)** caches the results of graph traversal queries. "What are the frontier concepts for this learner" and "what concepts are prerequisites for X" are the most frequent queries, and their results change slowly (only when the learner's mastery changes significantly or when the curriculum graph is updated). The cache key includes the learner's mastery state hash (a hash of their mastery vector) so a significant mastery change invalidates the cached frontier automatically. TTL is 1 hour, with invalidation on curriculum graph updates via a Redis Pub/Sub event.

**Generated question cache (Redis, 15-minute TTL, per concept + difficulty)** prevents identical questions from being regenerated for different sessions at the same difficulty level when the questions are freshly generated and have not yet been "used up" by being shown to many learners. The cache is keyed by concept + difficulty band + a small session window, and questions are served from the cache pool rather than regenerated until the pool is exhausted. Each question in the pool is marked as "served" when it is used, and when all questions in the pool for a given key are served, new ones are generated asynchronously to refill the pool. This dramatically reduces LLM calls for high-traffic concept-difficulty combinations.

**Spaced repetition queue cache (Redis, 4-hour TTL)** caches the ordered review queue for each learner — the list of concepts due for review sorted by urgency. The review queue is expensive to compute from scratch (it requires scanning all the learner's mastered concepts and computing their estimated current retention). A 4-hour TTL means a learner who starts a session gets a review queue computed at session start, valid for the session duration without continuous recomputation.

---

## Session Management

The learning session is the central unit of the learner's experience, and session management must handle the variety of ways learners interact with a learning app: short focused sessions, long sessions with breaks, returning after days or weeks, and switching between subjects.

**New learner onboarding:** The learner signs up and selects subjects. An onboarding diagnostic runs: a short adaptive quiz (using the knowledge graph to select a representative sample of concepts at different points in the difficulty spectrum) that places the learner in the knowledge graph quickly. The diagnostic result initializes the learner model with non-zero mastery estimates rather than starting everything at zero, which would waste the learner's time on concepts they already know. The diagnostic session is stored in PostgreSQL as a special session type.

**Active session:** The learner starts a session. A session record is created in PostgreSQL with a start timestamp and session_id. The learner model is loaded from PostgreSQL into Redis. The session is now active — the session record is updated at each question with the current question count and elapsed time. The API server is stateless; session state lives entirely in Redis and PostgreSQL, so any server instance can handle any request.

**Session resumption within TTL window:** If the learner closes and reopens the app within 30 minutes, the Redis session is still active. The session resumes exactly where it left off — the current concept, question, and any partial response. From the learner's perspective, the session never ended.

**Long break during session:** If the learner steps away for more than 30 minutes, the Redis TTL expires and the session is closed. The learner model state is flushed to PostgreSQL before the TTL expiry via a background task that monitors sessions approaching TTL expiry. When the learner returns, a new session starts, loading the learner model from PostgreSQL.

**Returning learner after days:** The learner model in PostgreSQL captures the full state including mastery estimates, which have decayed via the forgetting model during the absence. The first session after a long absence surfaces high-priority review items — concepts whose estimated retention has dropped below a threshold — before introducing new content. The system greets the returning learner with an acknowledgment of the gap ("It has been 12 days since your last session — let us review a few things before continuing") to set expectations and ease back in.

**Multi-subject sessions:** A learner can switch subjects mid-session. Each subject has an independent learner model and spaced repetition queue. Switching subjects creates a new session record for the new subject in PostgreSQL (the old session is closed with its stats), and the new subject's learner model is loaded into Redis. The active model in Redis is subject-scoped to prevent cross-subject mastery data from being confused.

---

## Flow Diagrams

### Session and Adaptive Question Selection

```mermaid
flowchart TD
    A([Learner opens session]) --> B[API Gateway\nValidate JWT\nExtract learner_id]
    B --> C{Auth valid?}
    C -->|No| D([Return 401])
    C -->|Yes| E{Active session\nin Redis within TTL?}

    E -->|Yes - resume| F[Load session state from Redis\nLearner model + question queue]
    E -->|No - new session| G[Load learner model from PostgreSQL\nWrite to Redis\nCreate session record in PostgreSQL]

    F --> H[Content Selector\nRun in parallel:\nCheck spaced repetition queue\nQuery frontier concepts from knowledge graph\nCheck learner goal alignment]
    G --> H

    H --> I{Spaced repetition\nreviews due?}
    I -->|High priority review due| J[Select review concept\nPriority: closest to forgetting threshold]
    I -->|No urgent review| K[Select new concept\nTarget zone of proximal development\nmastery 0.4 - 0.7 range]

    J --> L[Question Generator\nLLM call: generate question\nConcept + difficulty target + age level\nAvoid recently seen questions]
    K --> L

    L --> M{Subject requires\nanswer validation?}
    M -->|Math / science| N[Validate expected answer\nSymPy or CAS tool\nRun in parallel with question finalization]
    M -->|Language / history| O[Skip symbolic validation]
    N --> P{Answer valid?}
    P -->|Invalid - LLM error| Q[Regenerate question\nLog hallucination event]
    P -->|Valid| R[Present question to learner]
    O --> R
    Q --> L

    R --> S([Learner responds])
    S --> T[Response Analysis Pipeline\nLLM: classify response\nCorrect / incorrect / partial\nError type + misconception tag\nNext dialogue move]

    T --> U{Response type?}
    U -->|Correct - high confidence| V[Positive reinforcement\nUpdate mastery UP\nExtend spaced repetition interval]
    U -->|Incorrect - known misconception| W[Targeted misconception explanation\nUpdate mastery DOWN\nFlag misconception in learner model]
    U -->|Partially correct or ambiguous| X[Socratic follow-up question\nProbe understanding further\nHold mastery update pending]
    U -->|Correct but reasoning unclear| Y[Ask learner to explain reasoning\nSocratic mode: verify depth of understanding]

    V --> Z[Mastery Updater\nBayesian knowledge tracing\nP(mastery | response, prior)]
    W --> Z
    X --> AA([Follow-up question presented\nLoop back to response])
    Y --> AA

    Z --> AB[Update learner model in Redis\nUpdate spaced repetition interval]
    AB --> AC[Log response to session record\nPostgreSQL async]
    AC --> H
```

---

### Misconception Detection and Progress Reporting

```mermaid
flowchart TD
    A([Response analysis complete\nMisconception tag assigned]) --> B{Misconception detected?}
    B -->|No misconception| C([Normal mastery update\nProceed to next question])
    B -->|Known misconception pattern| D[Log misconception to learner model\nMisconception ID + frequency count\nfirst_seen + last_seen]

    D --> E{Misconception frequency?}
    E -->|First occurrence| F[Provide targeted explanation\nPull from content library\nSpecific to this misconception type]
    E -->|Recurring - seen 3+ times\nfor this concept| G[Escalate: persistent misconception\nSwitch to remediation path\nFall back to prerequisite concept]
    E -->|Recurring across concepts\nsuggests deeper gap| H[Flag for instructor review\nPattern: multiple concepts affected\nSuggest diagnostic session]

    F --> I([Continue session])
    G --> J[Prerequisite remediation\nSelect prerequisite concept\nwith mastery below threshold]
    H --> K[Write to progress report\npersistent misconception alert\nwith evidence pattern]
    J --> I
    K --> I

    A --> L[Nightly progress report pipeline\nPrefect - runs at midnight]
    L --> M[Aggregate session data\nfor each learner - past week]
    M --> N[Compute per-subject metrics\nAccuracy trend + mastery gains\nTime spent + concepts covered\nActive misconceptions]

    N --> O[LLM: generate narrative summary\nFor parent / instructor dashboard\n2-3 paragraph plain English report\nHighlight strengths + gaps]

    O --> P{Report audience?}
    P -->|Parent dashboard| Q[Friendly tone\nHighlight progress + encouragement\nSpecific skill milestones]
    P -->|Instructor dashboard| R[Technical detail\nMastery heatmap across concepts\nMisconception breakdown\nLearning velocity vs class average]

    Q --> S[Store report in PostgreSQL\nNotify via email or push notification]
    R --> S
    S --> T([Parent / instructor sees report])
```

---

## API Design

The system has three distinct API layers: the learner-facing session API, internal service APIs for the adaptation engine components, and the instructor and parent dashboard API.

### 1. External API (Learner-Facing)

All external endpoints require a JWT. Streaming endpoints return SSE for the Socratic dialogue responses so text appears character-by-character.

**Session Management**

```
POST /api/v1/sessions
Body:    { subject_id, goal?: "exam_prep"|"explore"|"review_weak_areas",
           exam_date?: "2026-04-15", target_duration_minutes?: 30 }
Returns: { session_id, recommended_start_concept, spaced_repetition_due_count }

GET  /api/v1/sessions/{session_id}/state     — current session state + progress
DEL  /api/v1/sessions/{session_id}           — end session, flush to PostgreSQL
```

**Questions and Responses**

```
GET  /api/v1/sessions/{session_id}/next-question
Returns: {
  question_id, concept_id, concept_name,
  question_text, difficulty: 1–5,
  question_type: "open_ended"|"multiple_choice"|"numeric"|"code",
  options?: [...],      — for multiple choice
  hint_available: bool,
  is_review: bool       — true if spaced repetition review
}

POST /api/v1/sessions/{session_id}/responses
Body:    { question_id, response_text, time_spent_seconds }
Returns: SSE stream
  event: analysis    data: { correct: bool, error_type?, mastery_delta }
  event: dialogue    data: { token: "Good thinking..." }
  event: done        data: { next_action: "next_question"|"follow_up"|"concept_complete",
                             misconception_detected?: { id, name, explanation } }

POST /api/v1/sessions/{session_id}/hint
Body:    { question_id }
Returns: { hint_text, hint_level: 1|2|3 }   — progressive hints, harder to easier
```

**Learner Profile**

```
GET  /api/v1/learners/me                     — profile + all subjects + mastery overview
GET  /api/v1/learners/me/progress/{subject_id}  — detailed mastery per concept
GET  /api/v1/learners/me/goals               — active goals + progress toward each
POST /api/v1/learners/me/goals               — set new goal
```

### 2. Internal Service APIs

**Learner Model Service**

```
GET  /internal/v1/learner-model/{learner_id}/{subject_id}
Returns: { concepts: [{ concept_id, mastery, last_practiced, review_due_at }] }

POST /internal/v1/learner-model/{learner_id}/{subject_id}/update
Body:    { concept_id, response_correct: bool, difficulty: 1–5 }
Returns: { mastery_before, mastery_after, new_review_interval_days }
```

**Content Selector**

```
POST /internal/v1/content-selector/next-concept
Body:    { learner_id, subject_id, session_goal, session_time_remaining_minutes }
Returns: {
  concept_id, selection_reason: "new_learning"|"spaced_review"|"misconception_remediation",
  target_difficulty: 1–5,
  expected_mastery_gain: 0.0–1.0
}
```

**Question Generator**

```
POST /internal/v1/questions/generate
Body:    { concept_id, difficulty: 1–5, learner_age: int, recent_question_hashes: [...] }
Returns: {
  question_id, question_text, question_type,
  expected_answer, worked_solution,
  misconception_probes: [{ if_response_contains: "...", indicates_misconception: "..." }]
}
```

**Response Analyzer**

```
POST /internal/v1/analyze/response
Body:    { question_id, learner_response, expected_answer, learner_model_snapshot }
Returns: {
  correct: bool,
  error_type?: "computational"|"conceptual"|"incomplete",
  misconception_id?: "...",
  dialogue_move: "affirm"|"hint"|"explain"|"socratic_followup"|"remediate",
  next_message: "...",
  mastery_update: { concept_id, delta }
}
```

### 3. Instructor and Parent API

```
GET  /api/v1/dashboard/learners              — list learners (instructor sees class, parent sees child)
GET  /api/v1/dashboard/learners/{learner_id}/progress
Query:   { subject_id, date_range }
Returns: {
  mastery_heatmap: [{ concept_id, mastery, trend }],
  session_summary: { total_time, questions_answered, accuracy_rate },
  misconceptions: [{ name, frequency, first_seen, last_seen }],
  narrative_report: "..."
}

GET  /api/v1/dashboard/learners/{learner_id}/sessions
Returns: { sessions: [{ date, subject, duration, concepts_covered, accuracy }] }
```

### MCP Server Routing

The learning assistant's tools are exposed as an MCP server so third-party LLM tutoring tools can access the learner model and content generation capabilities. `GET /mcp/v1/tools` exposes tools including `get_learner_mastery` (retrieve the current mastery state for a learner), `generate_practice_question` (create a question for a concept at a given difficulty), and `update_mastery` (log a response and update the learner model). This enables other tools — a parent-facing chatbot, a classroom LLM assistant — to participate in the same personalization layer without building a parallel learner model.

---

## API Gateway & Load Balancing

The API gateway validates JWTs on every request, extracting `learner_id` and `role` (learner, instructor, parent, admin) and forwarding them as trusted headers. Role enforcement at the gateway prevents a parent from calling learner-facing session APIs that are scoped to the learner's own account. Instructor APIs that expose data for multiple learners (the class dashboard) require the instructor role claim in the JWT.

SSL/TLS uses TLS 1.3. Session resumption is particularly valuable for mobile learners who may experience brief network interruptions mid-session — the TLS session ticket allows reconnection without a full handshake, which is important when a learner's response is in flight when a connection drops. The SSE streaming endpoint for dialogue responses maintains a persistent connection; once open, the connection delivers response tokens without additional TLS overhead per token.

Rate limiting is set at the learner level (60 requests per minute, covering the question-response loop), with a higher limit for bulk read requests from the instructor dashboard (500 requests per minute). The question generation endpoint has an additional sub-limit (10 LLM-backed requests per minute per learner) since each question generation call hits the LLM. This prevents a buggy client from burning LLM credits in a tight loop.

Circuit breakers wrap the LLM question generator and response analyzer. If the question generator circuit opens, the system falls back to a question bank (pre-generated questions stored in the content library) rather than on-demand generation — lower variety but fully functional. If the response analyzer circuit opens, responses are evaluated for correctness only (rule-based correct/incorrect) without misconception detection or Socratic dialogue — a degraded but functional experience. The spaced repetition scheduler and content selector are deterministic and run locally without circuit breaker risk.

The learner model service and question generator are the most latency-sensitive internal services — both are on the critical path for the next-question response. Internal load balancers distribute requests across multiple instances of each service. Least-connections routing is used since LLM calls have high variance in response time; least-connections prevents new requests from piling up on instances already waiting on slow LLM calls.

---

## Key Design Decisions & Trade-offs

**On-demand question generation over a fixed question bank.** Fixed question banks have a finite size — learners who practice extensively eventually exhaust the bank and see repeated questions, which undermines engagement and signals that they are "gaming" the system rather than learning. On-demand LLM generation produces unlimited novel questions. The trade-offs are cost (each question generation costs a few cents in LLM calls), latency (1–3 second generation time), and occasional quality issues (the LLM occasionally generates questions with errors, addressed by the symbolic validation step for math). The quality-cost-variety trade-off strongly favors generation over a static bank for any learner who practices beyond the initial few sessions.

**Bayesian knowledge tracing over simple scoring.** A simple approach would track a learner's score (80% correct on addition) and adapt difficulty based on that. Bayesian knowledge tracing models the learner's mastery as a latent variable and uses each response as evidence to update the estimate, accounting for guessing (a learner can get a question right by chance without knowing the concept) and slipping (a learner can get a question wrong despite knowing it). This produces more accurate mastery estimates, especially for short question sequences, and drives better content selection decisions. The trade-off is implementation complexity — BKT requires calibrated parameters (learning rate, slip rate, guess rate) per concept, which need to be fit from historical data.

**Socratic dialogue mode as the default interaction style.** Most tutoring systems immediately reveal the correct answer after an incorrect response. Socratic dialogue instead responds with a follow-up question that guides the learner toward the correct reasoning — "What do you think would happen if the value were negative?" rather than "That is incorrect; the correct answer is -7." This develops deeper understanding and metacognitive skills but requires more turns per concept and may frustrate learners who want direct feedback. The system defaults to Socratic mode but allows the learner to request direct feedback if they prefer, treating this as a preference signal that is stored in the learner profile.

**Per-learner forgetting rate estimation.** Standard spaced repetition systems (Anki, SuperMemo) use fixed forgetting rate parameters. Learners differ significantly in how fast they forget different types of content — a learner with strong working memory may retain math procedures much longer than a learner who benefits from more frequent review. Estimating the forgetting rate per learner-concept pair from response history personalization produces more accurate review scheduling. The trade-off is that estimating a reliable forgetting rate requires sufficient response history — new learners get a default forgetting rate that is updated as more data accumulates.

**Single knowledge graph per subject vs. learner-specific graphs.** A shared knowledge graph (the same prerequisite structure for all learners in a subject) is simpler to maintain and ensures curriculum quality. In principle, a learner-specific graph could reflect unusual knowledge gaps (a learner who somehow knows advanced algebra but not basic fractions). In practice, curriculum dependency structures are reasonably universal, and the learner model's mastery estimates handle the individual variation without needing to modify the graph structure itself. One shared, well-maintained graph per subject is the right trade-off over the operational complexity of per-learner graph modifications.

**Spaced repetition as a first-class session component, not an afterthought.** Many learning apps implement spaced repetition as a separate "review" mode that learners must consciously choose. If it is not integrated into the main session flow, learners consistently skip review in favor of new content and forget previously mastered material. The design here interleaves spaced repetition items into every session automatically — the content selector treats high-priority review items as competitive with new learning, so review happens naturally rather than requiring explicit learner action.

---

## Failure Modes & Mitigations

**Learner model corruption.** If a bug in the mastery updater causes mastery estimates to drift (all concepts becoming 1.0, or underflow to 0.0), the content selector will either stop presenting new content (everything "mastered") or regress the learner to beginner content. Mitigation: mastery estimates are bounded [0, 1] by the update logic, and a nightly consistency check validates that no learner's mastery distribution is pathological. Anomalous distributions (all concepts above 0.95 for a new learner, all concepts below 0.1 for an experienced learner) trigger an alert and a manual review of the learner model.

**LLM question generation producing incorrect answers.** For math and science, the LLM occasionally generates a question where the expected answer is wrong (a computational error). A learner marked as "incorrect" for giving the right answer is a damaging experience that erodes trust. Mitigation: symbolic validation via SymPy for math questions catches these errors before the question is presented. For non-math questions, two LLM calls on different questions serve as cross-validation — if the second call produces a different expected answer, the question is flagged for human review before entering the question pool.

**Misconception misclassification.** The response analyzer may incorrectly attribute an error to a specific misconception, leading to an irrelevant misconception explanation that confuses the learner. Mitigation: misconception detection uses both LLM classification and pattern matching against known misconception signatures (specific error patterns that reliably indicate a given misconception). Cases where the two methods disagree are treated as "unknown error type" rather than forcing a classification — a generic "let's try a different approach" response is safer than an incorrect misconception explanation.

**Knowledge graph staleness after curriculum update.** If the curriculum team updates the knowledge graph (adding a new prerequisite edge, changing concept order) while active learner models reference the old graph structure, the content selector may make recommendations that are incoherent against the new graph. Mitigation: knowledge graph updates are versioned, learner models are tagged with the graph version they were created against, and a migration step updates the mastery estimates to the new graph structure before the new graph takes effect. Breaking changes to the graph (removing a concept, fundamentally restructuring prerequisites) trigger a batch migration rather than a silent swap.

**Engagement drop-off during long sessions.** Learners who practice for too long in a single session show accuracy decay — response quality degrades as fatigue sets in. The system should not continue escalating difficulty or logging these degraded responses as evidence of poor mastery. Mitigation: the content selector tracks session duration and accuracy trend. When accuracy drops significantly from the session baseline or the session exceeds the target duration, the system gently winds down: switching to easier review material, offering encouragement, and suggesting ending the session. Responses from the session's degraded final portion are down-weighted in the mastery update.

---

## Scaling Considerations

The learner model service is the most heavily read component — it is accessed on every content selection step, multiple times per session. At thousands of concurrent active learners, the Redis cluster must handle high read throughput on the learner model hashes. Redis Cluster partitions learner model data across nodes by learner ID, ensuring that a single learner's session always hits the same shard and no cross-shard coordination is needed for session reads. Each shard is replicated for read scale-out — content selection reads go to replicas, mastery writes go to the primary.

The question generator is the highest latency component and the largest LLM cost. The generated question pool cache absorbs the majority of repeat requests for popular concept-difficulty combinations. For a subject with 200 concepts and 5 difficulty levels, the cache covers 1,000 distinct combinations — a pool of 10 questions per combination requires 10,000 LLM calls to warm, after which repeat requests are free until the pool is exhausted. Refilling the pool asynchronously (triggered when pool depth drops below 3 remaining questions) ensures the cache is never cold when a learner requests a question.

The knowledge graph query — "what are the frontier concepts for this learner" — involves graph traversal that can be expensive for large curricula. Caching traversal results per learner-mastery-state-hash in Redis handles the read load for active sessions. For curriculum graphs with hundreds of concepts, the traversal itself takes under 10ms in PostgreSQL with recursive CTEs and appropriate indexes — it is only at thousands of concepts that a dedicated graph database becomes necessary.

Progress report generation is a write-heavy analytics workload that should not compete with the operational database. The ETL to the data warehouse isolates analytics queries. Instructor dashboards that need real-time mastery heatmaps for a class of 30 learners load precomputed summary rows per learner from PostgreSQL, not raw session data — the nightly summary job materializes these aggregates so instructor queries are fast reads rather than live aggregations.

---

## Tech Stack

**Backend:** Python with FastAPI for the async API layer. The LLM calls (question generation, response analysis) are I/O-bound and benefit from async handling. Celery for background jobs (nightly spaced repetition recalculation, progress report generation). LangChain handles the response analysis chain and the Socratic dialogue generation loop cleanly; its conversation memory primitives map naturally to the session turn history.

**AI layer:** GPT-4o for question generation and response analysis (needs strong reasoning for mathematics and science). GPT-4o mini for simpler tasks: hint generation, direct correct/incorrect classification on multiple-choice responses, and progress narrative summaries where cost matters more than reasoning depth. SymPy for symbolic validation of math answers.

**Learner model:** A custom Bayesian Knowledge Tracing implementation in Python, with parameters initialized from defaults and refined per learner from historical data. The BKT update runs entirely in the API server process — no LLM call needed — so it adds under 1ms to the response path.

**Knowledge graph:** PostgreSQL with recursive CTEs for knowledge graph traversal at typical scale (under 500 concepts per subject). Neo4j if the curriculum expands to thousands of interconnected concepts where native graph traversal is significantly faster.

**Storage:** PostgreSQL for the learner model store, session records, knowledge graph, and content library metadata. Redis Cluster for the active learner model cache, question pool cache, and spaced repetition queue. S3 for content files (worked examples, misconception explanations). BigQuery or Redshift for longitudinal analytics.

**UI:** React with Next.js for the web application. React Native for the mobile apps. The SSE streaming endpoint delivers Socratic dialogue responses character-by-character for a conversational feel. A math rendering library (KaTeX) handles mathematical notation in questions and solutions.

---

## Cost Considerations

Question generation and response analysis are the dominant LLM cost drivers. A typical session of 30 questions generates roughly 30 question generation calls and 30 response analysis calls. Each question generation call uses approximately 600 tokens (concept description, schema, recent questions) and generates 300 tokens (question text plus expected answer). Each response analysis uses 800 tokens (question, expected answer, learner response, misconception patterns) and generates 200 tokens (classification plus next dialogue move). At GPT-4o pricing, a 30-question session costs roughly $0.15–$0.25 in LLM costs.

The question pool cache is the most important cost lever: if 80% of question generation requests are served from cache, LLM costs for question generation drop by 80%. Investing in a warm, well-maintained question pool cache (pre-generating questions for popular concept-difficulty combinations during off-peak hours) has a direct and significant cost impact.

Response analysis is harder to cache because every learner's response is unique. Routing simple responses (short numeric answers, multiple-choice selections) through a rule-based correct/incorrect check rather than an LLM call saves cost for the subset of questions where LLM reasoning is not needed. LLM analysis is reserved for open-ended responses where misconception detection and Socratic dialogue genuinely add value.

Progress report generation runs nightly, generates one narrative summary per learner per week, and uses GPT-4o mini (sufficient for narrative generation). At thousands of learners, this is a modest weekly cost. The analytics queries (aggregating session data) run on the data warehouse where compute is cheap at scale.

---

## Monitoring & Observability

**Learning outcome metrics** are the ground truth for system quality. Track: average mastery gain per session (do learners actually learn more after each session?), time-to-mastery per concept (how many sessions does it take a typical learner to master a concept?), retention rate (what fraction of mastered concepts are retained a week later?), and misconception resolution rate (once a misconception is detected, how long does it take to resolve?). These metrics require longitudinal data — they cannot be evaluated in a single session — and should be tracked as weekly cohort statistics.

**Engagement metrics** signal whether the experience is compelling. Track: session completion rate (what fraction of started sessions complete the planned duration?), return rate (what fraction of learners return for another session within a week?), and response time distribution (how long does it take learners to respond to questions — very fast responses on hard questions might indicate guessing). Sudden drops in engagement metrics sometimes precede quality issues that are not yet visible in outcome metrics.

**LLM call observability** captures token count, latency, and model version for every question generation and response analysis call. Token count growing over time usually means the prompt is accumulating excess content (too many few-shot examples, overly verbose system prompt) and needs trimming. Response analysis latency distribution is critical — the p95 latency determines the slowest 5% of learner interactions, and a tail above 5 seconds is a perceptible negative experience.

**Spaced repetition effectiveness** is a distinctive metric for this system. Track: the percentage of review sessions where the learner correctly recalls a concept (high is good — the review schedule is intercepting forgetting correctly), the average decay before recall fails (the review interval is set too long if learners are consistently failing reviews), and the distribution of review intervals across learners (very short intervals suggest the forgetting model is too pessimistic; very long intervals suggest it is too optimistic). These metrics should be computed per concept type (procedural math vs. factual recall vs. conceptual understanding), since optimal review intervals differ significantly across content types.
