# AI Infrastructure and Scalability

Questions and answers covering GPU selection, distributed training, inference optimization, and scaling strategies.

---

## LLM optimization techniques

There are a handful of core levers you can pull to make LLM inference faster and cheaper, and they operate at different layers of the stack.

At the hardware utilization layer, continuous batching is probably the highest-leverage single change for throughput. Traditional inference systems process one request at a time or wait for a fixed batch to fill up, which wastes GPU cycles whenever sequences finish at different times. Continuous batching instead streams new requests into the batch the moment a slot opens up, keeping the GPU close to fully utilized.

At the numerical precision layer, quantization lets you reduce the memory footprint of model weights. Running a model in FP16 instead of FP32 cuts memory in half with minimal quality loss; INT8 and INT4 go further and can get you 4-8x compression at the cost of some accuracy, which is usually acceptable for inference.

KV cache optimization is another critical area. LLMs cache the key-value pairs from attention during autoregressive generation to avoid recomputing them on every step. That cache grows linearly with sequence length and batch size, and poor management of it is often the bottleneck. Paged Attention, which vLLM implements, solves the memory fragmentation problem here.

Speculative decoding is a clever latency optimization where a small cheap "draft" model generates several candidate tokens at once, and the large model verifies them in a single forward pass. When the draft is right — which it often is for common continuations — you get multiple tokens per forward pass of the big model, which directly reduces latency.

Kernel optimization and operator fusion are lower-level but important. FlashAttention rewrites the attention computation so that the intermediate matrices never have to be materialized in slow GPU global memory — the entire attention calculation happens in fast on-chip SRAM. This reduces memory bandwidth pressure significantly, especially for long sequences. Tools like NVIDIA TensorRT or torch.compile can fuse sequences of operations into single GPU kernels, eliminating launch overhead.

---

## How do you select GPUs for LLM inference?

The most important metric for LLM inference is memory bandwidth, not raw compute. This surprises people who are used to thinking about GPUs in terms of FLOPS, but it makes sense once you understand what's happening during generation: each forward pass through the model reads every weight from memory exactly once to produce a single token. The speed at which you can move those bytes from HBM (high bandwidth memory) to the compute cores is what determines your throughput, not the theoretical FP16 TFLOPS rating.

This is why the H100 is such a dramatic step up from the A100 for inference — it has about 3.35 TB/s of memory bandwidth compared to the A100's 2 TB/s, and it also has more HBM capacity. For large models that don't fit on a single card, NVLink bandwidth between cards matters enormously because you're constantly shuffling activations and KV cache between GPUs. The H100's NVLink 4.0 at 900 GB/s bidirectional is roughly double the A100's NVLink 3.0, which means tensor parallel inference across multiple H100s stays much more efficient.

The A100 80GB is still a strong choice and significantly cheaper. For many production deployments running models in the 7B-70B range, a multi-GPU A100 setup with well-tuned tensor parallelism performs excellently and costs a fraction of H100 infrastructure.

Consumer GPUs like the RTX 4090 have high FLOPS but relatively narrow memory buses (around 1 TB/s) and no NVLink, so they hit a wall quickly as models scale. They're great for running quantized models locally or for prototyping, but they're not production inference hardware for large models.

The general decision framework: figure out your model's total parameter count and therefore memory requirement in whatever precision you're serving, divide by what fits on a single GPU's VRAM to know how many cards you need, then pick the GPU generation that gives you the best memory bandwidth per dollar within your budget.

---

## What is model parallelism vs data parallelism in distributed training?

These are fundamentally different answers to different scaling problems.

Data parallelism is the simpler and more common approach. You replicate the entire model across N GPUs, split your training batch into N shards, and each GPU runs a forward and backward pass on its shard independently. Then you synchronize the gradients across all GPUs — typically via all-reduce — and each GPU updates its model copy identically. This scales training throughput linearly with the number of GPUs, but it requires that the entire model fits on a single GPU. If your model is 70B parameters and needs 140GB in FP16, a single 80GB A100 can't hold it, so pure data parallelism doesn't work.

Model parallelism is the answer when the model itself is too large for one device. The idea is to split the model across multiple GPUs rather than replicate it. There are two main flavors.

Tensor parallelism splits individual layers horizontally across devices. In a transformer, the self-attention layer can be split by attention heads — different heads live on different GPUs and run in parallel. The feed-forward layers can be split by splitting the weight matrices column-wise on the first linear and row-wise on the second, so each GPU holds a partition of the weights and does a fraction of the multiply-accumulate work. After each operation, you do an all-reduce to combine the partial results. This keeps all GPUs busy simultaneously but introduces communication overhead on every layer.

