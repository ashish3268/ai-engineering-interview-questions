# How Do You Approach Capacity Planning for an AI System?

## Overview

Capacity planning for an AI system is the discipline of estimating how much compute, memory, storage, and network the system needs to serve a target load — and then choosing an infrastructure configuration that meets that load today while scaling predictably as load grows. The output of capacity planning is not a static infrastructure list but a dynamic model: token throughput projections, GPU utilization targets, queue depth thresholds for auto-scaling, batch size tuning curves, and cost-per-inference estimates at various scales. A typical capacity planning engagement starts with characterizing the workload (what types of requests, what input/output sizes, what latency SLAs), translates that into hardware requirements using benchmark data and utilization models, establishes load testing methodology to validate the model empirically, defines auto-scaling triggers to handle peak load without over-provisioning at baseline, and produces cost projections that feed engineering and finance decisions. The plan is validated before launch and revisited whenever the model, traffic pattern, or latency requirements change.

---

## Requirements

### Functional

The capacity plan produces a concrete infrastructure specification: number and type of GPU instances for model inference, number of CPU instances for supporting services, memory requirements per component, storage requirements, and networking bandwidth. It includes a token throughput model — how many input tokens and output tokens the system can process per second per GPU, and how that translates into concurrent user capacity given the distribution of request sizes. It defines auto-scaling policies: what metrics trigger scale-out, what thresholds trigger scale-in, and what the minimum and maximum fleet sizes are. It defines load testing scenarios that validate the infrastructure can actually meet the SLAs under simulated production traffic, including peak load. It produces cost-per-inference estimates at current and projected scale, broken down by compute, memory, storage, and API costs.

### Non-Functional

The capacity model must be accurate enough to avoid both under-provisioning (which causes SLA breaches and user-facing degradation) and over-provisioning (which wastes money). It should give at least 2 weeks of lead time for provisioning decisions — GPU instances are not always immediately available, especially at scale. The model should be living documentation that is updated when traffic patterns change, when the model is upgraded or swapped, or when the cost of compute changes. It should distinguish between sustained load (the baseline that needs to be always-on provisioned) and peak load (the burst that auto-scaling handles), since under-provisioning for peaks is the most common production failure in AI systems.

---

## High-Level Architecture

Capacity planning spans all layers of the inference stack. This diagram shows the components that need to be modeled and the relationships between them.

```
  Incoming Traffic
       │
       ▼
  Request Queue
  (depth = backpressure signal)
       │
       ▼
  API Server Pool
  (CPU, stateless, autoscaled)
       │
       ▼
  ┌────┴─────────────────┐
  │   Inference Tier     │
  │                      │
  │  ┌──────────────┐    │
  │  │  GPU Cluster │    │
  │  │  (vLLM/TGI)  │    │
  │  │              │    │
  │  │ Batch engine │    │
  │  │ KV cache     │    │
  │  │ Token budget │    │
  │  └──────────────┘    │
  └────────────────────-─┘
       │
       ▼
  Serving Infrastructure
  (load balancer, scheduler,
   paged attention, continuous
   batching)
       │
       ▼
  Supporting Services
  (embedding servers,
   vector DB, cache layer)
       │
       ▼
  Observability Stack
  (metrics, tracing, alerts)
```

---

## Key Components

**Throughput Model** is the mathematical core of capacity planning. It starts with the key question: how many tokens per second can a given GPU configuration process, and what is the relationship between batch size, sequence length, and throughput? For autoregressive LLM inference, the answer is nuanced: the prefill phase (processing input tokens) is compute-bound and benefits from large batches and long sequences; the decode phase (generating output tokens one at a time) is memory-bandwidth-bound and throughput is determined primarily by how quickly the KV cache can be read per step. An A100 80GB GPU running Llama-3 70B in FP16 (via tensor parallelism across two GPUs) can process roughly 1,000-2,000 input tokens/second during prefill and generate at roughly 40-80 tokens/second during decode, depending on batch size. These numbers are benchmarked empirically for your specific model, serving framework, quantization strategy, and GPU type — they are not universal and should never be assumed from theoretical peak FLOPS.

**GPU Utilization Target** defines how hard to run the GPUs. Running GPUs at 100% utilization sounds efficient but leaves no headroom for traffic spikes — at 100% utilization, a 10% traffic increase causes requests to queue and latency to spike immediately. The standard target for production inference workloads is 60-75% GPU utilization under sustained load, reserving 25-40% headroom for burst absorption before auto-scaling kicks in. This means you provision for peak load at 70% utilization, not 100%, which looks like over-provisioning on a cost spreadsheet but is required for latency SLAs. GPU utilization here refers specifically to SM (streaming multiprocessor) utilization, not just GPU memory occupancy — both matter, and a GPU can be memory-bound (high memory utilization, low SM utilization) or compute-bound (high SM utilization), which requires different optimization strategies.

