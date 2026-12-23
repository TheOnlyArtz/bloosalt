# Remediation agent 23 — program / serving

Static review only; Blood is not installed and was not executed. Read `docs/rewrite/{CONTRACTS,audit_syntax,audit_semantics,audit_completeness}.md` and the specified Blood language/style/effects/testing/package references. Concurrent edits in model and artifact modules were left untouched.

## Changes

- `src/program/serve/protocol.blood`: corrected integer-token `BGEN <slot> <limit> <ids>` (previously parsed slot as generation limit), added `BSTOP <slot>`, applied strict arity and positive-limit checks. Framed/image command payloads are rejected by this line parser rather than guessed. Added batch slot, stop, malformed/trailing-field regression tests in sibling `protocol_tests.blood`.
- `src/serve/routing.blood`: recognized `GET /api/health` and `GET /metrics`; sibling tests check method gating.

## Outstanding integration blockers (not silently represented as working)

The audits' P0 items are not fixed by this patch: no operative dispatch/model-backed scheduler, no HTTP transport or event drain, and CLI still cannot generate/serve; the user-requested complete rewrite cannot be claimed. In particular `BGENI`, `SGENI`, `GENI`, `GENT` and friends require the separate framed/image payload parser, request options, and actual scheduler admission; these are intentionally rejected by the integer-only parser. Routing recognition does not serve metrics without an HTTP handler. Grammar is still literal-only, JSON schema cannot be advertised as implemented; GGUF tokenizer metadata has not been integrated. Avoid wiring these entry points as success until their dependencies are supplied. The protocol's `Generate` enum currently has only `batch: bool` and cannot express solo-slot semantics distinct from batch admission; add an explicit mode at the consuming scheduler seam.
