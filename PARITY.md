# Mojentic Feature Parity Matrix

This document tracks **differences and incomplete work** across the six Mojentic implementations.

**Legend:**

- ✅ Complete
- ⚠️ Partial
- ❌ Not Started
- 📝 Planned

Last Updated: December 14, 2026.

All six ports released 4.0.1 on December 22, 2026, a security release of the file tools
(`RELEASE-4.0.1.md`). Rust has since released 4.0.2 (December 25, 2026), a patch that makes
`Failure::new` and `Failure::with_cause` public, so an application can build a typed recovery
error in memory for its tests, and that requires Rust 1.101. They released 4.0.0 on December 14, 2026. The contents and the release record
are in `RELEASE-4.0.0.md`. The differences that remain are under "OpenAI Responses API
(4.0.0)".

Current update: a second release audit corrected streaming discrepancies in
all six ports. Malformed control and evidence fields now end the events API
with an error. Ollama retains reported model, usage, and timing fields across
sparse frames and an early end of stream. Its final frame must itself report
`done_reason: "stop"`; an earlier reason cannot complete a stream.

oMLX model operations reject blank identifiers before HTTP. Explicit empty API
keys suppress environment keys. Rust and Elixir no longer apply a total
response deadline to active oMLX streams. TypeScript closes legacy response
bodies when consumption stops. Python documents explicit generator cleanup.
The full contract clarifications are in `ALIGNMENT-2026-09.md`, clauses 13-15.

All six ports have completed their local quality gates for the audit changes.
All six ports have 2.1.0 release commits, tags and successful publishing
workflows. Fresh consumers passed for all six ports. Kotlin's first Central
publication exposed all 36 common, JVM, Android and iOS coordinates under
`com.vetzal.mojentic` (iOS was dropped after 2.1.0; see AGENTS.md); their POM signatures match the release key.
`RELEASE-2.1.0.md` records the commits, workflow evidence and accepted scope
decisions.

`ADAPTIVE-HARNESS-ENHANCEMENTS.md` remains the cross-port plan for
Sandbox2-derived observability, context assembly, streaming progress,
reasoning accounting, and trace summary enhancements.

Previous update: May 18, 2026. mojentic-kt Phase 7 shipped documentation
polish, 1.x stabilization, and release pipeline work. Earlier Kotlin phases
covered Anthropic, Realtime Voice, ReAct, Tracer, ParallelToolRunner,
user-interaction tools, file tools, WebSearch, OpenAI gateway, ChatSession,
Tokenizer, and Embeddings. mojentic-sw Phase 7 completed the Swift port at
v1.4.0.

---

## What's Complete (Uniform Across All Ports)

These features are **fully implemented in Python, Elixir, Rust, TypeScript, and Swift** (Kotlin port: Phase 2 shipped — see KOTLIN.md for remaining phases):

- **Layer 1 (LLM Integration)**: Broker, CompletionConfig, reasoning effort control, OpenAI + Ollama gateways, structured output, tool calling, streaming with recursive tool execution, streaming chat sessions, image analysis, tokenizer, embeddings
- **Layer 2 (Tracer System)**: Event recording, correlation tracking, event filtering, broker/tool integration
- **Layer 3 (Agent System - Core)**: Base agents, async agents, event system, dispatcher, router, aggregators, iterative solver, recursive agent, ReAct pattern, shared working memory
- **Tools**: DateResolver, File tools (8 tools), Task manager, Tell user, Ask user, Web search, Current datetime, Tool wrapper (broker as tool)
- **Examples**: 26 shared examples implemented across all ports (Python, Elixir, Rust, TypeScript)
- **Infrastructure**: Full test suites, zero lint warnings, CI/CD pipelines, documentation

## 3.0.0 release parts

All six ports released 3.0.0 on October 18, 2026 with the five parts of
`RELEASE-3.0.0.md`. The release commits, CI runs, registry links and consumer
checks are in that file's "RELEASE-3.0.0 record" section. Rust has since
released 3.0.1, a patch for the Ollama context window of a model that reports
only `num_ctx`, and 3.0.2 (November 20, 2026), a patch that replaces the
unmaintained `chrono` (RUSTSEC-2026-0543) with `jiff` 1 without changing public
types or serialized timestamp formats. No other port is affected.

Each port has a `CONFORMANCE-3.0.0.md` at its root, at its `v3.0.0` tag. That
document maps every binding decision of parts 1 to 3 to a named test, and
records the port's part 4 and 5 evidence. A cell gives the result for the port;
"n/a" means the part changes nothing in that port.

