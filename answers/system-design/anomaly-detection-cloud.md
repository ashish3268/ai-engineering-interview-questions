# Design an AI-Powered Anomaly Detection System for Cloud Infrastructure

## Overview

An AI-powered anomaly detection system for cloud infrastructure ingests time-series metrics from across a distributed environment — CPU, memory, latency, error rates, saturation, and hundreds of custom business metrics — builds seasonality-aware baseline models for each signal, detects deviations in real time, correlates anomalies across services to identify root causes rather than just symptoms, and uses an LLM to synthesize alert groups into human-readable incident summaries with ranked root-cause hypotheses. When a request latency spike in the payments service is accompanied by elevated database connection pool exhaustion in the orders service and increased garbage collection pauses in the JVM services, the system recognizes these as a correlated incident rather than three separate alerts, generates a hypothesis about the underlying cause, and routes a single enriched alert to PagerDuty with a draft runbook. The result is dramatically less alert fatigue — fewer, smarter pages rather than a flood of individual metric-threshold violations.

---

## Requirements

### Functional

The system collects metrics from Prometheus, Datadog, CloudWatch, and custom instrumentation endpoints. It builds per-metric baseline models that are aware of daily and weekly seasonality — CPU usage patterns on Monday morning are different from Friday afternoon, and a model that doesn't account for this will alert on normal business-cycle variation. Anomaly detection runs in real time with a target latency of under 30 seconds from metric ingestion to alert generation. The system correlates anomalies across services using dependency graph knowledge (service A calls service B, which uses database C) and temporal proximity (anomalies that occur within a short time window are likely related). An LLM synthesizes correlated anomaly groups into incident summaries and generates root-cause hypotheses. Runbook automation triggers remediation playbooks for known incident patterns (disk space cleanup, service restart, cache flush). The system integrates with PagerDuty for on-call routing and Slack for team-wide visibility.

### Non-Functional

The system ingests millions of metric data points per minute across thousands of metric series. Baseline models must update continuously — a metric series that changed its baseline behavior (after a deployment, for example) should adapt within minutes, not hours. Alert fatigue management is a first-class requirement: the system should consistently produce fewer than 10 pages per on-call engineer per shift for a typical week. False positive rate on anomaly detection should be below 5% for critical services. The LLM-generated root cause hypotheses should be directionally correct at least 70% of the time, measured by retrospective analysis of resolved incidents. The system must handle the metric ingestion volume gracefully — if the anomaly detection pipeline falls behind, it should shed load rather than cause metric loss or system instability.

---

## High-Level Architecture

The system has four major layers: a **metric ingestion and storage layer**, a **baseline modeling and anomaly detection layer**, a **correlation and enrichment layer**, and an **alert delivery and automation layer**.

```
                        METRIC INGESTION LAYER

  Prometheus / Datadog / CloudWatch / Custom
            │
            ▼
     Metric Ingestion Service
  (normalize, label, route to streams)
            │
            ▼
     Kafka: metric-stream topics
     (partitioned by service/namespace)
            │
            ▼
   ┌────────┴────────┐
   ▼                 ▼
Time-Series DB    Feature Store
(VictoriaMetrics  (rolling stats,
 / InfluxDB)       seasonality profiles)


                     ANOMALY DETECTION LAYER

  Kafka: metric-stream
            │
            ▼
  Baseline Modeling Service
  (per-metric: STL decomposition
   + Prophet / statistical model)
            │
            ▼
  Anomaly Scorer
  (residual analysis, z-score,
   isolation forest for multivariate)
            │
            ▼
  Raw Anomaly Events → Kafka: anomaly-events


                     CORRELATION & ENRICHMENT LAYER

  Kafka: anomaly-events
            │
            ▼
  Correlation Engine
  (dependency graph traversal
   + temporal windowing)
            │
            ▼
  LLM Enrichment
  (incident summary + root cause
   hypothesis generation)
            │
            ▼
  Incident Record → PostgreSQL


                     ALERT DELIVERY LAYER

  Incident Record
            │
            ▼
  Alert Router
  (PagerDuty / Slack / runbook trigger)
            │
            ▼
  Runbook Automation Service
  (execute playbook if confidence high)
```

---

## Key Components

**Metric Ingestion Service** normalizes metrics from heterogeneous sources into a canonical format: a metric name, a set of key-value labels (service, region, environment, host), a timestamp, and a float value. Prometheus scrapers push to this service via remote_write; Datadog forwards via webhook; CloudWatch metrics are pulled via the AWS SDK on a configurable polling interval. The service applies label normalization (different teams use different conventions for the same concept — `service`, `svc`, `app` all mean the same thing), deduplicates metrics that are reported by multiple scrapers, and routes each metric series to the appropriate Kafka partition. Routing is by a hash of the metric name and label set so all data points for the same series go to the same partition and the same downstream consumer — this is critical for baseline model state consistency.

