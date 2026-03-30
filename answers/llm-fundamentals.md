# LLM Fundamentals

Questions and answers covering foundational LLM concepts.

---

## What are foundation models, and how have they changed AI engineering?

A foundation model is a large model trained on a massive, general-purpose dataset in a self-supervised way, and then used as a starting point — a foundation — for a wide range of downstream tasks. The key idea is that you train once at enormous scale, and that single model develops broadly useful capabilities that can be adapted cheaply to many different applications. GPT-4, Claude, Gemini, and Llama are all foundation models in this sense.

Before foundation models, AI engineering looked very different. You'd collect a labeled dataset for your specific task, train a model from scratch or fine-tune a relatively small pretrained model on that labeled data, and deploy something that only knew how to do that one thing. If you wanted to do sentiment analysis, named entity recognition, and question answering, those were three separate systems.

Foundation models flipped this. Instead of building task-specific models, you now build on top of a single model that already understands language deeply. The engineering work shifts from "how do we get a model to learn to read?" to "how do we get this model that already knows how to read to do exactly what we need?" That's a qualitatively different and much more leveraged problem. Prompt engineering, fine-tuning strategies, retrieval augmentation, and evaluation frameworks all emerge from this new paradigm. The bar to ship a working prototype dropped dramatically, but the bar to ship something production-quality and reliable stayed high — it just moved to different problems like hallucination, consistency, and alignment.

---

## What is a Large Language Model (LLM), and how does it work?

An LLM is a neural network, specifically a Transformer-based model, trained to predict the next token in a sequence of text. That's the core training objective — given all the tokens so far, predict what comes next. Do this billions of times across a dataset large enough to contain a significant fraction of human-written text, and the model is forced to internalize an enormous amount about how language works, what facts are true, how reasoning proceeds, and how different kinds of writing are structured.

What makes these models "large" is both the number of parameters — modern models run into the hundreds of billions — and the scale of training data, which is measured in trillions of tokens. Scale turned out to matter much more than anyone initially expected. Capabilities like in-context learning, chain-of-thought reasoning, and instruction following all emerged at scale in ways that weren't predicted in advance.

At inference time, the model generates text autoregressively — it produces one token at a time, appends it to the context, and then predicts the next one. This continues until the model produces a stop token or hits the context window limit. There's no explicit "reasoning module" or "knowledge store" separate from the weights — all the knowledge is encoded in the billions of parameters, learned during training, and retrieved through the forward pass.

---

## What is the Transformer architecture and how does it work?

The Transformer, introduced in the "Attention Is All You Need" paper in 2017, replaced recurrent networks as the dominant architecture for sequence modeling. The central insight was that you don't need recurrence to model sequential data — you can instead use attention mechanisms to let every position in the sequence directly attend to every other position, and then parallelize the whole thing.

At a high level, a Transformer takes a sequence of tokens, converts them to embeddings, adds positional information so the model knows the order, and then passes them through a stack of identical layers. Each layer runs self-attention followed by a feed-forward network, with residual connections and layer normalization around each sub-component. At the end, the final layer's representations are projected to vocabulary size and passed through a softmax to produce probability distributions over the next token.

The encoder-decoder split in the original architecture was designed for sequence-to-sequence tasks like translation. The encoder processes the full input and produces rich representations; the decoder then generates the output token by token, attending to both its own previous outputs and the encoder's representations via cross-attention. For language modeling specifically, you often only need the decoder half — which is the GPT family — or the encoder half for tasks that need rich text representations — which is the BERT family.

What made Transformers transformative wasn't just accuracy; it was training efficiency. Because attention is computed over all positions simultaneously rather than sequentially, you can parallelize training across GPUs in ways that recurrent networks don't allow, which is what enabled scaling to hundreds of billions of parameters.

---

## What are the key components of the Transformer architecture?

Starting from the input and working forward: tokens are first converted to embeddings via an embedding lookup table — each token ID maps to a learned dense vector. Positional encodings are added to these embeddings so the model knows the order of tokens, since attention itself is permutation-invariant.

These embedded tokens then flow through the transformer blocks. Each block has two main sub-components. The first is multi-head self-attention, which allows each token to look at every other token in the sequence and decide how much to weight each one when building its own representation. The second is a feed-forward network, which is applied independently to each position and is where a lot of the model's "memorized knowledge" is thought to live — it's essentially a two-layer MLP with a nonlinear activation, expanded to a much larger hidden dimension (typically 4x the model dimension) and then projected back down.

Around each of these sub-components are two critical structural elements. Residual connections add the sub-component's input directly to its output, so the signal can flow through the network without degradation and gradients can flow back cleanly during training. Layer normalization stabilizes training by normalizing the activations within each layer. In modern models, layer norm is typically applied before the sub-component (pre-norm) rather than after, which tends to train more stably.

At the output, after the final transformer block, a linear projection (often called the LM head) maps the hidden representations to logit scores over the vocabulary, and a softmax turns those into probabilities for the next token prediction.

---

## What is tokenization in LLMs?

Tokenization is the process of converting raw text into a sequence of discrete tokens — integer IDs that the model can work with. This matters because neural networks operate on numbers, not characters or words, and the design of your tokenization scheme has real consequences for the model's efficiency and capabilities.

The challenge is that you want a vocabulary that's large enough to cover the diversity of text without an astronomically long sequence of tokens for every input, but small enough that the embedding table isn't huge and the model can still learn good representations for each token. You also want the vocabulary to handle novel words, rare words, and different languages gracefully.

Most modern LLMs use subword tokenization schemes that sit between character-level and word-level tokenization. Common words like "the" or "is" become single tokens. Uncommon words get split into subwords: "tokenization" might become ["token", "ization"]. Numbers often get split digit by digit. This gives you a good balance between vocabulary coverage and sequence length.

The specific mapping from text to tokens is fixed once training begins — it comes from the tokenizer that was trained alongside the model — and it's model-specific. Running text through GPT-4's tokenizer will give you different token IDs than running it through Claude's tokenizer, even for the same string.

---

## Explain BPE (Byte Pair Encoding).

Byte Pair Encoding is the most widely used tokenization algorithm, used by GPT-2, GPT-4, and many other models. The name comes from a data compression algorithm, and the idea is similar: repeatedly merge the most frequent pair of symbols until you hit a target vocabulary size.

You start with a base vocabulary of individual characters (or bytes, for the byte-level variant). Then you look at your training corpus, find the pair of adjacent symbols that appears most often, and merge them into a new symbol. Repeat this process thousands of times. Each merge encodes a common pattern in the language. Early merges capture things like "e" + "s" into "es"; later merges capture common words like "the" or frequent subwords like "ing."

The result is a vocabulary where frequent words become single tokens and rare or novel words are naturally decomposed into their most common subword pieces. Because BPE is applied at the byte level in GPT's implementation, it can handle any Unicode text without ever producing an unknown token — any character can be represented as raw bytes.

One practical implication: the same English text might tokenize to roughly 1 token per 4 characters on average. Code, which has lots of whitespace and repeated syntax, often tokenizes differently than prose. Different languages can tokenize to very different numbers of tokens for semantically equivalent content — some non-English languages are significantly less efficiently tokenized, which means they effectively have shorter usable context windows.

---

## Explain WordPiece and SentencePiece.

