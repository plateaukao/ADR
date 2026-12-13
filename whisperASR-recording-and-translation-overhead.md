2026-12-14

# Reduce recurring work during recording and live translation

WhisperASR now wakes the mixer every 40 ms and renders the same timestamped 20 ms blocks. Single-source recordings bypass the second track buffer. Two-source recordings reuse scratch space and Accelerate operations. The optimized mixer matched the previous implementation across 1,914,736 randomized frames.

Interim translation defaults to five seconds, with a two-second option. Speech boundaries still trigger updates. When saving live results, the app gives the final translation two seconds to finish and drops translations whose source changed. A serial recovery queue skips unchanged checkpoints and finishes outstanding writes before deleting the recovery file.

Quiet, steady noise filtering is opt-in because it can miss quiet speech. Users can also keep successful live results when the main model differs. Reprocessing remains the default. Missing live results still trigger file transcription.

Shutdown now aborts outstanding Whisper work and drains cleanup before Metal teardown. All 35 tests passed with local speech and diarization models. The benchmarks measured processing time and output consistency. Long-session energy use remains unmeasured.
