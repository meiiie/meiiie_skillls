---
name: deterministic-codebase
description: >-
  Use when designing, refactoring, auditing, or hardening a codebase (Rust, Go,
  TypeScript, Python/ML/Audio, or multi-language) so the codebase governs itself
  through deterministic mechanisms instead of prose rules. Activates for
  architecture audits, eliminating agent "slop", enforcing module boundaries,
  building contract/property/differential tests, tightening static analysis,
  speeding up agent verification loops, or converting recurring mistakes into
  hard compiler, lint, or CI gates.
---

# Deterministic Codebase Engineering

> Distilled from Lauren Tan (`@poteto`) — *"All Code Is Slop (Except Mine)"* & the 7-Layer Deterministic Engineering stack (`x.com/poteto/status/2130046873268334977`), paired with *A Philosophy of Software Design*, *TigerStyle*, *Parse, Don't Validate*, and production patterns from `openai/codex`, `zed`, `tigerbeetle`, `ruff`, `biome`, and `tailscale`.

## Core Law: The Inverse Pyramid of Corrections

AI agents amplify the environment they operate in. Adding prose rules (*"remember not to do X"*) is the weakest, most token-expensive fix. Whenever a bug ships or an agent repeats a mistake, **push judgment as far down the deterministic stack as possible**:

```text
Layer 1 (Strongest): Codebase Shape       — Make illegal states & bad patterns unrepresentable
Layer 2:             Static Analysis      — Catch violations before code runs
Layer 3:             Testing              — Integration, golden/snapshot, property, differential, contract, mutation
Layer 4:             Formal Methods       — TLA+ / Stateright / Lean / Z3 for critical state machines
Layer 5:             Runtime & DST        — TigerStyle assertions, bounded resources, deterministic simulation, tracing
Layer 6:             Feedback Loop        — Fast hermetic CI gates, single-command verify, evals
Layer 7 (Last):      Agent Judgment       — Rules, skills, prompts, human review ONLY for what no tool can decide
```

**Rule of thumb**: Never add a Layer 7 prose rule if Layers 1–6 can enforce the invariant deterministically. Any Layer 7 rule/skill you keep MUST be small and backed by an eval proving it improves outcomes.

---

## The 7-Layer Checklist