**Batch Size Optimization** is one of the highest-leverage tuning decisions in LLM serving. Larger batches improve GPU utilization (more tokens processed per kernel launch, better arithmetic intensity) but increase latency for individual requests that wait in the batch. The optimal batch size is the largest batch that still meets the latency SLA for first token time. In practice, continuous batching (as implemented by vLLM and TGI) makes this dynamic — requests are batched based on what is available at the moment a GPU step is ready, rather than waiting for a fixed batch size to fill. Continuous batching maximizes throughput without the worst-case latency of static batching where a request waits for a full batch to accumulate. The batch size parameter to tune is the max tokens in flight (the maximum number of in-progress requests the serving system holds simultaneously), not a static batch count.

**Queue Depth Monitoring** is the leading indicator of capacity saturation. When the request queue grows faster than it is being drained, the system is under-provisioned for the current load. Monitoring queue depth as a real-time metric (updated every 5-10 seconds) gives the auto-scaler an early warning signal before latency degrades — latency spikes are a lagging indicator that appear after the queue has already grown. The queue depth alert threshold is set based on the expected drain time: if the queue contains more than 30 seconds of work at the current drain rate, scale out immediately.

**KV Cache Management** is the GPU memory constraint that determines how many concurrent requests can be in flight simultaneously. Each request in the decode phase holds a KV cache on the GPU proportional to the number of tokens generated so far times the number of layers times the model's hidden dimension. A 70B parameter model with an 8K context window, running on an A100 80GB with FP16 precision, might use roughly 2-4GB of KV cache per long in-flight request. This limits the number of simultaneous long requests the GPU can hold before it runs out of memory. Paged Attention (vLLM's core innovation) manages KV cache memory in fixed-size pages — like virtual memory for GPU memory — and dramatically reduces memory fragmentation, allowing more concurrent requests than a contiguous KV cache allocation would permit.

---

## Data Flow

Capacity planning is not a runtime data flow in the same sense as serving — it is an analytical workflow that produces the infrastructure specification.

1. **Workload characterization**: collect or estimate the distribution of request types — request arrival rate (requests per second, with daily/weekly seasonality), input token distribution (P50, P90, P95, P99 input lengths), output token distribution (P50, P90, P95, P99 output lengths), and latency SLAs (first token latency SLA, end-to-end completion latency SLA). For an existing system, these come from production metrics. For a new system, they come from product requirements and comparable system benchmarks.

2. **Hardware benchmark**: run the target model on the target hardware configuration (GPU type, tensor parallelism degree, quantization) at various batch sizes and sequence lengths, measuring: prefill throughput (tokens/sec), decode throughput (tokens/sec), first token latency (ms), and KV cache memory consumption per in-flight request. This benchmark data is the empirical foundation of the capacity model.

3. **Throughput model construction**: combine the workload characterization with the hardware benchmark to build the throughput model. Given the request arrival rate and the input/output token distributions, compute the token throughput demand (input tokens/sec + output tokens/sec). Divide by the measured per-GPU throughput to get the minimum number of GPUs needed to serve the demand. Apply the utilization headroom factor (divide by 0.7 for 70% target utilization) to get the production fleet size.

4. **KV cache constraint check**: verify that the GPU memory available for KV cache, divided by the per-request KV cache size at P95 input length, is sufficient for the target concurrent request count. If the KV cache constraint is tighter than the throughput constraint, the GPU count must be increased further to provide more KV cache memory.

5. **Auto-scaling policy definition**: define scale-out triggers (queue depth > 30 seconds, GPU utilization > 75% for 2 minutes) and scale-in triggers (GPU utilization < 40% for 10 consecutive minutes). Define minimum fleet size (enough to handle baseline load at 70% utilization) and maximum fleet size (enough to handle peak load, constrained by budget). Define scale-out step size (add N GPUs at a time) and cooldown period (wait M minutes before another scale-out).

6. **Cost projection**: multiply the fleet configuration by the instance cost per hour at each utilization tier (baseline, average, peak). Sum across GPU instances, CPU instances, storage, and networking. Compare against the budget. If over budget, revisit quantization strategies, model selection, or caching strategies to reduce the cost.

---

## Workflow Orchestration

