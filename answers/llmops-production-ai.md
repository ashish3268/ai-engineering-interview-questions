# LLMOps and Production AI

Questions and answers covering production deployment, monitoring, cost, and operational concerns for AI systems.

---

## Explain the AI product lifecycle from ideation to production.

Building an AI product looks deceptively similar to building a regular software product at the high level, but the details are significantly different, and the iteration loops are longer.

It typically starts with problem framing. You're figuring out whether your problem is actually a good fit for AI — is there a pattern to learn, do you have or can you get the right data, and what does success look like concretely? A lot of early AI projects fail because they skip this step and start with a model instead of a problem.

From there you move into data collection and experimentation. This is where you're building datasets, running prompt experiments or fine-tuning runs, and evaluating different approaches offline. You want to get a rough signal on what's feasible before you invest in building infrastructure. Keep a tight eval suite from the start — you need a way to measure whether things are getting better or worse as you iterate.

Once you have a direction that shows promise, you build out the prototype into something deployable: API integration, prompt management, output validation, basic guardrails. This is also when you start thinking seriously about latency, cost, and reliability requirements, because those constraints often change the architecture.

Then there's a staging phase — shadow testing or limited beta, where you gather real traffic but in a controlled way. This is where you discover the long tail of weird inputs you never tested for in the lab.

Production is never the end. LLM systems degrade over time in subtle ways — models get updated by providers, user behavior shifts, data drifts. So monitoring, feedback loops, and regular evaluation runs become ongoing operational work, not one-time setup. The lifecycle is genuinely cyclic: production signals feed back into evaluation, which drives the next iteration.

---

## What is LLMOps, and how does it differ from traditional MLOps?

LLMOps is the set of practices, tools, and processes for deploying and operating LLM-based applications in production. It borrows a lot from MLOps — things like model versioning, monitoring, CI/CD, and data management — but LLMs introduce a genuinely different set of challenges that require new thinking.

The biggest difference is non-determinism. Traditional ML models are deterministic: given the same input, you get the same output, which makes debugging and testing relatively straightforward. LLMs are stochastic by default. Even with temperature set to zero, providers sometimes update underlying models, tokenization can vary, and the same prompt can produce meaningfully different outputs across calls. This makes regression testing much harder — you can't just compare outputs byte-for-byte. You need semantic equivalence checks, LLM-as-judge evaluation, or threshold-based quality metrics.

Another key difference is that the "model" in an LLM application is usually someone else's model. In traditional MLOps, you own the training pipeline and the weights. In LLMOps, your model is often a black box API from OpenAI, Anthropic, or Google. You can't retrain it. Your primary levers are the prompt, the context you provide, and how you structure the pipeline around it. This means prompt versioning becomes as critical as model versioning — and in practice, prompt changes are your most common "deployment."

LLMs also cost money per token, which traditional ML models don't. This adds a cost optimization dimension to production operations that simply doesn't exist when you're running your own model on fixed infrastructure. You have to track token usage with the same rigor you track compute utilization.

Finally, the failure modes are different. A traditional classifier returning a wrong label is easy to detect and measure. An LLM generating a subtly misleading, off-brand, or harmful answer is much harder to catch at scale. This drives the need for guardrails, content moderation, and more sophisticated monitoring of output quality.

---

## How do you serve LLMs in production?

Serving LLMs in production divides into two different scenarios: using hosted API providers like OpenAI or Anthropic, and hosting open-weight models yourself.

For hosted APIs, your infrastructure is relatively thin — you're building a gateway layer that handles authentication, routing, rate limiting, retry logic, and response caching. The LLM inference itself is outsourced. Most teams start here because it's fast to ship and you avoid enormous infrastructure complexity. The trade-offs are cost at scale, latency you can't fully control, and dependency on provider uptime.

For self-hosted models, you're deploying the model weights onto GPU infrastructure. The most important tool here is a purpose-built inference server — vLLM, TGI (Text Generation Inference by Hugging Face), or TensorRT-LLM for NVIDIA hardware. These aren't just "load the model and run forward passes" — they implement critical optimizations that make serving economically viable. Continuous batching lets the server process multiple requests simultaneously by dynamically adding new requests into ongoing batches rather than waiting for a batch to finish. PagedAttention (used by vLLM) manages the KV cache in pages like virtual memory, which dramatically increases GPU utilization when serving many concurrent requests with different context lengths. Without these, GPU utilization tanks and cost per request becomes prohibitive.

Regardless of whether you're using a hosted API or self-hosting, you need the same application-level concerns: input validation, output validation, timeouts, circuit breakers, and graceful degradation. The model itself is just one piece of the serving stack.

---

## What is model quantization?

Quantization is a technique to reduce the numerical precision of a model's weights (and sometimes activations) so that the model takes up less memory and runs faster, at the cost of some accuracy.

Neural network weights are typically stored as 32-bit floats (FP32) or 16-bit floats (FP16 or BF16). Quantization converts them to lower precision formats — 8-bit integers (INT8), 4-bit integers (INT4), or even 2-bit in aggressive schemes. An 8-bit quantized model uses half the memory of its 16-bit equivalent; a 4-bit model uses a quarter.

Why does this work at all? Because most of the weights in a large model don't need full floating point precision to be useful. The dynamic range of typical weights is much narrower than what 32 bits can represent, so you can bin them into a lower-precision format with minimal loss in the practical range that matters. The calibration step — usually running a small dataset through the model — determines the right scale factors for each layer to minimize the error introduced by this binning.

There are a few categories of quantization worth knowing. Post-training quantization (PTQ) applies quantization after training without any additional learning — it's fast but can degrade quality, especially for smaller models where each weight matters more. Quantization-aware training (QAT) trains the model while simulating the quantization error, which lets the model learn to compensate and typically produces much better results but requires access to the training pipeline. GPTQ and AWQ are PTQ methods specifically designed for large language models that produce surprisingly good results at 4-bit. GGUF is a format used by llama.cpp that packages quantized weights for efficient CPU and Apple Silicon inference.

The practical implication is significant: a 70B parameter model at FP16 requires roughly 140GB of GPU memory, which means multiple A100s. The same model at 4-bit requires about 35GB, fitting on a single high-end consumer GPU. Quantization is often what makes self-hosted inference feasible at all.

---

## How do you monitor LLM applications in production?

Monitoring an LLM application requires thinking at two levels simultaneously: the infrastructure level and the quality level. Infrastructure monitoring is familiar from traditional software — latency, error rates, throughput, cost per request, GPU utilization. Quality monitoring is where LLMOps gets unique.

At the infrastructure level, you're tracking p50/p95/p99 latency (both time-to-first-token and total generation time), token counts per request, cost (tokens × price per token), cache hit rates if you're doing any form of caching, and error rates broken down by type (rate limit errors, timeout errors, content filter rejections, malformed output errors).

At the quality level, you need to track what the model is actually producing. The hard reality is that you can't manually review every response at scale, so you need automated quality signals. These include: output format validation (did the model return valid JSON when it was supposed to?), length distribution (are responses getting significantly shorter or longer over time, which often signals prompt drift), hallucination indicators (are responses citing sources that don't exist?), and safety classifier scores if you're running outputs through a moderation layer.

For higher-stakes applications, you want a feedback loop from users. Thumbs up/down ratings, corrections, and escalations are all signals. Even implicit signals help — users who immediately rephrase their question after a response are probably signaling the response was unhelpful.