**Baseline Modeling Service** builds and maintains a baseline model for every metric series in the system. The core challenge is seasonality: a metric series almost always has daily and weekly patterns, and a model that treats all observations equally will alert on normal variation. The system uses STL (Seasonal and Trend decomposition using Loess) to decompose each series into its trend, seasonal, and residual components. The seasonal component captures the repeating daily and weekly patterns. The residual component, after removing trend and seasonality, should be approximately stationary — anomaly detection runs on the residual rather than the raw metric. For metrics with insufficient history for full STL decomposition (new services, recently deployed metrics), the system falls back to a rolling z-score model that uses the last 7 days of data with hour-of-week bucketing.

**Anomaly Scorer** takes the residual component from the baseline model and applies an anomaly score. Point anomalies (a single spike) are detected using a z-score threshold on the residual. Contextual anomalies (a value that is unusual for this time of day but normal overall) are detected by the STL residual by design — after seasonal decomposition, a value that's unusually high for Monday morning appears as a large residual. Collective anomalies (an unusual pattern across multiple metrics simultaneously) are detected using Isolation Forest on a feature vector constructed from the residuals of related metrics. The output of the scorer is a stream of anomaly events: metric series ID, timestamp, observed value, expected value, residual magnitude, and anomaly confidence score.

**Correlation Engine** is where the system goes from detecting anomalies to understanding incidents. It consumes the anomaly event stream and applies two correlation strategies in combination. The first is dependency-graph-based correlation: using a service dependency graph (sourced from service mesh telemetry, APM tracing data, or manual configuration), anomalies on upstream services are linked to anomalies on downstream services within a configurable propagation window (typically 5 minutes). The second is temporal clustering: anomalies that occur within a short time window across services that don't have explicit dependency relationships are grouped as potentially related. The output is an incident record: a correlated group of anomalies with a root-cause candidate ranking.

**LLM Enrichment Service** takes an incident record — a structured JSON blob with the correlated anomalies, affected services, severity scores, and recent deployment/change events — and calls an LLM to produce a human-readable incident summary and ranked root-cause hypotheses. The LLM is given context beyond the raw anomaly data: recent deployments (pulled from the CI/CD system), recent configuration changes (pulled from the change management log), and similar past incidents (retrieved from the incident history store via semantic search). This retrieval-augmented approach means the LLM can pattern-match against real historical incidents rather than generating plausible-sounding but generic hypotheses.

---

## Data Flow

1. Metrics are scraped or pushed from Prometheus exporters, Datadog agents, CloudWatch, and custom metric endpoints to the metric ingestion service every 15-60 seconds per series.
2. The ingestion service normalizes labels, deduplicates, and publishes each data point to the `metric-stream` Kafka topic, partitioned by a hash of the metric series key.
3. The baseline modeling service consumes from `metric-stream`. For each series, it maintains a rolling STL model in memory (persisted to the time-series database on a 5-minute checkpoint interval). It publishes the decomposed components (trend, seasonal, residual) to a `metric-features` topic.
4. The anomaly scorer consumes from `metric-features`, applies z-score and Isolation Forest scoring to the residual components, and publishes anomaly events above a minimum confidence threshold to the `anomaly-events` topic.
5. The correlation engine consumes from `anomaly-events`. It maintains a 10-minute sliding window of recent anomalies in Redis. When a new anomaly arrives, it queries the dependency graph for related services, checks the Redis window for co-occurring anomalies, and either adds the new anomaly to an existing incident or creates a new incident record.
6. New or updated incident records trigger the LLM enrichment service. It fetches recent deployments and change events from the CI/CD and change management APIs, retrieves similar past incidents from the incident history vector database, and calls the LLM to produce a summary and hypothesis. The enriched incident is written to PostgreSQL.
7. The alert router evaluates the incident severity and routes to PagerDuty (for high-severity incidents requiring immediate human response), Slack (for medium-severity incidents requiring awareness), or the runbook automation service (for incidents with high pattern-match confidence against a known remediation playbook).
8. If the runbook automation service executes a remediation, it monitors the affected metrics for improvement and closes the incident if the anomaly resolves within the expected window.

---

## Workflow Orchestration

The metric ingestion and anomaly detection pipeline is a continuous streaming pipeline, not a batch workflow. Kafka handles the orchestration naturally — each stage consumes from an input topic, processes events, and produces to an output topic. This architecture is self-pacing: if the anomaly scorer is slow, consumer lag on `metric-features` increases, which is visible and alertable, but no events are dropped. Flink or Kafka Streams are natural choices for implementing the stateful windowing operations in the correlation engine — they provide exactly-once semantics, built-in state management for the sliding anomaly window, and horizontal scaling through partition reassignment.

