# Blood rewrite implementation status (integration audit)

**This is a partial port, not a complete inference engine or deployable server.** Blood is not installed; none of the code or tests has been compiled or run. The CLI validates an artifact and exits nonzero rather than claiming to generate tokens. There is no `src/model/dispatch.blood`, `src/scheduler/`, or `src/http/` implementation. `LoadedModel` references absent `Model`/`Session` declarations in qwen4exp, qwen35, hy4flash and inkling2; the executable does not currently type-check. Adding no-op sessions or synthetic logits would violate the required error and state semantics.

## File map

- `src/core/`: wire types, engine errors, placement and logical KV accounting.
- `src/artifact/`, `src/platform/`: GGUF and v2 pack parsing, SHA-256 validation, metadata, tensor lookup and selected CPU weight decoding. Pack metadata now publishes GGUF scalar values, model-prefixed geometry, JSON arrays and tensors from their declared sections (not solely `gguf`). Whole-file reads remain unsuitable for huge packs.
- `src/kernels/`, `src/dense/`, `src/prefill/`: scalar CPU quant decoding, matrix math, attention, sampling, dense reference primitives and chunk plans. Several quant formats and model-specific kernels are still unsupported.
- `src/models/`: architecture geometry, reference operations and partial sessions; **no family has an end-to-end runnable forward/session contract**.
- `src/program/tokenizer/`, `src/program/grammar/`, `src/program/forms/`, `src/serve/dialects/`: partial tokenization, literal grammar subset and text formatting. Full Basalt tokenizer and GBNF parity are missing.
- `src/engine/`, `src/program/serve/`, `src/serve/`: pure scheduler/state/protocol and HTTP wire primitives, not an executing scheduler or listener.
- `src/vision/`: CPU PPM preprocessing, positional and video patch plans; no vision encoder integration.
- `src/rewrite_tests.blood`: pure cross-area smoke fixtures. Sibling tests provide more granular fixtures. All are unexecuted.

## Integration repairs

ModelArch now recognizes `qwen35moe` and `glm5-next`; the manifest includes official `gguf`, `http`, and `image` packages. Pack tensor offsets resolve against each declared section, and geometry plus `gguf_kv` are exposed through typed metadata. The missing scheduler completion/event stream, model dispatch, CPU Backend service implementation, end-to-end family forward and HTTP server **cannot be papered over with stub success paths**. The `Status.NotImplemented` enum value and unsupported-quant errors remain; no claim of zero unsupported cases is made.

## Hardware and platform boundaries

The typed `basalt.kernels.Backend` service is an interface, not a provided CPU implementation: CUDA allocation, stream launches, peer memory and device synchronization still need a provider plus real CPU handlers for its command kinds. File mapping, direct I/O, pinned host memory, portable recurrent-state serialization, OS sockets and asynchronous task scheduling are not connected. FFmpeg container decoding, GPU vision encoding and GPU quantization kernels are not available. These boundaries do **not** currently have complete reference implementations, so this tree does not satisfy the complete rewrite goal.

See `docs/rewrite/reports/*.md` for each area’s detailed limits. Do not advertise inference or serving until actual artifacts and end-to-end reference tests can be run under a Blood toolchain.
