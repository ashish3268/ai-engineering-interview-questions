# Design a Multi-Modal Search System (Text, Image, Video)

## Overview

A multi-modal search system accepts queries in any modality — a text description, an uploaded image, or a video clip — and returns relevant results across all modality types using a unified vector space where text, image, and video content are embedded into comparable representations. The architectural insight that makes this possible is CLIP-style cross-modal embedding: a single embedding space where "a red sports car on a mountain road" as text is represented by a vector close to images and video frames depicting that scene. When a user submits a query, the query understanding layer first determines what the user is searching for and in what modality — a text query of "running shoes" is searching for products, while an uploaded image of a shoe is likely searching for visually similar items — and routes it accordingly. Images are embedded directly; video queries undergo keyframe extraction to produce a representative frame or set of frames for embedding. At serving time, an ANN search over the unified vector index retrieves the top candidates across all content types, a re-ranking pass applies modality-specific boosts and cross-modal consistency checks, and the final ranked list is returned. The system also handles index update latency carefully: newly uploaded content must be searchable within minutes, which requires a real-time indexing path alongside the batch bulk-indexing pipeline used for historical content.

---

## Requirements

### Functional

The system must accept queries in three modalities: natural language text, uploaded images, and video clips. It must return results from all three modality types regardless of query type — a text query can return images and videos; an image query can return text documents and video clips describing the same subject. For image content, the system must also run OCR to extract any text embedded in the image (product labels, signs, memes with text, screenshots) so that the image's textual content is searchable alongside its visual content. For video content, the system must extract keyframes at appropriate intervals, index each keyframe's visual content and the transcript of any audio, and return the video as a result with a timestamp pointing to the most relevant segment. The system must support faceted filtering alongside multi-modal search — a user should be able to search for "vintage camera" and filter by date uploaded, content type, or metadata tags. The query understanding layer must resolve cross-modal intent — an image of a product submitted as a query likely means "find similar products," not "find images that look exactly like this photograph."

### Non-Functional

Search latency must be under 200ms at P95 for all query types including image and video queries, measured from the moment the query arrives at the API to the moment results are returned. The index must contain at least tens of millions of items across all modality types. New content uploaded to the platform must be searchable within 5 minutes of upload to keep the index fresh enough for time-sensitive content. The system must support multiple languages for text queries and text within images (OCR output). Reindexing a piece of content (after edits or metadata updates) must complete without affecting search availability for existing content.

---

## High-Level Architecture

```
                    INDEXING PIPELINE

  New content (text / image / video)
              │
              ▼
       Content Intake
    (validate, store, enqueue)
              │
     ┌────────┼────────────┐
     ▼        ▼            ▼
  Text      Image        Video
 Processing Processing   Processing
   │           │            │
   │         OCR +        Keyframe
   │        CLIP embed    Extract +
   │           │          CLIP embed
   │           │          + transcribe
   └────────┼─────────────┘
            ▼
     Unified Vector Index
     (CLIP embedding space)
            │
            ▼
     Metadata Store (PostgreSQL)
     Inverted Index (Elasticsearch)


                    QUERY PIPELINE

  User Query (text / image / video)
              │
              ▼
       Query Understanding
    (modality detect, intent)
              │
     ┌────────┼────────────┐
     ▼        ▼            ▼
  Text      Image        Video
  Embed     Embed        Keyframe
              │          + embed
              │            │
              └─────┬──────┘
                    ▼
         Hybrid Retrieval
     (ANN search + keyword BM25)
                    │
                    ▼
         Cross-Modal Re-Ranker
                    │
                    ▼
          Business Rules + Filters
                    │
                    ▼
            Results with modality,
            timestamp (video), score
```

---

## Key Components

**CLIP Embedding Model** is the foundational component that makes cross-modal search possible. CLIP (Contrastive Language-Image Pre-training, from OpenAI) and its successors (OpenCLIP, SigLIP, ALIGN) train an image encoder and a text encoder jointly so that a text description and the matching image produce nearby vectors in a shared embedding space. This cross-modal alignment is what allows a text query to retrieve images and a visual query to retrieve textual descriptions — both are represented in the same dimensional space where cosine similarity is a valid relevance signal across modalities. For production use, `ViT-L/14` CLIP or SigLIP-L are strong baselines; domain-specific fine-tuning (for example, fine-tuning on product catalog images and descriptions) significantly improves within-domain retrieval quality.

**Query Understanding Layer** determines what the user is searching for and how to route the query. For text queries, this involves intent classification (is this a navigational query, an informational query, or a visual similarity query?) and language detection. For image queries, the query understanding layer detects whether the user likely wants visually similar items (a product photo → find similar products) or informationally similar content (a photo of a news event → find news coverage of this event) — these have very different optimal retrieval strategies. For video queries, it determines whether to use the visual frames, the audio transcript, or both for the embedding. The query understanding layer also handles query expansion for text queries — converting "red car" into a richer query by detecting that the user is likely looking for product listings rather than generic photographs of red cars.

