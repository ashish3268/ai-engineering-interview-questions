# Vector Databases and Embeddings

Questions and answers covering embeddings, vector search, indexing, and production considerations.

---

## What are embeddings in the context of AI engineering?

An embedding is a fixed-length vector of floating-point numbers that represents some piece of data — usually text, but also images, audio, or even structured records — in a continuous mathematical space. The defining property of a good embedding is that semantically or conceptually similar items end up as vectors that are close together in that space, while dissimilar items end up far apart.

The reason this is powerful is that it converts the fuzzy, qualitative concept of "similarity" into something you can compute precisely. Instead of asking "is this sentence related to that sentence?" — which is a hard linguistic question — you can just calculate the distance between two vectors, which is pure arithmetic. This is what enables semantic search, recommendation systems, duplicate detection, clustering, and a dozen other applications to work at scale.

What's important to understand is that the geometry of the embedding space encodes meaning. Directions in the space can correspond to concepts. Vector arithmetic can sometimes capture semantic relationships — the classic example is that if you take the vector for "king," subtract "man," and add "woman," you land close to "queen." That's not magic; it's a consequence of the model learning which contexts words appear in and encoding those distributional statistics into geometry.

---

## How do embedding models convert text to vectors?

Most modern embedding models are built on Transformer encoder architectures — the same underlying design as BERT. When you pass a piece of text through one of these models, it first tokenizes the input into subword tokens and adds positional encodings so the model knows the order of the words. Those tokens then flow through multiple layers of self-attention, where each token attends to every other token in the input and aggregates information from its context. By the final layer, each token's representation has been enriched by the full surrounding context.

The challenge is that you need a single vector for the entire input, not one vector per token. The standard approaches are to either take the representation of a special `[CLS]` token that was prepended to the input — which was originally trained for classification tasks and learns to summarize the whole sequence — or to mean-pool the final hidden states across all tokens, averaging their representations. Mean-pooling tends to work slightly better in practice for retrieval tasks.

The model is trained with a contrastive objective: pairs of semantically similar texts are pushed together in the embedding space, while dissimilar pairs are pushed apart. This is what gives the space its useful geometry. After training, the model generalizes this structure to new inputs it's never seen before, which is why you can embed novel documents and still get meaningful similarity comparisons.

---

## What is the difference between sparse and dense embeddings?

This is a fundamental distinction in information retrieval with real practical consequences.

Dense embeddings are what most people mean when they say "embeddings" today — the neural network-produced vectors we've been discussing, where every dimension carries some learned representation of meaning. A typical dense embedding might be 768 or 1536 dimensions, and nearly all of those values are non-zero. They capture semantic meaning rather than surface-level word matching, so "car" and "automobile" will have very similar dense embeddings.

Sparse embeddings take the opposite approach. They represent text using a very high-dimensional vector — typically in the tens of thousands of dimensions, one per vocabulary term — where most values are zero and only a small number are non-zero. Traditional BM25 and TF-IDF are the canonical sparse representations. BM25 assigns a score to each term in a document based on term frequency, inverse document frequency, and document length normalization, and those scores become the vector values. The resulting vectors are extremely sparse — a document with 200 unique words might have 200 non-zero dimensions out of a vocabulary of 50,000.

When to use which comes down to what you're trying to match. Sparse representations excel at exact or near-exact term matching, which makes them better for keyword-heavy queries, domain-specific jargon, product codes, or any case where the exact wording matters. If a user searches for "SEC 10-K filing," BM25 will reliably find documents that contain those exact terms. Dense embeddings, on the other hand, excel at semantic understanding — they'll retrieve documents about "annual financial reports" even if the exact phrase "10-K" never appears. The best production systems often use hybrid search that combines both signals, since they're complementary: dense handles paraphrase and concept matching while sparse handles vocabulary precision.

There's also a newer category called "learned sparse" embeddings, where models like SPLADE train neural networks to produce sparse representations. These get some of the semantic generalization of dense models while preserving the computational advantages of sparse vectors.

---

## Explain cosine similarity, dot product, and Euclidean distance for vector search.

These three metrics each measure something slightly different, and choosing the wrong one can genuinely hurt your search quality.

Cosine similarity measures the angle between two vectors. It's computed as the dot product of the two vectors divided by the product of their magnitudes — which normalizes out the length of each vector and keeps only the directional relationship. The result is always between -1 and 1, where 1 means the vectors point in exactly the same direction. The key insight is that cosine similarity is magnitude-invariant: a short document and a long document about the same topic will have similar cosine similarity to a query even though their raw vector magnitudes might differ substantially. This makes it the right choice when you care about meaning but not quantity or intensity.

