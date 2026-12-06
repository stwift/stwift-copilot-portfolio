# QA and acceptance evidence

The project recorded these release checks on **4 December 2026**, using one Windows 11 x64 laptop with an RTX 4060 Laptop GPU. The release suite passed **277 tests and 7 subtests**. Its automated network tests use controlled transports. Separate hardware, local-model and subscription runs provide the integration evidence below.

## Speech detection

A speech file passes when the detector emits at least one final segment. The release target was 95% coverage. For a known background-only file, a final segment counts as a false activation. The development control and independent holdout used FLEURS speech. Negative controls included ESC-50 backgrounds and synthetic signals.

| Input, recording-level outcome | 0.2 detector replay | 0.3.0 detector |
|---|---:|---:|
| Control speech files with a final segment | 54/76 | 76/76 |
| Independent speech files with a final segment | 26/36 | 36/36 |
| Natural background files with a false activation | 18/20 | 0/20 |
| Synthetic background files with a false activation | 4/6 | 0/6 |

A continuous replay of the 36 held-out speech intervals produced 37 segments. One interval can produce multiple segments. A separate 30-minute replay of the tested backgrounds generated zero transcription jobs. Room acoustics and spontaneous speech can differ considerably from these fixtures.

## Transcription and endurance

Word error rate (WER) counts word substitutions, deletions and insertions against a reference transcript, divided by the reference word count. Lower values indicate closer agreement. Each row below uses **12 distinct held-out recordings** and the application’s normal segmentation.

| Language | Local model/profile | Reference words | WER |
|---|---|---:|---:|
| English | Large-v3-turbo | 217 | 6.91% |
| Russian | Large-v3-turbo | 216 | 6.48% |
| Uzbek | UniVoice, language set to Uzbek | 194 | 21.65% |

Two concurrent processes each received two hours of audio at real-time speed on the same GPU. Files were replayed. The count of complete playbacks therefore exceeds the number of distinct recordings. Final latency starts at the last active speech frame.

| Model and language | Distinct files | Complete playbacks yielding text | Median / p95 final latency | Process errors |
|---|---:|---:|---:|---:|
| Large-v3-turbo, English and Russian | 48 | 570/570 | 1.94 / 3.67 s | 0 |
| UniVoice, Uzbek | 24 | 490/490 | 1.86 / 3.71 s | 0 |

## Session and Windows checks

| Test boundary | Result |
|---|---|
| Search decision on 30 labeled written questions | The local decision agreed with all 30 expected outcomes. This check ran without network calls. |
| Physical device calibration in the subscription-test build | After visible consent, the microphone and Windows playback loopback completed calibration. An earlier microphone attempt with too little separation between speech and background was rejected. |
| Live subscription, staged two-channel audio question | Two earlier turns and an approved note were available. The private control note was excluded. The first local hint appeared at 2.08 s, search took 9.02 s and the first complete model bullet appeared at 13.59 s after the last voice frame. Three citations were checked. |
| Live subscription, typed Python question | Search returned a relevant page. A technical term was obscured in the excerpt, leaving the model’s explanation incomplete. Across the two live scenarios the application made two searches and two generations. |
| Final executable, after corrections | Local transport received the corrected public excerpt. A staged audio question completed offline. A separate real local Ollama run returned three bullets. A calibration regression rejected a stale device choice before capture. |
| Language routing experiment | Correct confident selections for 12/12 English and 12/12 Russian recordings. No confident Uzbek selection on 12 Uzbek recordings. Both languages were identified in 3/12 bilingual pairs. The application uses an explicit Uzbek profile. |

**Open acceptance items.** A new live subscription answer on the corrected executable, testing on another Windows laptop and a spontaneous multi-speaker session remain unverified. The timings above come from the named configuration and scenario. The software, model files, audio fixtures and private test reports remain outside this portfolio.

[How the detector was selected](CASE-STUDY.md) · [Product overview](../README.md)