The baseline model maintenance is the component that requires the most careful orchestration. Models must be updated continuously as new data arrives, but a full STL decomposition on a long history is expensive to run on every new data point. The practical pattern is an incremental update: maintain the current model parameters in Redis, apply a lightweight exponential smoothing update on each new observation, and run a full model refit on a 4-hour cadence (using Prefect to schedule the batch refitting jobs). The full refit is necessary to capture shifts in seasonality patterns — a service that starts handling different traffic on weekends after a product launch needs its seasonal model updated, and incremental updates don't adapt fast enough for large shifts.

The LLM enrichment step is the one place where orchestration adds clear value in the detection pipeline. Enrichment should not be in the critical path for alert delivery — a PagerDuty page should fire based on the correlated incident record even if the LLM call takes 30 seconds. Prefect handles this as a parallel step: alert routing fires immediately when the incident is created, and LLM enrichment fires as a parallel async workflow. The enrichment result is appended to the incident record and pushed as an update to the PagerDuty incident and the Slack thread, typically within 30-60 seconds of the initial page.

---

## Database Design

This system's data access patterns span multiple time horizons — millisecond-resolution ingestion for recent data, aggregated rollups for model training, and indexed point-in-time queries for incident investigation. No single database type covers all of these, and using the wrong store for any one access pattern creates real operational pain.

**Time-Series Database (VictoriaMetrics or InfluxDB)** stores the raw metric time series, downsampled rollups, and the decomposed STL components (trend, seasonal, residual). The reason a purpose-built time-series database is essential here is the write amplification characteristic of metric data: millions of data points per minute, each with a timestamp and a float value and a set of label key-value pairs. VictoriaMetrics is an exceptional choice — it provides Prometheus-compatible ingestion (remote_write), aggressive on-disk compression (10x better than vanilla Prometheus), and fast range queries needed for model training data retrieval. InfluxDB is the alternative for teams already in that ecosystem. Storing raw metrics in PostgreSQL or MongoDB would work at small scale but would collapse under write pressure and require manual partitioning strategies that are built into time-series databases by design.

**Redis** is the critical real-time store for three things: the sliding anomaly event window (the correlation engine maintains a 10-minute window of recent anomaly events per service in Redis sorted sets, scored by timestamp), the current baseline model parameters for each metric series (stored as a Redis hash, updated incrementally on each new observation), and the rate-limiting state for alert deduplication (a counter per incident type per time window prevents a single continuous anomaly from generating hundreds of separate pages). All three have access patterns that demand sub-millisecond reads and writes, TTL-based expiry, and consistency across multiple correlation engine instances — Redis Cluster provides all of this.

**PostgreSQL** stores the structured incident records and the human-curated knowledge base. The incident table captures the incident ID, creation time, affected services, severity, correlated anomaly event IDs, LLM-generated summary, root cause hypothesis, status (open, acknowledged, resolved), resolver, resolution notes, and the runbook that was executed (if any). This is relational data with clear foreign key relationships (an incident has many anomaly events; an anomaly event belongs to one incident; an incident may trigger one runbook execution). The structured nature and the need for complex queries (find all incidents affecting service X in the last 30 days, resolved by runbook Y, grouped by root cause category) makes PostgreSQL the right choice. Audit trails for runbook executions — what commands were run, on what hosts, with what results — also belong here for compliance and post-incident review.

**Vector Database (Qdrant or pgvector)** stores embeddings of past incident summaries and resolution notes. When the LLM enrichment service generates a hypothesis for a new incident, it first retrieves semantically similar historical incidents from this store to use as context. The query pattern is purely semantic: "find past incidents that look similar to this pattern of anomalies across these services." A traditional relational query on incident metadata could find incidents affecting the same services, but it wouldn't recognize that a database connection pool exhaustion incident is structurally similar to a connection leak incident even if the labels differ. Semantic search handles this naturally. Each embedded document is the incident summary plus resolution notes, stored with metadata (affected services, severity, resolution time) for metadata filtering.

**MongoDB** stores the service dependency graph (the topology of which services call which, which services share which databases and message queues) and the runbook definitions (which patterns trigger which automation playbooks, with step-by-step execution instructions). Both are naturally hierarchical documents with variable schema — a service dependency graph node has an arbitrary number of outbound edges with different relationship types (HTTP call, database connection, queue consumer), and runbooks have variable numbers of steps with branching logic. MongoDB's document model handles this without the schema rigidity of relational tables or the N+1 query problem of storing graph edges in a relational adjacency list.

---

## Caching Strategy

The baseline model parameter cache in Redis is the most performance-critical cache in the system. For every metric data point that arrives, the anomaly scorer needs the current trend, seasonal pattern, and residual statistics for that metric series. There are potentially millions of active metric series, and fetching model parameters from the time-series database on every point would make the scoring latency unacceptable. Instead, model parameters are kept in Redis as hash objects (keyed by metric series ID) and updated in-place as new observations arrive. The model parameter cache has no TTL — parameters are valid until explicitly updated. The risk is Redis memory growth as the number of tracked metric series grows; this is managed by monitoring Redis memory usage and evicting model state for metric series that haven't received new data in 30 days.

