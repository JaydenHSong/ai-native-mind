---
title: "Inkling 2 Mini Base — Open Weights for a Pre-Post-Training Base Checkpoint"
category: concepts
tags: [thinking-machines, inkling, open-weights, apache-2-0, moe, base-model]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-thinking-machines-inkling-2-mini-base.md"
related:
  - "[[concepts/reflection-open-weight]]"
  - "[[concepts/meta-muse-spark-open]]"
status: draft
confidence: medium
---

# Inkling 2 Mini Base — Open Weights for a Pre-Post-Training Base Checkpoint

## Start here

Instead of a polished assistant, Thinking Machines released the raw material: a model checkpoint from before any assistant training. Researchers can teach it their own way. At about 20 GB, it can run on a single strong graphics card.

## One-line definition

Inkling 2 Mini Base — Open Weights for a Pre-Post-Training Base Checkpoint

## Key points

- Released 2026-12-11 on Hugging Face and Tinker under Apache 2.0. The pre-post-training base of Inkling 2 Mini — no SFT, no chat format, no refusal guardrails.
- Text plus image input with a 512K-token context. Intended as a starting point for custom personas, midtraining recipes, RL and alignment research.
- Looped MoE: of 24 layers, the middle 12 loop three times for 48 effective layer applications; 8 of 128 experts routed per token; 3.4B active per pass, 5.4B across loops, 26.4B total.
- One checkpoint of about 20 GB in mixed NVFP4/MXFP8 — serves on a DGX Spark or 32 GB+ VRAM via vLLM, SGLang or Transformers, with LoRA support. No MLX path confirmed yet.

## Why it matters

Open-weight competition is expanding from shipping polished chatbots to sharing the starting point of training itself. Opening the base changes what alignment and midtraining research can reproduce, and a 20 GB footprint lowers the bar for local experiments.

## Related concepts

- [[concepts/reflection-open-weight]]
- [[concepts/meta-muse-spark-open]]

## Sources

- [Thinking Machines Lab Inkling 2 Mini Base 오픈소스 — 26.4B 루프 MoE 베이스 체크포인트, 512K 컨텍스트·Apache 2.0 (12-11)](raw/articles/2026-12-12-thinking-machines-inkling-2-mini-base.md)
