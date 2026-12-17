# Planned voice engine

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

Piper is the proposed offline neural speech engine. CPU inference would be the baseline. Optional GPU acceleration would depend on device support and measured benefits for latency, power use and memory. A failed acceleration attempt would return to CPU inference.

## Voice selection

| Language | Candidates for evaluation |
| --- | --- |
| Romanian | Mihai, Raluca |
| German | Thorsten |
| English | To be selected |

These are research candidates. Model availability, attribution, compatibility and redistribution rights remain to be established for each voice.

Pressing the pupil would trigger local language detection on the extracted text. For short passages, the detector would also consider the post or caption language hint, then the browser language if needed. The reader would automatically choose the matching default voice and start the first sentence while preparing the rest.

The goal is to include a licensed offline voice for every supported language so first use requires no configuration. Model redistribution rights remain an open dependency. If a preferred voice is missing, the reader would fall back to the same language’s bundled voice. If neither is available, the eye would indicate the unavailable language and return to Ready.

## From language hints to speech

The proposed [Piper runtime](https://github.com/OHF-Voice/piper1-gpl) would work independently of Qwen. The [hybrid pipeline](HYBRID-READING-PIPELINE.md) could supply validated language spans and pronunciation hints for mixed-language text. The voice selector would resolve each recommendation against installed voices and preferences. If assistance fails, ordinary detection and playback would continue.

Pronunciation rules would work on a temporary speech representation. For an abbreviation, number, date or currency, a hint could choose a supported reading of the exact source token. Ambiguous tokens would retain a literal reading. No generated sentence could replace the original. Voice changes would preserve source order and playback timing would drive the mouth across language changes.

The audio queue would have priority over model inference. Under resource pressure the reader would skip optional analysis before risking audio interruptions. The [AI Model Manager](AI-MODEL-MANAGER.md) would manage language models separately from voices.

## Optional one-click installation of additional voices

1. The integrated Voice Manager would display language, voice name, download size, source and license information for eligible models.
2. One **Install** action would download the selected model and matching configuration into temporary storage. A local import option would support offline transfer.
3. The manager would check file integrity against trusted catalog metadata and confirm compatibility before activating the model. An interrupted update would leave the previous version available.
4. SQLite would record the installed version and user preferences. Removing an optional voice would restore the bundled default for that language.

## Speech and reuse

The engine would split prose at sentence boundaries, normalize text for the chosen language and synthesize a short segment ahead of playback. Subtitle segments would retain their timing information. Stop or seek would invalidate pending work.

Future work would evaluate **Free Bible Reader** for reusable offline playback, voice management and Android audio components. **Piper Neural Voice Research** would inform model selection, pronunciation review and CPU/GPU comparisons. Any reuse would require a compatibility and licensing review. VFT would keep book-specific data and reader navigation outside the speech interface. No integration has been performed.
