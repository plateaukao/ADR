2026-11-29

# WhisperASR: Auto-Diarize Finished Recordings When Local Model Is Downloaded

When a recording finishes in WhisperASR and automatic post-recording transcription runs, speaker diarization previously still required a manual click afterward. Now, if the user's selected on-device diarization model is already downloaded, WhisperASR automatically runs speaker diarization right after the post-recording transcription completes.

## Checking Local Model Availability Without Triggering Downloads

Auto-diarization should never surprise the user with a multi-hundred-megabyte model download or silently upload a recording to a remote API. To enforce that cleanly across all five diarization engines, `DiarizationProvider` now exposes an `isModelDownloaded` property, surfaced through `DiarizationService.isSelectedModelDownloaded()`:

- **SpeakerKit / Pyannote (`SpeakerKitDiarizationProvider`)**: resolves the local Hugging Face repo directory via `ArgmaxCore.ModelDownloader` and verifies all four Core ML bundles (`SpeakerSegmenter`, `SpeakerEmbedderPreprocessor`, `SpeakerEmbedder`, and `PldaProjector`) exist on disk.
- **Nemotron 3 (`NemotronDiarizationProvider`)**: verifies the `fast128` compiled model (`coremldata.bin`), required `.bin` assets (`learnable_sil_emb.bin`, plus `pre_encode_proj_t.bin` for split-graph presets), and the weights-version marker match `ModelNames.Nemotron3.weightsVersion` so a stale cache is not treated as ready.
- **Offline VBx (`OfflineDiarizationProvider`)**: checks that every entry in `ModelNames.OfflineDiarizer.requiredModels` (including `coremldata.bin` for `.mlmodelc` bundles) exists under `WhisperASR/Models/Diarization-VBx`. `OfflineDiarizationModels.directory` was marked `nonisolated` so the non-main-actor provider can inspect it safely.
- **Legacy Pyannote / WeSpeaker (`LocalDiarizationProvider`)**: checks `DiarizerModels.requiredModelNames` under FluidAudio's default diarizer cache directory.
- **OpenAI Remote (`OpenAIDiarizationProvider`)**: always returns `false` so finished recordings are never uploaded automatically.

## Post-Recording Pipeline

```mermaid
flowchart TD
    A[Recording finishes] --> B{Post-recording transcription queued?}
    B -- No, live results kept --> Z[Save completed item]
    B -- Yes --> C{Selected diarization model downloaded locally?}
    C -- Yes --> D[Add item with autoDiarize flag]
    C -- No or Remote OpenAI --> E[Add item without autoDiarize]
    D --> F[Transcription completes]
    F --> G{Non-empty segments and model still downloaded?}
    G -- Yes --> H[Run diarizeItem automatically]
    G -- No --> I[Done]
    H --> J[Align speakers and save transcript]
```

In `AppState`, `finishRecording(recorder:)` passes `autoDiarize: DiarizationService.isSelectedModelDownloaded()` to `addFile(url:autoDiarize:)` whenever the recording enters automatic post-recording transcription (when live transcription is disabled, produced no segments, or used a dedicated live model). Those item IDs are tracked in `autoDiarizeItemIDs`.

When `startNextTranscription()` finishes transcribing an item, it pops the ID from `autoDiarizeItemIDs`, confirms the transcript has segments, re-checks `DiarizationService.isSelectedModelDownloaded()` (in case the user switched engines in Settings mid-transcription), and starts `diarizeItem(item)`. If the item fails, is removed, or is manually re-transcribed, its ID is cleared from the set so auto-diarization never fires unexpectedly.
