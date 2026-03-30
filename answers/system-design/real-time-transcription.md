# Design a Real-Time AI Transcription System for Concurrent Audio Streams

## Overview

A real-time transcription system converts live audio from multiple concurrent streams into accurate, formatted text with speaker labels, delivering the transcript to clients as it is produced — not after the fact. The system accepts audio streams via WebSocket from web browsers, mobile apps, or telephony integrations, passes each stream through a pipeline of voice activity detection, streaming ASR (automatic speech recognition), speaker diarization to attribute utterances to specific speakers, punctuation and sentence formatting restoration, and optionally multi-language detection — delivering interim transcript updates within 300–500ms of the audio being spoken, with a final corrected transcript published after each utterance finalizes. The design target is under 500ms of lag between audio being spoken and the corresponding interim transcript reaching the client. The system must handle thousands of concurrent streams without cross-stream interference or latency degradation, and must produce output in multiple subtitle and transcript formats for downstream consumption.

---

## Requirements

### Functional

The system accepts live audio streams from clients via WebSocket or a WebRTC media relay. Each stream is an independent transcription session associated with a meeting, call, or broadcast. The system produces interim transcript segments — words and phrases that may still be revised — in near-real-time as audio arrives, and finalizes each segment once ASR has enough context to commit. Finalized segments are accurate, punctuated, and formatted. Speaker diarization labels each segment with a speaker identifier (Speaker 1, Speaker 2, or a named speaker if enrollment is available). Multi-language detection identifies the language of each utterance and routes it to the appropriate language-specific model. The system accepts manual speaker name assignments from the client and maps them to speaker identifiers retroactively across the transcript. The system produces output in multiple formats: streaming JSON for application consumption, SRT and VTT subtitle files for video overlays, and a final clean transcript document on session close. Error correction runs on finalized segments to fix common ASR errors, normalize numbers and proper nouns, and resolve speaker confusion.

### Non-Functional

The end-to-end latency target — from audio being captured at the microphone to the interim transcript arriving in the client's browser — must be under 500ms. Achieving this requires careful accounting of each latency component: 20–30ms audio chunk buffering, 50–100ms network transmission, 100–200ms ASR inference for partial transcription, 50–100ms formatting and delivery. Accuracy must be high enough for professional use: Word Error Rate (WER) under 10% for clear speech in a supported language, with WER degrading gracefully for heavily accented speech or noisy environments rather than failing entirely. The system must scale to thousands of concurrent streams without any cross-stream interference — each stream is isolated in its own processing context. Transcript data must be handled with appropriate privacy controls: audio and transcript content belong to the session owner and must not be accessible to other users.

---

## High-Level Architecture

```
                         CLIENT SIDE

  Audio Source (mic / media / telephony)
             │
             ▼
     Audio Encoder (Opus/PCM)
     WebSocket Client
             │
             ▼
  ─── NETWORK ───────────────────────────

                         EDGE / GATEWAY

      WebSocket Gateway
    (connection management,
      auth, session routing)
             │
             ▼
  ─── STREAM ROUTING ─────────────────────

                    TRANSCRIPTION PIPELINE
                    (per-stream, isolated)

   Audio Buffer           Stream State
   (ring buffer)       (Redis per stream_id)
        │                      │
        ▼                      │
  Voice Activity              │
  Detector (VAD)              │
        │                     │
        ▼                     │
  Streaming ASR Engine   ◄────┘
  (Deepgram / Whisper)
        │
   ┌────┴────────────┐
   ▼                 ▼
Interim          Finalized
Transcript      Transcript
   │                 │
   │           ┌─────┴────────────┐
   │           ▼                  ▼
   │     Punctuation &       Speaker
   │     Formatting         Diarization
   │     Model              (pyannote)
   │           │                  │
   └──────┬────┘                  │
          ▼                       │
   Language Detector         Speaker Labels
   (classify language)            │
          │                       │
          └──────────┬────────────┘
                     ▼
              Transcript Store
           (PostgreSQL + Redis)
                     │
                     ▼
         WebSocket Push to Client
          (interim + finalized)
                     │
                     ▼
             Format Generator
          (SRT / VTT / JSON / PDF)
```

---

## Key Components

**WebSocket Gateway** manages all client connections, authenticates each session via JWT at the handshake, routes audio frames to the correct per-stream processing pipeline, and pushes transcript events back to the connected client. The gateway is a thin layer — it does not do any ASR processing itself. It maintains a mapping of WebSocket connection IDs to stream IDs, forwards binary audio frames to the stream processing queue, and multiplexes outbound transcript events back to the originating connection. A persistent WebSocket connection is preferable to HTTP chunked streaming because WebSocket has lower per-frame overhead for the continuous bidirectional audio flow, and because the same connection carries both inbound audio and outbound transcript events.

