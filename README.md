# STWIFT Copilot

[Русская версия](README.ru.md)

STWIFT Copilot is a Windows desktop assistant for people taking part in a conversation. It transcribes speech locally, keeps track of recent turns and streams suggested replies. A participant can look up an approved note, check a source and decide what to say while the conversation continues.

## The conversation overlay in 0.4.0

![Floating Windows panel with a synthetic practice question and local fixture answer](assets/screenshots/overlay040-dark.png)

*Actual 0.4.0 window with capture off. A local fixture supplied the training question, answer and source card.*

The floating window keeps the current question, suggestion and session controls within reach. The participant can adjust the background, pass clicks to the app underneath, restore control with a shortcut and stop the session. The main window and overlay share the same audio and response pipeline. In a local replay, all 21 final transcripts matched the stable 0.3.1 build. The owner defined the acceptance criteria and will run the first consented Discord practice. AI coding agents implemented the window and instrumented the tests. [Windows overlay and local test results](docs/OVERLAY-040.md)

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

This project explores practical AI engineering decisions. Separate recognition profiles address language differences, reference text exposes transcription errors, and per-stage timings show when the participant actually receives a usable answer.

Python 3.13 and Tk run the desktop interface. A child process owns Windows audio capture (PyAudioWPatch and WASAPI), per-source Silero voice activity detection and local faster-whisper recognition. A SQLite document library uses Windows DPAPI to protect stored content. The response engine can stream from ChatGPT or a local Ollama model. The optional OpenAI API route has a separate spending permission. [Architecture](docs/ARCHITECTURE.md) · [Privacy controls](docs/SECURITY.md)

## Release evidence

On one Windows 11 laptop with an RTX 4060 Laptop GPU, the 0.3.0 detector produced a final speech segment on **36 of 36 held-out speech recordings**, up from 26 of 36 with the 0.2 detector. On 20 background-only recordings, false activations fell from 18 to zero. The same audio was supplied to both detectors.

Transcription was scored independently. On 12 recordings per language, word error rate was **6.91% for English, 6.48% for Russian** (Large-v3-turbo) and **21.65% for Uzbek** (UniVoice with Uzbek selected). In one staged spoken question with web search, the first local hint appeared 2.08 seconds after the final voice frame. The first complete ChatGPT bullet appeared at 13.59 seconds. [Test conditions and acceptance results](docs/QA.md)

## Ownership and status

As initiator and product owner, I defined the conversation scenarios, target laptop, languages, consent rules and acceptance criteria. I prioritized missed quiet speech and requested a comparison on identical audio plus an independent holdout. I used the results to decide which model choices to expose and which claims the release could support. ChatGPT, Codex and other AI agents assisted with code generation and refactoring, technical investigation, automated tests and documentation. [Product decisions](docs/PRODUCT.md) · [Engineering case study](docs/CASE-STUDY.md)

For **0.3.1**, I set the acceptance target around the first usable point a participant could read. The AI coding agents profiled and changed the client, investigated incorrect local-model answers, and prepared checks and documentation. Automated tools recorded timings, compared transcripts and exercised the packaged application. This personal project demonstrates product management, AI-assisted development, speech recognition, API integration, process automation, QA and performance troubleshooting.

The 0.3.1 client entered the provider **24 ms** after final recognition on the direct question, down from **415 ms** in the paired test. The final executable took 21 ms for this step. That run displayed the first correct point after 7.16 s from the end of speech. All 21 paired final transcripts matched and 384 automated tests plus seven subtests passed. [Test design, cloud sample size and limits](docs/PERFORMANCE-031.md)

Uzbek uses a manual speech profile. Spontaneous multi-speaker use and performance on another laptop remain open. Public materials use original project documentation and synthetic examples. The Windows binary remains local while redistribution rights for bundled native dependencies, including FFmpeg codecs, are unresolved. [Screenshot walkthrough](assets/demo/conversion-walkthrough.md)
