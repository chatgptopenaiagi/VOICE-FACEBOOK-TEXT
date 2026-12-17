# Proposed architecture

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

**ONE SINGLE BUTTON — AUTOMATIC DETECTION — PLAY.**

Every component below is planned. The [floating blue eye](assets/vft-banner.png) would remain accessible inside the browser as the page scrolls. Its pupil would be the sole playback button. One press would start local detection and narration without text selection, clipboard access, configuration or a confirmation screen.

## Three layers, one visible control

**MAXIMUM INTERNAL INTELLIGENCE. MINIMUM EXTERNAL COMPLEXITY.**

| Layer | Planned responsibility |
| --- | --- |
| **THE BRAIN — QWEN** | Optional local context analysis, ambiguity resolution and multilingual assistance. Qwen3-4B is the first candidate behind a replaceable interface. |
| **THE VOICE — PIPER** | Offline neural synthesis, pronunciation and multilingual narration of the original text. |
| **THE FACE — FLOATING BLUE EYE** | The original visual companion, single playback button and speech-synchronized mouth. |

**CODEX — THE DEVELOPMENT ENGINEER** would assist with future construction, integration, optimization and verification under human direction. Codex has no role in the deployed reading session and would receive no posts.

**ONE BUTTON. JUST LISTEN.** The [hybrid reading pipeline](HYBRID-READING-PIPELINE.md) would keep clear posts on the fast path. Ambiguous passages could use [local intelligence](LOCAL-LLM-INTELLIGENCE.md) when available. Both paths would play the same underlying source text.

## One button, three actions

| Current state | Pressing the pupil would… | Mascot feedback |
| --- | --- | --- |
| Ready | Identify the focused post, extract its text, detect the language, choose the matching neural voice and start the first sentence immediately. | The Play symbol changes to Pause. The mouth starts moving with audible speech. |
| Playing | Pause the audio and retain the current position. | The mouth rests and the pupil offers Resume. |
| Paused | Resume the same audio at the saved position without inspecting the page again. | The mouth follows the resumed speech. |

Finishing a post or leaving the page would return the eye to Ready. Scrolling alone would never start another post. If no single post is clear, the eye would stay ready and briefly suggest bringing one into view.

## Proposed data flow

```mermaid
flowchart TD
    A[Floating eye] -->|Play| D[Browser focus detection]
    A -->|Pause or resume| I[Reading session]
    D --> E[Identify source blocks]
    D --> F[Subtitle cues and media clock]
    G[User-selected subtitle file] --> F
    H[Optional local OCR] --> F
    E -->|Clear| I
    E -->|Ambiguous| R[Optional local analysis]
    R --> S[Validate against original blocks]
    S -->|Safe original spans| I
    S -->|Unresolved| T[Standard fallback or return to ready]
    F --> I
    I --> J[Detect language and choose voice]
    K[(SQLite preferences)] --> J
    L[Voice Manager] --> M[(Installed voices)]
    U[AI Model Manager] --> V[(Optional local LLM)]
    V --> R
    M --> N[Local Piper synthesis]
    J --> N
    N --> O[Audio queue]
    I -->|Pause, seek or stop| O
    O --> P[System audio or Bluetooth]
    P -->|Playback timing| Q[Mouth animation]
```

## Component boundaries

| Planned component | Responsibility and handoff |
| --- | --- |
| Browser companion | Keep one accessible control visible. Show the next action in the pupil and synchronize the mouth with local playback. |
| Browser adapter | Resolve the initial press to one visible content item or media player. Keep page access and site-specific rules inside the client. |
| Content extraction | Return ordered text blocks with optional language hints. Keep page markup, cookies and account state out of speech requests. |
| Local intelligence | Resolve a bounded ambiguity through a replaceable adapter. Validate metadata before the session uses it. Never feed generated prose into ordinary narration. |
| [AI Model Manager](AI-MODEL-MANAGER.md) | Manage optional models, integrity, local runtime compatibility and resource limits separately from Piper voices. |
| Subtitle engine | Convert an authorized track, local file or visible caption region into timed text. Pass clock changes to the session. |
| Reading session | Own playback state, assign a session identifier and queue sentences or timed cues. Cancel obsolete audio when the source changes. |
| Voice engine | Choose an installed model and synthesize short audio segments on the device. Return audio and duration to the queue. |
| Platform audio | Handle playback controls, interruptions and output routing. Report completion or interruption to the session. |
| Local storage | Keep preferences and model metadata in SQLite. Store voice files separately and keep reading content in memory. |

## Deployment boundaries

Dedicated browsers would call the local reading engine through a private application interface. Extensions would use a permission-limited local bridge to a proposed companion process. The bridge would accept reading requests and playback commands from approved clients only. If the companion is missing, the extension would explain how to enable local speech and leave the page usable.

The session would permit one active narration at a time. Each audio segment would carry a session identifier so cancelled speech could never restart the mouth animation. The engine would prepare the first sentence before processing the rest of the post. Each supported language would need a working default voice for setup-free playback.

New website adapters, subtitle formats and synthesis backends would each use the same narrow handoffs. This would let a future site change stay within its adapter and keep the speech engine independent of page layout.

See [browser integration](BROWSER-INTEGRATION.md), [subtitle timing](SUBTITLE-ENGINE.md), [voice management](VOICE-ENGINE.md) and [privacy](PRIVACY.md).
