2026-12-14

# Update the live transcript incrementally

Long recordings now keep stable rows for completed speech. The recognizer replaces only the provisional tail and any forced overlap. Translation tracks an upper bound and reads outstanding rows when the worker is ready. A delayed response is applied only if its source still matches. Recovery appends suffix changes and can replay a partially written journal or read the previous JSON format.

Whisper skips word timing for previews and restores it at finalization. Translation defaults to completed speech at a pause or stop, with interim translation still available in Settings.

All 39 tests passed. A 10,000-row test revised one draft 1,000 times without reprocessing completed translations. On the short speech replay, final words and timings matched. Skipping interim timing alone had a small effect on inference time.