The dot product is just the sum of the element-wise products of two vectors. It's similar to cosine similarity but without the normalization, so it's sensitive to the magnitude of both vectors. If two vectors are magnitude-normalized — each vector has length 1 — then dot product and cosine similarity are mathematically identical, which is why many systems pre-normalize embeddings at index time and then use dot product at query time. The advantage is speed: dot product is slightly cheaper to compute. Most modern embedding models produce normalized vectors by default, so in practice dot product is the right choice for those.

Euclidean distance measures the straight-line distance between two points in the vector space. It's the square root of the sum of squared differences across all dimensions. Unlike cosine similarity, it is sensitive to magnitude, so a document vector that's twice as long in all dimensions would appear to be "farther" from a query even if it's semantically identical. For this reason, Euclidean distance tends to work best when the magnitude of the vector actually carries meaning, as it does in certain geometric applications. For most embedding retrieval tasks, cosine or dot product will outperform it.

The practical rule of thumb: if your embedding model normalizes vectors (most do), use dot product. If you're uncertain, use cosine similarity, as it's robust to magnitude variation. Use Euclidean distance only if you have a specific reason to believe magnitude is semantically meaningful in your space.

---

## What is a vector database, and how does it differ from a traditional database?

A vector database is purpose-built for storing and querying high-dimensional vectors efficiently. The core operation it's optimized for is approximate nearest neighbor (ANN) search — given a query vector, find the K vectors in the database that are most similar to it. Systems like Pinecone, Weaviate, Qdrant, and Milvus are designed around this operation at their core.

The key word is "approximate." Finding the exact nearest neighbor in a high-dimensional space requires comparing your query to every single stored vector, which is called a linear scan or exact search. At millions or billions of vectors, that's completely impractical. Vector databases use indexing structures specifically designed to make this tractable at scale by trading a small amount of recall accuracy for massive speed gains.

The most common of these is HNSW — Hierarchical Navigable Small World graphs. HNSW builds a multi-layer graph structure where higher layers contain fewer, longer-range connections and lower layers have dense local connections. At query time, it navigates from the top layer down to the bottom, greedily following edges toward the nearest neighbor. This gives you logarithmic query complexity and tends to achieve very high recall with low latency. Another common approach is IVF — Inverted File Index — which clusters the vectors into cells at index time and at query time only searches the most relevant cells rather than all of them, similar in spirit to partitioning.

Traditional databases like Postgres are built around B-tree indexes, which work extremely well for low-dimensional scalar values and exact match or range queries. But B-trees fundamentally cannot handle high-dimensional data efficiently — the "curse of dimensionality" means that in very high dimensions, everything becomes approximately equidistant from everything else, and tree-based partitioning schemes lose their ability to prune search space. You can technically do vector search in Postgres with the `pgvector` extension, and for small datasets it works fine, but as you scale past a few million vectors you hit performance ceilings that a dedicated vector database handles much more gracefully. Additionally, vector databases typically store the original payload alongside the vector, support metadata filtering, and expose all the configuration knobs for the ANN algorithm — things like the number of neighbors per node in HNSW or the number of probe cells in IVF — that you'd want to tune in production.

---

## How do you choose the right embedding model for your use case?

Start with the MTEB leaderboard, which is the most comprehensive public benchmark for embedding models. It evaluates models across multiple retrieval tasks and lets you filter by language and task type. This gives you an evidence-based starting point rather than relying on marketing claims.

Beyond the benchmark, there are several practical dimensions to evaluate. The most important is domain fit. General-purpose models trained on Common Crawl and Wikipedia work well for general text but can struggle with specialized vocabulary in medicine, law, finance, or engineering. If a user searches for a term like "myocardial infarction" and your documents use "heart attack," a general model might still connect them through broad context, but a model fine-tuned on medical literature will do it more reliably. Evaluate this by hand-curating a set of domain-specific query-document pairs and measuring how well each model retrieves the right documents.

Dimensionality matters for cost and latency. A 3072-dimension model will be more expensive to store and slower to search than a 384-dimension model. Models like OpenAI's `text-embedding-3-small` introduced the ability to truncate to smaller dimensions with graceful quality degradation, which is a useful flexibility to have. For many applications, 768 or 1024 dimensions hit a practical sweet spot.

