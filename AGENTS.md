# Agent Guidelines

Follow these rules whenever working in `blood-html-template`:

1. **Read the Blood `SKILL.md` before considering any change.**
   Read the upstream Blood skill guide at [skills/blood/SKILL.md](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) (or the matching offline copy shipped with the pinned toolchain under `~/.blood/toolchains/v<version>/share/skill/SKILL.md`) before planning or writing code. Reuse upstream `std` / built-in packages (`std.bytes`, `std.json`, `std.perf`, `verify`, etc.), preserve companion API parity with upstream `http.SafeHtml`, and use current Blood idioms rather than hand-rolling duplicates—this repository is designed for clean upstream incorporation into Blood (`anomalyco/blood#517`, `anomalyco/blood#2562`).

2. **Prefer formal proofs over unit tests unless there is no significant benefit.**
   Use Blood's `verify` package (`verify.Model` + `verify.Sut` state-machine conformance, `verify.Temporal` liveness, `verify.breaks` mutation checks, `verify.property` / `verify.compare` with `verify.ReachTracker`) and exhaustive domain/matrix proofs (see `escape_proof_tests.blood`, `context_proof_tests.blood`, and `budget_vm_proof_tests.blood`) for context-analysis state machines, branch join lattices, SIMD/scalar escaper equivalence, output/iteration/recursion budgets, atomic rollback, PIC/`PathSlot` invariants, and VM-vs-AST differential behavior. Reserve plain unit tests for trivial wiring, one-off public API/contract checks, or exact regression/XSS fixtures where a formal model or property test adds no meaningful coverage.

3. **Benchmark before and after—and push performance forward on every major change.**
   Capture before/after `blood bench --samples 30` benchmarks (and verify zero-allocation hot paths via the `@budget(max_heap_allocs: 0)` tests in `html_template_tests.blood`) on every major change. Do not settle for merely avoiding regressions: actively look for ways to make the engine faster, unless doing so would compromise security, correctness, or functionality.

4. **Preserve fail-closed security and Go `html/template` parity.**
   Never weaken compile-time context rejection (dynamic tag/attribute names, split URL schemes, `srcdoc`, unsafe `<meta content>`, JS `${...}`, ambiguous branch joins) or `Safe*` wrapper confinement for performance or convenience. Any new escaper fast path (SIMD, LUT, fused pipeline, or `SpareWriter` window) must be proven equivalent to the scalar reference oracle across byte/boundary domains and respect output/scratch byte budgets with atomic rollback.

5. **Preserve the external `caps: []` package contract.**
   Keep `caps: []` and zero runtime dependencies (`test_deps` only for `verify`), declare all items in the `html_template` namespace with internals marked `priv`, and keep `std.perf.Bencher` benchmarks and test helpers in `*_tests.blood` so external `caps: []` consumers pass capability and namespace ownership checks (`package_contract_tests.blood`).

6. **Run the full CI verification gate before finishing.**
   Before committing or pushing, run:
   ```sh
   blood check --all-errors
   blood lint
   blood test --engine native
   blood test html_template_tests.blood budget_tests.blood audit_probe_tests.blood --engine vm
   ```
