2026-12-19

# Allowing the Software Keyboard in Compose-Hosted AlertDialogs in EinkBro

## What Was Broken

Opening the **Shortcut on home screen** dialog (`ShortcutEditDialog`) and tapping either the Title or URL `OutlinedTextField` focused the field, but the Android software keyboard never appeared—making it impossible to edit shortcut titles or URLs without an external keyboard.

## Root Cause

EinkBro hosts several small input dialogs by passing a `ComposeView` as the custom view of a framework `AlertDialog.Builder` via `DialogManager.showOkCancelDialog()`. When `dialog.show()` runs, Android's `AlertController.installContent()` synchronously inspects `canTextInput(customView)` to decide whether the dialog window needs IME targeting. Because a newly attached `ComposeView` has not yet run its composition pass at that moment, `canTextInput()` returns `false` and Android sets `WindowManager.LayoutParams.FLAG_ALT_FOCUSABLE_IM` on the dialog window, permanently preventing the IME from attaching to it.

`DialogManager.kt` already provided an extension helper, `Dialog.allowImeForComposeContent()`, to clear `FLAG_ALT_FOCUSABLE_IM` after `show()`. Other Compose input dialogs (`showSaveFileDialog`, `showInstapaperCredentialsDialog`, `StartPageItemDialog`, `StartPageConfigDialog`) remembered to chain it, but `ShortcutEditDialog` did not—and its `OutlinedTextField` instances also omitted an explicit `cursorColor`.

```mermaid
flowchart TD
    A["Caller invokes DialogManager.showOkCancelDialog with ComposeView"] --> B["AlertDialog.show runs AlertController.installContent"]
    B --> C["canTextInput returns false before ComposeView composes"]
    C --> D["Android sets FLAG_ALT_FOCUSABLE_IM on dialog window"]
    D --> E["DialogManager detects view is ComposeView"]
    E --> F["Clear FLAG_ALT_FOCUSABLE_IM via allowImeForComposeContent"]
    F --> G["Tapping OutlinedTextField opens software keyboard and shows caret"]
```

## Fix

Instead of relying solely on every caller to remember the workaround, we fixed both the central dialog factory and the shortcut dialog itself:

- **`DialogManager.showOkCancelDialog()` and `showOptionDialog()`**: Immediately after `dialog.show()`, automatically call `if (view is ComposeView) dialog.allowImeForComposeContent()`. Any current or future dialog hosting Compose content inside `AlertDialog` now clears `FLAG_ALT_FOCUSABLE_IM` by default.
- **`ShortcutEditDialog`**: Chained `.allowImeForComposeContent()` explicitly and added `cursorColor = MaterialTheme.colors.onBackground` to both `OutlinedTextField` color configurations so the caret stays clearly visible across themes.

Verified on an Android 36 emulator by opening the Create Shortcut dialog, tapping the Title field, confirming the software keyboard and caret rendered on screen, and typing directly through the IME into the field.