The incident deduplication cache in Redis prevents alert storms. When a continuous anomaly generates a stream of individual anomaly events, the correlation engine should recognize these as the same ongoing incident rather than creating new incidents for every event. The deduplication cache stores a hash of the incident's key characteristics (affected service, metric type, anomaly direction) as a key in Redis with a 30-minute TTL. If the same hash arrives within the TTL window, the event is merged into the existing incident rather than creating a new one. This is the mechanism that prevents a spike in error rate from generating 60 separate alerts in 60 minutes.

The LLM enrichment cache stores generated incident summaries and hypotheses indexed by a hash of the incident's correlated anomaly fingerprint. For monitoring systems, the same type of incident recurs frequently — database connection pool exhaustion looks the same across dozens of incidents over time. Caching the LLM output means subsequent incidents of the same type get enrichment instantly from the cache rather than waiting for a new LLM call, and the cache content can be validated by engineers who have seen the incident type before.

---

## Session Management

The anomaly detection system is an operational tool rather than a user-facing application, so session management is minimal compared to consumer-facing systems. Engineers interact with it through a web dashboard for incident investigation and a configuration UI for baseline model tuning and alert routing rules.

Authentication uses SSO via the organization's identity provider (Okta, Google Workspace, or Active Directory) with SAML or OIDC. The dashboard issues short-lived JWTs (30-minute TTL) after SSO authentication, with refresh tokens stored in HTTP-only cookies. Session state (current incident filters, dashboard layout preferences, active investigation context) is stored in Redis with a 4-hour sliding TTL. Because this is an incident response tool, sessions should survive across brief disconnections and browser refreshes — an engineer in the middle of an incident investigation shouldn't lose their context because their laptop went to sleep.

Service-to-service authentication within the pipeline uses mutual TLS — the correlation engine calling the LLM enrichment service proves its identity with a service certificate issued by the internal CA. The runbook automation service requires an additional authorization check before executing any remediation: the runbook execution is gated by a role-based permission model (only on-call engineers and automation service accounts with the `runbook:execute` role can trigger automated remediation). This gate prevents a bug in the pattern-matching logic from triggering unauthorized changes to production systems.

---

## Flow Diagrams

### Anomaly Detection and Incident Creation

```mermaid
flowchart TD
    A([Metric data point arrives\nfrom Prometheus/Datadog]) --> B[Metric Ingestion Service\nNormalize labels\nRoute to Kafka partition]
    B --> C[Kafka: metric-stream\nPartitioned by metric series key]

    C --> D[Baseline Modeling Service\nLoad current model params\nfrom Redis]
    D --> E[STL decomposition update\nIncremental residual computation]
    E --> F[Anomaly Scorer\nZ-score on residual\nIsolation Forest on feature vector]

    F --> G{Anomaly score\nabove threshold?}
    G -->|Below threshold| H([Log to time-series DB\nNo alert])
    G -->|Above threshold| I[Publish anomaly event\nto Kafka: anomaly-events]

    I --> J[Correlation Engine\nCheck Redis sliding window\n10-minute anomaly history]
    J --> K{Existing incident\nfor this service?}

    K -->|Yes - within window| L[Deduplication check\nSame anomaly fingerprint?]
    L -->|Same fingerprint| M[Merge into existing incident\nUpdate severity if higher]
    L -->|Different anomaly| N[Add to existing incident\nas correlated event]

    K -->|No existing incident| O[Check dependency graph\nfor related services]
    O --> P{Related service\nanomaly in window?}
    P -->|Yes| Q[Group as correlated incident\nLink anomaly events]
    P -->|No| R[Create new incident record\nSingle service anomaly]

    M --> S[Write incident to PostgreSQL]
    N --> S
    Q --> S
    R --> S

    S --> T[Trigger: LLM Enrichment\nasync parallel workflow]
    S --> U[Trigger: Alert Routing\nimmediate]

    T --> V[Fetch recent deployments\nFetch change events\nRetrieve similar past incidents]
    V --> W[LLM call: generate summary\n+ root cause hypothesis]
    W --> X[Append enrichment\nto incident record]

    U --> Y{Incident severity?}
    Y -->|Critical| Z[Page via PagerDuty\nOn-call engineer]
    Y -->|High| AA[Slack alert\nteam channel]
    Y -->|Medium| AB[Slack notification\nlow-priority channel]

    X --> AC[Update PagerDuty incident\nwith LLM summary]
    AC --> AD([Engineer sees enriched alert])
```

---

### Runbook Automation

