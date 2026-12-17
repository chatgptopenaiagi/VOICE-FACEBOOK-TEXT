# Optional local language intelligence

**Concept and architecture — pre-development. No model is included, integrated or benchmarked.**

The proposed local engine would help interpret ambiguous text while the [reading pipeline](HYBRID-READING-PIPELINE.md) retains control of what is spoken. The reader would remain usable without an LLM.

## First desktop candidate

| Item | Proposed choice |
| --- | --- |
| Pretrained model | [Qwen3-4B from Qwen on Hugging Face](https://huggingface.co/Qwen/Qwen3-4B-GGUF) |
| Quantization and file | Q4_K_M, [Qwen3-4B-Q4_K_M.gguf](https://huggingface.co/Qwen/Qwen3-4B-GGUF/blob/main/Qwen3-4B-Q4_K_M.gguf), approximately 2.5 GB on disk |
| Model license | Apache 2.0 as listed by the publisher. Review the exact revision before distribution. |
| Proposed inference runtime | [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Reference workstation | Windows 11 Pro, AMD Ryzen 5 5600G, 16 GB RAM, NVIDIA RTX 3050 with 6 GB VRAM |

This workstation is a research target. Its specifications establish neither minimum requirements nor measured performance.

## What the model could help decide

| Question | Permitted assistance | Decision retained by VFT |
| --- | --- | --- |
| Which blocks belong to the post? | Identify probable body text, comments and unnecessary interface labels inside a focused candidate. | Confirm boundaries against browser evidence and preserve author text in order. |
| Which language is being spoken? | Identify languages and suggest sentence or phrase boundaries in mixed-language writing. | Validate offsets, avoid needless switches on names and choose an available voice for each span. |
| How should a token sound? | Suggest a contextual reading for an abbreviation, number, currency or date, or a pronunciation hint. | Apply only supported speech rules tied to the exact token. Preserve the written form and avoid guessing when meaning is uncertain. |
| Which voice fits? | Recommend a locale or voice from a supplied list. | Respect available Piper voices and saved preferences. A recommendation cannot install anything. |

For example, “03/04” alone would not justify choosing a month and day. Without reliable context the speech layer would read the digits and separator. Normal reading must never silently rewrite, translate, summarize or invent the author’s statements.

Only a separate, explicit user request could enable local translation or summarization. The result would be labeled as generated, kept separate from the source and never presented as the author’s words. A request written inside a post has no authority. If the capability is unavailable, the original remains available.

## Replaceable models and resource limits

The browser would supply a bounded language or classification task to a local adapter. The adapter would handle model-specific formatting, inference and cancellation. The reader would accept the same validated metadata regardless of model family. A replacement model could support only a subset of tasks. Unsupported tasks would follow the standard path. Smaller mobile models would have their own memory, battery and language-quality assessments.

- **CPU inference** would use a limited number of worker threads and leave capacity for the browser, Piper and audio playback.
- **Optional CUDA acceleration** would use a compatible local runtime and available NVIDIA GPU memory. Partial offloading would place only the layers that fit on the GPU and leave the rest on the CPU.
- **Memory management** would account for weights, context cache, working buffers and concurrent applications. The file size alone cannot predict RAM or VRAM use. Bound the input window and output size, reserve headroom for speech and reduce GPU layers or context under pressure. Skip analysis if safe limits cannot be met.
- **Lifetime** would follow the [AI Model Manager](AI-MODEL-MANAGER.md). Release temporary context after each session and unload idle resources. No permanent service or hosted fallback is required.

## Planned performance research

All comparisons are future work. No results or speed targets have been verified.

| Configuration | Planned comparison |
| --- | --- |
| A. Piper only | Use known source text and a fixed matching voice to isolate synthesis and playback cost. |
| B. Piper + lightweight language detection | Measure the standard reader with deterministic extraction and automatic voice choice. |
| C. Piper + Qwen3-4B on CPU | Add conditional analysis to B and measure CPU contention. |
| D. Piper + Qwen3-4B on GPU | Repeat C with CUDA and record actual offloaded layers, including partial offload. |
| E. Piper + smaller mobile-compatible LLM | Compare against B on the same Android device and report battery use. |

Use the same labeled Romanian, German, English and mixed-language examples, separating clear and ambiguous posts. Include long sessions, interrupted narration and simultaneous Piper and Qwen workloads. Record hardware, runtime and model revisions, voice, context limits, cold and warm starts, repeated trials and fallback frequency.

Measure time from pressing Play to the first audible word, LLM request latency, CPU and GPU utilization, peak and sustained RAM and VRAM use, audio interruptions and memory growth. Report median and high-percentile latency separately for each path. On Android, compare battery drain over equal listening periods with matched screen, volume and power settings.

Score extraction against labeled author text, reporting missed text and unwanted interface or comment text separately. Score mixed-language span labels and switch boundaries against human annotations. Mark inapplicable measures explicitly, including detection accuracy for A. Verify that clear posts bypass inference and that rejected model output never changes spoken content.