Pipeline parallelism splits the model vertically by layers — GPU 0 runs layers 0-8, GPU 1 runs layers 9-16, and so on. During a forward pass, each GPU processes its layers and passes the activations to the next stage. The problem with naive pipeline parallelism is that only one GPU is active at a time, so you have terrible utilization. The solution is micro-batching: you split the batch into small micro-batches and pipeline them through the stages, so that while GPU 1 is running its layers on micro-batch 2, GPU 0 is already starting on micro-batch 3. There's still a "pipeline bubble" at the start and end of each batch where some GPUs are idle, but it's much smaller.

In large-scale training, these are typically combined — 3D parallelism uses data, tensor, and pipeline parallelism simultaneously.

---

## What is tensor parallelism, and how does it help serve large models?

Tensor parallelism is a way to distribute a single layer's computation across multiple GPUs simultaneously, rather than having each GPU handle complete layers end-to-end. The name comes from the fact that you're splitting the weight tensors themselves.

The key insight is that the heavy linear layers in a transformer — both the attention projections and the feed-forward layers — can be mathematically decomposed in ways that allow independent computation on each GPU, with only a single synchronization step needed.

For the self-attention mechanism, the decomposition maps naturally onto attention heads. If you have 32 attention heads and 4 GPUs, each GPU can host and compute 8 heads independently. Q, K, and V projection weights are split column-wise across GPUs, so each GPU computes its portion of the attention scores without needing to see what the other GPUs are doing. Then the output projection recombines the results with an all-reduce.

For the feed-forward network, which in a standard transformer has an expansion layer followed by a contraction layer, you split the first weight matrix by columns and the second by rows. Each GPU computes its columns of the intermediate activation, then applies its rows of the output matrix. An all-reduce at the end sums the partial outputs to get the final result. The reason this works is that matrix multiplication is associative in the right way — you can decompose the full multiply-accumulate into independent partial sums.

This is helpful for serving large models because it means you can spread a model that wouldn't fit on one GPU across several, and all of them are doing useful work in parallel. Tensor parallelism within a node benefits from NVLink's high bandwidth, which is why you typically limit it to 4 or 8 GPUs within a server. The communication overhead of all-reduce on every layer is non-trivial, so going across slow inter-node interconnects usually isn't worth it.

---

## What is pipeline parallelism?

Pipeline parallelism is a way to split a model across devices by assigning different layers to different GPUs in sequence, so that each GPU is responsible for a contiguous "stage" of the model's computation.

The simplest mental model: imagine a transformer with 32 layers and 4 GPUs. GPU 0 holds layers 0-7, GPU 1 holds layers 8-15, GPU 2 holds layers 16-23, GPU 3 holds layers 24-31. A forward pass sends the input to GPU 0, which runs it through the first 8 layers, passes the activations to GPU 1, and so on until GPU 3 produces the output. The backward pass mirrors this in reverse.

The obvious problem is efficiency. In the naive version, only one GPU is working at any given time — the others are idle waiting. For a 4-stage pipeline, you're using 25% of your hardware. This is called the pipeline bubble.

The standard fix is micro-batching. Instead of processing one batch as a unit, you slice it into smaller micro-batches and overlap their execution. While GPU 1 is running micro-batch 1 through its stage, GPU 0 has already moved on to micro-batch 2. The pipeline fills up, and steady-state utilization is much better. The bubble only exists at the very start and very end of the sequence of micro-batches, and it shrinks as a fraction of total time as the number of micro-batches increases. GPipe and PipeDream are two foundational papers that formalized this — PipeDream also introduced 1F1B scheduling, which interleaves forward and backward passes to reduce memory pressure.

The trade-off versus tensor parallelism is communication pattern and granularity. Pipeline parallelism requires only point-to-point communication at stage boundaries (sending activations from one GPU to the next), which is relatively cheap. Tensor parallelism requires all-reduce across all GPUs on every single layer, which is more expensive per-layer. But pipeline parallelism introduces latency in the form of the bubble, and the activation memory at stage boundaries can be large. In practice most systems use both together.

---

## How does continuous batching improve LLM inference throughput?

To understand continuous batching, you need to first understand what it replaced. Static batching processes a fixed set of requests together: you wait until you have N requests queued up, or until a timeout fires, then you run them all through the model simultaneously and return all results when every sequence is done. The problem is that different sequences in a batch finish at very different times. A request that generates 10 tokens is done 90% earlier than a request that generates 100 tokens, but in static batching, the GPU sits idle on that slot until the longest sequence in the batch finishes. Utilization craters.

Continuous batching, pioneered by the Orca paper from 2022, solves this by making the batch dynamic. Instead of treating a batch as a fixed unit, the system operates at the iteration level — after every single decoding step (generating one token), it can evict any sequence that has finished and immediately insert a new waiting request into the freed slot. The batch composition changes continuously as the inference loop runs.

This keeps the GPU close to fully saturated because there's no sitting around waiting for stragglers. The moment a slot opens, something new fills it. In practice this can improve throughput by 3-10x compared to static batching, especially when request lengths are highly variable.

