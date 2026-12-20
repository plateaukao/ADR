2026-12-19

# Hardening EinkBro's JS Bridges, Chat UI, Archive Paths, and Userscript Engine

A security review of EinkBro's WebView bridges, local asset pages, archive extractors, and userscript runtime turned up four classes of exploitable gaps that could be closed cleanly without disrupting any existing feature—including AI chat with Mermaid diagrams, `blob:` downloads, Web Speech API read-aloud, and complex userscripts.

```mermaid
flowchart TD
    A["Untrusted web page JS"] --> B{"Which bridge?"}
    B -- "AndroidInterface" --> C["Removed on navigation + URL must be chat.html"]
    B -- "androidApp.beginBlobDownload" --> D["Requires per-page token + fresh foreground touch + non-executable file"]
    B -- "androidApp.ttsSpeak" --> E["Requires foreground + page user interaction + 1500ms OpenAI cooldown"]
    B -- "einkbroGM.gmXhr" --> F["Per-hop redirect @connect check + cross-origin auth strip + 20MB cap"]
```

## 1. Scoping `AndroidInterface` and Eliminating XSS in `chat.html`

Once a tab—or the shared second-pane WebView in `TwoPaneController`—opened AI Chat or Agent Mode, `EBWebView.setupAiPage()` attached `ChatWebInterface` as `AndroidInterface` and never removed it. Navigating that WebView to an external site left `AndroidInterface` exposed to untrusted JavaScript, allowing remote pages to spend LLM quota, invoke Agent Mode tools, or read and wipe persisted chat sessions. Inside `chat.html` itself, raw `marked.parse()` output was written directly into `innerHTML`, and `updateSessionPanel()` interpolated unescaped `session.title`, `session.webTitle`, `preview`, and `session.webUrl` into HTML and inline `onclick` attributes.

We closed both halves:

- **Lifecycle and URL gating**: `EBWebView.detachAiPage()` marks the interface inactive, disposes any agent state, and calls `removeJavascriptInterface("AndroidInterface")`. It runs on every `loadUrl` and `NinjaWebViewClient.onPageStarted` to any URL other than `file:///android_asset/chat.html`, as well as in `TwoPaneController.hideSecondPane()`, `showSecondPaneWithData()`, and `showSecondPaneWithUrl()`. Every `@JavascriptInterface` method on `ChatWebInterface` checks `activeOnChatPage` (with a main-thread `webView.url == CHAT_PAGE_URL` check for UI-thread actions), and `openUrlInNewTab()` restricts targets to `http://` and `https://`.
- **DOM sanitization in `chat.html`**: Added `sanitizeMarkdownHtml()` backed by `DOMParser`, stripping dangerous elements (`script`, `iframe`, `svg`, `object`, `embed`, `form`, `style`, etc.), all `on*` event attributes, and non-allowlisted URLs while keeping standard Markdown, `data:image/(png|jpeg|jpg|gif|webp);base64` images, and `<code class="language-mermaid">` blocks rendered afterward by `EinkbroMermaid.renderBlocks()`. `updateSessionPanel()` now builds nodes with `textContent` and `addEventListener` instead of `innerHTML` string interpolation.

## 2. Closing Three Zip Slip and Path Traversal Paths

Three file-extraction helpers constructed destination paths directly from untrusted archive or provider names:

- **`EpubParser`**: Checked each extracted entry's `canonicalFile` against the canonical `epubTempExtractionLocation` prefix before creating directories or writing bytes.
- **`BackupUnit`**: Added `BackupUnit.resolveSafeChild(baseDir, relativeName)` and applied it to both modern `shared_prefs/*` restores and `restoreLegacyBackupData()`, while also wrapping legacy streams in `.use {}`.
- **`HelperUnit.reExposeWithFilename()`**: Normalized `OpenableColumns.DISPLAY_NAME` to its bare filename (stripping `/` and `\` prefixes and rejecting `.` / `..`) and verified that the target `canonicalFile` remains inside `cacheDir/shared`.

## 3. Gating `JsWebInterface` Blob Downloads and TTS

Because `androidApp` is attached to every tab, two unauthenticated methods were directly reachable by arbitrary web pages:

- **`beginBlobDownload()`**: Previously let any page drop arbitrary files into `Downloads/` with zero user interaction. `WebContentPostProcessor` now mints a per-document `BLOB_TOKEN` substituted into `blob_download_hook.js` (cleared on navigation). `JsWebInterface.beginBlobDownload()` requires a matching token, consumes a fresh foreground user touch on `EBWebView` (within 5 seconds, so one tap authorizes at most one blob download), and rejects executable extensions (`.apk`, `.xapk`, `.apks`, `.dex`, `.sh`) and APK MIME types. Normal user clicks on `blob:` download links continue to work seamlessly without extra confirmation prompts.
- **`ttsSpeak()`**: Previously let any background or freshly loaded page invoke `WebSpeechHandler.speak()`, which calls the paid OpenAI TTS API when `useOpenAiTts` is enabled. `ttsSpeak()` now requires `webView.isForeground` and `webView.hasUserInteractionOnCurrentPage` (reset on navigation, matching Chromium's Web Speech activation model), and `WebSpeechHandler` enforces a foreground re-check plus a 1500 ms minimum spacing between paid OpenAI TTS calls.

## 4. Hardening the Userscript Engine

- **Per-hop `@connect` validation and abort support**: `UserScriptBridge`'s OkHttp client now disables automatic redirects (`followRedirects(false)`, `followSslRedirects(false)`). `executeWithValidatedRedirects()` follows 301/302/303/307/308 redirects manually (up to 10 hops), re-checking `isWebUrl()` and `isConnectAllowed()` on every hop so a same-origin 302 cannot pivot to loopback or unlisted hosts, stripping `Authorization` and `Cookie` headers across origins, and capping response bodies at 20 MB. Active OkHttp `Call`s are tracked so `gmAbortXhr()` and `clearTokens()` cancel in-flight requests cleanly.
- **Menu ID validation and private callback registries**: `gmRegisterMenuCommand()` validates `fnId` against `^[A-Za-z0-9_:.-]{1,128}$` and `EBWebView.invokeUserScriptMenuCommand()` quotes it via `JSONObject.quote()`. In `gm_shim.js`, `xhrCallbacks` and `menuCallbacks` moved into private closure scope behind a frozen `window.__einkbroGM` facade so page scripts cannot inspect or overwrite callbacks.
- **CSP nonce and thread safety**: `NinjaWebViewClient` copies an existing page `script[nonce]` attribute onto injected userscript `<script>` elements for better strict-CSP compatibility, and `UrlMatcher` and `UserScriptManager` replaced unsynchronized `HashMap` caches with `ConcurrentHashMap`.

## Verification

Added `SecurityHardeningTest` covering Zip Slip rejection, blocked executable blob types, `fnId` injection, and `MockWebServer` tests for allowed redirects, blocked `@connect` redirects, cross-origin header stripping, and the response size cap. Extended `gm_shim_test.js` to assert callback-map privacy. Both JVM unit tests (`testDebugUnitTest`), `lintDebug`, and Node JS tests passed with zero errors and no new lint warnings.