**Keyframe Extractor** is the bridge between video content and the image-based embedding space. Since it is not practical to embed every frame of a video (a 10-minute video at 30fps has 18,000 frames), the extractor samples frames at intelligent intervals using two strategies: time-based sampling (one frame every N seconds) and scene-change detection (extract a frame at each detected scene boundary, which captures the visual content more compactly than uniform sampling). For a 10-minute video, this typically produces 50–200 representative keyframes. Each keyframe is then embedded using the CLIP image encoder and stored in the vector index alongside the video metadata and the keyframe timestamp, so search results can link to the relevant moment in the video rather than just the video as a whole.

**OCR Pipeline** extracts text from images for cases where the visual content contains text that should be discoverable through text search. Menus, product labels, signs, screenshots, memes, and infographics all contain text that pure visual similarity search would miss. The OCR output is embedded as text using the CLIP text encoder (making it retrievable by text queries in the same unified space) and also indexed in the Elasticsearch inverted index for exact keyword matching. OCR quality varies by image type — printed text in high-resolution images is near-perfect; handwritten text and low-resolution embedded text are substantially harder. The pipeline routes images to different OCR backends based on detected image characteristics: Tesseract for simple printed text, Google Cloud Vision or AWS Textract for complex layouts, and a vision-language model (GPT-4o Vision) for ambiguous cases.

**Unified Vector Index** is the searchable representation of all content. Every piece of content — a text document, an image, or a video keyframe — is represented by one or more embedding vectors in the CLIP embedding space. The index is implemented as an HNSW structure in Faiss (self-hosted) or a managed vector database (Qdrant, Weaviate, or Pinecone). The key design choice is storing all modalities in the same index rather than separate modality-specific indexes — this is what enables cross-modal results in a single ANN query. Modality is stored as metadata alongside each vector so results can be filtered by modality when needed without sacrificing the cross-modal search capability.

**Cross-Modal Re-Ranker** takes the ANN retrieval results (typically 200–500 candidates) and re-scores them with additional cross-modal consistency signals. For a text query retrieving image results, the re-ranker checks that the retrieved image's associated metadata (title, alt text, OCR output) is consistent with the query text — purely visual matches that are textually unrelated get downscored. For image queries retrieving text results, the re-ranker checks that the text result's content describes visual concepts consistent with the query image. The re-ranker also applies modality diversity — if the top 20 ANN results are all images, it boosts the highest-scoring text and video results to ensure modality diversity in the final ranking.

---

## Data Flow

**Indexing pipeline:**
1. New content is uploaded (text document, image, or video) and stored in object storage with a unique content ID
2. The intake service validates the content, writes metadata to PostgreSQL, and enqueues an indexing job
3. For text: the content is chunked if long, embedded using the CLIP text encoder (or a language-specific text encoder for languages with poor CLIP text coverage), and indexed; the full text is also indexed in Elasticsearch for BM25 keyword search
4. For images: the image is embedded using the CLIP image encoder; OCR runs in parallel on the image and its output is embedded and indexed as text; the image hash is computed for deduplication
5. For video: keyframes are extracted via scene-change detection and time-based sampling; each keyframe is embedded using the CLIP image encoder with the video ID and keyframe timestamp as metadata; the audio is transcribed and the transcript is embedded as text and indexed in Elasticsearch; a video-level summary embedding is computed as the mean of all keyframe embeddings
6. All embeddings are upserted to the vector index with the content ID, modality, and rich metadata
7. The indexing status is updated in PostgreSQL to `indexed` with an `indexed_at` timestamp

**Query pipeline:**
1. The user submits a query — text string, image upload, or video clip
2. The query understanding layer detects modality, classifies intent, and determines retrieval strategy
3. The query is embedded: text via CLIP text encoder, image via CLIP image encoder, video via keyframe extraction and mean pooling of the keyframe embeddings
4. Hybrid retrieval runs: ANN search against the unified vector index for semantic similarity, BM25 search against Elasticsearch for keyword matching (primarily for text and OCR-derived text)
5. Results from ANN and BM25 are merged via Reciprocal Rank Fusion (RRF)
6. The cross-modal re-ranker scores the top 200 candidates with cross-modal consistency signals and applies modality diversity
7. Business rules apply: filter by user permissions, date range, content type, or other facet filters
8. The final ranked list is returned with each result's content ID, modality, score, and for video results, the most relevant keyframe timestamp

---

## Workflow Orchestration