**Voice Activity Detector (VAD)** runs on each incoming audio stream to detect speech onset and offset. Without VAD, the ASR engine would process silence and background noise alongside speech, wasting compute and producing garbage interim transcripts during quiet periods. Silero VAD is the standard lightweight choice — it runs in real-time with sub-10ms inference latency per 30ms audio chunk and has good accuracy across accents and noise conditions. The VAD serves a second purpose: it provides natural chunking points for the ASR. Rather than sending a continuous audio stream to the ASR engine, the system sends speech segments (from speech onset to offset) which produces cleaner transcript boundaries and reduces ASR confusion from mid-utterance context shifts.

**Streaming ASR Engine** converts audio to text in near-real-time. The two dominant options are Deepgram's streaming API and a self-hosted Whisper deployment. Deepgram's WebSocket-based streaming API accepts continuous audio and returns partial transcript updates as words are recognized, with latency between audio arrival and partial transcript output of roughly 100–200ms. It also provides word-level timestamps and confidence scores per token, which are essential for diarization alignment and error correction. Self-hosted Whisper (specifically faster-whisper, the CTranslate2-optimized variant) provides higher accuracy — particularly for technical vocabulary, accented speech, and low-resource languages — but does not support true streaming: it processes complete utterance segments after VAD closes them. For applications where the interim latency budget is tight and streaming partials are required, Deepgram is the right choice. For transcription workflows where a few hundred milliseconds of additional delay is acceptable in exchange for higher accuracy (medical transcription, legal proceedings), server-side Whisper wins.

**Speaker Diarization** assigns each transcript segment to a speaker identity. The standard library for open-source diarization is pyannote.audio — it uses a neural speaker embedding model and a clustering algorithm to group audio segments by speaker identity, then aligns the speaker labels with the ASR transcript timestamps. Diarization runs in parallel with transcription rather than in series — audio chunks are processed through the diarization pipeline concurrently with the ASR pipeline, and the resulting speaker timeline is merged with the transcript at the finalization step. The key timing constraint is that diarization typically requires 3–5 seconds of audio context to make accurate speaker assignments, which means speaker labels cannot be applied to interim transcripts — they are applied to finalized segments after enough context has accumulated.

**Punctuation and Formatting Model** restores punctuation and sentence structure to the raw ASR output. ASR engines produce a stream of words without punctuation ("hi everyone today we are going to discuss the quarterly results"), and the punctuation model converts this to natural text ("Hi everyone. Today we are going to discuss the quarterly results."). Deepgram has punctuation restoration built in as a post-processing option. For self-hosted pipelines, a dedicated punctuation restoration model (fine-tuned BERT or a small LLM with a punctuation insertion prompt) handles this step. Punctuation quality matters significantly for readability — transcripts without punctuation are technically accurate but cognitively demanding to read.

**Multi-Language Detector** identifies the language of each finalized utterance and routes future audio chunks from that stream to the language-appropriate ASR model. Language detection runs on the first few seconds of audio (or the first finalized segment) using a classifier like langdetect or Whisper's built-in language detection. For multilingual meetings where speakers switch between languages, language detection runs continuously with a switching hysteresis (requiring 3 consecutive segments in a new language before switching models, to avoid mis-routing due to code-switching within a single utterance).

**Error Correction** runs as a post-processing step on finalized segments. It uses a small LLM (GPT-4o mini or a fine-tuned T5) with a prompt that includes the raw ASR output, the speaker's language, and the recent conversation context, and produces a lightly corrected version that fixes obvious ASR errors (homophones, proper nouns, technical terms) while preserving the meaning. Error correction is the step where domain adaptation matters most — a medical transcription system should have error correction models fine-tuned on medical vocabulary to catch "ilium" vs. "ileum" confusions that a general model would miss.

---

## Data Flow

1. A client opens a WebSocket connection to the gateway, sending a JWT in the handshake headers along with session metadata (meeting ID, expected language, speaker enrollment IDs if any).
2. The gateway authenticates the token, creates a stream record in Redis keyed by stream ID (containing session metadata, connection state, and rolling audio buffer reference), and confirms the connection.
3. The client begins streaming audio frames — Opus-encoded chunks at 20ms intervals are the standard. The gateway forwards each frame to the stream's processing queue.
4. The VAD processes each 30ms audio chunk and determines speech/non-speech. Speech onset triggers a "segment open" event. Speech offset (after 400ms of silence) triggers a "segment close" event.
5. While a speech segment is open, audio chunks are forwarded to the streaming ASR engine. Deepgram returns interim transcript events for each recognized word or phrase, which the gateway pushes back to the client as `partial_transcript` WebSocket events.
6. Simultaneously, the same audio chunks are sent to the diarization pipeline, which builds a speaker timeline using the pyannote embedding model.
7. When VAD closes the segment, the full audio for the segment is passed to the finalization pipeline: ASR produces the final committed transcript for the segment, the punctuation model adds sentence structure, and the diarization model assigns a speaker label from the speaker timeline.
8. For multilingual sessions, the language detector classifies the finalized segment's language. If the language differs from the current stream's active language, the model routing is updated for the next segment.
9. The finalized, punctuated, diarized segment is written to PostgreSQL (as a permanent transcript record) and to Redis (as a rolling active transcript for the session).
10. The finalized segment is pushed to the client as a `final_transcript` WebSocket event, which replaces the interim transcript in the client's display.
11. On session close, the format generator reads all finalized segments from PostgreSQL and produces SRT, VTT, and clean-text output files, stored in S3 and linked from the session record.

