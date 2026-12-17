# Model Selection

> Guidelines for choosing the right model for your hardware and use case.

---

## Context Windows Reference

| Context Window | Approximate Words | Approximate Code | Typical Use Cases |
|----------------|-------------------|------------------|-------------------|
| **4k tokens** | ~3,000 words | 1 medium file | Single component analysis, quick edits |
| **8k tokens** | ~6,000 words | 1-2 medium files | Standard file operations, code reviews |
| **16k tokens** | ~12,000 words | 3-5 medium files | Multi-file analysis, related components |
| **32k tokens** | ~24,000 words | 6-10 medium files | Feature analysis across files |
| **200k tokens** | ~150,000 words | Small-medium codebase | Whole codebase analysis |

**Note**: All models with custom context (16k, 32k) have `num_ctx` baked in via Modelfiles. Base models from Ollama registry run at **4K default on <=24GB RAM systems**. See [CONTEXT-WINDOWS.md](./CONTEXT-WINDOWS.md).

---

## MacBook M1 16GB

### For Coding and File Operations (Tool Use Required)

| Priority | Model | Size | Context | Performance | Notes |
|----------|-------|------|---------|-------------|-------|
| **1. Recommended** | `ministral-3:8b-32k` | 11 GB | 32k | ~4s warm | **Best for M1 16GB** — confirmed tool usage, fastest, no think-mode, 100% GPU |
| **2. Fallback** | `ministral-3:8b-16k` | 6.5 GB | 16k | ~4-10s | Memory-constrained, 100% GPU |
| **3. Base** | `ministral-3:8b` | 6.0 GB | ~4k | ~4s | Fast, prefer 32k variant |
| **4. Extended** | `qwen3:8b-16k` | 5.2 GB | 16k | ~26s | Verbose think mode |
| **5. Standard** | `qwen3:8b` | 5.2 GB | 8k | ~26s | Think-mode overhead |
| **6. Compact** | `qwen3:4b` | 2.5 GB | 8k | ~5-15s | Quickest for single-file |
| **7. Higher-quality** | `qwen3:14b-16k` | 9.3 GB | 16k | slower (think mode) | Biggest Qwen3 fitting 16GB; ~12 GB total with KV cache |
| Vision / screenshots | `qwen3-vl:8b` | 6.2 GB | 256k native | — | Vision + tool use; base runs at ~4k in Open Code |
| Tool-capable Gemma | `gemma4:12b` | 7.7 GB | 256k native | — | Sibling of read-only `gemma4:e4b`, with tool calling + vision |
| Non-Qwen fallback | `llama3.1:8b` | 4.9 GB | 128k native | — | Most-pulled tool-capable model in the Ollama library |

### Confirmed NO Tool Use

| Model | Size | Context | Issue |
|-------|------|---------|-------|
| `deepseek-coder-v2:16b` | 8.9 GB | 128k | Ollama: `does not support tools` — FIM model |
| `qwen3.5:9b` / `qwen3.5:4b` | 6.6 / ~2.5 GB | 32k | Outputs bash instead of tool calls |
| `mistral-nemo:12b` | 7.5 GB | 8k | Read-only, cannot create/modify files |
| `granite3.1-moe` | 2.0 GB | 8k | Read-only, cannot create/modify files |

---

## Mac Mini M4 Pro 24GB

| Priority | Model | Size | Context | Performance | Notes |
|----------|-------|------|---------|-------------|-------|
| **1. Recommended** | `mistral-small3.2:24b-32k` | 19 GB | 32k | ~? tok/s | **Best (no GPU tuning)** — dense 24B, 100% GPU at 32k. 64k spills 22% to CPU |
| **2. Coding MoE** | `qwen3-coder:30b-32k` | 21 GB | 32k | ~34.5 tok/s | Fastest — but spills ~19% to CPU at default; 98% GPU with raised `iogpu.wired_limit_mb` (21504) |
| **3. Dense MLX** | `qwen3.5:27b-mlx` | 20 GB | 256k | ~9.9 tok/s | Ollama built-in MLX engine |
| **4. Dense MLX** | `qwen3.6:27b-mlx` | 19 GB | 256k | ~9.3 tok/s | Needs raised `iogpu.wired_limit_mb` (21504) |
| **5. Lightweight** | `qwen3.5:latest` | 6.6 GB | 32k | ~18s | Confirmed tool use |

---

## Tokens per Second (Mac Mini M4 Pro 24GB, measured 2026-12-17)

Same prompts for every row: **short** = 400-token generation from a ~30-token prompt; **18k** = ~18k-token prompt, 300-token generation. Default GPU limit (no `iogpu.wired_limit_mb` change). Ollama figures from `eval_duration`; llama.cpp figures from the server's `timings`.

| Model | Runtime | Config | Gen tok/s short | Gen tok/s 18k | Prompt tok/s 18k |
|---|---|---|---|---|---|
| `qwen3-coder:30b-32k` | Ollama | 21 GB, 19% CPU / 81% GPU | 16.9-18.5 | 14.6 | 72.5 |
| Qwen4 35B-A3B (`UD-IQ2_XXS`) | llama.cpp, [companion repo](https://github.com/imagewize/llama-cpp-opencode-setup) | no MTP, 11.8 GiB GPU | 44.2-47.9 | 42.3-44.4 | 463-485 |
| Qwen4 35B-A3B (`UD-IQ2_XXS`) | llama.cpp | **MTP** (`draft-mtp`, n-max 2) | **60.5** | **51.4** | 422 |
| Qwen4 35B-A3B (`UD-IQ2_XXS`) | llama.cpp | simulated 16 GB (8 GB RAM wired + ~11 GB GPU cap) | 22.5 | 27.6 | 196 |

### Versus cloud models (published figures, not measured here)

From each model's page on [Artificial Analysis](https://artificialanalysis.ai/models/claude-sonnet-5-5), fetched 2026-12-17 ("Output speed", 5-day average; Intelligence Index is AA's quality score):

