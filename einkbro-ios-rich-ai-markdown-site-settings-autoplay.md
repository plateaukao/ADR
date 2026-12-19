2026-12-19

# Rich AI Markdown Rendering, Per-Site Page Offset, Gemini Transcription Model, and Live Autoplay Toggle

Several Android-parity gaps and iOS-specific edge cases remained across AI responses, per-site configuration, YouTube caption fallback, and media autoplay blocking in `einkbro-ios`. This update addresses five related areas together.

## Rich Markdown and Mermaid Rendering in AI Responses

Previously, AI chat (`chat.html`) rendered Markdown through `marked.min.js` without diagram support, and `TranslateDialog` always rendered AI results as a plain Compose `AnnotatedString`—leaving Markdown images and `mermaid` code fences as raw text.

- **Lazy Mermaid rendering (`mermaid_render.js`)**: Bundling Mermaid would add 3.4 MB (about 1 MB compressed) to the app for a feature only a subset of answers need. Instead, `mermaid_render.js` is bundled alongside `chat.html` and `marked.min.js`, and lazily loads `mermaid@11` from jsDelivr on first encounter of a `language-mermaid` block using the grayscale `neutral` theme and `securityLevel: 'strict'`. If network loading or diagram parsing fails, the original fenced code block remains readable.
- **Selective `WKWebView` rendering in `TranslateDialog`**: `TranslationViewModel` now exposes raw `responseMarkdown` alongside the parsed `AnnotatedString`. When `hasRichMarkdown` detects an HTTP/HTTPS Markdown image or a `mermaid` fence, `TranslateDialog` switches to an `expect`/`actual` `RichMarkdownResponse` composable backed by `WKWebView` on iOS (`RichMarkdownResponse.ios.kt`). Updates are debounced by 250 ms during streaming so WebKit is not reloaded per token, and parsed HTML is sanitized by stripping active elements (`script`, `style`, `iframe`, `object`, `embed`, `form`), inline `on*` event attributes, and `javascript:` URLs before calling `EinkbroMermaid.renderBlocks`. Plain text and standard Markdown responses continue rendering natively in Compose.

```mermaid
flowchart TD
    A["AI Response Markdown"] --> B{"Surface"}
    B -->|"AI Chat (chat.html)"| C["marked.parse into message div"]
    C --> D["EinkbroMermaid.renderBlocks"]
    D --> E{"Contains mermaid code block?"}
    E -->|"No"| F["Keep rendered HTML"]
    E -->|"Yes"| G["Lazy-load mermaid 11 from jsDelivr"]
    G -->|"Success"| H["Replace pre block with neutral-theme SVG"]
    G -->|"Load or parse error"| I["Keep readable code block"]
    B -->|"TranslateDialog"| J{"Image URL or mermaid fence?"}
    J -->|"No"| K["Render native Compose AnnotatedString"]
    J -->|"Yes"| L["RichMarkdownResponse WKWebView (250 ms debounce)"]
    L --> M["marked.parse + strip scripts and unsafe attrs"]
    M --> D
```

## Per-Site Page Reserved Offset and Site Settings Completions

Page-turn overlap (`pageReservedOffset`) was previously global-only, and Site Settings had a placeholder toast for text fields while saved CSS/JS rules did not take effect live:

- **Per-site `pageReservedOffset`**: Added `pageReservedOffset` to `DomainConfigurationData`, `DomainConfigManager` (with pixel and 0–99% validation), `ConfigManager.getPageReservedOffset`, `SiteRuleListScreen`, and `SiteSettingsDialog` (via a new `NullableTextRow` composable). Both `WebContentHelper.reservedOffset()` and `BrowserScreen.computePageInfo` now resolve the active URL's rule chain before falling back to the global touch preference.
- **Working text editor, post-load JS, and live CSS reapplication**: Replaced the placeholder toast in `SiteSettingsDialog` with `DialogManager.getTextInputWithTitle`, executed per-site `postLoadJavascript` in `BrowserViewModel.onPageFinished`, and added `BrowserViewModel.reapplySiteSettings()` so dismissing Site Settings or the Site Rules list immediately reapplies CSS across loaded non-AI tabs.

## Dedicated Gemini Video Transcription Model

YouTube fallback transcription previously reused the general Gemini chat model (`config.ai.geminiModel`) with a fixed `thinkingBudget = 0` and 300-second timeout. Video URL ingestion requires a multimodal model independent of the user's chat model, and newer Gemini families use `thinkingLevel` rather than `thinkingBudget`.

- Added `AiConfig.geminiTranscribeModel` (`sp_gemini_transcribe_model`, default `gemini-3.5-flash`), exposed it in Gemini settings (`ChatGptSettings.kt`), and included it in `BackupManager.GPT_PREF_KEYS`.
- Updated `YouTubeCaptionFetcher` to choose `thinkingBudget = 0` for `gemini-2*` models and `thinkingLevel = "low"` for newer models, retry once without `thinkingConfig` if the API returns HTTP 400, and extend the request timeout to 600 seconds for longer videos.

## Live Video Autoplay Blocker Toggle on iOS

`disable_video_autoplay.js` was previously installed once during `BrowserViewModel` tab creation, so toggling video autoplay in Settings had no effect on already-open tabs.

- Moved autoplay-blocker installation into `WKWebViewEngine.refreshDocumentStartScripts(url)` (injecting across all frames when `!album.isAIPage && !browserConfig.enableVideoAutoplay`), tracking `autoplayBlockInstalled` alongside `documentStartCss`.
- Changing `K_ENABLE_VIDEO_AUTOPLAY` in Settings now reloads the active non-AI tab and split tab immediately, while background tabs reload on `resume()` if their installed state differs from the current preference.

## Retiring the Naver Translate Provider

Removed the unused `TRANSLATE_API.NAVER` enum entry, `NaverButton`, `WebResultView`, and `isWebViewStyle()` from `TranslateDialog` and `TranslationViewModel`. Because `AiConfig.externalSearchMethod` persists provider IDs as integers, it now maps IDs explicitly (`0` = Google, `2` = LLM, `3` = OpenAI, `4` = Gemini, with retired IDs falling back to Google) so existing saved preferences remain stable across enum changes.