The real monitoring challenge is that quality degrades silently. Your infrastructure metrics can look perfectly healthy while your model is producing worse answers because the provider quietly updated the underlying model, or because you shipped a prompt change that works for common cases but fails on a class of edge cases you didn't test. This is why you need ongoing offline evaluation running against a test set, not just production metrics.

---

## What is LLM observability?

Observability for LLM systems is the ability to understand what your application is doing at every step, so you can diagnose failures, optimize performance, and understand why a particular output was produced. It's more than logging — it's structured instrumentation that gives you a complete trace of each request.

The core abstraction is traces and spans, borrowed from distributed systems tracing. A trace represents one end-to-end request through your system. Within that trace, each logical step is a span — a retrieval call, an LLM call, a re-ranking step, a tool execution. Each span records its inputs, outputs, duration, token counts (for LLM calls), and any metadata you attach.

For LLM spans specifically, you want to capture: the full prompt that was sent (system prompt, conversation history, injected context), the completion that came back, the model and version used, the token counts (prompt tokens, completion tokens, total), latency broken down into time-to-first-token and streaming duration, and the temperature and sampling parameters. Without the full prompt, debugging quality issues is nearly impossible because you can't reproduce what the model actually saw.

Good observability also means tracing the chain of causation. If a RAG pipeline retrieved the wrong chunk and the model hallucinated as a result, you want to be able to look at the trace and see exactly which chunks were retrieved, what their similarity scores were, and how they appeared in the prompt. You can't debug that if you're only logging the final output.

Tools like LangSmith, Langfuse, Helicone, and Arize Phoenix are purpose-built for this. They provide the trace visualization UI, search over historical traces, and aggregated analytics. The underlying protocol is often OpenTelemetry spans, which integrates with your existing observability stack.

The practical test of good observability is: if a customer reports that your AI gave them a bad answer yesterday at 3pm, can you pull up exactly what happened? What was the prompt, what was retrieved, what was returned? If you can answer that in under two minutes, your observability is solid.

---

## What are guardrails for LLMs, and how do you implement them?

Guardrails are checks and controls that ensure your LLM application behaves within defined boundaries — on both the input side (what users send in) and the output side (what the model produces). They're your defense-in-depth against unsafe, off-policy, or legally problematic behavior.

Input guardrails run before the request reaches the model. They handle things like detecting prompt injection attempts (users trying to override system instructions), identifying PII that shouldn't go into the model, checking for adversarial jailbreak patterns, and enforcing topic scope (if you're a cooking assistant, rejecting questions about investment advice). Input guardrails can be rule-based — regex patterns for known attack strings — or model-based, running a fast lightweight classifier against the input.

Output guardrails run after the model generates a response, before you return it to the user. They check for things like factual consistency (does the output contradict the source documents you retrieved?), safety policy violations (harmful content, profanity, competitor mentions for B2B products), format validity (is the JSON valid?), and PII in the output. If an output fails a guardrail check, you have options: retry with a modified prompt that instructs the model to fix the issue, return a canned fallback response, or escalate to a human.

The implementation pattern I like is a middleware pipeline. Each guardrail is a composable component that receives the request or response, runs its check, and either passes it through or returns a rejection. You can chain them, configure which ones are active per use case, and easily add new checks without modifying the core generation logic.

One important thing to understand is that guardrails have latency cost. Running a separate classifier on every input and output adds latency, sometimes 50–200ms per call. For latency-sensitive applications, you have to be selective about which guardrails run synchronously in the critical path versus asynchronously for monitoring only. High-risk checks (PII, safety) stay in the critical path; lower-stakes quality checks can move to async.

---

## How do you implement content filtering for AI outputs?

Content filtering is really a subset of the output guardrail problem, but it warrants its own discussion because it's something almost every production LLM application needs.

The first layer is usually the model provider's built-in content filtering. OpenAI, Anthropic, and others have their own safety classifiers that run on every API call and will refuse or flag clearly problematic content. This baseline filtering catches the obvious cases, but it's not sufficient for most products because: it's calibrated for general use rather than your specific policy, it gives you no transparency into why something was filtered, and it can be overly conservative for legitimate use cases in your domain.

The second layer is a dedicated moderation API or classifier. OpenAI's moderation endpoint, AWS Comprehend, and purpose-built models like Llama Guard classify text across categories — hate speech, violence, sexual content, self-harm. You run your output through one of these classifiers and check the category scores against your own thresholds. This gives you control over what "acceptable" means for your product.

The third layer is rule-based filtering for things that classifiers miss or aren't designed for — brand safety rules (don't mention competitor X), legal compliance (don't make financial promises), factual guardrails (if the output claims a number that's wildly different from what the source document says, flag it). These are often just pattern matching and heuristics, and they're highly specific to your application.

For production, you want all three layers. They catch different things, and the cost of each successive layer is only paid when the previous one passes. The rule-based layer is essentially free; the classifier layer adds latency; the model provider layer happens anyway. So you run them in the right order and short-circuit early when something is clearly a problem.

---

## How do you estimate the cost of running an AI-powered feature in production?

Cost estimation for LLM features requires building a simple model before you ship, because the numbers can surprise you badly at scale.

Start with the token cost per request. Measure the average prompt token count (system prompt + any injected context + user message) and the average completion token count for your feature. If you don't have real traffic yet, sample from your expected input distribution and run a few hundred requests to get a stable average. Multiply by the model's input and output token prices — and note that output tokens are typically more expensive than input tokens.

Then you need your expected request volume. Figure out daily active users, the average number of requests per session, and any spiky traffic patterns. This gives you daily token volume, which multiplied by token price gives you daily cost. Scale that to monthly and compare against your budget.

What usually surprises people is the impact of context length. A feature that injects 10 pages of retrieved documents into every prompt is burning maybe 5,000–8,000 tokens per request in just context, before the user even asks their question. At $15/million tokens for a frontier model, that's $0.12 per request in input tokens alone — which sounds small but becomes $12,000/day at 100,000 requests.

