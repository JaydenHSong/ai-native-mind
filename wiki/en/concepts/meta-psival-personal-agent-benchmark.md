---
title: "PSIVal — A Long-Horizon Report Card for Personal Agents, Best Pass Rate 27.6%"
category: concepts
tags: [meta, psival, personal-agent, benchmark, long-horizon]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-meta-psival-personal-agent-benchmark.md"
related:
  - "[[concepts/anthropic-claude-duet-ga]]"
  - "[[concepts/persistent-agent]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: medium
---

# PSIVal — A Long-Horizon Report Card for Personal Agents, Best Pass Rate 27.6%

## Start here

This test hands a personal AI months-long errands all at once. Plans keep changing and people move on their own schedules. Even the best AI succeeded only 28 times out of 100, and passed all five tries on a scenario just 5 times. The failures were judgment calls, not math.

## One-line definition

PSIVal — A Long-Horizon Report Card for Personal Agents, Best Pass Rate 27.6%

## Key points

- 37 scenarios unfold over simulated weeks to months — family, health, housing, finance and commerce, with independent actors and interactions the agent cannot observe.
- Best result: Muse Wonder Full passed 27.6% of runs ($23 per rollout); only 5.4% of scenarios passed all five attempts. Wonder 17.8%, Spark 1.3 16.8%, Ember 1.1 10.9% at $0.25.
- Failures were judgment, not facts or math — acting before consent, dropping follow-ups. Even with 256K context, rollouts averaged 1–4 compactions, up to 38.
- Scoring covers behavior quality as well as completion: protecting private information, and penalties for asking questions it could have answered by searching or remembering.
- An internal Meta evaluation with no public leaderboard and only Meta models; the company itself says it does not establish real-world reliability.

## Why it matters

In an era selling always-on proactive agents, PSIVal measures whether you can hand over months of life, not a single task. 27.6% is the most honest number yet for personal agents, and it shows the bottleneck is judgment and follow-through, not memory size.

## Related concepts

- [[concepts/anthropic-claude-duet-ga]]
- [[concepts/persistent-agent]]
- [[concepts/llm-evaluation]]

## Sources

- [Meta PSIVal — 수개월짜리 인생 시뮬레이션에서 최고 개인 에이전트 통과율 27.6% (12-11)](raw/articles/2026-12-12-meta-psival-personal-agent-benchmark.md)
