# Design an AI Voice Assistant Architecture

## Overview

A voice assistant is an end-to-end speech pipeline that converts spoken audio into text, understands the user's intent, generates a response using an LLM, and speaks that response back — all within a latency budget that keeps the interaction feeling natural. A typical request flows through five distinct stages: wake word detection (edge, always-on), voice activity detection and audio capture, automatic speech recognition (ASR) converting audio to text, natural language understanding and LLM response generation, and text-to-speech synthesis (TTS) playing back the audio response. The total round-trip latency budget for a satisfying user experience is roughly 800–1,500ms from the end of the user's utterance to the first word of the spoken response. Achieving that budget requires careful decomposition of which stages run on-device at the edge and which run in the cloud, aggressive parallelism between stages that can overlap, and streaming TTS that starts playing audio before the full response text has been generated.

---

## Requirements

### Functional

The assistant activates on a configurable wake word ("Hey Alexa", "OK Google", or a custom wake phrase) without requiring the user to press a button. Once activated, it captures the user's spoken utterance, transcribes it to text, classifies the intent (question, command, chitchat, out-of-scope), optionally extracts entities (dates, names, locations), and routes to the appropriate handler. For knowledge questions it generates an LLM-based response. For command intents (setting a timer, playing music, controlling smart home devices) it executes the appropriate tool call. For multi-turn conversations it maintains context across turns so follow-up questions like "and what about tomorrow?" are understood relative to the previous exchange. The spoken response is synthesized with a natural-sounding voice. The assistant handles interruptions — if the user speaks while the assistant is responding, the current TTS output is interrupted and the new utterance is processed.

### Non-Functional

End-to-end latency from end of user speech to first audio output must be under 1,500ms for the experience to feel responsive. A latency breakdown across stages looks roughly like: 50–100ms for audio capture and streaming buffering, 200–400ms for ASR transcription, 100–200ms for NLU and intent classification, 400–800ms for LLM generation to first token, and 100–200ms for TTS synthesis to first audio chunk — totaling 850–1,700ms, which means every stage needs to be at or under its budget. Wake word detection must run continuously on-device with false positive rate under 1% and power consumption low enough for always-on operation on battery devices. The system must handle background noise and speaker variation gracefully. Multi-language support requires detecting the language of the utterance automatically rather than requiring the user to configure it. Privacy-sensitive users should have the option for all processing to happen on-device for non-cloud-routed queries.

---

## High-Level Architecture

```
                        ON-DEVICE (EDGE)

  Microphone Array
        │
        ▼
  Audio Preprocessing
  (noise suppression, AGC)
        │
        ▼
  Wake Word Detector
  (always-on, tiny model)
        │                         No wake word →
        │ Wake detected             continue
        ▼
  Voice Activity Detector
  (capture until silence)
        │
        ▼
  Audio Encoder
  (compress for streaming)
        │
        ▼
  ─── NETWORK ─────────────────────────────────

                        CLOUD SERVICES

  Audio Stream Receiver
  (WebSocket / gRPC)
        │
        ▼
  ASR Engine                      ←── Language Detector
  (Whisper / Deepgram)
        │
        ▼
  NLU Layer
  (intent + entity extraction)
        │
     ┌──┴──────────────────────┐
     ▼                         ▼
  LLM Response              Tool Router
  Generator                 (commands /
  (conversational            integrations)
   queries)                     │
     │                          ▼
     │                    Tool Executor
     │                    (timers, search,
     └──────────┬──────── smart home APIs)
                ▼
         Conversation
            Manager
           (context +
            history)
                │
                ▼
          TTS Engine
      (neural speech synthesis)
                │
                ▼
      Audio Streamed Back
      to Device (WebSocket)
```

---

## Key Components

**Wake Word Detector** runs continuously on the device using a tiny neural network model (1–5MB, ~10M parameters) purpose-trained to recognize a specific phoneme pattern. Models like Picovoice Porcupine or a custom model trained with TensorFlow Lite operate with sub-10ms inference latency and power consumption low enough for always-on use in battery-powered devices. The wake word model operates on 10–30ms audio frames, maintaining a rolling buffer. A detection event triggers the VAD and audio capture pipeline. Critically, the wake word model runs entirely on-device with no audio sent to the cloud until wake is detected — this is both a privacy architecture decision and a bandwidth efficiency decision.

