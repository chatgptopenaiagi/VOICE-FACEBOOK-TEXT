# Third-party notices

This revision contains documentation, a license text and concept artwork. It distributes no software components, voice models, speech datasets or executable packages. The design documents mention possible integrations. Those references confer no permission to redistribute them.

| Material or reference | Status and applicable terms |
| --- | --- |
| Facebook name and stylized “f” in the [banner](docs/assets/vft-banner.png) | Third-party branding appears in the depicted browser. The documentation license grants no rights in it. Review permission and presentation before reusing the artwork in products or promotions. |
| Meta Platforms, Facebook, Chrome, Edge, Firefox, Android, OpenAI and other names | References identify services, platforms or tools. Their respective holders retain applicable rights. See [independence and trademarks](TRADEMARKS.md). |
| Creative Commons | [LICENSE](LICENSE) reproduces the [official CC BY-SA 4.0 legal code](https://creativecommons.org/licenses/by-sa/4.0/legalcode.txt) unchanged. Creative Commons is the license steward. |
| Chromium, SQLite, Free Bible Reader and Piper Neural Voice Research | Proposed technologies or reuse sources only. Check each exact version, included files and upstream notices before importing or distributing material. |
| Mihai, Raluca, Thorsten and any later voice candidates | Each model, configuration and related asset requires its own license review. No model is included or cleared here. The speech engine’s terms alone cannot establish model permissions. |
| Website posts, articles and subtitles | The proposed reader would process user-accessible content. No project license is offered for third-party content read through it. |

## Proposed dependencies only

This documentation revision installs and bundles none of the following. It makes no claim about existing software on a reader’s computer.

| Candidate | Proposed use and upstream license information |
| --- | --- |
| [Qwen3-4B-GGUF](https://huggingface.co/Qwen/Qwen3-4B-GGUF) | Optional local analysis. The model card lists Apache 2.0. Confirm the selected Q4_K_M file, revision and applicable notices before redistribution. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Optional inference runtime. The upstream project lists MIT. Check any included backend libraries separately. |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | Proposed offline speech runtime. The upstream project lists GPL-3.0. Review the exact release and integration terms independently of voice licenses. |

The [local intelligence proposal](docs/LOCAL-LLM-INTELLIGENCE.md) makes no compatibility determination. Third-party components retain their original terms. Before distribution, record each item’s source, version, license, attribution, required notices and any corresponding source obligations. Include required upstream texts with the relevant package. See the [licensing strategy](docs/LICENSING-STRATEGY.md).
