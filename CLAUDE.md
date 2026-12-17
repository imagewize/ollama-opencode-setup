# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a **documentation and configuration repository** for running Open Code CLI with local Ollama models. It contains:
- Open Code configuration ([opencode.json](opencode.json))
- Comprehensive documentation ([docs/](docs/), [docs/AGENTS-USAGE.md](docs/AGENTS-USAGE.md))
- Example workflows ([examples/](examples/))
- Test suite ([test-opencode.md](test-opencode.md))

This repository does NOT contain application code - it's a reference repository meant to be symlinked or copied into other projects.

## Key Configuration Files

### [opencode.json](opencode.json)
The main Open Code CLI configuration defining available Ollama models:
- **Provider**: Ollama (local) at `http://localhost:11434/v1`
- **Models (tool use, M1 16GB)**: ministral-3:8b-32k (recommended), ministral-3:8b-16k, ministral-3:8b, qwen3:8b-16k, qwen3:8b, qwen3:4b, qwen3:14b-16k, qwen3:14b, gemma4:12b, qwen3-vl:8b, llama3.1:8b
- **Models (tool use, M4 24GB)**: mistral-small3.2:24b-32k (recommended, no GPU tuning), qwen3-coder:30b-32k (coding MoE, needs raised GPU limit), qwen3.5:27b-mlx, qwen3.5:latest
- **Models (read-only)**: deepseek-coder-v2:16b, qwen3.5:9b, qwen3.5:4b, phi4, gemma4:e4b, mistral-nemo:12b-instruct-2407-q4_K_M, granite3.1-moe

When adding new models, update this file with the model name and display name.

## Custom Model Context

### Extended Context Models
Custom variants with `num_ctx` baked in are needed because Open Code talks to Ollama via the OpenAI-compatible endpoint, which does not pass Ollama's `num_ctx` — so base models run at Ollama's small default context inside Open Code. Each variant has a committed Modelfile for reproducible builds:

```bash
ollama create ministral-3:8b-32k -f modelfiles/ministral-3-8b-32k.Modelfile  # recommended (M1 16GB)
ollama create ministral-3:8b-16k -f modelfiles/ministral-3-8b-16k.Modelfile
ollama create qwen3:8b-16k -f modelfiles/qwen3-8b-16k.Modelfile
ollama create qwen3:14b-16k -f modelfiles/qwen3-14b-16k.Modelfile
ollama create mistral-small3.2:24b-32k -f modelfiles/mistral-small3.2-24b-32k.Modelfile  # M4 24GB (recommended, no GPU tuning)
ollama create qwen3-coder:30b-32k -f modelfiles/qwen3-coder-30b-32k.Modelfile           # M4 24GB (coding MoE, needs raised GPU limit)
```

`ministral-3:8b-32k` is the recommended variant on M1 16GB — tested 100% GPU (11 GB footprint). 64k causes 27% CPU spillover on M1 16GB. On the Mac Mini M4 24GB, `mistral-small3.2:24b-32k` runs 100% GPU (19 GB) at the default ceiling and is the recommended no-tuning variant; its 64k variant spills 22% to CPU (25 GB) even with the raised GPU limit, so stick to 32k. `qwen3-coder:30b-32k` (21 GB) spills ~19% to CPU at the default ceiling and only reaches 98% GPU after `sudo sysctl -w iogpu.wired_limit_mb=21504` + Ollama restart — prefer it only when you want the coding MoE specifically. See [`modelfiles/README.md`](modelfiles/README.md) for the full GPU test results.

## Ollama Commands Reference

Essential commands for managing local models:
```bash
# List installed models
ollama list

# Pull a new model
ollama pull <model-name>

# Remove a model
ollama rm <model-name>

# Run interactive session
ollama run <model-name>

# Check if Ollama is running
curl http://localhost:11434/v1/models

# Start Ollama service
ollama serve
```

## Model Selection Guidelines

**Context windows:**
- 4k tokens: ~3,000 words, 1 medium file
- 8k tokens: ~6,000 words, 1-2 medium files
- 16k tokens: ~12,000 words, 3-5 medium files
- 200k tokens (Claude): ~150,000 words, entire small-medium codebase

