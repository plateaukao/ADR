2026-12-20

# WhisperASR: Auto-Save Meeting Minutes HTML and Persist Menu State

Previously, AI-generated meeting minutes in WhisperASR lived only in memory on the `MinutesGenerator` singleton. Switching to another transcript to generate minutes, or restarting the app, wiped the in-memory result. When returning to a previously summarized transcript, the Meeting Minutes popup menu no longer showed a "Show Minutes" option and instead presented the prompt list as if the transcript had never been summarized, forcing the user to regenerate minutes or manually export the HTML each time.

Now, as soon as meeting minutes finish generating, WhisperASR automatically writes a self-contained `.html` file to the configured Save Folder (falling back to the default `Transcriptions` folder when no custom folder is assigned) and persists the minutes on the `TranscriptionItem`. Reopening the Meeting Minutes menu on any summarized transcript now puts **Show Minutes** at the top, along with **Reveal HTML in Finder** and a **Regenerate** submenu, instead of prompting to re-summarize.

```mermaid
flowchart TD
    A[User triggers Meeting Minutes] --> B[MeetingMinutesService generates HTML fragment]
    B --> C[Store fragment and prompt name on TranscriptionItem]
    C --> D[TranscriptionStore.save]
    D --> E[Write wrapped HTML to exportDirectory]
    D --> F[Persist JSON metadata]
    E --> G{Open Meeting Minutes menu later}
    F --> G
    G -->|hasSavedMinutes| H[Show Minutes + Reveal HTML + Regenerate submenu]
    G -->|No saved minutes| I[Prompt list to generate]
```

## Persistence and Auto-Export Design

Each `TranscriptionItem` (and its `StoredItem` JSON DTO in `TranscriptionStore`) gained three optional fields so existing saved transcripts decode cleanly without migration:

- `minutesHTMLFragment`: the raw body HTML produced by `MeetingMinutesService`, kept in the item's JSON so **Show Minutes** works reliably even if the external HTML file is moved or deleted, and so `MinutesWindowView` can continue wrapping it with the light/dark stylesheet.
- `minutesPromptName`: the prompt template name shown in the Minutes window subtitle when reopening saved minutes.
- `exportedMinutesFileName`: the filename of the auto-saved `.html` file in `TranscriptionStore.exportDirectory` (for example, `Team Sync.html`, or `Team Sync (2).html` on collision).

`TranscriptionStore.save(_:)` now calls `syncExportedMinutesHTML(for:in:)` whenever `item.hasSavedMinutes` is true, mirroring `syncExportedText(for:in:)`. Re-generating minutes overwrites the tracked `.html` file in place without creating duplicates, renaming a recording moves the `.html` file cleanly alongside the `.txt` export, and changing the Save Folder with migration enabled moves `.html` exports using the same SHA-256 deduplication check as `.txt` files. Marking `MinutesGenerator.wrapHTML(fragment:title:)` as `nonisolated` allowed `TranscriptionStore` to produce the full HTML document without main-actor friction.

## Menu State and Background Generation Safety

In `MeetingMinutesService.swift`, `MinutesGenerator.generate(item:prompt:)` persists the finished fragment and prompt name to the source `TranscriptionItem` and calls `TranscriptionStore.save(item)` before checking whether the UI window's generation token still matches. That means if the user kicks off minutes for one transcript and then opens already-saved minutes for another via `MinutesGenerator.showSavedMinutes(for:)`, the in-flight generation is not cancelled and still saves its result and `.html` file to its own transcript in the background.

In `DetailView.swift`, the toolbar menu checks `item.hasSavedMinutes || isGeneratingMinutes(for: item)`. When true, the icon switches to `list.bullet.clipboard.fill`, **Show Minutes** and **Reveal HTML in Finder** appear at the top, and the prompt templates move into a **Regenerate** submenu so normal viewing never triggers an accidental re-summarization.
