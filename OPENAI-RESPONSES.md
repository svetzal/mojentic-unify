# OpenAI Responses API

**Status: binding.** Stacey accepted this contract on 2026-12-14 and decided that
Responses is the default in 4.0.0 (see "Decisions"). Elixir implements it first
and is the reference where this document is silent. The release plan is
`RELEASE-4.0.0.md`.

Request: [mojentic-unify#5](https://github.com/svetzal/mojentic-unify/issues/5).
Status per port is in `PARITY.md`.

## Why

Every port's OpenAI gateway sends completions to `/v1/chat/completions`.
OpenAI's newer reasoning models reject function tools there. Four of the models
tested in the issue reject them at every reasoning setting. Those models accept
tools only on `/v1/responses`.

## Scope

In scope: ordinary, structured and streaming completions through
`/v1/responses`, with tools, images, recovery and tracing.

Out of scope:

- Server-side state (`previous_response_id`, conversations, background mode).
- Hosted tools (web search, file search, code execution, MCP).
- Reasoning summaries and the `max` reasoning effort.
- `context_management`. See [#6](https://github.com/svetzal/mojentic-unify/issues/6).
- Embeddings, model lists and context-window lookup, which do not change.

## Evidence

Captured on 2026-12-14 from the live API with `gpt-6.2-sol`. The first
two tool rounds were repeated with `gpt-6.3-astra`. The requests and responses are in
`fixtures/openai_responses/`. A rule marked "documented" comes from OpenAI's
guides and was not captured.

The API loses reasoning without an error. One request, the second round of a
tool loop, was sent in several forms:

| Change to the request | HTTP | Input tokens | `input_transformations` |
| --------------------- | ---- | ------------ | ----------------------- |
| None | 200 | 415 | empty |
| `id` removed from every item | 200 | 415 | empty |
| `reasoning` item left out | 200 | 140 | empty |
| `encrypted_content` left out | 200 | 140 | empty |
| `reasoning` item moved to the end | 200 | 140 | removed, `prefix_mismatch` |
| Sent to another model | 200 | 140 | removed, `model_mismatch` |
| `encrypted_content` altered | 400 | none | none |

In a second conversation, removing an earlier message or changing the system
prompt also removed the later reasoning, with `prefix_mismatch`.

Two of these losses are not reported at all. For this reason, section 4 requires
the gateway to carry the items, and section 8 requires tests of the request body.

## 1. Selecting the API

The OpenAI gateway uses Responses by default. Chat Completions is the legacy API.
It stays available, because many OpenAI-compatible servers offer only that, but a
caller must select it.

| Port | Responses (default) | Chat Completions (legacy) |
| ---- | ------------------- | ------------------------- |
| Python | `OpenAIGateway()` | `OpenAIGateway(api="chat_completions")` |
| TypeScript | `new OpenAIGateway()` | an `api: 'chat_completions'` option |
| Rust | `OpenAIConfig::default()` | `api: OpenAIApi::ChatCompletions` on `OpenAIConfig` |
| Swift | `OpenAIGateway(...)` | `api: .chatCompletions` |
| Kotlin | `OpenAIGateway(...)` | `api = OpenAIApi.ChatCompletions` |
| Elixir | `Mojentic.LLM.Gateways.OpenAI` | `Mojentic.LLM.Gateways.OpenAIChatCompletions`, because Elixir selects a gateway by module |

- Where `api` takes a name, the two values are `responses` and
  `chat_completions`.
- A custom base URL does not change the default. A caller of an
  OpenAI-compatible server selects Chat Completions. This is a breaking change.
  The CHANGELOG and the gateway guide give it as the first migration step.
- The legacy API sends the same requests as in 3.x, except for the reasoning
  controls that `PARITY.md` aligns in 4.0.
- The oMLX gateway does not change. It continues to use Chat Completions.
- An unknown value is an argument error, in the port's idiom, before any request.
- The gateway never selects the API from the model name. It never sends a failed
  request again to the other API.
- `OPENAI_API_KEY`, `OPENAI_API_ENDPOINT` and the timeout apply to both. The
  Responses path is the base URL plus `/responses`.

## 2. Request

`POST {base}/responses`. Do not use the OpenAI model registry on this path. Send
each control that the caller set, and let the provider reject what the model does
not support. This is the 4.0 rule in `PARITY.md`, "native or nothing".

| Config | Request body |
| ------ | ------------ |
| model | `model` |
| messages | `input`, see section 3 |
| (always) | `store: false` |
| max_tokens | `max_output_tokens`, when set. It includes reasoning tokens |
| temperature, top_p | the same names, when set |
| reasoning_effort | `reasoning: {effort: <value>}`, when set. Disabled sends `none`. Enabled fails before dispatch |
| response_format | `text: {format: ...}`, see below |
| tools | `tools`, see below |
| top_k, num_ctx | as the port's Chat Completions path treats them |

`gpt-6.2-sol` rejects `temperature`, `top_p`, the effort `none`, and a
`max_output_tokens` value below 16. Each is an HTTP 400. Return it as the
provider error. Do not remove or change the value.

**Tools.** The descriptor is flat:

```json
{"type": "function", "name": "lookup_balance", "description": "...",
 "parameters": {"type": "object"}, "strict": false}
```

Always send `strict`. Use the descriptor's own value if it has one, or `false`.
When `strict` is absent, the API changes the schema: in the capture it made an
optional parameter required. Chat Completions does not do this, so an absent
`strict` would change how existing tools behave.

**Structured output.** The same rule applies to `strict`:

| Response format | `text.format` |
| --------------- | ------------- |
| absent | omit `text` |
| text | `{type: "text"}` |
| JSON object, no schema | `{type: "json_object"}` |
| JSON object with schema | `{type: "json_schema", name: "response", schema: <schema>, strict: false}` |

When `strict` is absent here, the API treats the schema as strict. It rejects a
schema that has optional properties or no `additionalProperties: false`.

## 3. Messages to input items

| Message | Input items |
| ------- | ----------- |
| system | `{role: "system", content: <text>}` |
| user, text | `{role: "user", content: <text>}` |
| user, images | `{role: "user", content: [{type: "input_text", text}, {type: "input_image", image_url}]}`. `image_url` is a string: a URL or a data URL |
| assistant with native items for this API | those items, unchanged and in order, and nothing else |
| assistant without native items | `{role: "assistant", content: <text>}` when there is text, then one `function_call` per tool call |
| tool | `{type: "function_call_output", call_id, output: <text>}` |

- A `function_call` item has `type`, `call_id`, `name` and `arguments`. The
  `arguments` value is a JSON string. `call_id` is the tool call's ID. The
  item's own `id` is a different value, and is not needed.
- Every `function_call` needs its output, and every output needs its call. The
  API rejects a request that has only one of them.

## 4. Native items

`GatewayResponse` and `LlmMessage` each get one optional field, `native_items`:

| Part | Content |
| ---- | ------- |
| `api` | `openai_responses` |
| `model` | the model the request named |
| `items` | the response's `output` array, unchanged and in order |

- The items are opaque. Keep every field and every item type, including types
  the port does not know. Do not decode and encode them through a typed model
  that drops fields.
- The broker copies the field from the response to the assistant message that it
  adds during a tool loop. It always does this. It is not controlled by
  `preserve_reasoning`, because without the items the tool loop loses reasoning
  without an error.
- Across user turns, `ChatSession` keeps native items when `preserve_reasoning`
  is true. When it is false, the session keeps the same history as it does now.
  On this API, OpenAI accepts `preserve_reasoning`. The Chat Completions API
  still rejects it.
- The Responses path uses native items only when `api` matches. Any other
  gateway ignores the field and uses `content` and `tool_calls`.
- When the model changes, still send the items. The API removes the reasoning it
  cannot use and reports it.
- Native items take the place of `content` and `tool_calls`. A caller who edits
  an assistant message must clear its native items.
- A retained `reasoning` item without `encrypted_content` is an error before
  dispatch, because the API ignores it without a report.
- Default formatting, logs and safe errors omit native items, as
  `TRANSIENT-RECOVERY-2026-10.md` requires for private evidence.

### Reasoning that the API removed

When `input_transformations` is not empty, put it in response metadata under
that key and log a warning. Do not retry and do not fail.

Reasoning is tied to everything before it. If a session removes an old message
or changes the system prompt, the API discards the reasoning that follows. Put
this in the `ChatSession` guide. A compaction strategy (#6) has the same effect.

## 5. Response

| Response | Gateway response |
| -------- | ---------------- |
| `output_text` parts of the `message` items, joined in order | content |
| `function_call` items | tool calls, with `call_id` as the ID |
| `output` | native items |
| `model` | provider model |
| `usage` | usage, exactly as reported |
| `id`, `status`, `incomplete_details`, `input_transformations` | metadata |

- `content` is null when there is no `message` item.
- Structured output uses the last `message` item only.
- A port whose usage type has fixed counts maps `input_tokens` to prompt tokens
  and `output_tokens` to completion tokens. It puts the whole reported object in
  metadata under `usage`.
- `reasoning` items do not become `thinking`. Their readable text is empty
  unless the caller requests a summary, which is out of scope.

The API has no finish reason. Derive one, so that the broker's existing rules
apply:

| Response | Finish reason |
| -------- | ------------- |
| `completed` with a `refusal` part | `refusal`, with its text in metadata under `refusal` (documented) |
| `completed` with a `function_call` | `tool_calls` |
| `completed`, otherwise | `stop` |
| `incomplete`, reason `max_output_tokens` | `length` |
| `incomplete`, any other reason | that reason, unchanged |
| `failed` | none. Return a provider error with the `error` object's code |
| any other status | none. Return an invalid-response error |

Never execute a tool call from an `incomplete` response. Its arguments can be
cut off.

## 6. Streaming

Send `stream: true`. Usage arrives without `stream_options`.

| Event | Action |
| ----- | ------ |
| `response.output_text.delta` | content chunk from `delta` |
| `response.function_call_arguments.delta` | tool-call progress |
| `response.output_item.done` with a `function_call` | one complete tool call |
| `response.completed` | terminal. Apply section 5 to `response` |
| `response.incomplete` | terminal. Apply section 5 to `response` |
| `response.failed`, `error` | terminal provider error (documented) |
| any other event | ignore |

- There is no `[DONE]` marker. `response.completed` is the proof of completion.
  A stream that ends without a terminal event is an `incomplete_stream` error.
- Take native items from the terminal event's `response.output`. Do not take them
  from `response.output_item.added`, where `encrypted_content` is incomplete.
- Execute tools only after `response.completed`.
- The first non-empty text or arguments delta starts the first-token clock.
  Reasoning items and empty deltas do not.
- Pass usage on as reported. The captured `response.incomplete` event reported
  zero tokens.
- The single-turn events API keeps the rules in `ALIGNMENT-2026-09.md` section 3.
  A `function_call` item is an `unexpected_tool_calls` error. Success needs
  `response.completed` with a finish reason of `stop`.

## 7. Recovery and tracing

- `TRANSIENT-RECOVERY-2026-10.md` applies unchanged. The encoded body, native
  items included, is identical on every attempt.
- Delivered text and tool fragments are semantic progress. Other events are raw
  progress only.
- The Responses API gets its own recovery capability entries. Read the Responses
  documentation for each value. Do not copy the Chat Completions entries.
- Trace events record which API was used, in metadata under `api`. The trace does
  not record native items, except through the explicit wire observer.

## 8. Tests

Use the HTTP library's in-process transport. Open no socket. At minimum:

1. The default gateway sends to `/responses`. With Chat Completions selected, it
   sends the same body as 3.x to `/chat/completions`.
2. Each row in section 2 produces the expected body. `store` is `false` on every
   request, and `strict` is present on every tool and JSON schema.
3. An unknown model name changes nothing in the request.
4. A broker call runs `tool_round_1`, `_2` and `_3`. The `input` of each request
   equals the fixture's, including item order. Each tool runs once.
5. The same broker call through streaming sends the same second request.
6. Remove, reorder or change one native item in the test's expected request. The
   comparison must fail. This proves that test 4 detects a loss the API hides.
7. `reasoning_removed` puts `input_transformations` in metadata and succeeds.
8. `truncated` and `stream_truncated` give the finish reason `length`. No tool
   runs.
9. An `incomplete` response that contains a `function_call` runs no tool.
10. `structured` returns the object, and a refusal is not a successful result.
11. `stream_tool_call` gives exactly one tool call, and native items with the
    complete `encrypted_content`.
12. A stream cut before its terminal event is an `incomplete_stream` error.
13. Unknown events are ignored. Unknown output item types are returned unchanged
    in the next request.
14. `ChatSession` keeps native items across turns only with
    `preserve_reasoning`.
15. A conversation with native items works through another gateway, which sends
    none of them.
16. Sentinel values in native items do not appear in errors, logs or default
    formatting.

Refusal and `failed` responses have no captured fixture. Write those from the
documentation, and mark them as constructed.

Each port also has one example program that runs a two-round tool call on the
live API. Run it with `gpt-6.2-sol` and `gpt-6.3-astra` before the port is marked
done. Do not put it in the test suite.

## Done means

- The port's full quality gate passes.
- The live example completes on both models.
- The port's CHANGELOG and gateway guide are updated. The guide says when to
  select the legacy API, and what editing history does to reasoning.
- The port's rows in `PARITY.md` are updated.

## Decisions

Stacey made these on 2026-12-14:

1. Responses is the default now, in 4.0.0. Chat Completions is the legacy method.
2. Elixir selects the API by module.
3. `store: false` is always sent, with no setting to change it.
4. Native items are always kept inside a tool loop. `preserve_reasoning` controls
   only later user turns.
5. The reasoning-control alignment ships in the same release.

The names of the Elixir modules follow from decisions 1 and 2: the existing module
takes the default, and the new module is the legacy one.

## Clarifications from the Elixir pass, 2026-12-14

These bind every port. They settle the points that Elixir reported.

1. **Two names.** `native_items.api` is `openai_responses`, because it names a
   provider's format. The trace metadata value under `api` is `responses` or
   `chat_completions`, which are the values of the gateway setting.
2. **A kept turn is the whole turn.** With `preserve_reasoning`, `ChatSession`
   keeps every message of the turn, tool calls and tool results included.
   Reasoning is tied to everything before it, so the last message's items are of
   no use alone. Trimming never leaves a tool result without its call. Encrypted
   reasoning is not token-counted.
3. **Tool calls in a stream are available only at completion.**
   `response.output_item.done` counts as progress. The executable calls and the
   native items come from the terminal event. In the single-turn events API, a
   `function_call` in `response.output_item.done` is already an
   `unexpected_tool_calls` error.
4. **Legacy streams keep their tracing behaviour.** A port that does not trace
   them has no `api` value to record. A port that traces them records it.
5. **Safe provider codes do not change.** `invalid_encrypted_content` is not
   added to the allowlist, because its text also occurs in the request body. A
   caller sees HTTP 400, and reads the cause through explicit inspection.
6. **Finish reasons.** A refusal has priority over a function call. Return tool
   calls only with the finish reason `tool_calls`. Function-call arguments that
   are not a JSON object, an unknown status, and `incomplete` without a reason are
   invalid responses.
7. **Structured output** that was refused or cut off is an incomplete-completion
   error that carries the reason. It is not an invalid-JSON error.
8. **An unfinished Responses stream is an error in both streaming APIs.** The
   legacy stream yields the incomplete-completion error, with its evidence, after
   the content. A `data:` line that is not a JSON event, `[DONE]` included, is an
   invalid stream event. A line counts only when its line end arrives.
9. **Errors name one provider.** The `provider` in a typed error is OpenAI for the
   two APIs. Recovery capabilities have one entry for each API.
10. **What fails before dispatch on both APIs:** the effort Enabled, a reasoning
    profile, and messages that carry `reasoning_content`. Only Chat Completions
    rejects `preserve_reasoning`.
11. **Exact registry entries only.** Remove name patterns from the public API of
    the registry. On Chat Completions, an unregistered model gets `max_tokens`.
12. **Calls with no tool to run** are not kept in the session, because they have
    no results. Keep the text only.

## Clarifications from the other five ports, 2026-12-14

13. **A call that returns only text fails when the answer is unfinished.** On this
    API, such a broker or session call returns the incomplete-completion error for
    any final finish reason other than `stop`. Swift and
    Kotlin return the whole gateway response from their ordinary call, so they keep
    the 3.x rule: the caller reads the finish reason. Their streams and structured
    calls fail. Other gateways keep the 3.x rule of each port.
14. **The safe provider codes are the 3.x list in every port.** No Responses code is
    added, `validation_error` and `invalid_prompt` included.
15. **A reasoning profile fails before dispatch on Anthropic too,** with or without an
    effort, because Anthropic has no equivalent and the gateway never omits a control.
16. **A port that has other sampling controls sends them** (TypeScript has
    `frequency_penalty` and `presence_penalty`), and the provider rejects what it does
    not support.
17. **Stored conversations keep native items.** Explicit serialization includes them, so
    that a saved conversation stays usable. Default formatting, logs, traces and errors
    do not.