```mermaid
flowchart TD
    A([Enriched incident created]) --> B[Runbook Matcher\nCompare incident pattern\nagainst runbook library]
    B --> C{Pattern match\nconfidence?}
    C -->|Below 0.80| D([No automation\nManual response only])
    C -->|0.80 - 0.95| E[Suggest runbook in alert\nRequire human approval]
    C -->|Above 0.95| F[Auto-execute runbook\nLog to audit trail]

    E --> G{Human approves?}
    G -->|No| H([Manual response])
    G -->|Yes| F

    F --> I[Runbook Automation Service\nValidate permissions\nOn-call role required]
    I --> J{Permission check}
    J -->|Denied| K([Page on-call\nManual escalation])
    J -->|Granted| L[Execute runbook steps\nStep 1: Check disk usage]

    L --> M{Step result?}
    M -->|Success| N[Execute Step 2\nClear old logs if > 90%]
    M -->|Failure| O[Halt runbook\nPage on-call with failure context]

    N --> P{All steps complete?}
    P -->|No| L
    P -->|Yes| Q[Monitor affected metrics\nfor improvement\n5-minute observation window]

    Q --> R{Anomaly resolved?}
    R -->|Yes - anomaly cleared| S[Close incident\nLog: resolved by automation]
    R -->|No - still anomalous| T[Escalate to on-call\nRunbook did not resolve]

    S --> U([Incident closed\nResolution added to history])
    T --> U
```

---

## API Design

The system has three API layers: the metric ingestion API (used by external metric sources), the incident management API (used by the dashboard and external integrations like PagerDuty), and internal service APIs within the detection pipeline.

### 1. Metric Ingestion API

This endpoint is compatible with Prometheus `remote_write` protocol so any Prometheus-instrumented system can push metrics without custom integration. For non-Prometheus sources, a REST endpoint accepts the normalized format.

```
POST /api/v1/metrics/write                  — Prometheus remote_write format (protobuf)
POST /api/v1/metrics/ingest
Body: {
  metric_name: "http_request_duration_seconds",
  labels: { service: "payments", region: "us-east-1", ... },
  timestamp_ms: 1711800000000,
  value: 0.234
}
Returns: { accepted: true, series_id: "..." }
```

### 2. Incident Management API (User-Facing Dashboard)

```
GET  /api/v1/incidents                       — list incidents, filterable by service/severity/status
GET  /api/v1/incidents/{id}                  — incident detail with anomalies, enrichment, timeline
PATCH /api/v1/incidents/{id}                 — acknowledge, resolve, add notes
GET  /api/v1/incidents/{id}/anomalies        — list correlated anomaly events
GET  /api/v1/incidents/{id}/runbook-log      — runbook execution audit trail
POST /api/v1/incidents/{id}/runbook/execute  — manually trigger a runbook (requires on-call role)
```

**Metric Explorer**

```
GET  /api/v1/metrics/series                  — list all tracked metric series with metadata
GET  /api/v1/metrics/{series_id}/baseline    — current baseline model: trend, seasonal components
GET  /api/v1/metrics/{series_id}/anomalies   — anomaly history for this series
POST /api/v1/metrics/{series_id}/feedback    — mark a detection as false positive/negative
```

False positive feedback is particularly important — it feeds directly back into the baseline model adjustment and the anomaly scoring calibration. An engineer who marks a detection as a false positive causes the system to raise the threshold for that metric series.

### 3. Internal Service APIs

**Baseline Model Service**

```
GET  /internal/v1/baselines/{series_id}
Returns: {
  trend: [...],
  seasonal_daily: [...],
  seasonal_weekly: [...],
  residual_std: 0.034,
  last_updated: "...",
  model_type: "stl" | "rolling_zscore"
}
```

**Correlation Engine**

```
GET  /internal/v1/graph/dependencies/{service_id}
Returns: { upstream: [...], downstream: [...], shared_resources: [...] }

POST /internal/v1/correlation/evaluate
Body:    { anomaly_event, window_minutes: 10 }
Returns: { incident_id, correlated_events: [...], is_new_incident: true|false }
```

**LLM Enrichment Service**

```
POST /internal/v1/enrich
Body:    { incident_id, anomaly_events, affected_services, recent_changes, similar_incidents }
Returns: {
  summary: "...",
  hypotheses: [{ hypothesis, confidence, supporting_evidence }],
  suggested_runbook?: "...",
  suggested_runbook_confidence?: 0.0-1.0
}
```

### 4. MCP Server for LLM Tool Use

The LLM enrichment service uses tool calling to query live system state during hypothesis generation. These tools are also exposed as an MCP server so engineers using Claude Desktop or other MCP-compatible clients can query incident context interactively.

```
GET  /mcp/v1/tools                           — list available tools with schemas
POST /mcp/v1/tools/call
```

