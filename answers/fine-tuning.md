# Fine-Tuning and Model Adaptation

Questions and answers covering fine-tuning strategies, PEFT methods, alignment, and data preparation.

---

## What is fine-tuning, and when should you fine-tune an LLM?

Fine-tuning is the process of continuing to train a pre-trained model on a smaller, task-specific dataset so that it adapts its behavior for your particular use case. The base model already has a rich understanding of language from pre-training on internet-scale data — fine-tuning steers that understanding toward a narrower target without building anything from scratch.

The tricky part is knowing when fine-tuning is actually the right answer, because it's often overreached for. Prompt engineering should always be your first attempt — if a well-crafted system prompt and a few examples get you 90% of the way there, fine-tuning isn't worth the overhead. RAG is the right choice when the problem is fundamentally about access to external, updatable knowledge. Fine-tuning is most valuable in a few specific scenarios.

The clearest case for fine-tuning is when you need the model to adopt a particular style, format, or tone consistently — one that's hard to capture in a prompt. A customer support bot that always responds in a company's specific voice, a coding assistant that always generates code in a particular internal style, or a model that needs to output structured JSON reliably — these are format and behavior problems that fine-tuning solves well.

Another strong case is domain-specific language. If your domain uses terminology, abbreviations, or reasoning patterns that are underrepresented in the base model's training data, fine-tuning on domain examples can improve quality meaningfully. Legal, medical, and financial applications often fall here. The third case is latency and cost — if you need to move capability from a large, expensive frontier model into a smaller model that can run cheaply and fast, fine-tuning a smaller model on outputs from the larger one (distillation) is the lever.

---

## Explain the difference between full fine-tuning and parameter-efficient fine-tuning (PEFT).

In full fine-tuning, every single weight in the model is updated during training. For a 7B parameter model, that means you're computing gradients and running optimizer state for 7 billion parameters. The memory requirements are substantial — you need to hold the model weights, gradients, and optimizer state (which in Adam is roughly 2x the parameter count) all simultaneously. That's typically 100+ GB of GPU memory for even a moderately-sized model, which puts full fine-tuning out of reach for most teams without a cluster of high-end GPUs.

Parameter-efficient fine-tuning methods solve this by only training a small fraction of the parameters while keeping most of the model frozen. The intuition is that you don't need to update everything to get the model to behave differently — the base model's representations are already powerful, and you're really just adjusting a small set of parameters that steer its behavior. PEFT methods like LoRA, prefix tuning, and adapters each do this differently, but they share the property that training requires dramatically less memory and compute.

The trade-off is quality on very large distribution shifts. If you're adapting a model to a task that's radically different from anything in its training distribution, full fine-tuning has more expressive capacity to make those deep adjustments. In practice, though, for most real-world adaptation tasks — changing style, learning a domain, following a specific instruction format — PEFT methods get you 90–95% of the quality at a fraction of the cost. LoRA in particular has become the industry default for fine-tuning because it offers a very favorable quality-efficiency trade-off.

---

## What is LoRA (Low-Rank Adaptation), and how does it work?

LoRA is based on a key insight: when you fine-tune a model, the updates to its weight matrices tend to have low intrinsic rank. You don't need to represent the full delta of a large weight matrix — you can approximate it with the product of two much smaller matrices.

Concretely, for a weight matrix W of shape (d, k), instead of learning a full update ΔW (also d×k), LoRA decomposes the update into two smaller matrices: A of shape (d, r) and B of shape (r, k), where r is the rank and is much smaller than d or k. The actual update applied to the weights is then A × B, which is a rank-r matrix. During training, the original W is frozen and only A and B are updated. During inference, you can compute W + AB and fold them together, so there's zero added latency.

The rank r is the central hyperparameter. A smaller r means fewer parameters and less expressive capacity — it's faster to train and uses less memory, but it might not have enough capacity to represent a complex behavioral change. A larger r gives the adapter more capacity to represent the update but costs more. In practice, r values of 8 to 64 cover most use cases, with 16 being a common default. You don't generally need r above 64 — at that point you're approximating the full matrix anyway.

The alpha hyperparameter (often written as lora_alpha) controls the scaling of the update. The actual applied update is (alpha / r) * AB. If alpha equals r, the scaling is 1. If alpha is larger than r, the updates are scaled up. This gives you a way to control the magnitude of the adaptation without changing r. A common pattern is to set alpha to 2r, effectively doubling the learning signal from the adapter.

LoRA is typically applied to the query and value projection matrices in each attention layer, though applying it to all linear layers (including feed-forward layers) tends to give better results at the cost of more parameters.

---