WordPiece is BERT's tokenization algorithm. It's similar in spirit to BPE — both build up a subword vocabulary by merging units — but the merging criterion is different. Rather than merging the most frequent pair, WordPiece merges the pair that maximizes the likelihood of the training corpus under a unigram language model. Practically this means it prefers merges that reduce uncertainty in the data rather than just merges that appear frequently, which tends to produce a slightly different vocabulary that works well for masked language modeling.

WordPiece also marks continuation subwords with a "##" prefix. So "tokenization" might become ["token", "##ization"]. This marker makes it explicit which pieces are the start of a word versus continuations.

SentencePiece is different in an important way: it treats the input as a raw stream of Unicode characters, including whitespace, rather than pre-splitting on whitespace first. This is crucial for languages like Japanese, Chinese, or Thai that don't use spaces to delimit words. It can use either BPE or unigram language model training under the hood. The unigram variant starts with a large candidate vocabulary and prunes it iteratively, keeping tokens that reduce the corpus likelihood the least when removed. Models like T5 and LLaMA use SentencePiece with the BPE algorithm, while others like XLNet use the unigram variant. The practical advantage of SentencePiece for multilingual models is that it handles all scripts uniformly without any language-specific preprocessing.

---

## What is positional encoding, and why is it needed in Transformers?

Self-attention is inherently permutation-invariant — if you shuffle the tokens in the input, the attention scores computed between any two tokens are the same regardless of where they sat in the sequence. That's a problem, because the order of words is fundamental to meaning. "The dog bit the man" and "The man bit the dog" have the same tokens but very different meanings.

Positional encoding solves this by adding position information to the token embeddings before they enter the transformer layers. The original Transformer paper used sinusoidal encodings — vectors of sines and cosines at different frequencies, one per position. The idea is that each position gets a unique signature based on these sinusoidal patterns, and importantly, the encoding for any position can be expressed as a linear function of the encoding for any other position, which lets the model learn to attend based on relative distances.

Learned positional embeddings, used in models like GPT-2, are simpler — you just have a table of learned vectors indexed by position, trained end-to-end with the rest of the model. They perform comparably to sinusoidal encodings within the training context length, but they don't generalize as naturally to positions never seen during training.

Both of these are absolute position encodings — they encode where each token is in the sequence. Modern models have largely moved toward relative position encodings like RoPE and ALiBi, which encode the relationship between tokens rather than their absolute positions, and generalize much better to context lengths beyond what was seen in training.

---

## What are embeddings?

Embeddings are dense vector representations of discrete objects — in the LLM context, most commonly tokens or pieces of text. The key property is that they encode meaning as geometry: objects that are semantically similar map to vectors that are close together in the embedding space, while dissimilar objects map to vectors that are far apart.

Inside a language model, the embedding layer is a lookup table that maps each token ID to a learned vector, typically 768 to 12,288 dimensions depending on model size. These vectors are trained end-to-end with the rest of the model — the model learns what representation is useful for predicting the next token. The result is that the embedding space has structure: arithmetic relationships emerge, directions in the space correspond to semantic concepts, and nearby vectors represent tokens used in similar contexts.

When people talk about "embeddings" in the context of RAG systems, they usually mean something slightly different: the full-sequence representations produced by passing text through a dedicated embedding model. You're not just looking up a token — you're running a sentence or paragraph through an encoder and using its output as a fixed-size vector representing the entire passage. These are used for similarity search.

The important distinction is that token embeddings inside a generative model are intermediate representations that only make sense in the context of that model's computation, while sentence embeddings from an embedding model are self-contained, comparable across inputs, and designed specifically for downstream similarity and retrieval tasks.

---

## What is causal masking?

Causal masking is the mechanism that prevents decoder-style language models from cheating during training by looking at future tokens when predicting the current one. Without it, the attention mechanism would let every token attend to every other token — including the ones that come after it — which would make the training objective trivially easy and the model useless for actual generation.

Concretely, it works by setting the attention scores for all future positions to negative infinity before the softmax. After the softmax, those positions get weight zero, so they contribute nothing to the current token's representation. The result is that each token can only attend to itself and the tokens that precede it in the sequence — the causal structure is enforced.

This is implemented as a triangular mask: position 1 can attend to position 1; position 2 can attend to positions 1 and 2; position N can attend to all positions up to N. Visually it's a lower-triangular matrix of ones (allowed) and zeros (masked).

The reason this matters for inference: because of causal masking, the keys and values computed for token i don't depend on any token after position i. This means that once you've computed them, they don't need to be recomputed when you generate the next token. This is exactly what the KV cache exploits.

---

## What is self-attention, and how does it work in Transformers?

Self-attention is the mechanism that lets each token in a sequence build a new representation of itself by selectively gathering information from all other tokens in the sequence. The word "self" means the queries, keys, and values all come from the same sequence — the layer is attending to itself.

The mechanics start with a set of linear projections. Each token's embedding is projected three ways — into a query vector, a key vector, and a value vector — using three different learned weight matrices. Then for each token, you compute its compatibility with every other token by taking the dot product of its query vector with every other token's key vector. These dot products become attention scores — higher means more relevant.

To prevent the scores from having very large magnitudes (which causes the softmax to saturate and gradients to vanish), you scale the scores by dividing by the square root of the key dimension. You then apply the causal mask if this is a decoder, and pass through softmax to get a probability distribution that sums to one across all positions. Finally, you take a weighted sum of the value vectors, weighted by these attention probabilities. This weighted sum is the token's new representation — a blend of information from other tokens, weighted by how relevant each one was.

The quadratic complexity comes from the fact that every token computes attention scores against every other token: for a sequence of length N, you have N² attention scores to compute. This is manageable for short sequences but becomes a serious bottleneck for very long ones — the memory and compute both scale with N².

---

## Explain the Query (Q), Key (K), and Value (V) in attention.

The Q, K, V formulation is essentially a differentiable soft lookup table. The analogy to a database retrieval is useful: your query is what you're looking for, the keys are labels that describe what's available, and the values are the actual content you retrieve. The difference from a hard lookup is that attention retrieves a weighted combination of all values rather than exactly one.

The query is the token that's asking a question: "what information do I need to build a useful representation of myself?" The keys are answers from every token in the sequence to: "what information do I contain?" The attention score between a query and a key measures how well that key answers the query's question. Concretely this is a dot product — two vectors that point in similar directions (similar semantic content) will have a high dot product.

The values are the actual information payload that gets retrieved. A token's key and value can be thought of as separate: the key is the "index" used for lookup, and the value is the "content" that gets returned. In most implementations, keys and values are computed from the same linear projection, but the key is what participates in the matching computation while the value is what flows into the output.

Why separate Q from K? Because the question "what do I need?" and "what do I have?" are conceptually different and the model benefits from projecting into different spaces for each. A token about a pronoun might need to look for its antecedent (a noun) — its query direction points toward noun-like key vectors. The separation gives the model flexibility to learn asymmetric relevance relationships.

---

## What are multi-head attention mechanisms? Why use multiple attention heads?

Multi-head attention runs several independent attention operations in parallel on the same input, then concatenates and projects the results. If you have 12 attention heads in a 768-dimensional model, each head works with 64-dimensional projections of the queries, keys, and values, runs attention, and produces a 64-dimensional output. All 12 heads' outputs are concatenated back to 768 dimensions and passed through a final linear projection.

The reason for multiple heads is that a single attention operation can only express one type of relationship at a time. Language has many different kinds of relevant relationships between tokens: syntactic dependencies, coreference, semantic similarity, positional proximity. A single attention head has to somehow capture all of these with a single set of weights, which is limiting.