---

## Workflow Orchestration

The transcription pipeline is a streaming, real-time workflow — not a batch DAG. The orchestration challenge here is managing per-stream state and ensuring that the three parallel pipelines (ASR, diarization, and formatting) stay synchronized without adding latency through coordination overhead.

Each audio stream is processed by an independent pipeline worker that owns the VAD, ASR, diarization, and formatting steps for that stream. The worker is a long-lived async Python coroutine (using asyncio) that processes audio chunks from the stream's queue. This per-stream worker model eliminates cross-stream coordination — each stream's pipeline runs independently, and adding streams just means spawning additional workers. The worker lifecycle mirrors the WebSocket connection lifecycle: created when the connection opens, torn down when it closes.

Within the worker, the ASR and diarization steps run in parallel using asyncio task concurrency. The same audio chunk is dispatched to both the ASR endpoint and the diarization embedding service simultaneously. The worker waits for both results before producing the finalized segment. The parallelism eliminates the sequential cost of running ASR and then diarization — they overlap with a typical wall-clock saving of 50–100ms per segment.

The finalization step runs on a separate asyncio task that accumulates a buffer of finalized segments and applies error correction in small batches (3–5 segments at a time), rather than one segment at a time, to improve LLM efficiency. The corrected segments are pushed back to the main transcript stream and merged with the published transcript. The client receives a `correction` event for any segment that changes after finalization, which the UI handles by replacing the segment text.

There is no need for a DAG orchestrator like Airflow or Prefect here. The per-stream worker model with asyncio concurrency is the right level of abstraction — lightweight enough for thousands of concurrent streams, simple enough to debug when a specific stream's pipeline gets stuck.

---

## Database Design

Real-time transcription requires three storage layers: a fast in-flight store for active stream state, a durable store for completed transcripts, and an object store for audio recordings and output files.

**Redis** is the hot-path store for every active stream. The stream state in Redis includes the WebSocket connection ID and gateway instance (so transcript events can be routed back to the right connection), the rolling transcript buffer (the last 50 finalized segments for the active session, used by the error correction model for context), the VAD state machine (current speech/non-speech state, timestamp of last speech onset), the diarization speaker map (mapping speaker IDs assigned by pyannote to display names), and stream processing metrics (segment count, total audio seconds, current WER estimate). Redis's sub-millisecond reads and writes are essential here — the pipeline worker reads and writes stream state on every audio chunk. TTL on stream state keys is set to 30 minutes beyond the last activity, providing headroom for brief network interruptions without losing session state.

**PostgreSQL** is the durable transcript store. Each session is a row in the sessions table with metadata (user ID, meeting ID, start time, end time, language, model used). Each finalized segment is a row in the segments table referencing the session, with its text, speaker label, start timestamp, end timestamp, confidence score, and error-correction status. The timestamp columns are the primary indexes — the most common query is "all segments for session X ordered by start time," which is a simple table scan on a small dataset per session. For large deployments with millions of sessions, partitioning the segments table by created_at month keeps query performance predictable. PostgreSQL's JSONB column on each segment row stores raw metadata from the ASR engine (per-word timestamps, confidence scores, detected language) without requiring schema changes when the ASR provider changes its response format.

**Object Store — S3** holds audio recordings (if recording is enabled) and generated output files (SRT, VTT, JSON, PDF). Audio files are write-once, stored with server-side encryption, and accessed only by the session owner. Output files are generated on session close, stored with a 30-day TTL for download, and linked from the session record in PostgreSQL. S3's lifecycle policies automatically expire old recordings per the configured retention period without any application-level cleanup.

**In-Memory per-Worker Cache** — each stream worker maintains a small in-process cache of the speaker diarization model's embedding index for the current session. Rather than re-running the full speaker embedding for every new audio segment, the cache holds the centroid embeddings for each identified speaker and performs fast cosine similarity lookup for speaker assignment. This in-process cache is lost when the worker restarts (stream interruption), but can be rebuilt from the diarization embedding data stored in Redis for the session.

---

## Caching Strategy

The ASR model itself is the most important cache in this system — not a data cache, but a model weights cache. Whisper or the diarization model loaded into GPU memory at worker startup is the "cache" that eliminates the cold-start penalty. Workers are kept warm (not spun up on demand) specifically to keep model weights resident in GPU memory. A cold model load for Whisper Large-v3 takes 5–10 seconds — unacceptable for a real-time session that needs to begin transcribing immediately. The worker pool is sized to keep a minimum of N pre-warmed workers available, where N is determined by the peak concurrent stream target.