The implementation does add complexity. Because you're mixing sequences that are at different positions in their generation, the attention computation has to handle variable-length sequences within the same batch efficiently — this is one of the reasons KV cache management becomes important, since you need to quickly allocate and free cache memory as requests enter and leave.

---

## What is speculative decoding, and how does it speed up inference?

LLM inference is inherently sequential — you generate one token at a time, feeding each output back as input to generate the next. This is the bottleneck, because each token generation requires a full forward pass through the model, and you can't parallelize them within a single sequence.

Speculative decoding exploits the observation that many of those tokens are "easy" — common words and predictable continuations that a small, fast model can guess correctly most of the time. The approach works like this: a small draft model (which might be 10-50x smaller than the target model) generates a sequence of candidate tokens — say 5-8 at once. Then the large target model runs a single forward pass over all of those candidates simultaneously. Because transformer attention is parallelizable over the sequence dimension, verifying K tokens takes roughly the same time as generating 1 token. If the target model agrees with the draft on all K tokens, you get K tokens for the price of one forward pass. If it disagrees at position j, you reject from j onward and fall back to the target model's token at that position, then start drafting again.

The speedup comes entirely from this rejection-sampling loop — when the draft model is right, you've multiplied your throughput. The acceptance rate depends heavily on how aligned the draft and target models are. A draft model fine-tuned from the same base or distilled from the target tends to have much higher acceptance rates. For tasks with predictable outputs — code generation with common boilerplate, document summarization with predictable phrasing — acceptance rates can be 70-80%, which translates to very real latency reductions.

Where speculative decoding wins most: long outputs (the efficiency gain scales with sequence length), cheap draft models relative to the target, and tasks where the output distribution is somewhat predictable. Where it's less helpful: very short outputs, or highly creative/diverse generation where the draft model's guesses are frequently wrong and you spend time drafting and rejecting without much benefit.

---

## What is KV cache, and how do you manage memory for it?

During autoregressive generation, each token is generated by attending over all previous tokens. Recomputing the key and value projections for every previous token on every decoding step would be quadratically expensive. The KV cache is the optimization that avoids this: as you generate tokens, you save the key and value tensors for every token into a cache, so that on the next step you only compute K and V for the new token and append it to the cache. Attention then reads all cached keys and values plus the new one. This makes generation linear in sequence length per step rather than quadratic.

The memory cost is significant and grows with both sequence length and batch size. For a transformer with H layers, D-dimensional keys and values, and a batch of B sequences each with L tokens, the KV cache requires roughly 2 * H * D * B * L parameters worth of memory in whatever precision you're using. For a large model serving long contexts at scale, this easily dominates over the model weights themselves.

Memory management becomes the key challenge. The naive approach allocates a fixed maximum sequence length worth of cache memory for each request upfront, which causes internal fragmentation — a request that only generates 50 tokens wastes the memory reserved for the 950 tokens it might have generated. You also can't share cache memory across requests, so allocation is inefficient.

Strategies for managing this include aggressive quantization of the KV cache (INT8 or even INT4 KV cache is now common), prefix caching (if multiple requests share the same system prompt, you can cache the KV pairs for that prefix once and share it across requests), and Paged Attention, which solves the fragmentation problem by managing KV cache memory in fixed-size blocks rather than contiguous allocations.

---

## What is Paged Attention?

Paged Attention is a memory management technique for KV caches, developed as part of the vLLM project, that borrows the core idea from how operating systems manage virtual memory with paging.

The problem it solves: traditional KV cache implementations allocate a contiguous block of memory for each sequence upfront. If you're not sure how long a sequence will be, you have to either over-allocate (wasting memory) or risk not having space. Between different sequences with different lengths, you end up with lots of small gaps that no single sequence can use — external fragmentation. This fragmentation can waste 60-80% of your available KV cache memory in practice.

The solution maps directly onto the OS virtual memory idea. Instead of allocating one contiguous block per sequence, the KV cache is divided into fixed-size pages (or blocks) — say 16 tokens worth of K and V tensors per block. Each sequence maintains a page table that maps logical positions in its KV cache to physical block locations in GPU memory. As a sequence grows, you allocate new blocks from a free list and add them to the page table. The blocks for a single sequence don't have to be physically contiguous — they just need to be logically connected via the page table.

This essentially eliminates fragmentation. Every block is the same size, so any block can serve any sequence. The free list is just a pool of uniform-size blocks, and allocation is simple. Memory utilization goes from 60-80% wasted to less than 5% waste (the only waste being the partial last block of each sequence).

An important bonus: because blocks are uniform and referenceable by index, multiple sequences can share the same physical blocks for shared prefixes. If ten requests all start with the same system prompt, their KV cache blocks for the prompt portion can literally be the same physical blocks in GPU memory — copy-on-write semantics handle any divergence. This prefix sharing is a significant practical win for systems that serve many requests with the same system prompt.