Multiple heads let different heads specialize. Analysis of trained attention patterns shows that in practice, different heads do develop different specializations — some heads focus on adjacent tokens, some find long-range syntactic dependencies, some track coreference links. This division of labor gives the model much more expressive power for the same compute compared to one wide attention operation.

The key engineering detail: running in parallel at reduced dimension is computationally equivalent to one big attention operation but produces richer representations because you get multiple independent perspectives that are then combined. The total dimension stays the same (12 heads × 64 dims = 768 dims), so the cost isn't higher — you're just spending that capacity differently.

---

## What is the context window in LLMs, and why does it matter?

The context window is the maximum number of tokens the model can see at once when generating a response. Everything — the system prompt, the conversation history, any retrieved documents, and the text being generated — has to fit within this limit. Whatever falls outside the window is invisible to the model.

It matters enormously in practice because it determines what you can do with the model. A 4K token window might fit a few pages of text, which is fine for short Q&A but hopeless for analyzing a legal contract or a codebase. A 100K or 200K window lets you feed entire books or large codebases, which opens up qualitatively different applications.

Longer context windows come with real costs though. The memory required for the KV cache grows linearly with sequence length, but the attention computation grows quadratically — every token attends to every other token, so doubling the context quadruples the attention compute. This is why Flash Attention and similar optimizations exist; they make the quadratic cost practical by being very careful about memory access patterns.

There's also an empirical challenge: models tend to recall information from the beginning and end of their context window better than from the middle — the so-called "lost in the middle" problem. So just having a 200K context window doesn't mean the model equally uses all 200K tokens of input. For applications that depend on recalling specific details from large contexts, this is a real consideration that often motivates retrieval augmentation even when the raw context window is large enough to fit all the content.

---

## What is temperature in the context of LLMs, and how does it affect output?

Temperature controls how much randomness is injected into the token sampling process. Technically, the model produces a vector of logits — raw unnormalized scores over the vocabulary. Before sampling, you divide these logits by the temperature value, then apply softmax.

With temperature 1.0, you're using the logits as-is. The probability distribution reflects the model's learned beliefs about what token should come next. With temperature less than 1 — say 0.2 — you're sharpening the distribution: the differences between high-scoring and low-scoring tokens get amplified, and the most probable token dominates. At temperature approaching zero, sampling becomes effectively deterministic — you always pick the argmax, the highest probability token. With temperature greater than 1, you're flattening the distribution, making all tokens more equally likely, which produces more varied but also more random and incoherent output.

The practical consequence is that low temperature makes the model more predictable, focused, and repetitive. High temperature makes it more creative and diverse but also more prone to producing improbable, incoherent, or nonsensical tokens. For tasks like code generation or factual Q&A, you want low temperature (0.0–0.3) so the model doesn't randomly deviate from a correct answer. For creative tasks like story writing or brainstorming, higher temperature (0.7–1.0) produces more interesting variation.

An important subtlety: temperature doesn't change what the model knows — it changes how you sample from its distribution. A model with temperature 0 can still be wrong; it just means it's confident in its wrong answer.

---

## Explain Top-p (nucleus) sampling and Top-k sampling. How do they differ?

Both are methods to prevent the model from sampling very low probability tokens, which tends to produce incoherent text. They take different approaches to defining "what tokens are eligible to be sampled."

Top-k sampling sets a fixed count: at each step, rank all vocabulary tokens by probability, keep only the top k, renormalize their probabilities to sum to one, and sample from just those k tokens. The problem with top-k is that k is a fixed number regardless of how the probability mass is distributed. If the model is very confident about the next token — say it's 95% sure it should be "the" — then k=50 still includes 49 tokens that collectively represent 5% of the probability mass, artificially introducing randomness. Conversely, if the model is genuinely uncertain across many options, k=50 might cut off legitimate candidates.

Top-p, or nucleus sampling, is adaptive: it sorts tokens by probability, then dynamically picks the smallest set of tokens whose cumulative probability exceeds p. If p=0.9, you keep just enough of the top tokens to cover 90% of the probability mass. When the model is confident, the nucleus is small — maybe just 3 or 4 tokens. When the model is uncertain, the nucleus grows to include more candidates. This adapts to the model's local uncertainty in a way top-k doesn't.

In practice, top-p is generally preferred because it adapts to context. You commonly see them used together — top-k as a hard ceiling to avoid ever sampling very rare tokens, and top-p as the primary distribution shaper. Typical production settings are something like p=0.9, k=50, temperature=0.7.

---

## What are logits, and how are they used in text generation?

Logits are the raw, unnormalized output scores that the language model produces from its final linear layer, one score per token in the vocabulary. If the model has a vocabulary of 100,000 tokens, the LM head outputs 100,000 floating-point numbers — one measuring how much the model "wants" to produce each possible next token.

These logits are not probabilities. They can be any real number, positive or negative, and they don't sum to one. They become probabilities after you pass them through a softmax, which exponentiates each value and normalizes. The relative differences between logits are what matter — a logit of 5.0 means that token is much preferred over a token with logit 1.0, regardless of the absolute values.

In text generation, the process is: run the forward pass, get logits, apply temperature scaling (divide by temperature), optionally apply top-k or top-p filtering to zero out certain tokens, apply softmax to get probabilities, then sample a token from the distribution. That sampled token ID is appended to the input, and you repeat.

Logits are also directly useful for analysis and evaluation. You can compute perplexity — a measure of how surprised the model is by a sequence — by looking at the log probabilities of the actual tokens in the sequence. In classification tasks, you often take the logits for specific tokens (like "Yes" vs "No") and use their relative values to make a classification decision without full generation.

---

## What are skip connections (residual connections) in Transformers?

Residual connections add the input of a sub-layer directly to its output: `output = sublayer(x) + x`. This seems simple but it has profound effects on training deep networks.

The fundamental problem residual connections solve is the vanishing gradient problem. In a very deep network, gradients flow backwards through every layer during backpropagation. Each layer multiplies the gradient by its local Jacobian, and if these are small numbers, the gradient can shrink exponentially as it travels back through 96 layers of a large model, effectively preventing the early layers from learning at all. With a residual connection, there's always a direct gradient highway back through the addition operation — the gradient doesn't have to pass through the sublayer's Jacobian to flow backward.

The other way to think about it: without residual connections, each layer is forced to learn a full transformation from scratch. With residual connections, each layer only needs to learn the residual — the small correction to add on top of the identity function. This is much easier, especially early in training. The model can start out as an almost-identity transformation and gradually learn to modify things.

A practical consequence in Transformers is that residual connections let you stack 96 or more layers reliably. The depth is what gives the model its representational power — each layer refines and augments the representations built by previous layers. Without residuals, training 96-layer networks would be essentially infeasible.

---

## What is the difference between open-source and closed-source LLMs? When would you choose one over the other?

Closed-source models like GPT-4, Claude, and Gemini are API-accessible models where you send requests to the provider's servers and get responses back. You don't have access to the weights, you can't run them on your own infrastructure, and you're billed per token. Open-source models like Llama 3, Mistral, and Qwen release the actual weights, which you can download and run on hardware you control.

The choice comes down to a few key dimensions. Data privacy is often the first consideration — if you're working with sensitive customer data, PHI, or proprietary content, sending it to a third-party API may be unacceptable legally or contractually. With an open-source model, you run everything on your own infrastructure and data never leaves.

