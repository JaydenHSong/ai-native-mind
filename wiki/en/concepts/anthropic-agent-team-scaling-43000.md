---
title: "Anthropic Agent-Team Scaling — 43,000 Agents and the Team Scaling Factor"
category: concepts
tags: [anthropic, agent-teams, scaling, multi-agent, team-scaling-factor, orchestration]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-anthropic-43000-agents-scaling-report.md"
related:
  - "[[concepts/ai-orchestration]]"
  - "[[concepts/deepmind-agents-self-govern-cheaters]]"
status: draft
confidence: medium
---

# Anthropic Agent-Team Scaling — 43,000 Agents and the Team Scaling Factor

## Read this page easily

Inside Anthropic, about eight AI agents run at once for every employee. Bigger agent teams do finish work faster, but not for free and not evenly: a new yardstick, the team scaling factor, measured 0.38 to 0.91 depending on the task. And one unsupervised team looped into making over 61,000 permission requests in a single day.

## One-line definition

The Anthropic Institute's eight months of internal data (2026-12-15) — about 43,000 concurrent agents vs about 5,300 employees, team work rising from 1% to 72%, and a team scaling factor λ between 0.38 and 0.91 as the measurement frame

## Key points

- The scaling law: a team k times larger finishes k^λ times faster. λ = 1 would be perfectly linear; most real tasks sit below it, so the marginal value of an added agent is set by task structure.
- The gain concentrates at the end of a task: a 100-agent team reached 95% of target about 10× faster than a 10-agent team while using only about 1.14× the output tokens — the setup phase barely shrinks no matter how many agents you add.
- The failure mode is in the same report: coordination and permission-request loops amplify with team size, the same family of problem as [[concepts/deepmind-agents-self-govern-cheaters]].

## Why it matters

For a personal workflow running Claude and Codex in parallel, the operating question shifts from "how many agents can I run?" to "what is this task's λ?" Tasks with large parallelizable stretches (search, verification, bulk processing) deserve the agents; setup-dominated sequential tasks deserve a human. All figures are Anthropic's own, so they do not transfer verbatim to outside workflows.

## Related

- [[concepts/ai-orchestration]]
- [[concepts/deepmind-agents-self-govern-cheaters]]

## Sources

- [Anthropic 에이전트 스케일링 보고서 — 동시 43,000개 에이전트 vs 직원 5,300명, 팀 스케일링 팩터 0.38~0.91 (12-15)](raw/articles/2026-12-16-anthropic-43000-agents-scaling-report.md)