The indexing pipeline orchestration differs significantly between real-time (sub-5-minute freshness for new content) and batch (bulk indexing of historical content). The real-time path uses a lightweight queue (SQS or Kafka) — when content is uploaded, the intake service enqueues an indexing job and the indexing worker processes it within seconds to minutes. For video, the keyframe extraction and transcription steps are the longest-running (1–5 minutes for typical short-form video) and run as separate async tasks that feed results back to the orchestrator via Kafka topics. The orchestrator tracks partial completion: a video is marked as `partially indexed` and searchable by its transcript text once transcription completes, then marked as `fully indexed` once keyframe embeddings are also available.

The batch indexing pipeline for historical content or full re-indexing uses Apache Spark on an EMR or Dataproc cluster. The Spark job reads content IDs from PostgreSQL, fetches the raw content from S3, runs the embedding model in batches (CLIP image encoding in batches of 64 images per GPU forward pass), and writes the resulting vectors to the vector index. A full re-index of 100 million items can complete in 4–8 hours depending on cluster size and GPU count. Re-indexing is triggered when the embedding model is updated to a new version — all vectors must be recomputed since the new model's embedding space is not compatible with the old model's.

Temporal is the recommended orchestration framework for the video processing pipeline specifically, because video processing is a multi-step workflow that can take minutes, can fail partway through, and must be resumable without reprocessing completed steps. Temporal's activity-based execution model persists the state of each workflow — if the transcription step succeeds but the keyframe embedding step fails, the retry picks up from keyframe embedding rather than re-running transcription.

---

## Database Design

The system requires five storage layers, each fulfilling a distinct role that justifies its technology.

**Vector Database (Qdrant, Weaviate, or Faiss + serving layer)** is the core retrieval store. It holds the CLIP embedding vectors for every piece of indexed content — one vector per text chunk, one per image, and multiple vectors per video (one per keyframe plus a video-level summary vector). The critical design decision is keeping all modalities in the same collection with a `modality` metadata field rather than separate per-modality collections. This enables cross-modal ANN search in a single query: "find the 200 most similar items to this query image, regardless of whether they are text, image, or video." Modality filtering is applied as a post-retrieval step when the user wants modality-specific results. Qdrant's payload filtering allows modality filtering without degrading ANN search quality. The index is sharded once item count exceeds single-node capacity (roughly 100 million items at 512 dimensions per vector fits on a 256GB memory node).

**Elasticsearch** provides the BM25 keyword search layer for text content and OCR output. Every piece of text content (documents, video transcripts, image OCR output, metadata descriptions) is indexed in Elasticsearch alongside its content ID and modality. This makes the system robust to exact keyword queries where semantic embedding search would fail — searching for a specific product SKU, a person's full name, or a niche technical term. Elasticsearch also handles the faceted filtering layer: date range, content type, language, category, and custom metadata tags are all Elasticsearch filter queries applied after the keyword search.

**PostgreSQL** stores the operational metadata: content records (content ID, owner ID, upload timestamp, indexing status, content type, modality, storage URL, title, description), video records (video ID, duration, keyframe count, transcript availability), OCR result records (image ID, extracted text, OCR confidence, OCR model version), and system event logs (indexing events, reindexing events, serving events). The indexing status transition (uploading → processing → partially indexed → fully indexed) is tracked here and queried by the intake service to check indexing progress. PostgreSQL is also used for access control — which users or roles are permitted to search which content collections.

**Object Storage (S3 or GCS)** stores the raw content files — original images, videos, and text documents. The embedding vectors are never stored in object storage; they live in the vector database. Object storage holds the originals for human review, reprocessing when the indexing pipeline needs to be updated, and for serving the actual search results (the UI displays the image or plays the video from object storage, not from the vector database). Signed pre-authenticated URLs with short TTLs serve content to end users without exposing the full storage path.