## What is QLoRA, and how does it enable fine-tuning on consumer hardware?

QLoRA stacks two techniques: 4-bit quantization of the frozen base model weights, and LoRA adapters that are trained in full precision on top. Together, these two things reduce the memory footprint of fine-tuning a large model dramatically enough that it fits on a single consumer GPU.

The quantization piece uses a method called NF4 (NormalFloat4), which is a 4-bit data type designed specifically for normally distributed neural network weights. NF4 is an information-theoretically optimal quantization for Gaussian-distributed data, which weights tend to follow. The frozen weights are stored in 4-bit and only dequantized to BF16 when they're actually needed for a forward pass computation — this is what the paper calls "double quantization," which also compresses the quantization constants themselves. This lets a 7B parameter model sit in roughly 4–5 GB of VRAM instead of the 14 GB you'd need at FP16.

The adapter weights themselves — the LoRA A and B matrices — are kept in BF16 and trained normally. Since there are far fewer adapter parameters than base model parameters, this is cheap.

The cost you pay for QLoRA relative to standard LoRA fine-tuning is some training speed, because the repeated quantize/dequantize cycle adds overhead. But the quality is remarkably close to full 16-bit fine-tuning, which surprised the research community when the original paper came out. The practical impact was significant: QLoRA made it possible to fine-tune models like LLaMA-13B on a single A100 GPU, and even 7B models on a 24 GB consumer card like an RTX 3090. That democratized fine-tuning substantially.

---

## Explain Prefix Tuning and Prompt Tuning. How are they different from LoRA?

These three methods all aim to adapt a model efficiently, but they intervene at completely different points and have very different properties.

Prefix tuning prepends a sequence of learned continuous vectors — "virtual tokens" — to the key and value tensors at every attention layer in the model. These prefix vectors aren't real tokens; they're trainable parameters that live in the model's hidden representation space. During fine-tuning, only the prefix parameters are updated while the rest of the model is frozen. The idea is that by conditioning every attention layer on these learned prefixes, you're nudging the model's internal representations throughout the network toward the target behavior. The limitation is that these prefix parameters are specific to a task and can't be easily shared or composed. Also, because the prefix takes up sequence length in the KV cache, it adds some inference overhead.

Prompt tuning is a simpler, softer version of this idea. Instead of inserting learned vectors at every layer, prompt tuning only adds trainable "soft prompt" tokens at the input embedding level — just at the very beginning of the sequence. Everything after that is a standard forward pass. At smaller model scales this underperforms compared to prefix tuning or LoRA, but at very large model scales (tens of billions of parameters), the paper showed it can match full fine-tuning performance. The intuition is that a model with enough capacity can be steered effectively just by modifying the input distribution.

LoRA is fundamentally different from both because it intervenes inside the weight matrices themselves rather than in the token sequence. It adds no sequence length overhead, has no inference latency cost (once the adapter is merged), and is generally easier to compose and share. LoRA adapters can be mixed and matched, dynamically swapped at inference time, and combined through merging techniques. Prefix and prompt tuning don't share this composability. For most practical purposes, LoRA has become the preferred method because it's more flexible and tends to deliver better quality at equivalent parameter budgets.

---

## What is adapter-based fine-tuning?

Adapters are small bottleneck modules that are inserted between the layers of a frozen pre-trained model. The original Houlsby adapter design inserts a module after each multi-head attention block and each feed-forward block within every Transformer layer. Each adapter module takes the layer's output, projects it down to a smaller dimension (the bottleneck), applies a nonlinearity, and projects back up to the original dimension. During fine-tuning, only these adapter modules are trained while the rest of the model is frozen.

The appeal is that the adapter parameters are cleanly separable from the base model. You can train different adapters for different tasks and swap them in at inference time, or store many adapters cheaply alongside a single copy of the base weights. For organizations that need to serve many task-specific variants of a model, this is operationally attractive.

The downside of original adapters compared to LoRA is inference latency. Adapters add extra forward passes through the bottleneck modules, and these aren't easily folded into the base weights at the end. LoRA doesn't have this problem because the AB decomposition can be merged into W before deployment. This is largely why LoRA displaced adapters as the dominant PEFT method — it achieves similar parameter efficiency without the inference overhead.

---

## What is RLHF (Reinforcement Learning from Human Feedback), and how is it used to align LLMs?

RLHF is a three-stage process that was central to how early instruction-following models like InstructGPT were built, and it's worth understanding each stage because they solve different problems.

The first stage is supervised fine-tuning (SFT). You take a pre-trained base model and fine-tune it on high-quality human-written examples of the behavior you want — prompt/response pairs that demonstrate good instruction-following. This teaches the model the right format and general direction, but it doesn't yet optimize for quality.