| Model | Output tok/s | Intelligence Index |
|---|---|---|
| Claude Haiku 5.5 | 255 | 37 |
| DeepSeek V4.1 Flash | 233 | 41 |
| Claude Sonnet 5.5 | 146 | 55 |
| Claude Opus 5.5 | 113 | 59 |
| Qwen4 35B A3B (cloud-hosted, full precision) | 108 | 25 |
| DeepSeek V4 Pro 0813 | 91 | 23 |
| GPT-6.2 Sol | 67 | 57 |
| GPT-6.3 Astra | 60 | 64 |

Not like-for-like: AA divides output tokens (including reasoning) by total request time **including time to first token**; the local rows above are decode-only tok/s from the runtime, which flatter local models. Blogs quote different values for the same model depending on effort setting. Local Qwen4 + MTP (60.5) is in GPT-6.x territory on speed but a 2-bit quant of a model that scores 25 on the index vs Sonnet 5.5's 55: speed is not the gap, quality is. Full notes in the companion repo's [docs/QWEN4-35B-A3B.md](https://github.com/imagewize/llama-cpp-opencode-setup/blob/main/docs/QWEN4-35B-A3B.md).

**`mistral-small3.2:24b-32k` in Open Code (2026-12-17, incomplete run):** on the same bug-fix and refactor tasks it never edited a file. It kept calling Open Code's subagent `task` tool with malformed arguments and, on the bug-fix task, reported "all tests pass" with the files unchanged. Third task and tok/s not completed (run stopped under memory pressure: 20 GB, 22% CPU spill). Single run per task; tool use in simpler tests was previously recorded as confirmed. See the companion repo's [compare/README.md](https://github.com/imagewize/llama-cpp-opencode-setup/blob/main/compare/README.md).

Previously recorded, **not re-measured today**: `qwen3.5:27b-mlx` ~9.9 tok/s, `qwen3.6:27b-mlx` ~9.3 tok/s (needs raised GPU limit), `mistral-small3.2:24b-32k` has no recorded tok/s.

**About the "~34.5 tok/s" for `qwen3-coder` elsewhere in these docs:** it was measured on 2026-06-28 with the *base* `qwen3-coder:30b` (default 4k context, fits the GPU ceiling, no CPU spill) and later reused for the `:30b-32k` variant. Measured today, the 32k variant at the default ceiling runs at ~17 tok/s (about half) because 19% of it sits on CPU. With `iogpu.wired_limit_mb=21504` it should be faster; not re-measured.

End-to-end Open Code comparison (three test-graded tasks, 2026-12-17): both pass 3/3; Qwen4 + MTP took 192 s total vs 1,207 s for `qwen3-coder:30b-32k`. Details, fixtures and gotchas in the companion repo's [`compare/`](https://github.com/imagewize/llama-cpp-opencode-setup/blob/main/compare/README.md).

## Performance Benchmarks (M1 16GB)

| Model | Context | Tool Call | Time (warm) |
|-------|---------|-----------|-------------|
| `ministral-3:8b-32k` | 32k | Yes | ~4s |
| `ministral-3:8b-16k` | 16k | Yes | ~4-10s |
| `qwen3:4b` | 8k | Yes | ~5-15s |
| `qwen3:8b` | 8k | Yes | ~8-20s |
| `qwen3:8b-16k` | 16k | Yes | ~10-30s |
| Claude Sonnet 4 (cloud) | 200k | Yes | 2-5s |

**Key insight**: Ministral models have **no think-mode overhead** — significantly faster for agentic tasks.

---

## When to Use Local vs. Cloud Models

### Use Local Models (Ollama) When:
- Working offline
- Processing sensitive/proprietary code
- Running batch operations overnight
- Privacy requirements mandate local processing
- Learning/experimenting without API costs

### Use Cloud Models When:
- Real-time interactive development
- Complex multi-file operations requiring fast iteration
- Time-sensitive tasks
- Working with very large codebases (200k+ context)
- Speed is more important than cost

---

## Recommendations by Task

| Task Type | M1 16GB | M4 24GB |
|-----------|---------|---------|
| Quick single-file edit | `ministral-3:8b` or `qwen3:4b` | `qwen3.5:latest` |
| Standard file operations | `ministral-3:8b-32k` | `mistral-small3.2:24b-32k` |
| Multi-file analysis (3-5 files) | `ministral-3:8b-32k` or `qwen3:14b-16k` (higher quality, slower) | `qwen3-coder:30b-32k` |
| Large context analysis | `ministral-3:8b-32k` | `qwen3.5:27b-mlx` |
| Whole codebase analysis | Cloud (Sonnet 4) | Cloud or `qwen3.6:27b-mlx` |
| Read-only code review | `mistral-nemo:12b` | `mistral-nemo:12b` |

---

## See Also

- [CONFIGURATION.md](./CONFIGURATION.md) - Full model tables and Open Code setup
- [CONTEXT-WINDOWS.md](./CONTEXT-WINDOWS.md) - Understanding context defaults and extensions
- [CUSTOM-MODELS.md](./CUSTOM-MODELS.md) - Creating your own extended context variants
- [MLX-RUNTIME.md](./MLX-RUNTIME.md) - M4-specific model recommendations