Make sure your chunk sizes fit within the model's context window. Many older or smaller models cap out at 512 tokens, and text beyond that is silently truncated. If your typical document chunk is 700 tokens, you'll lose a significant portion of every embedding with such a model.

Finally, consider whether you need a hosted API versus a self-hosted model. API models like OpenAI's embeddings are zero-ops but have ongoing per-token costs and add a network dependency. Self-hosted models via Hugging Face have upfront compute costs but give you full control, lower marginal cost at scale, and keep your data on-premises if that's a privacy requirement.

---

## What is embedding dimensionality, and how does it affect performance and cost?

Dimensionality is the length of the embedding vector — the number of floating-point numbers used to represent each piece of text. Common dimensions are 384, 768, 1024, 1536, and 3072.

In general, higher dimensionality allows the model to encode finer-grained distinctions between concepts. With only 64 dimensions, you have 64 "axes" of meaning to work with, and the space can get crowded — items that are conceptually different might end up close together simply because there isn't room to separate them. With 1536 dimensions, the model has far more geometric degrees of freedom to place similar things together and different things apart.

But there's an important counterforce called the curse of dimensionality. As the number of dimensions grows, the volume of the space grows exponentially. In very high dimensions, the distance between any two randomly chosen points becomes nearly the same — everything is approximately equidistant from everything else. This means that similarity comparisons become less discriminative. The useful information gets diluted across too many dimensions, and the signal-to-noise ratio of the distance calculations degrades. In practice, this is why going from 1536 to 3072 dimensions doesn't double your retrieval quality — returns diminish quickly past a certain point.

The cost side is straightforward. Each dimension is stored as a float32 (4 bytes), so a 1536-dimension embedding takes 6 KB, and a collection of 10 million such embeddings takes about 60 GB of memory. ANN index structures like HNSW also scale with dimensionality, so search latency and memory overhead both increase. Quantization — which we'll discuss separately — is one way to claw back memory without sacrificing dimensionality, but the raw cost of high-dimensional storage is real.

The practical guidance is to benchmark quality at different dimensionality levels for your specific use case before just picking the highest available. Many tasks see the vast majority of their quality improvement in the first 512 or 768 dimensions, and paying for 3072 gives only marginal gains.

---

## How do you handle embedding drift when the embedding model is updated?

Embedding drift is the situation where you have vectors in production generated by one model, and now you want to use a different model — whether because a better model was released, a model is being deprecated, or you've fine-tuned your own. The problem is that embeddings from different models are not comparable. They live in completely different mathematical spaces. A query embedded with model B will produce nonsense results against an index built with model A because you're comparing apples to oranges.

The most important rule is: never mix embeddings from different models in the same index. Even a minor version update to an embedding model can change the geometry of the space enough to significantly degrade retrieval quality. If you update the model used to embed queries but not the one used to embed documents, or vice versa, your search quality will crater.

The standard remediation is a full re-index. You embed all of your documents from scratch using the new model and rebuild the vector index. For large document collections, this can be expensive and slow, so you need a migration strategy. A common approach is to build the new index in parallel — keep serving search on the old index while you're re-embedding in the background. Once the new index is built and you've validated its quality, you cut over. This blue-green pattern keeps downtime to zero and gives you a rollback path if the new index turns out to be worse.

To detect drift, you should monitor retrieval quality metrics continuously. Track things like average cosine similarity of returned results, click-through rate if you have user feedback, or the recall of a held-out evaluation set where you know the right answers. A sudden drop in any of these after a model update is the signal that drift has occurred. If you're using a hosted embedding API, it's worth pinning to a specific model version in your API calls rather than always using "latest" — this prevents surprise updates from silently invalidating your index.

For very large document sets where full re-indexing is prohibitively slow, there are tricks like projecting between embedding spaces using a learned linear transformation, though these tend to recover some but not all of the quality you'd get from a fresh re-index.

---

## What are multi-modal embeddings, and how are they generated?

Multi-modal embeddings place different types of data — text and images being the most common — into a shared vector space, so that you can compare and retrieve across modalities. The landmark example is CLIP (Contrastive Language-Image Pretraining) from OpenAI, released in 2021, which showed that you can train a model where a photo of a dog and the sentence "a dog playing in the grass" end up as nearby vectors even though one is an image and the other is text.