For a more complete picture, also account for: retry costs (if 5% of requests fail and retry, you're paying twice for those), moderation API costs if you're using a separate classifier, embedding costs for RAG retrieval, and any caching infrastructure. Build a spreadsheet with these components and dial in the assumptions — it becomes your cost model that you can update as you learn real numbers from production.

---

## How do you optimize LLM inference costs in production?

Cost optimization is really about doing less unnecessary work, and there are several distinct levers you can pull.

Caching is often the highest-leverage optimization. Exact-match caching returns a stored response when it sees a query it's seen before — great for FAQ-style applications where many users ask the same thing. Semantic caching embeds each query and checks whether there's a cached response for a semantically similar past query within some similarity threshold. Semantic caching requires more infrastructure but handles the "same question asked differently" case that exact match misses. Even a 20% cache hit rate can meaningfully reduce costs.

Model routing is the practice of using different models for different requests based on complexity. A short factual lookup doesn't need GPT-4 — it can probably be handled by GPT-4o mini or Claude Haiku at a fraction of the cost. You can route based on query length, query complexity, or even a learned classifier that predicts whether a query needs the big model or not. The hard part is not degrading quality — you need good evaluation to know which query types are safe to route to a cheaper model.

Prompt compression reduces the tokens you're sending per request. This can be as simple as trimming verbose system prompts, or as sophisticated as running your context through a compression model (like LLMLingua) that summarizes it to fewer tokens while preserving the key information. Prompt compression is especially valuable in RAG pipelines where you're injecting large chunks of retrieved text.

Batching amortizes inference overhead when you have workloads that don't need real-time responses — scheduled summaries, background enrichment jobs, async document processing. Processing these in large batches rather than one at a time significantly increases GPU utilization on self-hosted models and may unlock batch pricing discounts on hosted APIs.

Finally, prefix caching (sometimes called prompt caching) is worth understanding. If you have a long static system prompt that's the same across many requests, a smart inference server can cache the KV cache for that prefix and not recompute it on every request. Anthropic and Google both offer this, and for applications with large system prompts it can cut input token computation costs by 50–80%.

---

## How do you implement A/B testing for LLM systems?

A/B testing LLM systems is genuinely harder than A/B testing traditional software features, and the difficulty comes from two places: figuring out what to measure, and the non-determinism of the model.

On metrics: you can't just use accuracy the way you might with a classification model. LLM quality is multi-dimensional and often subjective. The metrics that actually matter for production decisions are user-facing outcomes — task completion rate (did the user get what they needed without asking again?), implicit satisfaction signals (click-through, session length, follow-up rephrasing rate which signals dissatisfaction), and explicit ratings if you collect them. You might also want LLM-as-judge scores, where a separate LLM evaluates the quality of the response on dimensions like helpfulness, factual accuracy, and conciseness. The judge needs to be more capable than or orthogonal to the model under test.

On the mechanics: shadow mode is the safest starting point. You run both the control and the experimental system on every request, but only show the control's output to the user. This lets you collect quality signals on the challenger without any risk to the user experience. Once you're confident the challenger is at least as good, you move to live traffic splitting.

For live traffic splitting, the randomization unit matters. If you randomize at the request level, the same user might see different model behaviors on different turns in the same conversation, which is confusing and creates noisy signals. Randomize at the user or session level so each user consistently experiences one variant.

One trap to avoid: running experiments for too short a time. LLM quality is highly sensitive to the distribution of inputs, and you need enough time to sample the full input distribution — including low-frequency but important query types. Two weeks is usually a minimum; four is better for features that see variable usage patterns.

---

## What is CI/CD for AI applications, and how does it differ from traditional CI/CD?

CI/CD for AI is structurally similar to traditional CI/CD — you want automated testing, quality gates, and controlled deployments — but the definitions of "test" and "quality gate" are completely different.

In traditional CI, your tests are deterministic: a function either returns the right value or it doesn't, and the pass/fail is binary. In AI CI, you're evaluating probabilistic quality. Your test suite consists of prompts paired with expected behaviors described in rubrics, and you're asking "does the system produce outputs that meet the rubric?" for each one. The evaluation is itself often done by an LLM judge, which introduces its own non-determinism. So you're running stochastic tests, which means you need enough samples to get statistically stable metrics.

Prompt regression testing is the core of AI CI. When someone changes a prompt, the CI pipeline should automatically run the new prompt against your golden test set and compare the quality metrics to the baseline. If response quality drops by more than some threshold — say, helpfulness scores drop from 4.2 to 3.8 on a 5-point scale across your test cases — the change fails and blocks the merge. This is exactly analogous to failing unit tests blocking a code merge, but the "unit test" is a quality evaluation.

Model evaluation gates matter when you're updating the underlying model. If your provider announces a new model version, you want an automated pipeline that: deploys the new model in staging, runs your full eval suite against it, compares results to the current production model, and either auto-promotes if the new model is better or flags for human review if it's worse on any critical dimension.

The deployment side of AI CD also has unique concerns. Prompts often go through a staging environment before production, and you want feature flags to control which users see a new prompt. Rollback in AI means reverting the prompt in your prompt registry, which should be instantaneous — no code deploy required.

---

## How do you version and manage prompts in production?

The key mental shift is treating prompts as code rather than configuration. If a prompt is sitting in an environment variable or hardcoded in a string literal, you're flying blind — you have no history, no rollback, no way to correlate production issues to specific prompt changes.

A prompt registry is the right abstraction. Each prompt has a name, a version (semantic or sequential), the template content, and any associated metadata like the model it was tested with, the date it was deployed, and who authored it. When your application loads a prompt, it fetches it from the registry by name, optionally pinning to a specific version for stability.

Version control for prompts can be done in Git — prompts stored as YAML or text files in a prompts/ directory, versioned alongside the code that calls them. This is simple and gives you a full history. The alternative is a dedicated prompt management platform like LangSmith, PromptLayer, or Langfuse, which adds a UI for non-engineers to iterate on prompts and tracks deployment status per environment.

The critical workflow is: prompts get a new version every time they're changed, changes trigger an eval run in CI, only passing evals get merged to main, and deployment to production is behind a feature flag so you can control the rollout. Rollback means switching the feature flag back to the previous version — no code deploy needed.

One nuance: you often have different prompt versions per environment. Your staging environment might be running the latest prompt candidate while production is on a version two commits behind. Your monitoring should capture which prompt version was active for each request so you can correlate quality changes to specific prompt deployments.

---

## What is model versioning, and how do you handle model rollbacks?

Model versioning means maintaining distinct, labeled snapshots of the model (or model configuration) being used in production so you can reason about changes and revert when something goes wrong.

For self-hosted open-weight models, this is relatively straightforward: you version the model artifacts and store them in a model registry like MLflow, W&B, or a simple object store with structured naming. Each deployment references a specific version by hash or tag, so you know exactly what weights are running. Rollback means redeploying the previous artifact.

For hosted API models, you don't control the weights, but you do control the model version string in your API calls. OpenAI and Anthropic both offer pinned versions like `gpt-4o-2024-11-20` in addition to aliases like `gpt-4o` that track the latest. The operational recommendation is to pin to a specific version in production and treat a version upgrade as a deployment event with its own eval gate. Don't use the rolling alias in production unless you're comfortable with the provider silently changing your model's behavior.

Rollback for hosted models is simple — change the model version string in your configuration and redeploy. Because you're not moving model weights, it's nearly instant. The harder problem is knowing when to roll back: you need monitoring that can detect quality degradation quickly enough to act on it. If a provider updates your model and quality drops, you might not notice until a significant volume of bad responses has already gone out.

The broader version management question is about the entire system version: the combination of model version, prompt version, retrieval configuration, and any fine-tuning that was applied. These all interact, and a rollback might need to revert multiple components together. Having a versioned configuration snapshot that captures all of these together — often called a "model card" for deployment — makes rollbacks much safer.

---

## How do you implement rate limiting and throttling for LLM APIs?

Rate limiting for LLM applications happens at two levels: rate limits imposed on you by your provider, and rate limits you impose on your users.

For provider-side rate limits, the limits are usually expressed in requests per minute (RPM) and tokens per minute (TPM). When you hit them, you get a 429 response. The basic handling is exponential backoff with jitter — wait, retry, wait longer, retry — but this isn't sufficient for production because under sustained load you can end up in a retry storm that makes things worse. A better approach is to track your current token consumption rate client-side and proactively slow down before you hit the limit, rather than waiting for a 429. Libraries like the Anthropic SDK and OpenAI SDK have some of this built in.

For serving many users against a limited quota, you need a request queue and a token budget manager. Requests go into a queue, and a worker pulls from the queue and submits to the provider as fast as your quota allows. This smooths out spikes and prevents any one burst of traffic from exhausting your budget and starving other users. You can also implement priority queuing — premium users get their requests processed first.

For user-facing rate limiting — preventing any single user from consuming disproportionate quota — you implement a leaky bucket or token bucket algorithm per user. The user has a token budget that replenishes at a fixed rate, and requests that would exceed the budget are either queued or rejected with a clear error message. The bucket size and refill rate should be set based on your business tier — free users get a smaller bucket than paying users.

One practical detail: because LLM requests are variable length, tracking "requests per minute" is less meaningful than tracking "tokens per minute." A single request can consume 100 or 10,000 tokens. Your rate limiter should track token consumption, not just request count.

---

## How do you handle model updates and migrations without downtime?

The key is treating model updates as a first-class deployment event rather than a config change you push directly to production.

Start with a staging environment that mirrors production. The new model version gets deployed to staging first, where your automated eval suite runs against it. You're looking for regressions on your golden test set, changes in latency, cost per request, and any format compliance issues (especially important if your prompts depend on the model following a specific output structure).

If staging evals look good, use a canary deployment. Route a small fraction of production traffic — maybe 1–5% — to the new model version and monitor the metrics closely. Watch for changes in user satisfaction signals, error rates, and any safety classifier flags. Give it time to soak across different traffic patterns — at least a few hours of representative traffic before expanding the rollout.

The rollout itself should be controlled by a feature flag that lets you adjust the percentage going to the new version without a code deploy. If something looks wrong at 5%, flip the flag back to 0% immediately. This is your emergency rollback lever.

For migrations where the model API contract changes significantly — different parameters, different system prompt format, different response structure — you need an adapter layer. Write the new model integration behind an interface that the rest of your application calls, so the swap happens in one place and you can switch between model versions without touching business logic.

One thing that catches teams off guard: fine-tuned models. If you've fine-tuned on top of a base model and the provider updates that base model, your fine-tune may no longer be compatible. Build the dependency between your fine-tune and the specific base model version into your model registry explicitly.

---

## What is the role of feature flags in AI deployments?

Feature flags give you the ability to decouple deployment from release — you can push code to production without activating a new behavior, and then turn it on for specific users or percentages of traffic without a new deployment. In AI applications specifically, they become essential because so much of the "code" that affects behavior is prompt configuration rather than traditional code.

The most common use case is safe rollout of prompt changes. When you update a prompt, you don't want to flip every user to the new version simultaneously. A feature flag lets you start at 1% of traffic, watch the quality metrics, and gradually expand to 100% over hours or days. If quality metrics dip, you flip the flag and everyone is instantly back on the previous prompt — no deployment, no downtime.

Feature flags also power your A/B testing infrastructure. Instead of routing by some percentage, you route by user cohort — users in the experiment group see prompt variant B, everyone else sees variant A. This is how you gather statistically valid quality comparisons before committing to a change.

For AI-specific use cases, feature flags also control which model version is active, whether an experimental feature (like a new tool the agent can use) is enabled, whether guardrails are in strict or permissive mode, and whether you're hitting a primary or fallback model provider. Because none of these require a code deploy to change, you can respond to production incidents much faster — "model quality degraded after provider update" turns into "flip the flag to the previous model version" rather than a rollback deployment.

---

## How do you implement logging and tracing for LLM applications?

Logging for LLM applications needs to be more structured and more complete than logging for typical software, because the inputs and outputs are rich text and the failure modes are subtle. You need to be able to reproduce exactly what the model saw and what it returned.

At a minimum, log every LLM call with: a unique trace ID (so you can correlate with user sessions), the full prompt (system prompt, conversation history, retrieved context, user message), the model and version, sampling parameters (temperature, max tokens), the raw completion, token counts, latency, and the timestamp. Storing the full prompt feels expensive, but it's often not — text compresses extremely well, and without it you simply cannot debug quality issues.

For structured tracing, adopt the spans-and-traces model. Each user request gets a trace ID. Every downstream call — embedding lookup, vector search, LLM call, tool execution — becomes a child span with its own timing and metadata. This gives you a flame graph of where time is spent in complex pipelines, which is invaluable for finding the actual bottleneck. "The request was slow" is not actionable; "the vector search took 800ms because the embedding step took 600ms" is.

Use a structured log format like JSON rather than plain text. This makes it trivially queryable in any log aggregation system — you can ask "show me all requests where completion tokens exceeded 1000" or "show me all requests where the guardrail triggered" without parsing free-form text.

One practical recommendation: use a correlation ID that flows through your entire system, including to external services. If a user opens a support ticket about a bad AI response, you want to be able to take their session ID and pull up the complete trace of everything that happened, across every service that was involved.

---

## How do you handle PII and sensitive data in LLM inputs and outputs?

PII in LLM systems is a multi-faceted problem — you need to handle it at ingestion, in transit, in the prompt, and in the output, and the right approach depends on your regulatory environment and data sensitivity.

At the ingestion level, if users are inputting data that might contain PII — names, emails, phone numbers, SSNs, health information — you have a decision to make: does this data actually need to go to the model? Often it doesn't. A customer service chatbot that helps users track an order doesn't need to know the user's full home address. Strip or redact PII that isn't necessary for the task before it touches the model. Tools like Microsoft Presidio, AWS Comprehend, or custom regex patterns can identify and redact common PII types programmatically.

If PII does need to go to the model — for instance, a medical assistant that needs to reason about a patient's demographics — you need to ensure the model provider's data handling meets your compliance requirements (HIPAA, GDPR, etc.), that you've signed the appropriate data processing agreements, and that you're not using the provider's training opt-out option properly. Most enterprise contracts with major providers include these protections, but you need to verify explicitly.

On the output side, models can inadvertently reproduce PII from their training data — this is a real phenomenon sometimes called memorization. Run a PII classifier on model outputs before displaying them to users. If the output contains what looks like a real person's personal information, flag it and substitute a safe response.

Logging PII is a particular trap. It's very easy to log the full prompt for debugging purposes and accidentally create a log store full of sensitive user data. Scrub PII from logs at write time, or use a PII-aware logging layer that can sanitize on the fly. Define clearly in your logging policy what categories of data are allowed in logs.

---

## What is a gateway pattern for LLM API management?

An LLM gateway is a reverse proxy that sits between your application code and the model provider APIs. Instead of your application calling OpenAI directly, it calls the gateway, which then calls OpenAI (or whatever provider it's configured to use). The gateway handles cross-cutting concerns so your application code doesn't have to.

The key things a gateway handles: authentication and API key management (no application code ever sees a provider API key directly), rate limiting and quota tracking across all consumers, retry logic and circuit breaking when providers have issues, request and response logging, cost tracking, caching, and routing — either to different providers or different models based on policy.

The routing capability is where gateways become particularly powerful in multi-model architectures. You can configure rules like "if the request is below 500 tokens, route to Claude Haiku; if it's above, route to Claude Sonnet 3.5" or "route 5% of traffic to the experimental model for A/B testing" or "if OpenAI returns a 429, automatically fail over to Anthropic." This logic lives in one place rather than scattered across every service that calls an LLM.

There are open-source gateways like LiteLLM and PortKey, and cloud-managed options like AWS Bedrock's converse API, Azure AI services, or dedicated products like Kong AI Gateway. LiteLLM in particular is popular because it provides a unified OpenAI-compatible API across every major provider, so your application code doesn't need to know which underlying provider it's talking to — you just call `/v1/chat/completions` and the gateway figures out the rest.

The trade-off is an additional network hop and an additional system to operate. But for anything beyond a simple prototype, the operational benefits — centralized auth, consistent logging, provider flexibility — are well worth it.

---

## How do you implement streaming responses for real-time AI applications?

Streaming is important for perceived performance more than actual performance. The total time to generate a long response is the same whether you stream or not, but waiting 8 seconds for text to suddenly appear feels much worse than watching text stream in progressively over 8 seconds. Streaming also lets users start reading and understanding the response before generation is complete, which genuinely improves the experience.

The implementation uses server-sent events (SSE) or WebSockets on the transport layer. The model provider sends back response tokens as they're generated rather than buffering the entire completion. Your server receives the streaming response from the provider, processes each chunk (which might include partial tokens), and forwards the chunks to the client. The key detail is that your server needs to hold the connection open and not buffer the response — you need a framework that supports streaming responses natively. In Python, FastAPI and Starlette handle this well with `StreamingResponse`.

For agents and pipelines, streaming gets more complex. If you have a pipeline where step 1 retrieves context, step 2 generates a response, and step 3 validates the output, you can only really stream the generation step. You can improve perceived performance by streaming "thinking" updates — "Searching knowledge base..." "Found 3 relevant documents..." "Generating response..." — before you start streaming the actual completion.

One edge case to handle carefully: what if your output validation guardrail fails after you've already streamed 200 tokens to the user? You can't take those tokens back. The options are to run lightweight synchronous validation on each chunk and cut the stream if it detects a problem, or to buffer a small window of output and delay streaming by a few tokens so you have a chance to catch obvious issues before they reach the user.

---

## What are the key SLAs and metrics for production AI systems (latency, throughput, availability)?

Defining SLAs for LLM applications requires more nuance than traditional services because a single "latency" number is misleading — time-to-first-token (TTFT) and total generation time are different things that affect user experience differently.

TTFT is how long the user waits before seeing any output. For streaming applications, this is the latency that matters most — it's what determines whether the interface feels responsive. A TTFT of under 1 second feels snappy; above 3 seconds starts to feel slow. Total generation time matters for non-streaming use cases and for understanding compute cost, but users tolerate it much better when text is already flowing. Define separate SLAs for TTFT and total generation time.

Throughput is measured in tokens per second (for generation) and requests per second (for the endpoint). You need to know what throughput your system can sustain before quality or latency degrades, and you need to have headroom above your expected peak. For self-hosted models, throughput directly drives your GPU provisioning decisions.

Availability for LLM systems needs to account for a uniquely AI failure mode: the model may be up and returning 200s, but producing poor quality output. Traditional availability (was the service reachable?) is a necessary but insufficient metric. You also need quality availability — is the service producing outputs that meet quality standards? Tracking the rate of guardrail rejections, format validation failures, and user negative feedback signals as a proxy for quality availability is important.

For an enterprise SLA, I'd typically target: TTFT p95 under 2 seconds, total generation time p95 under 30 seconds (heavily dependent on expected response length), availability 99.5%–99.9% depending on criticality, and error rate under 1%. The error rate should distinguish transient errors (provider timeouts, retried successfully) from hard errors (guardrail blocks, invalid inputs) so you're measuring the right things.

---

## Cloud vs on-device model deployment for AI applications.

Cloud deployment means your model runs on a server — either a managed API like OpenAI or a self-hosted model on cloud GPUs — and your application makes network calls to it. On-device means the model runs locally on the user's device: phone, laptop, or edge hardware. Each has a fundamentally different set of trade-offs.

Cloud is the right choice when you need frontier-level model quality, when your use case involves large context or complex multi-step reasoning, when you need real-time updates to the model or prompt without pushing app updates, and when your data compliance situation is manageable. The downsides are latency (you're always paying a network round trip plus inference time on a remote machine), cost at scale, and dependency on connectivity.

On-device is compelling when latency is critical (sub-100ms response times, possible only without a network call), when the use case requires offline capability, or when there are strong data privacy requirements where the user's data shouldn't leave their device. Autocomplete, grammar checking, voice recognition, and local document summarization are good fits. The constraint is model capability — even highly optimized models that fit in 4GB or 8GB of RAM are much smaller than frontier models, and the quality gap is significant for complex tasks.

The hybrid approach is often the right answer: use a small on-device model for latency-critical or privacy-sensitive operations, and fall back to a cloud model for complex queries. Smart keyboards and voice assistants often work this way — most inputs are handled locally, and only the harder ones go to the cloud. The engineering complexity is higher because you're managing two inference paths, but the user experience can be best-in-class.

Framework-wise, on-device deployment typically means GGUF models via llama.cpp, Core ML for Apple devices, ONNX Runtime, or TensorFlow Lite. These runtimes handle the platform-specific optimizations to get reasonable inference speed on CPU or mobile GPU.

---

## How do you implement fallback strategies when the primary model is unavailable or rate-limited?

Fallback strategies are about resilience: ensuring your application degrades gracefully rather than failing completely when your primary provider has issues.

The first fallback tier is usually a retry with backoff. Many transient errors — network timeouts, brief 503s — resolve themselves within a few seconds. A retry strategy with exponential backoff and jitter (the jitter prevents all retrying clients from retrying simultaneously) handles these. Set a maximum retry count and a total timeout budget — don't retry forever, because an indefinitely retrying request is a bad user experience.

The second tier is a provider swap. If the primary provider is returning 429s or 5xx errors consistently, route to an alternative provider. This requires that you've built your LLM calls through an abstraction that can route to different providers without changing the calling code — the gateway pattern discussed earlier makes this easy. The prompt may need minor adaptation if the providers have different formatting preferences, and you should pre-validate that the fallback provider works for your use cases before you need it.

The third tier is a smaller, faster, cheaper model on the same or alternative provider. If your primary setup is Claude Sonnet and it's unavailable, falling back to Claude Haiku preserves some capability while degrading gracefully on complex tasks. Users get something useful rather than an error.

The fourth tier — and this one is application-specific — is a non-AI fallback. For search applications, you can fall back to keyword search if semantic search via an LLM is unavailable. For summarization, you can return the original document. For code generation, you can return templates. These degraded experiences are much better than error pages.

Implement these tiers as a chain. Your request handling logic tries each tier in sequence, moving to the next if the current one fails or exceeds a timeout. Circuit breakers are useful here — if a provider has been failing 50% of requests for the last 30 seconds, stop trying it and skip straight to the fallback rather than waiting to time out on every single request.

---

## How do you implement structured output from LLMs reliably in production?

Getting LLMs to produce valid, schema-conformant structured output is one of those things that seems easy but fails on you in production in ways that are hard to anticipate.

The most reliable approach is constrained decoding, where the inference engine constrains the token sampling so the model can only produce tokens that result in valid JSON (or whatever your target format is) for the schema you specify. Providers like OpenAI (JSON mode, structured outputs) and Anthropic implement this server-side. When you use OpenAI's `response_format: {"type": "json_schema", "json_schema": ...}`, the API guarantees the output matches your schema — it's not just prompting, it's constrained at the sampling level. This is the gold standard for reliability.

For providers or models that don't offer constrained decoding, the next best option is prompting combined with validation and retry. Your prompt should include clear schema documentation, a concrete example of valid output, and explicit instruction to return only the JSON without any surrounding prose. Most capable models will comply most of the time. On the validation side, parse the output with your schema validator (Pydantic, Zod, etc.), and if it fails, send a retry prompt that includes the invalid output and the specific validation error, asking the model to fix it. One retry resolves the vast majority of failures; two retries get you very close to 100%.

The library Instructor wraps the OpenAI client (and has adapters for other providers) and automates this retry pattern with Pydantic models — you define your schema as a Pydantic class, call the API through Instructor, and it handles prompting, parsing, and retrying transparently. For teams that don't want to implement this themselves, Instructor is a solid production choice.

One pitfall: models sometimes wrap JSON in markdown code fences (```json ... ```). Your parser needs to strip these before attempting to parse, or your parsing will always fail for models that do this consistently.

---

## How do you handle long contexts efficiently in production (context compression, prefix caching)?

Long contexts are expensive — cost and latency both scale linearly with context length — and they become necessary for many real-world applications that deal with long documents, extended conversations, or large amounts of retrieved information.

Context compression is the practice of reducing the number of tokens in your context while preserving the information needed to answer the query. The simplest form is selective retention: rather than putting the entire conversation history into the context, summarize older turns and keep only the last few full turns verbatim. This keeps recent context intact (where specific details matter) while preserving the gist of earlier discussion (where you only need the high-level arc). A common pattern is to summarize every 10 turns into a rolling summary that stays in the context, while dropping the detailed turn history.

For RAG pipelines, compressing the retrieved chunks before injection is another high-value technique. Tools like LLMLingua perform "prompt compression" — they run the context through a small model that identifies tokens that can be removed without losing meaning, producing a compressed version at 2–5x compression ratios. The compressed text isn't human-readable, but the LLM can still extract the information from it.

Prefix caching is a different kind of optimization — rather than reducing tokens, it avoids recomputing the key-value attention cache for tokens that are the same across requests. If your system prompt is 2,000 tokens and identical for every user, normally the model recomputes attention for those tokens on every single request. With prefix caching, the inference server computes the KV cache for the prefix once, caches it, and reuses it for subsequent requests that share the same prefix. This saves both compute time and cost proportional to the prefix length. Anthropic's prompt caching, OpenAI's prompt caching for GPT-4o, and vLLM's prefix caching on self-hosted setups all implement this. The operational implication is that you should structure your prompts so the static parts come first (system prompt, instructions, examples) and the dynamic parts come last (user message, retrieved context), so the cache is as effective as possible.

---

## What is semantic routing, and how do you implement it in a multi-model system?

Semantic routing is using embedding-based similarity (rather than keyword matching or explicit if-else rules) to classify incoming requests and direct them to the right handler — whether that's a different model, a different pipeline, or a different system prompt.

The intuition is straightforward: you have a set of "routes," each defined by a collection of example queries that represent that route's intent. When a new request comes in, you embed it and the example queries, compute similarity between the request and each route's examples, and send the request to the route with the highest similarity score. It's essentially a lightweight nearest-neighbor classifier over semantically meaningful examples.

In a multi-model system, this lets you implement intelligent model routing based on query complexity or domain. You might define a "simple factual" route (examples: "What is the capital of France?", "How do I restart the service?") that maps to a fast, cheap model, and a "complex analysis" route (examples: "Analyze the trade-offs between these three architectural approaches", "Debug why this distributed transaction is inconsistent") that maps to a more capable model. The routing happens in milliseconds and can save significant cost without the user noticing any difference in quality, because simple queries genuinely don't need a frontier model.

Semantic routing is also useful for directing to specialized pipelines. A customer service application might route billing questions to a pipeline with access to billing tools, technical questions to a pipeline with access to documentation, and escalations to a human-handoff flow — all based on semantic similarity to example queries that characterize each route.

Implementation is lightweight: compute embeddings once for your example queries at startup, store them in memory, and for each incoming request embed the query and compute cosine similarity against each route's examples. Take the maximum similarity score across examples per route, pick the highest-scoring route. The SemanticRouter library in Python implements this out of the box.

The key operational concern is coverage: what happens when an incoming query doesn't match any route well? You need a default route (the most capable general handler) and a threshold below which you don't trust the routing and fall back to the default. Monitor routing decisions in production to catch cases where queries are being misrouted.

---

## How do you manage secrets and API keys securely in LLM applications?

The fundamental rule is simple: API keys should never be in code, never be in environment variable files that get checked into source control, and never be logged. LLM API keys in particular are high-value targets because compromised keys lead directly to runnable cost on your account.

In production, secrets should come from a secrets management system — AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, or HashiCorp Vault. Your application retrieves the secret at startup (or per-request if you need rotation support) from the secrets manager, not from environment variables that were baked in at deploy time. The secrets manager provides audit logging, rotation, access control, and versioning.

For local development, use a `.env` file that is in your `.gitignore` and never committed. Every developer creates their own local `.env` with their own API keys. The `.env.example` file shows what variables are needed with placeholder values.

In CI/CD pipelines, secrets are injected at runtime by the pipeline system — GitHub Actions secrets, GitLab CI variables, or equivalent. They're available to the running workflow but never written to disk or visible in logs.

For LLM applications specifically, the gateway pattern helps with key security: instead of every microservice having its own API key, a single gateway service holds the key and all other services call the gateway. This minimizes the surface area — only one service needs access to the sensitive credential, access can be controlled at the network level, and you can rotate the key in one place.

Rotate keys regularly and immediately on suspected compromise. Most providers let you generate a new key and then revoke the old one, so rotation can be done without downtime by overlapping the transition period.

---

## Scenario Questions

### Your LLM API has latency spikes during peak hours. How do you stabilize it?

The first step is figuring out where the latency spike is actually occurring, because the fix is completely different depending on the answer.

Pull up your distributed traces and look at the breakdown: is the spike in time-to-first-token (which points to the model provider being slow) or in your application processing layers (retrieval, prompt assembly, post-processing)? If it's TTFT, the issue is almost certainly at the provider — either you're hitting rate limits and requests are being queued, or the provider is genuinely under load at peak hours.

If the latency is coming from provider-side queueing due to rate limits, the fixes are: reduce request frequency by implementing a request queue that smooths bursty traffic, cache responses for common queries so you're making fewer actual API calls, or upgrade to a higher rate limit tier. You can also implement priority queuing — during peak load, lower-priority background requests yield capacity to user-facing requests.

If the provider is genuinely slow regardless of your rate, consider request hedging: send the same request to two providers simultaneously and use whichever responds first, canceling the slower one. This cuts tail latency at the cost of double the API spend, which may or may not be acceptable depending on the criticality of the feature.

If the latency spike is in your own infrastructure — say, retrieval is slow because your vector database is under load — that's a scaling problem in your own stack. Add replicas to your vector database, add caching upstream of retrieval, or profile whether you're doing expensive operations synchronously that could be done in parallel.

For peak traffic more broadly, implement adaptive timeout management: during high-load periods, reduce max token limits and simplify prompts to get faster completions, and communicate honestly to users ("Response times may be longer than usual") rather than silently failing.

---

### Your LLM costs are too high in production. How do you reduce costs without degrading quality?

Start by understanding where your costs are actually coming from before optimizing, because different cost drivers have different solutions.

Pull your token usage logs and break them down: what's your average prompt token count vs completion token count? Which endpoints or features are driving the most volume? Often you'll find one or two features consuming a disproportionate share — focus there first.

If prompt tokens are high, look at what's going into your prompts. Long system prompts, large retrieved contexts, and verbose conversation histories are the common culprits. Audit your system prompt for redundancy — many system prompts grow over time with instructions that no longer apply. For RAG pipelines, reduce the number and size of retrieved chunks, or apply prompt compression (LLMLingua) to compress retrieved context before injection. Enable prefix caching for your static system prompt — it won't reduce token count but it reduces the cost of recomputing attention for those tokens.

If completion tokens are high, check whether the model is producing longer responses than you actually need. Add explicit length guidance to your prompt ("Be concise, aim for 2–3 sentences") and set a reasonable max_tokens limit.

If volume is the driver, implement semantic caching. Embed every incoming query and check whether a semantically similar query has been answered in the last hour or day. Cache hits are essentially free. Even a 15% cache hit rate on a high-volume endpoint makes a material difference.

Model routing is often the highest-leverage long-term optimization: classify queries by complexity and route simple ones to cheaper models. The key discipline is having an eval to prove the cheaper model maintains acceptable quality for the routed query types — don't assume, measure.

---

### Your application is hitting LLM provider rate limits during peak hours. How do you handle it?

Rate limits are a capacity problem, and you handle capacity problems with queuing, shedding, and scaling.

The immediate response is to implement a request queue with a token budget manager. Instead of your application sending requests directly to the provider as fast as they come in, requests go into a queue and a worker drains the queue at the rate your quota allows. This prevents your application from spraying 429s and instead imposes a clean delay on excess requests. Users experience added latency rather than errors, which is a much better failure mode.

On top of the queue, add user-level rate limiting so no single user can consume the entire quota. Even during normal times this is good practice; during rate limit crunches it prevents one misbehaving client from starving everyone else.

In parallel, look at your caching strategy. Every cache hit is a request that never touches the provider quota. If your usage pattern has any repetition — common questions, frequent queries — semantic caching can meaningfully reduce your effective request volume.

For structural solutions: request a quota increase from your provider (this takes time but is often approved for legitimate production workloads), add a secondary provider as overflow (traffic that would get rate-limited on the primary gets routed to the fallback), and audit whether background or batch workloads are competing with user-facing workloads for the same quota. Move batch jobs to off-peak hours or a separate quota pool.

Finally, build graceful degradation into the product: if the queue depth exceeds a threshold, surface a friendly "AI features are temporarily busy" message with an expected wait time, rather than timing out silently.

---

### Your application depends on one LLM provider. How do you switch providers without downtime?

The prerequisite to switching providers without downtime is having abstracted the LLM call behind an interface from the start. If every service is calling `openai.chat.completions.create()` directly, you have a lot of places to change. If they're all calling your internal `llm.generate()` that calls a gateway, you have one.

Assuming you need to do this now without prior abstraction, the migration path is: first, introduce an abstraction layer (LiteLLM or a simple adapter pattern) that the current provider sits behind. Deploy this with no behavior change. Now you have a seam to swap the provider.

Next, validate the new provider against your eval suite in staging. LLMs from different providers behave differently even with the same prompts — system prompt formatting conventions differ, instruction following varies, output style differs, and tool/function calling syntax may be entirely different. Run your golden test set against the new provider and identify any prompts that need adjustment.

Adjust prompts for the new provider in a staging environment and re-eval until quality is comparable. This may require meaningful prompt engineering if the providers are quite different.

Deploy the migrated version with a feature flag set to 0% new provider, 100% old provider. Gradually shift traffic: 1%, then 5%, then 25%, then 100%, monitoring quality metrics and error rates at each stage. The feature flag gives you instant rollback at any stage.

One operational note: update your monitoring and alerting dashboards. The new provider will have different error codes, different rate limit headers, and different latency characteristics. Make sure your ops tooling handles the new provider correctly before you've completed the migration.

---

### Your AI system handles 100 requests/sec but crashes at 5000. How do you scale for concurrent requests?

Crashing at 5000 RPS when 100 works fine is a classic scaling bottleneck, and the question is where — it could be your application servers, your model serving infrastructure, your vector database, or an external API rate limit.

First, reproduce the crash in a load test environment and capture where the failure occurs. Is it OOM on your app servers? CPU exhaustion? Database connection pool exhaustion? Provider rate limits? The fix is different for each.

If it's your application servers, the path to scaling is horizontal: add more instances behind a load balancer. Make sure your application is stateless — any session state stored in memory will cause problems when requests spread across multiple servers. Kubernetes with horizontal pod autoscaling (HPA) can handle this automatically based on CPU or request rate metrics.

If it's your model serving infrastructure (for self-hosted models), you need more GPU replicas. vLLM supports multiple GPU shards for larger models and can be deployed with multiple replicas for throughput scaling. Add a load balancer in front of your vLLM instances.

If it's an external provider API (OpenAI, Anthropic), you're hitting rate limits. Request a higher quota, add fallback providers, and implement the request queue pattern to smooth traffic.

For long-tail throughput at the application level, profile your request handling for blocking operations: synchronous database calls that should be async, sequential embedding lookups that should be parallel, synchronous file I/O. Python's asyncio is useful here — switching from synchronous to asynchronous I/O can multiply throughput significantly without adding hardware.

Connection pool exhaustion is a common hidden bottleneck. Check your database and HTTP client connection pool sizes — if they're too small for 5000 concurrent requests, you'll see queue exhaustion and timeouts rather than clean errors.

---

### A traffic spike brings down your AI system. How do you handle peak traffic?

A traffic spike that brings down the system points to one of a few underlying issues: inadequate autoscaling, synchronous bottlenecks, or missing load shedding.

In the immediate term, you need load shedding: the ability to gracefully reject excess requests rather than let them accumulate and crash the system. Implement a request queue with a maximum depth. When the queue is full, new requests get a 503 with a retry-after header. This stops the cascade — a crashed system serves nobody, but a system that rejects 30% of requests at least serves 70% of users.

For autoscaling, the issue is usually that autoscaling is configured but not fast enough. Spinning up a new pod takes 30–60 seconds; if your spike goes from zero to max in 10 seconds, autoscaling can't help you. The mitigation is keeping a warm pool of pre-scaled replicas running below their capacity limit, ready to absorb sudden spikes without needing to provision new instances. This costs more during idle periods but provides the buffer you need at peak.

For AI systems specifically, the model inference step often becomes the bottleneck because it's both CPU/GPU intensive and has limited concurrency. Implement request batching where multiple incoming requests are processed together — this significantly improves GPU utilization and throughput. vLLM's continuous batching does this automatically.

Architecturally, decouple the write path from the processing path using a queue (SQS, Kafka, Pub/Sub). User requests enqueue their work and get an acknowledgment immediately. Processing happens asynchronously by workers. Users poll for completion or receive a callback. This decoupling means the frontend can handle arbitrary spike volume; the workers process at whatever rate they can sustain. This doesn't work for all use cases (it requires asynchronous UX), but for document processing, background summarization, or batch AI tasks it's the right architecture.

---

### One LLM provider outage took down your entire system. How do you eliminate single points of failure?

A provider outage taking down your entire system means you had a single point of failure, and the fix is redundancy at the provider level — which requires some upfront engineering to make seamless.

The core change is abstracting all LLM calls behind a provider-agnostic interface, whether that's LiteLLM, a custom gateway, or a library like aisuite. The interface accepts your messages and returns completions; the underlying provider is a configuration detail. Once this is in place, switching providers becomes a configuration change rather than a code change.

With the abstraction in place, configure primary and fallback providers. When the primary returns a 5xx or connection error for more than a brief retry window, the circuit breaker trips and requests automatically route to the fallback. The circuit breaker state resets after a defined interval, at which point traffic gradually shifts back to the primary.

The harder part is ensuring your prompts work well on both providers. This requires actually testing your application against both providers and validating that quality is acceptable on the fallback. Don't wait for an outage to discover that your prompts depend on GPT-4-specific formatting conventions that Claude handles differently.

Maintain eval results for both providers so you know the quality delta. Ideally, the fallback provider is nearly equivalent in quality — if it's significantly worse, a provider outage becomes a quality incident even if it's not a downtime incident.

Beyond provider redundancy, also consider degraded-mode operation that doesn't use the LLM at all. For features where a non-AI fallback exists (keyword search instead of semantic search, template-based responses instead of generated ones), implement that path and switch to it automatically when both providers are down. The goal is a tiered availability model: full LLM with primary provider → full LLM with fallback provider → degraded non-LLM mode → informative error.

---

### Your multi-LLM pipeline fails when one model in the chain breaks. How do you handle orchestration failure?

Multi-step LLM pipelines fail in two fundamentally different ways: hard failures (the API returns an error) and soft failures (the API returns a response but the output doesn't meet the next step's requirements). Both need handling.

For hard failures, wrap each step in the pipeline with a try-except that has explicit fallback behavior. For each step, define: can this step be retried? Can it be skipped with a reasonable default? Does the pipeline need to abort? Not every step has the same answer. A re-ranking step might be safely skippable (pass through the unranked results). An extraction step that produces data required by downstream steps probably can't be skipped.

For soft failures — where an LLM returns something that doesn't match the expected schema or contains an obviously wrong value — you need output validation at each pipeline step. If step 2 produces invalid JSON when step 3 expects JSON, step 3 should detect this, attempt to repair the output (by reprompting step 2 with the invalid output and an error message), and abort if repair fails.

Circuit breakers apply here too. If a particular model in your pipeline has been returning errors for 60 seconds, don't keep trying it — mark it as unavailable and route to an alternative or fail fast with a clear error.

For longer pipelines where partial results are valuable, implement checkpointing. Save the output of each step to durable storage. If the pipeline fails at step 4, you can resume from the saved step 3 output rather than restarting from scratch. This matters most for expensive, slow pipelines — rerunning all expensive LLM calls from the beginning is wasteful.

The most important thing operationally: make pipeline failures visible. Each step should log structured output including its status, the input it received, and the output it produced. When a pipeline fails, you should be able to look at the trace and immediately identify which step failed and why.

---

### Your AI pipeline has zero visibility into which step is failing. How do you add observability?

Zero visibility is a common state for teams that moved fast and are now paying the price. The good news is that you can retrofit observability incrementally without a full rewrite.

Start by instrumenting each step with structured logging. Every step should log at entry and exit: a unique trace ID that flows through the entire pipeline, the step name, timestamp, whether it succeeded or failed, latency, and key metadata (token counts for LLM calls, result counts for retrieval calls, schema validation result for output validation). Structured JSON logs let you query and aggregate across all these dimensions later.

The trace ID is the most important piece. It should be generated at the start of each request and passed through every function and service call in the pipeline. When something goes wrong, you filter logs by trace ID and immediately see every step that executed for that request.

Once you have structured logging, add a distributed tracing layer. Wrap each pipeline step as an OpenTelemetry span. The spans automatically capture timing, parent-child relationships between steps, and any attributes you attach. Connect this to Jaeger, Tempo, or a hosted provider like Honeycomb or Datadog APM. Now you have a visual flame graph for each request that shows exactly where time was spent and exactly which step failed.

For LLM calls specifically, log the full prompt and completion for a sample of requests (sampling rate depends on your data privacy policy — maybe 100% in development, 10% in production, with PII scrubbing). Full prompt logging is the single most valuable debugging tool for LLM pipelines.

Once you have logging and tracing working, add metrics: step error rate, step latency p95, pipeline completion rate, queue depth if you have one. Set up alerts on error rate changes and latency spikes. At this point you've gone from zero visibility to a system you can operate with confidence.

---

### You quantized your LLM, but accuracy dropped significantly. How do you minimize quantization loss?

Significant accuracy drops from quantization usually mean you've used too aggressive a quantization scheme for that particular model, or you've applied quantization uniformly when some layers are more sensitive than others.

The first thing to try is a less aggressive quantization. If you went to 4-bit, try 8-bit — INT8 quantization typically has almost no quality degradation for most tasks, while INT4 can vary significantly. The quality-size trade-off for GPTQ 4-bit is generally good for large models (70B+), but smaller models (7B, 13B) are much more sensitive to 4-bit quantization because each weight carries more information — the accuracy drop is larger and the model has less redundancy to compensate.

If you need to stay at 4-bit, use a better quantization algorithm. GPTQ calibrates the quantization using a representative dataset to minimize the error introduced by binning weights. AWQ (Activation-aware Weight Quantization) identifies which weights are most important by looking at activation magnitudes and protects those weights with higher precision. Both significantly outperform naive round-to-nearest quantization.

Mixed-precision quantization is another lever: quantize most layers to 4-bit but keep the most sensitive layers (typically the first and last layers, and attention layers) at 8-bit or 16-bit. This preserves most of the memory savings while protecting the layers where quantization error has the most impact on output quality.

Quantization-aware training (QAT) is the most powerful but most expensive fix: re-train the model (or fine-tune it) while simulating quantization during the forward pass. The model learns to be robust to the quantization error. This requires access to a training pipeline and representative training data, but for models you're deploying at scale it's worth the investment if the quality requirement is strict.

Finally, recalibrate your expectations per task. Quantization doesn't affect all tasks equally — factual recall and reasoning tend to degrade more than simple classification or pattern matching. Run a thorough eval across your actual task distribution rather than a single benchmark to understand where the real pain is.

---

### One failing AI component can take down your entire platform. How do you design graceful degradation?

Graceful degradation means your system continues to provide value — maybe reduced value — when components fail, rather than failing completely. For AI systems, this requires thinking clearly about what value each AI component adds and what the non-AI fallback looks like.

The foundation is bulkheads and isolation. Each AI component should have its own thread pool, connection pool, and timeout budget so that a hanging or slow AI call doesn't exhaust shared resources and starve the rest of the system. Bulkheads ensure that a failure in the recommendation AI doesn't affect the checkout AI, which doesn't affect the search functionality.

Circuit breakers sit in front of each AI component. When a component starts failing — error rate above 50% in the last 30 seconds, for example — the circuit breaker opens and immediately starts returning the fallback response rather than attempting a call to the failing component. This is critical: without a circuit breaker, a slow AI service causes request pile-up, which causes threads to exhaust, which causes the entire application to go down. The circuit breaker fail-fast behavior is what contains the failure.

Each AI-powered feature should have a clearly defined degraded mode. Search with semantic re-ranking degrades to search without re-ranking. Personalized recommendations degrade to popular items. AI-generated summaries degrade to first-N-sentences extraction. AI-based fraud scoring degrades to rule-based scoring. The degraded modes need to be implemented, tested, and exercised regularly — if you only implement them on paper and never test them, they won't work when you need them.

Feature flags connect this all together. When a component is degraded, the flag for its AI capability flips to false automatically (or via operator action), and the system serves the non-AI fallback. Users may see a subtle change in experience, but they can still accomplish their goal. Monitoring tells you when the component is healthy again so you can re-enable it — gradually, with the same ramp-up discipline you'd use for any rollout.