Language model results for punctuation restoration are cached at the segment level. If a segment with identical raw ASR text has been punctuated before (common for meeting boilerplates like "let's get started," "thank you for joining"), the cached result is returned without calling the punctuation model. The cache key is a hash of the raw transcript text. TTL is 24 hours. At typical meeting volumes where participants repeat common phrases, cache hit rates of 10–20% on the punctuation model are realistic.

Session transcript summaries for the error correction model's context window are cached in Redis. Rather than fetching the last 50 segments from PostgreSQL on every error correction call, the rolling transcript buffer in Redis serves as a hot cache for recent context. New segments are appended to the Redis buffer and the oldest are trimmed to maintain a fixed window size. PostgreSQL is authoritative for the full session history, but the correction model only needs recent context.

Error-corrected output files (SRT, VTT) for a session are cached in Redis for 1 hour after generation. If a user requests the SRT file multiple times (common during editing workflows), the cached version is served. After the TTL expires, the file is served from S3. This avoids redundant S3 reads for recently completed sessions.

---

## Session Management

Transcription sessions have a lifecycle defined by the audio stream: they begin when the WebSocket connection opens and end when it closes (or when an explicit end-session signal is sent). The session is the unit of isolation — all transcript data, speaker state, and processing context belong to the session.

Session creation happens at WebSocket handshake time. The JWT is validated, the user ID is extracted, and a session record is created in PostgreSQL with status "active" and a session UUID. The session UUID is the key used to look up stream state in Redis and segment data in PostgreSQL throughout the session. The session record is created synchronously — the WebSocket handshake is not completed until the session record exists, ensuring every audio frame received on a connection has an associated session.

Active session state in Redis is keyed by session ID with a sliding TTL of 5 minutes. The TTL resets with each audio frame received — an active stream never expires. If a client's network drops, the TTL begins counting down. If the client reconnects within the TTL window and presents the same session ID (sent by the client or recovered from a cookie), the session resumes from where it left off — the rolling transcript buffer and diarization state are intact. If the reconnection is after the TTL expires, a new session is created and the user sees a fresh session start rather than a continuation.

Session termination is triggered by the WebSocket close event, an explicit end-session API call, or a TTL expiry. On termination: the session status in PostgreSQL is updated to "complete" with the end timestamp, the format generator is enqueued to produce output files, and the Redis stream state is cleaned up. The audio recording (if enabled) is finalized in S3. The client receives a `session_ended` event with links to the generated output files.

For multi-participant sessions (a meeting where multiple attendees stream audio from their individual microphones and all contribute to the same transcript), each participant's audio stream is a separate WebSocket session, all associated with the same meeting ID. The meeting-level transcript is assembled by merging the per-participant segments in timestamp order, using diarization speaker IDs as the participant identifiers. The meeting transcript store in PostgreSQL has a meeting ID foreign key on the segments table for this join.

---

## Flow Diagrams

### Streaming Transcription Pipeline

```mermaid
flowchart TD
    A([Client opens WebSocket\nJWT in handshake headers]) --> B[Gateway authenticates JWT\nCreate session in PostgreSQL\nInit stream state in Redis]
    B --> C{Authentication\nvalid?}
    C -->|No| D([Return 401\nClose WebSocket])
    C -->|Yes| E([WebSocket established\nBegin audio streaming])

    E --> F[Client streams Opus audio\n20ms chunks continuous]
    F --> G[Gateway forwards to\nstream processing queue]
    G --> H[Stream worker dequeues chunk]
    H --> I[VAD processes 30ms frame]
    I --> J{Speech detected?}
    J -->|Non-speech / silence| K[Discard frame\nDo not send to ASR]
    K --> F
    J -->|Speech onset| L[Open segment buffer\nTimestamp segment start]
    J -->|Speech continues| M[Append to open segment]

    L --> N[Send audio to Streaming ASR\nDeepgram WebSocket API\nin parallel]
    M --> N
    N --> O{ASR returns\npartial result?}
    O -->|Partial transcript| P[Push partial_transcript event\nto client via WebSocket\nShow interim text]
    P --> F

    J -->|Speech offset\n400ms silence| Q[Close segment buffer\nSegment complete]
    Q --> R[Send complete segment\nto ASR for final transcript]
    Q --> S[Send segment audio\nto diarization pipeline\npyannote.audio]

    R --> T[Await ASR final\nconfidence + timestamps]
    S --> U[Await speaker embedding\ncluster assignment]

    T --> V[Punctuation & formatting\nmodel on ASR text]
    V --> W[Language detector\nclassify segment language]
    W --> X{Language changed\nfrom previous?}
    X -->|Yes + hysteresis met| Y[Update stream language\nRoute next segment to\nlanguage-specific ASR model]
    X -->|No change| Z[Continue current model]

    Y --> AA[Merge ASR final + speaker label\nfrom diarization result]
    Z --> AA
    U --> AA

    AA --> AB[Write finalized segment\nto PostgreSQL + Redis buffer]
    AB --> AC[Push final_transcript event\nto client via WebSocket\nReplaces interim text]
    AC --> AD{Segment count\nmod 5 == 0?}
    AD -->|Yes| AE[Error correction batch\nLLM on last 5 segments\nwith context window]
    AD -->|No| AF([Continue streaming])
    AE --> AG[Push correction events\nfor any changed segments]
    AG --> AF
```

