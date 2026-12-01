# [LlamaStash](https://llamastash.dev)

![Logo](https://raw.githubusercontent.com/llamastash/llamastash/main/assets/logo-h.jpg)

**Zero-overhead, terminal-native local-LLM orchestrator. Run any engine, any model via the same proxy.**

A fast TUI **and** CLI with init wizard for running local LLMs. One Rust binary that's a TUI, a CLI, a daemon, and an OpenAI-compatible proxy. [llama.cpp](https://github.com/ggml-org/llama.cpp) is the direct, zero-overhead backend (vs raw `llama-server`), behind a pluggable backend seam so other engines can plug in.

LlamaStash gives you one binary for three jobs:

- a keyboard-driven TUI
- a scriptable CLI with stable `--json` output
- an on-demand daemon that supervises running models

## Install

```bash
# macOS + Linux
curl -fsSL https://llamastash.dev/install.sh | sh

# Homebrew
brew install llamastash

# Cargo
cargo install llamastash
```

Then run:

```bash
llamastash init
```

The init wizard detects your hardware, installs the right `llama-server`, downloads a starter GGUF, writes a tuned config, and smoke-launches it.

## What you get

- hardware-aware first-run setup
- auto-discovery of HuggingFace, Ollama, and LM Studio model caches
- a fast TUI for launching, testing, and stopping models
- an OpenAI-compatible local proxy for external tools and agents
- CLI + JSON contracts for scripts and coding agents

## Repositories

- [llamastash/llamastash](https://github.com/llamastash/llamastash) - main source repo
- [llamastash/homebrew-llamastash](https://github.com/llamastash/homebrew-llamastash) - backup Homebrew tap (the main formula is in homebrew-core)
- [llamastash/llamastash.github.io](https://github.com/llamastash/llamastash.github.io) - website and install-script mirror

## Links

- [Website](https://llamastash.dev)
- [Install guide](https://github.com/llamastash/llamastash/blob/main/INSTALL.md)
- [Usage docs](https://github.com/llamastash/llamastash/blob/main/docs/usage.md)
- [Issues](https://github.com/llamastash/llamastash/issues)
