# Design a Multi-Agent Workflow System Where Agents Collaborate on Complex Tasks

## Overview

A multi-agent workflow system decomposes complex tasks into subtasks, assigns them to specialized agents, coordinates execution (parallel where possible, sequential where dependencies require it), and aggregates results into a coherent final output. A typical request flows like this: a user submits a high-level task (for example, "research competitors in the market, analyze their pricing, and produce a strategic report"), an orchestrator agent decomposes it into subtasks, spawns specialized sub-agents for each subtask (a research agent, a pricing analysis agent, a writing agent), coordinates their execution with shared memory, enforces human-in-the-loop checkpoints at key decision points, and routes the consolidated output back to the user. What makes multi-agent systems hard is not the individual agents — it's the coordination: managing shared state, handling inter-agent dependencies, propagating errors across agent boundaries, and keeping the system observable enough that engineers can debug what happened when something goes wrong. This design covers all of those concerns.

---

## Requirements

### Functional

The system accepts complex, multi-step tasks expressed in natural language. An orchestrator decomposes the task into subtasks based on the task structure and available specialist agents. Subtasks can execute in parallel when they have no dependencies, or sequentially when one subtask's output is another's input. Agents have access to a tool registry — web search, code execution, database queries, file I/O, external API calls — and use tools to complete their subtasks. Agents share a common memory space for the current task: a scratchpad where intermediate results, retrieved data, and partial analyses are stored and readable by all agents working on the task. Human-in-the-loop checkpoints allow a human to review, approve, or redirect the plan before consequential tool calls (e.g., before an agent sends an email or modifies a database). The system produces a structured output log that traces every agent's reasoning steps, tool calls, and intermediate outputs so the task execution is auditable and debuggable. Users can pause, resume, and modify running tasks.

### Non-Functional

Task decomposition and agent spawning should happen within seconds of task submission — the user should see the execution plan before agents begin working. Individual agent turns (one model call plus tool executions) should complete within 30 seconds. Total task completion time depends on task complexity — simple tasks in under 5 minutes, complex multi-step research tasks in 15–30 minutes. The system must handle concurrent tasks from multiple users without agents across different tasks sharing state. Agent execution failures must be recoverable — a sub-agent that fails should be retried or rerouted without failing the entire task. All agent reasoning, tool calls, and intermediate outputs must be logged with enough fidelity to reconstruct exactly what happened during any execution. The system supports tasks that run for hours (long-horizon tasks) by persisting state durably between agent steps.

---

## High-Level Architecture

```
                         CONTROL PLANE

  User Task Submission
           │
           ▼
     Task Orchestrator
   (decompose + plan + spawn)
           │
     ┌─────┴──────────────────┐
     ▼                        ▼
  Sequential              Parallel
  Execution Chain         Execution Fan-out
     │                        │
     ▼                        ▼
  Agent A              Agent B   Agent C
  (specialist)         (spec.)   (spec.)
     │                    │         │
     └──────────┬──────────────────┘
                ▼
         Shared Memory
        (task scratchpad)
                │
                ▼
       Human Review Gate
   (checkpoint before actions)
                │
                ▼
       Result Aggregator
     (merge + synthesize)
                │
                ▼
         Final Output
           to User


                         SUPPORT PLANE

  ┌─────────────────────────────────────┐
  │         Tool Registry               │
  │  web_search / code_exec / DB /      │
  │  file_io / external APIs            │
  └─────────────────────────────────────┘

  ┌─────────────────────────────────────┐
  │      Observability Layer            │
  │  trace_id / step_log / token_cost   │
  │  LangSmith / Langfuse / Arize       │
  └─────────────────────────────────────┘

  ┌─────────────────────────────────────┐
  │      Durable State Store            │
  │  Redis (hot) / PostgreSQL (persist) │
  └─────────────────────────────────────┘
```

---

## Key Components

**Task Orchestrator** is the system's central planner. It receives the user's natural-language task, calls the planning LLM with a structured decomposition prompt, and produces an execution plan: a list of subtasks with their dependencies, the agent type best suited for each, and any checkpoints that require human approval before proceeding. The orchestrator owns the master execution state — it knows which subtasks are pending, running, completed, or failed, and it decides when to spawn the next wave of agents based on dependency satisfaction. In LangGraph terms, the orchestrator is the root node of the execution graph that dispatches to child nodes. The orchestrator model does not need to be the largest available — GPT-4o mini with a well-structured planning prompt is often sufficient for decomposition, reserving the frontier model for agents that require deep reasoning or complex synthesis.

