2026-12-13

# WhisperASR: Fixing SpeakerKit Voice Matching, Adding Default Speaker, and Polishing Multi-App Selection

Selecting known speakers before running on-device diarization with SpeakerKit (Pyannote community-1) routinely matched zero speakers, forcing users to manually name everyone after every recording. At the same time, the multi-app recording picker had a macOS SwiftUI gesture regression that swallowed single clicks and rendered the selected row in muted gray under Graphite/unfocused states.

## Root Causes in SpeakerKit Voice Matching

Three issues compounded inside the voice-matching pipeline:

1. **Short reference clips were dropped by `.trainableOnly` centroid filtering.** `VoiceSampleExtractor` saved 2 to 5 second reference clips, while Pyannote segments audio into 10-second windows. Requesting `centroidSource: .trainableOnly` in `SpeakerKitDiarizationProvider` filtered out any window whose `nonOverlappedFrameRatio` fell at or below `0.20` (2 seconds of strictly active speech inside a 10-second padded window). Short references and brief speakers silently produced empty centroid maps with no error.
2. **Zero-padding distorted reference embeddings.** Even after switching to `centroidSource: .finalAssignment` (VBx clustering itself still filters internally on trainable frames), padding a 3-second reference clip with 7 seconds of dead zeros skewed the embedder preprocessor's normalization and depressed cosine similarity against full-recording clusters by roughly 0.09.
3. **Strict threshold and single-sample lookup.** `SpeakerEmbeddingMatcher.minSimilarity` was set to `0.65` (cosine distance at most `0.35`, far stricter than Pyannote's own `0.60` distance threshold), and `SpeakerLibrary.knownSpeakerSamples(for:)` only passed a single clip per speaker even though up to three clips are stored.

```mermaid
flowchart TD
    A[Voice reference clip 2 to 8 s] --> B{Shorter than 10 s?}
    B -- Yes --> C[Tile audio to 10 s Pyannote window]
    B -- No --> D[Use full clip]
    C --> E[SpeakerKit diarize with finalAssignment centroids]
    D --> E
    E --> F[Compare all verified samples per speaker]
    F --> G{Cosine similarity >= 0.50 and margin >= 0.08?}
    G -- Yes --> H[Assign speaker name to non-overlapping clusters]
    G -- No --> I[Keep anonymous Speaker N label]
```

## Fixes and Enhancements

- **SpeakerKit reference extraction**: Switched `SpeakerKitDiarizationProvider` to `centroidSource: .finalAssignment`, tiled short reference clips to fill a full 10-second Pyannote window (`160,000` samples at 16 kHz) to eliminate zero-padding distortion, and added per-cluster similarity logging.
- **Multi-sample matching and longer clips**: Updated `SpeakerLibrary.knownSpeakerSamples(for:)` to pass all available verified single-speaker clips per person (with per-speaker deduplication preserved in `LocalDiarizationProvider` and `OpenAIDiarizationProvider`), calibrated `SpeakerEmbeddingMatcher.minSimilarity` to `0.50` while keeping the `0.08` uniqueness margin, and raised `VoiceSampleExtractor`'s target clip length to 5 seconds (2 to 8 seconds).
- **Default Speaker setting**: Added a `defaultSpeakerID` preference in `SpeakerLibrary` (persisted in `UserDefaults`, cleared automatically if that speaker is deleted, and included in `BackupService`), exposed a **Default Speaker** picker in `SettingsView`, and pre-selected that speaker whenever `PreDiarizationView` opens.
- **Multi-app picker click and highlight fix**: In `AppPickerView`, `.highPriorityGesture(LongPressGesture(...))` was intercepting mouse clicks before `.onTapGesture` could fire. Replaced it with a native `Button` (`.buttonStyle(.plain)`) plus `.simultaneousGesture(LongPressGesture(minimumDuration: 0.4))` and a `suppressNextTap` guard (reset on hover exit), added a direct **Multi-Select** link, and changed the row selection fill from `Color.accentColor` to `Color(nsColor: .systemBlue)` with a trailing checkmark in single-select mode.