The way this works is by training two separate encoder networks — one for each modality — jointly with a contrastive objective. You feed in millions of image-caption pairs from the internet and train the image encoder and text encoder to produce vectors that are close together when the image and text describe the same thing, and far apart when they don't. The contrastive loss — typically InfoNCE — pushes matched pairs together and pushes mismatched pairs within the same training batch apart. Because both encoders are trained jointly against the same objective, they learn to project into the same shared latent space where cross-modal comparisons are meaningful.

This enables some very powerful retrieval scenarios. You can embed all your images and store them in a vector database. Then at query time, you embed a text query — "sunset over mountains" — and retrieve the images whose vectors are nearest to it. No manual tagging or labeling of images is required. You can also go the other direction: embed a query image and retrieve semantically related text documents. Models like CLIP, BLIP-2, and ImageBind extend this further to audio, video, and depth data.

The practical catch is that the shared embedding space is a compromise — the encoders have to make trade-offs to align across modalities, and each modality tends to be embedded somewhat less richly than a specialized unimodal model would achieve. For pure text retrieval, a text-only embedding model will generally outperform CLIP's text encoder. But for cross-modal retrieval, CLIP-style joint spaces are the right tool.

---

## How do you index and query multi-tenant data in a vector database?

Multi-tenancy in vector search is a genuinely tricky problem, and the right approach depends on the scale and isolation requirements of your application.

The first option is separate collections or indexes per tenant. Each customer gets their own vector index. This gives the strongest isolation — there's zero risk of tenant A's data leaking into tenant B's search results, and you can tune index parameters or apply different embedding models per tenant. The downside is operational complexity. If you have 10,000 tenants, you have 10,000 indexes to manage, monitor, and scale. Many vector databases have limits on the number of collections, and the overhead of many small, sparsely populated indexes is wasteful.

The second option is a shared index with metadata filtering. All tenants share a single index, and every vector is stored with a tenant ID as metadata. At query time, you add a pre-filter or post-filter that restricts results to the requesting tenant's ID. This is much simpler operationally — one index to manage — but it comes with trade-offs. Post-filtering (filtering after ANN search) can hurt recall: if you retrieve the top 100 nearest neighbors and then filter for tenant ID, you might end up with far fewer than 100 results because most of the candidates belong to other tenants. Pre-filtering (filtering before or during ANN search) is better for recall but harder to implement efficiently — not all vector databases support it well, and it can slow down the search since the ANN algorithm can't freely explore the graph.

In practice, many systems use a middle ground: namespace-based partitioning within a shared cluster. Qdrant, Pinecone, and Weaviate all have variations on this where you can logically partition data at a namespace or collection level without the full overhead of completely separate infrastructure. This gives decent isolation and is operationally tractable.

The right choice usually comes down to tenant count and data volume per tenant. A small number of large enterprise tenants argues for separate collections. A large number of small tenants with similar data volumes argues for a shared index with metadata filtering, being careful about the recall implications of filtering.

---

## What is quantization of embeddings, and how does it reduce storage costs?

Quantization is the process of representing embedding values with fewer bits than the standard float32 (4 bytes per dimension), trading a small amount of precision for substantial memory and speed savings.

The most straightforward form is scalar quantization, where you reduce float32 (32 bits) to float16 (16 bits) or int8 (8 bits). With float16, you immediately cut storage in half with essentially negligible quality loss — the values are represented with less precision, but the similarity computations still work almost identically. Going to int8 requires mapping the continuous range of values in each dimension to 256 discrete integers, which introduces more rounding error, but modern quantization techniques calibrate the range carefully and the quality hit is usually only 1-3% degradation in retrieval recall. For most applications, that's an acceptable trade-off for 4x memory reduction.

Product quantization (PQ) goes further. It divides each high-dimensional vector into several subvectors — say, 32 subvectors of 48 dimensions each for a 1536-dimension embedding — and then clusters each subgroup independently using k-means, with a codebook of 256 centroids per group. Each subvector is then replaced by its nearest centroid's index, which is just an 8-bit integer. So instead of storing 1536 floats (6 KB), you store 32 bytes. That's a 192x compression ratio. The cost is that approximate distance computations now involve table lookups into the codebooks, which introduces error, and recall can drop meaningfully. PQ is typically combined with IVF — the IVFPQ index — where IVF handles coarse partitioning and PQ handles compressed storage within each partition.

