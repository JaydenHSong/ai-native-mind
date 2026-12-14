---
title: "The Superpowers Evaluation — A Skills Pack Is a Bet on a Model's Weaknesses, and It Expires"
category: concepts
tags: [superpowers, skills, codex, coding-agent, evaluation, harness]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-superpowers-skills-plugin-evaluation.md"
related:
  - "[[tools/superpowers]]"
  - "[[comparisons/claude-code-plugins]]"
  - "[[concepts/harness-engineering]]"
status: draft
confidence: low
---

# The Superpowers Evaluation — A Skills Pack Is a Bet on a Model's Weaknesses, and It Expires

## Start here

Imagine forcing an expert to follow a thick beginner's manual step by step. An independent evaluation did that to coding AIs with the Superpowers skills plugin: the strongest model got worse and cost nearly three times as much per issue, while the weakest model actually improved. A process pack fills a weak model's gaps — and taxes a strong one.

## One-line definition

The Superpowers evaluation — an independent test on 42 real issues where a process-heavy skills plugin cut the strongest model's solve rate from 65.5 to 54.8 percent and raised its median cost per issue from $0.75 to $2.19, while the smallest model improved from 27.4 to 34.5 percent

## Key points

- Setup: Codex, 42 real issues, three models, with and without the plugin, published December 12, 2026.
- Strongest model: solve rate down 10.7 points, median estimated cost per issue up about 2.9x, runtimes up. Mid model: slightly worse. Smallest model: up 7.1 points.
- The pattern is the finding: process scaffolding compensates for a weaker model's planning, then taxes a frontier model that already plans — in tokens, time and apparently judgment.

## Why it matters

These numbers land directly on daily skills and harness operations. Translated into operating rules: version skills packs alongside the model pin, re-measure solve rate and cost per solved issue on a small held-out set at every model upgrade, and drop process that no longer pays. This is the first quantitative counterweight to this wiki's positive [[tools/superpowers]] coverage, so it is flagged — but with 42 issues, one environment (Codex) and secondary reporting, confidence is low, and replication under Claude Code is the follow-up.

## Related concepts

- [[tools/superpowers]]
- [[comparisons/claude-code-plugins]]
- [[concepts/harness-engineering]]

## Sources

- [Superpowers 스킬 플러그인 독립 평가 — 프론티어 코딩 에이전트를 더 나쁘게, 이슈당 비용은 약 3배로](raw/articles/2026-12-14-superpowers-skills-plugin-evaluation.md)