The second stage is reward model training. You take the SFT model, sample multiple completions for each of many prompts, and have human annotators rank them from best to worst. From these pairwise preferences you train a separate reward model — a model that takes a (prompt, completion) pair and outputs a scalar score representing how much a human would prefer that response. The reward model is essentially learning to mimic human preferences.

The third stage is the RL fine-tuning loop, typically done with PPO (Proximal Policy Optimization). The SFT model becomes the "policy" — it generates completions, the reward model scores them, and PPO updates the policy's weights to maximize the expected reward. A KL divergence penalty against the original SFT model is added to prevent the policy from drifting too far — without this, the model learns to "hack" the reward model by generating text that scores high but looks nothing like natural language.

Why is it unstable? PPO is notoriously sensitive to hyperparameters, and the reward model itself is an imperfect proxy for human preferences. If the policy finds a way to get high reward that the reward model didn't anticipate, it exploits that gap — this is called reward hacking. Managing the trade-off between KL constraint and reward maximization, and getting the PPO learning rate, clip ratio, and batch size right, requires significant experimentation.

---

## What is instruction tuning, and why is it important for chat models?

Instruction tuning is the process of fine-tuning a base language model on a large collection of (instruction, response) pairs — essentially teaching the model to follow natural language instructions rather than just continuing text.

A raw pre-trained model knows a lot about language and the world, but it doesn't know how to be useful. It's optimized to predict the next token in a document, not to answer questions or complete tasks for users. If you ask it "Summarize this article," it might continue with "... which was written in 2019" rather than actually summarizing anything. Instruction tuning bridges that gap. After training on enough diverse (instruction, response) examples, the model learns the meta-skill of recognizing that a user is asking it to do something and generating a helpful response accordingly.

This is what separates a base model from a chat model. The instruction tuning dataset matters a lot — it needs to cover a diverse range of task types (summarization, translation, question answering, code generation, creative writing) and instruction phrasings. FLAN, the original instruction-tuning dataset from Google, demonstrated that training on many tasks simultaneously improved the model's ability to generalize to new tasks it hadn't been trained on. The diversity of instruction formats seems to teach the model a general principle — "follow directions" — rather than narrow pattern matching.

---

## How do you prepare a dataset for fine-tuning an LLM?

Dataset preparation is where most fine-tuning projects succeed or fail, and it deserves more attention than it usually gets. The quality of your data has a much larger effect on the output than most hyperparameter choices.

The first step is defining what good looks like. Before you collect or generate any data, you need a clear articulation of the target behavior — what should the model do, how should it respond, what should it never do. This sounds obvious, but it's easy to skip and then end up with inconsistently labeled data that teaches the model conflicting signals.

Collection comes next. For supervised fine-tuning, you need prompt/response pairs. Sources include human-written examples (highest quality but expensive), existing datasets that match your task, or synthetic generation. For synthetic data, you might use a stronger model to generate responses to your prompts, then filter for quality. The format needs to match the target model's expected input format — chat models expect a specific message format with system, user, and assistant roles.

Quality filtering is critical. You want to remove responses that are too short, too long, incomplete, off-topic, or factually wrong. For classification or structured outputs, you can check formatting programmatically. For free-text responses, you need either human review or a quality model to filter for coherence and relevance. Deduplication matters too — near-duplicate examples don't add value and can cause the model to overfit specific phrasings.

Data balance is the final consideration. If your dataset has 80% of examples from one task type and 20% from everything else, the model will behave accordingly. Think about whether that distribution matches how the model will actually be used in production, and rebalance if needed.

---

## What is catastrophic forgetting, and how do you prevent it during fine-tuning?

Catastrophic forgetting refers to the phenomenon where a neural network, when trained on new data, degrades significantly on tasks it previously performed well. In the fine-tuning context, this means a model that was fine-tuned on legal documents might lose its ability to write good code or reason about general questions — capabilities that were present in the base model but got degraded because the fine-tuning gradient updates overrode representations that were important for those tasks.

The most principled approach to preventing it is Elastic Weight Consolidation (EWC). The idea is to identify which weights were most important for the previous tasks (estimated using the Fisher information matrix) and add a regularization term to the loss that penalizes large changes to those important weights. This lets the model adapt to the new task while protecting the representations that mattered most before. In practice, EWC is computationally expensive and rarely used in production LLM fine-tuning.

