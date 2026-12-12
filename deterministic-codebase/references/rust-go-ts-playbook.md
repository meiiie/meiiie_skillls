# Rust · Go · TypeScript Deterministic Engineering Playbook

Concrete patterns synthesized from *A Philosophy of Software Design* (Ousterhout), *TigerStyle* (TigerBeetle), *Parse, Don't Validate* (Alexis King), *Designing Data-Intensive Applications* (Kleppmann), *The Rust Performance Book*, and canonical OSS repos (`openai/codex`, `zed-industries/zed`, `tigerbeetle/tigerbeetle`, `astral-sh/ruff`, `biomejs/biome`, `tailscale/tailscale`).

---

## 1. Rust Playbook (`codex` / `zed` / `ruff` / TigerStyle)

### Workspace Lints & Hygiene (`Cargo.toml`)
```toml
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
dbg_macro = "warn"
todo = "warn"
unimplemented = "warn"
```
Every member crate inherits with `[lints]\nworkspace = true`.

### Fast Inner Loop vs Production Release Profiles
Never force thin-LTO / `codegen-units = 1` on local iteration:
```toml
[profile.release]
opt-level = 3
lto = "thin"
codegen-units = 1
strip = "symbols"

[profile.release-fast]
inherits = "release"
lto = false
codegen-units = 16
incremental = true
strip = "none"
```
For single-binary apps embedding a web bundle (`rust-embed`), expose an opt-in env override (`APP_WEB_DIR`) with strict `canonicalize()` + `starts_with(&root)` containment so UI changes reload in seconds without relinking Rust.

### Rust ↔ TypeScript Wire Contract Parity
- **Option A (`ts-rs`, used by `openai/codex`)**: derive `#[derive(TS)]` on protocol types and run a CI step asserting `git diff --exit-code` on generated `.ts` bindings.
- **Option B (Zero-dependency Contract Test)**: write a Rust integration test that serializes every protocol enum variant and key struct via `serde_json` and asserts every wire literal & camelCase field name is present in `web/src/types.ts`. Fails `cargo test` immediately on drift.

### Architecture Boundary Test (Zero External Tools)
Parse `crates/*/Cargo.toml` inside a workspace integration test and assert the strict crate DAG (e.g., `protocol` has zero async/DB/HTTP deps; `vault` never depends on `server` or `adapter`; `core` never depends on `axum`).

### Testing & Runtime Invariants
- **Differential testing**: compare streaming/incremental parsers (e.g., byte-offset JSONL tailer) against full-file parses across all 1-byte / mid-UTF-8 chunk splits.
- **Property & snapshot testing**: `proptest` for parsers/normalizers (idempotency `f(f(x)) == f(x)`), `insta` for golden outputs, `cargo-mutants` for test suite strength.
- **TigerStyle runtime assertions**: bound every ring buffer (`CAP = 1024`), file read (`MAX_BYTES`), and retry loop; assert monotonic `seq` and state transitions.
- **DST**: use `turmoil` or deterministic single-seed virtual clocks + fault injectors when testing multi-node network partitions, retries, sensor drops, and reconnect storms.

---

## 2. Go Playbook (`tailscale` / `caddy` / Go 1.24+)

### Codebase Shape & Boundaries
- **Accept interfaces, return structs**: define tiny 1–3 method interfaces at the **consumer** package, never bloated upfront provider interfaces.
- **Explicit lifecycle**: every goroutine has an explicit owner, `context.Context` cancellation path, and bounded channel/semaphore capacity. Never spawn fire-and-forget goroutines.
- **Zero-value usability**: design structs so the zero value is valid or enforce construction via unexported fields + `NewX(...) (X, error)` returning validated values.

### Static Analysis & Boundary Enforcement
- Run `golangci-lint` with `errcheck`, `staticcheck`, `exhaustive` (switch exhaustiveness on enums!), `depguard` (forbidden cross-layer imports), `bodyclose`, `wrapcheck`, and `govulncheck`.
- Prune dead code with `golang.org/x/tools/cmd/deadcode`.

### Testing & Determinism
- Always run `go test -race ./...` in CI.
- Use native Go fuzzing (`func FuzzParser(f *testing.F)`) for wire decoders, path normalizers, and JSONL/framing parsers.
- Use **Go `testing/synctest`** (Go 1.24+) for deterministic virtual-clock testing of timers, heartbeats, backoff loops, and reconnects without `time.Sleep` flakiness.
- Use golden files (`-update` flag) for CLI/protocol output parity.

---

## 3. TypeScript Playbook (`biome` / `knip` / Pure Domain Core)

### Compiler Strictness (`tsconfig.json`)
```json
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitOverride": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true
  }
}
```
Adopt `noUncheckedIndexedAccess` incrementally if retrofitting a large app; turn on `noFallthroughCasesInSwitch` and `noImplicitOverride` immediately.

### Pure `domain/` Boundary
- Keep state machines, parsers, diff builders, streaming markdown healers, and model catalog selectors in `src/domain/` with **zero imports** from React, DOM APIs, or UI components.
- Enforce that boundary automatically in tests/CI so UI components stay thin presentation layers and domain logic runs in milliseconds under `node --test`.

### Eliminating React & CSS Slop
- Prefer derived values during render and event handlers over tangled `useEffect` sync chains.
- Enforce mobile/responsive grid invariants (`grid-cols-1`, `min-w-0`, `[overflow-wrap:anywhere]`) and verify `documentElement.scrollWidth <= window.innerWidth` in automated Playwright visual checks (`390×844` + `1280×860`).
- Prune unused files, exports, and dependencies with **`knip`**; lint/format at sub-second speed with **`biome`** or **`oxlint`**.
- Use AST codemods (`ast-grep`, `ts-morph`) for repo-wide refactors rather than brittle regex replacements.

---

## 4. Layer 7 Eval Rubric (For Rules & Skills)

Before keeping any prose rule or skill permanently:
1. **Can Layers 1–6 catch this instead?** If yes → delete the prose rule and implement the compiler/lint/test check.
2. **Signal test**: Run 3 representative tasks with and without the skill; verify measurable improvement in first-try pass rate, lower diff churn, or fewer tokens.
3. **Freshness**: Delete obsolete rules whenever legacy code or workarounds are removed.