**Redis** serves as the serving-time cache: recently computed query embeddings (keyed by query hash, short TTL since query text doesn't change but the user might benefit from freshness), precomputed popular query results (for navigational queries like "iphone 16" that have stable high-traffic result sets), and the query rate limiter token buckets per API key. The query embedding cache is particularly valuable — embedding a query through the CLIP model takes 20–50ms, which is a significant fraction of the 200ms latency budget. Caching the embedding for the last N minutes of popular queries eliminates this cost for repeated queries.

---

## Caching Strategy

The **query embedding cache** in Redis is the most latency-impactful cache. Query embedding through CLIP takes 20–50ms on GPU (longer on CPU), and many popular queries are submitted multiple times within a short window — during a viral event, hundreds of users might search for the same text query or submit very similar images within minutes of each other. The cache is keyed by the SHA-256 hash of the normalized query text or the perceptual hash of the query image (not the exact bytes, since resized versions of the same image should hit the cache). TTL is 5 minutes for text query embeddings (since the same text always produces the same embedding from the same model version) and 2 minutes for image query embeddings (where slight processing differences might produce marginally different embeddings).

The **popular query results cache** stores pre-executed ANN search results for the top-N most frequent queries (as measured by the query log analytics). A background job identifies the top 1,000 queries per hour by frequency and pre-executes them, storing the results in Redis with a 15-minute TTL. These queries hit Redis directly for their ANN results, bypassing the vector database entirely. Hit rates for popular queries can reach 40–60% on platforms with concentrated search patterns, providing a major reduction in vector database load during peak traffic.

The **OCR result cache** stores the extracted text for images that have already been processed. When an image appears in search results and is selected as a query (image-to-image search), the OCR pipeline can retrieve the previously computed OCR output from Redis rather than re-running the OCR model. TTL is 24 hours. This saves 50–200ms per image query that triggers OCR re-use.

What not to cache: access control checks must never be cached in a way that allows a result visible to user A to be served to user B. Every result set must be filtered through the current user's access control list, even if the underlying ANN search results are cached. This means the ANN results can be cached (the vector search output is not access-controlled), but the final result set after ACL filtering is specific to the user and must not be shared across users.

---

## Session Management

Multi-modal search does not require complex session state the way a conversational system does, but it does benefit from two forms of session-level context: **query refinement continuity** (when a user refines a search across multiple queries in a session, each query should inform the next) and **cross-modal query persistence** (when a user uploads an image as a query, that image should be available for repeated use across the session without re-uploading).

Query refinement continuity is handled by maintaining a session search context in Redis. When a user submits a second search within the same session, the system can optionally blend the current query embedding with a weighted version of the prior query's embedding to produce a refined search that is anchored to the session's overall search intent. This is particularly useful for visual search — if a user uploads a photo of a red dress and the results show dresses but not the right style, their second query ("more bohemian style") should be interpreted as a refinement of the original visual query, not an independent text search. The session context TTL is 30 minutes.

For uploaded image and video queries, the query content is stored in temporary object storage (with a 1-hour TTL for cleanup) and a temporary query ID is issued. Subsequent API calls within the session reference the query ID rather than re-uploading the content, which reduces bandwidth and allows the embedding to be cached in Redis against the query ID. This is critical for video queries where the uploaded clip may be several megabytes — re-uploading on each refinement attempt would be prohibitive.

---

## Flow Diagrams

### Query Pipeline

```mermaid
flowchart TD
    A([User submits query]) --> B{Query modality?}
    B -->|Text string| C[Text preprocessing\nNormalize, detect language\nExpand acronyms / synonyms]
    B -->|Image upload| D[Image preprocessing\nResize to CLIP input size\nCompute pHash for cache key]
    B -->|Video clip| E[Video preprocessing\nExtract representative keyframes\nSample or scene-change detection]

    C --> F[Query Understanding\nClassify intent:\nvisual similarity / informational / product\nDetect cross-modal intent]

    D --> G{pHash cache hit?\nRedis: image query embedding}
    G -->|Hit| H[Load cached embedding]
    G -->|Miss| I[CLIP image encoder\nEmbed image\nCache result: TTL 5 min]

    E --> J[CLIP image encoder\non each keyframe\nMean pool → video query embedding]

    F --> K{Text query embedding\ncached in Redis?}
    K -->|Hit| L[Load cached text embedding]
    K -->|Miss| M[CLIP text encoder\nEmbed query text\nCache result: TTL 5 min]

    H --> N
    I --> N
    J --> N
    L --> N
    M --> N

    N[Hybrid Retrieval\nParallel:\nANN search on vector index\n+ BM25 on Elasticsearch\nFiltered by user ACL]

    N --> O{ANN results found?}
    O -->|No results| P[Broaden query\nDrop filters or use\nhigher ef_search parameter\nRetry ANN]
    O -->|Results found| Q[Reciprocal Rank Fusion\nMerge ANN + BM25 results\nTop 200 candidates]

    P --> Q

    Q --> R[Cross-Modal Re-Ranker\nCross-modal consistency check\nModality diversity boost\nFor video: timestamp alignment]

    R --> S[Business Rules + Filters\nFacet filters: date / type / category\nACL final check\nDeduplicate: same content different modality]

    S --> T{Sufficient results\nafter filtering?}
    T -->|< minimum results| U[Fallback retrieval:\nrelax filters\nor return popularity fallback]
    T -->|Sufficient| V[Format results\nAdd modality, score, preview URL\nFor video: keyframe timestamp]

    U --> V

    V --> W[Async: log query + results to Kafka\nFor analytics and training data]
    W --> X([Return ranked results to caller])
```

---

### Indexing Pipeline

```mermaid
flowchart TD
    A([Content upload complete]) --> B[Content Intake Service\nValidate format + size\nStore in S3\nWrite metadata to PostgreSQL\nStatus: processing]
    B --> C{Content type?}

    C -->|Text document| D[Text chunker\nSplit by paragraph / section\nMax 512 tokens per chunk]
    C -->|Image| E[Image ingestion\nParallel: CLIP embed + OCR]
    C -->|Video| F[Video ingestion\nKeyframe extractor\n+ Audio transcription]

    D --> G[CLIP text encoder\nEmbed each chunk]
    G --> H[Also index in Elasticsearch\nfor BM25 keyword search]

    E --> I[CLIP image encoder\nEmbed image]
    E --> J[OCR pipeline\nExtract embedded text\nRoute to Tesseract / Vision API / VLM\nbased on image characteristics]

    J --> K[Embed OCR text\nvia CLIP text encoder]
    K --> L[Index OCR text in Elasticsearch]

    F --> M[Keyframe extraction\nScene-change detection\n+ time-based sampling\n1 frame per scene or per N seconds]
    F --> N[Audio: Whisper transcription\nor cloud STT\nProduce timed transcript]

    M --> O[CLIP image encoder\nEmbed each keyframe\nwith video_id + timestamp metadata]
    O --> P[Compute video summary embedding\nMean pool of all keyframe embeddings]

    N --> Q[Chunk transcript\nEmbed via CLIP text encoder\nIndex in Elasticsearch with timestamps]

    G --> R[Upsert to unified vector index\nModality: text\ncontent_id, chunk_idx]
    I --> R
    K --> R
    O --> R
    P --> R

    H --> S[PostgreSQL: update status\nindexed_at = now\nstatus = indexed]
    L --> S
    Q --> S
    R --> S

    S --> T([Content searchable\nWithin 5 minutes of upload])
```

---

### Cross-Modal Query Intent Resolution

```mermaid
flowchart TD
    A([Image query submitted]) --> B[Query Understanding\nClassify intent]

    B --> C{Detected intent?}
    C -->|Visual similarity: find lookalikes| D[CLIP image encoder\nQuery by visual embedding only\nReturn: visually similar items\nacross all modalities]

    C -->|Product search: find this product| E[CLIP image encoder + OCR\nQuery: visual embedding + OCR text\nReturn: matching products\nwith metadata filters]

    C -->|Informational: what is this?| F[Vision-Language Model\ne.g. GPT-4o Vision\nGenerate text description of image\nEmbed description as text query\nReturn: informational results]

    C -->|Reverse image search: who / what| G[Image hash lookup\nThen visual embedding\nReturn: near-duplicate images\nand metadata-matched content]

    D --> H[Merge and re-rank results\nApply modality diversity]
    E --> H
    F --> H
    G --> H

    H --> I{Enough results?}
    I -->|Yes| J([Return results with intent label])
    I -->|No: broaden search| K[Fall back to visual similarity\nwith relaxed threshold]
    K --> J
```

---

## API Design

The system exposes three API layers: the external search API for end users and platform integrations, internal service APIs for the pipeline components, and a management API for index administration.

### 1. External Search API

```
POST /api/v1/search
Body:    { query_type: "text"|"image"|"video",
           query_text?: "...",
           query_image_url?: "<presigned upload URL>",
           query_video_url?: "<presigned upload URL>",
           filters?: { modality?, date_from?, date_to?, category? },
           count?: 20,
           session_id }
Returns: {
  results: [{
    content_id, modality: "text"|"image"|"video",
    score, rank,
    preview_url,
    title?, description?,
    video_timestamp_seconds?,   — for video results: relevant moment
    retrieval_basis: "visual"|"semantic"|"keyword"|"cross_modal"
  }],
  query_id, latency_ms, total_found
}

POST /api/v1/search/upload                    — get pre-signed URL for query image/video upload
Body:    { content_type: "image/jpeg"|"video/mp4", session_id }
Returns: { upload_url, query_asset_id, expires_at }

GET  /api/v1/search/similar/{content_id}      — find content similar to an indexed item
Query: modality?, count?: 10
Returns: { similar: [{ content_id, modality, score }] }
```

JWT authentication is required for all search endpoints. For anonymous search (guest users), a short-lived token scoped to the permitted public content collection is issued at session start. Rate limiting is enforced per user (60 searches per minute) and per API key (10,000 per minute for platform integrations).

### 2. Internal Service APIs

```
POST /internal/v1/embed/text
Body:    { texts: ["..."], model?: "clip-l14"|"multilingual-clip" }
Returns: { embeddings: [[...]], model_version, dimensions }

POST /internal/v1/embed/image
Body:    { image_urls: ["..."] }
Returns: { embeddings: [[...]], model_version }

POST /internal/v1/embed/video
Body:    { video_url, strategy: "scene_change"|"uniform"|"both" }
Returns: { keyframe_embeddings: [{ timestamp_s, embedding }],
           summary_embedding, keyframe_count }

POST /internal/v1/ocr
Body:    { image_url, backend?: "auto"|"tesseract"|"vision_api"|"vlm" }
Returns: { extracted_text, confidence, language, word_positions }

POST /internal/v1/retrieve
Body:    { query_embedding, top_k: 200, filters?: { modality, date_range },
           user_id, collection_id }
Returns: { candidates: [{ content_id, modality, score, metadata }] }

POST /internal/v1/rerank
Body:    { query_text?, query_embedding, candidates, query_modality }
Returns: { ranked: [{ content_id, modality, rerank_score, basis }] }
```

### 3. MCP Tool Calling and Management API

The system exposes an MCP-compatible tool API so that external LLM agents can search the content index as part of a broader reasoning task.

```
GET  /mcp/v1/tools                            — MCP tool discovery
POST /mcp/v1/tools/call
Body:    { name: "search_content", arguments: { query, modality_filter?, count? } }
Returns: { content: [{ type: "text", text: "result: ..." }] }

POST /admin/v1/index/reindex/{content_id}     — trigger reindex for specific content
POST /admin/v1/index/rebuild                  — schedule full index rebuild
GET  /admin/v1/index/status                   — indexing queue depth + freshness metrics
PUT  /admin/v1/index/model                    — update embedding model version
Body:    { model_version, rollout_percentage: 10 }
Returns: { scheduled: true, estimated_completion_hours: 6 }
```

---

## API Gateway & Load Balancing

The search API handles a mix of small-payload text queries and large-payload image and video uploads in a single endpoint. The gateway must handle this divergence without applying a uniform payload size limit that would reject video clip queries. The solution is to separate the upload flow from the search flow: large media files are uploaded to object storage via a pre-signed URL (returned by the `/search/upload` endpoint), and the search request itself contains only the URL reference. This keeps the search API payload small regardless of content type and avoids the gateway becoming a bottleneck for large file transfers.

The embedding service is the primary internal bottleneck — CLIP image encoding takes 20–50ms per image on GPU and cannot be parallelized beyond the batch size supported by the GPU. The gateway throttles image query requests per API key to prevent a single client from saturating the embedding GPU fleet. Text query embedding is faster and cheaper; the per-key limit is 10x higher for text queries than for image or video queries. Rate limiting is implemented as a token bucket in Redis with separate buckets per modality type.

Circuit breakers wrap the vector database and the Elasticsearch cluster. If the vector database circuit is open (the ANN index is unavailable), the system falls back to pure Elasticsearch BM25 search — quality is significantly lower for visual queries but the service remains available. A text query can be served entirely from Elasticsearch without any vector index access, so pure text search degrades gracefully. Image and video queries cannot be served without the vector index; they return a graceful error during index outages rather than a low-quality text-only approximation.

TLS 1.3 is enforced at the gateway. The pre-signed upload URLs used for query media are HTTPS-only with 15-minute expiry. The signed URL includes the query asset ID and session token in the URL path so the storage layer can validate that the upload corresponds to a legitimate search session. HSTS is set on all external endpoints with a one-year max-age. mTLS between the API gateway and internal services (embedding service, vector database, OCR service) uses short-lived certificates from Vault PKI, renewed every 24 hours.

---

## Key Design Decisions & Trade-offs

**Unified vector index vs. per-modality indexes.** Storing all modalities in a single vector index enables cross-modal search in a single ANN query and is simpler to maintain. The trade-off is that the modality-specific recall may be slightly lower — the ANN index uses a single distance metric across all modalities, and items near the query in the joint space may be dominated by one modality. The alternative, per-modality indexes with a merge step, allows tuning ANN parameters per modality but requires combining results from N separate queries and adds serving complexity. For most use cases, the unified index with modality filtering produces adequate recall, and the cross-modal search capability justifies the small per-modality recall cost.

**CLIP embeddings vs. modality-specific specialized models.** CLIP produces comparable embeddings across text and images by design, enabling cross-modal search. But it is not the best text encoder available (dedicated text embedding models like BGE or E5 are better for pure text retrieval) and not the best image encoder available for domain-specific tasks. The trade-off is cross-modal capability versus within-modality retrieval quality. The right answer depends on how much cross-modal search is in the product's user journey — if 90% of queries are text-to-text and 10% are cross-modal, a hybrid approach (CLIP for cross-modal, a separate text encoder for text-to-text search, with separate indexes merged at retrieval time) may produce better overall quality at the cost of significant complexity.

**Keyframe extraction granularity.** More keyframes per video improves retrieval recall (more of the video's visual content is indexed) but increases storage costs, indexing time, and the number of results that point to the same video. Scene-change detection produces a compact representation that captures the visual diversity of the video, while uniform sampling ensures no long monotonous segment is missed. The combination of both — scene-change frames plus one frame per N seconds as a baseline — is the production approach for platforms where recall matters more than storage efficiency.

**Index update latency vs. consistency.** Making content searchable within 5 minutes requires an always-on indexing worker that processes jobs immediately as they arrive. This conflicts slightly with the desire for batch-efficient indexing (processing many items at once uses GPU batching more efficiently than processing them one at a time). The resolution is to buffer jobs for up to 60 seconds and process them in micro-batches — 30–60 items processed together achieve GPU utilization close to large-batch efficiency while still meeting the 5-minute freshness SLA for all items in the batch.

**Re-ranking across modalities.** Applying a unified ranking score to cross-modal results is tricky — a cosine similarity of 0.85 between a text query and an image result does not mean the same thing as a 0.85 similarity between two text items. Modality-specific calibration is needed to make scores comparable across modalities. The re-ranker applies per-modality scaling factors (learned from human relevance judgments) so that an image result at raw score 0.85 and a text result at raw score 0.75 are calibrated to the same relative relevance level before the final ranking is produced.

---

## Failure Modes & Mitigations

**CLIP embedding space mismatch after model update.** Upgrading the embedding model (for example, moving from CLIP ViT-L/14 to SigLIP-L) requires re-indexing all content because the new model's vectors are not comparable to the old model's vectors — querying with a new-model embedding against an old-model index returns meaningless results. Mitigation: maintain two vector indexes during the transition — the old model's index continues serving traffic while the new model's index is built by the batch re-indexing pipeline. Traffic is cut over to the new index only after re-indexing is complete and offline evaluation confirms the new model improves retrieval quality. The re-indexing pipeline must support this blue-green index swap without taking the search service offline.

**OCR producing low-quality text for key images.** Images with poor OCR quality (handwritten text, unusual fonts, low resolution) may produce garbage OCR output that pollutes the text index with noise. Mitigation: OCR confidence scores are stored alongside the extracted text. Low-confidence OCR output is indexed in the vector store (where the embedding is robust to imperfect input) but excluded from the Elasticsearch text index (where exact garbage strings would create false positive keyword matches). Content with OCR confidence below a threshold is flagged for potential manual metadata enrichment.

**Query embedding drift after model update.** If the embedding model is updated mid-index (new content is indexed with the new model while old content is still indexed with the old model), ANN search produces inconsistent results where old-model items and new-model items are not comparable. Mitigation: never update the embedding model on new content until the full re-indexing sweep is complete. Maintain an `embedding_model_version` field on every vector record; refuse to include vectors from different model versions in the same ANN search result.

**Video transcription failure leaving audio content unsearchable.** Audio transcription can fail for videos with unusual accents, heavy background noise, or language detection errors. Mitigation: if transcription fails, the video is still indexed via its keyframe embeddings (visual content is searchable), but the video is tagged in PostgreSQL as `transcript_failed` so administrators can prioritize re-processing. The keyframe-based index is available immediately; transcript-based search catches up when the transcription retry succeeds.

**Index update latency spike during high upload volume.** If many users upload content simultaneously (a viral event, a product launch), the indexing queue depth can grow and freshness SLA breaches occur. Mitigation: the indexing worker fleet autoscales based on queue depth using Kubernetes HPA on a custom metric (queue depth per worker). Pre-provisioned burst capacity is maintained at 2x the steady-state fleet size and can be activated within 2 minutes to handle sudden upload spikes.

---

## Scaling Considerations

The vector index is the most memory-intensive component and the first to hit resource limits as content volume grows. At 100 million items (each with a 512-dimensional CLIP embedding), the raw vector data is roughly 200GB. With HNSW graph overhead, total memory requirement is 400–600GB. This exceeds single-node capacity and requires index sharding. Category-based sharding (one shard per major content category) is preferable to random sharding because it avoids fan-out to all shards for category-filtered queries. The search layer is updated to fan out only to shards relevant to the query's filter scope.

The CLIP embedding service scales horizontally by adding GPU instances. Each instance handles batches of embedding requests; the load balancer distributes requests using least-connections routing to avoid overloading instances that are already mid-batch. Image embedding is more GPU-intensive than text embedding — separate scaling groups for image and text embedding allow right-sizing each independently. During indexing backlog events (post-model-update re-indexing), the embedding fleet can be temporarily scaled up and scaled back down after the backlog clears.

Elasticsearch for BM25 and metadata search scales via standard Elasticsearch cluster expansion — adding data nodes increases storage and query throughput proportionally. The video transcript index grows fastest (transcripts are often longer than image metadata), so partition counts for that index should be sized generously from the start. Elasticsearch's built-in shard allocation handles load distribution automatically as nodes are added.

---

## Tech Stack

Python is the primary language for the indexing pipeline and serving backends. PyTorch runs the CLIP models (both for batch indexing via TorchServe and for real-time embedding via an async FastAPI service). OpenAI's `openai-clip` package and Hugging Face's `transformers` library both provide CLIP model implementations; for production, wrapping the model in NVIDIA Triton Inference Server enables dynamic batching and maximizes GPU utilization. FastAPI handles the serving-time embedding and search APIs.

For the OCR pipeline, Tesseract (via pytesseract) handles simple printed text, Google Cloud Vision API handles complex layouts, and GPT-4o Vision handles the ambiguous cases where understanding context around the text improves extraction quality. The routing logic that decides which backend to use is based on a lightweight image quality and layout classifier.

For keyframe extraction, PySceneDetect handles scene-change detection and FFmpeg handles the actual frame extraction. OpenAI's Whisper (large-v3) handles audio transcription for self-hosted deployments; AWS Transcribe or Google Speech-to-Text are managed alternatives. Qdrant is the vector database for the unified CLIP embedding index. Elasticsearch 8.x handles BM25 and faceted filtering. PostgreSQL stores operational metadata. Redis on ElastiCache handles the query cache. Kafka handles the event streams for indexing jobs and query analytics.

---

## Cost Considerations

The CLIP embedding cost is the primary indexing cost. Embedding 100 million images through CLIP ViT-L/14 on a single A100 GPU takes roughly 400 hours (at ~70 images/second throughput per GPU) — about 17 days on a single GPU. A fleet of 10 A100s completes this in under 2 days at roughly $3,000–$4,000 in GPU compute costs. After the initial bulk indexing, incremental costs are much lower — new content uploads drive incremental embedding jobs that run on a smaller steady-state fleet.

Video processing costs are dominated by transcription and keyframe embedding. A 10-minute video at scene-change sampling produces 50–100 keyframes (each embedded at CLIP cost) plus Whisper transcription (under $0.01 at current API pricing). At 1 million new videos per day at 10 minutes average length, transcription costs roughly $10,000/day using the cloud API. Self-hosted Whisper on GPU is substantially cheaper at scale — a single A10G GPU handles roughly 1,000 minutes of audio per hour, bringing the unit cost to under $0.001 per minute.

The vector index storage cost scales with item count and dimensionality. 100 million 512-dimensional CLIP embeddings stored in Qdrant on a 512GB memory instance costs roughly $2,000–$3,000/month for the instance. Quantizing the vectors to 8-bit integer precision (which CLIP quality survives with minimal recall degradation) reduces memory requirement by 4x, enabling the same 100 million items on a 128GB instance at $600–$800/month — a meaningful cost reduction at scale.

---

## Monitoring & Observability

**Retrieval quality metrics** are the north-star for the search system: precision@K (fraction of top-K results that are relevant to the query) and recall@K (fraction of all relevant items that appear in the top-K results). These are measured offline on a held-out benchmark of human-judged query-result pairs. Alert when either metric declines by more than 3% after an index update or model change. Online proxies for quality (click-through rate on search results, result refinement rate, zero-result query rate) provide continuous production quality monitoring without requiring a human judgment panel.

**Index freshness** measures the time from content upload to when the content is searchable. Track the P95 and P99 time-to-indexed per content type (text, image, video). Alert when P95 time-to-indexed for images exceeds 3 minutes or for videos exceeds 15 minutes. The indexing queue depth in Kafka is a leading indicator — when queue depth grows beyond a 2-minute processing backlog, freshness SLA breaches are imminent and the embedding fleet should autoscale.

**Search latency** at P95 and P99 per query modality and per endpoint. Image and video queries have higher latency variance than text queries (because they require on-demand embedding rather than cached text embeddings), so their P99 needs to be monitored separately. Alert when P95 image query latency exceeds 300ms — this typically indicates the CLIP embedding service or the ANN index is under load. Trace individual queries with attribution to each pipeline step (embedding time, ANN time, BM25 time, re-ranking time, filter time) to pinpoint the bottleneck.

**OCR quality drift** is a less obvious monitoring requirement but important for maintaining text-within-image search quality. Track the distribution of OCR confidence scores over time; a decline in average OCR confidence may indicate a change in the types of images being uploaded (more low-resolution images, more handwritten text) that the current OCR routing logic is not handling optimally. Zero-text OCR results on images that visually appear to contain text (detected via a lightweight presence-of-text classifier) should alert.
