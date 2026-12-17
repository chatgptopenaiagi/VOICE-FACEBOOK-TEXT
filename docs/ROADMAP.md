# Proposed development roadmap

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

**ONE BUTTON. JUST LISTEN.** The current scope ends with the [mascot concept](assets/vft-banner.png) and documentation. All phases below are future work. Dates, platform availability and release versions remain undecided.

| Phase | Planned work | Goal before advancing |
| --- | --- | --- |
| 1. Voice feasibility | Review Free Bible Reader reuse, Piper Neural Voice Research, model rights and CPU inference. Choose an open-source license. | Identify a redistributable default voice for each of Romanian, German and English so first use requires no setup. |
| 2. Local reader | Plan automatic language detection, Piper voice selection, sentence playback, SQLite preferences and the optional Voice Manager. | Start speaking the first sentence locally without asking the listener to choose a language or voice. |
| 3. Desktop companion | Add the floating eye to the dedicated Chromium browser. Resolve the focused Facebook post or article and isolate its text. | One press starts speech, the next pauses and the third resumes the same passage. The mouth follows audible speech and rests during silence. |
| 4. Extensions | Adapt the eye and local speech connection for Chrome, Edge and Firefox. | Keep one accessible button in reach while scrolling. Handle ambiguous focus without reading the wrong post or asking for text selection. |
| 5. Video narration | Add accessible tracks, SRT, VTT, ASS, SSA, playback synchronization and optional local OCR. | Keep speech aligned across pauses, seeks and speed changes. |
| 6. Android | Adapt the floating eye for touch, background playback and Bluetooth. | Keep the eye and system playback state in sync through screen lock, interruptions and output changes. |
| 7. Optional local intelligence | Evaluate [Qwen3-4B and replacement models](LOCAL-LLM-INTELLIGENCE.md) through the [hybrid pipeline](HYBRID-READING-PIPELINE.md) and [AI Model Manager](AI-MODEL-MANAGER.md). | Verify that clear posts bypass the model, uncertain answers cannot rewrite content and missing models leave the standard reader usable. |
| 8. Performance research | Compare Piper alone, lightweight detection, Qwen on CPU or GPU and a smaller mobile model. Include concurrent speech, long sessions and Android battery use. | Publish measured latency, resource use and accuracy with reproducible conditions. All benchmarks are currently planned and unverified. |
| 9. Distribution | Evaluate optional GPU acceleration, accessibility, privacy, licensing and packaging for each target. | Document supported configurations, offline behavior and known limitations before publishing any package. |

Optional intelligence research would proceed independently of the standard reader. Ordinary playback on desktop and mobile would require no LLM installation.

## Proposed distribution targets

| Target | Intended package |
| --- | --- |
| Windows | EXE installer and portable ZIP |
| Android | APK |
| Linux | DEB and TAR.GZ archive |
| Python integrations | WHL for access to the reusable reading engine |
| Chrome and Edge | Chromium extension |
| Firefox | Firefox extension |

The extension distribution plan would also explain how to obtain the local speech companion. No packages or releases are available.
