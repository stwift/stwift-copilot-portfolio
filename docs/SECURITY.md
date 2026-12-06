# Consent and data boundaries

| Action | Data crossing the boundary | User control |
|---|---|---|
| Capture or calibrate a device | Selected microphone or Windows playback audio enters a local process. Calibration measures levels. | Select the source and explicitly start capture or measurement in a visible window. Pause or stop ends capture. |
| Generate locally | The selected local Ollama service receives the question, recent context and relevant local excerpts. | Select local generation. Ollama also has its own settings and logs. |
| Generate in the cloud | The selected provider can receive the question, recent turns and approved document excerpts. | Enable cloud processing for the session. A separate permission covers the optional paid API. New library entries are private by default. |
| Search public sources | The search provider receives a public query. The application keeps conversation history and personal documents out of its search request. | Web search has its own permission. A user-entered public query requires confirmation. Citation links open on user action. |
| Save or export | An explicitly saved session report can retain selected material. Export writes readable text to the chosen location. | Reports and exports are user actions. Full audio and transcripts are not written to disk by default. |

## Local storage and revocation

The application protects document contents, titles and permissions with Windows DPAPI under the current Windows user. SQLite still exposes structural metadata such as file size. Imported content remains untrusted. The local index locates excerpts, and cloud eligibility is checked before sending them. Revocation takes effect for future requests. Data already delivered to a provider remains subject to that provider’s handling.

Redaction covers known patterns and has practical limits. In testing it obscured a legitimate term in public Python documentation. The team checked the corrected outgoing excerpt with local transport and kept cloud-answer quality open. A separate staged conversation confirmed that an approved test note reached the answer context while a closed note stayed private. [Acceptance evidence](QA.md)

## Public demonstration

The two screenshots show the application in an isolated profile with fabricated material. Public artifacts contain original explanatory documents, an architecture diagram and those screenshots. The 0.3.0 distribution audit blocked public release of the Windows package. Its FFmpeg build includes x264 and x265, and rights for the complete native bundle have yet to be established. [View the demo](../assets/demo/conversion-walkthrough.md)