Replay buffers are a simpler and often more practical approach — you mix a fraction of the original pre-training data or general instruction-tuning data into your fine-tuning dataset. By continuing to see diverse, general examples during training, the model retains its general capabilities. A 10–20% mixture of general data alongside your task-specific data is usually enough to prevent significant forgetting.

LoRA provides a natural and elegant mitigation. Because LoRA freezes the base model weights and only trains the low-rank adapter matrices, the base model's representations are structurally preserved. The adapter learns the task-specific adaptation on top without touching the weights that encode the model's general knowledge. This is one of the underappreciated practical advantages of PEFT over full fine-tuning — you get forgetting resistance as a side effect of the architecture.

---

## When should you choose fine-tuning over RAG over prompt engineering?

This is really a decision tree, and it helps to think about it in terms of what problem you're actually solving.

Start with prompt engineering. It requires no infrastructure, no data collection, and can be iterated in minutes. If a well-crafted system prompt and a few-shot examples get you acceptable behavior, stop there. The cost of fine-tuning is never zero — you need data, compute, evaluation infrastructure, and a redeployment cycle.

Move to RAG when the problem is about knowledge. If the model needs access to information it wasn't trained on — your company's internal documents, a knowledge base that changes frequently, real-time information — that's a retrieval problem, not a training problem. RAG lets you update the knowledge base without touching the model, which is a huge operational advantage. It also gives you source attribution, which matters for trust and debugging.

Fine-tuning is the right answer when the problem is about behavior or style. Specifically: when you need the model to consistently respond in a particular format or tone that's hard to enforce with prompts, when you need to make domain-specific language or reasoning patterns deeply reliable, or when you need to compress capability from a large model into a smaller one for cost or latency reasons. Fine-tuning is also useful when you have a large volume of examples that would exceed the context window of any prompt.

These aren't mutually exclusive. The best production systems often use all three together — a fine-tuned model with a specific style and capability, augmented with RAG for knowledge retrieval, guided by a system prompt for situational instructions.

---

## How do you evaluate a fine-tuned model's performance?

Evaluation has to happen at multiple levels, and relying on any single metric is usually a mistake.

The first level is task-specific automated metrics. For classification tasks, accuracy, F1, and precision/recall give you a clear signal. For generation tasks, you need to be more careful — BLEU and ROUGE measure n-gram overlap against reference outputs, which correlates loosely with quality but can be gamed and doesn't capture meaning. For code generation, you can run unit tests, which is actually one of the best evals available because correctness is objective.

The second level is model-based evaluation. You can use a stronger model — GPT-4 or Claude — as a judge, asking it to rate the quality of outputs on dimensions like correctness, helpfulness, and adherence to format. This is increasingly common and surprisingly well-calibrated, though you need to watch for biases (these judge models tend to prefer longer responses and their own outputs). LLM-as-judge works best when you define clear evaluation rubrics and check it against human judgments on a sample of examples.

The third level is human evaluation. For anything that ultimately serves humans, there's no substitute for having real users or expert annotators rate outputs. A/B testing in production — routing some traffic to the fine-tuned model and some to baseline, then measuring user satisfaction metrics — is the gold standard for measuring real impact.

You also need to check that fine-tuning didn't break things. Run a regression suite of examples from tasks the model should still handle well to confirm you haven't induced catastrophic forgetting on general capabilities.

---

## What is synthetic data generation, and how do you use it for fine-tuning?

Synthetic data generation is the practice of programmatically creating training examples rather than collecting them from real interactions or paying humans to write them. It's become increasingly central to fine-tuning workflows because the bottleneck in most projects is labeled data, not compute.

The foundational technique is distillation from a stronger model. You write a set of diverse prompts covering your target task, pass them to a capable frontier model like GPT-4 or Claude, and use those outputs as your training targets. The smaller model you're fine-tuning learns to approximate the stronger model's behavior on your task distribution. This is how many of the open-source instruction-tuned models were created — generating hundreds of thousands of instruction/response pairs from GPT-3.5 or GPT-4 and training smaller models on them.

The Self-Instruct approach takes this further: you start with a small seed set of human-written task examples, use the model to generate new instruction templates and completions, filter for quality, and repeat. This creates a self-expanding dataset without requiring a separate stronger model, though the quality tends to be lower than distillation from a frontier model.

Quality filtering is where synthetic data pipelines live or die. You can't blindly use everything a model generates — it hallucinates, contradicts itself, and sometimes refuses to follow the generation prompt. Common filtering steps include rule-based format checks, deduplication using embedding similarity to prevent near-duplicate examples, a quality classifier trained on human-labeled good vs. bad examples, and sometimes a round-trip consistency check (generate an answer, then generate the question from the answer, and check that it matches the original).

