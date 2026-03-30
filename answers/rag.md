# Retrieval-Augmented Generation (RAG)

---

## What is Retrieval-Augmented Generation (RAG), and why is it important?

At its core, RAG is about giving an LLM access to knowledge it wasn't trained on. LLMs are trained on a static snapshot of data, so they have no idea what happened after their training cutoff, and they definitely don't know about your company's internal documents, private knowledge bases, or anything proprietary. RAG solves this by fetching relevant information at query time and injecting it into the prompt before the model generates a response.

The reason it became so important is that it's one of the most practical solutions to hallucination. When a model doesn't know something, it tends to make something up. But if you hand it the actual source material and say "answer from this," you dramatically reduce that behavior. It also means you can update your knowledge base without ever retraining the model — just update the documents in your index, and the system immediately knows the new information. That's a huge operational advantage over fine-tuning.

Beyond that, RAG gives you source attribution out of the box, which matters a lot in enterprise settings where users need to trust and verify answers. It's a more transparent approach compared to having the model generate from internalized knowledge with no paper trail.

---

## Explain the architecture of a basic RAG system.

A RAG system has two distinct phases — indexing and querying — and understanding both is key.

The indexing phase happens offline. You take your documents, split them into smaller chunks, run each chunk through an embedding model to get a vector representation, and store those vectors along with the original text in a vector database. This is your searchable knowledge base.

The querying phase is what happens at runtime. When a user asks a question, you embed that question using the same embedding model, run a similarity search against your vector database to find the most relevant chunks, and then pass those chunks alongside the user's question as context into the LLM's prompt. The model reads the context and generates an answer grounded in what you gave it.

The mental model I find useful: think of the vector database as the "memory" and the LLM as the "reasoning engine." The memory retrieves relevant facts; the reasoning engine figures out what to do with them.

---

## What are the key components of a RAG pipeline?

Starting from raw documents all the way to a response, there are several moving parts that each play a specific role.

First is your **document loader** — this handles reading from various sources like PDFs, web pages, databases, or APIs and bringing the raw content into your pipeline.

Then comes the **text splitter**, which breaks large documents into smaller chunks that can be individually embedded and retrieved. The quality of your chunking strategy has an outsized impact on retrieval quality that's often underappreciated early on.

The **embedding model** converts each chunk into a dense vector — a numerical representation that captures the semantic meaning of the text. This is what enables similarity-based search.

The **vector database** stores those vectors and serves similarity queries efficiently. It's purpose-built for this — it uses approximate nearest neighbor algorithms to return the most semantically similar chunks to a query vector in milliseconds, even across millions of documents.

At query time, the **retriever** takes the query vector and pulls the top-k matching chunks from the vector database. Optionally, a **re-ranker** does a second pass over those candidates to more precisely score relevance before passing them to the model.

Finally, the **prompt builder** assembles the retrieved context and the user's question into a well-structured prompt, and the **LLM** generates the final response from it.

---

## What are chunking strategies, and how do you choose the right chunk size?

Chunking is one of those decisions that looks simple on the surface but actually has a significant effect on how well your RAG system performs.

The fundamental tension is this: smaller chunks produce cleaner, more focused embeddings that are easier to match to a specific query, but they may lack enough surrounding context for the LLM to generate a useful answer. Larger chunks give the model more context to work with, but the embedding becomes more diffuse and harder to match precisely.

In practice, 256 to 512 tokens tends to work well for factual Q&A tasks where you need precise recall. For tasks that involve reasoning or summarization, you might push that toward 1024 tokens where the model needs more context to connect ideas.

Chunk overlap matters too — having adjacent chunks share 10–20% of their content ensures that a sentence sitting right at a chunk boundary isn't lost. Without overlap, you can end up with chunks that only contain half of a meaningful sentence.

The honest answer on how to choose is: you should empirically test it. Generate a set of questions from your documents where you know the right answer, run retrieval, and check whether the right chunk actually comes back. The chunk size that maximizes that retrieval recall for your specific document type is the right one. Different documents have different "natural units" — a policy document might chunk well at paragraphs, while a technical manual might chunk better at sections.

---

## Compare fixed-size chunking, semantic chunking, and recursive chunking.

These three strategies represent different trade-offs between simplicity and quality.

**Fixed-size chunking** is exactly what it sounds like — you split every N tokens regardless of the document's structure. It's fast, deterministic, and predictable. The downside is it can cut sentences or ideas in awkward places, and it ignores the natural structure of the document entirely.

**Recursive chunking** is smarter and is probably the most common choice in production. It tries to split on meaningful separators in priority order — first double newlines (paragraph breaks), then single newlines, then sentence-ending punctuation, then spaces, and so on. It keeps trying finer-grained splits until the chunk is under your target size. This way it respects the document's own structure while still hitting your size target. LangChain's `RecursiveCharacterTextSplitter` implements this, and it's a solid default for most text.

