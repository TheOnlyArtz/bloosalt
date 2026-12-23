# Bloosalt — Basalt contracts in Blood

Bloosalt is an **in-progress, pure-Blood port** of the Basalt inference engine. It is not presently an executable replacement for Basalt. The original implementation is a read-only reference; retained upstream documentation is under `docs/basalt/`, with profiles and fixtures under `data/` and `assets/`. Integration contracts and the detailed gap audit are in `docs/rewrite/CONTRACTS.md` and `docs/rewrite/IMPLEMENTATION.md`.

The architecture registry covers Flash-Next/Qwen4-Exp, Qwen3.5/3.6/3.8 dense and MoE, DeepSeek-V4.1-Flash, Hy4-flash, Inkling 2 Mini, ERNIE-5.5-Flash, Gemma 4 and GLM-5.3-Flash. **Registry coverage is not inference coverage:** no family currently has a verified end-to-end forward/session path. The CLI parses arguments and can inspect a model artifact, but explicitly refuses generation. There is no running HTTP listener, model dispatcher or scheduler execution loop. Do not use this tree to serve requests or infer tokens.

## Source map

- `src/core/`, `src/artifact/`, `src/platform/`: metadata, GGUF and pack parsing, model descriptors, cache and storage abstractions.
- `src/kernels/`, `src/dense/`, `src/prefill/`: selected real CPU math, quant decoding, sampling and prefill planning; `Backend` declares a device service but has no provider.
- `src/model/`, `src/models/`: tagged family/session declarations and partial family-specific reference math and loading.
- `src/program/`, `src/serve/`, `src/engine/`, `src/spec/`: CLI parsing, format/protocol primitives and pure scheduling/speculation components, not a connected server.
- `src/vision/`, `src/ngram/`: selected preprocessing and lookup primitives, not an integrated multimodal inference path.
- Sibling `*_tests.blood` files contain unit fixtures. They have **not been run**.

## Toolchain and validation

`package.blood` names `basalt.main`, implemented in `src/main.blood`; it declares Blood `http`, `gguf` and `image` dependencies. With a compatible toolchain in a separate environment, resolve dependencies and run `blood check`, `blood test`, then `blood build basalt.main -o basalt`. **Blood is not installed in this authoring environment and was neither installed nor executed.** The only validation here is static review. Compilation, tests, dependency/API compatibility and runtime behavior remain unverified; expect additional fixes before building. There are no C++, CUDA, Python or shell implementation files under `src/`.

## Device and platform seams

`basalt.kernels.Backend` describes allocations, transfers, command submission and synchronization; it currently has neither a CPU service provider nor a CUDA provider. Pure CPU helpers do not imply that service can launch arbitrary kernels. GPU allocation/launch, pinned memory and peer copies require typed FFI implementations; OS mapping/direct I/O, sockets and asynchronous task scheduling also need integration. See `docs/rewrite/IMPLEMENTATION.md` for limits and the remediation reports in `docs/rewrite/reports/`.