The legal consideration here is real: many frontier model providers have terms of service that prohibit using their outputs to train competing models. If you're building a commercial product, you need to check those terms carefully.

---

## What are the key hyperparameters for fine-tuning (learning rate, epochs, batch size, LoRA rank)?

The learning rate is the most consequential hyperparameter, and the key thing to understand about fine-tuning specifically is that you need a much smaller learning rate than you'd use for pre-training from scratch. Pre-trained weights already encode a lot of useful structure — a large learning rate will destroy that structure before the task-specific signal can be incorporated. Fine-tuning learning rates are typically in the range of 1e-5 to 3e-4, with LoRA fine-tuning often using the higher end of that range since you're only training adapter weights.

Learning rate warmup is important because the first steps of training are the most destabilizing. Warmup linearly ramps the learning rate from near-zero to the target value over the first 5–10% of training steps. This gives the optimizer time to stabilize its momentum estimates and prevents the model from taking large, damaging gradient steps early in training when the gradients are noisiest.

Epochs and overfitting have an interesting relationship in fine-tuning. With large, diverse datasets you might train for 3–5 epochs. With smaller datasets — a few hundred to a few thousand examples — overfitting can happen in 1–2 epochs. You'll see it as loss continuing to decrease on the training set while evaluation metrics plateau or degrade. Early stopping based on validation loss is the standard mitigation.

Batch size affects gradient quality and training stability. Larger batches produce more accurate gradient estimates and allow for slightly higher learning rates, but they require more memory. Gradient accumulation lets you simulate large batches on hardware that can't hold them by accumulating gradients over multiple forward passes before each optimizer step.

For LoRA specifically, rank (r) and alpha are the key additional hyperparameters. Rank determines how many parameters the adapter has and how expressive it can be. A rank of 16 is a reasonable starting point — if the model doesn't adapt well enough, increase it; if you're memory-constrained, decrease it. Alpha controls the scaling of the adapter's output, and setting it to 2r is a common heuristic. The dropout applied to the LoRA layers is another regularization lever when you're seeing overfitting.

---

## How do you fine-tune a model for a specific domain (legal, medical, finance)?

Domain-specific fine-tuning is a multi-stage problem, and the stages build on each other in a specific order for good reason.

The first question is whether the base model already has adequate coverage of the domain's language and concepts. If you're working in a domain with highly specialized vocabulary or reasoning patterns that are genuinely underrepresented in the base model's training data, you may need continual pre-training before any supervised fine-tuning — essentially continuing to pre-train the model on a large domain corpus (legal cases, medical literature, financial filings) to improve its base representations in the domain. This is expensive, but it's the right foundation for models that need to be deeply reliable in a specialized domain.

On top of that foundation, supervised instruction fine-tuning teaches the model how to actually perform the tasks that matter — answering legal questions in a specific format, extracting information from medical records, generating financial summaries. This is where your labeled dataset of domain-specific task examples matters. Quality here is more important than quantity — a few thousand well-crafted examples outperforms tens of thousands of noisy ones.

Domain-specific evaluation is critical and easy to get wrong. You need domain experts involved in constructing your evaluation set, and the metrics need to match what actually matters. In medicine, factual accuracy is paramount — a wrong answer about drug interactions is not the same as a stylistically imperfect answer. In legal applications, you care about citation accuracy, correct jurisdiction identification, and appropriate hedging. These are different from general language quality metrics and can't be evaluated by general-purpose LLM judges without domain grounding.

---

## What is continual pre-training, and when would you use it?

Continual pre-training means taking an already-trained model and continuing to run the standard pre-training objective — next-token prediction on large amounts of text — on a new corpus. Unlike supervised fine-tuning, there's no instruction format, no labeled examples, just raw text. The model updates its base representations based on the patterns in this new corpus.

You'd use it when the domain you're targeting has a large volume of unlabeled text and that text contains knowledge or language patterns that are significantly underrepresented in the base model's original training data. Good candidates include specialized scientific domains, languages that were underrepresented in the pre-training data, or time-sensitive information (though continual pre-training is expensive, so this last use case is often addressed with RAG instead).

The practical challenge is preventing catastrophic forgetting of the model's general capabilities while absorbing the new domain knowledge. Mixing a proportion of general web data into the continual pre-training corpus is the standard approach — typically a 1:1 to 3:1 ratio of domain:general data, though the right ratio is empirical. The learning rate is kept low, usually an order of magnitude below what would be used in original pre-training, again to avoid overwriting representations rather than refining them.

