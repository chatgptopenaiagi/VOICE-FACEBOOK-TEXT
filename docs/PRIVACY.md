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
| Voice files | Keep installed models in application storage until removal. |
| Settings | Store language, voice, speed, playback preferences and model metadata in local SQLite. Provide a reset option. |
| Diagnostics | Exclude page text, URLs, account identifiers, images and audio. Keep telemetry off by default. |

## Network and access boundaries

The browser would still contact websites during ordinary browsing. A user-requested voice download would contact the model host and reveal normal connection metadata. Neither operation would require sending reading content to a speech provider. Installed voices, language detection and optional OCR would run locally without a cloud fallback.

Extensions would request limited page access. The local companion would accept only approved extension identities and supported reading commands. Cookies, credentials and browsing history would stay outside the reader interface. Browser-managed history and site storage would remain subject to the browser’s own controls.

The reader would operate only on content the user can access. It would avoid automated feed collection, background page scanning for narration and attempts to bypass access controls. OCR would require explicit activation and would stop with the video session.
