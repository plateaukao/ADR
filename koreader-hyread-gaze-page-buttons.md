2026-12-26

# KOReader: Why HyRead Gaze Hardware Page Buttons Failed and How to Fix Them

## What was broken

On HyRead Gaze e-readers (verified on the M08P running Android 14 / Haoqing RK3576 ROM), pressing the physical Page Up and Page Down buttons worked in regular Android reading apps and browsers, yet did nothing at all in KOReader. Even KOReader's built-in compatibility test screen (`TestActivity`) would report standard `VOLUME_UP`/`VOLUME_DOWN` or `PAGE_UP`/`PAGE_DOWN` keycodes, making the failure look mysterious from the outside.

## Root cause

Inspecting the device's `getevent -p`, `/system/usr/keylayout/Generic.kl`, `libinput.so`, `android.view.KeyEvent`, and `com.android.internal.policy.DecorView` revealed a split between Java View apps and `NativeActivity`:

- The side buttons arrive on `gpio-keys` (`/dev/input/event6`) at Linux scancodes `603` (`0x025b`) and `604` (`0x025c`).
- `/system/usr/keylayout/Generic.kl` maps them to Haoqing vendor Android keycodes defined in the ROM's `KeyEvent` and `libinput.so`:
  - `603` -> `KEYCODE_HAOQING_PAGE_UP` (`319`)
  - `604` -> `KEYCODE_HAOQING_PAGE_DOWN` (`320`)
- Standard Android apps (including `TestActivity`, which extends `AppCompatActivity`) receive translated `VOLUME_UP`/`VOLUME_DOWN` (`24`/`25`), `PAGE_UP`/`PAGE_DOWN` (`92`/`93`), or simulated swipes because Haoqing patched `DecorView.dispatchKeyEvent()` to rewrite `319`/`320` according to `persist.hq.page_keys_as_volume_keys`.
- KOReader's `MainActivity` extends `android.app.NativeActivity`. Android dispatches `AInputEvent` to `AInputQueue` (`base/ffi/input_android.lua`) before `DecorView.dispatchKeyEvent()` runs. KOReader therefore receives raw keycodes `319` and `320`, consumes them (`return 1`), and silently drops them in `Input:handleKeyBoardEv()` because neither code is in `frontend/device/android/event_map.lua`.

```mermaid
flowchart TD
    A[HyRead Gaze hardware button] --> B[gpio-keys scancode 603 / 604]
    B --> C[Generic.kl maps to keycode 319 / 320]
    C --> D{App activity type}
    D -- Standard Activity --> E[DecorView.dispatchKeyEvent]
    E --> F[Rewrites 319/320 to VOLUME or PAGE keys]
    F --> G[App turns page]
    D -- KOReader NativeActivity --> H[AInputQueue intercepts before DecorView]
    H --> I[Raw keycode 319 / 320 sent to Lua]
    I --> J[event_map.lua maps 319/320 to LPgBack / LPgFwd]
    J --> K[KOReader turns page]
```

## The fix

KOReader loads a user-supplied `/sdcard/koreader/settings/event_map.lua` on startup and merges it into `Device.input.event_map`. Mapping `[319] = "LPgBack"` and `[320] = "LPgFwd"` restores hardware page turns immediately on any existing KOReader APK without rebuilding, while keeping KOReader's own rotation map and *Invert page turn buttons* setting working natively.

Published a standalone drop-in repository at `plateaukao/koreader-hyread-page-buttons` (`event_map.lua` plus English and Traditional Chinese install instructions) so other HyRead Gaze users can drop the file into `/sdcard/koreader/settings/` and restart KOReader. Also added a manufacturer-scoped default (`hyread` / `haoqing`) in `frontend/device/android/device.lua` so future fork builds work out of the box without risking keycode collisions on other Android devices.