**Specialist Agents** are LLM instances scoped to a specific subtask with a specific set of tools. A research agent has access to web search and document retrieval. A code agent has access to a code interpreter (sandboxed Python execution). A data analysis agent has access to SQL query tools and data visualization. A writing agent synthesizes results into polished text with no tool access needed. Each agent operates in a ReAct loop: reason → act (call a tool) → observe (receive result) → reason again, until it determines its subtask is complete. Specialization matters because it reduces prompt size (the agent's system prompt covers only its role and its tools) and reduces hallucination risk (a research agent focused on retrieval is less likely to confabulate than a general-purpose agent asked to do everything).

**Shared Memory / Task Scratchpad** is the communication substrate between agents working on the same task. It is a structured document in Redis keyed by task ID, holding: the original task decomposition and execution plan, completed subtask outputs labeled by subtask ID, retrieved documents and data that multiple agents may need to reference, and a free-form scratchpad section where agents can write intermediate notes. Agents read from shared memory to build context for their subtask (the research agent's output is available to the writing agent before the writing agent starts), and they write to shared memory when their subtask completes. The shared memory model avoids the complexity of direct agent-to-agent messaging — agents communicate through the shared state rather than calling each other, which makes the system easier to observe and debug.

**Human-in-the-Loop Gates** are checkpoints in the execution plan where the system pauses and presents a summary to the human operator before proceeding. Gates fire at configurable points: before any tool call that writes to an external system (sending an email, modifying a database, posting to an API), at the end of the planning phase (so the user can approve the decomposition before work begins), and optionally after each major subtask completes (for tasks where course corrections mid-execution are valuable). The gate presents the completed work so far, the pending actions, and a risk assessment. The human can approve, reject (causing a replanning step), or modify the plan inline. Gates are implemented as durable checkpoints — the task state is fully persisted when a gate fires, so the system can pause for hours or days waiting for human approval without losing progress.

**Result Aggregator** takes the outputs of all completed subtasks and produces the final task output. For some tasks this is a synthesis LLM call (the writing agent receives all research outputs and produces a unified report). For others it is a structured merge (a data pipeline where each agent produces one table, the aggregator joins them). The aggregator also validates completeness — it checks that all required subtasks completed successfully before finalizing output, and triggers re-execution of failed subtasks if retries are available.

**Tool Registry** is the centralized catalog of every tool available to agents. Each tool has a JSON schema defining its input parameters and return type, a description in natural language for the LLM to understand when to use it, an authorization policy (which agents can call which tools, to prevent a research agent from accidentally invoking a database write tool), and execution telemetry hooks for cost and latency tracking. Tool calls are validated against the schema before execution — malformed tool calls from the LLM are rejected with a correction prompt rather than executed with bad parameters.

---

## Data Flow

1. A user submits a task via the web UI or API. The task is assigned a unique task ID and written to PostgreSQL with status "planning."
2. The orchestrator loads the task and calls the planning LLM with a decomposition prompt. The plan is returned as a structured JSON with subtasks, dependencies, agent assignments, and checkpoint locations. The plan is written to Redis (active task state) and PostgreSQL (durable record).
3. The orchestrator identifies the first wave of subtasks — those with no unfulfilled dependencies — and spawns the corresponding agents by enqueuing them to the agent execution queue.
4. Each spawned agent reads its subtask definition, the relevant sections of shared memory (prior completed subtask outputs it depends on), and its tool list, then enters the ReAct execution loop.
5. Within the ReAct loop, the agent calls the planning LLM to reason about its next step, emits a tool call if needed, executes the tool via the tool registry, receives the result, and loops until it determines the subtask is complete.
6. Each agent turn (one LLM call plus any tool calls) is logged as a step record: trace ID, agent ID, subtask ID, LLM input (prompt + context), LLM output (reasoning + tool call), tool call parameters, tool result, and token cost. This is the full observability record.
7. When an agent completes its subtask, it writes its output to the shared memory scratchpad and updates the subtask status in Redis to "complete."
8. The orchestrator polls completed subtasks (or is notified via a Redis pub/sub channel) and checks whether any new subtasks have all dependencies satisfied — if so, it spawns the next wave of agents.
9. If a human-in-the-loop gate is reached, the orchestrator writes the task to a "pending human review" state, notifies the user via the configured channel, and halts agent spawning for the task until the human responds.
10. Once all subtasks complete, the result aggregator is called. It reads all subtask outputs from shared memory and produces the final output.
11. The final output is written to PostgreSQL, the task status is updated to "complete," and the user is notified.

---

## Workflow Orchestration

Workflow orchestration is the core intellectual challenge in a multi-agent system. The orchestration layer needs to express task dependencies, manage parallel and sequential execution, handle agent failures, enforce checkpoints, and — critically — be able to resume mid-task after a failure or system restart without losing progress.

**LangGraph** is the most appropriate orchestration framework for this system. LangGraph models agent workflows as directed graphs where nodes are agent steps and edges are transitions conditioned on the output of each step. This maps naturally to multi-agent workflows: the orchestrator is the root node, subtask agents are child nodes, conditional edges represent dependency checks, and human gate nodes pause the graph and resume on approval. LangGraph's built-in checkpointing stores the full execution state at each node transition — if the process crashes, the graph can be resumed from the last checkpoint without re-executing completed steps. This is the key property that makes LangGraph appropriate for long-horizon tasks that run for hours.

The alternative to LangGraph — building the orchestration logic from scratch with Celery or a custom state machine — provides more control but requires implementing checkpointing, fan-out/fan-in, and conditional branching manually. For simple workflows this is reasonable. For multi-agent workflows with complex dependency graphs, conditional replanning, and durable state requirements, LangGraph's abstractions reduce the amount of plumbing code significantly.

For parallel execution, the orchestrator uses LangGraph's native support for fan-out (spawning multiple subgraph nodes that execute concurrently) and fan-in (waiting for all parallel nodes to complete before proceeding to the dependent node). The execution runtime uses async Python with asyncio to run concurrent agent turns — multiple agents working in parallel on the same task share the event loop but do not block each other. For CPU-bound tool executions (sandboxed code execution, heavy data processing), these are dispatched to separate processes or Celery workers to avoid blocking the async event loop.

**AutoGen** is the alternative worth mentioning. Microsoft's AutoGen framework focuses on the conversational multi-agent pattern — agents communicate with each other in a structured conversation, with a human proxy agent representing the human-in-the-loop position. AutoGen is particularly strong for dialogue-centric workflows where agents negotiate, critique each other, or build iteratively. LangGraph is better for workflows where the execution structure is graph-like with explicit dependencies and checkpoints. In practice many teams use LangGraph for orchestration and AutoGen-style patterns within individual agents that need internal critique loops.

---

## Database Design

A multi-agent system requires storage that can handle three distinct concerns: the ephemeral, high-throughput state of actively running agents; the durable, queryable record of completed tasks; and the rich, semi-structured execution logs that make observability possible.

**Redis** is the hot-path execution state store. It holds the active task state (current execution plan, subtask statuses, blocked/running/complete), the shared memory scratchpad for each active task, and the checkpoint state for LangGraph — the serialized graph state at each node transition. Redis's sub-millisecond reads matter because agents read from shared memory before every subtask, and the orchestrator polls task state frequently during active execution. Task state TTLs in Redis are set to 4 hours — long enough for complex tasks to complete, short enough that abandoned tasks do not accumulate indefinitely. If a task exceeds the TTL (system failure during a gate wait), it is recoverable from PostgreSQL.

**PostgreSQL** is the durable operational record. It holds the task registry (every submitted task with its user, submission time, current status, and reference to the execution plan), the execution plan (the structured decomposition with subtasks, dependencies, agent assignments, checkpoints), the subtask completion records (output summaries, completion time, agent type used), human review gate records (what was presented, the human's decision, timestamp), and the final output record. PostgreSQL's ACID guarantees matter for the task and subtask status records — when an agent completes, the subtask status update and the shared memory write should be atomic relative to the orchestrator's dependency check. The relational schema also makes task history queryable in useful ways: "which tasks in the last 30 days required human intervention at gates," "what is the average completion time by task type."

**NoSQL Document Store — MongoDB** handles the full execution trace logs. Each agent step generates a rich log record: the full LLM prompt (which can be several thousand tokens), the full LLM response, tool call parameters and results, reasoning trace, and token costs. These records are large (5–50KB each) and numerous (a complex 20-subtask workflow might generate 100–200 step records), and they do not benefit from relational joins — the query pattern is always "give me all steps for task X" or "give me all steps for agent Y in the last hour." MongoDB's document model fits this access pattern naturally. A TTL index on the logs collection (90-day retention) prevents indefinite growth.

**Vector Database — Qdrant or pgvector** stores semantic representations of past task execution patterns. When a new task is submitted, a semantic search over past similar tasks surfaces relevant execution plans that succeeded — the orchestrator can use these as few-shot examples when planning the new task. This "episodic memory" of past executions is the mechanism that makes the system smarter over time: it learns from successful task decompositions and reuses them as templates.

---

## Caching Strategy

The highest-value cache in a multi-agent system is the tool result cache. Many agent executions call the same tools with the same parameters — a research agent searching for "competitors in the cloud infrastructure market" and a separate analysis agent searching for "cloud infrastructure market leaders" may produce overlapping web search calls. Tool results are cached in Redis keyed by a hash of the tool name and input parameters, with TTL varying by tool type: web search results at 1 hour (web content changes frequently), database query results at 5 minutes (data may be updated), and static reference data queries at 24 hours. A cache hit on a tool call eliminates both the tool execution latency and the external API cost. At moderate task volumes where similar tasks are submitted frequently, tool cache hit rates of 15–30% are realistic.

LLM planning call results for task decomposition are cached by a semantic hash of the task description. When a new task is "semantically similar" (cosine similarity above 0.92) to a previously decomposed task, the cached execution plan is presented to the orchestrator as a starting point rather than regenerating from scratch. This saves an expensive frontier model call at planning time and often produces better results because the cached plan has a track record of success. The orchestrator still reviews the cached plan and adapts it to the specific task before executing.

Shared memory reads within a task are served from Redis, which is already a cache layer. The additional caching consideration is that individual subtask output summaries — the synthesized result of a completed agent's work — are cached with a hash of the subtask ID and the input state. If a subtask is re-executed (retried after failure, or re-run due to human feedback requesting different output), the cache is invalidated for that subtask while all other subtask results remain valid.

---

## Session Management

Multi-agent workflows are fundamentally different from interactive sessions: they can run for minutes or hours, they involve multiple asynchronous agents rather than a single synchronous user, and the "session" needs to survive process restarts.

Task lifecycle management replaces traditional session management here. Each submitted task gets a task ID that serves as the session key. Task state progresses through defined states: `planning → executing → awaiting_review (at gates) → executing → complete/failed`. Transitions between states are written to PostgreSQL in a single transaction with the state change, timestamp, and actor (system or human user who approved a gate). This state machine is the audit record of what happened at each checkpoint.

For human gate interactions, the system creates a gate record keyed by task ID and gate sequence number. When the orchestrator reaches a gate, it writes the gate record to PostgreSQL (what was presented to the human, when the gate was reached), sends the notification to the user (email, Slack, or in-app), and suspends agent execution for the task. The user's response (approve / reject / modify with instructions) updates the gate record and releases the task back to executing state. Gate records are retained permanently — they are the human-in-the-loop paper trail for compliance and audit.

Long-horizon task recovery works through LangGraph's checkpoint mechanism: the serialized graph state is written to Redis at every node transition, and the full task and subtask records live in PostgreSQL. If the execution process crashes, on restart it scans PostgreSQL for tasks in "executing" status, reloads their LangGraph checkpoints from Redis, and resumes execution from the last successful checkpoint. If the Redis checkpoint has expired, the task can be reconstructed from the PostgreSQL subtask completion records — re-running only the subtasks that do not have completion records, reusing the outputs of subtasks that completed before the crash.

---

## Flow Diagrams

### Task Orchestration and Execution

```mermaid
flowchart TD
    A([User submits task via API]) --> B[API writes task to PostgreSQL\nstatus = planning\nAssign task_id]
    B --> C[Orchestrator loads task\nCalls planning LLM\nDecompose into subtasks + dependencies]
    C --> D{Plan includes\nhuman review gate\nat start?}

    D -->|Yes - risky / complex task| E[Present plan to user\nAwait approval\ntask status = awaiting_review]
    D -->|No| F[Save plan to Redis + PostgreSQL\nIdentify first wave\nsubtasks with no dependencies]

    E --> G{Human decision?}
    G -->|Reject plan| H[Return to orchestrator\nReplan with human feedback]
    G -->|Modify plan| H
    G -->|Approve| F
    H --> C

    F --> I[Spawn first wave agents\nEnqueue to agent execution queue]
    I --> J[Agent dequeues subtask\nLoads shared memory\nEnters ReAct loop]

    J --> K[Agent calls planning LLM\nReason: what is the next step?]
    K --> L{LLM output type?}
    L -->|Tool call emitted| M[Validate tool call\nagainst tool JSON schema]
    M --> N{Validation passes?}
    N -->|No| O[Return error + correction prompt\nback to agent LLM]
    O --> K
    N -->|Yes| P[Check tool result cache\nRedis keyed by tool + params]

    P --> Q{Cache hit?}
    Q -->|Yes| R[Return cached result\nno tool execution]
    Q -->|No| S[Execute tool\nweb search / code exec / DB query]
    S --> T[Cache result in Redis\nwith tool-specific TTL]
    T --> R
    R --> K

    L -->|Subtask complete| U[Write subtask output\nto shared memory Redis]
    U --> V[Update subtask status\nPostgreSQL: complete]
    V --> W[Log step records to MongoDB\nfull trace: prompt / response / tools]

    W --> X[Orchestrator checks\ndependency graph\nAny new subtasks unlocked?]
    X --> Y{More subtasks\npending?}
    Y -->|Yes + no gate| I
    Y -->|Yes + gate| E
    Y -->|No - all complete| Z[Result Aggregator\nread all subtask outputs\nfrom shared memory]

    Z --> AA[Synthesis LLM call\nproduce final output]
    AA --> AB[Write final output\nto PostgreSQL\ntask status = complete]
    AB --> AC([Notify user\nTask complete])
```

---

### Agent ReAct Loop with Error Handling

```mermaid
flowchart TD
    A([Agent assigned subtask]) --> B[Load subtask definition\n+ shared memory context\n+ tool list]
    B --> C[Build agent prompt:\nsystem role + context +\nconversation history]
    C --> D[LLM inference\ncurrent turn]

    D --> E{Output type?}
    E -->|Tool call| F[Parse tool call JSON]
    F --> G{Schema valid?}
    G -->|Invalid| H[Add correction message:\nTool call format error\nExpected: schema X]
    H --> D
    G -->|Valid| I{Tool authorized\nfor this agent?}
    I -->|Not authorized| J[Add error: agent role\nnot permitted to call this tool]
    J --> D
    I -->|Authorized| K[Execute tool\nvia tool registry]

    K --> L{Tool execution\nsucceeded?}
    L -->|Error - retryable| M[Retry with backoff\nmax 3 attempts]
    M --> L
    L -->|Error - terminal| N[Add tool error to context\nAgent must reason about failure]
    N --> D
    L -->|Success| O[Add tool result to context\nincrement turn count]
    O --> P{Turn limit\nexceeded? > 20}
    P -->|Yes| Q[Escalate to orchestrator\nSubtask failed: turn limit]
    P -->|No| D

    E -->|Final answer| R[Parse subtask output\nvalidate completeness]
    R --> S{Output\nsatisfies\nsubtask requirements?}
    S -->|No - missing required fields| T[Add completion check failure\nAsk agent to complete missing items]
    T --> D
    S -->|Yes| U[Write to shared memory\nMark subtask complete]
    U --> V([Return to orchestrator])

    E -->|Stuck / confused| W[Add clarification prompt:\nrephrase what is needed]
    W --> D
```

---

### Human-in-the-Loop Gate Flow

```mermaid
flowchart TD
    A([Orchestrator reaches\nhuman review gate]) --> B[Write gate record to PostgreSQL\ngate_id, task_id, sequence_number\nstatus = pending]
    B --> C[Summarize context:\nwork done so far\npending actions\nrisk assessment]
    C --> D[Send notification\nto user:\nSlack / email / in-app]
    D --> E[Set task status =\nawaiting_review in Redis]
    E --> F[Halt agent execution\nfor this task]

    F --> G{Human responds\nwithin SLA?}
    G -->|SLA exceeded| H[Escalate notification\nSend to manager / fallback approver]
    H --> G
    G -->|Human approves| I[Update gate record:\nstatus = approved\napproved_by + timestamp]
    G -->|Human rejects| J[Update gate record:\nstatus = rejected + reason]
    G -->|Human modifies| K[Update gate record:\nstatus = modified\nmodification instructions stored]

    I --> L[Resume task execution\nspawn next wave of agents]
    J --> M[Return to orchestrator\ntrigger replanning\nwith rejection reason as context]
    K --> N[Return to orchestrator\ntrigger replanning\nwith modification instructions]

    M --> O[Orchestrator calls planning LLM\nwith feedback to produce revised plan]
    N --> O
    O --> P{Revised plan requires\nanother gate?}
    P -->|Yes| A
    P -->|No| L
    L --> Q([Task execution continues])
```

---

## API Design

The multi-agent system has four API surfaces: the user-facing task management API, internal service APIs for agent execution and tool dispatch, an event streaming API for real-time task progress, and webhook endpoints for human review notifications.

### External API (User-Facing)

All endpoints require a JWT in `Authorization: Bearer`. Task visibility is scoped to the submitting user by default, with optional team-level sharing for collaborative workflows.

```
POST /api/v1/tasks                            — submit a new task
Body:    { description, context?: {...}, checkpoints: "auto"|"always"|"never", priority: "normal"|"high" }
Returns: 202 Accepted, { task_id, status: "planning", estimated_steps }

GET  /api/v1/tasks/:id                        — task status and current state
Returns: { task_id, status, plan, subtasks: [{ id, name, status, agent_type }],
           current_step, elapsed_ms, estimated_remaining_ms }

GET  /api/v1/tasks/:id/trace                  — full execution trace (paginated)
Returns: { steps: [{ step_id, agent_id, subtask_id, reasoning, tool_calls, output, timestamp, tokens }] }

GET  /api/v1/tasks/:id/output                 — final output (once complete)
Returns: { output, format, subtask_outputs: {...}, total_cost_usd, duration_ms }

POST /api/v1/tasks/:id/cancel                 — cancel a running task
POST /api/v1/tasks/:id/gate-response          — respond to a human review gate
Body:    { gate_id, decision: "approve"|"reject"|"modify", modification_instructions? }

SSE  /api/v1/tasks/:id/stream                 — real-time progress stream
  event: subtask_started   data: { subtask_id, agent_type, name }
  event: subtask_complete  data: { subtask_id, output_summary }
  event: gate_reached      data: { gate_id, summary, pending_actions }
  event: task_complete     data: { output_summary, duration_ms, cost_usd }
```

### Internal Service APIs

These run inside the private network with mTLS service-to-service authentication.

The agent execution service manages the ReAct loop for individual agents. It is called by the orchestrator when a subtask is ready for execution and returns when the subtask completes or fails.

```
POST /internal/v1/agents/execute
Body:    { task_id, subtask_id, agent_type, context_keys: [...], tools_allowed: [...] }
Returns: { status: "complete"|"failed", output, steps_taken, tokens_used, cost_usd }
```

The shared memory service provides a structured read/write interface for the task scratchpad, ensuring atomic updates and maintaining a version history.

```
GET  /internal/v1/tasks/:id/memory            — read full shared memory for task
GET  /internal/v1/tasks/:id/memory/:key       — read specific key
POST /internal/v1/tasks/:id/memory/:key       — write key (atomic upsert)
Body:    { value, written_by: agent_id }
```

The tool dispatch endpoint handles all tool executions with schema validation, authorization checks, caching, and telemetry.

```
GET  /internal/v1/tools                       — list tools with schemas and auth policies
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, agent_id, task_id, subtask_id }
Returns: { result, cached: bool, execution_ms, cost_usd?, error? }
```

### MCP Server Routing

The tool registry also serves as an MCP server for external LLM hosts that want to invoke the multi-agent system's tools directly.

```
GET  /mcp/v1/tools                            — tool discovery
POST /mcp/v1/tools/call
Body:    { name, arguments: {} }
Returns: { content: [{ type: "text", text: "..." }] }
```

---

## API Gateway & Load Balancing

Task execution is long-running — a task submitted through the API may execute for 30 minutes with status updates streamed back via SSE. The gateway must support long-lived SSE connections alongside short-lived REST requests, which means timeout configuration matters: the default gateway timeout for request-response endpoints is 30 seconds, but SSE connections must remain open for the duration of the task (up to hours).

JWT validation at the gateway extracts the user ID and team ID from the token and forwards them as trusted headers. The task scoping check (a user can only access tasks they submitted or that were shared with their team) is enforced in the API server based on these headers — the gateway does not enforce business-level authorization, only authentication. Internal service-to-service calls use mTLS with Vault-issued short-lived certificates (24-hour TTL), providing mutual authentication without application-level token management.

SSL/TLS terminates at the gateway with TLS 1.3 enforced. For SSE connections, TLS session resumption is critical — a client that briefly loses connectivity and reconnects should resume the TLS session without the full handshake latency, especially since task progress events may be time-sensitive. HSTS with a one-year max-age and `includeSubDomains` is set on all responses.

Load balancing for the API tier uses least-connections routing. The SSE task stream endpoints are long-lived and hold connections open, so round-robin would create uneven connection distribution. Least-connections sends new SSE requests to the least-loaded instance. The agent execution tier is stateless with respect to any individual request (all task state lives in Redis and PostgreSQL), so load balancing there uses standard round-robin.

Throttling uses token buckets in Redis at two levels: per-user task submission (max 10 concurrent active tasks per user) to prevent a single user from monopolizing the agent execution pool, and per-user tool call volume (max 1,000 tool calls per hour) to prevent runaway agent loops from exceeding external API rate limits. LLM provider rate limits are handled at the agent execution service with exponential backoff and a secondary provider fallback.

Circuit breakers are essential in a multi-agent system because failures cascade differently than in a simple request-response pipeline. If the LLM API fails mid-task, the running agent should fail its current step cleanly (the circuit opens, the step is marked failed), the orchestrator detects the failure, and the task pauses for retry rather than all agents in the task failing simultaneously. If the tool registry fails, agents receive an error response for their tool calls and can reason about the failure in their next step rather than hanging indefinitely.

---

## Key Design Decisions & Trade-offs

**LangGraph over custom orchestration.** LangGraph's built-in checkpointing, conditional branching, and human-in-the-loop node types solve the three hardest problems in multi-agent orchestration without custom implementation. The trade-off is abstraction cost — LangGraph's execution model adds a layer between your code and the raw LLM calls, which can make debugging counter-intuitive at first. Teams that need very fine-grained control over execution semantics sometimes find it easier to implement a custom state machine. For most production multi-agent systems, LangGraph's benefits outweigh its learning curve.

**Shared memory over direct agent-to-agent messaging.** Agents communicate through a shared scratchpad rather than direct RPC calls between agents. This is a deliberate choice: agent-to-agent messaging creates complex dependency graphs that are difficult to observe and debug. A central shared memory store means every piece of inter-agent communication is a visible, logged write to a named key. The trade-off is that agents cannot have dynamic, interactive back-and-forth dialogue — all communication is asynchronous through the scratchpad. For workflows where agents need iterative negotiation (critique-revise loops), this model is insufficient and direct agent conversation (AutoGen-style) is preferable.

**Human gates before write operations.** Requiring human approval before any agent calls a tool that writes to an external system (sends email, modifies database, posts to API) adds latency to those workflows but eliminates the class of failure where an autonomous agent takes an unintended irreversible action. The trade-off is that tasks with frequent write operations require frequent human interactions, which reduces the automation value. Gate placement should be configured per task type — high-stakes tasks (financial transactions, customer communications) warrant gates before every write; low-stakes tasks (internal document generation) may warrant no gates at all.

**Parallel subtask execution over fully sequential.** Executing independent subtasks in parallel reduces total task completion time significantly — a 20-subtask task where 15 subtasks are independent can complete in the time it takes to run the longest single subtask rather than the sum of all. The trade-off is complexity in dependency management and shared memory contention. Two agents writing to the same shared memory key simultaneously requires coordination (last-write-wins is usually acceptable, but the orchestrator must track which writes are authoritative). The LangGraph parallel fan-out handles this correctly if the dependency graph is expressed accurately.

**Full execution traces over sampled logging.** Every agent step is logged with full fidelity — the complete prompt, complete response, all tool calls, all tool results. This produces large log volumes (MongoDB storage grows rapidly for complex long-horizon tasks) but is essential for debugging and compliance. The alternative (sampling or truncating logs) makes it impossible to reconstruct exactly what the agent did in a disputed case. The storage cost is justified by the debuggability value. A 90-day TTL on log records balances retention needs against cost.

**ReAct loop with turn limits over unrestricted reasoning.** Each agent's ReAct loop has a configurable turn limit (default 20 turns per subtask). This prevents runaway agents from burning through LLM tokens indefinitely on a stuck task. The trade-off is that legitimately complex subtasks may exceed the limit — but in practice, a subtask that has not completed in 20 LLM turns is either stuck in a loop (which the turn limit correctly terminates) or was decomposed incorrectly (which surfaces as a planning failure that the orchestrator can handle by re-decomposing). The limit is intentionally configurable per task type.

---

## Failure Modes & Mitigations

**Agent stuck in a tool-call loop.** An agent that repeatedly calls the same tool with slightly different parameters and never declares its subtask complete burns through tokens and never makes progress. Detection: monitor for cycles in the tool call history within a session (same tool called with similar parameters more than 3 times in a row). Mitigation: inject a loop-detection message into the agent's context pointing out the repetition and asking it to try a different approach or declare the subtask complete with what it has.

**Partial task failure leaving orphaned subtasks.** If the system crashes mid-execution, some subtasks may be in "running" state with no active worker processing them. Mitigation: a heartbeat mechanism where each agent worker writes a timestamp to Redis every 30 seconds. A watchdog process scans for subtasks in "running" state with a stale heartbeat (> 90 seconds old) and re-queues them. LangGraph's checkpointing ensures the re-queued agent resumes from its last successful step rather than starting over.

**LLM producing invalid tool call schemas.** LLMs occasionally emit tool calls with incorrect parameter types, missing required fields, or hallucinated tool names. Mitigation: every tool call is validated against the tool's JSON schema before execution. Invalid calls return an error message that is injected into the agent's context as a correction prompt. The agent then generates a corrected tool call. This self-correction loop handles the majority of schema violations without human intervention.

**Human gate response timeout.** If a task is waiting for human approval at a gate and the human does not respond within the configured SLA (e.g., 24 hours), the task stalls. Mitigation: escalation logic that re-notifies the approver at intervals and optionally routes to a fallback approver. For tasks where time-sensitivity matters, the gate configuration should include a timeout action (auto-approve low-risk gates, auto-reject high-risk gates) so tasks do not block indefinitely.

**Context window overflow in long-running tasks.** An agent working on a complex subtask that requires many tool calls accumulates a long context history. If the context exceeds the model's window limit, the oldest entries are silently truncated, causing the agent to lose earlier reasoning. Mitigation: the agent execution service monitors context token count before each LLM call and applies a sliding window compression (summarizing the oldest turns) when the count exceeds 80% of the model's context limit.

---

## Scaling Considerations

The agent execution tier scales horizontally because each agent worker is stateless with respect to the task state — all execution state lives in Redis and PostgreSQL. Adding worker instances directly increases parallel agent capacity. The primary scaling signal is queue depth: when the agent execution queue grows, auto-scaling adds worker instances. When queue depth is low, instances are removed to control cost. Workers are compute-light (they primarily make network calls to LLM APIs and tool endpoints) so many workers can run on modest instances.

The LLM API is typically the actual throughput ceiling, not the worker tier. A single worker instance can issue many concurrent LLM calls, but the LLM provider's rate limit caps total throughput. Multi-provider routing (distributing LLM calls across OpenAI, Anthropic, and a self-hosted fallback) multiplies the effective rate limit by the number of provider integrations. For very high-throughput deployments, dedicated capacity agreements with LLM providers or a self-hosted model cluster become necessary.

Redis scales via Redis Cluster as the number of concurrent active tasks grows. Each active task's shared memory occupies a few hundred KB to a few MB of Redis storage depending on the volume of intermediate data agents write. At 1,000 concurrent tasks each with 2MB of shared memory, that is 2GB of Redis data — well within a single Redis instance's capacity. At 100,000 concurrent tasks, Redis Cluster with data sharding by task ID is the right approach.

MongoDB log storage grows linearly with task volume. At 100 steps per complex task with 10KB per step record, each complex task produces 1MB of log data. Monthly log volume at 10,000 tasks per day is roughly 300GB, which is manageable with a TTL index that expires records older than 90 days. The MongoDB collection should have indexes on `task_id` and `timestamp` — the two primary query patterns. At very high log volumes, consider partitioning the collection by month and archiving older partitions to cheaper storage.

---

## Tech Stack

Python is the primary language. LangGraph handles orchestration and checkpointing. The OpenAI SDK and Anthropic SDK cover the LLM layer. FastAPI with async endpoints handles the user-facing API. Celery or native asyncio handles agent worker concurrency depending on whether CPU-bound tool execution (sandboxed code interpreter) needs process-level isolation.

For the code interpreter tool, the sandboxed execution environment is the critical safety element. E2B (ephemeral code execution sandboxes) provides isolated Python environments per execution with network restrictions, preventing agent-generated code from accessing unintended resources. Modal.com is an alternative that offers GPU-backed code execution for agent tasks requiring ML inference.

LangSmith or Langfuse provides LLM observability — logging every model call with its full context, output, latency, and cost. At the multi-agent level, these tools support trace grouping by task ID so an engineer can view the full execution trace for a task across all agents in a single view. Arize Phoenix adds evaluation capabilities — running LLM-as-judge evaluations on agent outputs to detect quality regressions over time.

Redis handles active task state and tool result caching. MongoDB stores execution logs. PostgreSQL holds the task registry, plan records, gate records, and final outputs. The frontend for task management and review is Next.js — the SSE-based real-time task progress stream integrates naturally with React state, and the gate review interface needs a rich enough UI (showing agent reasoning, tool calls, and pending actions) that a full React application is appropriate.

---

## Cost Considerations

LLM inference costs dominate in a multi-agent system, and they multiply with each agent in the workflow. A task with 10 subtasks each requiring 5 LLM turns at 2,000 tokens per call totals 100,000 LLM tokens per task. At GPT-4o pricing, a single complex task might cost $0.50–$2.00 in LLM inference. The primary cost levers are model routing (use GPT-4o mini for simple reasoning steps, reserve GPT-4o for the orchestrator and synthesis steps where quality matters most), turn limits (capping runaway agents), and the planning LLM cache (reusing execution plans for similar tasks).

Tool execution costs vary by tool. Web search APIs (Serper, Tavily) cost fractions of a cent per query. Code execution sandboxes (E2B) charge per second of compute. External API calls (database queries, third-party services) have their own pricing. Instrumenting every tool call with cost tracking and surfacing per-task total cost to the user closes the feedback loop — users and operators can see which task types are expensive and adjust task decomposition strategies accordingly.

Observability infrastructure cost (MongoDB storage for execution traces, LangSmith or Langfuse logging) is meaningful at high task volumes. A 90-day log retention policy and archiving older traces to cold storage (S3 Glacier) keeps the hot-path observability store small while preserving the full audit history cheaply.

---

## Monitoring & Observability

Task completion rate and failure rate are the primary health metrics. Track the fraction of submitted tasks that complete successfully, the fraction that fail (and at which stage), and the fraction stuck in "awaiting_review" at gates (which may indicate users not engaging with the review flow). Alert on task failure rate exceeding 5% — this usually indicates a systematic issue with the LLM planning quality, a tool that is reliably failing, or a schema validation problem.

Per-task execution traces in LangSmith or Langfuse provide the ground truth for debugging. Every task has a trace ID that links all its agents' LLM calls, tool calls, and shared memory writes in a single timeline view. When a task produces unexpected output, the trace tells you exactly which agent made which decision and what information it was working from. This level of observability is non-negotiable for a system where autonomous agents take multi-step actions.

LLM quality metrics on agent outputs should be evaluated continuously. An LLM judge evaluates a sample of completed subtask outputs against their requirements, flagging outputs that are incomplete, incoherent, or off-topic. A drop in the quality score for a specific agent type (e.g., the research agent) typically indicates a model update changed the output format or that the agent's system prompt needs updating to match new tool schemas.

Cost monitoring tracks spend per task, per agent type, and per tool type. A sudden increase in average tokens per task suggests agents are including unnecessary context, the task decomposition is creating more subtasks than needed, or a runaway loop pattern is recurring before the turn limit fires. Cost dashboards visible to both engineering and product teams create the right incentives for prompt efficiency and task design quality.
