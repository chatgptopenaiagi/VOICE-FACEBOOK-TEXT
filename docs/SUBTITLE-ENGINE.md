# Planned subtitle engine

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

The proposed engine would narrate a chosen subtitle track while following the video player’s clock. It would require access to playback timing for synchronized mode.

```mermaid
flowchart LR
    A[Accessible caption track] --> D[Timed text cues]
    B[SRT, VTT, ASS or SSA file] --> D
    C[Optional visible subtitle OCR] --> D
    D --> E[Cue scheduler]
    F[Video clock and playback events] --> E
    E --> G[Local speech queue]
    G --> H[Audio output]
```

## Input boundaries

- **Player captions** would supply text and timing from an accessible track selected by the user.
- **SRT and WebVTT (VTT)** adapters would preserve cue timing and readable line order while removing display markup.
- **ASS and SSA** adapters would extract dialogue and timing, omit drawing commands and styling, and preserve meaningful line breaks.
- **Optional OCR** would process a user-approved visible caption region locally when text tracks are unavailable. It would merge repeated frames, skip uncertain readings and estimate cue times from the video clock. Timing would be approximate.

Each adapter would return a start time, end time, spoken text and optional language hint. Invalid time ranges and empty cues would be skipped. The user could adjust a local file’s time offset to align it with the player.

## Synchronization policy

The scheduler would prepare a short window of upcoming cues and release audio at each start time. It would use the player’s current position to correct drift. Duplicate cues would be suppressed, and simultaneous dialogue would be read in source order when time permits.

| Player event | Planned response |
| --- | --- |
| Pause or buffering | Suspend narration and hold the current cue. |
| Resume | Recheck player time and discard expired cues. |
| Seek or track change | Clear queued speech, cancel outstanding synthesis and locate the new active cue. |
| Playback speed change | Recalculate available speaking time for upcoming cues. |
| End or stop | Release audio, cue text and any OCR buffers. |

If a line cannot fit at a comfortable speed, the initial policy would favor synchronization by ending late speech at the next cue boundary. This may shorten dialogue. Listening trials would guide the final policy.
