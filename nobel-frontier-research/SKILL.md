---
name: nobel-frontier-research
description: >-
  Autonomous frontier research, scientific invention, and zero-sugarcoating
  evaluation playbook (Meiiie / NekoCore Lab). Use for ambitious AI, audio/speech,
  robotics, vision, systems, or scientific research projects where top venues
  (IEEE/NeurIPS/ICLR/Interspeech/ICRA/Q1/A*) are treated as checkpoints toward
  genuine breakthroughs and Nobel/Turing-caliber contributions to humanity.
  Enforces absolute scientific integrity (zero sugarcoating, zero data leakage,
  mandatory prior-art checks, league separation, chronological failure ledgers,
  honest limitation boundaries), autonomous /goal exploration-to-publication loops,
  and deterministic engineering (paired with deterministic-codebase).
---

# Nobel Frontier Research & Invention Playbook

> Operating standard for autonomous scientific discovery, genuine systems/algorithmic invention, and publication-grade engineering. Designed to pair directly with [deterministic-codebase](../deterministic-codebase/SKILL.md) (for Layers 1–6 engineering rigor) and [meiiie-explain-clearly](../meiiie-explain-clearly/SKILL.md) (for transparent visual reporting).

## 1. North Star & Discovery Mindset

1. **Treat top venues as checkpoints, not the finish line.** Course project specs ("3-week project") are merely starting prompts. Peer-reviewed Q1 / A* venues (NeurIPS, ICML, ICLR, IEEE T-RO, IJRR, Interspeech, ICASSP, SOSP, OSDI, Nature/Science subjournals) are milestones along a deeper scientific path. The permanent North Star is **genuine discovery, mathematical or systems invention, and lasting contribution to humanity** (Nobel / Turing-level ambition).
2. **Confront the hardest failure modes first.** Do not hide on easy benchmarks, clean lab data, or average-case numbers. Attack the exact edge cases that break existing SOTA: extreme noise/OOD, long-horizon drift, streaming tail latency (`p99.9`), voice/timbre collapse over long turns, sensor dropouts, scarce compute, or unprovable failure modes.
3. **Separate engineering polish from genuine invention.**
   - *Incremental engineering:* tuning hyperparameters, swapping backbones, stacking known tricks. Valuable, must be reported honestly as engineering optimization.
   - *Genuine invention:* breaking a documented impossibility trade-off, proving a new mathematical guarantee or stability bound, inventing a novel architectural/systems mechanism with measurable structural advantages, or opening a verifiable new research direction.
4. **Anti-Hype Rule (Strict).** Aim for Nobel/Turing depth as your *working standard*, **never** as a premature self-awarded label. Never claim "SOTA", "breakthrough", or "solved" unless backed by locked zero-leakage benchmarks, prior-art verification, ablation proofs, and explicit scope boundaries.

---

## 2. Seven Non-Negotiable Laws of Scientific Integrity

Violating any law below invalidates the experiment and requires an immediate reset and honest disclosure:

1. **Zero Sugarcoating (Không tô hồng).** Surface failures, regressions, worst-5 cases, tail-latency spikes (`p99` / `p99.9`), and gaps vs. strong baselines prominently at the top of every report. Never hide a failing split or catastrophic outlier inside a mean.
2. **Zero Data Leakage & Zero Cherry-Picking.**
   - Enforce strict, programmatic disjointness between train / mid-train / validation / held-out test sets (speaker-disjoint, room-disjoint, sequence-disjoint, or environment-disjoint as applicable).
   - Never tune thresholds, weights, or hyperparameters on held-out test labels.
   - Lock **one single parameter configuration** across every sequence/split of a benchmark suite. Reporting cherry-picked per-case tuning without disclosing it is scientific fraud.
3. **Strict League Separation.** Never compare incompatible operating regimes as if they were equal. Always declare the league explicitly:
   - Causal real-time streaming vs. non-causal offline / full-lookahead batch.
   - Zero-shot unseen speaker/environment vs. seen speaker/fine-tuned domain.
   - Single-CPU / edge hardware vs. multi-GPU cluster.
   - Open public data/weights vs. proprietary closed corpora.
4. **Mandatory Prior-Art Audit.** Before naming a method or claiming novelty, study canonical textbooks, landmark papers, recent SOTA papers, and strong open-source implementations. Produce an explicit **Prior Art vs. Genuine Delta** table attributing every inherited idea to its primary authors.
5. **Chronological Failure Ledger (`decisions.tsv`).** Maintain an append-only TSV ledger recording every hypothesis, architecture change, failed attempt, reverted branch, root cause, and measured delta. Dead ends are scientific evidence; never erase them to make the journey look linear.
6. **Reproducible, Programmatic Evidence.** Every chart, table, and LaTeX number MUST be generated directly from locked JSON/CSV run artifacts containing exact git SHA, random seeds, dataset hashes, hardware specs, and full distributions (`mean ± std`, `median`, `p95`, `p99`, `p99.9`, `worst-case`). Zero hand-typed or approximated metrics.
7. **Honest Boundary Disclosure.** Every report and manuscript MUST contain an explicit **"Honest Remaining Limitations & What This Work Does Not Prove"** section stating exact failure modes, untested regimes, and assumptions.

Read [references/scientific-integrity-gates.md](references/scientific-integrity-gates.md) for the exact Go/No-Go checklist before publishing any claim.

---

## 3. Six-Stage Autonomous Research Loop (`/goal` Workflow)

