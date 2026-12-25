2026-12-25

# Allow `blob:`, `data:`, and `about:` URLs in EinkBro's `shouldOverrideUrlLoading`

Interactive web apps that render sandboxed spaces or generated HTML artifacts inside nested `blob:` iframes were failing to load in EinkBro. The host page fetched its HTML bundle and completed its outer bootstrap iframe handshake, then stalled for 10 seconds before showing a generic load-failed error.

## Root Cause

In Android WebView, `WebViewClient.shouldOverrideUrlLoading(WebView, WebResourceRequest)` fires for subframe navigations as well as top-level loads, including when a page assigns a `blob:` URL to an `<iframe>`.

When a sandboxed bootstrap iframe created an inner frame via `URL.createObjectURL(new Blob([html], { type: "text/html" }))` and assigned `iframe.src = blobUrl`, WebView called `EBWebViewClient.shouldOverrideUrlLoading` with `blob:https://...` and `isForMainFrame = false`. In `NinjaWebViewClient.kt`, `handleUri` only returned `false` (allowing WebView to proceed) when `url.startsWith("http")`. Every other scheme fell through to the external-app fallback, attempted `startActivity(Intent(ACTION_VIEW, uri))`, caught and ignored the exception, and returned `true`. Returning `true` told Chromium to abort the subframe load immediately with `net::ERR_ABORTED`, so the inner frame never executed or completed its `postMessage` handshake with the parent.

The same `handleUri` path also ran userscript install detection and per-site desktop-mode reloads without checking `request.isForMainFrame`, meaning an HTTP subframe could trigger main-frame navigation overrides.

## Fix

`EBWebViewClient` now passes `request.isForMainFrame` into `handleUri` and checks `isWebViewInternalUrl(url)` before the HTTP and external-intent branches:

```mermaid
flowchart TD
    A["WebView triggers shouldOverrideUrlLoading"] --> B["EBWebViewClient.handleUri(view, uri, isForMainFrame)"]
    B --> C{"einkbro:// or Drive OAuth?"}
    C -- Yes --> D["Handle in app and return true"]
    C -- No --> E{"Internal scheme: blob, data, or about?"}
    E -- Yes --> F["Return false so WebView loads natively"]
    E -- No --> G{"Starts with http?"}
    G -- Yes --> H["Main-frame only: userscript or desktop-mode check"]
    H --> I["Return false for normal navigation"]
    G -- No --> J["Try ACTION_VIEW or intent:// and return true"]
```

- `isWebViewInternalUrl` matches `blob`, `data`, and `about` schemes case-insensitively and returns `false` from `handleUri` so Chromium handles them natively (while still enforcing its own standard security policies, such as blocking web-initiated top-frame `data:` navigations).
- External schemes (`intent:`, `mailto:`, `tel:`, custom app schemes) and `file:` URLs are unaffected and keep their existing handling.
- Within the `http` branch, `isUserScriptUrl` and `ebWebView.desktopModeChanged` are now guarded by `isForMainFrame` so subframes cannot hijack the top-level WebView.

Unit tests in `EBWebViewClientUrlHandlingTest` cover the scheme classification, and installing the updated release build onto a physical e-ink device confirmed that nested `blob:` space iframes now complete their handshake and render normally.