---

### Session Lifecycle and Reconnection

```mermaid
flowchart TD
    A([Client connects\nwith session_id header]) --> B[Gateway checks Redis\nfor existing session state]
    B --> C{Existing session\nin Redis?}

    C -->|No - new session| D[Create session in PostgreSQL\nstatus = active\nInit Redis state with TTL=5min]
    D --> E([Begin audio streaming])

    C -->|Yes - session active| F[Verify session belongs\nto authenticated user]
    F --> G{Ownership\nvalid?}
    G -->|No| H([Return 403\nClose WebSocket])
    G -->|Yes - reconnection| I[Resume session\nLoad diarization state\nfrom Redis]
    I --> J[Push missed_segments event\nto client: segments produced\nduring disconnection]
    J --> E

    E --> K[Continuous audio streaming\nand transcription]
    K --> L{WebSocket closes?}
    L -->|Clean close| M[Update session status\nPostgreSQL: complete]
    L -->|Network drop| N[Session remains active\nin Redis with sliding TTL]
    N --> O{Client reconnects\nwithin TTL?}
    O -->|Yes| A
    O -->|No - TTL expired| M

    M --> P[Enqueue format generation job\nSQS: produce SRT + VTT + JSON]
    P --> Q[Format generator reads\nall segments from PostgreSQL\nordered by start_time]
    Q --> R[Generate SRT file\nGenerate VTT file\nGenerate clean transcript JSON]
    R --> S[Upload to S3\nLink to session record]
    S --> T([Send session_ended event\nto client with download links])
```

---

### Error Correction and Finalization

```mermaid
flowchart TD
    A([Segment finalized by ASR]) --> B[Add to rolling correction\nbuffer in Redis\nmax 50 segments]
    B --> C{Buffer has\n5 new unfixed segments?}
    C -->|No| D([Wait for more segments])
    C -->|Yes| E[Build correction context\nlast 10 finalized segments\nas few-shot context]

    E --> F[LLM error correction call\nGPT-4o mini\nFix homophones, proper nouns,\ntechnical vocab, speaker mix-ups]
    F --> G[Parse correction output\ndiff against original]
    G --> H{Any segments\nchanged?}
    H -->|No changes| I([Segments confirmed correct])
    H -->|Changes detected| J[Update segment records\nin PostgreSQL]
    J --> K[Push correction events\nto client WebSocket\nfor changed segment IDs]
    K --> L{Speaker label\nchanged in correction?}
    L -->|Yes| M[Re-check speaker assignment\nagainst diarization model\nfor this timestamp range]
    M --> N[Update speaker label\nif diarization confirms change]
    N --> O([Correction complete])
    L -->|No| O
    I --> O
```

---

## API Design

The system's primary API is the WebSocket streaming connection for real-time audio and transcript delivery. REST endpoints handle session management, configuration, and output file access.

### External API (Client-Facing)

All endpoints require a JWT in `Authorization: Bearer`. The WebSocket endpoint requires the JWT in the handshake headers because WebSocket connections cannot set Authorization headers after the handshake.

```
WS  /ws/v1/transcribe
    ← Connect with headers: Authorization: Bearer <token>
                            X-Session-Id: <optional, for reconnection>
                            X-Meeting-Id: <optional, group transcript>
                            X-Language: <optional hint, e.g. en-US>
    → binary frames: Opus-encoded audio, 20ms chunks
    ← JSON events:
        { type: "session_started", session_id, language_detected }
        { type: "partial_transcript", text, segment_id, speaker? }
        { type: "final_transcript", segment_id, text, speaker, start_ms, end_ms, confidence }
        { type: "correction", segment_id, original_text, corrected_text }
        { type: "speaker_identified", speaker_id, name?, voice_print_match }
        { type: "language_changed", previous, detected, segment_id }
        { type: "session_ended", duration_ms, segments_count, download_urls }
```

```
GET  /api/v1/sessions/:id                     — session status and metadata
Returns: { session_id, status, language, duration_ms, speaker_count, segment_count, created_at }

GET  /api/v1/sessions/:id/transcript          — full transcript as JSON
     ?format=json|srt|vtt&speaker=true
Returns: transcript in requested format (Content-Type varies)

GET  /api/v1/sessions/:id/segments            — paginated segments
     ?page=1&limit=50
Returns: { segments: [{ id, text, speaker, start_ms, end_ms, confidence }] }

POST /api/v1/sessions/:id/speakers            — assign names to speaker IDs
Body:    { mappings: [{ speaker_id, name }] }
Returns: 200 OK (retroactively labels all segments in the session)

POST /api/v1/sessions/:id/end                 — explicitly end a session
Returns: 200 OK, { download_urls: { srt, vtt, json, pdf } }
```