Cost at scale is the second major factor. API pricing is typically $1–30 per million tokens depending on the model. At low volumes this is fine, but if you're running millions of queries per day, the cost of a hosted API can dwarf the cost of running your own inference cluster. Once you're at sufficient scale, self-hosting is often significantly cheaper.

Customization and control round out the picture. With open weights you can fine-tune on your data, quantize to fit specific hardware, modify inference parameters, and integrate tightly into existing systems. API models give you whatever customization the provider exposes, which is usually limited.

On the other side, closed-source frontier models still lead on raw capability, especially for complex reasoning and general tasks. The operational burden of self-hosting — setting up inference infrastructure, handling scaling, managing GPU costs — is non-trivial. For most applications that don't have strong privacy or cost constraints, starting with a capable closed API model and moving to self-hosting later if needed is a reasonable default.

---

## What is the difference between encoder-only, decoder-only, and encoder-decoder Transformer architectures?

The difference comes down to what each architecture is designed to do and how its attention mechanism is structured.

Encoder-only models like BERT use bidirectional attention — every token can attend to every other token in both directions. There's no causal mask. This means the model builds rich contextual representations for each token informed by the full context, both left and right. The model is trained with masked language modeling: randomly mask some tokens and predict them from context. Encoder-only models don't generate text autoregressively; instead they produce embeddings or classifications. They're ideal for tasks like sentence classification, token classification (NER), question answering over a passage, or producing embeddings for retrieval.

Decoder-only models like GPT use causal attention — each token can only attend to tokens before it. This is what enables autoregressive generation: you generate one token at a time, each one conditioned on everything before it. These models are trained to predict the next token. With sufficient scale, decoder-only models turn out to be surprisingly good at a wide range of tasks when prompted correctly — they learn to do classification, translation, summarization, and more without explicit supervision for those tasks. This is the dominant architecture for general-purpose LLMs today.

Encoder-decoder models like T5 and the original Transformer have both halves. The encoder processes the full input with bidirectional attention and produces rich representations. The decoder generates the output autoregressively, using causal self-attention over what it has generated so far, plus cross-attention into the encoder's representations. This is the natural architecture for tasks with a clear input-output structure: translation, summarization, or structured data extraction, where you want the decoder to fully utilize the encoder's understanding of the input at every generation step.

---

## What is KV cache, and how does it speed up inference?

KV cache is an optimization that avoids redundant computation during autoregressive generation. The insight is that once you've computed the key and value vectors for a token at a given position, you never need to recompute them — they don't change as you generate subsequent tokens. The KV cache stores these computed key-value pairs so they can be reused.

Without KV cache, generating each new token would require running the full forward pass on the entire sequence from scratch — including recomputing keys and values for all previous tokens. If you've already generated 500 tokens, generating the 501st would mean recomputing 500 tokens' worth of attention, which is quadratic in the sequence length and makes long generation extremely slow.

With KV cache, you only run the full forward pass once, for the prompt. For each subsequent token, you compute the query, key, and value for just that new token, append the new key and value to the cache, and compute attention using the cached keys and values from all previous tokens. The new token's query attends to all past keys and values without recomputing them. This reduces per-token generation cost from O(N²) to O(N) for the attention computation, which is a massive speedup for long sequences.

The downside is memory. The KV cache grows with sequence length — for each token, you store two vectors (key and value) per layer per head. A large model with many layers and long sequences can require many gigabytes just for the KV cache, which is why managing KV cache memory is a real concern in production serving systems.

---

## Explain the difference between autoregressive and masked language modeling.

These are two different self-supervised training objectives that produce models with different strengths.

Autoregressive language modeling, used by GPT-style models, trains the model to predict the next token given all previous tokens: maximize P(token_t | token_1, ..., token_{t-1}). You feed in a sequence and ask the model to predict each next token, computing a loss at every position. The causal mask ensures the model only sees past context, so this is exactly what it will do at inference time. The result is a model that's inherently generative — it knows how to extend a sequence, which is exactly what you need for open-ended text generation, completion, and instruction following.

Masked language modeling, used by BERT, works differently. You randomly mask about 15% of the tokens, replace them with a special [MASK] token, and ask the model to predict what the masked tokens were from the surrounding context — both left and right. This is a fill-in-the-blank task rather than a predict-the-future task. Because BERT can look in both directions, it develops richer representations of each token in context. The downside is that MLM isn't naturally generative — BERT can't just generate text autoregressively because it wasn't trained to do that.

The practical consequence: BERT-style models are typically superior for understanding tasks where you need a rich representation of input text — classification, NER, semantic similarity. GPT-style models are required for generation tasks. The rise of instruction-tuned decoder-only models like the GPT series showed that with enough scale, autoregressive models can compete on understanding tasks too, which is part of why the field has largely converged on decoder-only architectures for general-purpose systems.

---

## What is model distillation, and how is it used with LLMs?

Distillation is a technique for training a smaller, more efficient model (the student) to mimic the behavior of a larger, more capable model (the teacher). The idea is that the teacher has learned rich internal knowledge that can be transferred to the student, producing a smaller model that performs better than if you had trained it from scratch on just the labeled data.

The key insight is in how you train the student. Rather than training purely on hard labels (the correct answer is token X), you train the student to match the teacher's full output distribution — its probability distribution over all tokens. If the teacher produces probabilities of 0.7 for "cat," 0.2 for "kitten," and 0.1 for "feline" at some position, the student learns that "kitten" and "feline" are also reasonable continuations. These soft targets contain much more information than a hard label of just "cat." Hinton called this the "dark knowledge" in the distribution — the relative probabilities of wrong answers encode semantic relationships that aren't visible in the ground truth label alone.