Capacity planning itself is a periodic human-driven workflow, not a real-time automated pipeline. But several of the inputs to the capacity plan benefit from automation: collecting workload characterization metrics from production is automated via the observability stack; running GPU benchmarks on new hardware configurations is scripted and reproducible; and auto-scaling decisions are fully automated based on the policy defined in the capacity plan.

The auto-scaling workflow is the most operationally critical orchestrated process. It runs continuously in the background: every 60 seconds, the auto-scaler evaluates the current GPU utilization, queue depth, and the trend of each metric over the past 5 minutes. A scale-out decision is triggered when either the queue depth or GPU utilization threshold is exceeded and the trend is increasing. Scale-out provisions new GPU instances, waits for them to register as healthy (typically 2-5 minutes for large GPU instances to boot and load the model), and adds them to the serving pool. Scale-in is more conservative — it requires sustained under-utilization for 10 minutes before removing instances, to avoid thrashing between scale-out and scale-in during variable load periods. Kubernetes HPA (Horizontal Pod Autoscaler) handles this for CPU-based workloads; GPU autoscaling typically requires custom operators or KEDA (Kubernetes Event-Driven Autoscaling) configured with the GPU utilization and queue depth metrics.

---

## Database Design

Capacity planning depends on a data infrastructure that captures and retains the metrics needed for workload characterization and model validation.

**Time-series database (Prometheus + Thanos or InfluxDB)** stores all inference metrics at high resolution — GPU utilization, queue depth, request rate, token throughput, latency percentiles — at 15-second or 60-second granularity. Long-term retention (90+ days) is needed to characterize seasonality patterns (weekly peaks, monthly variation, yearly growth trends) that inform the capacity model. Thanos extends Prometheus with long-term storage and global query capability across multiple clusters. The time-series database is queried during capacity planning exercises to compute demand statistics and during auto-scaling to provide real-time trigger signals.

**PostgreSQL** stores the capacity plan itself as a structured document: the workload assumptions, benchmark results, fleet configuration, auto-scaling policy, and cost projections. It also stores load test results (test configuration, traffic profile, observed metrics, pass/fail status) for traceability — when you add capacity and run a load test to validate it, you want a durable record of what you tested and what happened. Versioned capacity plans let you track how assumptions and infrastructure evolved over time.

**Redis** is the real-time signaling layer for the auto-scaler. The current queue depth, current GPU utilization, and scale-out/scale-in decision state are maintained in Redis so the auto-scaler can read them atomically with sub-millisecond latency. Redis is also where rate limiting state lives — the token bucket counters that enforce request rate limits during periods when the system is near capacity.

---

## Caching Strategy

Caching in the context of capacity planning is not just a quality-of-life optimization — it is a capacity relief valve. Requests that are served from cache do not reach the GPU cluster, which means the cache hit rate directly reduces the effective request rate that the GPU fleet must handle. A 30% semantic cache hit rate means the GPU fleet only needs to be sized for 70% of the gross request volume.

**Semantic response cache (Redis)** should be implemented before finalizing the capacity plan, because the cache hit rate is an input to the GPU fleet sizing. If you size the fleet assuming zero caching and then add caching later, you will be over-provisioned by whatever the hit rate turns out to be. Estimate the cache hit rate from query log analysis (what fraction of incoming queries are duplicates or near-duplicates of prior queries?) before committing to a fleet size.

**KV cache reuse (prefix caching)** is a model-serving-level caching optimization that is highly relevant to capacity. vLLM supports prefix caching: if multiple requests share a common system prompt prefix (as is common when all users of a product interact with the same system prompt), the KV cache for that prefix is computed once and reused for all requests that share it. This can dramatically reduce the computation cost for the prefill phase of every request. The effective throughput improvement from prefix caching can be 30-50% for workloads with long shared system prompts — a significant capacity multiplier that should be quantified and included in the throughput model.

---

## Session Management

Session state is a capacity concern because long conversations accumulate tokens. A conversation 20 turns deep might contain 10,000+ tokens of history that must be included in each new request's context, increasing both the compute cost and the KV cache memory consumption of each incremental turn compared to a fresh single-turn request. Capacity planning must account for the distribution of conversation lengths, not just the distribution of single-request sizes.

The mitigation strategies for long conversation cost — conversation summarization, sliding window context, pruning low-relevance history — all affect the token distribution and therefore the capacity model. If conversation summarization is in place and caps effective context at 4K tokens, the capacity model uses that cap rather than the raw conversation length distribution. The capacity plan should document which context management strategy is assumed and what happens if that assumption changes.

---

## Flow Diagrams

### Capacity Planning Workflow

