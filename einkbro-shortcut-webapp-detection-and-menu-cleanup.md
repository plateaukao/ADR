2026-12-20

# Distinguishing Web App vs. Normal Browser Shortcuts and Cleaning Up the Menu Dialog in EinkBro

Standalone home-screen shortcuts (`WebAppActivity`, introduced in PR #649) created two user-experience issues in practice:

1. **Redundant menu entry**: In `WebAppActivity`, the floating toolbar toggle button (`FabImageViewController`) remains visible on screen even when the toolbar is expanded, and tapping it already calls `toggleFullscreen()` to both show and hide the toolbar. Appending an extra **Hide toolbar** item to the bottom of `MenuDialogFragment` whenever `browserState.isWebApp` was true cluttered the menu unnecessarily.
2. **Every shortcut forced into standalone mode**: `HelperUnit.createShortcut()` unconditionally targeted `WebAppActivity::class.java`. Pinning an ordinary news site or reading bookmark opened it as a chromeless standalone window instead of a regular tab in `BrowserActivity`.

## Removing Menu Dialog Pollution

We removed the `onHideToolbar` callback parameter and trailing `MenuItem` section from `MenuDialogFragment` and `BrowserActivity.showMenuDialog()`. The floating toggle button remains the single, always-visible control for showing and hiding the toolbar in standalone windows, keeping `MenuDialogFragment` uniform across both normal and standalone modes.

## Distinguishing Normal Web Shortcuts from Web App (PWA) Shortcuts

To preserve standalone windows for genuine web apps while letting ordinary sites open in `BrowserActivity` by default—and still allowing the user to override either way—we combined standard PWA detection with an explicit **"Open as web app"** checkbox in `ShortcutEditDialog`:

```mermaid
flowchart TD
    A["User taps Shortcut on home screen"] --> B["Evaluate webapp_manifest_probe.js"]
    B --> C{"mobile/apple web-app-capable meta?"}
    C -- "Yes" --> D["Open ShortcutEditDialog with Open as web app checked"]
    C -- "No" --> E["Open ShortcutEditDialog unchecked"]
    E --> F{"Page has link rel=manifest?"}
    F -- "Yes" --> G["Fetch manifest JSON on Dispatchers.IO"]
    G --> H{"display is standalone, fullscreen, or minimal-ui?"}
    H -- "Yes and user has not toggled" --> I["Auto-check Open as web app"]
    D --> J{"User confirms OK"}
    E --> J
    I --> J
    J -- "Checked" --> K["Pin shortcut targeting WebAppActivity"]
    J -- "Unchecked" --> L["Pin shortcut targeting BrowserActivity"]
```

- **Zero-delay DOM probe (`webapp_manifest_probe.js`)**: When `BrowserUnit.createShortcut()` runs, it evaluates a small asset script that inspects the current document for `<meta name="mobile-web-app-capable" content="yes">`, `<meta name="apple-mobile-web-app-capable" content="yes">`, and `<link rel="manifest" href="...">`.
- **Background manifest check (`WebAppDetector`)**: `ShortcutEditDialog` opens immediately without waiting on the network. If no web-app meta tag was present but a manifest URL exists, `WebAppDetector.isWebApp()` fetches the manifest on `Dispatchers.IO` (using a 2-second timeout and a 128 KB response cap on `SharedHttpClient.default`) and checks whether `"display"` is `"standalone"`, `"fullscreen"`, or `"minimal-ui"`. If so—and the user has not manually toggled the checkbox—`dialog.setDetectedWebApp(true)` checks the box automatically.
- **Explicit routing (`HelperUnit.buildShortcutIntent`)**: Unchecked shortcuts pin an `ACTION_VIEW` intent targeting `BrowserActivity` (shortcut ID `uri.toString()`), whereas checked shortcuts pin an intent targeting `WebAppActivity` with `Intent.EXTRA_TITLE` (shortcut ID `webapp:$uri`) so pinning the same URL in either mode does not collide.
- **Translations & tests**: Translated `shortcut_open_as_web_app` across all 30 locale `strings.xml` files (`check_locale_strings.py` clean), added `WebAppDetectorTest` covering probe parsing, manifest display modes, and `MockWebServer` fetches, and verified both the checkbox toggle and the clean `WebAppActivity` menu on an Android 36 emulator.