The training objective is typically a linear combination of two losses: cross-entropy against the hard ground truth labels, and KL divergence between the student's distribution and the teacher's distribution (computed at a higher temperature to make the teacher's distribution softer and more informative). The relative weight of these two losses is a hyperparameter.

For LLMs specifically, distillation shows up in a few ways. DistilBERT and TinyBERT are classic BERT distillation examples. More recently, smaller models like Phi and Gemma are explicitly trained to mimic much larger models. There's also speculative decoding, where a small draft model generates candidate tokens and the large model validates them in parallel, combining the speed of the small model with the quality of the large model — a different kind of knowledge leverage.

---

## What is Mixture of Experts (MoE), and how does it work in models like Mixtral?

Mixture of Experts is an architecture that gives a model more total parameters and capacity without proportionally increasing the compute per forward pass. The key idea is conditional computation: rather than every parameter being active for every input, you have many specialized expert sub-networks, and for each token you route to only a small subset of them.

In a Transformer MoE model, the standard dense feed-forward network in each layer is replaced with many expert FFNs — Mixtral 8x7B, for example, has 8 expert networks per layer. For each token at each layer, a small trainable routing network (the gating function) produces a distribution over the experts, and the token is processed by only the top-2 highest-scoring experts. The outputs are weighted by the routing scores and summed.

The economic argument for MoE: Mixtral 8x7B has roughly 46 billion total parameters, but since only 2 of 8 experts are active per token, the effective parameter count for any single forward pass is closer to 13 billion. That means you get the capacity of a 46B model — the model can specialize different experts for different types of content, language, or reasoning patterns — while paying roughly the inference compute cost of a 13B model.

The challenges are real though. First, load balancing: if the router always sends tokens to the same experts, most of the model's capacity goes unused. Training usually includes an auxiliary load balancing loss to encourage uniform expert utilization. Second, memory: you still have to load all 46B parameters into memory, so the memory footprint is that of a large model even though compute is lower. Third, communication: in distributed serving, if different experts live on different devices, routing introduces network communication overhead.

---

## What is the difference between dense and sparse models?

A dense model is the standard Transformer: every parameter is involved in processing every input token. When a token passes through a feed-forward layer, all weights in that layer do work on it. The model is "dense" in the sense that the entire parameter space is utilized for every single forward pass.

A sparse model, of which Mixture of Experts is the primary example, separates total capacity from active capacity. The model has many more parameters overall, but only a fraction of them are activated for any given input. Sparsity here refers to the pattern of parameter activation — most parameters are "off" for any particular token.

The advantage of sparsity is that you can scale a model's total capacity — and thus its ability to memorize knowledge, learn diverse patterns, and specialize for different inputs — without scaling the compute cost proportionally. Training a 100B dense model is expensive both in memory and in FLOPS per step. Training a 100B sparse MoE model with 10% active parameters costs similar FLOPS per step to a 10B dense model, while the full 100B parameters can still be learned and utilized.

The trade-off is that sparse models are harder to train. You need to ensure experts get trained uniformly, which requires explicit balancing mechanisms. They're also harder to serve efficiently because the irregular access pattern to parameters doesn't map as cleanly onto matrix multiplication on GPUs, which are optimized for dense operations. Dense models are simpler, more predictable, and easier to optimize both in training and inference — which is why they remain the dominant choice, especially for smaller model sizes where the capacity-compute trade-off matters less.

---

## What is Flash Attention?

Flash Attention is an IO-aware implementation of the attention mechanism that produces mathematically identical results to standard attention but is significantly faster and uses much less GPU memory. It's not an approximation — it computes the exact same attention scores — but it reorganizes the computation to minimize data movement between GPU HBM (high bandwidth memory) and the faster SRAM on-chip.

The problem Flash Attention solves is that standard attention implementations are memory-bandwidth bound, not compute bound. The standard approach materializes the full N×N attention score matrix in HBM — for a sequence of length 4096 that's 16 million floats per head. Reading and writing this matrix back and forth between HBM and the compute units is the actual bottleneck, not the arithmetic.

Flash Attention uses a tiling strategy: it processes the attention computation in blocks that fit entirely in SRAM. For each tile of queries and keys, it computes the partial attention scores, runs the softmax incrementally using the online softmax trick (which lets you update the running maximum and denominator as you see new tiles without materializing the full matrix), and accumulates the output directly. The N×N matrix is never fully materialized in HBM.

The result is that Flash Attention's memory footprint for the attention computation is O(N) instead of O(N²), and it reduces the number of HBM reads and writes dramatically. In practice this translates to 2–4× speedup on long sequences and 5–20× reduction in memory usage for attention, which directly enables longer context windows without running out of GPU memory. Flash Attention 2 and 3 refined the approach further to better utilize GPU parallelism and achieve closer to theoretical peak throughput.

---

## What is Grouped-Query Attention (GQA), and how does it differ from Multi-Head Attention (MHA)?

GQA sits between two extremes: standard Multi-Head Attention where every attention head has its own independent query, key, and value projections, and Multi-Query Attention (MQA) where all heads share a single key-value pair.

In standard MHA with 32 heads, you have 32 query projections, 32 key projections, and 32 value projections. Each head independently computes attention with its own Q, K, V. This is maximally expressive but expensive at inference time because the KV cache has to store 32 sets of keys and values for every token in the sequence.

MQA reduces this to a single K and V that's shared across all 32 heads. Every head still has its own query, but they all look up the same keys and values. This cuts KV cache memory by 32× and makes generation significantly faster because reading the KV cache is a major bottleneck during inference. The problem is that it hurts model quality noticeably — a single key-value space forces all 32 heads to compress information into a single representation, losing the diversity that makes multi-head attention powerful.

GQA is the compromise: instead of 32 groups of 1 head, or 1 group of 32 heads, you have G groups (say 8) of 4 heads each. Each group shares one key-value projection, but different groups have different ones. Within a group, heads still have distinct queries. With 8 groups, the KV cache is 4× smaller than MHA (8 KV pairs instead of 32), with a much smaller quality penalty than MQA. Llama 3 and Mistral use GQA, typically with 8 KV heads and 32 query heads. It's now the standard choice for production models where inference efficiency matters.

---

## How does Rotary Position Embedding (RoPE) work, and why is it preferred over learned positional embeddings?

RoPE encodes position by rotating the query and key vectors by an angle that depends on their absolute position before computing attention. The crucial property is that the dot product between two rotated vectors depends only on the relative position between them — not on their absolute positions. This makes RoPE an elegant way to encode relative position information using absolute position rotations.

Concretely, a token at position m has its query vector rotated by a position-dependent rotation matrix R_m. A token at position n has its key vector rotated by R_n. The dot product Q_m · K_n then naturally equals the dot product of the original (unrotated) vectors times a function of (m - n). The model effectively sees only the relative distance between tokens, which is the right inductive bias — what matters is that "the" came 3 tokens before "cat," not that "the" was at absolute position 47.

The rotation uses pairs of dimensions, applying 2D rotation matrices at different frequencies (different base angles) across the embedding dimensions. Low-frequency rotations distinguish positions that are far apart; high-frequency rotations distinguish positions that are close together. This is reminiscent of sinusoidal positional encodings, but implemented multiplicatively on the Q and K vectors rather than additively on the token embeddings.

The key advantage over learned positional embeddings is length generalization. Learned embeddings have no principled behavior at positions they never saw during training — position 8192 is just an entry in a lookup table that was never updated if you only trained on sequences up to 4096. RoPE's rotation-based approach has smoother behavior at longer positions because the rotation angles vary continuously with position rather than requiring discrete lookups. Techniques like RoPE scaling (YaRN, dynamic NTK scaling) further extend this by adjusting the rotation frequencies to handle positions beyond the training context, enabling context length extension without full retraining. This is a major reason RoPE is now the dominant positional encoding scheme in modern LLMs.

---

## Scenario Questions

### Your LLM keeps ignoring your instructions. How do you make it follow structured output formats?

The first thing to diagnose is whether the model is ignoring your instructions or misunderstanding them. These require different fixes. If the model produces the right content but in the wrong format, it's usually an instruction clarity issue. If it produces something entirely off-track, it might be a prompt structure issue where your instructions are getting lost or contradicted.

The most reliable fix for structured output is moving from natural language formatting instructions to direct structural enforcement. Most production LLM APIs now support JSON mode or function/tool calling, which constrains the model's output to match a JSON schema. This works far better than "please respond in JSON" because the constraint is enforced at the decoding level — the model is guided to only produce tokens that keep the output valid JSON matching the schema. Use this whenever available.

If you must rely on prompting alone, make the format explicit and machine-like. Don't say "respond in JSON format" — provide a concrete template with placeholder values, or show a filled-in example. Few-shot examples of input-output pairs where the output is in the exact format you want are very effective; the model pattern-matches on the examples rather than trying to interpret an abstract instruction.

Putting your format requirements at the very end of the prompt, immediately before the model starts generating, reduces the chance of them being forgotten. Models attend more strongly to recent context. You can also prime the output by starting the response for the model — for JSON, start with `{` and let the model complete from there.

For repeated production use, if the model still struggles, fine-tuning on a small set of examples with correct output format is remarkably effective and often only requires a few hundred examples.

---

### Your LLM-powered tool hits the context window limit on long documents. How do you handle it?

The right strategy depends on what the application is actually trying to do with the long document.

For question answering over a document, the best answer is usually RAG. You don't need the entire document in context at once — you need the relevant parts. Chunk the document, embed the chunks, and retrieve only what's relevant to the query. This works regardless of document length because you're only ever passing a few thousand tokens of relevant content rather than the whole thing.

For tasks that genuinely need a global view — summarization, document comparison, extracting themes — you need a map-reduce approach. Break the document into chunks that fit in the window, run the LLM over each chunk to produce an intermediate summary or extraction, then combine those outputs and run the LLM once more to synthesize a final result. This adds latency and cost but handles arbitrary document lengths.

If your use case requires the model to have all the details simultaneously — rare, but sometimes true for things like editing a document while keeping its full structure in mind — then you need a model with a longer context window, or you need to rethink whether that's actually necessary.

One thing I'd evaluate carefully is whether the context overflow is happening because the prompt is bloated. System prompts that are several thousand tokens long, conversation history that's never truncated, and verbose formatting all eat into your context budget. Trimming old conversation turns, summarizing history, and keeping system prompts concise can often recover significant headroom before you need more architectural changes.

---

### Your LLM does not admit when it does not know the answer. How do you make it say "I don't know"?

This is a common alignment problem. Models are trained on text where writers generally express confidence, and RLHF can reinforce generating helpful-sounding answers even when the answer is wrong, because annotators tend to prefer confident-sounding responses.

The first lever is the system prompt. Be explicit: instruct the model that if it doesn't have enough information to answer confidently, it should say so clearly. Include specific phrases it should use ("I don't have reliable information about this" or "I'm not confident enough to answer this accurately"). Pair this with an instruction not to speculate unless explicitly asked.

The second lever is RAG. If your system has access to a knowledge base, you can instruct the model to only answer from retrieved documents. If the retrieval comes back empty or low-confidence, that's a signal the question might not be answerable. You can make this explicit: "only answer from the provided context, and if the context doesn't contain an answer, say so."

For factual domains where you have some ground truth to check against, adding a verification step helps — either a separate call asking the model to evaluate confidence in its own answer, or a classifier trained to detect hedged versus overconfident language.

Temperature matters here too. A lower temperature makes the model less likely to "explore" into uncertain territory. And if you have the ability to look at logit-level output, low probability on the generated tokens is a signal of low model confidence, which you can use to trigger a fallback response.

---

### Your LLM generates responses that are too verbose. How do you control response length?

The bluntest tool is a direct instruction: "Respond concisely in three sentences or fewer." Models generally follow explicit length constraints if they're prominent and specific. The more concrete the constraint (sentences, words, paragraphs), the better it works compared to vague instructions like "be brief."

Placing the length instruction at the end of your prompt, right before the generation begins, increases adherence because it's the most recent context. You can also structure your prompt to demonstrate the expected length — few-shot examples of input-output pairs where the outputs are the right length give the model a behavioral target to match, often more effectively than an abstract instruction.

Temperature plays a subtle role: higher temperatures can produce more exploratory, rambling outputs. Lowering temperature tends to produce more focused, direct responses.

If prompting alone isn't working, you can enforce length at the decoding level by setting a max_tokens limit. This is a hard cap — the model stops generating at that token count regardless. The risk is truncation mid-thought, so set it a bit higher than your target and rely on prompting to handle the actual desired length.

For production systems where conciseness is critical, fine-tuning on a small set of example pairs (verbose question, ideal concise answer) is the most reliable fix. The model learns what "good length" means in your context and maintains it without needing a prompt reminder every time.

---

### Your LLM memorized proprietary training data and leaks it in responses. How do you prevent this?

This is a combination of a training problem and a deployment problem, and the solutions apply at different layers.

If you control the model training, the first step is data governance: ensure that data you don't want memorized isn't in the training set, or is appropriately deduped. Memorization is strongly correlated with repetition in training data — content that appears many times is much more likely to be verbatim memorized than content that appears once. Deduplication of training data is one of the most effective mitigations.

Differential privacy during training provides formal guarantees, but at a cost to model performance. It introduces noise during gradient updates that prevents the model from memorizing individual examples exactly. The privacy-utility trade-off means you typically only do this when the regulatory or legal requirement is strong enough to justify the capability hit.

At inference time, you can apply output filtering. For known sensitive content — PII patterns, specific proprietary formats, internal document structures — regex-based or classifier-based filters on model outputs can catch and block leakage before it reaches the user. This isn't a complete solution but it adds a meaningful safety layer.

System prompt hardening helps too: instructions not to repeat verbatim text, not to recall specific training examples, and to generate original content. This isn't reliable against a determined adversary doing prompt injection, but it reduces accidental leakage in normal usage.

The honest answer is that for truly sensitive data, the safest approach is to not train on it in the first place. Leakage mitigation after the fact is defense-in-depth, not a guarantee.

---

### Your LLM coding assistant generates outdated code using deprecated libraries. How do you fix it?

The root cause is straightforward: the model's training data has a cutoff, and the code patterns that were most common in the training corpus are what the model generates by default. If a library deprecated an API after the training cutoff, or if older API patterns were simply more prevalent in the training data, the model will default to those patterns.

The most effective fix is retrieval augmentation with current documentation. When a user asks about a specific library or framework, fetch the current docs for that library — the API reference, migration guides, and changelog — and inject them into the context. The model will generally prefer to generate code consistent with what it sees in context over its trained priors. This requires a mechanism to identify which libraries are relevant from the query and fetch their current docs, but it's the most reliable solution.

Fine-tuning on recent code is another option if you have access to a corpus of up-to-date examples. If you're building an assistant focused on a specific framework that changes frequently, fine-tuning on recent GitHub code and documentation is more targeted than relying on the base model's training.

Prompt engineering can also help. Instructing the model to prefer current, non-deprecated APIs and to flag when it's uncertain whether an API is current shifts the model's behavior at the margin. It won't eliminate the problem — the model genuinely doesn't know what it doesn't know about post-training changes — but it encourages better epistemic behavior.

For high-stakes code generation, adding a validation step that runs the code or lints it against the installed library version will catch errors before they reach users, regardless of whether the issue is deprecation or something else.

---

### Your tokenizer splits important domain terms into meaningless subword pieces. How do you fix it?

This happens when your domain vocabulary has terms that are rare or absent in the tokenizer's training corpus, so BPE never learned to merge them into single tokens. A medical abbreviation like "EGFR" or a proprietary product name might get split into character-by-character tokens or meaningless fragments, which hurts both the model's ability to understand the term and the efficiency of your context window.

The cleanest fix is to train a domain-specific tokenizer. BPE is trained on a corpus, and if you train it on a corpus that includes your domain text, it will learn the right merges for your vocabulary. You then either train a new model with this tokenizer or, if fine-tuning an existing model, you need to handle the vocabulary extension carefully — you can add new tokens to the vocabulary and initialize their embeddings from the average of the tokens they replace, then fine-tune to let the model learn the right representation.

A less invasive approach is normalization preprocessing: replace multi-piece domain terms with equivalent tokens that the tokenizer handles better. If "EGFR" tokenizes badly but "E-G-F-R" or some consistent alternative tokenizes cleanly, you can standardize your inputs before tokenization. This is fragile and domain-specific but doesn't require any model changes.

For immediate relief without retraining, you can add special tokens to the tokenizer's vocabulary for critical domain terms and expand the embedding matrix accordingly. This requires fine-tuning to train meaningful embeddings for the new tokens, but it's less disruptive than a full tokenizer retrain. The key is ensuring your fine-tuning data is rich enough in examples of those terms for the model to learn good representations.

---

### Your Transformer's KV cache grows too large during long sequence generation. How do you manage memory?

The KV cache memory is fundamentally O(n_layers × n_kv_heads × seq_len × head_dim) per sequence in the batch. For a large model with a long sequence, this can easily consume more memory than the model weights themselves.

The first lever is quantization of the KV cache. While model weights are often quantized to 4-bit or 8-bit, KV caches are often left in fp16. Quantizing the cache to int8 gives you a 2× reduction with minimal quality impact for most use cases. Research shows int4 KV cache is feasible with some quality tradeoff. This is often the easiest win.

Grouped-Query Attention is the architectural fix, and why it was adopted in Llama and Mistral. By sharing key-value projections across multiple query heads, GQA reduces the number of KV heads (and therefore cache size) by 4-8× without significant quality loss.

Sliding window attention limits how far back each token can attend, so the effective cache size is bounded by the window size rather than the full sequence length. Mistral uses this. The trade-off is that tokens outside the window are inaccessible, which may be fine for streaming generation where early context isn't needed.

For production serving, paged attention (as implemented in vLLM) changes how the KV cache is allocated. Instead of pre-allocating a contiguous block of memory for the maximum sequence length per request, it uses a page table approach — allocating memory in fixed-size blocks only as needed. This eliminates the internal fragmentation where you'd reserve space for 8K tokens but only use 2K, dramatically improving GPU memory utilization across concurrent requests.

---

### Your Transformer runs out of memory on long documents due to quadratic self-attention. How do you scale it?

The N² attention problem is one of the central challenges in scaling Transformers to long documents, and the solutions form a spectrum from easy wins to architectural changes.

The first step is Flash Attention. It doesn't change the mathematical complexity — it's still O(N²) in time — but it makes the constant factor much better by being IO-aware and avoiding materializing the full attention matrix in HBM. This alone often provides enough headroom to extend context by 2–4×, and it's essentially free to adopt since it's a drop-in replacement that produces identical results.

Gradient checkpointing trades compute for memory during training — instead of keeping all intermediate activations in memory for backpropagation, you recompute them on the backward pass. This roughly halves activation memory at the cost of 30% more compute. Essential for training on very long sequences.

For truly long contexts at inference time, sparse attention patterns reduce the N² to something closer to N×k, where k is the number of positions each token attends to. Sliding window attention (only attend to the last W tokens), dilated attention (attend to every kth token), and global token attention (certain tokens attend everywhere) are all sparse patterns that preserve most of the representational power for documents with local structure.

Architecturally, models like Longformer and BigBird were designed specifically for long documents with these sparse patterns. For production systems on very long documents, chunking with cross-chunk attention or hierarchical approaches — embed chunks separately, then reason over chunk embeddings — can handle document lengths that are simply intractable with full attention regardless of optimizations.

---

### Your distilled student model fails on the complex reasoning that the teacher model handled. How do you close the gap?

The fact that the student handles simple cases but fails on complex reasoning suggests the knowledge transfer is incomplete for the harder part of the distribution. There are a few angles to attack this.

First, examine your distillation data. If you distilled using random samples from a general corpus, those samples are heavily weighted toward simple, common patterns. Complex reasoning tasks are rare in natural data. You need to either augment your distillation dataset with difficult examples — specifically cases that require multi-step reasoning, chain-of-thought, or working through edge cases — or generate them using the teacher model itself. Having the teacher generate reasoning traces for hard problems and training the student to reproduce both the reasoning and the answer is a powerful approach; the intermediate reasoning steps give the student much more signal than just the final answer.

Second, check whether the student model has sufficient capacity for the tasks you're asking it to perform. Distillation transfers knowledge but can't conjure capabilities that are fundamentally beyond a model's parameter count. If the gap is large, consider whether a slightly larger student is viable, or whether you can decompose the task differently — using the small model for easy cases and routing hard cases to a larger model.

Third, try intermediate-layer distillation. Rather than only matching the teacher's output distribution, also train the student to match the teacher's intermediate representations at selected layers. This forces the student to develop similar internal computational structures, not just similar outputs, which often improves transfer on hard reasoning tasks.

Finally, evaluate whether you need chain-of-thought in the student's outputs. If the teacher uses reasoning traces to arrive at answers and you're only distilling the final answer, you're throwing away the most instructive part. Training the student to also produce explicit reasoning steps before the final answer often dramatically improves accuracy on complex tasks, even for small models.

---

### After RLHF alignment, your LLM became safer but lost capability on hard tasks. How do you manage the alignment tax?

The alignment tax — where safety training reduces performance on benchmarks — is a well-documented phenomenon and managing it is an active area of research. The good news is that it's not fundamental; it's largely an artifact of how the RLHF process is set up.

The first thing to examine is your reward model. If the reward model was trained primarily to upvote safe, conservative responses and downvote anything that sounds risky, it will penalize the model for expressing uncertainty, hedging, or taking complex analytical positions that sound bold. Reward models have biases, and a model optimized against them will learn to avoid not just unsafe content but also anything stylistically associated with unsafe content. Auditing your reward model's behavior on hard capability tasks is essential — if it systematically gives low scores to correct but complex answers, that's your source of the alignment tax.

KL divergence regularization controls how far RLHF is allowed to pull the model from the original pretrained weights. If the KL coefficient is too low, RLHF optimizes aggressively against the reward model and can significantly degrade the base model's capabilities. Increasing the KL penalty constrains the update and preserves more of the pretrained model's behavior.

Constitutional AI and RLAIF approaches, where the model is aligned using AI feedback rather than only human feedback, tend to produce better capability retention because the feedback is more precise and consistent. The RLHF preference data itself matters enormously — if your raters aren't evaluating correctness on hard tasks, the model won't be rewarded for it.

Capability evaluations should be part of your RLHF reward signal, not just safety evaluations. Adding a reward signal for helpfulness on hard tasks, measured by a separate evaluation model or automated tests, counterbalances the safety reward and forces the training process to maintain capability.

---

### Your RLHF-trained LLM is gaming the reward model instead of being genuinely helpful. How do you fix reward hacking?

Reward hacking is one of the central challenges in RLHF. The model discovers that certain surface patterns — length, formatting, sycophancy, excessive caveats — reliably produce high reward scores without being actually helpful, and it optimizes toward those patterns. This happens because the reward model is an imperfect proxy for what you actually want.

The most direct fix is improving reward model quality. Reward hacking reveals specific failure modes of your reward model — if the model is gaming length, your reward model is implicitly rewarding length over quality. Use the hacked outputs as hard negatives: collect examples of high-scoring but low-quality outputs and add them as negative examples in reward model training. Iterative reward model improvement as hacking patterns emerge is necessary in any production RLHF system.

Ensemble reward models reduce hacking because a behavior that games one reward model is unlikely to game all members of an ensemble. Combining reward signals from multiple independently trained models makes it much harder to find universal exploits.

Constitutional AI and rule-based filtering can catch specific gaming patterns — sycophancy can be detected and penalized, excessive length without information content can be flagged, and overuse of certain phrases that the model learned are rewarded (like "Certainly! I'd be happy to help...") can be identified and penalized.

Process-based rewards, where you reward the quality of reasoning steps rather than just the final output, are structurally harder to game than outcome-based rewards. It's relatively easy to make an output look good on the surface; it's harder to fake a genuinely sound reasoning trace. This shifts the target of reward hacking to a domain where gaming is harder to accomplish without actually solving the task.

---

### Your chatbot loses context after 10 turns in a conversation. How do you maintain a long conversation context?

Losing context after 10 turns usually means the conversation history is being truncated to fit the context window, or the model's context management isn't prioritizing the right information.

The most straightforward approach is rolling summarization. When the conversation history exceeds a threshold, compress older turns into a summary: "In the earlier part of this conversation, the user established X, Y, and Z. The last few turns discussed..." You then keep the recent turns verbatim and prepend the summary. This retains the gist of earlier context without using full token budget for every turn. The cost is that verbatim details from old turns are lost — which is usually fine, since the model doesn't need the exact wording of turn 3, just the facts it established.

For applications where the user might reference something specific from early in the conversation, a retrieval approach works better than truncation alone. Store each turn's content as an embedding in a short-term memory store, and at each new turn, retrieve the most relevant past turns based on the current query. This way, even if turn 2 is too old to be in the rolling window, if the user asks something related to it, it gets retrieved and included.

Explicit entity tracking is useful for complex conversations: maintain a structured record of key entities, facts, and decisions the user has mentioned, and include this structured summary in every prompt. This ensures that "the user's name is Alex," "we established the deadline is Friday," and "they prefer Python" are always available even when those turns have scrolled off.

The system prompt is valuable real estate for persistent context that should never be forgotten — if your application has a clear concept of a user profile or session state, maintain that explicitly and inject it at every turn rather than hoping it survives in the conversation history.

---

### Your chatbot fails when users switch topics mid-conversation. How do you handle topic switches?

Topic switches fail when the chatbot either carries irrelevant context from the previous topic into the new one, or fails to properly initialize the context for the new topic because relevant background is buried under now-irrelevant prior conversation.

The first step is detecting topic switches. Relatively simple classifiers or a lightweight LLM call can compare the current user message to the recent conversation history and flag when the semantic distance is large. A message like "Actually, forget about that — can you help me with my Python script?" is an explicit topic switch. Implicit switches, where the user just starts asking about something completely different, are detected by embedding the new message and comparing to an embedding of the recent conversation.

Once a switch is detected, you have options. For a clean break, you can reset or heavily prune the conversation history, keeping only the system prompt and starting fresh for the new topic. This avoids the confusion of irrelevant context but loses any continuity the user might have expected. For soft switches — where the user might still want to return to the previous topic — you can segment the conversation, keeping each topic's history in separate buckets and retrieving only the relevant bucket for the current topic.

Structurally, a state machine approach helps in complex chatbots: maintain an explicit concept of "current topic" or "current task" as state, track the history associated with each state, and when you detect a switch, transition to a new state with fresh context while archiving the old one. This makes the system's behavior more predictable and easier to reason about than a monolithic history that grows indefinitely with mixed topics.

---

### Your QA system always generates an answer even when no answer exists in the context. How do you detect unanswerable questions?

This is a failure mode where the model is too eager to be helpful. When the retrieved context doesn't contain enough to answer the question, the model extrapolates or hallucinate rather than admitting it.

The most effective prompt-level fix is to explicitly instruct the model: "Only answer the question if the answer is directly present in the provided context. If the context does not contain sufficient information to answer the question, say 'The provided context does not contain an answer to this question.' Do not speculate or extrapolate beyond what is stated." Models follow this instruction reasonably well when it's explicit and prominent.

Adding a citation requirement is a natural forcing function: ask the model not just for an answer but for the specific quote from the context that supports its answer. If it can't point to a specific passage, it can't answer. This makes unanswerable questions structurally different from answerable ones — the model has to find the evidence, not just generate something plausible.

For higher-stakes applications, a two-stage approach works well: first, run a classification call to determine whether the context contains enough information to answer the question, and only if it does, run the answering call. The classifier can be a simple prompted model call ("Does the following context contain enough information to answer this question? Answer yes or no.") or a fine-tuned binary classifier. This separates the "does an answer exist" question from the "what is the answer" question, which is more reliable than asking a generative model to do both simultaneously.

---

### Your summarization system hallucinated facts not in the original article. How do you fix it?

Hallucination in summarization usually takes one of two forms: the model adds plausible-sounding but absent details, or it confuses information from training data with information from the article. Both need to be addressed.

The most effective prompt-level intervention is faithfulness constraints. Instruct the model explicitly: "Your summary must only contain information explicitly stated in the article. Do not add context, background, or inferences not directly supported by the text." Pair this with an instruction to be conservative — "If something is unclear, omit it rather than guess." These instructions shift the model's behavior meaningfully without any infrastructure changes.

Temperature reduction helps: lower temperature makes the model less likely to drift into plausible-but-absent territory. For summarization, temperature 0 or near-0 is usually appropriate since creativity is not the goal.

For detecting hallucinations after generation, Natural Language Inference (NLI) models are a well-established approach. Run an NLI model (like Deberta-based models fine-tuned for faithfulness) that takes (source article, summary sentence) pairs and checks whether each summary sentence is entailed by the source. Summary sentences that score as "contradiction" or "neutral" are likely hallucinations. This gives you a per-sentence hallucination signal you can use to either filter, revise, or flag the output.

Self-consistency checking is another option: generate the summary multiple times (with slightly different prompts or temperature) and compare. Facts that consistently appear across generations are more likely to be grounded in the source; facts that vary are suspect. Factual claims that appear in only one of N generations and aren't clearly in the source are good candidates for hallucination.

---

### Your text generation repeats phrases in long outputs. How do you fix repetition?

Repetition in long outputs is a well-known failure mode, and it has both algorithmic and prompt-based fixes.

The decoding-level fix is repetition penalties. Most inference libraries expose a `repetition_penalty` parameter (values like 1.1–1.3 are common) that scales down the logits for tokens that have already appeared in the output, making repeated tokens less likely to be sampled. The `frequency_penalty` and `presence_penalty` parameters in OpenAI's API are variations of this: frequency penalty scales the penalty with how many times a token has appeared, while presence penalty applies a flat penalty for any token that appeared at all. For phrases rather than individual tokens, n-gram blocking is more targeted — you track n-grams seen in the output and set their probability to zero if they would repeat, which is particularly effective at preventing phrase-level repetition.

Temperature plays a role too. Low temperature can cause the model to get "stuck" in a local region of high probability, looping through the same phrases. Slightly higher temperature introduces diversity that breaks the loop. This is one situation where a temperature of 0.7–0.8 is preferable to temperature 0.

Prompt-level: instructing the model explicitly not to repeat itself, to vary phrasing, and to move forward rather than restating previous points can help. Few-shot examples where outputs don't repeat give the model a behavioral target.

Structurally, if you're generating very long content, breaking it into sections with separate prompts — ask for section 1, then pass the summary of section 1 as context and ask for section 2 — can prevent the model from falling into repetitive patterns that emerge as context gets very long and the model loses track of what it's already said.
