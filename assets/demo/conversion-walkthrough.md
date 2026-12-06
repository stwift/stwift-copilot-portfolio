# Read a synthetic conversation example

The Windows application includes a training scenario about a change in checkout conversion. Follow the saved screens below to see which information came from the dialogue, which came from a permitted note, and what remains unknown.

1. Open the [native demo screen](../screenshots/session.png). The left column contains Russian audio decoded locally with Whisper Small. The participant asks about a fall in conversion. The fields beneath the utterances give audio length and decoding time.
2. Inspect the training note at the top right. Week one had 120 purchases from 600 visits. Week two had 108 purchases from 600 visits.
3. Check the calculation. The rates were 20% and 18%, a fall of **2 percentage points** or **10% relative to week one**. The note contains no channel breakdown or traffic mix. It supports the calculation but leaves the cause open.
4. Look below the calculation. The ChatGPT result is a saved card from an earlier subscription test. Its timestamp belongs to that test. This screen captures a completed local decoding run.
5. Open the [calibration window](../screenshots/calibration.png). Both input selectors are off in this view. A user chooses microphone or system audio before starting measurement. The training scenario uses prerecorded synthetic inputs.