```mermaid
flowchart TD
    A([Capacity planning trigger\nnew system, model change, traffic growth]) --> B[Step 1: Workload Characterization\nCollect from production metrics\nor estimate from requirements]
    B --> C[Define request distribution:\nRequests/sec P50 P95 peak\nInput token length P50 P95 P99\nOutput token length P50 P95 P99\nLatency SLA: TTFT + total]

    C --> D[Step 2: Hardware Benchmark\nRun target model on candidate GPU\nat varying batch sizes + sequence lengths]
    D --> E[Measure:\nPrefill throughput tokens/sec\nDecode throughput tokens/sec\nFirst token latency ms\nKV cache memory per request\nMaximum concurrent requests]

    E --> F[Step 3: Throughput Model\nDemand = RPS × avg input tokens +\nRPS × avg output tokens]
    F --> G[GPU count = demand tokens/sec\n÷ per-GPU throughput\n÷ target utilization 0.70]

    G --> H{KV cache constraint\ntighter than throughput?}
    H -->|Yes| I[Increase GPU count\nuntil KV cache memory\nsupports target concurrency]
    H -->|No| J[Throughput constraint governs\nuse throughput-derived count]
    I --> K[Add utilization headroom factor\nMin fleet: 70% utilization at baseline\nMax fleet: 70% utilization at peak]
    J --> K

    K --> L[Step 4: Define Auto-Scaling Policy\nScale-out triggers:\nQueue depth + GPU utilization\nScale-in triggers:\nSustained under-utilization 10 min\nMin/max fleet bounds]
    L --> M[Step 5: Cost Projection\nBaseline cost × baseline hours\n+ scale-out cost × expected duration\n+ storage + networking]

    M --> N{Cost within budget?}
    N -->|Over budget| O[Evaluate levers:\nQuantization INT8/INT4\nSmaller model\nHigher cache hit rate\nBatch size increase]
    O --> F
    N -->|Within budget| P[Step 6: Validate with Load Test\nRun traffic simulation\nat baseline + 2× + peak]
    P --> Q{Load test pass?}
    Q -->|SLA breached| R[Identify bottleneck\nIncrease fleet or tune serving config]
    R --> P
    Q -->|Pass| S([Capacity plan finalized\nDocument and schedule review])
```

---

### Auto-Scaling Decision Loop

```mermaid
flowchart TD
    A([Every 60 seconds\nauto-scaler evaluates]) --> B[Read current metrics from Redis:\nGPU utilization avg over 2 min\nRequest queue depth\nQueue drain rate tokens/sec]
    B --> C{Queue depth > threshold\nor GPU util > 75%?}

    C -->|No| D{GPU util < 40%\nfor past 10 minutes?}
    D -->|No| E([No action\nloop continues])
    D -->|Yes| F{Current fleet > minimum?}
    F -->|No| E
    F -->|Yes| G[Scale in: remove 1 GPU instance\nwait for drain of in-flight requests\ncooldown: 5 minutes before next scale-in]
    G --> E

    C -->|Yes| H{Currently scaling out?\ncooldown active?}
    H -->|Yes - cooldown| I([Wait for cooldown\nno additional scale-out])
    H -->|No| J[Compute required instances:\ntarget = ceil queue_drain_demand\n÷ per-GPU throughput ÷ 0.70]
    J --> K[Provision N new GPU instances\nvia Kubernetes or cloud API]
    K --> L[Wait for instances to register healthy\ntypically 2-5 minutes for GPU boot + model load]
    L --> M[Add to serving pool\nload balancer updated]
    M --> N[Set cooldown timer: 3 minutes\nbefore next scale-out evaluation]
    N --> E
```

---

### Load Testing Methodology

```mermaid
flowchart TD
    A([Load test initiated]) --> B[Define test scenarios:\nBaseline: 100% of expected avg load\nStress: 150% of expected avg load\nPeak: 200% of expected avg load\nSpike: ramp from 0 to peak in 60 sec]
    B --> C[Configure traffic generator\nLocust / k6 / custom\nSample prompts from production distribution\nor representative synthetic set]

    C --> D[Run baseline scenario\n10 minutes at 100% load\nwarm up 2 minutes excluded]
    D --> E{Baseline SLAs met?\nTTFT P99 < target\nTotal latency P99 < target\nError rate < 0.1%}
    E -->|No| F[Investigate bottleneck\nGPU? Queue? API server? Cache?]
    F --> G[Apply fix:\nScale fleet / tune batch size\n/ increase cache hit rate]
    G --> D

    E -->|Yes| H[Run stress scenario\n10 minutes at 150% load]
    H --> I{Stress SLAs met?\nor degraded gracefully\nno errors?}
    I -->|Hard failures| F
    I -->|Graceful degradation| J[Run peak scenario\n10 minutes at 200% load\nwith auto-scaling enabled]
    J --> K{Auto-scaling triggers?\nNew instances provision\nbefore SLA breached?}
    K -->|Scale-out too slow| L[Reduce auto-scaling threshold\nor pre-warm additional instances]
    L --> J
    K -->|Scale-out timely| M[Run spike scenario\n0 to peak in 60 seconds]
    M --> N{Spike handled?\nNo error spike during\nscale-out lag?}
    N -->|Errors during lag| O[Implement request queuing\nduring scale-out lag period]
    O --> M
    N -->|Handled| P[Load test passed\nDocument results in PostgreSQL]
    P --> Q([Capacity plan validated])
```