Continual pre-training is resource-intensive enough that most teams only do it when they have a genuine distributional gap between the base model and the target domain, and when they have at least billions of tokens of domain text to train on. For most domain adaptation tasks, instruction fine-tuning alone is sufficient.

---

## How do you merge multiple LoRA adapters?

Merging LoRA adapters is an active area of research with several techniques worth knowing, each suited to different goals.

The simplest approach is task arithmetic. Each LoRA adapter represents a "task vector" — the direction in weight space that the adapter pushes the model. You can add multiple task vectors together: take the base model, compute the merged weight as W + (A1*B1) + (A2*B2), and deploy that merged model. This works surprisingly well when the tasks are complementary, but fails when the adapters interfere — if Task A and Task B learned conflicting updates to the same weights, simple addition produces a model that's mediocre at both.

TIES merging (Trim, Elect Sign, Merge) addresses this interference problem. It first trims low-magnitude parameter updates — the assumption being that small updates are mostly noise. Then for parameters where different adapters disagree on the sign of the update, it resolves the conflict by majority vote. Finally it sums only the parameters that survived the sign election. This produces cleaner merges on conflicting adapters than naive addition.

DARE (Drop and REscale) is a related technique that randomly drops a large fraction (sometimes 90%+) of the adapter parameter values before merging, then rescales the remaining ones to preserve the expected magnitude. This aggressive sparsification reduces interference between adapters, and empirically the quality degradation from dropping most of the parameters is smaller than you'd expect — much of the weight update mass appears to be redundant.

For production use, merging adapters into a single deployable model is convenient because it eliminates the runtime overhead of dynamically loading adapters. The alternative is dynamic adapter loading, where the base model is shared and adapters are swapped per request, which is better when you have many adapters and want to avoid maintaining many merged model copies.

---

## What is the difference between SFT (Supervised Fine-Tuning) and alignment training?

These two stages solve fundamentally different problems, and conflating them leads to confused thinking about model training.

SFT is about capability and format. When you do supervised fine-tuning on instruction/response pairs, you're teaching the model how to follow instructions, respond in a particular format, and demonstrate competence on a set of tasks. A model after SFT knows how to be a helpful assistant in a structural sense — it understands the template of question and answer, it generates appropriate-length responses, it tries to be on-topic. What it doesn't necessarily have is judgment about what it should and shouldn't do.

Alignment training is about values and safety. The goal is to make the model helpful, harmless, and honest — to instill preferences about how to behave in ambiguous or potentially harmful situations, to make it refuse requests it shouldn't fulfill, to calibrate it to be genuinely useful rather than just superficially responsive. RLHF is the most common alignment training approach, where human preference data teaches the model what "better" looks like across a wide range of situations. The reward model captures something like human values, and PPO optimization pushes the policy toward that target.

A useful way to think about the distinction: SFT teaches the model what to do; alignment training teaches it what to care about. You can have a highly capable model after SFT that's also reckless, sycophantic, or willing to help with harmful tasks. Alignment training is what constrains and guides that capability toward beneficial behavior. In practice, modern training pipelines do SFT first to establish capability, then apply alignment training (RLHF, DPO, or RLAIF) to shape values and safety properties.

---

## What is RLAIF (RL from AI Feedback), and how does it differ from RLHF?

RLAIF replaces human annotators with a model in the preference data collection stage. Instead of having humans compare two model outputs and say which is better, you ask a capable model — usually a large, capable frontier model — to make that judgment. The resulting preference data is then used to train a reward model (or used directly in DPO training), just as in standard RLHF.

The motivation is scale and cost. Human annotation is expensive, slow, and doesn't scale to the data volumes modern alignment pipelines want. A model can annotate thousands of preference pairs per hour for a fraction of the cost. The key empirical finding that made RLAIF viable is that for many dimensions of quality — helpfulness, clarity, coherence — a capable judge model's preferences correlate well enough with human preferences to produce models of comparable alignment quality.

The obvious concern is that you're potentially encoding the judge model's biases and limitations into the trained model. If the judge model has a systematic preference for verbose responses, or is inconsistent about a particular policy area, those preferences get baked in. Calibration and model selection for the judge matter a lot, as does checking the judge's preferences against human judgments on a validation set before trusting it at scale.

DPO (Direct Preference Optimization) is worth mentioning here because it offers a cleaner alternative to the full RL loop for both RLHF and RLAIF. DPO reformulates the preference alignment objective as a supervised learning problem. Given pairs of (preferred response, rejected response) for each prompt, DPO directly maximizes the likelihood of preferred responses while minimizing the likelihood of rejected ones, with a term that implicitly maintains the KL constraint against the reference model. There's no separate reward model to train, no PPO to tune. Training stability is dramatically better than RLHF, and quality is competitive. Most modern alignment pipelines have moved toward DPO or DPO-adjacent methods for exactly this reason.

