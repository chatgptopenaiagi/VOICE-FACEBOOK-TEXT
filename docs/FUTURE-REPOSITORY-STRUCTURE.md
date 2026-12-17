# Proposed future repository structure

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

This tree is a planning sketch. The repository contains documentation, license text and the supplied banner artwork. All implementation paths below are proposals.

```text
VOICE-FACEBOOK-TEXT/
├── README.md
├── README.ro.md
├── README.de.md
├── docs/
│   └── assets/
│       └── vft-banner.png
├── apps/
│   ├── desktop/
│   ├── android/
│   └── companion/
├── extensions/
│   ├── shared/
│   ├── chromium/
│   └── firefox/
├── src/
│   ├── mascot/
│   ├── sessions/
│   ├── extraction/
│   │   ├── facebook/
│   │   ├── articles/
│   │   └── focus/
│   ├── intelligence/
│   │   ├── routing/
│   │   ├── validation/
│   │   ├── adapters/
│   │   │   └── llama-cpp/
│   │   └── model-manager/
│   ├── subtitles/
│   │   ├── formats/
│   │   ├── timing/
│   │   └── ocr/
│   ├── speech/
│   │   ├── language/
│   │   ├── piper/
│   │   └── voice-manager/
│   ├── audio/
│   └── storage/
├── bindings/
│   └── python/
├── resources/
│   └── translations/
├── tests/
└── packaging/
```

## Ownership

- `apps/` would own platform windows, browser lifecycle, Android media controls and the local companion.
- `extensions/` would separate the shared eye and messaging from browser-specific permissions.
- `src/mascot/` would map session state to the pupil action and playback timing to mouth movement. `src/extraction/focus/` would identify one visible post when Play is pressed.
- `src/intelligence/` would own [routing and validation](HYBRID-READING-PIPELINE.md). Runtime adapters would isolate llama.cpp and future alternatives. The [model manager](AI-MODEL-MANAGER.md) would handle local files and resource limits independently of voice installation.
- `src/` would hold the reusable reading pipeline. Extraction would supply text, subtitle adapters would supply timed cues, and sessions would coordinate speech and audio. Storage would own SQLite preferences.
- `bindings/python/` would expose the reusable engine to Python consumers. `resources/translations/` would hold interface translations independently of voice models.
- `tests/` would eventually hold synthetic examples and checks for extraction, timing, playback and privacy. `packaging/` would hold future distribution definitions.

Downloaded models, user databases, private browsing data and signing keys would remain outside the repository.
