---
title: "Ollama on Mac — Qwen MoE 15% Faster, a Third Less Memory: the Runtime Race Reaches Kernels"
category: concepts
tags: [ollama, qwen4, metal, mac, m5-max, local-inference, memory]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-ollama-mac-qwen-speed-memory.md"
related:
  - "[[concepts/basalt-qwen-16gb-consumer-gpu]]"
  - "[[concepts/thinking-machines-inkling-2-mini-base]]"
status: draft
confidence: medium
---

# Ollama on Mac — Qwen MoE 15% Faster, a Third Less Memory: the Runtime Race Reaches Kernels

## Start here

Ollama, the program many people use to run AI models on a Mac, improves two ways at once. It runs the Qwen model family up to 15% faster, and the next release uses about a third less memory — room to keep other apps open beside it, or to step up to a larger model on the same machine.

## One-line definition

Ollama Mac runner improvements — new Metal kernels for Qwen MoE expert routing merged (up to 15% faster on an M5 Max in Ollama's own benchmarks) and a release candidate that reads weights through a small disk cache to cut peak memory by about a third, adding Inkling 2 Small and Nemotron Bolt support

## Key points

- The new Metal kernels fuse the expert-routing step and fall back to the old path whenever a kernel declines — a safe way to ship speed.
- The RC reads part of the weights from disk through a small cache instead of mapping the whole table, cutting peak memory for a mid-sized Qwen4 by about a third at the same speed.
- Practically, the question shifts from "does it run" to "how many can run at once" — directly relevant to parallel agents and resident local models on a 128GB unified-memory machine.

## Why it matters

The runtime-layer race seen in [[concepts/basalt-qwen-16gb-consumer-gpu]] is being fought on Mac at kernel and cache level. Even without a model launch, routine updates keep improving local economics — a standing reason to keep the local agent stack's Ollama version current.

## Related concepts

- [[concepts/basalt-qwen-16gb-consumer-gpu]]
- [[concepts/thinking-machines-inkling-2-mini-base]]

## Sources

- [Ollama Mac updates — Qwen MoE up to 15% faster, next release cuts Qwen4 memory by about a third (Dec 14–15)](raw/articles/2026-12-15-ollama-mac-qwen-speed-memory.md)
