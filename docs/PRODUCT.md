# Product decisions

A participant in a technical or customer conversation may need a fact from a previous turn or an approved project note while the other person is still speaking. STWIFT Copilot keeps evidence, transcript and suggested answer available in the desktop session. The participant decides when to capture and how to respond.

| Requirement | Design decision | Acceptance evidence |
|---|---|---|
| Recall what a follow-up refers to | Retain recent turns and retrieve supporting excerpts from the personal library. | In a two-channel synthetic conversation the answer context included two earlier turns and an approved note. The private control note stayed out. |
| Hear soft speakers on the target laptop | Calibrate the selected endpoint and maintain detector state per input. Set a 95% recording-level detection target and count false activations on background-only controls. | The selected detector covered 36/36 independent speech files and triggered on 0/20 natural background files. |
| Provide something useful during a search | Show a local preliminary hint and stream the subsequent provider answer. Measure time from the last voice frame to each visible milestone. | One spoken test with web search produced the local hint at 2.08 s and the first complete model bullet at 13.59 s. |
| Keep the user in charge of data and cost | Separate capture, cloud generation, web search and paid API permissions. Offer local recognition and Ollama. | A final-executable test generated three bullets through local Ollama. A subscription-build test used two searches and two generations within its authorized budget. |
| Support Russian, English and Uzbek | Compare word errors per language and make speech profiles selectable. | Large-v3-turbo performed best among the tested options for English and Russian. Uzbek users explicitly select UniVoice after automatic language routing failed acceptance. |

## Ownership

The product owner defined the scenarios, hardware and languages, privacy requirements, spending boundaries and release criteria. After inspecting missed utterances, the owner prioritized detector reliability and required both negative controls and independent recordings. ChatGPT, Codex and other AI agents supported implementation, refactoring, diagnosis, test automation and documentation. The owner used the evidence to accept specific behaviors and retain limits on public claims.

[Development case study](CASE-STUDY.md) · [QA results](QA.md) · [Screenshot walkthrough](../assets/demo/conversion-walkthrough.md)