Binary quantization is even more extreme — it maps each dimension to a single bit based on whether the value is positive or negative. You can compare vectors with extremely fast bitwise operations, and the compression is 32x versus float32. This works surprisingly well for high-dimensional vectors from models that produce normalized values, because the sign of each dimension captures a lot of the directional information.

The general principle is that there's a memory-recall curve, and you choose where to sit on it based on your application's requirements. If you have strict latency requirements and can afford the memory, use float32. If memory is the bottleneck, scalar quantization to int8 is almost always safe. If you need the most aggressive compression possible, PQ is the tool, but test recall carefully against your specific data.

---

## How do you benchmark and evaluate embedding model quality?

The standard industry benchmark is MTEB — the Massive Text Embedding Benchmark — which evaluates models across 56 datasets and 8 task types including retrieval, clustering, classification, and semantic textual similarity. The retrieval tasks are most directly relevant for RAG and search applications. MTEB gives you a fair, apples-to-apples comparison across models because they're all evaluated on the same held-out datasets with the same metrics, typically nDCG@10 for retrieval.

That said, MTEB results don't automatically transfer to your domain. The benchmark datasets are general English text, and a model that ranks highly on MTEB might still underperform in a specialized domain with different vocabulary and writing style. This is why you should always follow up with domain-specific evaluation.

Building a domain evaluation set is straightforward in principle: take a sample of your actual documents, have subject matter experts write realistic queries for which they know the ground-truth relevant documents, then measure retrieval recall and precision at various K values (recall@1, recall@5, recall@10 are common). MRR (Mean Reciprocal Rank) is another useful metric that captures how highly the first correct answer is ranked. If you don't have experts available, you can use an LLM to generate question-answer pairs from your documents and treat those as your evaluation set — it's not perfect, but it's fast and catches major quality differences between models.

In production, you want monitoring signals as a proxy for quality over time. Average cosine similarity of retrieved chunks is a rough proxy — if it drops, something changed. If you have user signals like clicks, thumbs up/down, or query reformulations, those are much richer quality indicators. A/B testing between models with user-facing metrics is the gold standard when you're deciding whether to switch models.

---

## What is the role of metadata in vector databases?

Metadata is the structured, non-vector information stored alongside each embedding. It's what transforms a vector database from a pure similarity engine into something you can actually use to build applications.

The most immediate use of metadata is filtering. You almost never want to search over all vectors in your database — you want to search only the vectors belonging to a specific user, time range, document type, or category. Metadata enables you to express these constraints. For example, you might embed all your customer support tickets and then at query time filter to only tickets from the last 30 days, or only tickets tagged with a specific product category, before running the similarity search.

Metadata is also how you store the original content so you can return it to the user. The embedding is just numbers — you can measure its similarity to a query, but you need the original text or a pointer back to it to actually show the user what was found. Most vector databases let you store the source text, chunk position, document ID, URL, or any other attributes alongside the vector.

Beyond filtering and retrieval, metadata enables business logic layering that the vector search itself can't express. You can store authorization flags and enforce access control at retrieval time, so users only see results they're allowed to see. You can store provenance information like author, source document, and last-updated timestamp to support citations and freshness filtering. You can store pre-computed properties like sentiment score, language, or topic tags that complement the embedding-based similarity signal.

The engineering trade-off to be aware of is that heavy metadata filtering can interact badly with ANN search. If your filter is very selective — say, only 1% of your data matches it — the ANN algorithm may need to explore a large part of the graph to find enough valid results, degrading the approximate nature of the search. Some vector databases handle this better than others through native pre-filtering support.

---

## How do you handle large-scale vector search with billions of vectors?

At the scale of billions of vectors, you're firmly in the territory of distributed systems challenges, and the solutions come from a combination of better indexing, compression, and horizontal scaling.

The first layer is the index itself. For billions of vectors, HNSW alone is impractical — its memory requirement grows linearly with the number of vectors, and the build time becomes enormous. The standard approach at this scale is IVF-PQ: Inverted File Index with Product Quantization. IVF partitions the vector space into clusters (typically tens of thousands of cells). At query time, only the nearest few clusters are searched rather than the entire collection — this is the coarse quantization. Within each cluster, vectors are stored with PQ compression, which reduces the memory per vector from kilobytes to tens of bytes. Together, IVF-PQ makes it possible to hold billions of vectors in a reasonable amount of RAM and search them in milliseconds.

