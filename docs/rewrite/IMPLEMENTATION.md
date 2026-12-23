# Implementation map and final static sweep

**Status: partial rewrite; not build- or inference-verified.** Blood is not installed in this environment and must not be run here. All validation below is inspection of source, not a successful compile, test or artifact execution. This document supersedes any general feature claims in earlier plans; see `CONTRACTS.md` for the *intended* complete contract and `reports/` for area-specific findings.

| Area | Available source | Integration limit |
| --- | --- | --- |
| Entry and artifact | `package.blood` entry `basalt.main` resolves to `src/main.blood`; CLI argument parsing, GGUF/pack metadata, geometry and tensor lookup exist. | CLI reports that generation needs a scheduler token-drain interface and exits nonzero. Full-format loading, large-pack streaming and all quant layouts are unverified. |
| Architectures | `basalt.core.ModelArch` lists ten family tags; `basalt.model.LoadedModel` and `SessionState` contain the matching family types. Each of the eight family directories contains a `model.blood` (Qwen3.5 module represents 3.5/3.6/3.8). | No `src/model/dispatch.blood`: tagged enums do not dispatch forward passes. Models have incomplete or absent end-to-end forward/session behavior; tag recognition is not support for inference. |
| Compute and cache | Scalar CPU operations, selected quant decode, sampling and dense/attention references; cache/placement policies and partial model-specific operations. | No provided `Backend` service for `allocate`, `submit` or synchronization, even on CPU. `cpu_capable` correctly returns false pending a provider. Unsupported quant formats and missing layer wiring remain. |
| Serving | `src/engine/`, `src/program/serve/`, `src/serve/`, `src/spec/` implement scheduling plans, protocol/framing, JSON/wire and speculation primitives. | No executing scheduler, HTTP listener or OpenAI/Anthropic request-to-model orchestration. Serving routes are not live endpoints. |
| Tokenization/grammar/vision | Tokenizer and grammar subset, dialect formatting, image/video patch planning and CPU preprocessing. | Not full GBNF/tokenizer parity or an encoder connected to inference; video container decoding not integrated. |
| Tests | Sibling `*_tests.blood` files across the engine and `src/rewrite_tests.blood` have assertions. | No test results; pure unit fixtures are not end-to-end model/server validation. |

## Sweep notes

The static text scan found no `let mut`, import/use directives, TODO/FIXME comments, `panic(`, C-style block comments, Rust pipe closures or cast ` as ` in implementation Blood code. `NotImplemented` in `src/core/types.blood` is an intentional Basalt `Status` variant, not a placeholder body; `as` and `use` in English comments or strings are not casts/imports. Service operation declarations in `src/model/adapter.blood` and `src/kernels/backend.blood` legitimately omit `pub` and bodies. No C/C++/CUDA/Python/shell implementation source appears under `src/`. Namespace names are shared by sibling modules as Blood requires; source files declare their namespaces and the main entry exists. These lexical checks do **not** establish type correctness, complete symbol resolution or runnable behavior.

## Hardware and platform boundaries

`basalt.kernels.Backend` is a typed seam, not an installed CPU or GPU implementation. CUDA allocation, stream launches, quantized GPU kernels, peer transfers and device synchronization need an actual GPU FFI provider. File mapping/direct I/O, pinned host memory, OS sockets, asynchronous scheduling, portable recurrent-state serialization and FFmpeg container decoding are likewise not connected. Some pure CPU algorithms exist independently, but there is no complete CPU fallback for the backend service or complete model inference. Do not report generation/serving as implemented until real artifacts and end-to-end tests pass under Blood.
