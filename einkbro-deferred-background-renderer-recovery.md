2026-12-11

# Deferring WebView Renderer Crash Recovery While Backgrounded in EinkBro

## What Went Wrong

When Android reclaimed EinkBro's WebView renderer process while the user was in another app (for example, a memory-heavy game or a system file picker), EinkBro's `"Page crashed. Reloading..."` toast popped up right on top of the foreground app. Behind the scenes, EinkBro was also immediately spawning a fresh `EBWebView`, reloading the active tab's URL in the background, and scheduling a new `preloadedWebView` 500 ms later—competing for RAM with the foreground app and risking another OOM kill.

## Root Cause

EinkBro overrides `EBWebViewClient.onRenderProcessGone()` so Chromium does not terminate the whole app process when a renderer dies. Every affected tab forwarded into `TabManager.recoverCrashedTab()`, which had three problems:

1. **No foreground check**: `recoverCrashedTab()` ran the same eager rebuild whether `BrowserActivity` was visible or backgrounded, and called `EBToast.show(activity, R.string.page_crashed_reloading)` unconditionally.
2. **Eager WebView creation for background tabs**: Because Android WebView shares a single renderer process across tabs, one OOM kill fires `onRenderProcessGone()` for every live tab. Even inactive background tabs were immediately constructing replacement `EBWebView` instances and queueing duplicate toasts.
3. **Toast on suppressed reloads**: When the 10-second crash-loop guard blanked out `reloadUrl`, the toast still announced that the page was reloading.

Simply returning `false` from `onRenderProcessGone()` when backgrounded is not ideal either—Chromium immediately kills the app process, forcing a full cold start and losing non-persisted state such as incognito tabs or AI chat sessions. Returning `true` without destroying the dead `EBWebView` is also invalid under Android's WebView contract, leaving a permanently blank, unrecoverable view when the user switches back.

## Deferred Recovery via `LazyAlbumController`

`LazyAlbumController` already represents session-restored tabs that hold a title and URL in the tab list without owning a Chromium WebView until activated. We extended it to accept an `existingAlbum` and an `incognito` flag so a crashed tab can be parked in place while preserving its `Album` identity, tab slot, title, favicon, and incognito mode.

```mermaid
flowchart TD
    A["WebView onRenderProcessGone"] --> B["TabManager.recoverCrashedTab"]
    B --> C{"Active tab and Activity RESUMED?"}
    C -- "No (backgrounded or background tab)" --> D["Destroy dead EBWebView"]
    D --> E["Park tab in LazyAlbumController keeping Album and incognito"]
    E --> F["No new WebView, no preload, no toast"]
    F --> G["User returns: onResume or same-tab intent"]
    G --> H["recoverDeferredCurrentTab"]
    H --> I["Materialize EBWebView, resumeTimers, load saved URL silently"]
    C -- "Yes (foreground active tab)" --> J["Destroy dead EBWebView and build replacement"]
    J --> K{"Second crash within 10s?"}
    K -- "No" --> L["Reload URL and show Page crashed toast"]
    K -- "Yes" --> M["Leave tab blank and suppress toast"]
```

When `recoverCrashedTab()` runs for either a background tab (`!wasCurrent`) or any tab while `activity.lifecycle.currentState` is below `Lifecycle.State.RESUMED`, it detaches and destroys the dead `EBWebView`, replaces it in `browserContainer` with a `LazyAlbumController`, updates `state.currentAlbumController` if it was the active tab, and returns without creating any new WebView or showing a toast.

## Returning to the Foreground Safely

Parking the active tab while `BrowserActivity` is stopped introduces a window where `state.ebWebView` still references the destroyed instance while `state.currentAlbumController` is a `LazyAlbumController`. Several lifecycle edges had to be handled to keep that window safe:

- **Resuming cleanly (`onResume`)**: `BrowserActivity.onResume()` calls `tabManager.recoverDeferredCurrentTab()` before other resume work. It materializes the `LazyAlbumController`, calls `replacement.resumeTimers()` before `showAlbum()` so the process-global `pauseTimers()` from `onPause()` never stalls the reload, and silently loads the saved URL. If `pendingSiteSettingsReload` was also queued (for example, the renderer died while the user was in `SiteSettingsActivity`), the redundant reload is skipped because the fresh WebView already picks up the updated preferences.
- **Incoming intents (`onNewIntent`)**: Same-tab external search and share intents in `IntentDispatchDelegate` now route through `TabManager.updateAlbum()`, which calls `recoverDeferredCurrentTab(loadUrl = false)` to materialize a live WebView without needlessly reloading the old URL first. `ACTION_READ_ALOUD` materializes the deferred tab before dispatching, while new-tab `ACTION_VIEW` intents leave the parked tab lazy until the user switches back to it.
- **Destroyed WebView guards**: `BrowserState.isWebViewInitialized` now checks `!ebWebView.isWebViewDestroyed`, and `BrowserActivity.preferenceChangeListener` wraps `ebWebView` mutations in `withLiveWebView`. Preference edits made while `BrowserActivity` sits behind `SettingActivity` never touch a destroyed WebView and take effect automatically when the tab materializes on return.

Unit tests in `TabManagerCrashRecoveryTest` verify background deferral and toast suppression, silent materialization with `resumeTimers()`, foreground reload with toast, 10-second crash-loop suppression, background tab lazy parking, and `updateAlbum()` on a deferred tab.