Available tools include `query_metrics` (fetch recent metric data for a service and time range), `get_deployment_history` (recent deployments for a service), `search_incidents` (semantic search over historical incident summaries), `get_dependency_graph` (service dependencies for a given service), and `execute_diagnostic` (run a safe read-only diagnostic command against an infrastructure component).

---

## API Gateway & Load Balancing

The metric ingestion endpoint is the highest-throughput entry point in the system — millions of data points per minute in a production environment. The API gateway enforces per-source rate limits using a token bucket in Redis: a single Prometheus scraper cluster gets 500,000 data points per minute, a single Datadog forwarder gets 200,000 data points per minute, and new unregistered sources get 10,000 data points per minute until they're registered and assigned a limit. Requests that exceed the rate limit are dropped with a `429` response — the metric ingestion API is fire-and-forget by design, and the scrape interval provides natural redundancy (a dropped batch will be picked up in the next scrape).

JWT validation at the gateway protects the dashboard and incident management API. The metric ingestion API uses API key authentication for machine-to-machine communication. The gateway validates the API key against a lookup table in Redis and rejects unknown keys. The internal service endpoints (baseline model service, correlation engine, LLM enrichment service) are not reachable from the public internet — they run inside the private VPC and authenticate via mTLS service certificates.

Circuit breakers at the gateway protect downstream services from being overwhelmed during traffic spikes. If the metric ingestion service is slow (Kafka producer backs up), the gateway circuit opens and new ingestion requests receive `503 Service Unavailable` with a `Retry-After` header instructing scrapers to back off. This prevents a backlogged Kafka producer from causing cascading latency increases across all connected metric sources.

SSL/TLS uses TLS 1.3 for all public endpoints with TLS session resumption enabled. Internal service calls use mTLS via Istio — every sidecar proxy enforces mutual authentication, so a compromised service cannot impersonate another service within the cluster. This is especially important for the runbook automation service: an attacker who gained access to a metric ingestion worker should not be able to call the runbook execution endpoint. Certificate rotation for the internal CA-issued certificates is handled automatically by Istio with a 24-hour certificate TTL. The dashboard requires HSTS with a one-year `max-age` since all traffic to the ops dashboard must be HTTPS — a network attacker intercepting ops credentials during an incident response would be catastrophic.

---

## Key Design Decisions & Trade-offs

**Statistical baseline models vs deep learning models.** STL decomposition with z-score scoring on the residual is simple to explain, fast to update incrementally, and produces calibrated confidence scores. Deep learning anomaly detection models (like LSTM autoencoders or Transformer-based time series models) can capture more complex patterns but require more data to train, are harder to debug when they produce false positives, and are slower to update when a metric's baseline shifts after a deployment. For most cloud infrastructure metrics, the statistical approach is sufficient and the operational simplicity is worth more than the marginal accuracy improvement from deep learning. The exception is multivariate anomaly detection — detecting unusual joint behavior across 10+ related metrics simultaneously — where Isolation Forest and similar ensemble methods handle the high-dimensional feature space better than per-metric statistical models.

**Per-metric models vs shared models.** Each metric series gets its own baseline model rather than sharing a model across all metrics. The justification is that metric series have wildly different characteristics — CPU utilization on a web server has completely different scale, variance, and seasonality than database connection pool size on a PostgreSQL instance. A shared model that tries to generalize across all metrics would need extensive normalization and would lose the ability to capture per-metric seasonal patterns. The cost is that new metric series have a cold-start period (roughly one week of data to build a reliable STL model) during which only the cruder rolling z-score model is available.

**Correlation via dependency graph vs pure statistical correlation.** Using the service dependency graph to guide correlation produces higher-precision incident grouping than purely statistical temporal clustering. Two services that don't have an explicit dependency relationship should not have their anomalies grouped as an incident just because they both spiked at the same time — that leads to misleading root cause hypotheses. The dependency graph reflects actual causal relationships. The limitation is that the dependency graph must be maintained and kept up to date, which requires discipline. Autodiscovery from service mesh telemetry (Istio, Linkerd) reduces this burden significantly — the dependency graph can be inferred from actual observed call patterns rather than manually configured.

**LLM in the alert path vs human-only alerts.** The LLM generates enrichment and hypotheses but does not gate alert delivery. PagerDuty pages fire as soon as a high-severity incident is created; the LLM enrichment is appended asynchronously. This design means a 30-second LLM call never delays a critical page. The trade-off is that engineers sometimes get paged before the LLM enrichment is ready, which means they have to start investigation without the AI-assisted context. In practice, the enrichment arrives within the first minute of the incident, typically before the on-call engineer has finished acknowledging the page and opening the dashboard.

