# STWIFT Copilot

[Русская версия](README.ru.md)

STWIFT Copilot is a Windows desktop assistant for people taking part in a conversation. It transcribes speech locally, keeps track of recent turns and streams suggested replies. A participant can look up an approved note, check a source and decide what to say while the conversation continues.

![Windows demo showing a local transcript, a synthetic conversion example and a saved answer card](assets/screenshots/session.png)

*Native Windows interface, version 0.3.0. Local Whisper Small transcribed the sample. The ChatGPT card comes from an earlier subscription test. Both screenshots use a separate test profile.* [Walk through the demo](assets/demo/conversion-walkthrough.md)

## From question to answer

| Participant’s task | What the application does |
|---|---|
| Follow speech from a call | With consent, processes microphone input and Windows playback as separate channels. Each has its own calibration and speech detector. A typed question is also sufficient to start. |
| Understand a follow-up | Combines the question with recent turns and retrieves excerpts from the participant’s document library. The user controls which notes may supply evidence to a cloud answer. |
| Check an external fact | With search enabled, shows an initial local hint, sends a public query and returns available citations alongside the answer. |
| Stay in control | Offers local generation through Ollama or optional cloud generation. The participant can pause the session and stop a response that is no longer relevant. |

![Windows audio setup before calibration with both sources turned off](assets/screenshots/calibration.png)

*The user selects the input to measure before starting calibration. The microphone and playback can have very different background levels.*

## Architecture and stack

![Data flow from consented capture through local recognition to context, optional search and streamed answers](assets/diagrams/data-flow.svg)

Python 3.13 and Tk run the desktop interface. A child process owns Windows audio capture (PyAudioWPatch and WASAPI), per-source Silero voice activity detection and local faster-whisper recognition. A SQLite document library uses Windows DPAPI to protect stored content. The response engine can stream from ChatGPT or a local Ollama model. The optional OpenAI API route has a separate spending permission. [Architecture](docs/ARCHITECTURE.md) · [Privacy controls](docs/SECURITY.md)

## Release evidence

On one Windows 11 laptop with an RTX 4060 Laptop GPU, the 0.3.0 detector produced a final speech segment on **36 of 36 held-out speech recordings**, up from 26 of 36 with the 0.2 detector. On 20 background-only recordings, false activations fell from 18 to zero. The same audio was supplied to both detectors.

Transcription was scored independently. On 12 recordings per language, word error rate was **6.91% for English, 6.48% for Russian** (Large-v3-turbo) and **21.65% for Uzbek** (UniVoice with Uzbek selected). In one staged spoken question with web search, the first local hint appeared 2.08 seconds after the final voice frame. The first complete ChatGPT bullet appeared at 13.59 seconds. [Test conditions and acceptance results](docs/QA.md)

## Ownership and status

As initiator and product owner, I defined the conversation scenarios, target laptop, languages, consent rules and acceptance criteria. I prioritized missed quiet speech and requested a comparison on identical audio plus an independent holdout. I used the results to decide which model choices to expose and which claims the release could support. ChatGPT, Codex and other AI agents assisted with code generation and refactoring, technical investigation, automated tests and documentation. [Product decisions](docs/PRODUCT.md) · [Engineering case study](docs/CASE-STUDY.md)

**Version 0.3.0 is the Windows release documented here.** Local Ollama generation was tested in the final executable. The two live subscription scenarios ran on an earlier 0.3.0 executable. One exposed an incomplete answer, and the corrected request was verified offline. Uzbek requires manual profile selection. Testing across laptops and spontaneous multi-speaker conversations remains open.

The product handoff listed a translucent overlay for **0.4.0** as work in progress. All screenshots and results here apply to 0.3.0. The distribution audit blocked public release of the bundled Windows executable while redistribution rights for native dependencies, including FFmpeg codecs, remain unresolved. The public demo is a [screenshot walkthrough](assets/demo/conversion-walkthrough.md).