---

## How do you optimize inference for edge and mobile deployment?

Edge deployment is fundamentally about fitting a capable model into drastically constrained resources — often 4-8GB of RAM, a CPU or a small NPU rather than a datacenter GPU, and a tight power budget.

Quantization is the primary tool. Post-training quantization to INT4 or INT8 is now the standard starting point for edge models. INT4 gets you a 4x reduction in model weight size compared to FP16, which is often the difference between a model fitting and not fitting. The Llama family quantized to 4-bit with GGUF format and run via llama.cpp is the canonical example — you can run a capable 7B parameter model on a laptop CPU that way. The quality loss from INT4 is real but acceptable for many use cases, especially with techniques like GPTQ or AWQ that do the quantization in a smarter way than naive rounding.

Model distillation is the other major lever. Training a small student model to mimic the outputs of a large teacher model produces a model that punches significantly above its weight for its size. Phi-3-mini is a good example — Microsoft trained a 3.8B model with careful data curation and distillation that outperforms much larger models on many benchmarks. For edge deployment, you're often specifically looking at models that were designed for this from the ground up.

On the runtime side, mobile NPUs and CPUs have specific optimization requirements. Apple's CoreML, Qualcomm's SNPE, and Google's TFLite each have model format and operator requirements. Operator fusion and layer-specific optimizations matter a lot more on these targets because the memory hierarchy is very different. GGML and llama.cpp are specifically engineered for efficient CPU inference with SIMD intrinsics and cache-friendly memory layouts. For NPUs, you generally need to export to ONNX and then use the platform-specific compiler to generate optimized code.

Speculative decoding with a tiny draft model can also help on edge, especially since latency per token is the dominant user experience concern.

---

## What is model quantization (INT8, INT4, FP16, BF16), and how does it affect quality?

Quantization is the process of representing model weights and activations with fewer bits than the original training precision. The motivation is straightforward: fewer bits means less memory, faster memory transfers, and on hardware that supports it, faster arithmetic.

FP32 is the traditional training precision — 32 bits per value, high numerical range and precision. Almost no one serves in FP32 anymore because FP16 or BF16 matches quality closely while being half the size and faster on modern hardware.

FP16 and BF16 are both 16-bit formats but differ in how they allocate bits. FP16 uses 5 bits for the exponent and 10 for the mantissa. BF16 uses 8 bits for the exponent and 7 for the mantissa — the same exponent range as FP32 but with less precision. The practical difference is that BF16 is much less prone to overflow during training (the wider exponent range handles the large gradient values that appear during optimization), which is why it's become the default training format for large models. For inference, both are similar in quality, but BF16 is preferred because it's numerically more stable and supported natively on H100s and A100s.

INT8 cuts memory in half again compared to FP16. The challenge is that activation values during inference can have quite different magnitudes, so you need calibration — you run a small set of representative inputs through the model and measure the actual value ranges to set appropriate scaling factors. LLM.int8() uses a mixed-precision approach where it keeps a small fraction of high-magnitude "outlier" values in FP16 and quantizes the rest to INT8, which largely preserves quality.

INT4 is more aggressive and does introduce noticeable quality degradation on tasks that require precision, but the tradeoffs have gotten much better with GPTQ and AWQ. These methods optimize the quantized weights to minimize the reconstruction error layer by layer, rather than just rounding independently. For most language generation tasks the quality loss is acceptable, especially for smaller models. The 4x size reduction over FP16 is transformative for fitting models in constrained environments.

Post-training quantization (PTQ) applies quantization after training without retraining the model. Quantization-aware training (QAT) instead simulates low-precision arithmetic during training, so the model learns to be robust to quantization noise. QAT produces better quality at aggressive bit widths but requires the training compute.

---

## How do you implement auto-scaling for AI workloads?

AI workloads have a particular scaling challenge compared to typical web services: they're GPU-bound, startup time for new instances is measured in minutes rather than seconds (model loading and CUDA initialization), and the cost of each instance is much higher. So you need to be smarter about when and how you scale.

The core principle is to scale on the right signal. For LLM inference, queue depth and time-to-first-token percentiles are better signals than CPU utilization, which is nearly meaningless for GPU workloads. If your p95 TTFT is starting to degrade or your request queue is growing, that's when you need more capacity. Kubernetes can be configured with custom metrics via KEDA (Kubernetes Event-Driven Autoscaling) to scale on these application-level metrics rather than the default CPU/memory signals.

Because startup latency is high, you need to be more proactive. Scale-out decisions should happen earlier — when your queue is starting to grow, not when it's already long. Predictive scaling based on historical traffic patterns helps a lot. If you know requests spike every weekday morning, you can pre-warm instances ahead of that spike so they're ready before the queue actually builds.