---

## API Design

Capacity planning is not primarily an API-first problem, but the systems that support it — auto-scaling controllers, observability dashboards, and load testing infrastructure — need clean APIs.

### 1. Observability and Metrics API

The inference serving layer (vLLM, TGI) exposes Prometheus-compatible metrics endpoints that the auto-scaler and monitoring infrastructure scrape:

```
GET  /metrics
Returns: Prometheus text format
  vllm:gpu_cache_usage_perc        -- KV cache utilization 0.0-1.0
  vllm:num_requests_running         -- currently scheduled requests
  vllm:num_requests_waiting         -- queued requests
  vllm:num_preemptions_total        -- requests preempted due to memory pressure
  vllm:prompt_tokens_total          -- cumulative input tokens processed
  vllm:generation_tokens_total      -- cumulative output tokens generated
  vllm:time_to_first_token_seconds  -- histogram of TTFT
  vllm:time_per_output_token_seconds -- histogram of decode step latency
```

These metrics are the real-time inputs to auto-scaling decisions and the historical inputs to capacity planning. They are the most important metrics to instrument before any capacity planning work begins.

### 2. Auto-Scaler API

The auto-scaler exposes an API for observing its decisions and overriding them during incidents:

```
GET  /autoscaler/status
Returns: {
  current_instances: int,
  min_instances: int,
  max_instances: int,
  current_gpu_utilization: float,
  current_queue_depth: int,
  last_scale_out: timestamp,
  last_scale_in: timestamp,
  cooldown_active: boolean
}

POST /autoscaler/override
Body:    { target_instances: int, reason: string, duration_minutes: int }
Returns: { acknowledged: true }
```

The override endpoint is used during incidents when an operator needs to manually pre-scale ahead of an anticipated spike (product launch, marketing event) without waiting for the auto-scaler's trigger threshold to be hit.

### 3. Load Test API

```
POST /loadtest/runs
Body:    { scenario: "baseline"|"stress"|"peak"|"spike",
           duration_minutes: int, target_rps: float,
           prompt_distribution: "production"|"synthetic"|"custom" }
Returns: { run_id, status: "queued" }

GET  /loadtest/runs/{run_id}
Returns: { status, metrics: { p50_ttft_ms, p99_ttft_ms, p99_total_ms,
                               error_rate, throughput_tokens_sec,
                               max_queue_depth, gpu_util_avg } }
```

Load test results are stored in PostgreSQL and linked to the capacity plan version they were run against. When the capacity plan is revised, new load tests run against the revised configuration provide a before/after comparison.

### Keeping Latency Low

The auto-scaler's latency budget is not in the millisecond range — scale-out decisions take seconds and instance provisioning takes minutes. The relevant "latency" for auto-scaling is the end-to-end time from the moment traffic exceeds capacity to the moment new capacity is serving requests. This is typically 3-7 minutes for GPU instances (boot time + model load time), which means the auto-scaler must trigger scale-out before the queue depth becomes a user-visible latency problem.

Pre-warming is the technique for making scale-out appear faster: keep a small pool of warm standby instances (model already loaded, not yet in the serving pool) that can be added to the pool in under 30 seconds rather than waiting for full boot time. The cost of warm standby instances must be weighed against the latency improvement — for systems with very spiky traffic profiles, the cost is justified. For systems with gradual ramp-up patterns, trigger-based provisioning is sufficient.

---

## API Gateway & Load Balancing

The API gateway sits in front of the inference tier and provides the queue-based backpressure that the auto-scaler monitors. When the inference tier is at capacity, the gateway holds requests in a queue rather than dropping them — this provides the queue depth signal that triggers auto-scaling. The queue is implemented in Redis, which allows the gateway and the auto-scaler to share a consistent view of queue depth without any synchronization protocol.