### 1. Codebase Shape *(The right thing is the easy thing)*
- **Make illegal states unrepresentable**: replace boolean-flag bags (`isLoading`, `isError`, `isIdle`) and stringly-typed IDs with sum types / discriminated unions, typestate wrappers, and refinement types (*Parse, Don't Validate*).
- **Deep modules & clear boundaries**: hide complexity behind small, stable interfaces (*A Philosophy of Software Design*). Break >800–1,000-line God-files into cohesive domain modules with one owner per state.
- **AST codemods over find-and-replace**: use syntax-aware tools (`ast-grep`, `ts-morph`, `rust-analyzer` assists) for repo-wide migrations.
- **Delete dead code & legacy APIs immediately**: agents copy whatever pattern exists in the repo. Zero dead code, zero prototype scripts mixed into production paths.

### 2. Static Analysis *(Catches problems before anything runs)*
- **Strict compiler & lints**: zero-warning builds (`-D warnings`, `strict: true`, `noUncheckedIndexedAccess`, `golangci-lint`, `ruff check`, `pyright --strict` / `mypy --strict`), centralized workspace lints.
- **Automated architecture & import-boundary gates**: enforce crate/package DAG rules in tests or CI (e.g., pure `protocol`/`domain` layers cannot import I/O, HTTP, or UI frameworks; evaluation scripts cannot import test-set label tuners).
- **Unused code & dependency pruning**: run `knip` (TS), `cargo-machete` / `#[deny(dead_code)]` (Rust), `go vet` / `deadcode` (Go), `ruff` + `vulture` (Python).

### 3. Testing *(Checks behavior, invariants, and contracts)*
- **Favor integration & E2E tests** over brittle mock-heavy unit tests.
- **Wire / Schema / Tensor Contract Tests**: auto-generate or assert 1:1 parity across boundaries (Rust `serde` ↔ TypeScript types, Go ↔ TS JSON Schema, Python audio/tensor shape, sample-rate, and dtype contracts).
- **Snapshot & Golden Tests**: lock down parser/renderer/DSP outputs (`insta` in Rust, golden files in Go/TS/Python).
- **Property-Based, Differential & Fuzz Testing**: verify algebraic invariants (idempotency, round-trip, streaming-chunked vs offline-full equivalence) with `proptest`, `cargo-fuzz`, Go `testing.F`, `fast-check`, or `hypothesis`.
- **Mutation Testing**: periodically run `cargo-mutants`, Stryker, `mutmut`, or targeted semantic mutants to verify tests actually kill injected bugs.

### 4. Formal Methods *(Proves behavior on all inputs)*
- Reserve for high-stakes concurrency, protocol, sync, or consensus state machines (session lifecycle, reconnect replay, MVCC shadow-buffers, distributed locks, approval brokers).
- Model state transitions in **TLA+ / Stateright / exhaustive BFS model checkers**, prove tricky library invariants in **Lean / Kani / Z3**, and encode design-by-contract preconditions/postconditions.

### 5. Runtime *(Checks what actually happens in production)*
- **TigerStyle invariants**: assert preconditions, postconditions, and paired invariants (`debug_assert!` / runtime guards); put **explicit upper bounds** on every queue, ring buffer, retry loop, audio frame buffer, and file read.
- **Deterministic Simulation Testing (DST)**: inject virtual time, seeded RNG, and fault-injected network/IO/sensor/audio drops (`turmoil` in Rust, `testing/synctest` in Go 1.24+, deterministic PyTorch/NumPy seeds + synthetic fault injectors) so failures reproduce from a single seed.
- **Observability & safe rollout**: structured tracing spans, latency histograms (p50/p95/p99/p99.9), memory/allocation audits, feature flags, canary boundaries.

### 6. The Feedback Loop *(What makes Layers 1–5 usable by agents)*
- **One-command deterministic verification**: provide a single script (`tools/verify.*` / `just check`) returning exit code 0 only when format, lint, boundaries, contracts, and tests all pass.
- **Sub-minute inner loop**: eliminate slow bottlenecks (separate fast local build/eval profiles from full LTO release or full-corpus training runs).
- **Hermetic CI gates**: every test suite that runs locally MUST also run in CI — never leave a test script out of `.github/workflows/ci.yml`.

### 7. Agent Judgment *(The tiny remaining sliver)*
- Keep `AGENTS.md` / `GEMINI.md` / skills focused exclusively on taste, domain context, and multi-step procedures no compiler or test can decide.
- **Eval your skills & rules**: define 3–5 representative tasks, measure pass rate / revert rate / token cost with and without the rule, and delete rules that do not measurably improve outcomes.

---

## Audit & Hardening Procedure

When applying this skill to any repository, execute these 5 steps in order:

1. **Map & Measure (5 min)**:
   - Measure file sizes (flag God-files >800–1,000 LOC), crate/package dependency graph, CI coverage, build/test wall-clock latency, and cross-language or train/eval boundary files.
2. **Identify the Top 3 Non-Deterministic Leaks**:
   - Where can an agent silently break the system or corrupt scientific results today? (Common culprits: hand-synced cross-language types, missing CI test step, unguarded cross-layer imports, train/test data leakage, unseeded RNG/CUDA non-determinism, unbounded buffers/queues, slow feedback loop causing skipped verification.)
3. **Consult the Language Playbook**:
   - Read [references/rust-go-ts-playbook.md](references/rust-go-ts-playbook.md) for Rust, Go, and TypeScript recipes.
   - Read [references/python-ml-audio-playbook.md](references/python-ml-audio-playbook.md) for Python, PyTorch, ML, and Audio/Speech engineering recipes.
4. **Encode Fixes at the Lowest Layer First**:
   - Ship concrete code changes — compiler/lint settings, architecture boundary tests, wire/tensor contract tests, differential/property tests, zero-leakage split guards, TigerStyle runtime bounds, fast profiles, and a single `verify` command + CI gate.
5. **Verify End-to-End**:
   - Run the newly created `verify` gate to prove 0 warnings and 100% pass. Report concrete before/after metrics (build/iteration latency, enforced invariants, tests added, CI gaps closed).