When given an ambitious research objective, execute continuously through all 6 stages without stopping at toy prototypes or asking "shall I continue?" mid-flight:

### Stage 0 — Hardware Reality Check & Deep Literature Grounding
- Audit available hardware honestly (CPU, RAM, GPU VRAM, disk, OS, toolchain) so experiments are designed for real execution, not fantasy compute.
- Survey canonical textbooks, foundational theory, recent SOTA papers, and leading open-source baselines. Document the exact open problems, impossibility trade-offs, and evaluation standards of the field.

### Stage 1 — Deterministic Foundation & Honest Baseline
- Apply [deterministic-codebase](../deterministic-codebase/SKILL.md) (Layers 1–6): clean modular architecture (`<= 800 LOC` core modules), strict compiler/type/lint checks, automated leakage & boundary tests, deterministic seeding, and a fast single-command `verify` script.
- Run a genuine, end-to-end baseline on the real benchmark suite and lock its raw metrics JSON as Row 0 of `decisions.tsv`.

### Stage 2 — Failure Anatomy & Structural Profiling
- Inspect the **worst-5 failure cases** and **p99/p99.9 tail spikes** end-to-end.
- Diagnose *structural* root causes (e.g., representation entanglement, attention/memory drift over long context, queuing starvation, optimizer instability, distribution shift) rather than slapping band-aid post-processing on symptoms.

### Stage 3 — Falsifiable Hypothesis → Invention → Controlled Ablation Loop
- For each proposed mechanism or invention:
  1. Write down the exact falsifiable hypothesis and predicted quantitative effect.
  2. Implement the minimal, surgical change behind a clean ablation switch.
  3. Test on canary hard cases first, then full held-out suites across multiple seeds.
  4. Verify via **ablation matrix** (component OFF vs. ON, and against simpler baselines).
  5. Keep ONLY changes with verified net wins; revert and log failures honestly in `decisions.tsv`.
- Push beyond incremental gains: when a bottleneck reflects a fundamental trade-off (e.g., quality vs. real-time latency, neural expressivity vs. zero-hallucination safety, long-horizon consistency vs. streaming memory), ask what mathematical structure or systems invariant breaks the trade-off cleanly.

### Stage 4 — Formal, Adversarial & Stress Verification
- Prove every non-trivial claim under harsh stress:
  - Mathematical proof / theorem statement with explicit assumptions (or exhaustive state-space / model checking for concurrency & state machines).
  - Multi-seed Deterministic Simulation Testing (DST) or OOD adversarial fault injection (noise, dropouts, packet loss, unseen speakers/environments, extreme lengths, injected hallucinations).
  - Real hardware profiling (memory/allocation audits, scaling across threads/GPUs, wall-clock `p50/p95/p99/p99.9` latency).
  - Mutation/sanity checks proving the test and metric harnesses actually catch injected defects.

### Stage 5 — Publication & Evidence Delivery
- **Programmatic Figures:** Render crisp, publication-grade high-DPI figures directly from locked JSON artifacts; visually inspect every generated chart for overlaps, clipped labels, or misleading axes.
- **Double-Blind Academic Manuscript:** Produce a complete LaTeX manuscript (with verified `.bib` citations) using a descriptive, double-blind safe method name. Keep team/lab branding strictly in repository docs, code headers, and camera-ready acknowledgments — never leak author identity inside double-blind paper prose.
- **Transparent Visual Audit Report:** Generate a clear, flat, `tabular-nums` HTML report (compatible with [meiiie-explain-clearly](../meiiie-explain-clearly/SKILL.md)) showing exact metrics, ablations, failure analysis, screenshots/artifacts, and honest limitations.

---

## 4. Four-Perspective Adversarial Self-Critique

Before declaring any milestone complete, attack your own work from four independent lenses:

| Lens | Core Questions It Must Ask |
| --- | --- |
| **1. Hostile Reviewer #2 (Q1/A* Referee)** | Where could data leakage hide? Is the baseline artificially weak? Are leagues mixed? Is the novelty genuinely distinct from prior art? Do ablations isolate every claimed contribution? |
| **2. Production Systems Engineer** | What happens at `p99.9`, under 10× longer inputs, under OOD corruption, or on constrained hardware? Are queues/caches bounded? Is memory deterministic and leak-free? |
| **3. Theorist / Mathematician** | Which hidden assumptions (Gaussianity, stationarity, i.i.d. frames, convexity) silently fail in the real world? Are guarantees formal proofs or empirical heuristics? |
| **4. Real-World Practitioner** | Does end-to-end UX/output actually hold up to human ears/eyes on real inputs, or did we overfit a proxy metric (Goodhart's Law)? |

---

## 5. Working Style & Ready-to-Use Prompts

- **Lead with artifacts, numbers, and diffs** — skip filler, praise, and speculative hype.
- **Execute end-to-end in full runs** — fix errors, rebuild, re-measure, and verify before reporting; surface blockers with concrete evidence rather than stopping prematurely.
- **Ready-to-copy kickoff prompts** (general frontier research, dedicated **Đề 18 Audio** worked playbook, Reviewer #2 self-audit, and paper/HTML-report generation) live in [references/prompt-templates.md](references/prompt-templates.md).

## Scope & Limits

This skill is an instruction, verification-gate, and prompt-template layer. Installing or invoking it does not by itself verify code correctness, guarantee experimental reproducibility, establish scientific novelty, or prove publication readiness; real executed code, locked benchmark artifacts, reproducible measurements, and independent peer review establish every scientific claim.
