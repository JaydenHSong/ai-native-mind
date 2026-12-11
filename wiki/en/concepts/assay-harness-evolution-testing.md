---
title: "ASSAY — Testing Harness Edits Where the Agent Fails"
category: concepts
tags: [harness-engineering, agent-evaluation, counterfactual, arxiv, llm-agents]
created: 2026-12-11
updated: 2026-12-11
sources:
  - "raw/articles/2026-12-11-assay-harness-evolution-testing.md"
related:
  - "[[concepts/harness-engineering]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: medium
---

# ASSAY — Testing Harness Edits Where the Agent Fails

## Start here

When you fix the instructions and tools around an AI, it is hard to know whether the fix really helped or the agent just got lucky. ASSAY goes back to the exact point where success and failure split, and runs the fixed and unfixed versions side by side.

## One-line definition

ASSAY — Testing Harness Edits Where the Agent Fails

## Key points

- Problem: a trajectory's final outcome says neither where the run went wrong nor whether an edit caused a later success.
- Method: organize trajectories into a prefix tree to find divergence states, branch paired counterfactual runs with and without the edit from the same state, then keep the edit only if a sequential test on held-out states still shows a gain.
- Results: best score in all eight settings (WebShop, ScienceWorld, AppWorld, GAIA2 × Qwen3.8-27B, DeepSeek V4.1-Flash), on average 5.6 points above the strongest baseline under the same rollout budget.

## Why it matters

The next bottleneck in harness engineering is verification, not edit ideas. Paired experiments at the intervention point turn agent improvement from intuition into measurement.

## Related concepts

- [[concepts/harness-engineering]]
- [[concepts/llm-evaluation]]

## Sources

- [ASSAY 논문 — 하네스 수정을 '실패가 갈리는 지점'에서 반사실로 검증, 8개 설정 전부 최고·평균 +5.6점 (arXiv 2612.17171, 12-10)](raw/articles/2026-12-11-assay-harness-evolution-testing.md)
