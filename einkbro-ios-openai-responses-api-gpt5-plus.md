2026-12-13

# Supporting OpenAI `/v1/responses` API and Auto-Routing Post-GPT-5 Models on iOS

Agent chat ("Chat with HTML") failed immediately on step 1 with `error: LLM call failed on step 1` on both iPad mini and iPhone whenever a newer OpenAI model (such as `gpt-6.2-sol`) was configured.

## Root Cause

Two gaps combined to break the agent loop and hide the reason:

1. **No `/v1/responses` implementation in `einkbro-ios`**: Both `ToolCalling.kt` (`chatWithTools`) and `OpenAiRepository.kt` (`chatStream`, `chatCompletion`, `testConnection`) sent every OpenAI request exclusively to `/v1/chat/completions`. Newer OpenAI reasoning-first and post-`gpt-5` models reject function tools or chat requests on `/v1/chat/completions` and require `/v1/responses`. Even though the user's preferences synced `sp_responses_api_models` from Android EinkBro, iOS had no property reading it and no `/v1/responses` wire path.
2. **Swallowed HTTP errors**: `chatWithTools` returned `null` on any non-200 response or exception, discarding the HTTP status code and OpenAI error message. `AgentSession` could only emit a generic `LLM call failed on step 1`.

## How It Was Fixed

We ported OpenAI's `/v1/responses` API support across all OpenAI paths in `einkbro-ios` and enhanced model routing so any OpenAI model strictly newer than `gpt-5` uses `/v1/responses` directly on the first call without waiting for a failed `/v1/chat/completions` round trip:

- **Version-based routing + learned cache**: `OpenAiRepository.isModelAfterGpt5` parses `^gpt-(\d+)(?:\.(\d+))?(?:$|[^0-9])` (case-insensitive) and returns `true` for any model where `major > 5` or `major == 5 && minor > 0` (covering `gpt-5.1+`, `gpt-5.6-luna`, `gpt-6*`, `gpt-6.2-sol`, etc.). `modelNeedsResponsesApi` checks `isModelAfterGpt5(model) || config.ai.responsesApiModels.contains(model)`, where `AiConfig.responsesApiModels` reads and persists the Android-compatible `sp_responses_api_models` string set. Gemini and self-hosted OpenAI-compatible servers stay on their existing endpoints.
- **Full `/v1/responses` wire support**:
  - `ToolCalling.kt` adds `ToolChatOutcome` (`Success` / `Failure`), `responsesWithTools`, `buildResponsesInput`, and `parseResponsesOutput`, folding `/v1/responses` output items (`function_call` and `message`/`output_text`) back into `ToolChatCompletion` while preserving `rawItems` on `ToolChatMessage` so subsequent turns replay item IDs and reasoning items verbatim. Tool-calling requests also use a 180-second request timeout for reasoning models and automatically retry once without `reasoning_effort` if a legacy OpenAI model rejects that parameter with HTTP 400.
  - `OpenAiRepository.kt` adds `/v1/responses` support to `chatStream` (parsing `response.output_text.delta`, `response.completed`, and `response.failed`/`error` SSE events), `chatCompletion`, and `testConnection`, with runtime fallback + caching if `/v1/chat/completions` ever responds with an error pointing to `/v1/responses`.
- **Actionable error reporting**: `OpenAiRepository.extractApiError` pulls `error.message` from OpenAI JSON error payloads, and `AgentSession` surfaces `LLM call failed on step N: <reason>` instead of hiding the cause.

```mermaid
flowchart TD
    A["OpenAI Request (chat, stream, tools, test)"] --> B{"Provider is OpenAI?"}
    B -->|"No (Gemini or Self-Hosted)"| C["POST /v1/chat/completions or Gemini"]
    B -->|"Yes"| D{"Model after gpt-5 OR in sp_responses_api_models?"}
    D -->|"Yes"| E["POST /v1/responses"]
    D -->|"No"| F["POST /v1/chat/completions"]
    F -->|"200 OK"| G["Return completion"]
    F -->|"Error mentions /v1/responses"| H["Cache model in sp_responses_api_models"]
    H --> E
    F -->|"400 reasoning_effort"| I["Retry without reasoning_effort"]
    E -->|"200 OK"| J["Parse output_text and function_call items, keep rawItems"]
    E -->|"Non-200"| K["Surface extracted API error message"]
```
