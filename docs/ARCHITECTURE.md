# Architecture

![Consent, local speech processing, document retrieval and answer generation](../assets/diagrams/data-flow.svg)

## Device capture and transcription

The Tk application starts an audio child process after the user selects and authorizes a source. Microphone audio and Windows render loopback have distinct identities. Each stream maintains its own detector state and calibration. Bounded gain on the detector input helps identify faint speech. The recognizer receives the original samples for that segment. The local recognizer returns text to the session window. During calibration only levels are measured.

Separating capture from the main thread lets the interface remain responsive while the recognizer works. Session shutdown can terminate a child blocked in a native device call. A typed question enters the session directly, so the document and answer workflow is usable with capture off.

## Context and sources

The session collects the current question and recent turns. The local library retrieves relevant document excerpts. A user can edit a note or revoke permission for future cloud use. The response engine checks eligibility when constructing the outgoing context. An approved local document can establish a project-specific fact, while a public citation can establish the behavior of a Windows feature. The interface preserves the distinction between these sources.

When a question needs external evidence, the application can first display a preliminary local hint. Search has its own permission and public query. The generation provider then receives the permitted context and available evidence. Streamed updates belong to a particular request, so a late response from an older request cannot replace the current suggestion.

## Implementation

| Function | Technology in the 0.3.0 release |
|---|---|
| Desktop shell and process lifecycle | Python 3.13, Tk, child processes, PyInstaller Windows package |
| Capture and recognition | PyAudioWPatch, WASAPI loopback, Silero VAD, faster-whisper |
| Knowledge and persistence | Local SQLite library, lexical excerpt retrieval, Windows DPAPI |
| Response providers | ChatGPT subscription, local Ollama, optional OpenAI API |

[Product requirements](PRODUCT.md) · [Permission and storage boundaries](SECURITY.md) · [Release checks](QA.md)