---

## What is knowledge distillation for fine-tuning, and what are the legal considerations?

Knowledge distillation is the process of training a smaller "student" model to mimic the outputs of a larger "teacher" model. In the context of fine-tuning, this typically means generating a dataset of prompt/response pairs using the teacher model and then fine-tuning the student on that data. The student learns to approximate the teacher's behavior on the target task distribution, often achieving performance surprisingly close to the teacher at a fraction of the size and inference cost.

There are two flavors worth distinguishing. In response distillation, you train the student to match the teacher's final output text — the completed response. In distribution distillation (or soft-label distillation), the student is trained to match the teacher's full output probability distribution over tokens, not just the argmax response. Matching the distribution is more information-rich and tends to produce better students, but it requires access to the teacher model's logits rather than just its text outputs, which isn't possible with API-only access to frontier models.

The legal considerations are significant and often underappreciated. Major frontier model providers — OpenAI, Anthropic, Google — all have terms of service that explicitly prohibit using their outputs to train models that compete with them. OpenAI's terms have historically prohibited using outputs to "develop models that compete with OpenAI." If you're building a commercial product and you distill from GPT-4 or Claude, you may be in violation of the provider's terms and potentially exposed to legal liability. The models that were trained on GPT outputs without permission (early LLaMA fine-tunes, Alpaca) existed in a gray legal area and couldn't be commercially deployed safely.

If you need distillation for a commercial product, the safe paths are using open models as the teacher (Llama, Mistral, Qwen, and others have permissive licenses), using outputs from providers that explicitly permit distillation, or licensing the right to train from the provider directly.

---

## Scenario Questions

### Your fine-tuned LLM produces factually wrong outputs due to training data quality issues. How do you fix it?

The first thing I'd do is characterize the errors. Are the factual mistakes clustered around specific topics, or are they distributed across the dataset? Are they confidently stated hallucinations, or is the model hedging in the wrong direction? This tells you whether you have a targeted data quality problem or a systemic one.

If the errors cluster around specific content areas, the diagnosis is almost certainly that your training data in those areas was wrong, contradictory, or too sparse. The fix is to audit the training data for those topics — remove examples with incorrect facts, add correct examples, and potentially augment with authoritative external sources. You should also check whether RAG would be a better long-term solution for this type of factual knowledge, since it lets you update the knowledge base without retraining.

If the model is confidently asserting wrong information without appropriate uncertainty, the training data probably didn't include enough examples of appropriate hedging — "I'm not certain about this" or "you should verify this with a primary source." You can add calibration examples that teach the model to express uncertainty when it's in fact uncertain, and fine-tune on those. Constitutional AI and RLAIF-style feedback can also be used to teach better calibration.

At the data collection level, the preventive fix is to build a quality filtering pipeline before any data goes into fine-tuning. For factual content, this means cross-referencing against authoritative sources, using a fact-checking model to flag suspicious claims, and having subject matter experts review samples from high-risk content areas. You can also add a post-training verification step using a separate model as a critic — have it review the fine-tuned model's outputs and flag suspected factual errors for human review.

---

### You must choose between LoRA and full fine-tuning for a domain-specific assistant. How do you decide?

I'd work through a few key questions. First, what are my hardware constraints? If I'm working with a 70B model on a cluster of A100s, full fine-tuning might be feasible. If I'm working with limited GPU budget, LoRA is likely the only practical option. QLoRA can push this further — fine-tuning large models on a single high-end GPU.

Second, how different is the target behavior from the base model's out-of-the-box behavior? If the domain adaptation is primarily about style, format, and vocabulary — legal writing style, medical terminology, financial report structure — LoRA has more than enough expressive capacity and will work well. If you need the model to develop genuinely new reasoning capabilities that weren't present at all in the base model, full fine-tuning has more capacity to make deep changes. In practice, for domain-specific assistants, this bar is rarely met — the base model usually has the underlying capability already; it just needs to express it in the right domain context.

Third, how much training data do I have? With a smaller dataset, LoRA's lower parameter count is actually an advantage — fewer parameters means less risk of overfitting. Full fine-tuning with 500 examples on a 7B model is a recipe for memorizing the training data.

Fourth, do I need to serve multiple task variants? If you're building a system where different users need different specialized versions of the model, LoRA adapters can be stored separately and swapped at inference time. This is much cheaper than maintaining multiple full model copies.