**Semantic chunking** goes a level deeper — it embeds individual sentences, then groups consecutive sentences whose embeddings are close together into a single chunk, and starts a new chunk when there's a meaningful shift in topic. This produces chunks that are semantically coherent rather than just structurally chunked. The quality is higher, but it's computationally more expensive at indexing time because you're running the embedding model on every sentence. It pays off for documents with irregular structure, like transcripts or OCR output, where there are no clean paragraph breaks to split on.

---

## What are embedding models, and how do they convert text to vectors?

An embedding model is a neural network — typically based on a Transformer encoder — that maps text into a fixed-dimensional vector space. The critical property it's trained to have is that semantically similar texts end up as vectors that are close together in that space, while unrelated texts end up far apart.

Concretely, when you pass a sentence through an embedding model, it runs the text through the Transformer layers and then takes either the `[CLS]` token's representation or mean-pools the token representations from the final hidden layer. That gives you a single vector, say 768 or 1536 dimensions, that encodes the meaning of the input.

What's powerful about this is that the similarity is semantic, not lexical. "Car" and "automobile" will have very similar vectors even though they share no characters. "Bank" in the context of a river and "bank" in the context of finance will have different vectors depending on the surrounding context. This semantic understanding is what makes embedding-based retrieval so much more powerful than traditional keyword search for most natural language queries.

---

## How do you choose an embedding model for your RAG system?

There are a few dimensions worth thinking through. The first is retrieval quality — the MTEB (Massive Text Embedding Benchmark) leaderboard is the standard reference here. It ranks models across tasks including retrieval, and you can filter by your target language and task type. Models like `bge-large-en-v1.5`, `e5-large-v2`, and OpenAI's `text-embedding-3-large` consistently rank at the top.

Dimensionality and cost matter in production. Higher-dimensional embeddings (1536, 3072) generally produce better quality but increase storage and search costs proportionally. For many applications, `text-embedding-3-small` at 1536 dimensions hits a very good quality-cost trade-off.

You also need to match your chunk size to the model's token limit. Many smaller models max out at 512 tokens — if your chunks are larger, they get silently truncated and you lose part of the text.

Domain fit is underrated. General-purpose embedding models are trained on general text and may struggle with highly specialized vocabulary in fields like law, medicine, or finance. If you're building in a specialized domain, it's worth checking whether a domain-specific model exists or budgeting for fine-tuning. The symptom of a poor embedding model for your domain is that semantically similar domain-specific chunks score low on cosine similarity — your retrieval recall will be noticeably worse.

---

## Explain Agentic RAG.

Standard RAG is a fixed pipeline — retrieve then generate. Agentic RAG replaces that with a reasoning loop where the model has agency over when and how to retrieve.

In agentic RAG, the LLM acts as the orchestrator. It can decide whether a question even needs retrieval, issue multiple sequential queries if the first retrieval wasn't sufficient, route to different knowledge sources depending on what type of information is needed, and reflect on what it's found so far to determine whether it has enough context to answer.

This is a significant step up from static RAG for complex questions. Consider something like "Compare the pricing model in our Q3 contract with Acme Corp to the standard pricing in our product documentation." A single retrieve-then-generate pass can't handle that — it needs to retrieve from the contracts index, retrieve from the product documentation index, and then synthesize. An agent can issue both retrieval calls, see what it gets back, and decide whether it needs more information before generating a final answer.

The trade-off is complexity — agentic systems are harder to debug, can be slow if the agent takes many retrieval turns, and can get caught in loops if not carefully designed. You also burn more tokens per query. But for multi-hop, multi-source, or ambiguous queries, it's often the right architecture.

---

## What is hybrid search, and why is it better than pure vector search?

Hybrid search combines dense vector search with sparse keyword search — typically BM25 — and merges the results. The reason this works better in practice is that the two methods have complementary failure modes.

Vector search is excellent at semantic similarity. It understands that "automobile accident" and "car crash" are the same thing, and it handles paraphrases and synonyms naturally. But it can fail on exact terms — product codes, technical identifiers, proper nouns, or domain-specific acronyms that aren't well-represented in the embedding space.

Keyword search is the opposite. BM25 will nail exact matches every time but it has no understanding of semantics — searching for "automobile" won't return documents that only mention "car."

By running both and merging the results, usually through Reciprocal Rank Fusion (RRF), you get the best of both worlds. A query like "troubleshoot error code AUTH_403 in the authentication service" benefits enormously from hybrid search — the semantic component understands the troubleshooting context, while the keyword component locks onto the exact `AUTH_403` string.

Most production RAG systems that have been around long enough end up implementing hybrid search once they start diagnosing retrieval failures. It's almost always worth it.

---

## What is re-ranking, and how does it improve RAG retrieval quality?

The initial vector search is an approximation — it uses approximate nearest neighbor algorithms for speed, and it scores relevance based on a single vector-to-vector comparison between the query embedding and the chunk embedding. This is fast but somewhat crude.

Re-ranking is a second, more precise scoring pass. You retrieve a larger candidate set first — say 50 chunks — and then a cross-encoder re-ranker scores each (query, chunk) pair together rather than independently. Cross-encoders can model the interaction between the query and the passage, which produces much more accurate relevance scores. Models like Cohere Rerank or `bge-reranker-large` are commonly used for this.

