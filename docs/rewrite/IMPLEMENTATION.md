# Implementation status — final static review

**No Blood compiler/runtime was installed or run.** Tests, type checking, model inference and HTTP delivery remain unverified. The older `audit_*.md` reports describe an earlier snapshot; the `reports/completion_*.md` files document subsequent changes and remaining mismatches.

| Component | Current source path | Boundary |
| --- | --- | --- |
| Entry / CLI | `src/main.blood`, `src/program/{cli,generate}.blood` | CLI opens artifacts and can run model-backed generation, bench/probe and teacher-forced quality; CPU only. Serve now loads a pack tokenizer and selects its dialect. No successful runtime run demonstrated. |
| Artifact / tokenizer | `src/artifact/`, `src/core/weights.blood`, `src/program/tokenizer/` | GGUF and pack parsing with bounded tensor reads and selected quant materialization. Large files, packed expert and several quant layouts remain incomplete. |
| CPU backend | `src/kernels/{backend,cpu_backend}.blood`, `src/dense/`, `src/prefill/` | Default `Backend.Cpu` implements bounded buffers and typed kernel launches; no GPU provider. |
| Model/runtime | `src/model/dispatch.blood`, `src/models/`, `src/scheduler/` | Scheduler invokes model prefill/decode, checkpoints KV and recurrent state, and drains events. Qwen4Exp, Hy4Flash and Ernie55 are explicitly refused at dispatch load; other model families need artifact-specific numerical validation. Draft/vision/session hooks and packed experts are not universally available. |
| Server | `src/http/server.blood`, `src/serve/api/` | Official `http` package listener with loopback routes and tokenizer-backed text replies. SSE bodies are buffered after completion rather than delivered live. Advanced routes and request features reject unsupported cases. |
| Tests | Sibling `*_tests.blood` | Numerical, parser and behavioral assertions exist, but **none were executed** here. No verified end-to-end pack fixture or transport integration test. |

Official manifest dependencies: `http` (including documented grants for `schedule`, `tls`, `tls.io`), `gguf`, `image`; test-only `verify`. `std.sys.Poll` is a host service used by the official HTTP listener; the `main` → CLI → HTTP path declares it. The backend has a CPU default; HTTP's `App` provider is installed around `http.serve`. CUDA, FFmpeg compressed video, live event streaming and some Basalt model/quant features require real additional implementations. See `CONTRACTS.md` for intended interfaces, not a feature guarantee.
