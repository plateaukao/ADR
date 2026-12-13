2026-12-13

# Reduce repeated work during live transcription

WhisperASR now skips the 16 kHz conversion and buffer when recording without live transcription. Previously this unused buffer grew by about 230 MB per hour.

After an initial half second, live inference waits for a second of fresh audio. Whisper retains its 12-second forced boundary because a shorter cut changed the transcript in a replay. Nemotron has its own streaming manager so file requests cannot reset it. It receives each new sample once and flushes at a trailing pause or stop. Stopping drains the mixer before releasing the live buffer.

On a 7.46-second synthetic speech replay against a half-second baseline, Whisper Small took 2.28 seconds versus 4.26 and Nemotron took 0.39 versus 3.12. Both matched their baseline text. These timings measure warmed inference on one clip. Battery savings and accuracy across other inputs remain unmeasured.