Load balancing across GPU instances uses a weighted round-robin where the weight of each instance reflects its current load (requests in flight / max concurrent requests). An instance at 80% capacity receives fewer new requests than an instance at 40% capacity. This load-aware distribution is important for LLM serving because request processing time is highly variable — a request that generates 1,000 tokens takes 10x longer than one that generates 100 tokens, and naive round-robin will pile requests onto instances that happen to be running long-completion requests.

TLS termination at the gateway, mTLS between gateway and inference instances, and TLS 1.3 with session resumption for external connections all follow the standard patterns. The inference tier does not need to handle TLS — the gateway-to-inference communication is within the private VPC over mTLS enforced by the service mesh.

Circuit breakers at the gateway protect against GPU instance failures. If an instance returns errors or stops responding to health checks, it is removed from the load balancing pool within 10 seconds. The request that was in-flight on the failing instance is retried on a healthy instance if it was idempotent (generation requests are not naturally idempotent — retrying a generation will produce a different output — so retries should be logged and the duplicate handled at the application layer rather than transparent to the user).

---

## Key Design Decisions & Trade-offs

**Targeting 70% GPU utilization versus higher.** Running at 70% feels wasteful when the hardware is only busy 70% of the time. But the purpose of the 30% headroom is to absorb traffic spikes before they cause latency degradation — at 100% utilization, even a 5% traffic increase causes queue buildup. The economic calculation is: what does it cost to run at 70% versus 100% utilization? At 70%, you provision 43% more GPUs (1/0.70 = 1.43) than at 100%. This is the "insurance premium" for meeting latency SLAs during burst. For latency-sensitive workloads (conversational AI, real-time search) this is the right trade-off. For batch processing workloads with no latency SLA, running at 90%+ is appropriate.

