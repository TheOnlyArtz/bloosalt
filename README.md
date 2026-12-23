# Bloosalt — Basalt in Blood

A self-contained, pure-Blood implementation of the Basalt inference and serving contracts. This repository is a rewrite, **not** a wrapper or a build of the original C++/CUDA/Python implementation. The original documentation is retained under `docs/basalt/`; `data/` and `assets/` retain its profiles, draft vocabulary and fixtures. `docs/rewrite/CONTRACTS.md` is the integration specification.

The target covers Flash-Next/Qwen4-Exp, Qwen3.5/3.6/3.8 dense and MoE, DeepSeek-V4.1-Flash, Hy4-flash, Inkling 2 Mini, ERNIE-5.5-Flash, Gemma 4 and GLM-5.3-Flash. GGUF and .basalt model packs, expert tiers and caching, quantized CPU math, GPU backend seam, continuous batching/speculation, image/video inputs, constrained grammar, OpenAI/Anthropic HTTP, and CLI verbs are part of the rewrite contract. A compatible CUDA provider is optional; the CPU reference backend must execute actual computations.

## Layout

- `src/core`, `src/artifact`, `src/platform`: model geometry, errors, persistent state, pack loading and platform boundaries.
- `src/kernels`: tensor math, CPU backend and optional typed device backend.
- `src/model`, `src/models`: tagged dispatch, shared sessions and model-family implementations.
- `src/program`, `src/tokenizer`, `src/grammar`: CLI, tokenization, dialects and constrained generation.
- `src/scheduler`, `src/serve`, `src/http`, `src/vision`: admission, streaming, APIs and multimodal preprocessing.
- `docs/basalt`: verbatim upstream reference documents, not rewrite source.

## Build and run

With a compatible Blood toolchain **when available**, resolve official `http`, `gguf` and test-only `verify` dependencies (`blood pkg lock`), then use `blood check`, `blood test`, `blood build basalt.main -o basalt`, and `blood run -- [options]`. `package.blood` grants the HTTP transport transitive capabilities; there is no workspace manifest. The Blood compiler is not installed in the current authoring environment; these commands are documentation, not a claim of tested output. No C++ or Python build step is required.

Basalt's architecture keys, metadata, quantization layouts, error/status semantics and serving paths remain authoritative. Blood's affine ownership and service effects replace virtual interfaces, raw pointers and direct OS/CUDA access: request vectors own data, tagged model/session pairs dispatch to model modules, and `Backend` isolates device execution.
