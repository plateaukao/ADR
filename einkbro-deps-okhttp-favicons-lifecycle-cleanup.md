2026-12-19

# Trimming Dependencies, Consolidating OkHttp, Async Favicons, and Lifecycle Cleanup in EinkBro

A codebase-wide health audit of EinkBro turned up several accumulated build, runtime, and lifecycle costs that could be eliminated cleanly in one release-safe pass without growing the release APK.

## Dropping Heavy and Unmaintained Dependencies

Three dependencies were carrying disproportionate build or maintenance overhead for very small call surfaces:

- **`compose-material-icons-extended` (35.7 MB AAR)**: EinkBro used 87 icons beyond `material-icons-core` out of more than 15,000 generated classes in the extended artifact. Every debug build paid to compile and package that entire archive, and R8 had to scan it on release builds. We switched the Gradle dependency to `compose-material-icons-core` and extracted the 87 used `ImageVector` definitions into four local files under `view/compose/icons/` (verified by `ExtendedIconsTest`).
- **`accompanist-drawablepainter` (0.31.0-alpha)**: An unmaintained alpha library used at only five call sites across three dialogs. Replaced with a small local `rememberDrawablePainter` composable (`DrawablePainter.kt`) handling `BitmapDrawable`, `ColorDrawable`, and generic `Drawable` instances directly on the canvas.
- **`com.github.Edsuns:HttpRequest:0.2` (JitPack)**: Used in exactly one method (`FilterUpdater.fetch()` in `:ad-filter`), yet it was the sole reason `settings.gradle.kts` declared the JitPack repository. Rewriting `fetch()` on top of `HttpURLConnection` (with redirect limits, 10-second timeouts, charset conversion, and a 20 MB response cap) allowed removing JitPack completely.

Alongside those removals, `okhttp-sse` was aligned from `4.11.0` to `4.12.0` to match `okhttp`, `timber` was upgraded from `4.7.1` to `5.0.1` with R8 `-assumenosideeffects` rules stripping `Timber.v/d/i` in release builds, and two stray repository artifacts (an accidental `.claude/agent-memory` folder under `src/main/java` and an obsolete upstream `FAQs.md`) were removed.

The `arm64-v8a` debug APK shrank from 22.39 MB to 14.97 MB (a 7.08 MB / 33% reduction), while the R8-minified release APK stayed flat at 4,112,455 bytes versus 4,110,779 bytes before (a 1.6 KB delta).

## Sharing One `OkHttpClient` Pool

Fourteen call sites across repositories, bridges, and activities were constructing independent `OkHttpClient` instances, each spinning up its own `ConnectionPool`, `Dispatcher` thread pool, and TLS session cache. Worst among them, `UserScriptListActivity.fetchScript()` allocated a fresh `OkHttpClient()` on every fetch, and `UserScriptBridge`, `TranslateRepository`, and `OpenAiRepository` instantiated per-tab clients.

We introduced a process-wide `SharedHttpClient.default` singleton registered in Koin and updated all fourteen call sites to inject or derive from it via `.newBuilder()` whenever custom timeouts are needed (including raising `GoogleDriveRepository` read/write timeouts to 60 seconds for larger backups).

## Removing Main-Thread Jitter

Three main-thread bottlenecks were addressed:

1. **Async favicon lookups**: `BookmarkManager.findFaviconBitmapBy()` ran `runBlocking` against Room and decoded bitmaps synchronously, including inside Compose `remember` blocks in `BrowseHistoryList` and `BookmarksDialogFragment`, as well as tab previews in `TabManager` and `EBWebView`. Splitting out a pure in-memory `getCachedFaviconBitmapBy()` fast path plus `suspend fun findFaviconBitmapByAsync()` on `Dispatchers.IO` lets Compose UIs render cached icons on frame one via `produceState` and load uncached icons off the main thread without blocking.

```mermaid
flowchart TD
    A["UI or WebView requests favicon"] --> B{"In-memory LruCache hit?"}
    B -- "Yes" --> C["Return Bitmap immediately on UI thread"]
    B -- "No" --> D{"Host in faviconDomains set?"}
    D -- "No" --> E["Return null with zero I/O"]
    D -- "Yes" --> F["Launch findFaviconBitmapByAsync on Dispatchers.IO"]
    F --> G["Query Room and decode Bitmap off main thread"]
    G --> H["Cache in LruCache and update Compose state or album cover"]
```

2. **Pure Compose middle-ellipsis text**: `BrowseHistoryList` previously embedded two `AndroidView { TextView }` instances per scrolling row solely for `TextUtils.TruncateAt.MIDDLE`. A pure Compose `MiddleEllipsisText` composable using `rememberTextMeasurer()` with binary search (and UTF-16 surrogate-pair boundary protection, covered by `MiddleEllipsisTextTest`) removes per-row View interop overhead while respecting theme text colors.
3. **Zero steady-state overhead in `EinkBroApplication.getPackageName()`**: To spoof Chromium's `X-Requested-With` header, `getPackageName()` previously called `Looper.getMainLooper().thread.stackTrace` on every invocation—causing ART safepoint pauses across the app's entire lifetime and re-querying `PackageManager` on every match. Because Chromium's `BuildInfo`/`ApkInfo` reads `getPackageName()` only during initial WebView bootstrap (and `WebViewFeature.REQUESTED_WITH_HEADER_ALLOW_LIST` is `@RestrictTo(LIBRARY_GROUP)` in AndroidX WebKit 1.11.0), `WebViewConfigApplier` now calls `EinkBroApplication.markChromiumInitialized()` once the first WebView initializes. After that flag flips, `getPackageName()` is a single volatile boolean read; before bootstrap completes, it inspects only the calling thread via `Throwable().stackTrace` with zero per-frame allocations and caches `WebViewUtil.spoofedPackageName()`.

## Fixing Crash and Lifecycle Leaks

- **Notification crash on Android 13+**: `EinkBroApplication.notifyDownloading()` previously cast `(this@EinkBroApplication as BrowserActivity)` to request `POST_NOTIFICATIONS`, guaranteeing a `ClassCastException`, and skipped notifications on API 24 to 32 because the permission check lacked an API 33 guard. It now posts normally below API 33 and skips silently on API 33+ when permission is absent.
- **Activity and WebView leaks**: `BrowserActivity.onDestroy()` now calls `tabManager.destroyPreloadedWebView()`, removes pending `postDelayed` runnables, guards `unregisterReceiver` with a registration flag, and checks `keyHandlerLazy.isInitialized()` before calling `dispose()`. `WebViewReaderHelper.smartReaderScope` now uses `SupervisorJob()` and is cancelled from `EBWebView.destroy()`, which also removes registered JS interfaces and clears `webViewCallback`. `TouchAreaViewController` replaced its non-daemon `Timer` thread with a cancellable `binding.root.postDelayed` runnable cleared in `dispose()`, `EpubReaderView.applyTocChanges()` moved onto the managed `coroutineScope` with `applicationContext`, and `BackupUnit` stream operations were wrapped in `.use {}`.
- **Legacy migration check**: `BookmarkManager.init` replaced the broken lexicographical `BuildConfig.VERSION_NAME < "11.15.0"` check with a direct check on whether any legacy preference lists are non-empty.
