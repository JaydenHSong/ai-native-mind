---
title: "Bienenelfe-Mini — An Extremely Sparse MoE with 0.65B Active Parameters, on a Laptop at 8GB"
category: concepts
tags: [aleph-alpha, bienenelfe-mini, moe, open-weights, apache-2-0, gguf]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-aleph-alpha-bienenelfe-mini.md"
related:
  - "[[concepts/basalt-qwen-16gb-consumer-gpu]]"
  - "[[concepts/thinking-machines-inkling-2-mini-base]]"
status: draft
confidence: medium
---

# Bienenelfe-Mini — An Extremely Sparse MoE with 0.65B Active Parameters, on a Laptop at 8GB

## Start here

Like a company of a hundred experts that only calls five of them for any given job, this AI switches on just 0.65 billion of its 11.9 billion parts for each token. The file fits on a laptop at 8GB, it runs with a small model's cost, and every training stage's checkpoint is public, so it can also serve as material for further training.

## One-line definition

Bienenelfe-Mini — Aleph Alpha's English-German sparse MoE open-weight model with 11.9B total and 0.65B active parameters, a 262,144-token native context, and checkpoints from several training stages released under Apache 2.0, positioned for research

## Key points

- FP8 weights about 12.2GB, BF16 about 23.8GB, and a GGUF Q4_K_M build of about 8GB aimed at laptops and CPUs. Reasoning and tool calling supported; self-hosting with vLLM is the recommended path.
- Benchmarks are all from Aleph Alpha's own evaluation framework: best result 86.9 on AIME 2026 (English), weakest 5.4 on Humanity's Last Exam Diamond. No independent verification.
- The model card positions it plainly for research and points production users at the larger Bienenelfe 1.1.

## Why it matters

This is the extreme case of the sparse-MoE split between download size and inference cost: active parameters set the bill, so local-running candidates should be judged by active size and quantization builds, not total size. Publishing stage-by-stage checkpoints joins the same 'post-training material' pattern as Inkling 2 Mini Base's open base checkpoint. Korean performance is unknown, which bounds practical use for this wiki's owner.

## Related concepts

- [[concepts/basalt-qwen-16gb-consumer-gpu]]
- [[concepts/thinking-machines-inkling-2-mini-base]]

## Sources

- [Aleph Alpha Bienenelfe-Mini — 11.9B MoE·활성 0.65B, GGUF 8GB로 노트북에서 도는 Apache 2.0 오픈웨이트](raw/articles/2026-12-14-aleph-alpha-bienenelfe-mini.md)
