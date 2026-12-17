![VFT concept art. A floating blue eye with a Play button in its pupil reads a Romanian Facebook post aloud.](docs/assets/vft-banner.png)

# VOICE FACEBOOK TEXT (VFT)

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

> **ONE BUTTON. JUST LISTEN.**  
> ONE SINGLE BUTTON — AUTOMATIC DETECTION — PLAY.

VFT is a proposal for a free, open-source, multilingual reader for Facebook posts, web articles and video subtitles. The banner shows the proposed browser companion. This repository contains concept art and documentation only. All features and packages are planned.

[Română](README.ro.md) · [Deutsch](README.de.md)

## The floating blue eye

VFT’s original blue mascot would stay within reach as you scroll. **Its pupil is the Play button.** Its mouth would move in time with the voice.

1. **Press to play.** VFT would find the Facebook post in focus, extract the author’s text, detect its language, choose a matching offline neural voice and start reading immediately. It would skip menus, reactions, comments and neighboring posts.
2. **Press again to pause.** The voice and mouth would stop together.
3. **Press again to resume.** The same post would continue from where you paused, even if you scrolled.

For the “Bună dimineața!” post in the banner, one press would start a Romanian voice. No text selection, copying, pasting or setup would be required.

**Maximum internal intelligence. Minimum external complexity.** The desktop and Android browsers and the Chrome, Edge and Firefox extensions would share this interaction. Romanian, German and English are the first planned languages. An optional Voice Manager would offer additional voices.

## Design documents

| Document | Main question |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | How would the clients share a local reading pipeline? |
| [Browser integration](docs/BROWSER-INTEGRATION.md) | Which text belongs to the item the user chose? |
| [Subtitle engine](docs/SUBTITLE-ENGINE.md) | How would narration stay in sync with video? |
| [Voice engine](docs/VOICE-ENGINE.md) | How would VFT choose, install and run voices? |
| [Privacy](docs/PRIVACY.md) | Which data would be kept or sent over the network? |
| [Roadmap](docs/ROADMAP.md) | In what order would development proceed? |
| [Future repository structure](docs/FUTURE-REPOSITORY-STRUCTURE.md) | Where would each component belong? |

## Planned distribution

Windows EXE and portable ZIP, Android APK, Linux DEB and TAR.GZ, Python WHL, a Chromium extension for Chrome and Edge, and a Firefox extension.

VFT is an independent project. It is not affiliated with, endorsed by or sponsored by Meta or Facebook.
