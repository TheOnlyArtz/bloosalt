# Dispatch + integration brief

Own: src/model/** (especially new src/model/dispatch.blood and adapter.blood), plus cross-file integration edits anywhere needed to resolve mismatched signatures/references.

Read all completion reports and current files.

Tasks:
1. Create src/model/dispatch.blood with exhaustive public wrappers over LoadedModel/SessionState for load, make_session, decode_window, prefill_chunk, all draft/session capability/room/batch/state/vision functions for all ten variants and aliases; reject mismatched model/session pair typed; resolve arch tag to variant.
2. Ensure every model dir exports exact required Model/Session/functions and matches core/kernels/artifact/scheduler APIs; fix argument/type mismatches, missing helper APIs, namespace paths, mut/move usage, missing pub.
3. Wire scheduler Engine and server/CLI to dispatch; ensure CPU Backend provider is available by default (provide/needs at entry) with no unprovided service.
4. Wire src/scheduler (or basalt.scheduler) and src/http if referenced; map model registry metadata to variants.
5. Add end-to-end pure CPU tests in src/: synthetic tiny pack weights -> load -> session -> prefill/decode -> sample -> checkpoint restore -> dispatch; scheduler multi-request; wiring.
Return public API map and fixes.