The reason you do it in two stages is cost. Running a cross-encoder over your entire document index would be too slow. But running it over 50 candidates to pick the best 5 is fast and cheap, and the quality improvement is substantial — particularly for cases where the query is ambiguous and the initial retrieval grabs several plausible-but-wrong chunks alongside the correct one.

Think of it like this: the vector search is the first interview round that quickly narrows a large pool. The re-ranker is the second round that carefully evaluates the finalists.

---

## How do you handle multi-document and multi-hop questions in RAG?

This is one of the hardest problems in RAG. A multi-hop question requires chaining information across multiple documents — something like "What company acquired the firm that built our core infrastructure, and who is their current CEO?" No single chunk in your knowledge base contains that answer; you have to traverse multiple pieces of information.

The most robust solution is iterative retrieval with an agent. The agent retrieves based on the original question, reads the results, identifies what information is still missing, formulates a follow-up query, retrieves again, and keeps iterating until it has enough context to synthesize an answer. This is slower but handles truly complex multi-hop questions.

A lighter-weight approach is query decomposition — use an LLM to break the original question into a sequence of sub-questions, retrieve for each one independently, and then pass all the results together to the LLM for final synthesis. This works well when you can predict the decomposition structure, but breaks down for questions where the sub-questions depend on the answers to previous ones (you don't know what to ask next until you see the first result).

For domains with highly relational data — org charts, knowledge graphs, legal relationships, codebases — Graph RAG is worth considering. It builds an explicit knowledge graph from your documents, and multi-hop questions naturally become graph traversals rather than sequential retrieval rounds.

---

## What is the "lost in the middle" problem in RAG systems?

There's a well-documented phenomenon where LLMs don't uniformly attend to information throughout a long context. They tend to perform well on information near the beginning or end of the context window, but significantly worse on information buried in the middle. If you pass 10 retrieved chunks and the most relevant one happens to be chunks 5 and 6, the model may effectively ignore it.

This matters a lot in RAG because it's tempting to retrieve more chunks for better coverage, but more chunks means more risk that the critical information ends up in the middle.

The most practical fix is to retrieve fewer, higher-quality chunks rather than more chunks. A good re-ranker helps here — it reduces your 10 candidates down to 3-5 genuinely relevant ones, which makes the context window small enough that nothing is truly "in the middle." Placing the most relevant chunk first in the prompt also helps, since models tend to attend well to the beginning of the context.

For cases where you genuinely need many chunks, a map-reduce approach works — process each chunk independently to extract relevant information, then synthesize the extracted pieces. This way the model never has to attend to a huge undifferentiated context.

---

## How do you evaluate a RAG system? Explain faithfulness, relevance, and context precision/recall.

Evaluating RAG requires looking at both the retrieval and the generation stages separately, because failures in each require different fixes.

On the retrieval side, the two key metrics are **context recall** and **context precision**. Context recall measures whether the chunks needed to answer the question were actually retrieved — did we find the right information? Context precision measures whether the chunks we retrieved were actually relevant — did we retrieve a lot of noise alongside the useful material? A system with low recall is missing information; a system with low precision is polluting the context with irrelevant content that confuses the model.

On the generation side, the two key metrics are **faithfulness** and **answer relevance**. Faithfulness measures whether the generated answer is actually grounded in the retrieved context — is the model making claims that are supported by what it was given, or is it hallucinating? Answer relevance measures whether the answer actually addresses the user's question — even a faithful answer can be unhelpful if it answers a tangentially related question.

RAGAS is the standard open-source framework for computing these metrics automatically using an LLM as a judge. You give it a test set of questions with known ground-truth answers, run your RAG pipeline, and it scores all four dimensions. The combination gives you a clear picture of where your system is failing: low faithfulness means your generation is the problem; low context recall means your retrieval is missing relevant documents; low precision means you're retrieving noise.

---

## Explain Self-RAG. How does the model decide when to retrieve?

Standard RAG always retrieves, regardless of whether retrieval is actually needed. For a simple factual question like "What is 2 + 2?" running a retrieval pipeline is wasteful and sometimes even harmful if it introduces irrelevant context. Self-RAG addresses this by training the model to make retrieval decisions dynamically.

In Self-RAG, the model is fine-tuned to generate special reflection tokens alongside its regular output. These tokens express things like: should I retrieve right now? Is this retrieved passage relevant? Is my generated claim supported by the context? How useful is my overall response?

When the model generates a `[Retrieve]` token, the system performs retrieval and feeds the results back. When it generates `[No Retrieve]`, it proceeds without retrieval. For each retrieved passage, the model evaluates `[Relevant]` or `[Irrelevant]`, and for its own generated statements it can produce `[Supported]`, `[Partially Supported]`, or `[No Support]` tokens.

This self-critique loop makes the system more efficient — it only retrieves when actually needed — and more reliable, because the model is actively checking its own outputs against the evidence. The trade-off is that Self-RAG requires fine-tuning the base model on this reflection token framework, which is a significant investment. It's not something you can bolt onto an existing model.

---

## What is Graph RAG, and when would you use it over traditional RAG?

Graph RAG represents your knowledge base not as a flat collection of text chunks but as a knowledge graph — entities are nodes and their relationships are edges. Retrieval becomes a graph traversal rather than a vector similarity search.

The motivation is that traditional RAG treats every document as an independent bag of text. It has no representation of how things relate to each other. Graph RAG explicitly captures those relationships — "Company A acquired Company B in 2022," "Product X is owned by Team Y," "Regulation Z applies to Category W" — which makes multi-hop and relational queries much more tractable.

Where Graph RAG really shines is in domains where the relationships between entities are as important as the entities themselves: organizational structures, legal and regulatory networks, software architectures, medical knowledge bases, financial relationships. If a user asks "Which products are affected by the regulation that was updated in the Q3 policy revision?", traditional RAG will struggle because the answer requires following a chain of relationships across multiple documents. Graph RAG can traverse that chain directly.

The significant cost is in construction. Building a high-quality knowledge graph requires running entity extraction and relationship extraction over all your documents, which typically involves many LLM calls. It's expensive and slow compared to just embedding chunks. For most applications — where questions are self-contained and don't require multi-hop reasoning — traditional RAG is simpler, faster, and sufficient.

---

## How do you handle structured data (tables, SQL databases) in a RAG pipeline?

This is a case where pure vector search breaks down, because numerical relationships and structured queries don't map well to semantic similarity. Asking "which products had revenue over $1M last quarter?" is fundamentally a structured query, not a semantic one — and embedding that question and doing cosine similarity over embedded table rows is going to give poor results.

The standard approach for SQL databases is Text-to-SQL, also called NL2SQL. You translate the user's natural language question into a SQL query using an LLM, execute that query against the database, and pass the result as context to the generation step. This works well when the schema is well-defined and not too complex.

For tables embedded in documents — like financial tables in PDFs or comparison tables in product docs — you have a few options. The simplest is to serialize table rows into natural language strings, embed those strings, and treat them like regular text chunks. For a table comparing product specs, each row becomes something like "Product: WidgetPro, Weight: 2.5kg, Price: $299, Rating: 4.7." This works reasonably well for small tables.

For larger or more complex tables, it's often better to use an LLM to generate a natural language summary of the table first, and then embed that summary. This captures the relational meaning of the table rather than just its raw row content.

In practice, most enterprise RAG systems end up as hybrid pipelines — vector search for unstructured text retrieval and NL2SQL for structured data — with a router that decides which path a given question takes.

---

## What are the common failure modes of RAG systems, and how do you debug them?

The most common failure is the retriever not finding the right content. The answer exists in your documents, but the retrieved chunks don't contain it. This happens when the query's vocabulary doesn't match how the information is phrased in your documents — a classic embedding mismatch. The fix is usually a combination of hybrid search to add keyword coverage, query transformation techniques like HyDE to better align the query with document style, and better chunking so relevant content isn't split across chunk boundaries.

The second major failure is the model generating an answer that isn't supported by the context — hallucination despite having retrieved relevant chunks. This usually means the retrieved context is either too noisy (lots of irrelevant chunks diluting the good ones), too many chunks are being passed (lost in the middle), or the model isn't being strongly enough instructed to stick to the context. Tightening the retrieval quality with a re-ranker and strengthening the system prompt instructions usually addresses this.

A subtler failure is stale data — the index isn't being updated as the underlying documents change, so retrieved chunks reflect outdated information. This is an operational failure rather than a modeling failure. The fix is proper incremental re-indexing pipelines.

Finally, there's the access control failure — a user retrieves documents they shouldn't have access to because tenant filtering wasn't applied properly. This is rare but catastrophic, especially in multi-tenant enterprise deployments. The fix is strict metadata filtering at the retrieval layer, enforced at the infrastructure level, not relying on the LLM to enforce it.

---

## How do you handle document updates and maintain freshness in a RAG system?

The key insight is that your vector index is a derived artifact from your source documents, and you need a system that keeps that derived artifact in sync.

For slowly changing documents, a scheduled full re-index — nightly or weekly — is often sufficient. You regenerate all embeddings and overwrite the index. Simple, predictable, but not suitable when freshness matters hour-to-hour.

For frequently updated content, you need incremental re-indexing. The pattern is to store a `document_id` and `indexed_at` timestamp on every vector. When a document changes, you delete all vectors associated with that `document_id` and re-insert the freshly chunked and embedded version. A periodic job compares `last_modified` timestamps on your source documents against `indexed_at` in the vector DB and queues re-indexing for anything that has drifted.

For real-time updates, you need an event-driven pipeline. When a document is created, updated, or deleted, an event triggers the re-indexing of that specific document. This can be done with webhooks, database change streams, or object storage event notifications depending on where your documents live.

The version tracking matters too — storing `document_version` on each vector gives you auditability so you can always answer "what version of the document was used to generate this answer?"

---

## How do you optimize RAG for latency in production?

Latency in RAG comes from three sequential steps: embedding the query, vector search, and LLM generation. LLM generation will typically dominate — it can be 1-5 seconds depending on response length and model. But embedding and retrieval add up and matter for real-time applications.

For query embedding, use the smallest model that still meets your quality bar. A model like MiniLM runs in single-digit milliseconds on CPU. If your application is latency-sensitive and you can afford some quality trade-off, this is often a good call.

For vector search, HNSW indexes are the standard for low-latency ANN search. Applying metadata pre-filtering before the ANN search reduces the candidate set and speeds things up significantly. Keeping the index in memory is critical — disk-based search is orders of magnitude slower.

For the LLM itself, passing fewer chunks reduces the prompt size, which reduces time-to-first-token. Streaming is important for user experience — even if total generation time is 3 seconds, showing the first tokens in 200ms makes the system feel responsive. Caching full responses for repeated or similar queries is another big win; if 20% of your queries are semantically identical, a semantic cache can serve those in milliseconds.

Model routing is worth considering at scale — for simpler queries, a smaller, faster model may be sufficient, and you can route complex queries to a more capable one.

---

## What is the role of metadata filtering in RAG systems?

Metadata filtering lets you apply hard constraints on which documents are considered during retrieval, separate from the semantic similarity scoring. It's how you make retrieval context-aware — not just "find the most similar content" but "find the most similar content from the right subset of documents."

The clearest use case is multi-tenancy. In a platform where Company A and Company B both have documents indexed, you absolutely cannot let Company A retrieve Company B's documents. You store `tenant_id` on every vector and filter to `tenant_id = current_tenant` before any similarity search happens. The semantic search then operates only over that tenant's documents. This must happen at the infrastructure level — you can't rely on the LLM to respect access boundaries.

But metadata filtering goes beyond access control. It enables temporal filtering ("only retrieve documents updated in the last 90 days"), content type filtering ("only retrieve from the policy documents, not the support tickets"), language filtering, or product category filtering. All of these make retrieval more precise because they reduce the search space to only the documents that could plausibly contain the answer, before semantic similarity even comes into play.

---

## Compare RAG vs fine-tuning. When would you use each?

These solve different problems, and the decision depends on what exactly is failing in your system.

Fine-tuning is about changing how the model behaves — its style, format, tone, domain reasoning patterns, and ability to work with specialized vocabulary. If you need the model to always respond in a specific structured format, to reason about medical concepts the way a clinician does, or to follow domain-specific conventions consistently, fine-tuning is the right tool. It bakes patterns and behaviors into the model's weights.

RAG is about giving the model access to information it doesn't have. If your problem is that the model doesn't know about your company's internal policies, recent product releases, or anything that postdates its training, RAG is the right tool. It doesn't change how the model reasons — it changes what information it has access to.

The most common mistake is reaching for fine-tuning to solve a knowledge problem. Fine-tuning a model on your internal documents will not reliably make it "know" that information — it may memorize some of it, but it will also hallucinate and confuse details from the training data. RAG, which retrieves and grounding the model in the actual source at generation time, is far more reliable for factual accuracy.

In practice, the two are complementary. A well-designed system might use a fine-tuned model — fine-tuned for domain reasoning, response format, and citation behavior — combined with RAG for grounding it in current, accurate information. Neither alone is usually the complete answer.

---

## What is query transformation in RAG (HyDE, query decomposition, step-back prompting)?

These are techniques for rewriting or expanding the user's query before retrieval, to bridge the gap between how users phrase questions and how answers are phrased in your documents.

**HyDE (Hypothetical Document Embedding)** is a clever approach where instead of embedding the raw user query, you ask the LLM to generate a hypothetical answer to the question — essentially, what a document containing the answer might look like. You then embed that hypothetical document and use it as your query vector. The idea is that a hypothetical answer is written in the same style and vocabulary as real documents, so it aligns much better with the actual chunks in your index than a short, often ambiguously phrased user question would.

**Query decomposition** addresses complex, multi-part questions. You ask an LLM to break the query into a set of simpler sub-questions, run retrieval for each one independently, collect all the results, and pass them together to the generation step. This works well for questions like "What were the main risks identified in each of our Q3 audits?" — the model decomposes this into one retrieval per audit and then synthesizes across them.

**Step-back prompting** generates a more abstract, general version of the question before retrieval. The intuition is that sometimes a specific question can only be answered if you first retrieve broader contextual information. "What is the maximum allowed loan-to-value ratio for a commercial property in Texas?" might benefit from first stepping back to "What are the general LTV regulations for commercial real estate?" to pull in the right regulatory context.

---

## How do you implement citation and source attribution in RAG?

The approach is to thread source metadata through the entire pipeline and then instruct the model to reference it explicitly.

At indexing time, store metadata on every chunk — document name, URL or file path, page number, section title, whatever is meaningful for your application. When you retrieve chunks, carry that metadata alongside the chunk text.

In the prompt, present each chunk with a numbered reference label and include the source metadata:

```
[1] From: employee_handbook_2024.pdf, Section 4.2
"Employees are entitled to 20 days of paid annual leave per calendar year..."

[2] From: hr_faq.pdf, Q&A Section
"Leave requests should be submitted at least two weeks in advance..."
```

Then instruct the model explicitly: "Answer the question using only the provided context. Cite sources using [1], [2] notation."

The model will usually follow this, but LLMs do occasionally cite incorrectly — referencing a chunk number that doesn't support the specific claim. In production, it's worth adding a post-processing validation step that checks whether each citation number actually appears in the response and maps to a chunk that semantically supports the claim it's cited for. Structured output — asking the model to return `{"answer": "...", "citations": [{"number": 1, "quote": "..."}]}` — makes this validation much easier to implement.

---

## How do you scale a RAG system to millions of documents?

At millions of documents, the bottleneck shifts from algorithmic quality to infrastructure.

On the indexing side, embedding millions of chunks serially is too slow. You need a distributed batch processing pipeline — something like Ray or Spark jobs that partition the document corpus and run embedding in parallel across many workers. Checkpointing is important so you can resume if the job fails mid-way without re-embedding everything from scratch.

On the storage and search side, HNSW alone becomes problematic at very large scale because it's memory-intensive. IVF-PQ (Inverted File Index with Product Quantization) compresses vectors significantly — you trade some recall accuracy for a 10-100x reduction in memory usage. At hundreds of millions of vectors, this becomes necessary. Alternatively, you shard the index across multiple nodes, which is what managed services like Pinecone or Qdrant Cloud handle for you.

Metadata pre-filtering becomes increasingly important at scale — if you can filter from 100 million vectors down to 1 million before running ANN search based on metadata, your search is effectively 100x cheaper.

Caching is also proportionally more valuable at scale. If 30% of production queries are semantically similar to previously answered queries, a semantic cache that serves those directly saves both latency and cost.

---

## What is parent-child chunking, and how does it improve retrieval?

Parent-child chunking, sometimes called small-to-big retrieval, addresses a fundamental tension in chunking: the ideal chunk size for retrieval is not the ideal chunk size for generation.

Small chunks produce focused, precise embeddings that match well against specific queries. But if you retrieve a small 100-token chunk and pass it to the LLM, it often lacks enough surrounding context for the model to generate a useful answer — critical background from the paragraph above or below is missing.

The solution is to index at two granularities. Small "child" chunks — say 128 to 256 tokens — are what you embed and search against. Each child chunk maintains a reference to its "parent" — the larger 512 to 1024 token section it came from. When a child chunk is retrieved as a strong match, you don't pass the small child to the LLM; you look up its parent and pass that instead.

The result is retrieval precision from small chunks with generation quality from large chunks. You get the best of both without the usual trade-off. It's particularly effective for documents with hierarchical structure — technical documentation, policy documents, or anything with sections and subsections where the small chunk is precise but the full section provides the necessary context.

---

## Scenario Questions

### Your RAG system is hallucinating despite having the right context. How do you fix it?

The first thing to verify is that "having the right context" is actually true — that the correct chunk is present in the prompt that was sent to the model. It's worth logging the full prompt in staging to confirm this, because sometimes what you think is being retrieved isn't actually making it into the prompt.

If the right chunk is definitely there and the model is still generating unsupported claims, the issue is usually one of a few things.

The most common cause is context noise — too many retrieved chunks that aren't relevant, giving the model material to confabulate from instead of staying grounded. Tightening retrieval quality with a re-ranker and reducing the number of chunks passed from 10 to 3 or 5 often makes a significant difference.

Beyond that, the system prompt matters a lot. Vague instructions like "use the provided context" are not enough. Explicit instructions like "Answer only using information from the provided context. If the question cannot be answered from the context, say 'I don't know.' Do not use outside knowledge." are considerably more effective. Temperature should be set to 0 for factual tasks — there's no reason to sample creatively when you want grounded factual answers.

If you're still seeing issues after that, adding a second LLM call as a verification step helps — have a smaller, cheaper model check whether the generated answer is actually supported by the retrieved context and flag or reject answers that aren't.

---

### Your RAG chunk overlap causes redundant results. How do you reduce redundancy?

This is common when overlap is set too high during indexing — you end up with multiple chunks that contain largely the same sentences, and they all score well against the same query.

The cleanest solution is Maximal Marginal Relevance (MMR) during retrieval. MMR doesn't just maximize relevance to the query — it also maximizes diversity among the selected chunks. Once it picks a highly relevant chunk, it penalizes other chunks that are very similar to it. Most vector databases support MMR natively as a retrieval parameter.

If MMR isn't available, content deduplication after retrieval works well. Hash the content of each retrieved chunk. If two chunks have identical or near-identical hashes, keep only the one with the higher similarity score. For soft deduplication of chunks that aren't exactly identical but cover the same content, compare the embeddings of retrieved chunks against each other — if two chunks have cosine similarity above 0.95, they're covering the same ground and you can safely drop one.

At the root cause level, if overlap was set to 50% during indexing, reducing it to 10-15% at the next re-index will reduce the redundancy problem significantly going forward.

---

### Your RAG retrieval is too slow with a large knowledge base. How do you speed it up?

The first step is to measure where the time is actually going — embedding the query, the vector search itself, or the network round-trip to the vector database. They have very different fixes.

If query embedding is slow, switch to a smaller model. MiniLM-L6-v2 runs in under 5 milliseconds and is more than fast enough for most RAG applications. The quality trade-off is usually acceptable if your chunking and indexing are done well.

If the vector search is slow, the most important check is whether you're using an ANN index like HNSW or falling back to exact search. Exact search is O(N) and will grind to a halt at large scale. HNSW is sub-linear and should be returning results in milliseconds even at millions of vectors. If you're already on HNSW, applying metadata pre-filtering before the search reduces the effective search space and speeds things up further.

If the network is the bottleneck, make sure your vector database is co-located with your application — cross-region database calls can add 50-100ms easily. Connection pooling also matters; creating a new connection per request adds overhead.

For repeated or highly similar queries, a semantic cache is one of the highest-leverage optimizations available. Cache the full RAG response for queries whose embeddings are within a certain cosine similarity threshold of a cached query. This can serve a significant fraction of production traffic in milliseconds.

---

### Your RAG system returns duplicate results. How do you deduplicate?

Duplicates typically have two origins: overlapping chunks from the same document (which MMR handles well), and the same content existing in multiple source documents — like when a policy document exists in both a "current" and "archive" folder and both got indexed.

For the multi-source duplicate case, the right fix is at indexing time. Before ingesting a document, compute a hash of its content and check whether that hash already exists in your index. If it does, skip re-indexing. This prevents the duplication from entering the system in the first place.

For duplicates that are already in the index, post-retrieval deduplication works. After getting back the top-k results, group chunks by `document_id` and keep only the highest-scoring chunk per document. This ensures you don't pass two chunks from the same document to the LLM. For near-duplicate chunks across different documents, comparing chunk embeddings against each other and dropping anything with similarity above 0.95 to an already-selected chunk catches most of the remaining cases.

---

### Your RAG system needs per-user access control on internal documents. How do you implement it?

Access control in RAG must be enforced at the retrieval layer — before any document content reaches the LLM. You cannot rely on the model to respect access boundaries; it will sometimes surface restricted content if it's in the context.

The implementation is metadata-based filtering. At indexing time, tag every vector with the access control attributes that govern that document — this might be `tenant_id`, `user_id`, a list of `allowed_groups`, or a `classification_level`. At query time, pass the current user's identity and permissions as a hard filter to the vector database. The similarity search then only operates over vectors the user is authorized to see.

```python
results = vector_db.search(
    query_vector=query_embedding,
    filter={"tenant_id": current_user.tenant_id, "allowed_groups": {"$in": current_user.groups}}
)
```

For complex permission models — row-level security, group inheritance, document ACLs — precompute a flattened list of allowed identifiers per chunk and store that as the metadata rather than trying to express the permission logic in the filter query.

When permissions change — a user gets added to a group, a document gets reclassified — you need to update the metadata on all affected vectors. Depending on the scale, this can be done with a targeted metadata update operation rather than a full re-index.

Every retrieval should also be logged — user identity, query, and which document IDs were retrieved — for audit purposes.

---

### Your RAG system fails on domain-specific jargon. How do you fix it?

Jargon failures show up in two places: retrieval and generation, and it's worth diagnosing which one is actually the problem.

If retrieval is failing — the right chunks exist in the index but aren't being returned — it's usually because the embedding model doesn't represent the jargon well. General-purpose embedding models are trained on general text; rare domain-specific terms may not have good embeddings. The fix is to add BM25 keyword search alongside semantic search (hybrid search), since exact keyword matching handles domain terms perfectly regardless of embedding quality. Longer term, fine-tuning the embedding model on domain-specific (query, passage) pairs improves the semantic side.

If retrieval is working but the model generates incorrect answers despite having the right context, it's a generation problem — the model doesn't understand the domain vocabulary well enough to reason about it correctly. The fix here is either fine-tuning the LLM on domain-specific instruction data, or including a glossary of key terms and their definitions in the system prompt so the model has reference material for unfamiliar terminology.

---

### Your text-only RAG system now needs to handle images and tables. How do you extend it?

The key architectural change is adding a preprocessing stage that extracts and converts non-text content into a form your pipeline can handle.

For tables embedded in PDFs or documents, use a layout-aware parser like Unstructured or LlamaParse rather than a standard text extractor. These tools understand document structure and can extract tables as structured data. Once extracted, you can serialize table rows to natural language or markdown and embed those representations. For complex analytical tables, having an LLM generate a natural language summary of the table before embedding often produces better retrieval results than embedding raw serialized rows.

For images, the approach is to generate a text representation of each image using a vision-language model — essentially captioning or describing the image content. That text description gets embedded and stored in the vector database alongside a reference to the original image. When retrieved, you can pass both the caption and the original image (if your generation model supports vision) to the final response step.

The metadata layer becomes more important here — store `content_type` (text, table, image) on every vector so that at generation time you know what kind of content you're dealing with and can handle it appropriately in the prompt.

---

### Your RAG knowledge base gets updated frequently and needs versioning. How do you manage it?

The principle is to treat your vector index as a derived artifact that must stay in sync with a source of truth, with enough metadata to understand what version of a document each vector was derived from.

At a minimum, store `document_id`, `document_version`, and `indexed_at` on every vector. This gives you the ability to query which version of a document is currently indexed and to target specific vectors for update or deletion.

For the update pipeline, the pattern is soft versioning: when a document is updated, don't immediately delete the old vectors. Instead, insert the new chunks with the new version metadata and mark the old ones as superseded. This gives you a rollback path — if the new version was indexed incorrectly, you can revert by reactivating the old vectors. At query time, always filter to the latest active version.

For regulatory or compliance environments where you need reproducible answers — "what answer would this system have given on date X?" — snapshot indexes are appropriate. Maintain a versioned index per major release. Route queries to the current version for live use and to historical snapshots for audit.

---

### Your RAG system fails on multi-hop questions that require combining multiple facts. How do you fix it?

The root cause is that single-shot retrieval can only surface facts that are co-located in a single chunk. Multi-hop questions require assembling facts from multiple separate locations, and no single embedding query will surface all of them at once.

The most reliable fix for complex multi-hop questions is iterative retrieval with an agent. The agent retrieves based on the original question, inspects what it got back, identifies the gaps — "I now know which company made the acquisition, but I don't know who their CEO is" — and issues a follow-up targeted query to fill those gaps. This continues until the agent has assembled enough information to synthesize a complete answer.

A lighter-weight approach that works when the decomposition is predictable is query decomposition — use an LLM to break the original question into sub-questions upfront, retrieve for each independently, and pass all retrieved chunks together to the final synthesis step.

It's also worth checking whether Graph RAG would be a better fit for your domain. If the multi-hop questions are inherently about following relationships between entities — and those entities and relationships are consistent across your knowledge base — a knowledge graph makes multi-hop queries much more tractable than either of the above retrieval approaches.

---

### Your enterprise RAG system returns contradictory answers from different source documents. How do you resolve conflicts?

Contradictions in source documents are a data quality problem first, and a RAG problem second. The ideal long-term fix is establishing a single source of truth for authoritative content and ensuring outdated documents are either removed from the index or clearly marked as superseded.

In the meantime, there are several strategies for handling contradictions in the RAG pipeline. The most pragmatic is recency-based resolution — store the `last_updated` date on every document as metadata, and when chunks contradict, prefer the more recently updated source. Include the document date in the context so the LLM can reason about it: "According to the 2024 policy document... however, the 2022 version stated..."

For regulated domains where it's not appropriate to silently pick one source over another, surfacing the conflict explicitly is often better. Instruct the model: "If retrieved sources disagree, present both positions and note the discrepancy rather than picking one." This makes the contradiction visible to the user and lets them make the judgment call or escalate for clarification.

For high-stakes decisions — where serving a contradictory or wrong answer could have real consequences — flagging for human review when a conflict is detected is the right safety mechanism.

---

### Your RAG system returns outdated answers from an evolving knowledge base. How do you keep it current?

This is an operational problem more than a modeling problem — your index is stale relative to your source documents.

The right solution depends on how quickly your documents change. For slowly changing content, a scheduled re-index — nightly or weekly — is often sufficient. A job compares `last_modified` timestamps on source documents against `indexed_at` in the vector database and re-indexes anything that has drifted.

For more rapidly changing content, you need an event-driven pipeline. When a document is updated, the update event triggers an immediate re-index of that specific document. Depending on your infrastructure, this might be a webhook, an S3 event notification, a database trigger, or a message queue consumer. The key is that the re-index happens in near-real-time rather than waiting for a scheduled batch.

For a subset of queries where real-time accuracy is critical — current pricing, system status, live metrics — the answer is to not use RAG at all for those. Route those queries to a live API tool call and pass the API response directly to the LLM. Static RAG is fundamentally not the right tool for information that changes by the minute.

---

### Your RAG system struggles with PDF documents containing tables and layouts. How do you fix PDF parsing?

Standard PDF text extraction libraries like PyPDF2 or basic pdfminer read the raw text stream from the PDF, which often doesn't match the visual layout at all. Multi-column text gets interleaved, table cells get read in the wrong order, and headers and footers get mixed into the body content.

The fix is a layout-aware parser. Unstructured.io is currently one of the best open-source options — it understands document structure, identifies elements as titles, paragraph text, tables, and figures, and extracts them correctly with their structural context preserved. LlamaParse is an API-based option that uses a multimodal model to understand the document visually, which handles even the most complex PDF layouts. For table extraction specifically, Camelot or Tabula are purpose-built tools that accurately reconstruct table rows and columns from PDFs.

For enterprise-scale document processing with diverse PDF types — scanned documents, forms, financial statements — a dedicated document intelligence service like Azure Document Intelligence or AWS Textract is often worth the cost because they handle the full range of PDF complexity including handwritten content and irregular layouts.

After extracting with a better parser, clean the output — remove repeating headers and footers that appear on every page, strip page numbers, and validate that table structures are correctly reconstructed before embedding.