On the scale-in side, be conservative. Terminating a GPU instance that took 5 minutes to start up only to spin it back up 10 minutes later is wasteful. A longer cooldown period and minimum instance count for baseline traffic is usually the right call.

For cost management, spot or preemptible instances can cut GPU costs significantly for batch inference workloads where you can tolerate interruptions. Real-time serving generally needs on-demand instances, but batch jobs like nightly document processing, embedding generation, or fine-tuning can be routed to spot capacity.

Serverless GPU platforms like Modal, Replicate, or AWS Inferentia eliminate the scaling complexity by managing the fleet for you, at the cost of less control and typically higher per-token costs at high volume.

---

## What is the role of load balancing in AI serving infrastructure?

Load balancing for AI inference is more complex than standard web load balancing because the state associated with each request — particularly the KV cache — is GPU-memory-resident and non-trivially transferable.

At the most basic level, a load balancer in front of multiple inference replicas distributes incoming requests to keep all replicas similarly utilized. Round-robin works if your requests are homogeneous in length, but if you have highly variable request lengths (some generate 10 tokens, some generate 2000), round-robin can badly load-imbalance your fleet because a replica that happened to get a bunch of long requests will be busy much longer than one that got short requests. Least-connections or queue-depth-aware routing is better — route to the replica with the shortest current queue.

Prefix-aware routing is a higher-level optimization that's increasingly important. If you're using KV cache prefix sharing (where common system prompts are cached once and shared), you want to route all requests with the same system prompt to the same replica so they can hit the shared prefix cache. Random distribution destroys this. Sticky routing based on a hash of the system prompt achieves this while still distributing different prefixes across the fleet.

For multi-model serving, the load balancer also needs to know which replicas are running which models, and route requests accordingly. This gets more complex with model multiplexing (multiple models on a single GPU using LoRA adapters), where the load balancer needs to understand which models are hot-loaded in memory on which replicas.

At the infrastructure level, global load balancing across regions adds latency considerations — routing to a nearby region almost always wins on TTFT even if that region is more loaded, because network RTT adds up quickly for streaming responses.

---

## How do you manage GPU memory for serving multiple models?

Serving multiple models from the same GPU pool is an important cost optimization, but the memory characteristics of LLMs make it more constrained than, say, serving multiple small classification models.

The first distinction is between static multi-model hosting — where multiple models' weights are loaded into GPU memory simultaneously — and time-multiplexed hosting, where you load a model, serve some requests, then swap it out. Static hosting is only viable when the combined model weights fit in VRAM. On a single 80GB A100, you might co-host a 7B (14GB in FP16) and a 13B (26GB), leaving room for KV cache for both. But a single 70B model (140GB in FP16) requires multiple GPUs even before counting KV cache.

Time-multiplexed serving is more flexible but introduces latency for model swaps. Moving model weights between CPU RAM and GPU VRAM takes time proportional to the model size and interconnect bandwidth. PCIe 4.0 can transfer roughly 30-50 GB/s, so a 13B model in FP16 takes about half a second to load. That's acceptable if you can predict demand and preload proactively, but it adds latency if you swap on demand.

LoRA adapters are a game changer for this problem. If you have one large base model with many task-specific LoRA adapters, you load the base model weights once and hot-swap just the adapter weights, which are typically megabytes rather than gigabytes. Punica and LoRAX are serving systems specifically designed for this — they batch requests that use different LoRA adapters but the same base model, running them simultaneously by applying adapter-specific computations only where needed.

Memory fragmentation is a real concern with dynamic workloads. Paged Attention's block-based KV cache management applies here too — by making KV cache allocation uniform and flexible, you avoid the situation where free memory exists but isn't usable because it's not contiguous.

Careful capacity planning matters. Profile your actual model memory footprints (weights plus peak KV cache at your target concurrency), then plan your GPU fleet accordingly, leaving headroom for spikes.

---

## What is model sharding, and when would you use it?

Model sharding is the general term for splitting a model's parameters across multiple devices so that no single device needs to hold the entire model. It's the foundation of all model parallelism strategies.

You'd use it whenever your model is too large to fit on a single accelerator. This threshold is lower than people expect once you account for all the memory you need: in addition to the model weights, you need KV cache memory for inference (or optimizer states and gradients for training), CUDA context overhead, and activation memory. A 70B parameter model in FP16 needs 140GB just for weights, which is already more than a single H100 80GB GPU — you need at least two, and realistically more to leave room for KV cache.

For training, sharding typically means one of the ZeRO/FSDP strategies, which shard optimizer states, gradients, and parameters across data-parallel workers. For inference, sharding means tensor parallelism (splitting individual layers across GPUs) or pipeline parallelism (splitting layers sequentially across GPUs), or a combination.

The cost of sharding is communication. Every time a shard on one device produces output that another device needs, you pay network or interconnect transfer time. Tensor parallelism requires an all-reduce communication on every layer, which is why it's usually limited to GPUs connected via NVLink within a single node. Pipeline parallelism only communicates at stage boundaries (between groups of layers), making it more viable across nodes connected by InfiniBand.