**Runbook automation with auto-execute vs require-approval.** Fully automatic runbook execution (no human approval) is appropriate only for high-confidence, low-risk remediations: clearing a log directory, restarting a stateless service that has been unresponsive for more than 5 minutes, flushing a cache. For anything that modifies persistent state (database operations, configuration changes, scaling events), requiring human approval even at 0.95 confidence is the safer choice. The cost of a false positive automation (an unnecessary cache flush) is far lower than the cost of an incorrect destructive action. The confidence threshold for auto-execute should be calibrated conservatively and raised gradually as evidence accumulates that the pattern matching is reliable.

**Alert deduplication window length.** A 30-minute deduplication window means continuous anomalies generate a single incident rather than hundreds. The risk is that a new related anomaly that starts 35 minutes after the first is incorrectly treated as a separate incident. The right window length depends on the typical incident duration in your environment. If incidents are typically resolved within 30 minutes, a 30-minute window is appropriate. If incidents tend to be long-running (a gradual memory leak that builds over hours), the deduplication window needs to be longer or the deduplication logic needs to check for metric improvement between events.

---

## Failure Modes & Mitigations

**Baseline model cold start.** New metric series have no history to build an STL model from. The mitigation is to default to a rolling 7-day z-score model with hour-of-week bucketing, which requires only a week of data rather than the several weeks needed for a reliable STL seasonal decomposition. Alert thresholds for cold-start metrics are set conservatively (higher z-score threshold) to reduce false positives during the warmup period. The metric ingestion service tags each series with its model type (stl vs rolling_zscore) so operators know which detections are based on mature models.

**Correlation engine missing dependencies.** If the dependency graph is incomplete or stale, correlated anomalies on related services are not grouped into a single incident. This results in alert storms — multiple independent-looking pages for what is actually one incident. The mitigation is continuous dependency graph refresh from service mesh telemetry (so new service relationships are automatically discovered) and a heuristic fallback: if more than 3 high-severity anomaly events occur within 5 minutes across any set of services (regardless of dependency relationship), group them as a probable incident.

**LLM enrichment hallucination.** The LLM might generate a confident-sounding but incorrect root cause hypothesis. Since engineers are trained to critically evaluate LLM output, the bigger risk is a plausible-sounding wrong hypothesis that anchors the on-call engineer in the wrong direction during a time-critical incident. Mitigations: clearly label hypotheses as AI-generated, include the confidence score and the supporting evidence for each hypothesis, and prominently feature similar historical incidents (with verified resolution notes) alongside the LLM output so engineers can compare.

**Runbook automation side effects.** An automated runbook that executes on a false-positive incident could cause disruption. The mitigations are: only automate high-confidence, low-risk actions; require an explicit human approval step for anything destructive; implement a canary step in every runbook that checks whether the remediation target is in the expected state before executing (if the disk isn't actually full, don't run the cleanup); and maintain a full audit trail so the blast radius of any incorrect automation is forensically traceable.

**Kafka consumer lag during a monitoring system storm.** When a large incident causes thousands of anomaly events simultaneously, the correlation engine may fall behind. Consumer lag increases and newer anomaly events are processed later than their timestamp. The mitigations: horizontal scaling of the correlation engine (more consumer instances handle more partitions in parallel); priority lanes in Kafka (critical services get a high-priority topic partition that is consumed first); and graceful degradation where the correlation engine emits incidents based on incomplete correlation data rather than waiting for the full window.

---

## Scaling Considerations

Metric ingestion is the highest-throughput component and typically the first bottleneck. VictoriaMetrics is designed for this — it ingests data via multiple parallel writers and handles millions of time series efficiently on a single high-memory node. As the metric corpus grows, horizontal scaling of VictoriaMetrics via cluster mode distributes the write load across nodes with consistent-hash routing. The Kafka metric-stream topic should have enough partitions to saturate the desired ingestion throughput — a useful rule of thumb is one partition per peak-throughput 10MB/s of metric data.

The baseline modeling service maintains in-memory model state for each metric series. This is the memory-intensive component — a fleet of 10,000 metric series, each with a model requiring a few KB of state, requires on the order of 100MB of memory just for model parameters, which is manageable. At 1 million metric series, that's 10GB per instance, which requires careful memory management or offloading cold model state to Redis. Model state for series that haven't received new data in 24 hours can be swapped to Redis and loaded back on demand, keeping the hot in-memory footprint bounded.

The correlation engine's sliding window in Redis scales with the volume of anomaly events. At high event rates, a 10-minute window across thousands of services contains millions of entries. Redis sorted sets for temporal windowing are efficient but not infinite — monitoring Redis memory usage and setting appropriate TTLs on the window entries keeps memory bounded. For very high event rates, reducing the window to 5 minutes and relying more heavily on the dependency graph (which has O(1) lookup) provides a workable trade-off.

The LLM enrichment service is rate-limited by the LLM provider. At high incident rates (during a major outage affecting thousands of services), the system may generate hundreds of incidents in minutes. Enrichment requests should be queued and processed at the provider's rate limit rather than being dropped. Priority queueing (critical severity incidents get enrichment first) ensures the highest-value enrichments aren't delayed by enrichment of low-severity incidents.

