# One button, two reading paths

**Concept and architecture — pre-development**

Pressing the pupil would start the same reading session on either path. A clear post would go straight to speech, even if a large language model (LLM) were installed. Only a specific unresolved question about the current post could trigger local analysis during normal reading.

```mermaid
flowchart TD
    Eye[Floating eye] --> Focus[Detect the focused post]
    Focus --> Check{Ambiguous boundary or language?}
    Check -->|No| Extract[Deterministic text extraction]
    Extract --> Language[Automatic language detection]
    Language --> Voice[Select an installed voice]
    Check -->|Yes| Ready{Local model ready and within budget?}
    Ready -->|Yes| Model[Local analysis with Qwen3-4B]
    Model --> Validate{Valid source boundaries and language metadata?}
    Validate -->|Yes| Source[Read original spans with validated metadata]
    Source --> Voice
    Ready -->|No| Fallback{Safe original passage available?}
    Validate -->|No or timeout| Fallback
    Fallback -->|Yes| Extract
    Fallback -->|No| Retry[Return to ready and suggest centering one post]
    Voice --> Piper[Piper neural TTS]
    Piper --> Audio[Audio playback]
    Audio --> Mouth[Synchronized mouth animation]
```

## Fast path

The [browser adapter](BROWSER-INTEGRATION.md) would identify one visible post and keep an ordered, temporary snapshot of its text blocks. Structural rules would separate the author’s text from controls and comments. A lightweight detector would use local text and language hints. A clear result would bypass model loading, inference and network access. The first sentence could reach [Piper](VOICE-ENGINE.md) while later sentences are being prepared.

## Intelligent path

1. **Identify the ambiguity.** Examples include a label adjacent to a post body, a possible comment boundary or conflicting language hints. If the intended post itself cannot be safely isolated, ask the listener to center one post. Never send an entire feed to the model.
2. **Limit the question.** Give the [local engine](LOCAL-LLM-INTELLIGENCE.md) only the necessary candidate blocks, their temporary identifiers and permitted labels. The active session keeps the original text.
3. **Validate the answer.** Accept only known block identifiers, ordered non-overlapping spans within the snapshot, permitted role and language labels, and supported speech hints. Reject answers that drop confirmed author text, include known controls or comments, contradict structural evidence or supply replacement prose.
4. **Read from the snapshot.** Resolve approved spans back to the original characters in source order. The voice selector maps language hints to installed voices. The mouth follows audio actually played, including pauses and silence.

For example, a post might say “Ne vedem luni. See you there!” above a separate “Reply” control. A clear language switch would need no LLM. If the boundary were ambiguous, the model could label the two sentences and the control. A quoted word “Reply” inside the author’s sentence would still be spoken. A keyword alone cannot justify removal.

## When assistance fails

Missing, disabled, busy, slow or uncertain models would all lead to the same decision. Use the deterministic passage if its boundaries are safe. If only language is uncertain, use the standard local language fallback. If the post boundary remains unsafe, keep the eye ready for another press. Never substitute a neighboring post or wait indefinitely.

Allow at most one bounded analysis attempt per ambiguous passage. A fallback would go directly to standard reading. Navigation or session replacement would cancel pending work. Ignore late responses and never switch the passage mid-sentence. Pause and resume would retain the same passage and position.

Translation and summarization would require separate explicit requests. Ordinary Play would always mean reading the original.
