2026-12-19

# Immersive Translate: auto-detect Responses API and fix settings dialog input (v0.7.1)

## What was broken

Two usability problems surfaced immediately after shipping OpenAI Responses API support in `0.7.0`:

1. **Manual API-format guessing**: Exposing an `OpenAI API format` dropdown forced users to know whether a given model expects `/v1/chat/completions` or `/v1/responses` — an internal protocol detail the script itself can detect.
2. **Broken text input in the Settings dialog**: Typing into text fields inside the settings modal failed on sites with keyboard shortcut handlers (such as GitHub, YouTube, X, or Gmail) and with keyboard extensions like Vimium.

## Root causes

- **Closed Shadow DOM + unstopped event bubbling**: The UI host used `host.attachShadow({ mode: 'closed' })` and never stopped keyboard, IME, clipboard, pointer, or focus events from bubbling out of `.overlay`. When an event crossed the shadow boundary to `document` and `window`, `event.target` was retargeted to `<div class="imtx-root">`, and `mode: 'closed'` additionally hid the focused `<input>` from `event.composedPath()` and `document.activeElement.shadowRoot`. Host-page shortcut listeners and extensions saw a `DIV` instead of an `INPUT` and called `preventDefault()` on keystrokes. Even the userscript's own `installHotkey()` listener did not ignore open settings or inspect `composedPath()`.
- **No endpoint auto-routing**: Without model-version routing or runtime fallback, the user had to manually toggle between `/chat/completions` and `/responses`.

## How it was fixed

### Automatic `/v1/responses` routing and parameter fallback

The `OpenAI API format` dropdown was removed. `openaiRequest()` now picks the endpoint automatically and learns from server responses:

- **Direct `/v1/responses` routing**: Requests go straight to `/responses` (`store: false`) when the base URL ends with `/responses`, when `${normalizedBase}|${model}` is already in the persisted `responsesApiModels` list, or when calling `api.openai.com` with a post-GPT-5 (`gpt-5.1+`, `gpt-6*`), Codex (`*-codex`, `codex-*`), or `*-pro` / `*-deep-research` model. Self-hosted servers stay on `/chat/completions` unless explicitly configured or learned.
- **Runtime fallback + persistent cache**: If `/chat/completions` fails with a 400/404/405/422 error pointing to `/responses` (or a 404 endpoint/not-a-chat-model error), the request retries on `/responses` and, on success, persists `${normalizedBase}|${model}` in `responsesApiModels` so subsequent requests skip the failed probe. Conversely, a 404 from a heuristic `/responses` attempt falls back to `/chat/completions`.
- **Reasoning effort & temperature auto-retry**: `reasoningEffort` works across both endpoints (`reasoning: { effort }` on `/responses`, `reasoning_effort` on `/chat/completions`). If any model rejects `temperature` or `reasoning` with HTTP 400, the parameter is cached as unsupported for that model for the session and the request retries once without it.

```mermaid
flowchart TD
    A["openaiRequest(messages)"] --> B{"URL ends in /responses, or in responsesApiModels, or OpenAI post-GPT-5/codex/pro?"}
    B -->|yes| C["POST /responses"]
    B -->|no| D["POST /chat/completions"]
    D -->|200 OK| E["Return choices[0].message.content"]
    D -->|400/404 points to /responses| F["Retry on /responses"]
    F --> C
    C -->|200 OK| G["Extract output_text; save to responsesApiModels if learned"]
    C -->|404 on heuristic| H["Fallback to /chat/completions"]
    C -->|400 unsupported temp or reasoning| I["Cache param exclusion and retry once"]
    D -->|400 unsupported temp or reasoning| I
    I --> A
```

### Settings dialog input isolation

- Switched the UI shadow root from `mode: 'closed'` to `mode: 'open'`, keeping full CSS encapsulation while exposing the focused `<input>` via `shadowRoot.activeElement` and `event.composedPath()` to browsers, password managers, and keyboard extensions.
- Added bubble-phase `stopPropagation()` on `.overlay` for keyboard, IME composition, clipboard, pointer, and focus events (with `Escape` closing the dialog), and tracked `mousedown` on the backdrop so drag-selecting text out of a field no longer closes settings.
- Updated `installHotkey()` to return early while settings is open and to inspect `composedPath()[0]`, and explicitly set `user-select: text` on form inputs.

The mock server (`test/mock-server.mjs`), Playwright smoke tests (`test/smoke.py`), and minified build (`immersive-translate-openai.min.user.js`, roughly 35.5 KB) were updated and verified across both readable and minified builds.
