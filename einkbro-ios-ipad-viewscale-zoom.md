2026-12-13

# Using WebKit `viewScale` for Safari-Style Page Zoom on iPad

Changing font size on iPad in EinkBro iOS either had no visible effect or broke page layout. Previously, iOS relied on injecting `-webkit-text-size-adjust` in CSS, which WebKit ignores on iPad because iPad `WKWebView` defaults to desktop content mode. Switching iPad font scaling to `WKWebView.pageZoom` did not fix the experience either: on responsive article pages with max-width containers and media queries, `pageZoom` inflated the scrollable page width past the screen edge while shrinking `window.innerWidth` enough to trigger smaller mobile breakpoints, leaving text looking barely larger while breaking horizontal fit.

## Root Cause: `WKWebView.pageZoom` vs. MobileSafari's `viewScale`

Inspecting `MobileSafariUI` (`TabDocument.setPageZoomFactor:`) and `WebKit.framework` revealed that Safari on iOS and iPadOS does not use `WKWebView.pageZoom` (`WebPageProxy::setPageZoomFactor`) for its `aA` zoom control. Instead, Safari uses WebKit's `viewScale` (`-[WKWebView _setViewScale:]` -> `WebPageProxy::setViewportConfigurationViewLayoutSize`).

The two APIs behave very differently inside WebKit on iPadOS:

- **`WKWebView.pageZoom`** applies CSS-style root zoom without updating the iOS `ViewportConfiguration` layout size or `scrollView.zoomScale`. On a 744pt iPad mini at 150%, `scrollView.zoomScale` stayed `1.0` while `scrollView.contentSize.width` ballooned to `1116pt` (744 times 1.5), overflowing horizontally past the screen bounds even with `overflow-x: clip`.
- **`viewScale`** updates `ViewportConfiguration` so that `scrollView.zoomScale` and `scrollView.minimumZoomScale` both become `1.5`, `innerWidth` and `scrollWidth` both reflow to `496` CSS px, and `scrollView.contentSize.width` remains locked at `744pt` (exact screen width). Both text (including elements with `-webkit-text-size-adjust: none`) and page elements scale proportionally and wrap cleanly inside the viewport with zero horizontal overflow.

```mermaid
flowchart TD
    A["Font Size Change on iPad"] --> B{"Zoom Mechanism"}
    B -->|"CSS -webkit-text-size-adjust"| C["Ignored in iPad desktop content mode"]
    B -->|"WKWebView.pageZoom"| D["WebPageProxy setPageZoomFactor"]
    D --> E["contentSize.width expands to bounds * zoom"]
    E --> F["Horizontal overflow and broken reflow"]
    B -->|"KVC viewScale (Safari)"| G["WebPageProxy setViewportConfigurationViewLayoutSize"]
    G --> H["scrollView.zoomScale and minimumZoomScale = zoom"]
    H --> I["contentSize.width stays bounds.width, text and layout reflow cleanly"]
```

Probing `viewScale` across edge cases confirmed that it survives subsequent navigations, cooperates with `force_zoom.js` (including zoom-out levels such as 75% below `minimum-scale=1.0`), and preserves its scale even when applied while the `WKWebView` is still at `CGRectZero` before `UIKitView` attaches and sizes it.

## How It Was Fixed

In `WKWebViewEngine.applyPageZoomForFontSize`, iPad now reads and sets `"viewScale"` via KVC (guarded by `respondsToSelector(NSSelectorFromString("_setViewScale:"))` with a fallback to `webView.pageZoom`), while iPhone continues using CSS `-webkit-text-size-adjust` across `html, body, body *` so descendant overrides still scale.

To keep zoom and font preferences consistent across all entry points:

- `DomainConfigManager.setFontSize` updates the matching per-site rule when one defines `fontSize`, or falls back to the global `display.fontSize`; `FontDialogContent` and toolbar `IncreaseFontSize` / `DecreaseFontSize` now route through it.
- `BrowserViewModel.switchTab` re-syncs `updateCssStyle()` on already-loaded non-AI tabs when activating them so zoom changes made in another tab apply immediately.
- `BrowserViewModel.adjustSplitFont` routes split-pane `A-` / `A+` through `applyPageZoomForFontSize` on iPad (falling back to `webkitTextSizeAdjust` on iPhone) and resets `splitFontSize` when opening or closing split screen.
