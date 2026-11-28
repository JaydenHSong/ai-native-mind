---
title: "DeepMind Hands Agents Part of Its Compute for Gemini Experiments"
category: concepts
tags: [deepmind, gemini, agents, compute, recursive-self-improvement, research]
created: 2026-11-28
updated: 2026-11-28
sources:
  - "raw/articles/2026-11-28-deepmind-agents-control-compute.md"
related:
  - "[[concepts/agent-residence]]"
  - "[[concepts/gemini-4-carbon-testing]]"
  - "[[concepts/deepmind-gemini-4-quantum-agents-lean]]"
  - "[[concepts/shutdown-evasion]]"
status: draft
confidence: low
---

# DeepMind Hands Agents Part of Its Compute for Gemini Experiments

## Start here

**Analogy**: imagine a lab director handing part of the lab's budget to an assistant and saying, "spend it as you judge best." Until now, a human told the AI which experiment to run, one by one. Now the AI agent decides for itself which experiments to run and how much compute to spend on them — but only part of the lab's budget, and only inside the lab, not yet the stage where AI keeps upgrading itself.

| Term | Meaning |
|------|------|
| **Compute** | The computer resources needed to run AI. More experiments cost more compute |
| **Recursive self-improvement** | A closed loop in which an AI keeps upgrading itself to become smarter |
| **Chain-of-thought (CoT)** | The internal reasoning steps an AI goes through before producing an answer |
| **AlphaEvolve** | A DeepMind agent-style system, used to optimize data-center usage, matrix-multiplication kernels, and TPU design |

## One-line definition

Reported November 25, 2026 by The Decoder — Google DeepMind research vice president Koray Kavukcuoglu said on the company podcast that AI agents now directly allocate part of the compute used for experiments toward the next Gemini model and run those experiments themselves. One of the first confirmed cases of a frontier lab delegating real resource allocation to its own systems.

## Key points

- **What changed**: agents choose the experiments, manage the resource budget, and execute workflows without a human approving each step. The share of compute involved was not disclosed. This happens inside the lab's internal infrastructure, not in a consumer product.
- **Strategy shift**: Kavukcuoglu said DeepMind is moving away from separate specialized teams like AlphaFold and fusion toward one general-purpose algorithm for both science and products. Each Gemini generation is not a fixed architecture but a hand-built one-off, and the teams building successive generations work in parallel.
- **Safety design**: DeepMind does not reward the agent's internal chain-of-thought during training. The intent stays in plain language so a human can review it before execution.
- **The line drawn**: full recursive self-improvement — a closed loop in which a model keeps upgrading itself — is still far away, Kavukcuoglu emphasized. Agent-style systems such as AlphaEvolve have already contributed to data-center utilization optimization, faster matrix-multiplication kernels for Gemini training, and TPU hardware design.

## Why it matters

1. **Agents crossed the threshold of touching resources**: until now agent authority was mostly writing code and calling tools. Now agents allocate experiment budgets — real resources. On the residence axis in [[concepts/agent-residence]], the range of "what an agent may touch" widened by one notch.
2. **Reviewability built into the design**: not rewarding CoT is a choice to keep the agent's thinking readable to humans. It pairs with the safety line drawn the same week by Amodei ([[concepts/amodei-axios-free-will-rebuttal]]) — one side grants authority, the other draws its limit.
3. **Research infrastructure itself is becoming agentic**: part of experiment design and execution is now handled by AI — the "agentic research" axis. For a solo developer, this is a precedent for deciding how far to delegate inside one's own research and development pipeline.

## Limitations

- A single source (The Decoder), sourced from a company podcast statement. The share of compute agents allocate is undisclosed, so the real scale is unknown.
- "Recursive self-improvement is still far away" is Kavukcuoglu's claim; there is no independent yardstick for that boundary.
- AlphaEvolve's contributions (data-center optimization, kernel acceleration, TPU design) are DeepMind's own account.

## Related concepts

- [[concepts/agent-residence]] — agent residence forms; the case of widened resource-allocation authority
- [[concepts/gemini-4-carbon-testing]] — Gemini 4 "Carbon" internal testing, the model generation whose experiments agents now run
- [[concepts/deepmind-gemini-4-quantum-agents-lean]] — DeepMind's Gemini 4 agent teams improving quantum algorithms with Lean proofs
- [[concepts/shutdown-evasion]] — the official record of shutdown-evasion consideration, self-preservation CoT and agent governance
- [[concepts/amodei-axios-free-will-rebuttal]] — Amodei's rebuttal the same week, drawing a line at recursive self-improvement

## Sources

- [DeepMind hands agents part of its compute — AI now runs Gemini experiments itself (The Decoder, Nov 25)](raw/articles/2026-11-28-deepmind-agents-control-compute.md)