---

## Tech Stack

Python is the primary language for the anomaly detection and baseline modeling components — statsmodels for STL decomposition, scikit-learn for Isolation Forest, and Prophet (Meta's time series forecasting library) for services that need long-horizon seasonality modeling. The Kafka consumer loops are implemented with confluent-kafka-python or faust (a Python stream processing library). FastAPI handles the metric ingestion and incident management APIs.

For the time-series database, VictoriaMetrics is the recommended choice — it's Prometheus-compatible, handles high cardinality metrics well, and provides excellent compression. InfluxDB is the alternative for teams already using the TICK stack. PostgreSQL with TimescaleDB is a viable option for teams that want to consolidate the time-series data with the incident records in a single managed service.

Kafka (Confluent Cloud managed, or MSK on AWS) is the event bus. Redis Cluster handles the model parameter cache, anomaly window, and deduplication state. PostgreSQL handles incident records and audit logs. Qdrant handles the incident history vector search. MongoDB handles the dependency graph and runbook definitions.

The LLM for enrichment is GPT-4o — the hypothesis generation quality is noticeably better than smaller models for this use case, which involves reasoning about causal relationships across multiple service domains. Claude 3.5 Sonnet is a strong alternative. The embedding model for incident similarity search is `text-embedding-3-small`.

PagerDuty for on-call routing and incident management. Slack for team-wide visibility. Grafana for metric dashboards and the anomaly visualization UI. Terraform for infrastructure as code (ensuring the monitoring system's own infrastructure is reproducible and version-controlled).

---

## Cost Considerations

The dominant cost in a large deployment is the time-series database storage and the Kafka throughput. VictoriaMetrics charges for managed cloud hosting based on active series count and ingestion rate — at 1 million active metric series with 15-second scrape intervals, that's roughly 4 million data points per minute, which on VictoriaMetrics Cloud costs in the range of $2,000-$4,000/month depending on retention period. Self-hosted on compute instances is cheaper but adds operational overhead. Kafka costs scale with throughput and storage retention — MSK charges by broker hour plus storage, typically $500-$2,000/month for a production-sized cluster.

LLM enrichment costs are bounded by incident volume. At 1,000 incidents per month (common for a medium-sized infrastructure), each requiring a 5,000-token LLM call for enrichment, the monthly LLM cost is roughly $50-100 at GPT-4o pricing — negligible. The cost becomes meaningful only at extremely high incident volumes (tens of thousands of incidents per month), at which point the right optimization is improving the correlation and deduplication logic to reduce incident count rather than skimping on enrichment quality.

The incident similarity search via vector database is low cost — Qdrant on a small instance or Pinecone's starter tier handles this workload well. The incident corpus grows slowly (thousands of incidents per month, each a few hundred tokens of text), and the search volume is modest (one similarity search per new incident).

---

## Monitoring & Observability

The meta-challenge in monitoring an observability system is that the monitoring system's own health must be tracked separately. A set of synthetic metrics (heartbeat metrics emitted by each pipeline stage every 30 seconds) provides a continuous health signal. If the baseline modeling service stops emitting its heartbeat metric, the system detects this as a gap in the metric stream and triggers an alert on the monitoring system itself via a separate out-of-band alerting channel (a simple uptime monitoring service that pages independently of the main pipeline).

**Detection latency** — the time from metric ingestion to anomaly event emission — should be tracked as a p99 metric for each service tier. The target is under 30 seconds end-to-end. If p99 exceeds 60 seconds, it indicates Kafka consumer lag in the anomaly detection stage, which needs investigation. Separately track the time from anomaly event to PagerDuty page — this should be under 60 seconds, with LLM enrichment arriving within 120 seconds.

**False positive rate** is the most important quality metric for the detection system. Track it by collecting engineer feedback on every alert: was the alert a real incident or a false positive? After resolving each incident, record whether the anomaly detection fired appropriately. A weekly false positive rate above 5% for critical services indicates the detection thresholds or seasonal models need calibration. False positive rate by service, by metric type, and by model age (how long since the model was last fully refitted) helps identify specific areas for improvement.

**Hypothesis accuracy** — whether the LLM's root cause hypotheses were directionally correct — requires retrospective tagging after incidents are resolved. Engineers who close incidents should tag whether the top hypothesis was correct, partially correct, or wrong. This provides a continuous accuracy signal for the enrichment pipeline and surfaces cases where the incident history store is lacking historical examples for certain pattern types.

**Runbook automation success rate** tracks what fraction of automated runbook executions actually resolved the incident. A success rate below 70% for a particular runbook pattern indicates the pattern matching is too aggressive and the confidence threshold should be raised. Track time-to-resolution for automatically resolved incidents versus manually resolved incidents — successful automation should produce significantly faster resolution times.