The right sharding strategy depends on your hardware topology, model architecture, and whether you're optimizing for training throughput or inference latency. Most large-scale deployments use combinations — tensor parallel within a node, pipeline parallel across nodes, with data parallel across replicas.

---

## How do you implement request queuing and priority scheduling for AI services?

Request queuing for AI inference is unavoidable at any meaningful scale because GPU computation takes non-trivial time and bursts of requests will always arrive faster than they can be processed. The design choices around your queue have a significant effect on both latency distribution and cost.

The simplest approach is a FIFO queue in front of your inference workers. Requests wait in line, get processed in order, and clients receive responses when their request comes out the other end. This is fair but doesn't differentiate between request types. A quick 10-token completion waits behind a 2000-token generation even though it could have been handled in milliseconds.

Priority scheduling adds a priority dimension to the queue. Common priority tiers: interactive user requests that are latency-sensitive get high priority; batch processing jobs (nightly embeddings, document processing) get low priority; internal health checks get processed immediately. Within a priority tier, FIFO is usually fine.

For interactive workloads, deadline-aware scheduling matters. Instead of a static priority, you can assign each request a deadline based on when it was received plus your SLA target, and schedule based on urgency. A request from 5 seconds ago with a 3-second SLA is more urgent than a fresh request with a 10-second SLA, even if both are in the "interactive" tier.

Preemption — stopping a low-priority job mid-generation to serve a high-priority one — is complex for LLMs because you'd need to save and restore the KV cache state, which is expensive. Most practical systems don't preempt but do implement time-slicing at the request boundary: low-priority requests only start when no high-priority requests are waiting, so they naturally yield to high-priority traffic.

Queue backpressure is important for system stability. If your queue is deep enough that a new request would wait longer than your timeout threshold, you should reject it immediately with a 503 and let the client retry elsewhere, rather than accepting the request and serving it late.

---

## What are the cost trade-offs between self-hosted and API-based AI inference?

This is fundamentally a build-vs-buy question, and the answer depends heavily on your volume, latency requirements, and operational capacity.

API-based inference (OpenAI, Anthropic, Google) has a clear cost model: you pay per token, there's no upfront infrastructure investment, and you get immediate access to frontier models. At low-to-medium volumes — say, under a few million tokens per day — this is almost always cheaper when you fully account for engineering time and infrastructure overhead on the self-hosted side. The operational simplicity is also substantial: no on-call for GPU hardware, no need to manage CUDA versions, no capacity planning.

The unit economics flip at scale. At high volumes, token API pricing adds up fast. OpenAI's GPT-4 class models run roughly $10-30 per million input tokens. A self-hosted equivalent running on a cluster of H100s has a fully-loaded cost (including hardware amortization, power, networking, and engineering overhead) of roughly $2-5 per million tokens at efficient utilization. The crossover point depends on your utilization rate — an idle GPU cluster is expensive, while a well-utilized one can be dramatically cheaper than API pricing.

Data privacy and compliance are often the decisive factor regardless of cost. If you're processing sensitive customer data, proprietary documents, or anything under HIPAA or GDPR that your legal team won't send to a third party, self-hosting is mandatory regardless of the cost calculus.

Latency and reliability control are other considerations. API providers have SLAs, but you're sharing infrastructure with many other customers. During peak periods, rate limits and latency can spike. Self-hosting gives you dedicated capacity with predictable performance characteristics.

A hybrid model often makes sense: use API inference for peak bursts and unpredictable demand, while your owned infrastructure handles the baseline load at lower cost. This requires building to abstract over providers, which is a worthwhile investment anyway for resilience.

---

## How do you handle cold start latency for serverless AI deployments?

Cold start latency for ML models is in a different league from web service cold starts. A typical Node.js Lambda starts in under a second. A model deployment that needs to initialize CUDA, load 10GB of model weights from cloud storage into GPU memory, and warm up the inference engine might take 30-90 seconds. That's not a cold start — that's a full service restart from a user's perspective.

The primary mitigation is keeping instances warm. On platforms like AWS SageMaker or Modal, you can specify a minimum number of always-warm instances. The cost is paying for baseline capacity even during zero-traffic periods, but for production services with SLA commitments, this is usually non-negotiable.

Predictive pre-warming is the smarter version of this. If you have time-of-day traffic patterns, you can schedule pre-warming ahead of predictable spikes. If your traffic doubles every weekday at 9am, launch instances at 8:45am. Combined with auto-scaling triggered by queue depth, this gets you most of the coverage with less idle cost than running a large always-warm fleet.

