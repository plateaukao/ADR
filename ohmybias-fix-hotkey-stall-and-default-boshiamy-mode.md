2026-12-18

# OhMyBias: Fixing Unresponsive Hotkey Stalls, Crash Hazards, and Default Boshiamy Mode

OhMyBias occasionally appeared to crash or freeze: typing produced only English letters and pressing the configured toggle shortcut (`Cmd+Space`) did nothing. In addition, newly activated or switched-in sessions could unexpectedly land in English mode instead of Boshiamy.

Inspection of the running process and macOS diagnostic logs showed that `OhMyBiasIM` had not actually crashed (the process had been alive for over two months with zero crash reports). Instead, three state-management bugs combined to make the input method look dead, alongside two latent crash hazards.

## Root Causes

1. **Stuck `GlobalHotKey.isDown` flag**: `GlobalHotKey` set `isDown = true` on `kEventHotKeyPressed` to filter key repeat, and only cleared it on `kEventHotKeyReleased`. Whenever macOS dropped the release event (for example during a focus transition, screen lock, or releasing the modifier before Space), `isDown` stayed `true` indefinitely. Every subsequent hotkey press was swallowed with `noErr` while `onPressed` never fired.
2. **Dropped `activeSession` and hotkey registration across IMKit focus transitions**: `deactivateServer(_:)` cleared `activeSession = nil` and unregistered `GlobalHotKey`. After dismissing Spotlight, popovers, sheets, or secure text fields, macOS IMKit frequently resumes sending `handle(_:client:)` to an existing controller without calling `activateServer(_:)` again. Because `handle(_:client:)` never re-established the session, `GlobalHotKey` remained unregistered and `activeSession` remained `nil`.
3. **Stale English mode when switching into OhMyBias**: `InputLanguageState` is shared for the entire process lifetime so switching between apps preserves the current language mode. However, switching away to another input source and later switching back to OhMyBias (`fromOtherIM == true`) did not reset `english` to `false`. With the activation toast disabled, the menu bar still displayed the OhMyBias icon while all keystrokes went to English passthrough.
4. **Latent crash hazards**:
   - `CandidatePanel.effectiveScreen` and `OhMyBiasInputController.activeScreen(for:)` force-indexed `NSScreen.screens[0]`, which can trap during sleep/wake or display hotplug when `NSScreen.screens` is temporarily empty. `CandidatePanel` also observed `didChangeScreenParametersNotification` on `NSWorkspace.shared.notificationCenter` instead of `NotificationCenter.default`.
   - `Data.u32(_:)` and `Data.u16(_:)` used aligned `load(fromByteOffset:as:)` even though `CINTable` stores 6-byte code index records (putting odd entries at 2-byte alignment).
   - `AppDelegate.server` initialized a throwaway `IMKServer()` before `applicationDidFinishLaunching` replaced it.

## How It Was Fixed

```mermaid
flowchart TD
    A[User switches into OhMyBias or resumes focus] --> B{Did activateServer run?}
    B -- Yes --> C{fromOtherIM?}
    C -- Yes --> D[Reset languageState to Boshiamy]
    C -- No --> E[Keep shared cross-app languageState]
    D --> F[ensureSessionActive: bind activeSession and GlobalHotKey]
    E --> F
    B -- No: handle called directly --> G{activeSession == self?}
    G -- No --> F
    G -- Yes --> H[Process key event]
    F --> H
    I[GlobalHotKey pressed] --> J{isDown?}
    J -- No --> K[Set isDown = true, start 0.25s keyState watchdog, toggle mode]
    J -- Yes --> L[Ignore key repeat]
    M[kEventHotKeyReleased or watchdog sees key up] --> N[Reset isDown = false]
```

- **Default Boshiamy mode on launch and switch-in**: Added `setEnglish(_:)` to `InputLanguageState` and called `Self.languageState.setEnglish(false)` in `activateServer(_:)` whenever `fromOtherIM` is true. Cross-app shared mode while staying on OhMyBias is preserved, while fresh launches and switches from other input sources always start in Boshiamy mode.
- **Self-healing hotkey state**: Added a 0.25-second watchdog in `GlobalHotKey` that checks `CGEventSource.keyState(.combinedSessionState, key:)` while `isDown` is true and resets `isDown` as soon as the physical key is no longer held.
- **Session recovery in `handle(_:client:)`**: Extracted `ensureSessionActive()` (setting `ohMyBiasWasActive`, `activeSession`, `GlobalHotKey` registration, and `panel.onCandidateSelected`) and invoked it from both `activateServer(_:)` and `handle(_:client:)` whenever `Self.activeSession !== self`.
- **Safe screen handling and unaligned binary reads**: Replaced `NSScreen.screens[0]` with optional `NSScreen.screens.first`, moved `didChangeScreenParametersNotification` to `NotificationCenter.default` (clearing cached `targetScreen`), switched `Data.u32`/`u16` to `loadUnaligned`, and changed `AppDelegate.server` to `IMKServer?`.

Unit tests were expanded to cover `InputLanguageState.setEnglish(false)` and unaligned `Data` reads (132 passing tests).