The next layer is sharding. No single machine can hold all the vectors, so you distribute the index across many nodes. The most common approach is horizontal sharding, where each shard holds a non-overlapping partition of the data. A query is fanned out to all shards in parallel, each shard returns its local top-K results, and a coordinator merges those lists to produce the global top-K. The fan-out and merge adds a small amount of latency, but it's dominated by the parallel shard search time.

Replication is typically layered on top of sharding for availability and read throughput. Each shard has multiple replicas, and queries are load-balanced across them.

In practice, systems like Pinecone, Weaviate, and Milvus handle this distributed architecture for you. But if you're building on top of Faiss (Facebook's similarity search library), you're managing the sharding yourself. FAISS has an `IndexShards` abstraction that handles the fan-out, but the distribution, replication, and failure handling are on you.

One nuance: approximate search recall actually degrades at scale if you don't tune appropriately. An index with 100 million vectors needs different nprobe (number of IVF cells to search) settings than one with 10 million to achieve the same recall. Budget time for profiling and tuning the recall-latency trade-off as your dataset grows.

---

## What is hybrid search (combining keyword search with vector search)?

Hybrid search is the combination of traditional keyword-based retrieval — typically BM25 or Elasticsearch — with dense vector similarity search, with the results merged into a single ranked list. The motivation is that the two approaches have genuinely complementary failure modes.

Dense vector search excels at semantic understanding. It can find documents that are conceptually relevant even when they share no vocabulary with the query. But it can fail on precision: if a user searches for a very specific product model number, serial number, or technical code, the vector model may find "semantically similar" documents that aren't actually what was asked for. BM25 is the opposite — it's excellent at exact term matching but blind to semantic meaning. "Cardiac arrest" and "heart attack" will have very low BM25 similarity despite being synonymous.

Combining them is conceptually straightforward: run both searches in parallel, get two ranked lists, and merge them. The challenging part is the merging. The scores from BM25 and cosine similarity are on completely different scales and aren't directly comparable. The standard solution is Reciprocal Rank Fusion (RRF), which doesn't use the raw scores at all — it converts each list to a rank ordering and then combines the ranks using the formula `1 / (k + rank)` for each document, summing across both lists. This is robust to score scale differences and works well in practice. An alternative is to normalize both score distributions to [0, 1] and take a weighted combination, but the weights require tuning.

The architecture implications are real: you need both a keyword search system (Elasticsearch or Opensearch) and a vector database, or a system like Weaviate or Qdrant that has native hybrid search built in. The latter is simpler to operate. For most production RAG systems, hybrid search meaningfully outperforms either approach alone, and it's worth the added complexity.

---

## How do you fine-tune an embedding model for a specific domain?

Fine-tuning an embedding model means taking a pretrained model and continuing to train it on data from your specific domain so that its embedding space better reflects the similarities and differences that matter in that domain. The underlying training objective is contrastive learning.

Contrastive learning works on pairs or triples of examples. You have positive pairs — pieces of text that should be near each other in the embedding space — and negative pairs, which should be far apart. The loss function (commonly InfoNCE or a triplet loss) pulls the positive pairs together and pushes the negative pairs apart. For a customer support application, a positive pair might be a user question and the support article that answers it. A negative pair might be that same question paired with an article about a completely different topic.

In-batch negatives are a crucial efficiency trick. Instead of sampling negatives explicitly, you treat every other example in the same training batch as a negative. If your batch has 64 positive pairs, you have 63 in-batch negatives for each anchor — almost for free. This works well because randomly sampled examples are very unlikely to be accidentally positive, and it scales the number of training signal examples dramatically. Hard negatives — examples that are similar-looking but semantically incorrect, the "close but wrong" cases — are even more valuable and can be mined using an initial embedding model to find high-scoring non-positive pairs.

The practical workflow: start with a strong pretrained model (something from the MTEB top performers is a good base), collect domain-specific training pairs, fine-tune with a contrastive loss for a small number of steps with a low learning rate, and evaluate on your held-out domain evaluation set. You typically don't need millions of pairs — a few thousand high-quality pairs can shift the embedding space meaningfully for a specialized domain. After fine-tuning, you need to re-embed your entire document corpus with the new model, so this is a decision that comes with an operational cost.

---

## Scenario Questions

### Your vector database for RAG is consuming too much memory. How do you reduce it?

The first thing I'd want to understand is where the memory is going, because there are different categories of memory usage in a vector database — the raw vector storage, the index structure (like HNSW's graph), and the payload/metadata storage — and they have different remedies.

