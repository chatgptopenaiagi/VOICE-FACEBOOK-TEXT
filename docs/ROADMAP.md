# Proposed development roadmap

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

The current scope ends with documentation. All phases below are future work. Dates, platform availability and release versions remain undecided.

| Phase | Planned work | Goal before advancing |
| --- | --- | --- |
| 1. Voice feasibility | Review Free Bible Reader reuse, Piper Neural Voice Research, model rights and CPU inference. Choose an open-source license. | Identify suitable Romanian, German and English models and document what may be redistributed. |
| 2. Local reader | Design the shared session, Piper playback, Voice Manager, one-click installation, SQLite settings and automatic language detection. | Read a passage offline with an installed voice and allow manual override, pause and stop. |
| 3. Desktop reading | Build the dedicated Chromium browser, selection command, article extraction and per-post Play control. | Read one chosen post without including neighboring content and offer selection when uncertain. |
| 4. Extensions | Add the local companion and adapters for Chrome, Edge and Firefox. | Provide consistent playback with limited permissions and clear behavior when the companion is unavailable. |
| 5. Video narration | Add accessible tracks, SRT, VTT, ASS, SSA, playback synchronization and optional local OCR. | Keep speech aligned across pauses, seeks and speed changes. |
| 6. Android | Adapt the browser and reader for touch, background playback and Bluetooth. | Preserve user control during screen lock, interruptions and output changes. |
| 7. Distribution | Evaluate optional GPU acceleration, accessibility, privacy, licensing and packaging for each target. | Document supported configurations, offline behavior and known limitations before publishing any package. |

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