### Internal Service APIs

Internal services communicate over gRPC for low-latency streaming, authenticated with mTLS service certificates.

The ASR service accepts a streaming audio request over gRPC bidirectional streaming and returns a streaming transcript. This is the performance-critical internal interface — HTTP would add unnecessary framing overhead for the continuous audio flow.

```
gRPC TranscribeService.StreamTranscribe
Request stream:  AudioChunk { bytes, session_id, sequence_number, language? }
Response stream: TranscriptEvent { type: "partial"|"final", text, words: [{ word, start_ms, end_ms, confidence }], language }
```

The diarization service accepts a complete audio segment and returns a speaker assignment with confidence.

```
POST /internal/v1/diarize
Body:    { session_id, segment_id, audio_bytes, start_ms, duration_ms }
Returns: { speaker_id, confidence, is_new_speaker, embedding_vector }
```

The formatting service accepts raw ASR text and returns punctuated, formatted text.

```
POST /internal/v1/format
Body:    { raw_text, language, context_text? }
Returns: { formatted_text, sentences: [{ text, start_word_idx, end_word_idx }] }
```

The error correction service accepts a batch of recent segments and returns corrections.

```
POST /internal/v1/correct
Body:    { session_id, segments: [{ id, text, speaker }], context_segments: [{ text }] }
Returns: { corrections: [{ segment_id, corrected_text, changed: bool }] }
```

### MCP Server Routing

For integrations with meeting platforms or productivity tools that use the Model Context Protocol, the system exposes transcript access as MCP tools, enabling LLM-powered meeting assistants to read live transcript data, query past sessions, and generate summaries.

```
GET  /mcp/v1/tools                            — tool discovery
POST /mcp/v1/tools/call
Body:    { name: "get_transcript", arguments: { session_id, format? } }
Returns: { content: [{ type: "text", text: "..." }] }
```

---

## API Gateway & Load Balancing

The gateway's primary challenge is WebSocket-native load balancing. Each transcription stream is a long-lived WebSocket connection (30–120 minutes for a typical meeting), and the processing state for each stream is owned by the worker coroutine on the backend instance handling that connection. Load balancing must route all frames from a given session to the same backend instance — sticky sessions by WebSocket connection ID are the correct load balancing strategy here, unlike typical stateless API servers where sticky sessions should be avoided.

JWT authentication at the gateway validates the token during the WebSocket handshake and extracts the user ID and session scope. Subsequent audio frames on the established connection are not re-authenticated — the connection itself is the authenticated context. Internal services use gRPC with mTLS for audio processing calls, with Vault-issued 24-hour service certificates.

SSL/TLS terminates at the gateway with TLS 1.3. WebSocket Secure (WSS) is required — plain WebSocket is not accepted. TLS session resumption via session tickets is critical for handling the reconnection scenario: a client that reconnects after a brief network dropout should not pay the full handshake cost. Session tickets with a 24-hour TTL cover the typical meeting duration easily. The audio frames themselves (Opus-encoded, binary) are transmitted over the established TLS connection with no additional encryption overhead per frame.

Load balancing routes new WebSocket connections using consistent hashing on the session ID to the same backend instance class, with health check failover if the assigned instance is unhealthy. Horizontal scaling of the WebSocket tier adds new backend instances; existing sessions stay on their assigned instances until they close naturally. Draining an instance for maintenance uses a graceful shutdown procedure: stop accepting new connections, wait for existing sessions to close, then terminate. For sessions longer than the maintenance window, an explicit session migration (writing state to Redis and re-routing the connection to a new instance) is needed.

Throttling at the gateway limits concurrent WebSocket connections per user (max 5 simultaneous transcription sessions) to prevent runaway clients from consuming disproportionate processing capacity. Bandwidth throttling caps the inbound audio bitrate per connection at 128kbps — more than sufficient for Opus voice encoding — rejecting clients that send unusually high-bandwidth streams. Circuit breakers on the ASR and diarization service calls allow the pipeline to continue delivering interim transcripts from the ASR stream even if diarization is temporarily unavailable, degrading gracefully with "Speaker Unknown" labels rather than failing entirely.

---

## Key Design Decisions & Trade-offs

**Streaming ASR vs. batch Whisper.** Deepgram-style streaming ASR delivers interim transcripts within 100–200ms of audio arrival, enabling the sub-500ms end-to-end latency target. Batch Whisper waits for a complete utterance segment before processing, adding the full VAD close latency (400ms+ of silence detection) to every segment's delivery time. For applications where the 500ms latency target is strict — live captions during a presentation, real-time subtitles for a live stream — streaming ASR is mandatory. For post-session accuracy-first use cases (legal transcription, medical notes), batch Whisper's higher accuracy is worth the additional latency.

**Per-stream worker isolation over shared worker pools.** Dedicating a processing coroutine to each stream eliminates cross-stream interference and makes the state management simple. The alternative — a shared pool of workers that process chunks from multiple streams in round-robin — would require complex state management to track per-stream VAD state, diarization context, and segment buffers. Per-stream isolation is the right trade-off even though it means more total coroutines, because modern async Python handles thousands of concurrent coroutines efficiently.

