# Proposed architecture

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

Every component below is planned. The user should be able to start a reading session with one action. The software would choose the content boundary, language, installed voice and audio route locally.

## Proposed data flow

```mermaid
flowchart TD
    A[Desktop browser] --> D[Browser adapter]
    B[Android browser] --> D
    C[Browser extension] --> D
    D --> E[Post, article or selection]
    D --> F[Subtitle cues and media clock]
    G[User-selected subtitle file] --> F
    H[Optional local OCR] --> F
    E --> I[Reading session]
    F --> I
    I --> J[Language and voice selection]
    K[(SQLite preferences)] --> J
    L[Voice Manager] --> M[(Installed models)]
    M --> N[Local Piper synthesis]
    J --> N
    N --> O[Audio queue]
    I -->|Pause, seek or stop| O
    O --> P[System audio or Bluetooth]
```

## Component boundaries

| Planned component | Responsibility and handoff |
| --- | --- |
| Browser adapter | Resolve a user action to one visible content item or media player. Keep page access and site-specific rules inside the client. |
| Content extraction | Return ordered text blocks with optional language hints. Keep page markup, cookies and account state out of speech requests. |
| Subtitle engine | Convert an authorized track, local file or visible caption region into timed text. Pass clock changes to the session. |
| Reading session | Own playback state, assign a session identifier and queue sentences or timed cues. Cancel obsolete audio when the source changes. |
| Voice engine | Choose an installed model and synthesize short audio segments on the device. Return audio and duration to the queue. |
| Platform audio | Handle playback controls, interruptions and output routing. Report completion or interruption to the session. |
| Local storage | Keep preferences and model metadata in SQLite. Store voice files separately and keep reading content in memory. |

## Deployment boundaries

Dedicated browsers would call the local reading engine through a private application interface. Extensions would use a permission-limited local bridge to a proposed companion process. The bridge would accept reading requests and playback commands from approved clients only. If the companion is missing, the extension would explain how to enable local speech and leave the page usable.

The session would permit one active narration at a time. Starting a new item would cancel pending synthesis and discard late audio from earlier sessions. A missing voice would pause the request and offer an installed alternative or the Voice Manager.

New website adapters, subtitle formats and synthesis backends would each use the same narrow handoffs. This would let a future site change stay within its adapter and keep the speech engine independent of page layout.

See [browser integration](BROWSER-INTEGRATION.md), [subtitle timing](SUBTITLE-ENGINE.md), [voice management](VOICE-ENGINE.md) and [privacy](PRIVACY.md).