**Continuous batching versus static batching.** Static batching — waiting for a fixed number of requests before executing a batch — maximizes GPU utilization but introduces unpredictable wait times for individual requests. Continuous batching (vLLM/TGI's approach) adds new requests to the batch as soon as a GPU step is ready, without waiting for a full batch. The result is much lower first-token latency with only modestly lower throughput than optimal static batching. For any user-facing workload, continuous batching is the right choice. For pure offline batch processing, static batching with larger batch sizes maximizes throughput.

**Quantization trade-offs (FP16 vs INT8 vs INT4).** Quantizing the model weights reduces memory footprint and increases throughput at the cost of some quality degradation. FP16 is the standard for production — full precision with good GPU utilization. INT8 quantization (bitsandbytes AWQ) reduces memory by ~50% and increases throughput by 20-40% with minimal quality loss on most tasks. INT4 (GPTQ, AWQ) cuts memory by ~75% but with more noticeable quality degradation on complex reasoning tasks. For capacity planning, the choice of quantization level should be driven by whether the system is memory-bandwidth-bound (where lower precision helps significantly) or compute-bound (where it helps less). Benchmark the quality-throughput trade-off for your specific task before choosing.

**Tensor parallelism versus pipeline parallelism.** Large models (70B+ parameters) do not fit on a single GPU in FP16. The two distribution strategies are tensor parallelism (split each layer across multiple GPUs, all GPUs collaborate on each forward pass) and pipeline parallelism (split layers across GPUs in sequence, each GPU processes one stage of the pipeline). Tensor parallelism has lower latency (all GPUs work on every token step) but requires high-bandwidth inter-GPU communication (NVLink ideally). Pipeline parallelism has lower communication overhead but introduces pipeline stages that add latency. For latency-sensitive serving, tensor parallelism across NVLink-connected GPUs is strongly preferred. Pipeline parallelism makes more sense for batch inference where throughput matters more than latency.

**Pre-warming versus on-demand provisioning.** Cold-start latency for a GPU instance is 2-5 minutes (instance boot + model load). If auto-scaling reacts only to current demand, every traffic spike causes a 2-5 minute period where the system is under-provisioned and latency suffers. Pre-warming keeps standby instances warm (model loaded, not in serving pool) ready to absorb spikes in under 30 seconds. The cost of warm standby depends on the spike profile — for systems with predictable daily peaks (morning traffic surge, end-of-business batch jobs), scheduled pre-warming before the expected spike is more cost-efficient than always-on warm standby.

**Modeling peak load versus sustained load separately.** A common capacity planning mistake is sizing the fleet for average load when peak load is what breaks the SLA. The fleet must be able to handle peak load at 70% utilization. Average load at 70% utilization would leave insufficient headroom during peaks and cause queue buildup. The correct formula uses peak RPS (not average) to determine the minimum fleet size, and uses average load to compute the expected cost (since the fleet scales in during off-peak). This means the peak-to-average ratio of traffic is a key input to both the fleet size and the cost model.

---

## Failure Modes & Mitigations

**Capacity model based on wrong workload assumptions.** If the request distribution in production is significantly different from the assumptions used in capacity planning (longer prompts, higher concurrency, different output length distribution), the fleet will be over- or under-provisioned. Mitigation: instrument the production workload from day one, feed real metrics back into the capacity model, and rerun the model monthly. Treat the first month of production as a calibration period and plan for a capacity revision after real data is available.

**Auto-scaling too slow for spike traffic.** A sudden spike — a viral product moment, a marketing email going out — can cause a 5-10x traffic increase in seconds. Auto-scaling reacts to current load, but provisioning new GPU instances takes minutes. During the lag, the queue grows and latency spikes. Mitigation: implement a request queue with a bounded depth at the API gateway. Requests that exceed the queue depth receive a 503 with a `Retry-After` header rather than timing out silently. The queue provides backpressure that prevents the system from being overwhelmed, and the 503 with retry gives clients a graceful degradation path. Pre-warm instances ahead of known events.

**GPU memory exhaustion causing OOM crashes.** If the KV cache fills completely (too many concurrent long-running requests), the inference server runs out of GPU memory and crashes. vLLM mitigates this via request preemption — it can pause lower-priority requests and free their KV cache pages to make room for higher-priority ones — but this increases latency for preempted requests. Mitigation: set maximum concurrent requests limits in the serving configuration based on the KV cache capacity analysis from the capacity plan. Monitor `vllm:num_preemptions_total` as an early warning that the system is operating near its KV cache limit.

**Thermal throttling reducing effective throughput.** GPU workloads that run at high utilization for extended periods may trigger thermal throttling, reducing clock speeds and throughput by 10-30%. This is particularly common in cloud environments where GPU instances are densely packed. Mitigation: run sustained load tests for 30+ minutes (not just short bursts) to detect thermal effects. Include thermal-adjusted throughput in the capacity model rather than peak spec-sheet throughput.

**Cost overrun from stuck auto-scaling state.** A bug in the scale-in logic (or a policy misconfiguration) can prevent scale-in from triggering, leaving the fleet at peak size indefinitely after traffic returns to baseline. Mitigation: set a maximum fleet duration — if the fleet has been at peak size for more than 2 hours with GPU utilization below 40%, alert on-call to manually investigate. Implement a cloud budget alert that fires when hourly compute cost exceeds 150% of expected baseline cost.

---

## Scaling Considerations

LLM inference scaling has some properties that differ from conventional web service scaling. Adding more GPU instances increases throughput linearly — if one A100 can serve 100 requests/minute, 10 A100s serve 1,000 requests/minute, with no meaningful coordination overhead. This linear throughput scaling is what makes GPU auto-scaling effective. The caveat is that each instance needs the full model loaded in memory, which takes 2-5 minutes per instance cold start — much slower than adding a CPU instance that can start in under a minute.

Disaggregated prefill and decode is an emerging architecture that separates the prefill phase (compute-intensive, benefits from batching many different requests together) from the decode phase (memory-bandwidth-intensive, benefits from running many steps of a single request). By running prefill on high-compute nodes (A100s) and decode on cheaper memory-bandwidth-optimized nodes, the fleet can be independently scaled for each phase based on the workload characteristics. For workloads with long prompts and short completions, this significantly reduces cost by using fewer expensive GPUs for the decode phase.

Embedding servers scale independently from the LLM inference cluster. Embedding workloads are much less memory-intensive (smaller models) and more amenable to batching (no autoregressive decode), which means they can be served on smaller, cheaper GPU instances (T4 or A10) at much higher throughput per GPU dollar than full LLM inference. Sizing the embedding cluster separately from the LLM cluster avoids the mistake of over-provisioning expensive A100s to handle embedding work that T4s could handle at 1/10 the cost.

---

## Tech Stack

**Serving framework:** vLLM is the production standard for open-weight LLM serving — continuous batching, paged attention, tensor parallelism, and prefix caching are all first-class features. TGI (Text Generation Inference by Hugging Face) is a close alternative with better support for some quantization formats. For proprietary model APIs (OpenAI, Anthropic), the API client is the serving layer and capacity planning focuses on rate limit procurement rather than GPU fleet sizing.

**GPU hardware:** A100 80GB (NVLink) for large model serving (70B+ parameters) requiring high memory capacity and fast inter-GPU communication. H100 for the highest throughput-per-dollar for new deployments — roughly 3x faster than A100 on transformer inference. A10 for smaller models (7B-13B parameters) or embedding workloads where the full A100 is overkill. L4 for lightweight inference and cost-optimized deployments.

**Observability:** Prometheus for metric collection with a 90-day retention via Thanos. Grafana dashboards for GPU utilization, queue depth, latency percentiles, and cost-per-token visualization. OpenTelemetry for distributed tracing across the full request path (API server → inference server). Custom alert rules in Prometheus for auto-scaling triggers and SLA breach detection.

**Auto-scaling:** KEDA (Kubernetes Event-Driven Autoscaling) for GPU node scaling based on custom metrics (queue depth from Redis, GPU utilization from Prometheus). Cluster Autoscaler for node pool scaling when KEDA triggers pod scaling that requires new nodes. For AWS, Karpenter provides faster and more flexible node provisioning than the standard Cluster Autoscaler.

**Load testing:** k6 for HTTP load testing with custom scripts that sample from a prompt distribution. Locust for Python-native load testing with more flexible scenario scripting. Both can be run in distributed mode to generate thousands of requests per second from multiple workers.

**Cost management:** CloudHealth or Infracost for infrastructure cost tracking and projection. Custom dashboards in Grafana surfacing cost-per-1k-tokens broken down by request type and model.

---

## Cost Considerations

LLM inference cost is dominated by GPU compute. On AWS, an A100 instance (p4d.24xlarge, 8x A100 80GB) costs roughly $32/hour on-demand or $10-16/hour on reserved pricing. An H100 instance (p5.48xlarge, 8x H100 80GB) costs $100+/hour on-demand. For a model that achieves 1,000 tokens/second per A100 on decode, the cost per 1 million output tokens is roughly: ($32/hr / 8 GPUs) × (1/3600 hr/sec) / (1,000 tokens/sec) × 1,000,000 tokens ≈ $1.11 per 1M tokens. This back-of-envelope estimate helps validate whether self-hosting is economically competitive with the API provider's pricing for your expected scale.

The break-even point between self-hosting and using a managed API depends on volume. At 10 million tokens/day, the API costs (typically $0.50-15/million tokens depending on model) may exceed the cost of running your own infrastructure. The calculation must also include the engineering cost of maintaining the infrastructure, which is substantial. Most organizations under 100M tokens/day are better served by managed APIs from a total cost of ownership perspective; above that, self-hosting typically becomes economically attractive.

Spot instances reduce GPU compute cost by 50-80% but introduce interruption risk. The GPU serving workload can be adapted for spot instances by maintaining a small fleet of on-demand instances as the base (never interrupted) and running a larger spot fleet for burst capacity. When a spot instance is interrupted (a 2-minute warning is given), in-flight requests are drained and the instance is replaced. This requires the serving infrastructure to handle graceful request migration on instance preemption, which vLLM supports via its preemption mechanism.

---

## Monitoring & Observability

**GPU utilization and memory** are the primary infrastructure health metrics. Track SM utilization (compute), memory utilization (KV cache occupancy), and memory bandwidth utilization (decode throughput bottleneck indicator) on every GPU instance. Alert when any GPU is consistently above 85% SM utilization for more than 5 minutes — this is the threshold at which latency begins to degrade measurably.

**Token throughput** — input tokens/second and output tokens/second processed across the entire fleet — is the macro-efficiency metric. Divide by GPU count to get per-GPU throughput and compare against the benchmark baseline. A significant drop in per-GPU throughput indicates a regression in the serving configuration (a new model version, a configuration change, or a thermal issue).

**First token time (TTFT) distribution** is the user-facing latency SLA metric most sensitive to capacity pressure. As the system approaches capacity, TTFT grows because requests spend more time in the queue before their prefill begins. Track P50, P95, and P99 TTFT with a 1-minute resolution. A P99 TTFT breach is the clearest signal that capacity is insufficient for current load.

**Queue depth and drain rate** are the leading indicators of impending latency degradation. If queue depth is growing and drain rate is not keeping up, latency will spike within minutes. The auto-scaler monitors these continuously, but the dashboard should also surface them for human operators. A queue that grows steadily for 5 minutes without auto-scaling triggering (stuck scaler? max fleet reached? cooldown active?) requires immediate investigation.

**Cost per 1,000 tokens** is the long-term efficiency tracking metric. Compute this daily as (total infrastructure cost) / (total tokens processed). Track it over time to detect efficiency regressions (the ratio getting worse) or improvements (from quantization, batching, or caching improvements). A sudden spike in cost per token without a corresponding spike in quality often indicates the auto-scaler is stuck at peak fleet size unnecessarily.