**Model recommendations (M1 16GB, tested 2026-06-01):**
- **Recommended for Open Code** → `ministral-3:8b-32k` (11 GB, 32k ctx, 100% GPU, tool use confirmed)
- **Memory-constrained fallback** → `ministral-3:8b-16k` (6.5 GB, 16k ctx, 100% GPU, tool use confirmed)
- **Quick file ops** → `qwen3:4b` (2.5 GB, tool use confirmed)
- **Standard file ops** → `qwen3:8b` (5.2 GB, tool use confirmed, ~26s)
- **Multi-file ops** → `qwen3:8b-16k` (5.2 GB, 16k ctx, tool use confirmed)
- **Higher-quality multi-file ops** → `qwen3:14b-16k` (9.3 GB, 16k ctx, ~12 GB total, tool use, think-mode overhead); vision/screenshots → `qwen3-vl:8b`
- **Large context analysis** → `qwen3.5:9b` (6.6 GB, 32k ctx, read-only — no tool use)
- **Read-only analysis** → `mistral-nemo:12b-instruct-2407-q4_K_M` (7.5 GB, read-only)

**Model recommendations (Mac Mini M4 Pro 24GB, tested 2026-06-28):**
- **Recommended for Open Code (no GPU tuning)** → `mistral-small3.2:24b-32k` (19 GB, 32k ctx, 100% GPU, tool use confirmed 2026-06-30). The best-behaved 24B-class model that runs entirely on GPU at the default ceiling. The 64k variant spills 22% to CPU (25 GB) — stay at 32k. Keep tool-schema path descriptions neutral: the base model refuses with prose when a schema demands an "absolute path"
- **Coding MoE, but needs raised GPU limit** → `qwen3-coder:30b-32k` (21 GB, 32k ctx, coding-optimized MoE, ~34.5 tok/s warm, tool use confirmed). The base `qwen3-coder:30b` has no `num_ctx` baked in, so it runs at Ollama's 4k default inside Open Code — use the `:30b-32k` variant (`modelfiles/qwen3-coder-30b-32k.Modelfile`). Even then the 18 GB of weights spill ~19% to CPU at the default ceiling; only reaches 98% GPU after `sudo sysctl -w iogpu.wired_limit_mb=21504` + Ollama restart (tested 2026-06-30). Prefer the no-tuning options above unless you specifically want the coding MoE
- **Alternative MLX model** → `qwen3.5:27b-mlx` (20 GB, 256k ctx, tool use confirmed 9.9 tok/s)
- **Fits only with raised GPU limit** → `qwen3.6:27b-mlx` (dense 27B / 18.4 GiB weights — OOM at the default ~17.3 GiB ceiling; loads after `sudo sysctl -w iogpu.wired_limit_mb=21504` + Ollama restart, ~9.3 tok/s warm, tested 2026-06-28). Slower than the MoE
- **Lightweight option** → `qwen3.5:latest` (6.6 GB, 32k ctx, tool use confirmed, ~18s)

The Mac Mini M4 24GB runs 19–20GB models entirely on GPU via Ollama — no separate MLX server needed. Ollama's built-in MLX engine handles Apple Silicon natively; models tagged `-mlx` use it automatically. See [docs/MLX-RUNTIME.md](docs/MLX-RUNTIME.md) for details.

## Companion Repository

[`~/code/llama-cpp-opencode-setup`](../llama-cpp-opencode-setup) covers llama.cpp (`llama-server`) with Open Code, for models Ollama can't run. Qwen4 35B-A3B lives there: the Ollama tags (`qwen4:35b-a3b*`) are 36-37 GB and don't fit 24 GB, and `ollama pull hf.co/unsloth/Qwen4-35B-A3B-GGUF:UD-IQ2_XXS` fails because Ollama doesn't support sharded GGUFs (tested 2026-12-17, Ollama 0.40.23). Result there (2026-12-17, M4 24GB, Unsloth `UD-IQ2_XXS`, llama.cpp build 13368): loads in ~20 s, ~45-48 tok/s generation (~60 with MTP), 11.8 GiB on GPU plus an 11 GB memory-mapped Engram table, tool use confirmed in Open Code; simulated 16 GB ~23-28 tok/s. Don't add Qwen4 to `opencode.json` here. Mention companion-repo changes in this repo's README when they matter.

## Documentation Structure

### [docs/PROJECT-SETUP.md](docs/PROJECT-SETUP.md)
- How to wire this repo's config into a new or existing project
- Symlink vs copy, committing `opencode.json`, per-project vs global config
- Launching OpenCode, selecting a model, running one-off tasks

### [docs/OPENCODE-COMMANDS.md](docs/OPENCODE-COMMANDS.md)
**Complete Open Code CLI commands reference:**
- All 15 built-in slash commands with keybinds
- Bash command integration using `!command` syntax
- Agent switching with Tab key (build vs plan agents)
- Custom command creation (file-based and config-based)
- Advanced features (arguments, shell integration, file references)
- Common workflows and best practices
- Command troubleshooting

