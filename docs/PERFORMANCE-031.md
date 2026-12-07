# Where the delay went in STWIFT Copilot 0.3.1

On one Windows 11 laptop with a Ryzen 7 8845HS and RTX 4060 Laptop GPU, the client sent a finished direct question to its provider a median **24 ms** after final speech recognition. The previous version took **415 ms**. A check of the final 0.3.1 executable measured **21 ms**.

## A clock that starts when the speaker stops

The team replayed the same two synthetic English questions with local GPU speech recognition and the same subscription model. One asked for the difference between latency and throughput. The other asked what Windows loopback recording captures according to the official documentation. Each route ran twice on 0.3.0 and twice on the optimized 0.3.1 candidate. One further run of each question checked the final 0.3.1 executable, after an adjustment to the local Ollama prompt. Together the **10 conversations used 15 subscription requests**, counting searches and answer generation separately.

| Milestone | 0.3.0 median, two runs | 0.3.1 candidate median, two runs | 0.3.1 final, one run |
|---|---:|---:|---:|
| Final recognition to provider entry, direct question | 415 ms | 24 ms | 21 ms |
| End of speech to first visible status, direct question | 1.53 s | 0.86 s | 0.87 s |
| End of speech to first correct point, direct question | 5.41 s | 3.61 s | 7.16 s |
| End of speech to actionable preliminary guidance, documentation question | 1.52 s | 0.89 s | 0.88 s |
| End of speech to an excerpt answering the question | 14.11 s | 12.45 s | 10.56 s |
| End of speech to a generated statement citing that source | 17.68 s | 15.54 s | 13.43 s |

The final direct-question run spent 2.36 s waiting for HTTP headers and a further 3.35 s from the first response event until text arrived. The client-side improvement was repeatable. End-to-end performance still varied with the external service. Two repetitions per route and build cannot establish a production percentile. The documentation checks used a clickable page from [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording).

## Preserving the spoken question

The client can begin a final decode during the pause after a short utterance. It reuses the result only if the complete audio buffer matches after end-of-speech confirmation. A recognized complete question also gets credit for the silence already measured by the detector.

All **21 paired final transcripts** matched between the builds. Median delay from the last active detector frame to final recognition fell by 223 ms for RU/EN with Large-v3-turbo and 258 ms for UZ with UniVoice. The upper tail did not uniformly improve. RU/EN p95 rose by 14 ms, and three long RU/EN utterances showed no median gain.

The detector produced a segment for 36/36 attenuated recordings and 36/36 background-added variants of the same recordings. It produced zero finals on 20 environmental sounds and six synthetic noise controls. These counts measure detection. Transcript quality in the paired run had word error rates of 11.50% EN, 9.32% RU and 22.88% UZ.

## What still failed

With Qwen3.5:4b on the GPU, the final executable completed **253 synthetic questions in 20 min 4 s** with zero transport or UI callback errors. The fixed scorer accepted the core conclusion in 222 answers and all content checks in 128. Verbal percentage-point calculations and misleading caveats remained failure modes. The release retained the previous local prompt after a candidate introduced additional numerical and FIFO-order errors.

The final automated suite passed **384 tests and seven subtests**. Controlled network failures, local model runs and live subscription measurements were recorded separately. This release did not measure the acoustic delay of a physical microphone, a real multi-participant call or cloud latency across languages and account models.

[0.3.0 detector and endurance tests](QA.md) · [Product ownership](PRODUCT.md)
