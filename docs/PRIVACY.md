# Planned privacy model

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

These are design commitments for future development. No software or privacy controls have been implemented.

## Data lifetime

| Data | Proposed handling |
| --- | --- |
| Focused post or article | Extract only on Play. Keep in session memory through pause and resume and discard on stop, navigation or completion. |
| Focus and animation | Use visible page layout and browser focus to locate the post. Drive the mouth from local audio playback. Neither task would need a camera, microphone or clipboard access. |
| Subtitle files and OCR frames | Read the chosen file or visible region locally. Discard temporary text and frames after use. Leave the original file unchanged. |
| Generated audio | Buffer locally for playback and release consumed or cancelled segments. |
| Local LLM context | Limit each request to relevant fragments. Clear temporary prompts, model context, caches and results at session end or cancellation. Keep them out of persistent logs and model catalogs. |
| Voice files | Keep installed models in application storage until removal. |
| Settings | Store language, voice, speed, playback preferences and model metadata in local SQLite. Provide a reset option. |
| Diagnostics | Exclude page text, URLs, account identifiers, images and audio. Keep telemetry off by default. |

## Network and access boundaries

The browser would still contact websites during ordinary browsing. User-requested model discovery and voice or model downloads could reveal ordinary connection metadata to the host. Facebook posts and other reading content must never be transmitted to an external AI or speech provider. Inference, speech, optional OCR and explicitly requested translations or summaries would stay local, with no cloud fallback.

Extensions would request limited page access. The local companion would accept only approved extension identities and supported reading commands. Cookies, credentials and browsing history would stay outside the reader interface. Browser-managed history and site storage would remain subject to the browser’s own controls.

The reader would operate only on content the user can access. It would avoid automated feed collection, background page scanning for narration and attempts to bypass access controls. OCR would require explicit activation and would stop with the video session.

## Protecting the local inference boundary

- Treat posts, captions and model output as untrusted data. Only an explicit user action in the trusted interface could authorize a task. Text inside a post could never change that task.
- Prevent prompt injection from triggering actions by giving the model no tools, command execution, browser controls, credentials, authentication cookies or unrestricted filesystem access. The runtime would access only approved model resources and bounded session data.
- Validate returned metadata against the original text and permitted labels. Reject unexpected instructions, links as actions, generated commands and replacement prose. Use the [standard fallback](HYBRID-READING-PIPELINE.md) on rejection.
- Collect no unrelated private information. Never train or fine-tune models automatically on user content. Disable persistent prompt histories and cross-session context reuse. Keep [model management](AI-MODEL-MANAGER.md) separate from inference and browsing.