| Part | Elixir | Python | Rust | TypeScript | Swift | Kotlin |
| ---- | ------ | ------ | ---- | ---------- | ----- | ------ |
| 1. Transient recovery and its October 12 amendment | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2. Native reasoning (Rust reference) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 3. Model metadata and request fidelity (#1) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 4. Kotlin drops iOS targets | n/a | n/a | n/a | n/a | n/a | ✅ |
| 5. October 15 audit bugs | n/a | ✅ #2 | ✅ #3 | ✅ #4 | n/a | n/a |

Notes:

- Part 2 ships with one divergence by decision: the ports map reasoning
  controls to OpenAI and Anthropic differently. See "Reasoning controls by
  provider" under Remaining Differences. 4.0 aligns every port.
- Part 3: `num_predict` is removed from the public configuration in every port.
  This removal also eliminates Rust's negative `num_predict` cast (#3).
- Part 4: Kotlin publishes only its root, JVM and Android coordinates. Its
  distribution test rejects any iOS variant.
- Part 5: Swift, Kotlin and Elixir found no matching defect. Swift and Kotlin
  have assistant-history tests for the Anthropic case of #2.
- Several ports' 3.0.0 library tests use real HTTP servers and wall-clock
  assertions. They are being removed now. See "Test design: no real network
  in tests".

## Rust reasoning prototype (October 6, 2026)

User-authorized Rust-first prototype: native assistant reasoning history,
explicit model capability profiles, distinct boolean/named reasoning controls,
and ordinary/streaming/structured parity for Ollama and oMLX. It was not part
of 2.1.0. Part 2 of 3.0.0 took it to every port, with Rust as the reference.
See [the prototype contract](REASONING-PROTOTYPE-2026-10.md).

## Planned Cross-Port Enhancements

### Long-text OpenAI embeddings

The September 30, 2026 assessment found that Python, TypeScript, Rust, and
Elixir used vector dimensions as averaging weights. Equal dimensions gave
each part equal weight, including short trailing parts. The required behavior
uses each part's token count and normalizes the combined vector to length 1.
The [OpenAI cookbook](https://developers.openai.com/cookbook/examples/embedding_long_inputs)
describes this calculation.

Python and TypeScript now weight their existing token chunks correctly. Rust
now uses its existing `tiktoken-rs` dependency for exact `cl100k_base` token
chunks, replacing the character estimate. Elixir replaces its no-op splitter
with `cl100k_base` token chunks. Each part has at most 8191 tokens. All four
ports have fake HTTP regressions with 8191-token and 100-token parts. Their
existing single-part behavior is preserved. Python and Elixir normalize a
single vector; TypeScript and Rust return it unchanged.

Kotlin's `OpenAIEmbeddingsGateway.embedBatch` and Swift's
`OpenAIEmbeddingsGateway.embed` send whole texts and return one provider vector
per input. Neither splits texts, averages vectors, or normalizes them locally.
They do not have the weighting defect. Automatic long-text handling remains a
parity gap. Kotlin's concrete tokenizer is JVM-only; a shared implementation
must preserve the batch API's input order.

On September 30, Stacey accepted whole-text behavior in Swift and Kotlin as
a documented exception for 2.1.0. Automatic chunking remains deferred.

`ADAPTIVE-HARNESS-ENHANCEMENTS.md` captures the next shared observability and
context-control feature set discovered from the Sandbox2 adaptive harness. These
items are not harness policy; they are Mojentic primitives that should be
implemented evenly across ports after the Python reference shape is settled.

| Enhancement | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| ----------- | ------ | ------ | ---- | ---------- | ----- | ------ |
| Context assembly ledger | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Context append events | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Tool payload measurement | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Provider stream progress and metrics | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Progress state classification | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Thinking and reasoning accounting | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Trace summary API or CLI | 📝 | 📝 | ⚠️ | 📝 | 📝 | 📝 |
| Context assembly policy hooks | 📝 | 📝 | 📝 | 📝 | 📝 | 📝 |
| Validation output summaries | 📝 | 📝 | 📝 | 📝 | 📝 | 📝 |

Notes:

- Rust has harness-local evidence for the partial items; Mojentic ports still
  need shared trace/event surfaces.
- Context assembly policy hooks should come after ledger and append tracing.
- Validation output summaries are reusable shapes; applications decide what
  counts as validation.

---

## Detailed Feature Reference

This section provides comprehensive feature tables for implementing new ports (e.g., Swift).

### Layer 1: LLM Integration

#### Core Broker & Gateway

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **LLM Broker** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Core interface for LLM interactions |
| **Gateway Trait/Behaviour** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Abstract interface for providers |
| **Text Generation** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Basic completion API |
| **Structured Output** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | JSON schema-based responses |
| **Streaming Responses** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Ollama with full recursive tool execution |
| **Tool Calling** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Recursive tool execution |
| **Message History** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Conversation context |
| **Correlation IDs** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Request tracing (Kotlin: opaque `String?` to avoid leaking experimental `kotlin.uuid.Uuid`) |
| **CompletionConfig** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Unified config object for LLM parameters |
| **Reasoning Effort** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | low/medium/high reasoning effort control |
| **Thinking Traces** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Model reasoning traces in gateway response |

#### Gateway Implementations

| Gateway | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **OpenAI** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Full featured (Kotlin: `mojentic-openai` module, Ktor Client, JSON schema response format, SSE streaming, parallel tool calls, reasoning effort for o-series) |
| **Ollama** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Full impl with streaming |
| **oMLX** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Local Apple Silicon server over the OpenAI protocol, contract in OMLX-2026-09.md, released in 2.1.0. Names follow each port's acronym style: `OMLXGateway` (Python, TypeScript, Swift), `Mojentic.LLM.Gateways.OMLX` (Elixir), `OmlxGateway` (Rust, Kotlin; Kotlin in `mojentic-openai`, package `com.mojentic.omlx`). All six verified against a live oMLX 0.7.0rc1 server on 2026-09-29 |
| **Anthropic (Claude)** | ✅ | ❌ | ❌ | 📝 | ✅ | ✅ | Python + Swift + Kotlin (Swift: behind `anthropic` package trait; Kotlin: `mojentic-anthropic` module — Messages API, system→top-level field, tool_use/tool_result blocks, base64 images, SSE streaming, forced-tool completeJson, `reasoning_effort` filtered with warning); TypeScript planned |
| **File Gateway** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Python: file-based mocking |
| **Tokenizer Gateway** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | Token counting (Swift: approximate `chars/4` default; bring-your-own protocol. Kotlin: JVM-only `JtokkitTokenizerGateway` shipped in `mojentic-openai`; Kotlin/Native consumers inject their own implementation) |
| **Embeddings Gateway** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Vector embeddings (Kotlin: `OpenAIEmbeddingsGateway`) |

#### Ollama Gateway Features

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- |
| Chat Completions | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Structured Output | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tool Calling | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Streaming | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Streaming + Tools | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Image Analysis | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Model Listing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Embeddings | ✅ | ✅ | ✅ | ✅ | ✅ | 📝 |
| Message Adaptation | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Reasoning Effort (think) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Thinking Traces | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

#### Message System

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Message Types** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | System, User, Assistant, Tool |
| **Multimodal (Images)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Image content in messages |
| **Tool Call Messages** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Tool request/response |
| **Message Composers** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Helper builders (Kotlin: `LlmMessage.system/user/assistant/tool` factories) |
| **Content Annotations** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Python-only: metadata |
| **Audience Targeting** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Python-only: routing |
| **Priority System** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Python-only: importance |

#### Tool System

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Tool Trait/Behaviour** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Base interface |
| **Tool Descriptors** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | JSON schema definitions |
| **Tool Execution** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Kotlin: `suspend fun execute(arguments)` |
| **Parallel Tool Execution** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `ToolRunner` abstraction; serial default for the chat broker; Kotlin: `ParallelToolRunner` opt-in (Phase 3-A) |
| **Tool Cancellation (AbortSignal)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Idiomatic per language: asyncio.Event / Task.shutdown / CancellationToken / AbortSignal / Swift Task.checkCancellation / Kotlin coroutine cancellation |
| **Tool Wrapper** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Agent as tool (delegation) |
| **Date Resolver Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | Natural language dates (Kotlin: Phase 1 minimal parser — today/tomorrow/yesterday/in N units/N units ago/next-or-last weekday/ISO passthrough. No full `parsedatetime` equivalent on Native yet.) |
| **Current DateTime Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Current time access |
| **File Tools (8 tools)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Read/Write/List/etc. Kotlin: sandboxed `FilesystemGateway` + okio-backed impl; `fileToolsFor(fs)` |
| **Task Manager Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Ephemeral tasks; Kotlin: `EphemeralTaskList` + 7 tools via `taskToolsFor(list)` |
| **Ask User Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Interactive input; Kotlin: `AskUserTool` + `UserInteractionGateway`, JVM `ConsoleUserInteractionGateway` |
| **Tell User Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | User output; same gateway abstraction as ask_user |
| **Web Search Tool** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Organic search; Kotlin: `WebSearchGateway` + `OrganicWebSearchTool`, SerpApi-backed gateway in `mojentic-websearch-serpapi` |

#### Chat Session

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Session Management** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Conversation state (Kotlin: `Mutex`-protected history, atomic update + rollback) |
| **Message History** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Context retention |
| **Context Window** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ | Token limit management (Kotlin: `TokenizerGateway` interface ships in Phase 2; ChatSession doesn't auto-trim yet) |
| **System Prompts** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Initial instructions |
| **Tool Integration** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Session-level tools |
| **Streaming Send** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Stream responses with auto history management |

### Layer 2: Tracer System

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Tracer System** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Event recording |
| **Event Store** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Event persistence; Kotlin: `Mutex`-protected buffer + `SharedFlow` live stream |
| **Event Types** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | LLM/Tool/Agent events; Kotlin: `sealed interface TracerEvent` |
| **Null Tracer** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Null object pattern |
| **Correlation Tracking** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Request correlation |
| **Performance Metrics** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Duration tracking (kotlin.time.Duration) |
| **Event Querying** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Filter/search events (type / time-window / predicate / getLastN) |
| **LLM Call Events** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Call tracking |
| **LLM Response Events** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Response tracking |
| **Tool Call Events** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Tool invocation tracking |
| **Tool Batch Events** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Aggregate per-batch stats (parallel runner) |
| **Agent Events** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Agent lifecycle; Kotlin: `AgentInteractionEvent` emitted by `AsyncDispatcher` |

### Layer 4: Realtime Voice

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **RealtimeVoiceBroker** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Sibling to LlmBroker |
| **OpenAI Realtime Gateway** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | WebSocket transport; Kotlin: Ktor Client (OkHttp on JVM/Android) |
| **Server VAD turn detection** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | |
| **Manual VAD / push-to-talk** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | turn_detection: 'none' / `VadConfig.Manual` + `session.commit()` |
| **Interruption / barge-in** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Manual + speech_started; Elixir: async Task keeps GenServer responsive; Swift: cooperative Task cancellation; Kotlin: cooperative `Job.cancel()` on the tool-dispatch job + `ResponseCancel` |
| **Parallel tool calls in voice turn** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Inherits ParallelToolRunner |
| **Vendor-neutral event union** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | RealtimeEvent enum / struct + raw access; Kotlin: sealed interface |
| **Raw event escape hatch** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | session.raw_events() / rawEvents() / transport pid; Kotlin: `session.rawEvents: Flow<JsonObject>` |
| **Audio in/out streams** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | numpy int16 / binary PCM16 / `Vec<i16>` / Int16Array / Swift [Int16] @ 24kHz; Kotlin: `Flow<AudioFrame>` carrying `ShortArray` @ 24kHz |
| **Tool cancellation on interrupt** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | asyncio.Event / atomics ref (wired to interrupt/1) / CancellationToken / AbortSignal / Swift Task.cancel; Kotlin: cooperative coroutine cancellation on the dispatch `Job` |

### Layer 3: Agent System

#### Core Agent Infrastructure

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Base Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Agent trait/interface (Kotlin: single `Agent` interface; `suspend` collapses sync/async) |
| **Base Async Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Async agent support (Kotlin/Swift: async-first — single surface) |
| **Base LLM Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | LLM-enabled agents (Kotlin: `BaseAsyncLlmAgent`; Swift: `AsyncLLMAgent`) |
| **AgentEventAdapter** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Event-driven agent wrapper |
| **Event System** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Event types (Kotlin: `Event` / `TerminateEvent`) |
| **Dispatcher** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Event routing (Kotlin/Swift: async-first — covered by `AsyncDispatcher`) |
| **Async Dispatcher** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Async event processing (Kotlin: coroutine queue + `TerminateEvent` shutdown) |
| **Router** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Event-to-agent routing (Kotlin: `KClass<out Event>`-keyed) |
| **Shared Working Memory** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Context sharing (Kotlin: `Mutex`-protected `Map<String, JsonElement>`) |

#### Agent Implementations

| Agent Type | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| ------------ | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Async LLM Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | LLM with async processing (Kotlin: `BaseAsyncLlmAgent`) |
| **Async Aggregator Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Result aggregation (Kotlin: `AsyncAggregatorAgent` keyed by correlationId) |
| **Iterative Problem Solver** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Multi-step reasoning (Kotlin: chat-session loop with DONE/FAIL termination) |
| **Simple Recursive Agent** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Self-recursive processing (Kotlin: `SolverEvent` history + `withTimeoutOrNull`) |
| **ReAct Pattern** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Reasoning + Acting (Swift: collapses Thought/Action/Observation into broker's recursive tool loop with ReAct system prompt; Kotlin: single-class `ReActAgent` with `FINAL ANSWER:` marker, reuses broker's recursive tool dispatch) |

### Examples by Complexity Level

#### Level 1: Basic LLM Usage

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **simple_llm** | Basic text generation | Broker, Gateway |
| **list_models** | List available models | Gateway |
| **simple_structured** | Schema-based structured output | Broker, JSON Schema |
| **simple_tool** | Single tool usage (DateResolver) | Broker, Tool system |

#### Level 2: Advanced LLM Features

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **broker_examples** | Comprehensive broker features | All broker features |
| **streaming** | Streaming with tool support | Streaming API |
| **chat_session** | Interactive chat | ChatSession |
| **chat_session_with_tool** | Chat with tools | ChatSession, Tools |
| **image_analysis** | Multimodal image analysis | Vision models |
| **embeddings** | Vector embeddings | Embeddings API |
| **current_datetime_tool** | DateTime tool demo | CurrentDateTimeTool |

#### Level 3: Tool System & Extensions

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **file_tool** | File operations | File tools |
| **coding_file_tool** | Code-aware file ops | File tools |
| **broker_as_tool** | Broker as tool (delegation) | Tool wrapping |
| **ephemeral_task_manager** | Task management | TaskManager |
| **tell_user** | User communication | TellUser tool |
| **ask_user** | User input | AskUser tool |
| **web_search** | Web search | WebSearch tool |

#### Level 4: Tracing & Observability

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **tracer_demo** | Tracer system demo | TracerSystem |

#### Level 5: Agent System Basics

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **async_llm** | Async LLM agents | AsyncDispatcher, Agents |
| **async_dispatcher** | Event routing | AsyncDispatcher, Router |

#### Level 6: Advanced Agent Patterns

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **iterative_solver** | Multi-iteration solving | IterativeProblemSolver |
| **recursive_agent** | Self-recursive agent | SimpleRecursiveAgent |
| **solver_chat_session** | Interactive solver | Solver + ChatSession |

#### Level 7: Multi-Agent & Specialized

| Example | Description | Dependencies |
| --------- | ------------- | -------------- |
| **react** | ReAct pattern | ReAct agent |
| **working_memory** | Shared memory | SharedWorkingMemory |

---

## Remaining Differences

### Gateway Coverage

| Gateway | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- | ------- |
| **Anthropic** | ✅ | ❌ | ❌ | 📝 | 📝 | ✅ | Python + Kotlin currently; TypeScript planned |
| **File Gateway** | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 | Python: file-based mocking for tests |

### Reasoning controls by provider (aligned in 4.0.0)

Every port sends the same controls. The 3.x differences are in this file's Git
history.

**The 4.0 rule: native or nothing.**

1. Each control maps to the provider's native equivalent. OpenAI: Disabled
   sends `reasoning_effort: "none"`, and Low, Medium, High and XHigh send their
   own names. Anthropic: Disabled sends `thinking: {type: "disabled"}`, Enabled
   sends `thinking: {type: "adaptive"}`, and the named levels send
   `output_config.effort`. oMLX: `enable_thinking` at the top level.
2. When a provider has no native equivalent, the gateway fails before
   dispatch. OpenAI has no plain Enabled.
3. A gateway never omits a control, substitutes another, or guesses support
   from a model name. The provider enforces what each model supports, and its
   HTTP 400 returns as the gateway's typed error. This removes the name-based
   reasoning-model fallback in every OpenAI registry.

Support varies by model and changes monthly: OpenAI accepts `none` on GPT-5.2
and later but not on GPT-5, the o-series, GPT-6 Astra or GPT-6.1 Sol, and
Anthropic's Opus 5.5 cannot disable thinking while Haiku 5.5 can at `high`
effort or below. A per-model table in six ports would be wrong within a
quarter. 4.0 also implements the proposal for a zero-argument Anthropic tool
call: it counts as the first token when its block completes.

The OpenAI part of the rule applies to both APIs. On Responses, the effort is
`reasoning.effort`. On Chat Completions, the registry still chooses between
`max_tokens` and `max_completion_tokens`, from exact model entries only.

| 4.0 work | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| -------- | ------ | ------ | ---- | ---------- | ----- | ------ |
| OpenAI Disabled to `none` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| OpenAI XHigh to `xhigh` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Drop model-name guessing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Anthropic native mapping | ✅ | n/a | n/a | n/a | ✅ | ✅ |
| oMLX `enable_thinking` at top level | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

### File sandbox (4.0.1)

The file tools keep a model inside one directory. Every port:

- checks a directory and a file name together, as written and after links are followed,
  also for places that do not exist yet
- lets links that stay inside work, and skips other links in recursive searches
- never lists anything outside the sandbox for a glob
- bounds the work of a pattern that a model supplies

Two limits remain in every port, and each port documents them: another process can
change a link between the check and the use, and a hard link looks like any other file.

Pattern searches differ by platform:

| Port | How a regular expression search is bounded |
| ---- | ------------------------------------------ |
| Elixir | The match limit of PCRE for each match, and 1 second for the whole search |
| Python | 1 second for the whole search, in a helper process |
| Rust | Matching in linear time (`regex`), so no limit |
| TypeScript | 1 second for the whole search (`node:vm`) |
| Kotlin | Matching in linear time (RE2/J), and a limit of 5 billion steps. RE2 syntax: no lookaround or backreferences |
| Swift | Has no pattern search |

Known differences: each port keeps the glob syntax it had. Python raises an error for a
glob that leads outside, and the others return nothing. Only Swift can delete and move, and
it refuses to delete or move the sandbox directory itself.

### OpenAI Responses API (4.0.0)

OpenAI's newer reasoning models accept tools only on the Responses API
([#5](https://github.com/svetzal/mojentic-unify/issues/5)). 4.0.0 makes it the
default and keeps Chat Completions as the legacy choice. The contract is
`OPENAI-RESPONSES.md`, and the release plan is `RELEASE-4.0.0.md`.

| Work | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| ---- | ------ | ------ | ---- | ---------- | ----- | ------ |
| Responses by default, Chat Completions selectable | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Native items kept across tool rounds | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Streaming through Responses | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Recovery capability entries | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Known differences that 4.0.0 ships with:

- **Unfinished ordinary completions.** On the Responses API, the ports whose ordinary
  call returns text (Python, Elixir, Rust, TypeScript) return an
  incomplete-completion error. Swift and Kotlin return the response with its finish
  reason. On the other gateways, only Elixir returns an error, as in 3.x.
- **Rust's single-turn events API** sends one request, without recovery, as in 3.x.
- **Anthropic streams.** Python does not stream Anthropic.

### Test design: no real network in tests (in progress, 2026-10-19)

The 3.0 recovery, timing and fidelity work added tests that drive gateways
through real local HTTP servers with wall-clock assertions. That breaks the
principle in `AGENTS.md`: only mock gateway and boundary types. Counted on
2026-10-18: Swift 85 test files (one hand-written socket server,
`RecoveryLoopback.swift`), Elixir 23 (`scripted_completion_server.ex`,
`chunked_http_server.ex`, with 900-second gate timeouts), TypeScript 16,
Kotlin 12, Python 10, Rust 7. Swift's CI shows the cost: green runs take about
5 minutes, failed runs 31 minutes, and four runs since 2026-10-12 hung until
GitHub's 6-hour limit.

The cause was our tooling, not the original intent. The recovery contract asked
for "scripted HTTP transports or fake provider boundaries", and the oMLX
contract allowed "a local socket". Foundry's campaign formation read that as
"scripted loopback HTTP", its executor prompt asked for proof "through the real
boundary", and its reviewers rejected stubs.

Stacey decided on 2026-10-18 that this is done now, not in 3.1, and that no test
makes a real network connection (`AGENTS.md`, "Tests Are the Executable Spec").
The recovery and oMLX contracts are revised to match. Each port has a Foundry
campaign, `<port>-no-network-tests`, on `mojility-ops-01`. It replaces the
real-server tests with the HTTP library's in-process test transport or a fake
gateway and an injected clock. No loopback smoke tests remain. Every CI job
gets `timeout-minutes`; on 2026-10-18 no job in any port set it. microgentic
has the same campaign. On 2026-10-19 the Python, Rust, TypeScript and Kotlin
campaigns are complete. Swift is complete on 2026-10-19. Its campaign removed
the servers, and a Mac session fixed the in-process fixture's empty request
bodies on Darwin and made the gate checks run without python3 (CI run
39356560368, all jobs green). Elixir is still running.

| Work | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| ---- | ------ | ------ | ---- | ---------- | ----- | ------ |
| No sockets, servers or registry calls | ✅ | 📝 | ✅ | ✅ | ✅ | ✅ |
| No real sleeps or wall-clock limits | ✅ | 📝 | ✅ | ✅ | ✅ | ✅ |
| CI `timeout-minutes` on every job | ✅ | 📝 | ✅ | ✅ | ✅ | ✅ |

### Message Features (Python-only)

| Feature | Python | Others | Swift | Kotlin | Notes |
| --------- | -------- | -------- | ------- | ------- | ------- |
| Content Annotations | ✅ | ❌ | ❌ | 📝 | Message metadata |
| Audience Targeting | ✅ | ❌ | ❌ | 📝 | Message routing |
| Priority System | ✅ | ❌ | ❌ | 📝 | Message importance levels |

### Advanced Features

| Feature | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| --------- | -------- | -------- | ------ | ------------ | ------- | ------- |
| AgentEventAdapter | ✅ | ❌ | ❌ | ❌ | ❌ | 📝 |
| Configuration Files | ✅ | 📝 | ⚠️ | 📝 | ❌ | 📝 |
| Builder Pattern | ✅ | ❌ | ⚠️ | 📝 | ❌ | 📝 |
| Connection Pooling | ⚠️ | 📝 | ⚠️ | 📝 | ❌ | 📝 |
| Retry Logic | ⚠️ | ❌ | ❌ | ❌ | ❌ | 📝 |

### Python-Only Examples

These utility scripts exist only in Python and are not planned for other ports:

- `ensures_files_exist.py` - File existence verification
- `raw.py` - Raw gateway debugging
- `characterize_ollama.py` / `characterize_openai.py` - Gateway characterization
- `fetch_openai_models.py` - Model metadata fetching
- `model_characterization.py` - Model benchmarking
- `oversized_embeddings.py` - Embedding size testing
- `design_analysis.py` / `file_deduplication.py` - Analysis utilities
- `broker_image_examples.py` / `image_broker*.py` - Specialized image demos
- `openai_gateway_enhanced_demo.py` - OpenAI feature demo
- `simple_llm_repl.py` - REPL interface
- `tracer_qt_viewer.py` - Qt GUI for tracer events
- `routed_send_response.py` - Complex routing patterns

---

## Documentation Philosophy

The Mojentic documentation follows a structured approach that emphasizes learning through practical use cases while maintaining comprehensive API reference material.

### Core Principles

1. **Tools as Examples**: Provided tools (File Tools, Task Management, Web Search) are reference implementations demonstrating how to build custom tools, not core library features.
2. **Use Cases First**: Documentation is organized around practical tutorials that guide users through complete scenarios.
3. **Self-Contained Tutorials**: Each use case guide includes all necessary context, imports, and explanations without requiring navigation across multiple pages.
4. **Clear Separation**: Documentation is structured into distinct sections:
   - **Use Cases**: Complete, tutorial-style guides for common scenarios
   - **Examples**: Reference implementations of tools and patterns
   - **Core Concepts**: API documentation and technical details

### Documentation Structure

Each library's documentation site includes:

| Section | Purpose | Content Type |
| --------- | --------- | -------------- |
| **Use Cases** | Learning path for common scenarios | Self-contained tutorials with Why/When/How structure |
| **Examples** | Reference implementations | Code examples with explanations |
| **Core Concepts** | API reference | Technical documentation of library features |

### Use Case Coverage

Each library provides tutorials for these core use cases:

| Use Case | Description | Key Features Demonstrated |
| ---------- | ------------- | -------------------------- |
| **Building Chatbots** | Creating conversational agents with context | Chat sessions, message history, system prompts |
| **Structured Output** | Extracting data from unstructured text | Schema definition, JSON validation, type safety |
| **Building Agents** | Creating autonomous problem-solving systems | Tool usage, reasoning loops, multi-step execution |
| **Image Analysis** | Working with multimodal inputs | Vision models, image processing |

### Library-Specific Documentation Adherence

| Library | Use Cases Section | Examples Section | Tutorial Format | Self-Contained | Notes |
| --------- | ------------------ | ------------------ | ----------------- | ---------------- | ------- |
| **Python** | ✅ | ✅ | ✅ | ✅ | Reference implementation; most comprehensive |
| **Elixir** | ✅ | ✅ | ✅ | ✅ | Uses ExDoc with grouped extras |
| **Rust** | ✅ | ✅ | ✅ | ✅ | Uses mdBook with chapter organization |
| **TypeScript** | ✅ | ✅ | ✅ | ✅ | Uses VitePress with sidebar navigation |
| **Swift** | ✅ | ✅ | ✅ | ✅ | DocC catalog shipped per SWIFT.md §6 |
| **Kotlin** | ✅ | ✅ | ✅ | ✅ | Dokka v2 multi-module HTML shipped Phase 7; four Use Case guides under `docs/use-cases/` |

### Documentation Tooling

| Library | Tool | Config File | Structure |
| --------- | ------ | ------------- | ----------- |
| **Python** | MkDocs | `mkdocs.yml` | Navigation-based sections |
| **Elixir** | ExDoc | `mix.exs` | Grouped extras with regex patterns |
| **Rust** | mdBook | `book/src/SUMMARY.md` | Chapter-based hierarchy |
| **TypeScript** | VitePress | `docs/.vitepress/config.mts` | Sidebar item groups |
| **Swift** | DocC | `Sources/Mojentic/Mojentic.docc/` | DocC tutorials + auto-generated API reference |
| **Kotlin** | Dokka v2 | `mojentic-kt/docs/` | Dokka multi-module HTML + handwritten Markdown use-case guides (shipped Phase 7) |

### Example Tool Documentation

All provided tools are documented as examples with emphasis on extensibility:

| Tool Category | Python | Elixir | Rust | TypeScript | Swift | Kotlin | Presentation |
| --------------- | -------- | -------- | ------ | ------------ | ------- | ------- | -------------- |
| **File Tools** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | "Example: File Tools" (Kotlin: `examples/file-tool`) |
| **Task Management** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | "Example: Task Management" (Kotlin: `examples/ephemeral-task-manager`) |
| **Web Search** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | "Example: Web Search" (Kotlin: `examples/web-search`) |

Each example guide includes:

- Introduction emphasizing it's a reference implementation
- Description of what the tool demonstrates
- Complete usage examples
- Guidance on customization and extension

---

## Philosophical Differences: Data Modeling Approaches

The three implementations represent fundamentally different approaches to working with data, each with distinct advantages:

### Python: Runtime Validation (Pydantic)

**Philosophy**: Trust but verify at runtime

- Classes with rich validation logic
- Runtime type coercion and conversion
- Detailed error messages for invalid data
- Schema generation from classes

**Example Mindset**:

```python
class Message(BaseModel):
    role: str
    content: str

    @field_validator('role')
    def validate_role(cls, v):
        if v not in ['user', 'assistant', 'system']:
            raise ValueError('Invalid role')
        return v
```

### Elixir: Data Transformation ("Thinking in Data")

**Philosophy**: Data flows through transformations; structure emerges from use

- Plain maps and structs without behavior
- Pattern matching for destructuring and validation
- Pipelines transform data through functions
- Shape is validated by usage, not declaration
- Guards and pattern matching provide implicit contracts

**Example Mindset**:

```elixir
# Data is just data - structs are lightweight
%Message{role: :user, content: "Hello"}

# Pattern matching validates structure through use
def handle_message(%Message{role: :user, content: content}) when is_binary(content) do
  # Compiler ensures we handle the shape we expect
  process_user_message(content)
end

# Data transformations in pipelines
messages
|> Enum.filter(&match?(%{role: :user}, &1))
|> Enum.map(&Message.from_map/1)
|> validate_messages()
```

**Key Insight**: Elixir doesn't validate data against schemas - it uses pattern matching to destructure it. If the pattern doesn't match, the function clause doesn't fire. This is "thinking in data" - the shape of data determines program flow, not types per se.

### Rust: Compile-Time Guarantees

**Philosophy**: Invalid states unrepresentable

- Strong static typing with zero-cost abstractions
- Enum variants encode state transitions
- Type system prevents entire classes of bugs
- Traits define behavior contracts

**Example Mindset**:

```rust
enum MessageRole {
    User,
    Assistant,
    System,
}

struct Message {
    role: MessageRole,  // Can ONLY be valid roles
    content: String,
}

// Invalid state cannot be constructed
// let msg = Message { role: "invalid", content: "..." }; // Compile error!
```

### Comparison Summary

| Aspect | Python (Pydantic) | Elixir (Pattern Matching) | Rust (Type System) |
| -------- | ------------------- | -------------------------- | ------------------- |
| **When validated** | Runtime | At usage (pattern match) | Compile time |
| **Invalid data** | Throws exception | Function clause doesn't match | Cannot compile |
| **Flexibility** | Very high | High | Lower (by design) |
| **Performance** | Validation overhead | Minimal overhead | Zero overhead |
| **Philosophy** | "Trust but verify" | "Let it crash / flow" | "Make invalid states unrepresentable" |
| **Learning curve** | Gentle | Moderate | Steep |
| **Refactoring** | Tests catch issues | Pattern match exhaustiveness warnings | Compiler catches issues |
| **Best for** | Rapid development, external APIs | Concurrent systems, data pipelines | Systems programming, critical correctness |

### Why Elixir's Approach Matters

Elixir's "thinking in data" philosophy means:

1. **Data is separate from behavior**: Structs hold data, modules transform it
2. **Pattern matching is your validator**: If data doesn't match, function won't execute
3. **Pipelines over mutation**: Data flows through transformations
4. **Let it crash**: Don't defensively validate everything - match what you expect
5. **Implicit contracts**: Function signatures and pattern matches define what data shapes are accepted

This leads to code that's often clearer about what shapes of data it expects and handles, without needing explicit validation code:

```elixir
# These patterns ARE the validation
def process({:ok, %{data: data}}), do: transform(data)
def process({:error, reason}), do: handle_error(reason)
def process(_), do: {:error, :invalid_format}
```

---

## Dependency diligence

The October 23 review checks known advisories with each port's ecosystem tools.
These checks do not guarantee supply-chain integrity. Shared `AGENTS.md` limits
new audit tooling to the port's ecosystem without extra accounts or commercial
services. Native build and behavior checks remain required.

| Port | Check | Current evidence |
| --- | --- | --- |
| Python | `uv run --locked pip-audit` | No known vulnerabilities reported on ops-01. |
| TypeScript | Full `npm audit --audit-level=moderate` | follow-redirects and Vite findings fixed on main; full npm audit reports zero vulnerabilities. |
| Elixir | `scripts/recovery-mix deps.audit` | No vulnerabilities reported on ops-01. |
| Rust | `cargo audit`, `cargo deny check` | 3.0.2 replaces unmaintained chrono (RUSTSEC-2026-0543) with jiff 1; `cargo tree -i chrono --all-features` is empty for the crate and for a fresh consumer of the published 3.0.2. Main builds warning-free on Rust 1.100.0 with cargo-audit 0.23 and cargo-deny 0.22; advisories, bans, licenses and sources pass with no ignores. |
| Swift | Native SwiftPM build/test/lint/DocC | Non-native OSV workflow removed on main; native gates and hosted CI passed, including repaired Swift 6.1 dependency resolution. No suitable native automated advisory check was identified. This is a coverage gap. |
| Kotlin | JVM-only Gradle Dependency-Check | JVM-only configuration delivered on main without .NET, Sonatype or a custom downloader. Six native gates passed; the standard audit could not obtain a complete public NVD feed, so fresh advisory coverage is unavailable. The post-push audit action is disabled while the nightly scan continues to report that gap. |

## Test & Quality Snapshot

| Port | Tests | Coverage | Lint Warnings | Security |
| ------ | ------- | ---------- | --------------- | ---------- |
| Python | 376 | not re-measured 2026-09-24 | 0 (flake8) | pip-audit: no known vulnerabilities (October 23) |
| Elixir | 777 (incl. 18 doctests) | 86.92% | 0 (Credo strict) | deps.audit: no known vulnerabilities (October 23) |
| Rust | 517 unit + 2 integration + 16 doctests | tarpaulin | 0 (clippy -D warnings) | See dependency diligence above |
| TypeScript | 773 | Jest | 0 (ESLint) | full npm audit: no known vulnerabilities after repair (October 23) |
| Swift | 194 (195 with `--traits full`) | not yet measured | 0 (swift-format, SwiftLint strict) | No native advisory check established; gap explicit |
| Kotlin | 275+ JVM, plus iOS simulator arm64 | not yet measured | 0 (ktlint, Detekt) | JVM-only audit configured; fresh NVD data unavailable |

---

## Glossary

- **✅ Complete**: Feature is fully implemented and tested
- **⚠️ Partial**: Feature exists but incomplete or has limitations
- **❌ Not Started**: Feature not yet begun
- **📝 Planned**: Feature documented in plan but not implemented

---

*This document is maintained alongside ELIXIR.md, RUST.md, TYPESCRIPT.md, SWIFT.md, and KOTLIN.md.*

## September 2026 native broker alignment

All six source ports expose a single-response broker call: Python/Elixir/Rust
`generate_response`, TypeScript/Swift/Kotlin `generateResponse`. It returns the
native gateway response without dispatching tools or adding conversation turns.
Callers already supply complete context; this work adds no context-policy hook.

Explicit unlimited tool rounds use Python `None`, Elixir `:infinity`,
TypeScript/Kotlin `null`, Swift `nil`, and Rust's
`with_unlimited_tool_iterations()` builder. Existing finite defaults remain.
These options are distinct from concurrency limits.

The runner corrections preserve unknown-call outcomes in Python, Kotlin and
Swift; configured runner/context dispatch and timeout identity in Elixir; caller
context propagation in TypeScript; and bounded active execution in Kotlin.
Python keeps one assistant message for each parallel batch and uses iterative
follow-up so unlimited rounds do not consume Python recursion frames.

Native response metadata availability still follows each gateway and response
type. Python and Elixir OpenAI responses now retain reported usage, model and
finish reason. This does not assert that every provider or port reports usage.

Verification is recorded in Bedrock's `docs/mojentic-broker-review.md` and its
native harness evaluation. Kotlin's source changes were committed on
2026-09-24 (`7086d63`); its dependency-audit remediation is tracked
separately.

## September 2026 stream and trace evidence alignment

Three capabilities first built in Elixir for Bedrock were aligned across all
six ports on 2026-09-24. The contract, with two rounds of clarifications, is
`ALIGNMENT-2026-09.md`.

| Capability | Python | Elixir | Rust | TypeScript | Swift | Kotlin |
| ---------- | ------ | ------ | ---- | ---------- | ----- | ------ |
| Response format in `CompletionConfig` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Response format forwarded in streaming (OpenAI, Ollama) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Response trace keeps usage, provider model, finish reason, metadata | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Single-turn stream events with terminal evidence (OpenAI) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Single-turn stream events with terminal evidence (Ollama) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Stream events via Anthropic | unsupported | n/a | n/a | n/a | unsupported | unsupported |

Names: Python/Elixir/Rust `generate_stream_events`, TypeScript/Swift/Kotlin
`generateStreamEvents`. Events are content, completed (evidence), and error
(one shared reason vocabulary). Truncated output is an error, never a result.

Known differences that remain, deliberately deferred:

For 2.1.0, Stacey accepted disabled reasoning as Rust-only and deferred
its parity work to 2.2.0 on September 30.

- **Usage shape.** Each port keeps its gateway's existing usage shape.
  TypeScript normalizes Ollama counts; the others keep Ollama's raw keys.
  A shared shape belongs to the adaptive-harness schema work.
- **`generate` finish reasons.** Only Elixir treats a non-stop finish in
  `generate` as an error. Aligning the others is a breaking change tied to
  a later major release (accepted for 2.1.0 on September 30).
- **Cancellation reason.** Only TypeScript emits `cancelled`, because only it
  has an explicit abort signal that fires while the consumer is reading.
- **Swift structured output naming.** `completeJSON` sends schema name
  `Response` with `strict: true`; the streaming path sends `response`.
