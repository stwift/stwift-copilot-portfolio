# Windows conversation overlay · 0.4.0

[English overview](../README.md) · [Описание на русском](../README.ru.md)

When a participant looks at the person speaking, the full session window can cover the call. The floating window puts a short suggestion beside it. Both views consume the same session events. Switching views keeps the current question and avoids another speech recognizer or model request.

## Controls

![Light theme showing the training question and a citation supplied by the local fixture](../assets/screenshots/overlay040-light.png)

Drag the header or resize the lower-right corner. The settings control background opacity, pinning and click-through. Windows backdrop support depends on the desktop configuration. A plain background is available when the system disables transparency. With the overlay open and Windows shortcuts registered, **Ctrl+Alt+O** restores mouse control, **Ctrl+Alt+P** pauses capture and cancels the answer, and **Ctrl+Alt+S** ends the session. The shortcuts are configurable.

![Collapsed status indicator with controls still available](../assets/screenshots/overlay040-indicator.png)

The three images show the actual window from the Windows executable on a 1920 × 1200 display at 125% scaling. A controlled backdrop fills the window area. The question, reply and Microsoft Learn source card were supplied by a local fixture. Capture was off and there was no live web lookup or ChatGPT generation for these images.

## Time until a correct point was visible

The same executable processed 30 direct questions and 30 reference questions per view. The timer started when a synthetic final transcript entered the application queue. The test checked the displayed viewport for a complete expected point. The session logic and Tk interface were real. A local fixture supplied all streamed replies and search results with no network access.

| Case | Regular window, median / p95 | Translucent overlay, median / p95 | Added median / p95 |
|---|---:|---:|---:|
| Direct question | 76.8 / 132.0 ms | 111.7 / 167.7 ms | +34.8 / +35.7 ms |
| Reference question | 187.8 / 232.9 ms | 225.6 / 229.5 ms | +37.9 / −3.5 ms |

Both cases met the preset overlay overhead target of at most 50 ms by median and 100 ms at p95 under those conditions. The compact window also showed the complete point in all 60 trials at 125% scaling. Windows transparency effects were disabled on this machine, so the Acrylic fallback was exercised. The timing of active Acrylic blur on another configuration remains unmeasured.

Across the regular window, compact window, opaque overlay, translucent overlay and requested Acrylic mode, all **300 of 300** trials showed the correct point. A separate run displayed **30 of 30** while an isolated Edge instance rendered a local animation.

A second test started from two synthetic spoken questions and used real speech detection and Large-v3-turbo on the GPU. Each recording was repeated three times in each of two views. All **12 of 12** trials completed in 0.4.0. With the translucent overlay, the median time from the last active audio sample to a visible correct point was **919 ms** for the direct question and **1,032 ms** for the reference question. Each of those medians has three observations. The answer and search still came from the fixed local test transport. A Discord call, physical audio capture, a live search provider and a second physical monitor remain untested in this series.

## Speech regression

The Windows test laptop used a Ryzen 7 8845HS, RTX 4060 Laptop GPU and 32 GB RAM. Public recordings were fed through the same paced 40 ms audio blocks on each version. The check compared final transcripts with 0.3.1 and word errors against reference text.

| Language | Local recognition model | Recordings | Word error rate in 0.4.0 |
|---|---|---:|---:|
| Russian | Large-v3-turbo | 7 | 9.32% |
| English | Large-v3-turbo | 7 | 11.50% |
| Uzbek | UniVoice, Uzbek selected | 7 | 22.88% |

All 21 paired transcripts matched the previous build. The speech detector also found a final segment on 36 of 36 quiet inputs at reduced amplitude. The 20 environmental and six synthetic noise-only recordings produced zero final segments. The automated suite passed 414 tests plus seven subtests. These rates describe the tested recordings. Human speech on a live Discord call remains a separate acceptance step.

## Demonstration

1. Start the separate 0.4.0 build with physical capture and cloud access off. Select a synthetic example that both participants can inspect.
2. Open the overlay next to the call window. Show the current question, suggestion, collapsible sections and active-source indicators. Change the background setting and restore controls after enabling click-through.
3. Pause, review the numeric diagnostics and end the session. The speaker or presenter still decides whether a suggestion is both correct and useful.

No new application calls to ChatGPT were allowed for this release exercise. The earlier measured subscription runs covered two fixed questions and belong to 0.3.1. [Subscription benchmark and sample sizes](PERFORMANCE-031.md)