### [docs/CONFIGURATION.md](docs/CONFIGURATION.md)
- Available models and their context/tool-use status
- Provider setup and `opencode.json` reference

### [docs/CONTEXT-WINDOWS.md](docs/CONTEXT-WINDOWS.md)
- RAM-based context defaults, why base models run at 4k
- Why we bake `num_ctx` via Modelfiles

### [docs/CUSTOM-MODELS.md](docs/CUSTOM-MODELS.md)
- Creating context-baked variants with Modelfiles
- Verification steps

### [docs/MODEL-SELECTION.md](docs/MODEL-SELECTION.md)
- Model recommendations by hardware and task type
- Performance benchmarks, local vs cloud guidance

### [docs/OLLAMA-COMMANDS.md](docs/OLLAMA-COMMANDS.md)
- Complete Ollama CLI reference

### [docs/MLX-RUNTIME.md](docs/MLX-RUNTIME.md)
- Mac-specific GPU memory tuning for dense MLX models on M4 24GB+

### [docs/AGENTS-USAGE.md](docs/AGENTS-USAGE.md)
- How OpenCode works: the agentic loop (tool-use wrapper pattern)
- Build and plan agents (Tab key switching)
- Model capabilities for agent workflows
- Agent workflow patterns (autonomous, iterative, analysis-then-action, batch)
- Think mode behavior understanding
- Performance benchmarks by model
- Best practices for autonomous task execution

### [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)
- Tool usage discovery and model capability limitations
- Diagnosing models that plan but do not create files
- Tool call format and think mode handling
- Hybrid workflow strategies (analysis + build phases)
- Model selection flowchart and command templates

### [examples/](examples/)
- [code-review.md](examples/code-review.md) - Code review workflows
- [refactoring.md](examples/refactoring.md) - Refactoring patterns
- [multi-file-analysis.md](examples/multi-file-analysis.md) - Multi-file analysis
- [batch-processing.md](examples/batch-processing.md) - Batch operation scripts

### [test-opencode.md](test-opencode.md)
- Test suite for validating Open Code CLI setup
- Performance benchmarks
- Think mode validation
- Comparison matrix for all models

## Common Issues

### "Cannot Read Binary File" Error
Occurs when documentation files contain Unicode box-drawing characters (`├`, `│`, `└`). Solution:
```bash
LC_ALL=C tr -cd '\11\12\15\40-\176' < file.md > file_clean.md
mv file_clean.md file.md
```

### Open Code CLI Thinking Mode
The Qwen3 8B 16K model enters verbose thinking mode during code generation. This is model behavior, not a CLI issue. Build mode is already the default. Tasks complete correctly but slower. Best approach:
- Accept the think mode as part of using local models with extended context
- The verbosity provides useful insight into model reasoning
- Tasks complete successfully despite the extra output

### Slow Performance
Local models are 3-10x slower than cloud models:
- Simple file write: 8-30s (local) vs 2-5s (Claude)
- Use smaller models for simple tasks
- Use standard context when extended context isn't needed
- Consider cloud models for time-sensitive work

## Local vs Cloud Model Usage

**Use local models (Ollama) when:**
- Working offline
- Processing sensitive/proprietary code
- Running batch operations overnight
- Privacy requirements mandate local processing
- Learning/experimenting without API costs

**Use cloud models (Claude API) when:**
- Real-time interactive development
- Complex multi-file operations requiring fast iteration
- Time-sensitive tasks
- Working with very large codebases (200k+ context)
- Speed is more important than cost

## Repository Workflow

This repository is designed to be:
1. **Cloned** to `~/code/ollama-opencode-setup`
2. **Symlinked** into projects: `ln -s ~/code/ollama-opencode-setup/opencode.json ~/code/your-project/opencode.json`
3. **Referenced** for documentation and examples

When making changes:
- Update [opencode.json](opencode.json) when adding/removing models
- Update [docs/](docs/) for technical documentation changes
- Update [docs/AGENTS-USAGE.md](docs/AGENTS-USAGE.md) for agent workflow and usage patterns
- Add new workflows to [examples/](examples/) directory
- Update [test-opencode.md](test-opencode.md) with new test cases
- Keep [README.md](README.md) in sync with major changes

## Git Commit Rules

- **Always use atomic commits**: each commit must represent one logical change. Do not bundle unrelated edits into a single commit.
- **Never add "Co-authored-by: Claude" or any AI attribution** to commit messages.
