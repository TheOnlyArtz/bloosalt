# Serving / HTTP integration report

Implemented pure `basalt.serve` wire serializers, config-v2 subset validation, routing and admission predicates with sibling tests. These are not a complete server: no socket listener, SSE writer lifetime, scheduler bridge, JSON request normalization, streaming cancellation, file-backed totals, or media decoding is provided by this area yet. Do not expose these modules as a production HTTP service without those components.

## Ownership / contract mismatch

The task assigns `src/serve/**` (except dialects), but `CONTRACTS.md` assigns `src/serve` to the serving-engine agent and the actual `basalt.http.serve` entry and pkg/http dependency to an HTTP agent in `src/http`. I only modified the explicitly assigned `src/serve` files; integration must connect `basalt.http` to `basalt.serve` or resolve the ownership conflict before further work. No scheduler stream poll / cancel / tokenizer rendering API is defined by the contracts beyond `scheduler.submit(...) -> u64`; a request ID alone cannot return text, usage, progress, finish reason, or cancellation. A typed event-draining and cancellation seam is required for real OpenAI/Anthropic handlers. No CPU-only process bridge contract is available either.

Blood cannot be run in this environment; tests are unexecuted. The `pkg/http` README and the original Basalt `serve/api/openai.py`, `anthropic.py`, `responses.py`, `config.py`, `security.py` were consulted. `basalt.serve.ServeError` remains separate from the foundation engine error because HTTP validation errors are client-facing 400s and not engine failures.
