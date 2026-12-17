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

An explicit voice choice would take priority. Otherwise, a local detector would consider the text and any language hint from the page or track. For short or ambiguous passages, the reader would retain the current language or use the saved default. Each language could have its own preferred voice and speed.

## One-click installation

1. The integrated Voice Manager would display language, voice name, download size, source and license information for eligible models.
2. One **Install** action would download the selected model and matching configuration into temporary storage. A local import option would support offline transfer.
3. The manager would check file integrity against trusted catalog metadata and confirm compatibility before activating the model. An interrupted update would leave the previous version available.
4. SQLite would record the installed version and user preferences. The manager would support removal and prompt for a replacement if the default voice disappears.

## Speech and reuse

The engine would split prose at sentence boundaries, normalize text for the chosen language and synthesize a short segment ahead of playback. Subtitle segments would retain their timing information. Stop or seek would invalidate pending work.

Future work would evaluate **Free Bible Reader** for reusable offline playback, voice management and Android audio components. **Piper Neural Voice Research** would inform model selection, pronunciation review and CPU/GPU comparisons. Any reuse would require a compatibility and licensing review. VFT would keep book-specific data and reader navigation outside the speech interface. No integration has been performed.