**Voice Activity Detector (VAD)** determines when the user has finished speaking so the system knows when to close the audio stream and send it for transcription. VAD runs on-device using a lightweight energy-threshold model (Silero VAD, WebRTC VAD) that detects the onset and offset of speech. It starts capturing after wake word detection and stops when it detects a configurable period of silence (typically 500–800ms of quiet after speech ends). The VAD timeout is a critical UX parameter — too short and it cuts off users who pause mid-sentence, too long and it adds unnecessary latency before transcription begins.

**ASR Engine** converts audio to text. The two dominant choices are Whisper (OpenAI's open-weight model available for self-hosting) and Deepgram (managed API with aggressive streaming support). Deepgram's streaming API returns partial transcription results as audio arrives, enabling the pipeline to begin NLU processing before the utterance is complete. Whisper running locally on the server produces higher accuracy for noisy environments and supports 99 languages out of the box, but does not support true streaming — it processes the complete utterance after VAD closes the stream. For consumer voice assistants where latency is paramount, Deepgram-style streaming ASR is the right choice. For enterprise deployments where accuracy over noisy VoIP audio matters more than latency, server-side Whisper is preferable.

**NLU Layer** sits between ASR and the response generator, classifying the intent of the transcribed text and extracting structured entities. Intent classification determines the routing: conversational queries go to the LLM, commands (set timer, play music, adjust thermostat) go to the tool router, and out-of-scope queries get a graceful "I can't help with that" response without wasting an LLM call. A small, fast classifier model (fine-tuned DistilBERT, or GPT-4o mini with a tightly constrained prompt) handles this in under 100ms. Entity extraction pulls structured values from the text — "remind me at 3pm tomorrow" yields `{ type: "reminder", time: "2024-01-15T15:00:00" }`.

**Conversation Manager** maintains conversational state across turns. The context window for the current conversation lives in Redis — the last N turns, the current detected topic, and any entities that were established earlier in the conversation (if the user said "tell me about Paris" in turn 1, "what's the weather like there?" in turn 2 should resolve "there" to Paris). Context-dependent reference resolution happens here before the query is passed to the LLM. For long conversations that approach context window limits, a summarization step compresses earlier turns into a compact context block.

**LLM Response Generator** handles open-ended conversational queries with knowledge retrieval, tool use, or reasoning. Streaming is essential — the generator starts sending tokens to the TTS pipeline as soon as the first token is available, rather than waiting for the complete response. This enables TTS to begin synthesizing the first sentence while the LLM is still generating the second, cutting perceived latency significantly. The LLM is prompted with the conversation history, the intent classification result, any retrieved context from a connected knowledge base, and an instruction to produce a response calibrated for spoken delivery — shorter sentences, no markdown, no lists, language that sounds natural when read aloud.

**TTS Engine** converts the LLM's text output to audio. Neural TTS models like ElevenLabs, Azure Neural Voice, or a self-hosted VITS model produce natural-sounding speech with appropriate prosody. The TTS engine consumes the streamed token output from the LLM — as each sentence boundary is detected in the token stream, it is sent for synthesis. The audio chunks are streamed back to the device over the same WebSocket connection, enabling playback to begin before the full response has been synthesized. The choice of TTS voice is a significant UX decision — voice consistency, appropriate naturalness, and low latency to first audio chunk are the key evaluation criteria.

---

## Data Flow

1. The device microphone array continuously streams audio frames through the on-device wake word detector.
2. The wake word detector fires on a match. The VAD begins capturing audio into a buffer.
3. The VAD detects end-of-speech (500ms of silence after speech offset) and closes the audio buffer.
4. The device opens a WebSocket connection to the audio stream receiver (or reuses a persistent connection) and streams the buffered audio.
5. The ASR engine processes the audio in streaming mode — if using Deepgram, partial transcripts arrive during audio streaming; if using Whisper, the full transcript arrives after the audio is complete.
6. The language detector identifies the utterance language and routes to the appropriate ASR model if multilingual.
7. The NLU layer classifies intent and extracts entities from the transcribed text.
8. Based on intent: if a command, the tool router executes the appropriate tool call and produces a result string. If conversational, the LLM generator receives the query with conversation history and begins streaming token output.
9. The conversation manager receives the LLM's token stream, detects sentence boundaries, and forwards complete sentences to the TTS engine.
10. The TTS engine synthesizes each sentence to audio and streams audio chunks back to the device over the WebSocket.
11. The device plays audio chunks as they arrive, producing the spoken response.
12. The completed turn (user utterance + assistant response + intent + entities + tools used) is appended to the conversation history in Redis and asynchronously persisted to MongoDB.
13. If the user speaks during playback, the interrupt handler fires on-device, closes the TTS audio stream, and begins a new utterance capture cycle.

---

## Workflow Orchestration

The voice pipeline is a real-time streaming chain — it is not a batch workflow, so heavyweight orchestration tools like Airflow are inappropriate here. What makes orchestration interesting in a voice assistant is the combination of streaming data, parallel stages that can overlap, and the need for strict latency guarantees at each step.

The pipeline is implemented as an event-driven chain within the cloud backend. Each stage is a separate service communicating via gRPC streaming (for low-latency inter-service calls) or in-process async coroutines (for stages co-located in the same service instance). The ASR service streams partial transcripts to the NLU service, which can begin intent classification on partial text before the utterance is complete. When the NLU has high-confidence intent classification before ASR finalization, it can speculatively route to the LLM and cancel if the full transcript changes the classification.

The LangChain or LlamaIndex tool-use framework handles the LLM-to-tool loop when commands are invoked — the LLM emits a structured tool call, the framework executes it against the registered tool set, and the result feeds back into the LLM for a final response. For voice assistants where tool execution must be fast (returning a timer confirmation should not cost 2 seconds), tool calls are executed against low-latency endpoints with strict 500ms timeouts. If a tool call exceeds the timeout, the assistant responds with "I'm on it, give me a moment" and continues asynchronously — this prevents the user from experiencing a silent hang.

The conversation manager coordinates context injection across turns. It does not use a framework abstraction for this — it maintains a Redis session directly, manages the sliding window of turns, and prepends the context block to each LLM call. The simplicity matters here: adding a framework abstraction between the conversation manager and the LLM introduces latency and makes debugging the context injection harder.

---

## Database Design

A voice assistant requires three storage layers with meaningfully different access pattern requirements.

**Redis** is the primary hot-path store for two things: active conversation sessions and intent classification caches. A conversation session in Redis holds the current turn history (last 10–15 turns), the detected topic, entity context from earlier in the conversation, and the session state (active, awaiting response, idle). The session TTL is 5 minutes of inactivity — after that, the conversation resets. Redis sub-millisecond reads are essential here because the conversation context is injected into every LLM call, and any latency on that fetch directly adds to the response latency budget. Intent classification results for exact transcript matches are also cached in Redis with a 24-hour TTL — if a user asks the same question twice in a day, the intent classification result comes from cache rather than re-running the classifier.

**MongoDB** is the persistent store for conversation history, user profiles, and preference data. Every completed conversation (or conversation summary for long ones) is flushed from Redis to MongoDB asynchronously after the session expires. User profiles in MongoDB hold voice preferences (TTS voice selection, language preference, preferred response verbosity), usage history, and any learned user-specific context (the user's home city, preferred name for the assistant to use). MongoDB's flexible document model handles the variability in user profile attributes well — different users configure different subsets of preferences, and the schema needs to flex without migrations.

**PostgreSQL** handles structured operational data: registered device records, user account information tied to subscription tier (which determines rate limits and feature access), tool integration credentials (stored encrypted, referenced by device ID), and audit logs of tool executions (which commands were executed, with what parameters, at what times). The relational model is appropriate here because these records are normalized — a user account has one or more registered devices, a device has one or more tool integrations — and the queries are structured.

**On-Device SQLite or LevelDB** provides local caching for the edge tier. Frequently triggered wake word sequences, recently used command templates, and offline-accessible responses (standard responses to "what time is it?" computed locally without cloud round-trip) are cached on-device. This is the layer that makes basic functionality work when the device has poor or no network connectivity.

---

## Caching Strategy

Latency optimization in a voice assistant is largely a caching problem. The 1,500ms end-to-end budget has no slack — every millisecond saved in caching directly improves the user experience.

Intent classification caching in Redis covers the NLU stage. For high-frequency commands ("turn off the lights", "set a timer for 5 minutes", "play jazz music"), the intent and entity extraction result is cached by a normalized hash of the transcript. The hit rate for common household voice commands is high — users repeat the same commands daily. A cache hit on intent classification saves 50–150ms and avoids an LLM or classifier call.

LLM response caching is more nuanced. Exact-match caching (same transcript → same response) works well for weather queries, news queries, and factual questions where the response changes only when underlying data changes. For "what's the weather today?" the cached response is valid for 10 minutes. For "what's in the news?" the TTL is 5 minutes. For open-ended conversational queries the cache is not applied because the response depends on conversation history, which is unique per user per session.

TTS audio caching is the highest-value cache in the system for common phrases. Synthesizing audio with a neural TTS model takes 100–200ms per sentence. For phrases the assistant says frequently — confirmations ("Got it, setting a timer for 5 minutes"), greetings ("Hello, how can I help?"), and error messages — pre-synthesized audio chunks are cached in Redis and served directly without running TTS synthesis. The cache key is the exact phrase text and TTS voice ID. Pre-warming this cache with the top 500 most common assistant utterances during deployment eliminates TTS latency for a large fraction of responses.

Session context caching in Redis with a 5-minute sliding TTL keeps conversation state instantly available for every turn without a MongoDB lookup. The TTL sliding window means active conversations never expire mid-conversation, and idle sessions are cleaned up automatically.

---

## Session Management

Voice assistant sessions have a fundamentally different lifecycle from web sessions: they are ephemeral by nature (a conversation that ends without being resumed should reset), user-initiated (the session begins with a wake word, not a login event), and potentially shared across a household device where multiple users might invoke the same device.

Session creation happens at wake word detection. The on-device firmware sends a device ID with the audio stream. The backend resolves the device ID to the registered user account and creates or retrieves the active session in Redis keyed by device ID. If a session exists within the TTL window (previous conversation still active), the turn is appended to it. If the session has expired, a new session is created with empty context.

For household devices with multiple registered users, speaker identification is applied during the ASR step — either via voiceprint matching or by explicit user declaration ("Hey Assistant, it's Alex"). The session is then keyed by device ID plus identified user ID, ensuring different household members maintain independent conversation contexts.

Active session state lives entirely in Redis. The session record includes the user ID, device ID, session start time, turn history (last 15 turns as a JSON array), topic context, entity memory (entities established in earlier turns), and the last response audio hash (for interrupt detection — if the user speaks the same phrase that was playing, it's likely an accidental near-wake rather than a deliberate interruption). Each turn resets the session TTL.

Session completion (user says "goodbye", session TTL expires, or device goes idle) triggers an async job that compresses the session into a conversation summary and flushes it to MongoDB for long-term recall. The summary is one paragraph generated by a small LLM call at session close time — this is cheap and enables the "remember when we talked about X last week" use case.

---

## Flow Diagrams

### Primary Voice Request Pipeline

```mermaid
flowchart TD
    A([Microphone captures audio]) --> B[On-device Wake Word Detector\ncontinuous 10ms frame inference\nPicovoice / custom TFLite model]
    B --> C{Wake word\ndetected?}
    C -->|No| A
    C -->|Yes| D[On-device VAD starts\ncapturing utterance\nuntil 500ms silence]

    D --> E[Device streams audio\nvia WebSocket to cloud\nASR Engine]
    E --> F{ASR mode?}
    F -->|Streaming Deepgram| G[Partial transcripts arrive\nduring streaming\nFinal transcript on VAD close]
    F -->|Whisper server-side| H[Full audio received\nWhisper inference\nFull transcript returned]

    G --> I[Language Detector\nidentify utterance language\nroute to language-specific model]
    H --> I

    I --> J[NLU Layer\nIntent classifier\nEntity extractor\n< 100ms target]
    J --> K{Intent type?}

    K -->|Out of scope| L([Return: I can't help with that\nTTS synthesis + stream to device])
    K -->|Command / tool| M[Tool Router\nextract tool + parameters\nvalidate against tool schema]
    K -->|Conversational| N[Load conversation context\nfrom Redis session\n+ sliding window of turns]

    M --> O[Execute tool call\n< 500ms timeout\ne.g. set timer / play music /\nsmart home API call]
    O --> P[Tool result string\nPassed to response builder]
    P --> Q[LLM generates spoken response\nfrom tool result + context]

    N --> R[LLM Response Generator\nstreaming token output\ncontext-window-aware prompt]
    Q --> S[Sentence boundary detector\nbatch tokens into sentences]
    R --> S

    S --> T[TTS Engine\nneural speech synthesis\nper sentence as it arrives]
    T --> U{Pre-synthesized\nphrase cached?}
    U -->|Yes| V[Return cached audio chunk\nfrom Redis TTS cache]
    U -->|No| W[Neural TTS inference\nElevenLabs / Azure Neural Voice\n100–200ms per sentence]

    V --> X[Stream audio chunks\nback to device over WebSocket]
    W --> X

    X --> Y{User speaks\nduring playback?}
    Y -->|Yes - interrupt| Z[Close TTS stream\nBegin new capture cycle]
    Z --> D
    Y -->|No| AA[Playback completes\nSession updated in Redis\nAsync flush to MongoDB]
    AA --> AB([Session idle\nWaiting for next wake word])
```

---

### Conversation Context and Session Flow

```mermaid
flowchart TD
    A([Wake word detected\nDevice streams audio]) --> B[Resolve device_id\nto user account]
    B --> C{Active session\nin Redis?}

    C -->|Yes - within TTL| D[Load session context\nlast 15 turns + entity memory\nfrom Redis]
    C -->|No - expired or new| E{Session exists\nin MongoDB?}

    E -->|Yes - recent session| F[Load last 5 turns\nfrom MongoDB\nReconstruct Redis session]
    E -->|No - new session| G[Create empty session\nin Redis\nlink to user account]

    D --> H[Inject context into LLM prompt\nresolve pronoun / reference\ne.g. 'there' → city from turn 3]
    F --> H
    G --> H

    H --> I[LLM generates response\nwith full conversation context]
    I --> J[Append turn to Redis session\nReset 5-minute TTL]
    J --> K{Session turn count\n> 15 turns?}

    K -->|Yes| L[Summarize oldest 5 turns\nvia small LLM call\nReplace turns with summary]
    K -->|No| M[Continue normally]

    L --> N[Async: update Redis session\nwith compressed history]
    M --> O([Next turn or session idle])
    N --> O

    O --> P{Session TTL expired\nor user says goodbye?}
    P -->|Yes| Q[Generate session summary\nFlush to MongoDB\nDelete from Redis]
    P -->|No| A
```

---

## API Design

A voice assistant has a different API profile from typical request-response web services — the dominant pattern is streaming, both for audio input and audio output, and the latency budget leaves little room for protocol overhead.

### External Device-Facing API

The primary interface between the device and cloud is a persistent WebSocket connection established when the device is powered on. The WebSocket carries binary audio frames upstream and binary audio chunks downstream, with control messages (JSON frames) multiplexed on the same connection for session management and interrupt signals.

```
WS  /ws/v1/session
    ← Connect with device_id and auth token in headers
    → binary audio frames (opus-encoded, 20ms chunks)
    ← binary audio response chunks (opus-encoded TTS output)
    ← JSON control frames:
        { type: "transcript_partial", text: "..." }
        { type: "transcript_final", text: "..." }
        { type: "intent", intent: "...", entities: {} }
        { type: "response_start" }
        { type: "response_end", turn_id: "..." }
        { type: "interrupt_ack" }

POST /api/v1/sessions/:device_id/interrupt
     — HTTP fallback if WebSocket control frame is missed
     — Instructs server to cancel in-progress TTS stream
```

Text-based clients (integrations that do not use audio) interact via a simpler REST endpoint:

```
POST /api/v1/query
Body:    { session_id, text, user_id }
Returns: SSE stream
  event: intent   data: { intent, entities }
  event: token    data: { token: "..." }
  event: done     data: { turn_id, latency_ms }
```

### Internal Service APIs

These run inside the private network over gRPC for low-overhead streaming, authenticated with mTLS service certificates.

The ASR service accepts a streaming audio request and returns a streaming transcript response. Using gRPC bidirectional streaming rather than HTTP here eliminates HTTP framing overhead and supports true low-latency partial transcript delivery.

```
gRPC TranscriptionService.StreamTranscribe
Request stream:  AudioChunk { audio_bytes, sequence_number }
Response stream: TranscriptResult { partial_text, is_final, language, confidence }
```

The NLU service accepts a finalized transcript and returns intent and entities with strict latency SLA enforced at the service level.

```
POST /internal/v1/nlu
Body:    { transcript, session_id, language }
Returns: { intent, entities: {}, confidence, routing: "llm"|"tool"|"reject" }
```

The TTS service accepts a sentence and returns a streaming audio response. Sentence-level requests rather than full-response requests allow the first sentence to begin playing before the LLM has generated the second.

```
POST /internal/v1/tts
Body:    { text, voice_id, speed, session_id }
Returns: chunked audio stream (opus-encoded, 20ms chunks)
```

### Tool Calling API

When the LLM or NLU layer routes a command to the tool executor, the tool dispatch endpoint handles execution.

```
GET  /internal/v1/tools                       — list registered tools with schemas
POST /internal/v1/tools/execute
Body:    { tool_name, parameters: {}, session_id, user_id }
Returns: { result, error?, execution_ms }
```

Registered tools include `set_timer`, `play_music`, `smart_home_control`, `weather_query`, `calendar_lookup`, and `web_search`. Each tool definition includes a JSON schema for its parameters and a strict timeout value. If execution exceeds the timeout, the assistant acknowledges the command verbally and continues asynchronously rather than hanging the response path.

### MCP Server Routing

For integrations with MCP-compatible hosts, the tool layer exposes an MCP-standard interface that allows external orchestrators to invoke the assistant's tools directly.

```
GET  /mcp/v1/tools                            — tool discovery
POST /mcp/v1/tools/call
Body:    { name, arguments: {} }
Returns: { content: [{ type: "text", text: "..." }] }
```

---

## API Gateway & Load Balancing

The voice assistant gateway has different characteristics from a standard REST API gateway because the dominant traffic pattern is long-lived WebSocket connections rather than short HTTP requests. A gateway that terminates WebSocket connections and load balances across backend WebSocket handlers must support connection-aware routing — once a WebSocket connection is established to a backend instance, it must stay on that instance for the life of the session (sticky by connection, not by user).

JWT validation at the gateway authenticates the initial WebSocket connection handshake. Once the connection is established and the device is authenticated, the auth check is done — individual audio frames are not re-authenticated. The device identity extracted at handshake time is forwarded as a trusted header to the backend. Internal services communicate over gRPC with mTLS using short-lived service certificates from an internal CA.

SSL/TLS terminates at the gateway with TLS 1.3 required. WebSocket connections use WSS (WebSocket Secure), which is TLS over WebSocket. TLS session resumption is critical here — a device that reconnects after a brief network interruption should not pay a full TLS handshake latency. Session ticket TTL of 24 hours covers the typical device operation cycle. For the audio response stream, TLS adds overhead only at connection establishment; per-frame overhead is negligible once the session is established.

Load balancing for the WebSocket handler tier uses connection-based sticky routing (consistent hash on connection ID) rather than least-connections. This ensures that a session's audio frames arrive at the same backend instance that holds the in-flight ASR and NLU state for that session. A backend instance that fails mid-session causes an open WebSocket connection to close — the device reconnects, and the gateway routes the new connection to a healthy instance where the session context is reloaded from Redis.

Throttling at the gateway caps the number of concurrent WebSocket connections per device (preventing a malfunctioning device firmware from opening hundreds of connections), and caps requests per user account per minute for the text-based REST endpoints. DDoS protection is particularly important for the WebSocket endpoint — a flood of connection requests can exhaust gateway capacity without authentication overhead. Cloudflare's WebSocket-aware DDoS protection or an equivalent CDN-level mitigation layer is appropriate for public-facing assistants.

Circuit breakers wrap the ASR, NLU, TTS, and LLM services. If TTS is degraded, the assistant can fall back to text-only responses on clients that support it. If the cloud ASR is degraded, the system can fall back to an on-device Whisper Tiny model for basic commands — lower accuracy but maintains availability. If the LLM is unavailable, command-based requests still function via the rule-based tool router; only open-ended conversational queries degrade.

---

## Key Design Decisions & Trade-offs

**Streaming ASR vs. batch transcription.** Deepgram-style streaming ASR returns partial transcripts during audio capture, enabling NLU and speculative LLM routing to begin before the utterance is complete. This saves 200–400ms off the end-to-end latency. The trade-off is that partial transcripts have lower accuracy than the final transcript — if the NLU routes speculatively on a partial that changes meaning at completion, the pipeline needs to handle that contradiction gracefully. Whisper batch transcription is more accurate (especially in noisy conditions) but does not start until the full utterance is captured, adding its full inference time to the sequential path.

**Edge wake word vs. always-streaming audio.** Running wake word detection on-device with no audio sent to the cloud until a wake is detected is both a privacy architecture and a cost architecture. Always-streaming audio to the cloud for continuous wake word detection would cost significantly more in bandwidth and cloud ASR capacity, and would be unacceptable to privacy-conscious users. The trade-off is that on-device wake word accuracy is lower than cloud-based detection — false negative rate (missing a legitimate wake) is the main complaint. Tuning the wake word sensitivity is an ongoing UX calibration exercise.

**Streaming TTS vs. full-response TTS.** Waiting for the complete LLM response before beginning TTS synthesis would add 400–800ms of visible silence. Streaming TTS at the sentence level starts audio playback after the first sentence is generated, overlapping LLM generation and TTS synthesis for all subsequent sentences. The trade-off is complexity in the TTS pipeline — sentence boundary detection must be reliable, and if TTS is synthesizing sentence N while LLM is generating sentence N+2, the audio buffer management between them must be handled carefully to avoid gaps in playback.

**Stateless cloud + stateful Redis vs. stateful backend instances.** All conversational state lives in Redis rather than in the backend ASR/NLU/LLM service instances. This means any backend instance can handle any turn for any session, making horizontal scaling straightforward. The trade-off is Redis latency on every context load — but at sub-millisecond Redis reads, this is a negligible cost versus the latency and operational complexity of stateful backend routing.

**Intent classification before LLM vs. LLM for all queries.** Running a fast intent classifier before the LLM avoids expensive LLM calls for command-type intents that do not require language model reasoning. A classifier that determines "set timer for 5 minutes" should go to the tool router rather than the LLM saves $0.01–$0.05 per command and 400–800ms of latency. The trade-off is classifier maintenance — the model needs to cover all intent categories, and adding a new tool category requires updating the classifier training data.

---

## Failure Modes & Mitigations

**ASR transcript errors on noisy audio.** Transcription errors due to background noise produce incorrect intent classifications and nonsensical responses. Mitigation: the NLU layer includes a low-confidence fallback — if the intent classification confidence is below 0.7, the assistant asks for clarification ("Sorry, I didn't quite get that — could you repeat?") rather than proceeding with a low-confidence intent. ASR confidence scores are available from Deepgram and Whisper and should be used as a quality gate.

**Wake word false positives.** The assistant activating on non-wake speech (a TV in the background, similar-sounding words in conversation) is disruptive. Mitigation: configure wake word sensitivity as a per-device calibration parameter, with a stricter threshold for household devices where background speech is common. A two-phase confirmation (wake word detection followed by a 200ms pause to check for continued speech) reduces false positives at the cost of slightly higher response latency.

**LLM provider outage.** If the LLM API is unavailable, conversational queries cannot be served. Mitigation: route to a secondary provider automatically via the circuit breaker. For command intents, the tool router functions without the LLM — basic commands continue working during LLM outages. The assistant falls back to "I'm having trouble connecting right now — I can still set timers and control your devices, but knowledge questions won't work until connectivity is restored."

**WebSocket connection drops mid-session.** Network interruptions close the WebSocket connection, interrupting in-flight audio. The device reconnects automatically. Mitigation: the session state in Redis survives the reconnection — the new connection retrieves the session and the conversation continues. The in-flight LLM generation or TTS synthesis is cancelled and the user's last utterance is re-queued for processing on the new connection.

**Context window saturation in long conversations.** Very long multi-turn sessions can fill the LLM context window, causing the model to lose track of early context. Mitigation: the conversation manager monitors token count in the context and triggers a summarization step when it approaches 80% of the window limit. The summary replaces the oldest turns, keeping the active context bounded. The verbatim history is retained in MongoDB for audit purposes.

---

## Scaling Considerations

WebSocket connection handling is the primary scaling dimension for a voice assistant. Each connected device holds an open connection for the duration of its active session — for a consumer assistant with millions of devices, this means millions of concurrent WebSocket connections. Standard HTTP load balancing is insufficient here; a specialized WebSocket tier using NGINX or HAProxy with optimized connection table sizing handles the connection-level scaling. Each backend WebSocket handler instance holds thousands of concurrent connections; adding instances transparently expands capacity because Redis holds all session state.

ASR is the most computationally intensive cloud-side component. Whisper models running on GPU require substantial compute per inference — Whisper Large-v3 requires a modern GPU for real-time inference. Scaling the ASR tier means adding GPU instances, which are expensive. Managed ASR services (Deepgram) offload this entirely. For self-hosted deployments, batching short audio clips across concurrent sessions on the same GPU instance improves GPU utilization. At very high scale, distilled Whisper models (Whisper Distil-Large) provide 90% of the accuracy at a fraction of the compute cost.

TTS synthesis is similarly GPU-bound for neural voice models. The TTS cache for common phrases is the primary optimization lever — serving pre-synthesized audio for the top 1,000 assistant utterances eliminates TTS compute for a substantial fraction of responses. For the remaining unique responses, a pool of TTS inference instances with auto-scaling driven by request queue depth handles variable load.

The LLM is typically the most expensive per-call component and the highest latency stage. Semantic response caching (embedding the query and checking for similar cached responses) eliminates LLM calls for repeated questions. For high-traffic assistant deployments, a dedicated model deployment (reserved capacity with OpenAI, or a self-hosted Llama cluster) provides consistent latency without the variable queuing that shared API tiers experience during peak hours.

---

## Tech Stack

Python handles the cloud-side pipeline services — the AI/ML ecosystem (faster-whisper, transformers, TTS libraries, OpenAI SDK) is Python-first. FastAPI with async WebSocket support handles the device-facing connection tier. gRPC (via grpcio) handles inter-service communication between ASR, NLU, and TTS services where streaming and low latency matter.

On the device, the wake word and VAD components are language-specific to the platform: Swift/Objective-C or C++ for iOS/macOS devices (CoreML for on-device model inference), Kotlin/Java for Android (TensorFlow Lite), C++ with TFLite for embedded Linux devices (Raspberry Pi-class hardware). The Picovoice SDK provides cross-platform wake word detection with pre-built platform optimizations.

ASR: Deepgram API for managed streaming transcription, or faster-whisper (a CTranslate2-based Whisper implementation) for self-hosted deployments that need 4x speedup over the original Whisper inference. NLU: a fine-tuned DistilBERT classifier for intent classification, with an LLM (GPT-4o mini) handling ambiguous or novel intents. TTS: ElevenLabs API for high-quality neural voice, or a self-hosted VITS or StyleTTS2 model for lower latency at lower quality. LLM: GPT-4o for response generation, Claude 3 Haiku for fast, cheap tool-routing responses.

Redis handles active session state and the TTS phrase cache. MongoDB holds conversation history and user profiles. PostgreSQL holds device registry, accounts, and audit logs. The device firmware communicates over WebSocket using the Opus codec for audio compression — Opus provides excellent quality at low bitrates (32–64kbps for voice), critical for battery and bandwidth efficiency on edge devices.

---

## Cost Considerations

ASR is the first cost line item to scrutinize. Deepgram charges roughly $0.0043 per minute of audio. For a voice assistant with millions of active sessions averaging 3 minutes of audio per day, this is several thousand dollars per day in ASR costs alone. Self-hosted faster-whisper on GPU instances can bring this cost to near zero at the expense of GPU infrastructure management. The break-even point (self-hosting vs. managed API) typically occurs around 50,000 active daily users.

TTS is the second significant cost. ElevenLabs charges per character of synthesized text. An average voice assistant response of 50 words (roughly 300 characters) costs around $0.003. At millions of daily interactions, TTS costs are comparable to ASR costs. The TTS phrase cache is the primary cost lever — serving pre-synthesized audio for common phrases at zero marginal cost covers a substantial fraction of responses.

LLM costs depend heavily on what fraction of queries are conversational (expensive) versus command-based (cheap or free via tool routing). For typical household voice assistants where a majority of queries are commands (timer, music, smart home), the LLM call fraction may be only 20–30% of total queries. Routing conversational queries to GPT-4o mini rather than GPT-4o where they do not require deep reasoning cuts per-query LLM cost by 10x.

Infrastructure costs for the WebSocket tier, Redis, and supporting services are modest at tens of thousands of concurrent sessions — a few hundred dollars per month. At millions of concurrent sessions, the connection-handling tier scales into thousands of dollars per month, but this is dwarfed by ASR and LLM inference costs.

---

## Monitoring & Observability

End-to-end latency is the primary user experience metric. Track the full latency breakdown per stage: time from audio stream open to first ASR token, ASR-to-NLU handoff latency, LLM time to first token, TTS time to first audio chunk, and total time from VAD close to first audio playing on the device. Alert on p95 end-to-end latency exceeding 2 seconds. Track stage-level latency separately so regressions can be pinpointed quickly.

ASR quality metrics catch transcription degradation before it affects user experience. Track word error rate (WER) on a sample of utterances using ground truth from user corrections ("that's not what I said" events) or manual auditing. A WER regression often indicates a model update from a managed ASR provider changed the output format or accuracy profile.

Wake word metrics are critical for the always-on device experience. Track false positive rate (activations that produce no follow-on utterance — a proxy for accidental wake), false negative rate (estimated from user feedback when the assistant did not respond), and activation latency (time from true wake word to first backend audio receipt). These are device-side metrics that must be reported by the device firmware and aggregated in the cloud.

Intent classification accuracy is tracked by monitoring the override rate — cases where a user's follow-up implies the assistant misunderstood ("no, set a timer, not an alarm"). These implicit corrections are extracted from conversation turn patterns and used to identify intent classification failures that need training data augmentation.

TTS cache hit rate measures the effectiveness of the phrase cache. A low hit rate suggests the cache is not pre-warmed with the right phrases, or that the assistant generates too much unique response text. Cost monitoring tracks per-query ASR, TTS, and LLM spend, with alerts when the daily cost rate exceeds a threshold — cost spikes often indicate runaway retry loops or unexpectedly long audio sessions.
