# Proposed future repository structure

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

This tree is a planning sketch. The repository currently contains only the three README files and Markdown documentation under `docs/`. All implementation paths below are proposals.

```text
VOICE-FACEBOOK-TEXT/
├── README.md
├── README.ro.md
├── README.de.md
├── docs/
├── apps/
│   ├── desktop/
│   ├── android/
│   └── companion/
├── extensions/
│   ├── shared/
│   ├── chromium/
│   └── firefox/
├── src/
│   ├── sessions/
│   ├── extraction/
│   │   ├── facebook/
│   │   ├── articles/
│   │   └── selection/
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
- `extensions/` would separate shared controls and messaging from browser-specific permissions.
- `src/` would hold the reusable reading pipeline. Extraction would supply text, subtitle adapters would supply timed cues, and sessions would coordinate speech and audio. Storage would own SQLite preferences.
- `bindings/python/` would expose the reusable engine to Python consumers. `resources/translations/` would hold interface translations independently of voice models.
- `tests/` would eventually hold synthetic examples and checks for extraction, timing, playback and privacy. `packaging/` would hold future distribution definitions.

Downloaded models, user databases, private browsing data and signing keys would remain outside the repository.