Optimizing the actual startup path helps reduce the cold start penalty when it does happen. Model weights stored in warm region-local S3 with provisioned throughput load faster than default tier. AWS S3 Express One Zone can saturate available bandwidth more readily. Lazy loading — initializing the runtime before the weights finish loading, so the first request can start being processed immediately as weights arrive — is another optimization. Docker layer caching for your container's CUDA environment is important too; if the model weights are baked into the container image rather than downloaded at startup, initialization is much faster.

For models small enough, quantized weights in INT4 or INT8 reduce the volume of data that needs to be loaded, directly cutting startup time proportionally. Some teams keep a small "gateway" model always warm that immediately responds with a "loading, please retry" message, which at least gives the user feedback rather than a timeout.

---

## How do you implement model caching to reduce redundant computations?

Model caching operates at several levels, and the right level depends on what's being repeated.

Prompt caching, or prefix caching, is the highest-impact form. If many requests share the same prefix — a long system prompt, a few-shot example block, or a shared document context — you can compute the KV cache for that prefix once and reuse it across all requests that share it. This is both a memory optimization and a latency optimization: you skip recomputing attention over the shared prefix for every request. Anthropic, OpenAI, and vLLM all support this. The implementation requires that the shared prefix is at the beginning of the sequence (since the KV cache is computed causally) and that you can identify sharing at routing time.

Semantic caching is a layer above this: instead of caching based on exact string match of the prefix, you cache based on semantic similarity of the full query. When a new request comes in, you embed it and check whether a sufficiently similar query has been answered before. If so, return the cached response. This works well for FAQ-like workloads where many users ask essentially the same question in slightly different words. The risk is semantic imprecision — two queries that are semantically similar enough to get a cache hit might actually want different answers if the subtle wording difference matters. You need to tune the similarity threshold carefully.

For embedding-heavy workloads like RAG systems, caching embeddings of frequently accessed documents avoids repeated embedding model invocations. If your document corpus doesn't change often, there's no reason to recompute embeddings on every request.

Result caching with a TTL is appropriate for truly deterministic or near-deterministic queries where the answer changes slowly. If users frequently ask "summarize the Q3 earnings report" and the report hasn't changed, caching the response for a few hours is perfectly reasonable. Use Redis or a similar low-latency store with appropriate TTLs and cache invalidation hooks that fire when the underlying data changes.

---

## What is the difference between synchronous and asynchronous inference, and when do you use each?

Synchronous inference means the client sends a request and blocks, waiting for the full response before getting anything back. Asynchronous inference means the client either polls for results or receives them through a callback or streaming mechanism.

Synchronous blocking inference is the simplest pattern. It works well for short generations where the total latency is acceptable and the client can afford to wait — a quick classification, a short completion, or an API call from a backend service that's already async under the hood. The downside is that long generations hold open HTTP connections for a long time, which is expensive on both client and server, and a timeout or network interruption loses the entire result.

Streaming (Server-Sent Events or WebSockets) is the right answer for most interactive LLM applications. Rather than waiting for the full response, the server sends each token or chunk as it's generated. From a user experience perspective, this is transformative — users see the model "typing" rather than staring at a spinner, which dramatically improves perceived responsiveness. Time-to-first-token is the metric that matters most here, not total generation time. SSE is the simpler implementation for unidirectional streaming from server to client.

Fully asynchronous job-queue inference is appropriate for batch workloads. You submit a request, get back a job ID, and poll (or get a webhook callback) when the result is ready. This is the right pattern for long-running tasks like document summarization, batch embedding generation, or fine-tuning jobs that take minutes to hours. It decouples submission from retrieval, lets the backend optimize ordering and batching freely, and doesn't require the client to maintain a persistent connection.

In production you typically offer multiple patterns: streaming for interactive chat interfaces, sync for short API calls where simplicity matters, and async jobs for batch workloads.

---

## What is FSDP (Fully Sharded Data Parallel), and how does it differ from DeepSpeed ZeRO?

Both FSDP and DeepSpeed ZeRO are solutions to the same problem: training models that are too large to fit their optimizer states, gradients, and parameters on a single GPU. They arrived at very similar designs independently, and understanding ZeRO's stages helps clarify what FSDP does.

ZeRO (Zero Redundancy Optimizer) from Microsoft comes in three stages of progressively more aggressive sharding. ZeRO-1 shards only the optimizer states across data-parallel workers — each worker holds optimizer state for a different subset of parameters. Since Adam has two moments per parameter, this cuts optimizer state memory by N-fold where N is the number of workers. ZeRO-2 additionally shards the gradients. ZeRO-3 shards everything — optimizer states, gradients, and the model parameters themselves. In ZeRO-3, each worker only holds a 1/N fraction of the model weights in steady state, gathering a full layer's weights just before the forward or backward pass through that layer, then discarding them.

