---
title: "Nemotron 3.5 Decision — A Downloadable Decision Model, 8.49B, 18ms, OpenMDW 1.1"
category: concepts
tags: [nemotron, nvidia, decision-model, open-weights, openmdw, local-inference]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-nvidia-nemotron-3-5-decision.md"
related:
  - "[[concepts/cloudflare-clef-2-open-weight-decision-model]]"
  - "[[concepts/google-gemini-decision-2]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Nemotron 3.5 Decision — A Downloadable Decision Model, 8.49B, 18ms, OpenMDW 1.1

## Read this page easily

This is the grading-only AI you **download and run on your own machine**. NVIDIA published the weights, so repeated judgments (approve or not, route here or there) can finish on your own GPU in about 18 milliseconds instead of calling an internet API. It reads text and data only — no images or video.

## One-line definition

NVIDIA's first decision model (2026-12-15) — 8.49B open weights (Mistral-based, 128K context) returning per-option probabilities for text/JSON input, under the OpenMDW 1.1 license, with a claimed 18 ms median latency on one RTX PRO 6000

## Key points

- NVFP4 (recommended) and BF16 checkpoints on Hugging Face; runs locally with vLLM, SGLang or llama.cpp, or via NIM and clouds. Post-training on your own data is allowed.
- On accuracy it trails Gemini Decision 2 (66 vs 79 on the Decision Index, as reported) — the trade is "on my hardware, with my data, at near-zero marginal cost per call."
- NVIDIA itself warns the returned confidence is not a calibrated probability of correctness; thresholds need separate calibration.

## Why it matters

It is the second open-weight decision model in three days after [[concepts/cloudflare-clef-2-open-weight-decision-model]] — localizing the judgment layer is now a standard hardware-vendor strategy, not one company's experiment. OpenMDW 1.1 allowing commercial use makes internal judging a candidate even at large companies (model-service resale terms need separate checking).

## Related

- [[concepts/cloudflare-clef-2-open-weight-decision-model]]
- [[concepts/google-gemini-decision-2]]
- [[concepts/semantic-decision-engine]]

## Sources

- [NVIDIA Nemotron 3.5 Decision — 내려받아 돌리는 첫 결정 모델, 8.49B·18ms·OpenMDW 1.1 (12-15)](raw/articles/2026-12-16-nvidia-nemotron-3-5-decision.md)