**Diarization in parallel with ASR.** Running diarization and ASR concurrently on the same audio segment, then merging results at finalization, adds complexity compared to running them sequentially. But sequential execution adds diarization inference time (200–500ms per segment) to the delivery latency for finalized segments. Parallel execution keeps the finalized segment delivery latency to max(ASR_latency, diarization_latency) rather than their sum. The merge complexity is a fixed implementation cost paid once; the latency savings benefit every user of the system.

**Error correction batched over segment-by-segment.** Calling an LLM for error correction on every individual segment would add 200–400ms to each segment's finalization time. Batching 5 segments and correcting them together reduces LLM calls by 5x, shares context across the batch (the model can see surrounding sentences when correcting a word choice), and makes the LLM cost proportional to session length at a lower rate. The trade-off is that the most recent 4 segments may not be corrected yet at any given moment — they wait for the batch to fill. For transcripts read in real time this is acceptable; for transcripts used for downstream NLP tasks, the correction delay is immaterial.

**Speaker diarization requiring buffered audio.** Accurate speaker diarization requires several seconds of audio context. This means speaker labels cannot be applied to interim transcripts — they only appear on finalized segments. The user experience implication is that interim text appears without a speaker label and the label is added when the segment finalizes. This is the correct trade-off: showing an incorrect speaker label in interim text and then correcting it is more confusing than showing no label until it can be determined accurately.

---

## Failure Modes & Mitigations

**ASR streaming connection drops mid-session.** The Deepgram WebSocket may close unexpectedly due to network issues or provider-side errors. Mitigation: the stream worker maintains a reconnect loop that reopens the ASR WebSocket and resumes streaming within 500ms of detecting a connection drop. During the reconnect window, partial transcripts are not delivered to the client but audio is buffered, so no audio is lost. The reconnect adds a brief gap in interim transcript updates (the client sees no updates for ~500ms) but the audio is processed once the connection is restored.

**Diarization model producing incorrect speaker assignments.** In meetings with multiple speakers, the diarization model can confuse speakers — particularly when speakers have similar voice characteristics, when speakers overlap, or when there is far-field audio with reverb. Mitigation: provide speaker enrollment (a short audio sample per named speaker, used to build reference embeddings), which substantially improves diarization accuracy for known participants. Also provide the speaker correction API that allows clients to fix incorrect assignments retroactively, which updates all segments with that speaker ID in the session.

**Stream worker process crash.** If the stream worker process crashes mid-session, the WebSocket connection is closed from the server side. The client receives a close event, waits for reconnection, and the gateway routes the reconnection to a new worker. The new worker loads the session state from Redis (including the diarization speaker map and the rolling transcript buffer) and resumes the session. Audio that arrived during the brief crash window is lost, producing a gap in the transcript. Mitigation: the gateway's audio buffer retains the last 2 seconds of audio frames, which are re-sent to the new worker on reconnection.

**Punctuation model producing incorrect sentence boundaries.** The punctuation restoration model can produce incorrect sentence breaks, particularly for technical speech, lists, or non-native speakers with unusual prosody. Mitigation: punctuation model confidence scores below a threshold default to end-of-sentence punctuation rather than attempting a complex mid-sentence break, producing a slightly less natural transcript but avoiding the confusing case of a period mid-sentence.

**Latency budget exceeded at peak load.** Under high concurrent stream load, ASR or diarization services may slow down, pushing the end-to-end latency above the 500ms target. Mitigation: monitor per-component latency and alert at 400ms (giving 100ms headroom before SLA breach). Auto-scale the ASR and diarization GPU tiers based on queue depth. Implement a load shedding strategy where new stream connections receive a "try again in X seconds" response when the system is at capacity rather than accepting connections that would be served at degraded quality.

---

## Scaling Considerations

The WebSocket tier scales by adding gateway instances behind a load balancer, with consistent-hash routing by session ID ensuring each session's frames reach the same instance. Each gateway instance can hold several thousand concurrent WebSocket connections — the connection table and async frame routing are lightweight. The session-level processing workers (VAD, ASR client, diarization, formatting) are the compute-intensive components and run on the same or co-located instances as the gateway for minimum internal latency.

The ASR service is the primary compute bottleneck. Deepgram's managed API scales automatically — you pay per minute of audio transcribed and do not manage scaling directly. For self-hosted faster-whisper, GPU instances handle the inference load, and the auto-scaling target is GPU utilization capped at 70% to leave headroom for burst traffic. Each A10G GPU can handle roughly 50–100 concurrent Whisper streams depending on audio length and model size. At 10,000 concurrent streams, 100–200 GPU instances are needed — this is where managed ASR services become economically compelling compared to self-hosting.

