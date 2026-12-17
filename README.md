# VOICE FACEBOOK TEXT (VFT)

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

> MAXIMUM INTERNAL INTELLIGENCE.  
> MINIMUM EXTERNAL COMPLEXITY.  
> JUST PRESS PLAY AND LISTEN.

VFT is a proposal for a free, open-source, multilingual reader. The goal is to let people listen to a single Facebook post, a website article, selected text or video subtitles using natural-sounding offline neural voices. This repository contains documentation only. All features and packages are planned. No software is available yet.

[Română](README.ro.md) · [Deutsch](README.de.md)

## What pressing Play should do

On a compatible post, **Play** would read the author’s text and stop at the end of that post. It would skip menus, reactions, comments and neighboring posts. If the reader cannot identify the correct text, the user could select the passage directly. For video, narration would follow the playback clock.

The proposed desktop and Android browsers and the Chrome, Edge and Firefox extensions would share the same reading rules. A Voice Manager would offer one-click voice installation. Language detection would suggest a voice for Romanian, German or English, with a manual override. Once installed, voices would run locally. Loading online content and downloading voices would still require connectivity.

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