FSDP, which was added to PyTorch natively, is essentially an implementation of ZeRO-3 semantics within the PyTorch ecosystem. Each FSDP unit (which you can define at the layer level) shards its parameters, gradients, and optimizer states across the process group. Before a forward pass through a unit, it performs an all-gather to reconstruct the full parameters; after the backward pass, it discards the gathered parameters and only keeps the local shard. This means the peak memory per GPU is roughly the model size divided by the number of workers plus the working memory for one layer's full parameters during the gather.

The practical differences: DeepSpeed ZeRO Stage 3 has been around longer and has more battle-tested configurations, particularly for very large models. It also has ZeRO-Infinity, which offloads parameters and optimizer states to CPU or NVMe when even GPU sharding isn't enough. FSDP's advantage is deep integration with PyTorch — it's easier to combine with torch.compile, it works natively with PyTorch's distributed primitives, and you don't need to install a separate library. For most teams training on the order of 7B-70B parameters on A100/H100 clusters, FSDP with mixed precision is the pragmatic default now. For extremely large models or particularly memory-constrained scenarios, DeepSpeed's offloading capabilities still have an edge.

---

## How do you monitor and profile LLM inference in production (TTFT, inter-token latency, GPU utilization)?

LLM inference has a distinct set of metrics that are different from what you'd monitor in a traditional web service, and understanding what each metric tells you is important for diagnosing problems.

Time to first token (TTFT) is the latency from when a request hits your inference server to when the first token of the response is generated. This is a function of your prefill computation — processing the input prompt through the model. Long system prompts or few-shot examples inflate TTFT because you're doing more computation before generation starts. High TTFT is often caused by prompt length, but it can also indicate that your prefill is not being batched efficiently or that prefix caching isn't working.

Inter-token latency (also called time per output token, or TPOT) is the average time between consecutive generated tokens. This measures your decode throughput. Since each decode step involves reading all model weights and the KV cache from memory, TPOT is dominated by memory bandwidth. If your TPOT is high, the first things to check are whether you're KV-cache-memory-bound (too many concurrent long sequences) or whether your batch size is too small to saturate the GPU.

GPU utilization and memory utilization from nvidia-smi are necessary but not sufficient. An LLM inference GPU can show 95% utilization while being memory-bandwidth-bound rather than compute-bound. To distinguish these, use NSight Compute or PyTorch's profiler to see whether the arithmetic intensity of your kernels matches the GPU's roofline — if you're well below the peak FLOPS but at or near peak bandwidth, you're memory-bound. This tells you that adding more compute (bigger GPU) won't help, but increasing batch size to improve arithmetic intensity will.

Queue depth and request throughput are operational metrics. If your queue is consistently growing, you're under-provisioned. If tokens per second per GPU is well below your expected peak, there's a software-level inefficiency — suboptimal batching, slow scheduling, memory pressure causing KV cache eviction, or too-small batch sizes.

Instrument everything with structured logs and push to a time-series system like Prometheus with Grafana dashboards. Log request_id, model, prompt_tokens, completion_tokens, TTFT, total_latency, and the GPU replica that served each request. This lets you correlate metric spikes with specific replicas (hardware issues), specific models (quantization problems), or specific request types (unexpectedly long prompts hitting TTFT).

---

## What is model routing at the infrastructure level, and how do you route requests based on complexity and cost?

Model routing is the practice of directing different requests to different models based on characteristics of the request, rather than using one model for everything. The economic intuition is straightforward: not every request needs the most capable (and expensive) model. A question like "what's the capital of France?" costs the same to run through GPT-4 as it does through GPT-3.5-turbo or Haiku, even though it needs zero frontier model capability.

The simplest routing strategy is rule-based by request type. Classification requests, short factual queries, and simple transformations go to a fast cheap model. Complex reasoning, code generation with correctness requirements, and multi-step analysis go to a capable large model. This requires you to have some metadata about what kind of request is incoming, either from explicit client signals or from routing logic that inspects the request.

Complexity-based routing is more dynamic. You can estimate query complexity using a lightweight classifier trained on examples where you know which model tier is appropriate. Features like token count, presence of code, presence of multi-step reasoning keywords, or historical data on what kinds of queries needed corrections. A small BERT-scale classifier can make this routing decision in under a millisecond, which is negligible compared to inference time. The RouteLLM paper and similar work has shown that smart routing can cut costs by 30-50% with minimal quality degradation, by sending the easy majority of requests to cheap models while reserving expensive models for the hard minority.

Cascade routing is another pattern: try the cheap model first, and only fall back to the expensive model if the cheap model's output is low confidence, malformed, or fails a quality check. This adds latency in the fallback case (you're running two models), but if your fallback rate is low (say 10-20%), the average cost is dominated by the cheap model.

The infrastructure to support routing needs a centralized router service (or a gateway proxy like LiteLLM or PortKey) that knows the inventory of available models, their costs, and their capability tiers. It handles the routing decision, forwards to the appropriate backend, and optionally logs the routing decisions for analysis. A/B testing routing policies and measuring downstream quality metrics is how you tune the system over time.
