# Completion pass common rules

Repository: C:/Users/User 1/Downloads/bloosalt. Reference Basalt C++/CUDA/Python: C:/Users/User 1/Projects/basalt. Blood language/std/pkg source and docs: C:/Users/User 1/Downloads/blood.

Blood is NOT installed and must not be installed or run. Validate statically against C:/Users/User 1/Downloads/blood/skills/blood/references/language.md, traps.md, errors.md; docs/blood-style.md, docs/guide/effects.md, testing.md, packages.md; and existing std/pkg .blood source. No C++/CUDA/Python/shell implementation files.

The previous pass left a PARTIAL, NON-RUNNABLE rewrite. Read docs/rewrite/CONTRACTS.md, IMPLEMENTATION.md, audit_syntax.md, audit_completeness.md, audit_semantics.md and reports/ before coding. This pass must implement real working engine behavior, not reports or geometry helpers.

Hard Blood syntax and style rules:
- Dotted namespace per file; no imports/use; refer cross-module by qualified namespace.
- No 'let mut'; locals mutable by default; params read borrow unless 'mut T'/'move T'; call sites pass 'mut x'/'move x'.
- No 'as' casts; use to_u64(), to_i32(), to_f64(), etc.
- No Rust pipe closures; closures are '{ x => body }' or trailing f() { x => body }; zero-arg { => body }.
- No string '+'; use interpolation "$x" / "${expr}" or std text join.
- Option .Some(x)/.None; Result .Ok(x)/.Err(e); '?'/'??'; bare Some/Ok/Err are not expressions.
- needs/fails order: fn f(x: T) -> U needs { S } fails { E }.
- Explicit pub on exported items/fields, priv on hidden. Types UpperCamel, functions snake_case. Comments // and /// only (no /* */).
- Tests in sibling *_tests.blood: test "sentence" { assert cond }.
- Read traps.md and std/pkg source when unsure. Do not invent std APIs.

Engineering rules:
- Edit ONLY your assigned directories/files. Report cross-area mismatches briefly at end in docs/rewrite/reports/completion_<area>.md.
- Preserve competent existing code; replace incomplete placeholders. No TODO/FIXME/empty success stubs or report-only deliverables.
- Implement missing functions and call paths directly. Hardware CUDA/FFmpeg FFI may be a typed seam, but a real pure-Blood CPU/software provider and path must exist and be wired by default for every engine feature needed to load packs, run forward passes, sample, batch, serve and CLI generate.
- No NotImplemented placeholder for operations Basalt supports. Unsupported hardware modes return typed errors; CPU reference paths must work.
- Add sibling tests with concrete numerical/behavioral assertions against Basalt formulas. Do not claim execution/compilation; static review only.
