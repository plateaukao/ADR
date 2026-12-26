2026-12-26

# mpvEx: navigating to the next bookmark hung permanently after deleting videos

## What was broken

After deleting some video files and then playing a filtered bookmark queue
(by tag, Untagged, or All), tapping Next (or letting playback reach EOF) would
occasionally hang the player on a blank/frozen state. Worse, once it hit a
missing bookmark, tapping Next repeatedly to later *valid* videos still refused
to play anything — the player stayed stuck until exited and reopened.

## Root cause

Three issues stacked on top of each other:

1. **Stale bookmarks stayed in the queue.** Deleting videos in
   `PermissionUtils.StorageOps.deleteVideos()` cleaned up `RecentlyPlayedOps`
   and `PlaybackStateOps`, but never touched `BookmarkRepository`. Externally
   deleted videos also left stale `BookmarkEntity` rows behind. Because bookmark
   thumbnails are cached separately in `filesDir/bookmarks/`, deleted entries
   still looked normal in `BookmarkTagScreen`, which observed Room directly with
   no existence check and passed every row into `MediaUtils.playBookmarks()`.
2. **`loadPlaylistItemInternal()` sent unplayable URIs straight to mpv.**
   `val playableUri = uri.openContentFd(this) ?: uri.toString()` silently fell
   back to the raw `content://...` string when `openContentFd()` returned null
   for a deleted MediaStore entry, and passed missing `file://` paths without
   checking `File.exists()`.
3. **A single failed `loadfile` killed libmpv's playback loop.** `MPVView`
   configured `keep-open=yes` (which only keeps mpv alive after a file finishes
   normally) but never set `idle=yes`. When `loadfile` failed with reason 4
   (loading failed), libmpv had no open file and no internal playlist entry
   left, so it immediately emitted `MPV_EVENT_SHUTDOWN` and terminated its
   playback loop. `PlayerActivity.event()` also ignored `MPV_EVENT_END_FILE`
   completely. Once mpv shut down, every subsequent `MPVLib.command("loadfile", ...)`
   — even for valid videos that resolved fine — was silently ignored.

```mermaid
flowchart TD
    A[User deletes some videos] --> B[Bookmark rows remain in Room DB]
    B --> C[BookmarkTagScreen queues all bookmarks into PlayerActivity]
    C --> D[User taps Next or video hits EOF]
    D --> E{Next bookmark points to a deleted video?}
    E -- no --> F[Video loads and seeks to bookmark timestamp]
    E -- yes --> G[loadPlaylistItemInternal sends missing path or raw content URI to mpv]
    G --> H[mpv loadfile fails with reason 4]
    H --> I[idle is not yes so mpv emits MPV_EVENT_SHUTDOWN]
    I --> J[mpv playback loop terminates]
    J --> K[All later Next taps hang permanently even on valid videos]

    FIX1[Fix 1: Delete hooks and startup/screen pruning remove stale bookmarks]
    FIX2[Fix 2: resolvePlayablePlaylistUri skips missing items before loadfile]
    FIX3[Fix 3: idle=yes keeps mpv alive and END_FILE error auto-skips]
    FIX1 -.-> B
    FIX2 -.-> G
    FIX3 -.-> I

    classDef fix fill:#2e7d32,color:#ffffff
    class FIX1,FIX2,FIX3 fix
```

Live logcat during reproduction also revealed a secondary race in
`PlayerActivity.saveVideoPlaybackState()`: switching playlist items launched an
async IO save that read the mutable `mediaIdentifier` field *after*
`loadPlaylistItemInternal()` had already overwritten it with the next video's
identifier.

## The fix (commit `b7d5aea` on `ui_modified`)

- **Bookmark cleanup and pruning (`BookmarkDao`, `BookmarkRepository`,
  `BookmarkOps`, `PermissionUtils`, `CopyPasteOps`, `App`, `BookmarkTagScreen`,
  `BookmarkTagsSection`)**:
  - Hooked video deletion, rename, and move operations via `BookmarkOps` so
    matching bookmarks (and their thumbnails) are deleted or updated in sync.
  - Added `pruneMissingBookmarks(context)` to verify local `file://` and
    `content://` targets (while preserving remote stream bookmarks and
    temporarily unmounted removable SD volumes). It runs on app startup before
    the orphan thumbnail sweep and whenever the bookmark tag list or filter
    screen opens or resumes.
- **Pre-load validation and skipping (`PlayerUtils`, `PlayerActivity`)**:
  - Added `Uri.resolvePlayablePlaylistUri(context)` so missing local files and
    unresolvable `content://` URIs return `null` instead of falling back to an
    unplayable raw URI string.
  - Updated `playNext()`, `playPrevious()`, `handleEndOfFile()`,
    `playPlaylistItem()`, `onCreate()`, and `onNewIntent()` to walk past
    unplayable items (bounded by playlist size in both sequential and shuffle
    modes) rather than sending dead URIs to mpv, showing a toast if no playable
    video remains.
- **Keep mpv alive and recover from runtime load errors (`MPVView`,
  `PlayerObserver`, `PlayerActivity`)**:
  - Set `MPVLib.setOptionString("idle", "yes")` in `MPVView.initOptions()` so a
    failed `loadfile` leaves mpv idle instead of triggering `MPV_EVENT_SHUTDOWN`.
  - Forwarded the `MPVNode` payload from `PlayerObserver.event()` and handled
    `MPV_EVENT_END_FILE` when `reason == "error"`, automatically advancing in
    the last navigation direction (bounded by `consecutiveLoadErrors < playlist.size`
    and reset on `MPV_EVENT_FILE_LOADED`).
  - Snapshotted `mediaIdentifier` synchronously inside
    `saveVideoPlaybackState()` before launching the IO coroutine.
