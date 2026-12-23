# Program integration status

Implemented release model shape fingerprints, pure-Blood pretokenized-input validation, auto peer/resident/worker planning, log-sum-exp / cross-entropy / full-vocabulary KL / perplexity, a strict starter CLI parser and focused tests. `src/main.blood` now declares Fs for pack opening.

## Blocking seams and outstanding behavior

- The published scheduler contract exposes only `start` and `submit`, not request completion, token events, cancellation, decode output, or a token-drain API. CLI cannot honestly implement generate, bench, probe or quality harnesses through it. Current entry returns exit 1 after successful pack verification rather than pretending that generation succeeded. Integrator must expose a completion/event consumption contract and coordinate scheduler/http ownership before CLI wiring can be completed.
- The upstream `serve` subcommand delegates to Python; the rewrite must instead use `basalt.http.serve` with Net/Clock/Scheduler/Random services and a config v2 parser. Neither server configuration schema nor typed runtime service endpoints are specified in CONTRACTS.md. No config parsing or serving is implemented here.
- `identify_file` uses GGUF metadata keys; packed `gguf_kv` normalization must be confirmed with the artifact owner. Quant-format identification requires per-tensor byte totals and experts.layout; currently the identity's quant field is `?`.
- `auto_pool_workers` uses core/quota-based conservative selection rather than upstream `kernels::cpu::auto_pool_workers`'s precise policy; `file_cache_keep` has no contracted Blood seam. Ensure memory availability accounting matches Basalt before using automatic residency in production.
- Blood compiler is intentionally unavailable; tests and syntax have not been executed. The port is partial, not a complete executable replacement for the original program.
