# Python · ML · Audio Deterministic Engineering Playbook

Concrete mechanisms to enforce Layers 1–6 of `deterministic-codebase` in Python research, deep learning, and speech/audio repositories (PyTorch, torchaudio, DSP, streaming TTS/ASR/VC/codec pipelines).

---

## 1. Layer 1 — Codebase Shape & Data Contracts
- **Strict module DAG**: separate `domain/` (pure configs, typed manifests, metric definitions, split schemas), `dsp/` (deterministic transforms, STFT/mel, resampling, loudness normalization), `models/` (pure `nn.Module` architectures), `train/` (training/mid-training loops), `eval/` (frozen benchmark & ablation harnesses), and `serve/` (streaming inference). Never let `eval/` import training-set statistics or hyperparameter tuners.
- **Typed configs & validated manifests**: replace untyped dicts and loose `.yaml` keys with frozen `pydantic.BaseModel` or `@dataclass(frozen=True)` schemas (`ConfigDict(extra="forbid")`). Reject unknown keys, invalid sample rates, channel mismatches, or negative durations at parse time.
- **Keep files modular (`<= 600–800 LOC`)**: split monolithic `train.py` / `model.py` scripts into single-responsibility modules with explicit state ownership.

## 2. Layer 2 — Static Analysis & Boundary Gates
- **Formatter & Linter**: `ruff format --check` and `ruff check` with strict rules (`E, F, W, I, B, UP, N, SIM, PTH, ARG, RUF`). Zero warnings in CI.
- **Strict Type Checking**: `pyright --strict` or `mypy --strict` across `domain/`, `dsp/`, `eval/`, and `serve/`.
- **Architecture & Leakage Lint Test**: add a `pytest` architecture test that parses AST imports and fails immediately if:
  - `models/` or `dsp/` reads files directly from disk or mutates global random state,
  - `eval/` imports from `train/` or references `test` split metadata inside any training/mid-training config,
  - any module exceeds the repository LOC ceiling.

## 3. Layer 3 — Contract, Differential, Property & Mutation Tests
- **Audio & Tensor Contract Tests**: assert sample rate (`sr`), mono/stereo shape `(B, T)` or `(B, C, T)`, finite values (`torch.isfinite`), peak amplitude bounds (`<= 1.0`), and alignment between codec frame rate and acoustic hop size.
- **Zero-Leakage Split Proof Test (Mandatory for ML/Audio)**: automatically assert `set(train_speakers).isdisjoint(val_speakers)`, `set(train_speakers).isdisjoint(test_speakers)`, `set(train_utterance_hashes).isdisjoint(test_utterance_hashes)`, and `set(train_transcripts_normalized).isdisjoint(test_transcripts_normalized)` where zero-shot generalization is claimed.
- **Streaming vs. Offline Differential Test (Critical for Real-Time Audio)**: feed an audio stream chunk-by-chunk (e.g., `20 ms`, `40 ms`, `80 ms`, `160 ms`) through the causal streaming pipeline and compare against offline causal inference; assert bounded numerical divergence (`max_abs_diff < eps`), zero click/pop discontinuities across chunk boundaries, and exact output sample count.
- **Property Tests (`hypothesis`)**: verify silence-in → silence-out (or bounded noise floor), scale/gain invariance where expected, deterministic resampling round-trip bounds, and idempotent text/phoneme normalization.
- **Metric Pipeline Sanity / Mutation Test**: inject known degradations (white noise at 0 dB SNR, wrong speaker audio, clipped signal, dropped frames) and verify every evaluation script detects the drop — proving the metric harness itself is not silently broken or saturated.

## 4. Layer 5 — Runtime Determinism, Budgets & Fault Injection
- **Reproducible Seeding Guard**:
  ```python
  import os, random
  import numpy as np
  import torch

  def lock_determinism(seed: int) -> None:
      os.environ["PYTHONHASHSEED"] = str(seed)
      os.environ["CUBLAS_WORKSPACE_CONFIG"] = ":4096:8"
      random.seed(seed)
      np.random.seed(seed)
      torch.manual_seed(seed)
      torch.cuda.manual_seed_all(seed)
      torch.backends.cudnn.deterministic = True
      torch.backends.cudnn.benchmark = False
      torch.use_deterministic_algorithms(True, warn_only=False)
  ```
  Log the exact `seed`, git commit SHA, PyTorch/CUDA/cuDNN version, GPU model, and dataset manifest SHA-256 into every result JSON.
- **TigerStyle Audio Runtime Bounds**: cap every audio duration, KV-cache length, ring buffer capacity, beam width, and decoder step count with explicit compile-time/config constants to eliminate OOM and infinite-generation hallucinations.
- **Adversarial & OOD Stress Harness**: test deterministic fault suites (packet loss / frame drop 5%–30%, SNR 20 dB → -5 dB babble/traffic/reverb, unseen accents/speakers, code-switching, long-form 5–30 min utterances for voice-consistency drift, extreme speech rate 0.7×–1.5×).

## 5. Layer 6 — Fast Inner Loop & One-Command Verify
- **Two Eval Tiers**:
  - `tools/verify.py` (`< 30 s` on CPU): `ruff`, `pyright`, architecture/leakage tests, streaming-vs-offline differential tests, synthetic 3-second smoke forward pass, and metric-mutation sanity checks.
  - `tools/eval_full.py` (GPU/benchmark runner): locked held-out corpus evaluation exporting raw per-utterance + aggregate JSON (`mean`, `std`, `median`, `p95`, `p99`, `p99.9`, `worst-5` cases) — charts and LaTeX tables MUST read directly from these JSON files, never hand-copied numbers.
- **CI Parity**: run `tools/verify.py` on every push via `.github/workflows/ci.yml`.
