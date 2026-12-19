2026-12-19

# Immersive Translate: OpenAI Responses API support for newer models (v0.7.0)

## What changed and why

Newer OpenAI models and compatible gateways increasingly target the **Responses API** (`/v1/responses`) rather than the older Chat Completions endpoint (`/v1/chat/completions`), and reasoning-capable models (such as the GPT-5 and o-series families) also introduce two practical friction points for translation: they accept a `reasoning.effort` control to keep latency down, and they reject `temperature` with HTTP 400 whenever reasoning is active.

Version `0.7.0` adds first-class Responses API support under the existing `OpenAI / compatible` engine while keeping Chat Completions as the default so existing installs keep working unchanged.

- **OpenAI API format** (`openaiApi`) — new dropdown in Settings under OpenAI: `Chat Completions (/chat/completions)` or `Responses API (/responses)`.
- **Reasoning effort** (`reasoningEffort`) — optional selector shown only when Responses API is selected (`Model default (omit)`, `none`, `minimal`, `low`, `medium`, `high`). Leaving it on `Model default` omits the `reasoning` field so non-reasoning models are never sent an unsupported parameter.
- **Optional temperature + 400 auto-fallback** — clearing the Temperature field omits `temperature` completely; when a non-`none` reasoning effort is selected, `temperature` is omitted upfront; and if any model still responds with HTTP 400 rejecting `temperature`, the script remembers that `(baseUrl, apiFormat, model)` tuple for the session and retries once without `temperature`.

## How it was built

All OpenAI HTTP handling was consolidated from `chat()` into a shared `openaiRequest(messages, omitTemp)` helper while leaving the marker-batching (`%%N%%`), per-paragraph fallback, scheduler, and rate limiter untouched.

```mermaid
flowchart TD
    A["Engines.openai.translate(texts)"] --> B["openaiRequest(messages)"]
    B --> C{"openaiApi setting"}
    C -->|chat| D["POST /chat/completions"]
    C -->|responses| E["POST /responses with instructions, input, store=false"]
    E --> F{"reasoningEffort set?"}
    F -->|yes| G["Add reasoning effort; omit temperature unless none"]
    F -->|no| H["Include temperature if configured and allowed"]
    D --> I["Send HTTP request"]
    G --> I
    H --> I
    I --> J{"HTTP status"}
    J -->|200 chat| K["Read choices[0].message.content"]
    J -->|200 responses| L["Scan output[] message output_text parts or output_text"]
    J -->|400 unsupported temperature| M["Cache model in noTempModels and retry once without temperature"]
    M --> B
    J -->|other error| N["Throw ApiError for Scheduler retry or auth pause"]
```

A few details worth noting:

- **Stateless requests (`store: false`)**: Responses API requests send `instructions` (from the system prompt), `input` (the single or batched user prompt), `stream: false`, and `store: false` so translated page text is not retained server-side and stateless gateways (such as OpenRouter) work cleanly.
- **Canonical response extraction**: Raw HTTP responses from reasoning models typically put a `{ type: "reasoning" }` item before the `{ type: "message" }` item in `output[]`, and do not guarantee a top-level `output_text` string. `extractResponsesText()` walks every `message` item and concatenates all `output_text` content parts, falling back to top-level `output_text` when present. Refusal parts and `incomplete_details.reason` are surfaced as readable `ApiError` messages instead of raw JSON dumps.
- **URL suffix normalization**: `openaiUrl(path)` strips any trailing `/chat/completions` or `/responses` from `apiBaseUrl` before appending the active endpoint path, preventing accidental `/v1/responses/responses` URLs if a user pastes a full endpoint URL.
- **Cache key and numeric form parsing**: `Cache.key()` now incorporates `openaiApi` and `reasoningEffort` for OpenAI requests so switching formats never serves a cached result from the previous endpoint. `readForm()` was also tightened to check `Number.isFinite()` instead of `parseFloat(...) || default`, which properly preserves `0` (such as `idleDimSeconds = 0`) and supports blank optional numeric fields (`temperature = ""`).

The local mock server (`test/mock-server.mjs`) now serves both `/v1/chat/completions` and `/v1/responses` (returning a leading `reasoning` item plus an `output_text` message item) and supports `MODE=notemp` / `model="mock-no-temp"` to exercise the 400 temperature retry path. The minified userscript (`immersive-translate-openai.min.user.js`) was rebuilt at roughly 33.8 KB (about 50% smaller body than the readable source), and both builds passed automated verification.
