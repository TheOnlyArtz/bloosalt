# Foundation report

Created root manifest/README/ignore, foundation types/errors/logger/backend/adapter/entry, and integration contracts. Copied upstream LICENSE, THIRD_PARTY_LICENSES, `docs/` to `docs/basalt/`, plus `data/` and `assets/`. No source, serving code, or tools copied from the C++ tree. No git push. The Blood compiler is neither installed nor invoked, so code has only been reviewed against the local Blood language and package examples.

## Integration constraints

- `src/main.blood` refers to `basalt.program.cli.run_entry(std.os.args())`; the CLI agent must supply it with `Vec<str> -> u8` and `needs { std.sys.Stdio }` or coordinate additional entry capabilities.
- `src/model/adapter.blood` intentionally names the eight family Model/Session structs before their assigned agents create them. This is a planned unresolved reference until integration; no fake placeholder declarations were added. Qwen3.6/3.8 share qwen35's implementation but use distinct dispatch variants.
- The CPU Backend service has a complete command contract but its implementation belongs to the kernel agent. Do not report this foundation alone as a compiling executable.
- Basalt `gguf_reader.hpp` returns no generic block geometry for EXL3 trellis experts, TQ1/TQ2 and Q1_0. Foundation uses `gguf`'s TQ/Q1 layouts and `exl3_cpu.hpp`'s `n_in*n_out*k2/16` trellis sizing expressed as 128-element blocks; expert vector tails must be handled by the artifact/kernels agents. ID 43 aliases F8_E4M3 as in official gguf, while Basalt's pack reader also accepts 44; check pack-specific scale tensors.
- `ModelFile` and `WeightStore` ownership/borrowing exact signatures in CONTRACTS need artifact agent confirmation before model authors commit call sites. `EngineError` is declared in error.blood, not duplicated in types.blood.
- The detailed adapter extension operation list is a required behavior inventory; signature details not present in foundation remain a dispatch/model integration task. Flag unsupported optional features by capabilities, not fabricated successful results.