Diarization is similarly GPU-bound. pyannote.audio runs inference on the same GPU tier as ASR if they are co-located, but they compete for GPU memory. The standard approach is separate GPU instance pools for ASR and diarization, each auto-scaled independently based on their respective inference queue depths.

PostgreSQL handles the segment writes well — each finalized segment is a simple INSERT, and the query pattern (read all segments for a session in order) is a basic primary key lookup. The write rate at 10,000 concurrent streams averaging 2 segments per minute is 20,000 INSERTs per minute, well within PostgreSQL's capacity on a modern instance. Connection pooling via PgBouncer is essential to prevent the thousands of concurrent workers from exhausting PostgreSQL's connection limit.

---

## Tech Stack

Python handles the backend pipeline — faster-whisper, pyannote.audio, and the punctuation model libraries are Python-first. FastAPI manages the WebSocket gateway with asyncio for concurrent per-stream coroutine management. gRPC (grpcio) handles the ASR and diarization internal service calls where bidirectional streaming is needed. Deepgram's Python SDK handles the managed ASR integration.

For ASR: Deepgram streaming API as the default for cloud deployments (low latency, high accuracy, managed scaling). faster-whisper (CTranslate2-based) for self-hosted deployments where data residency is required or where Deepgram's pricing becomes limiting at scale. Speaker diarization: pyannote.audio 3.x with a GPU inference server. Punctuation restoration: a fine-tuned RoBERTa model (deepmultilingualpunctuation is a solid open-source option) or Deepgram's built-in punctuation if using the managed API.

Redis Cluster manages stream state for thousands of concurrent sessions. PostgreSQL with PgBouncer stores the permanent transcript record. S3 holds audio recordings and output files. The client-side SDK for browser integration is a TypeScript wrapper around the WebSocket API that handles Opus encoding (using the Web Audio API or the MediaRecorder API), reconnection logic, and transcript event handling. The frontend transcript display component uses the interim/final/correction event model to implement a smooth "typing" effect for incoming transcript with in-place corrections.

---

## Cost Considerations

Managed ASR is the dominant cost. Deepgram charges approximately $0.0043 per minute of audio. At 10,000 concurrent streams running for 60 minutes each, that is 600,000 minutes of audio — roughly $2,600 per hour of peak usage. At lower concurrent stream counts the cost scales proportionally. Self-hosted faster-whisper on GPU instances runs ~$1.50–$3.00/hour per GPU instance that handles 50–100 concurrent streams, which becomes cheaper than Deepgram at around 3,000–5,000 concurrent streams per GPU, depending on GPU pricing. The break-even is around 50,000–100,000 total audio minutes per month.

Error correction LLM costs are a secondary line item. At 2 segments per minute per stream, each batch of 5 segments costs one LLM call (GPT-4o mini, roughly $0.001 per correction call). At 10,000 concurrent streams, that is 4,000 correction calls per minute, or $0.24 per minute, $14 per hour. This is significant at scale and justifies using the cheapest capable model (GPT-4o mini, fine-tuned T5) rather than a frontier model for correction.

Storage for audio recordings grows linearly. Opus audio at 32kbps for a 60-minute meeting is roughly 15MB. S3 storage at $0.023/GB-month makes 10,000 recordings per day cost roughly $100/month for one month of retention. With a 30-day retention policy and lifecycle tiering to Glacier for older recordings, long-term storage costs are manageable.

---

## Monitoring & Observability

End-to-end latency is the primary SLA metric. Track the full latency breakdown per segment: time from audio chunk receipt at gateway to partial transcript delivery, and time from VAD close to final transcript delivery. These should be measured at the 50th, 95th, and 99th percentile. Alert when p95 final transcript delivery exceeds 800ms. Per-component latency tracking (VAD, ASR, diarization, formatting) enables precise root cause identification when the SLA is breached.

WER (Word Error Rate) cannot be computed in real time but should be estimated continuously via a sampling strategy: record 1% of session segments with their corrected final text and compare the initial ASR output against the error-corrected version. The correction delta is an approximation of the ASR error rate. Track WER by language, by audio quality tier (measured by Signal-to-Noise Ratio from the ASR confidence scores), and by ASR model version. A WER regression after a Deepgram model update or a faster-whisper version bump should trigger an automatic rollback alert.

Concurrent stream count, stream creation rate, and stream failure rate are the operational health metrics. Alert when stream failure rate exceeds 0.5% — failures that force clients to reconnect are a material user experience degradation. Track WebSocket close reason codes: client-initiated closes (normal) versus server-initiated closes (problematic) versus ungraceful disconnects (network issue).

Speaker diarization accuracy is harder to measure automatically but is the most common user complaint. Proxy metrics include the speaker correction API call rate (how often users manually reassign speaker labels) and the fraction of sessions where the first diarization-detected speaker count differs significantly from the actual participant count reported in session metadata. Rising correction call rates flag diarization quality degradation.

Cost per minute of audio transcribed should be tracked as a first-class metric. Sudden increases indicate model routing changes, unexpected load shifting to more expensive ASR fallbacks, or error correction being triggered more frequently than expected.