If the raw vectors are the bottleneck, quantization is the most direct solution. Switching from float32 to int8 scalar quantization cuts storage by 4x with usually less than 3% recall degradation — for most applications this is a free win. If you need more aggressive compression, product quantization can achieve 10-50x compression at the cost of more noticeable recall degradation, which you'd need to benchmark on your specific data.

If the HNSW graph index structure is the problem, you have a few options. HNSW's memory overhead is substantial — it can be 2-4x the size of the raw vectors because of the graph edge storage. You could switch to an IVF-based index, which has a smaller memory footprint at the cost of somewhat lower recall. Alternatively, you can reduce the HNSW `M` parameter (the number of neighbors per node), which shrinks the graph at the cost of search quality.

Beyond compression, consider whether all your vectors actually need to be in memory. Many vector databases support disk-based indexes (Qdrant's on-disk mode, for instance) where only the most-accessed portions are cached in memory, using disk for the rest. This trades latency for memory — queries that hit disk are slower, but you can hold far more vectors in a smaller memory footprint. For a RAG system where slightly higher p99 latency is acceptable, this can be a pragmatic solution.

Finally, check whether you're over-indexed. If you're using high-dimensional embeddings (1536+), evaluate whether a smaller dimension (768 or even 384) still meets your retrieval quality bar — the difference is often smaller than people expect and the memory savings are linear in the dimension reduction.

---

### Your vector database cannot scale to millions of embeddings. How do you fix the bottleneck?

The first thing is to diagnose which dimension of scale is breaking down — is it search latency, index build time, query throughput, or memory? Each has a different fix.

If it's latency: you're probably using HNSW with default parameters and the graph has grown large enough that the search traversal is taking too long. First, check your `ef` parameter (the number of candidates to explore during search) — a lower value speeds up search at the cost of recall. Also consider switching to IVF-based indexing, which is better suited for very large collections because it partitions the space and only searches relevant partitions.

If it's throughput (too many concurrent queries): horizontal scaling is the answer. Add more replicas of your index and load-balance queries across them. This is a largely operational problem — the index itself is fine, you just need more of them.

If the index itself is taking too long to build at ingest time: HNSW has O(n log n) build complexity, which becomes slow at large scales. You can switch to a disk-based build strategy or use IVF, which separates the clustering step from the ingest step. Some systems like Milvus support incremental indexing where you can insert into an unsealed segment using brute-force search and periodically compact into a proper index.

If you're hitting limits of a single machine, sharding across multiple nodes is the path forward. This requires a vector database that supports distributed operation — Milvus and Weaviate have this natively. You partition your vectors across shards, fan out queries, and merge results. The fan-out adds latency, but it's usually small compared to the shard-local search time.

One underappreciated optimization: make sure you're batching embedding and ingest operations. Writing vectors one at a time is much slower than writing in bulk batches of hundreds or thousands, because it amortizes the index update cost.

---

### Your new embedding model has different dimensions from the existing vectors in production. How do you handle the mismatch?

You cannot mix vectors from different embedding models in the same index, full stop. They live in entirely different mathematical spaces — comparing a 768-dimension vector from model A to a 1536-dimension vector from model B is meaningless, and even if you somehow forced them to the same dimension, the geometry would be incompatible. Any search that crosses model boundaries will return garbage results.

The solution is a full re-index with a migration strategy that avoids downtime. The cleanest approach is a blue-green migration. Keep your existing index (the "blue" index with the old model) serving production traffic while you spin up a new index (the "green" index with the new model). Run your embedding pipeline against all your documents with the new model and populate the green index. This can run in parallel with production since you're not touching the live index. Once the green index is fully built and you've validated its quality on your evaluation set, you update your query path to point to the green index and shut down the blue one.

The validation step is important — don't just assume the new model is better because the vendor says so. Run your benchmark queries against both indexes and compare retrieval recall. Sometimes a new model that's better on general benchmarks is actually worse on your specific domain data.

If your document collection is very large and the re-index will take days, you need to think about documents that are created or updated during the migration window. You'll need to write new and updated documents to both the old and new index during the migration period — a dual-write pattern — so the new index doesn't go stale before you cut over.

One thing to put in place before this happens again: version-tag every vector in your database with the model ID and version that produced it. This makes it easy to identify which vectors need re-indexing when a model changes and enables partial re-indexing if you only need to update a subset.

---

### Your vector search returns irrelevant results despite high similarity scores. How do you fix it?

High similarity scores with irrelevant results is a specific and revealing failure mode — it means the embedding space doesn't reflect the kind of similarity you care about. Let me walk through the likely causes.

The most common cause is embedding model mismatch. If you're using a general-purpose embedding model on highly specialized domain text, the model may not understand the domain-specific meaning of key terms. Medical, legal, financial, or technical text often has vocabulary that appears in the model's training data but in very different contexts. The similarity scores are high because the model is finding vectors that are geometrically close, but "close" in that space doesn't correspond to what a domain expert would call relevant. The fix is either a domain-fine-tuned model or at least one that's been evaluated on similar text.

A related cause is query-document asymmetry. Many embedding models are optimized for symmetric similarity (sentence to sentence) rather than asymmetric retrieval (short query to long document). For retrieval use cases, you want a model trained with asymmetric pairs, like those from the E5 or BGE families, which use query and passage prefixes ("query: ..." and "passage: ...") to encode the different nature of the two inputs.

High similarity scores might also reflect the model collapsing all text in your collection into a small region of the embedding space. This happens when your documents are thematically homogeneous — if all your documents are about the same general topic, the embeddings cluster tightly and you lose discriminative power. You might see everything scoring 0.9+ against every query. Adding a BM25 signal through hybrid search can break the tie by introducing term-level discrimination.

Finally, look at your chunking. If chunks are too small or too large, the embeddings may not represent a coherent semantic unit. A chunk that spans two completely different topics will have an embedding that doesn't represent either topic well, which can lead to spurious matches.

---

### You deployed a new embedding model, and search quality crashed overnight. How do you handle embedding drift?

This is a production incident, so the first priority is restoring service, and the second is understanding the root cause to prevent recurrence.

For immediate remediation: if you have a rollback path — if you kept the old model available and have a way to route back to the previous index — do that first. Cutting over to the old behavior stops the bleeding while you investigate. If you didn't keep the old index, you're in a harder position and need to triage whether you can quickly re-embed with the old model version to rebuild it.

The root cause here is almost certainly that you updated the embedding model used for queries but the index was built with the old model, or vice versa. Or you updated both but there was a cached version of the old model being used by some query servers. Check your deployment to confirm that every component — both the query embedding service and the index — is using the same model version.

Going forward, the process improvement is strict version pinning and a migration protocol. Every vector in your index should be tagged with the model ID and version. When you deploy a new embedding model, the checklist should be: (1) rebuild the index with the new model, (2) validate the new index quality against your evaluation set, (3) cut over queries and the index atomically. The two should never be on different model versions simultaneously in production.

Add monitoring that specifically detects this failure mode: track the distribution of cosine similarity scores for your search results over time. When drift happens, that distribution shifts noticeably — either mean similarity drops (because query and document embeddings are in different spaces) or it changes shape. An alert on that signal would have caught this before users noticed.

---

### Your semantic search fails for short queries. How do you improve it?

Short queries are a known hard case for embedding models because there's very little context for the model to work with. A single word or two-word phrase produces an embedding that's high-variance and may not reliably land in the right part of the vector space.

The first thing to try is query expansion. Use an LLM to take the short query and generate a richer, expanded version before embedding it. If a user searches for "timeout," you might expand it to "how to handle connection timeout errors in API requests." That expanded query has far more semantic signal and will match relevant documents much more reliably. HyDE (Hypothetical Document Embeddings) is a related technique where instead of expanding the query directly, you ask the LLM to generate a hypothetical document that would answer the query, then embed that hypothetical document. Because it's document-shaped, it tends to land near actual relevant documents in the embedding space.

Hybrid search also helps significantly here. BM25 is much more stable with short queries than semantic search — it will reliably find documents containing the exact search terms. Combining BM25 with vector search using RRF means that even when the vector component struggles, the keyword component can still surface relevant results.

If short queries are a structural feature of your application rather than an edge case — for example, product search where queries are inherently short — you should look for embedding models specifically trained on short query retrieval tasks. ColBERT-style late interaction models are another option: instead of embedding the whole query to a single vector, they keep per-token embeddings and do more fine-grained matching at query time, which handles short queries more gracefully because they can match individual important tokens rather than requiring the whole query to have a coherent embedding.

Finally, review whether your chunks are well-formed. If your documents are chunked into very short fragments, the mismatch between a short query and a short chunk becomes harder for the model to manage. Slightly larger chunks with more context often improve performance for short queries.
