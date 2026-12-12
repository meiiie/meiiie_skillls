# Scientific Integrity & Publication Go/No-Go Gates

Run every gate below before claiming a milestone, writing a paper, or declaring a breakthrough. A single red gate blocks the claim until resolved or disclosed explicitly in the limitations section.

---

## Gate 1 — Zero Data Leakage & Split Integrity
- [ ] Train, mid-train, validation, and held-out test manifests are stored with cryptographic hashes (SHA-256).
- [ ] Automated test proves strict disjointness on the generalization axis (e.g., speaker-disjoint, environment-disjoint, sequence-disjoint, transcript-disjoint).
- [ ] Normalization statistics, tokenizers, codebooks, and thresholds are fit **only** on train/validation splits — never on held-out test data.
- [ ] One frozen configuration is evaluated across the entire test suite (no per-sample or per-sequence cherry-picked tuning).

## Gate 2 — Strict League Separation
- [ ] Operating regime is stated verbatim in every table caption: causal vs. non-causal, streaming vs. offline, zero-shot vs. adapted, hardware budget, and training-data regime.
- [ ] Every external baseline cited from literature is marked with its exact original regime and hardware; cross-league comparisons are placed in separate rows/sections, never merged as "apple-to-apple wins".

## Gate 3 — Prior-Art & Novelty Audit
- [ ] Foundational textbooks, seminal papers, and 2024–2026 SOTA papers/repos have been inspected.
- [ ] A **Prior Art vs. Genuine Delta** table lists every inherited component with primary-source citations alongside the exact technical delta contributed by this work.
- [ ] Claims distinguish strictly between *empirical engineering gains*, *architectural/systems inventions*, and *proven mathematical theorems*.

## Gate 4 — Statistical & Deterministic Reproducibility
- [ ] Multi-seed runs (`>= 3–5` seeds for stochastic training/inference, or bit-exact repeatability proof for deterministic systems) report `mean ± std`, `median`, `p95`, `p99`, `p99.9`, and **worst-5** cases.
- [ ] Every result JSON logs: git commit SHA, command line, software/framework/driver versions, hardware model, and random seed(s).
- [ ] Charts and paper tables are generated programmatically from locked JSON/CSV artifacts (zero manual transcription).

## Gate 5 — Ablation & Adversarial Stress Proof
- [ ] Full controlled ablation matrix isolates each proposed module (full system minus component X, plus simple baseline control).
- [ ] Adversarial / OOD stress suite tests harsh degradations (noise, dropouts, packet loss, unseen speakers/domains, long-horizon sequences, injected failure/hallucination rates from 0% to 50%).
- [ ] Metric-pipeline sanity / mutation test proves the evaluation script actually catches known degradations and is not saturated or broken.

## Gate 6 — Deterministic Engineering (`deterministic-codebase`)
- [ ] Core modules stay clean and bounded (e.g., `<= 800 LOC`, clean DAG boundaries, zero dead code).
- [ ] Strict formatter, linter, and static type checks pass with **0 warnings**.
- [ ] Streaming vs. offline differential tests, schema/tensor contract tests, and runtime bounds (queues, buffers, caches, timeouts) pass under a single-command `verify` script mirrored in CI.

## Gate 7 — Chronological Ledger & Honest Limitations
- [ ] `decisions.tsv` records every major iteration — including failed hypotheses and reverted experiments — with columns:
  ```text
  id	date	commit	hypothesis	change_summary	target_metric_before	target_metric_after	side_effects	verdict	notes
  ```
- [ ] Paper and report contain an explicit **"Honest Remaining Limitations & What This Work Does Not Prove"** section naming every remaining failure case, speed gap, or unproven assumption.
- [ ] Double-blind academic naming check passed: no personal/team/repo identifiers leak into double-blind manuscript text.
