# Why a running speech recognizer missed quiet turns

Version 0.1.0 brought microphone and Windows playback capture, local transcription, typed questions and a document library into one desktop session. Version 0.2.0 added an offline demonstration, observable source and provider states, and more detailed timing. A two-hour run with the Small model exposed a gap in the definition of success. The process stayed alive, yet only 403 of 556 complete prerecorded inputs produced final text.

## Isolate the stage that lost the audio

The owner prioritized quiet speech and asked for a controlled comparison. The team replayed identical audio through several detectors and recorded whether each file produced a final segment. Lowering the effective loudness threshold helped recover speech but also admitted everyday sounds. Both an adaptive threshold and WebRTC VAD mode 2 detected all 36 held-out speech recordings. Both also activated on all 20 natural background recordings.

The 0.3.0 implementation uses a streaming Silero detector, independent endpoint state and bounded gain on the detector input. The same held-out test yielded 36/36 speech files and 0/20 natural backgrounds with a final segment. Raw Silero reached the same scores on those files. On attenuated copies of the 36 speech files, raw Silero detected 35 and the selected implementation detected 36. Those copies reuse the original utterances. This distinction matters when judging how much the extra conditioning contributed.

## Turn test failures into release decisions

The language-routing experiment correctly selected English and Russian on 12 recordings each, but abstained on all 12 Uzbek recordings. The release keeps manual Uzbek profile selection. Separate word-level scoring showed how much transcription quality still varied by language.

Another failure appeared after search had already found the right Python documentation. A privacy filter obscured a technical term in the public excerpt, leaving a live cloud answer incomplete. The final Windows build passed the corrected excerpt to a local test receiver. The remaining acceptance item is to evaluate a fresh cloud answer on that build.

These outcomes led to separate release checks for segment detection, word errors, end-to-end answer quality and process endurance. Each can fail independently. [Test design and results](QA.md)