In most real-world domain adaptation scenarios, I'd default to LoRA. The quality difference versus full fine-tuning is small enough for most tasks that the operational advantages — lower memory requirements, faster training, easier experimentation, adapter composability — clearly favor it.

---

### Your fine-tuned model memorized training data verbatim instead of learning patterns. How do you fix overfitting?

Overfitting in fine-tuning usually shows up as training loss continuing to decrease while validation loss plateaus or goes up, and outputs that reproduce training examples too closely rather than generalizing. There are several levers to pull.

The most direct fix is to increase the diversity and quantity of your training data. Overfitting is fundamentally a capacity-vs-data problem: your model has more expressive capacity than it needs to fit your current dataset, so it memorizes rather than generalizes. If you can't get more real data, synthetic data generation is a practical path — use a stronger model to generate diverse variations of your existing examples, covering the same underlying tasks but with different phrasings and surface forms.

If data augmentation isn't feasible, reduce the number of training steps. The easiest intervention is early stopping — monitor validation loss and stop training when it stops improving, before the model has time to fully memorize the training set. One to two epochs is often enough for smaller datasets.

Reduce the model's effective capacity for this task. With LoRA, you can lower the rank — a smaller rank means fewer adapter parameters and less ability to memorize. You can also add LoRA dropout (a dropout applied to the adapter activations during training), which acts as a regularizer. For full fine-tuning, weight decay in the optimizer adds L2 regularization that penalizes the model for making large changes to any individual weight.

Finally, make sure your validation set is actually representative of your target distribution and doesn't contain the same examples as your training set. Sometimes "overfitting" is actually a data contamination problem — the model appears to memorize because the test set overlaps with training.

---

### Your fine-tuned LLM forgot its general capabilities after domain-specific fine-tuning. How do you fix catastrophic forgetting?

This is a classic symptom of fine-tuning too aggressively on a narrow dataset. The model's general representations got overwritten by the gradient updates from your domain data.

The most practical immediate fix is to mix general instruction-following data back into your training dataset. A 10–20% mixture of diverse, high-quality general examples — like a subset of an open instruction-tuning dataset — alongside your domain data trains the model to maintain both general capability and domain expertise simultaneously. The exact ratio depends on how much you care about preserving general capabilities versus maximizing domain performance, and you should tune it empirically on your eval set.

If you did full fine-tuning, consider switching to LoRA for future runs. Since LoRA freezes the base weights, the original general capabilities are structurally preserved. The adapter learns the domain-specific behavior on top without modifying the representations that general tasks depend on. This alone is often enough to prevent forgetting.

If you need to fix an already-trained model without starting over, you can do a second fine-tuning pass — this time on a blend of your domain data and general data — to try to recover the lost capabilities. This works reasonably well and is faster than retraining from scratch. Lower the learning rate further to avoid disturbing the domain adaptation you already achieved.

For future training runs, evaluate continuously. Don't just track domain task metrics — also track performance on a small benchmark of general capability questions throughout training. This makes forgetting visible in real time so you can stop training before the degradation becomes severe, rather than discovering it after deployment.

---

### Your RLHF preference data has low annotator agreement. How do you ensure data quality?

Low annotator agreement is a signal that something is wrong with either the annotation task or the annotators themselves, and you have to diagnose which before you can fix it.

Start by analyzing where the disagreements concentrate. If annotators agree on most examples but diverge on a specific category — say, they agree on factual quality but disagree on tone — the annotation guidelines are probably underspecified for that dimension. The fix is to add concrete examples and decision rules to the guidelines for the areas of divergence. Good annotation guidelines don't just say "prefer the more helpful response" — they define helpfulness operationally with examples of what counts and what doesn't.

Annotator calibration is the next step. Before any annotator contributes to the live pool, run them through a calibration set of examples that have gold-standard labels from a senior reviewer or a prior high-agreement round. Annotators who score below a threshold on calibration are retrained or removed. Periodic calibration throughout a project catches annotators who drift over time.

For structurally ambiguous comparisons — where two responses are genuinely close in quality — consider using a different elicitation format. Instead of binary better/worse judgments, collect scores on multiple dimensions (accuracy, helpfulness, safety, clarity) separately. This produces richer signal and often surfaces why annotators disagree — they might agree that Response A is more accurate but disagree about whether that trade-off is worth it given that Response B is more concise. Decomposing the judgment makes the disagreement productive rather than just noise.

Finally, filter out low-agreement examples from the training set entirely. A preference pair that annotators can't agree on doesn't contain clean signal for the reward model — it's ambiguous data that can hurt training. Using only high-agreement pairs means a smaller dataset but a cleaner one, and for reward model training, data cleanliness tends to matter more than volume.
