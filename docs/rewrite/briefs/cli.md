# CLI/program brief

Own: src/program/** EXCEPT tokenizer/grammar/forms/serve ; src/main.blood. May extend CLI/config/auto_plan/model_registry/quality.

Read Basalt src/program/{cli,generate,bench_main,probe_main,probe_derive,probe_rates,probe_report,quality_suite,auto_plan,gpu_select,model_registry,load_summary,community_row,options}.cpp/hpp, docs/configuration/*.md, docs/running.md, docs/probe.md, current Blood files.

Deliver:
- Full flag/config parser for generate/bench/probe/quality/serve, all common/model/engine/server flags, JSON config v2 model/engine/server with validation/precedence/defaults/auto settings/unknown-key errors, model-specific flag delegation, gpu/gpu-mode/share selection and --gpu-plan JSON, expert tier auto sizing, max-running/kv-pool.
- generate: open pack via artifact, load through dispatch, tokenizer encode prompt/tokens, engine/session prefill then decode loop with sampling/grammar/stop/EOS/logprobs, streamed text/token ids/stats/error codes; --tokens or text prompt file; images via vision.
- bench: fixtures data/bench/<arch>, prefill/decode timing, runs, throughput stats, community/JSON row.
- probe: PROBE commands/rates, backend/memory/expert tier probes, reports.
- quality suite: KLD/PPL/logit metrics.
- serve: start scheduler + HTTP server integration, signals, startup lines, reload/unload, config, idle.
- main.blood entry wiring with exit codes and std services.
Tests for flags/config/generate with tiny mock engine. No intentional failure placeholders. Return APIs.
