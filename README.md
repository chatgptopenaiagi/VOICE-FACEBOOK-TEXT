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

## Optional local intelligence

The floating blue eye would remain the only playback control. Piper would provide the voice. Qwen3-4B is the first candidate for an optional local “brain” that could help distinguish a comment from a post or recognize a language switch. Clear posts would bypass the model. Standard reading would work without it.

Play would always read the author’s original words. Translation and summaries would require an explicit request. Posts would stay on the device during analysis. Codex would assist with development and verification outside the reading session. No model is bundled and no performance results are available.

## Design documents

| Document | Main question |
| --- | --- |
| [Architecture](docs/ARCHITECTURE.md) | How would the clients share a local reading pipeline? |
| [Hybrid reading pipeline](docs/HYBRID-READING-PIPELINE.md) | When would the reader ask for help and how would it preserve the source text? |
| [Local intelligence](docs/LOCAL-LLM-INTELLIGENCE.md) | Which model, hardware and benchmarks are proposed? |
| [AI Model Manager](docs/AI-MODEL-MANAGER.md) | How could users reuse or install optional models? |
| [Browser integration](docs/BROWSER-INTEGRATION.md) | Which text belongs to the item the user chose? |
| [Subtitle engine](docs/SUBTITLE-ENGINE.md) | How would narration stay in sync with video? |
| [Voice engine](docs/VOICE-ENGINE.md) | How would VFT choose, install and run voices? |
| [Privacy](docs/PRIVACY.md) | Which data would be kept or sent over the network? |
| [Roadmap](docs/ROADMAP.md) | In what order would development proceed? |
| [Future repository structure](docs/FUTURE-REPOSITORY-STRUCTURE.md) | Where would each component belong? |

## Planned distribution

Windows EXE and portable ZIP, Android APK, Linux DEB and TAR.GZ, Python WHL, a Chromium extension for Chrome and Edge, and a Firefox extension.

## Copyright, licensing and independence

> **© 2026 Mihai-Bogdan Simion**<br>
> Project founder and concept originator of VOICE FACEBOOK TEXT (VFT).<br>
> GitHub: [@chatgptopenaiagi](https://github.com/chatgptopenaiagi)<br>
> Developed with AI assistance from OpenAI ChatGPT and Codex.<br>
> Original documentation licensed under [CC BY-SA 4.0](LICENSE).

> FREE SOFTWARE FOR HUMANITY.  
> RECOGNITION FOR ITS CREATORS.  
> FREEDOM TO STUDY, IMPROVE AND SHARE.

The original documentation is licensed under [CC BY-SA 4.0](LICENSE) to the extent rights exist and can be licensed. See [copyright and attribution](COPYRIGHT.md). [GPL-3.0-or-later](docs/LICENSING-STRATEGY.md) is proposed for future software, subject to dependency compatibility review. Voice models and third-party components retain their own licenses.

Humans directed the concept and AI assisted with the documentation. The AI-generated banner and mascot artwork are outside the documentation license. Only legally applicable rights are reserved. See [AI attribution](docs/AI-ATTRIBUTION.md) and [intellectual property and history](docs/INTELLECTUAL-PROPERTY.md).

**VOICE FLOATING TEXT — VFT** is the proposed independent brand. VFT has no affiliation with, endorsement from or sponsorship by Meta Platforms, Facebook or other third parties. Their marks remain with their respective holders. See [trademarks](TRADEMARKS.md) and [third-party notices](THIRD_PARTY_NOTICES.md).
