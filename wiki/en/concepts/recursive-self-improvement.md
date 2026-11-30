---
title: "Recursive self-improvement (RSI) — the closed loop in which AI improves AI"
category: concepts
tags: [recursive-self-improvement, rsi, deepmind, anthropic, ai-research, compute]
created: 2026-11-30
updated: 2026-11-30
sources:
  - "raw/articles/2026-11-30-deepmind-recursive-self-improvement-ft.md"
  - "raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md"
  - "raw/articles/2026-11-29-aschenbrenner-q3-letter-ai-accelerating-ai-research.md"
related:
  - "[[concepts/deepmind-agents-compute-allocation]]"
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]]"
  - "[[concepts/metr-anthropic-ai-rd-acceleration]]"
  - "[[concepts/amodei-axios-free-will-rebuttal]]"
status: draft
confidence: medium
---

# Recursive self-improvement (RSI) — the closed loop in which AI improves AI

## Start here

**Analogy**: imagine a chef who tastes the dish they cooked, fixes the recipe, cooks again with the fixed recipe, and fixes it again. As the chef gets faster at teaching themselves, their skill climbs on its own. In AI, the chef is "AI helping with the research that builds the next AI." The problem is that if the loop spins too fast, people cannot keep up — and nobody knows where it should stop.

| Term | Meaning |
|------|------|
| **Recursive self-improvement (RSI)** | A closed loop in which AI keeps upgrading itself and getting smarter |
| **Partial acceleration** | AI helps with parts of research (organising data, writing code, running experiments) and speeds it up — not a closed loop |
| **Full self-improvement** | The stage where a new model builds the next model with no human involvement — widely seen as not yet arrived |
| **Waiting period** | A set time to wait after a new model appears before using it in research on the next model |

## One-line definition

Recursive self-improvement (RSI) is a closed loop in which an AI system directly contributes to the research and development that builds its successor model, and that contribution in turn raises its own capabilities. In the last week of November 2026, DeepMind, Anthropic, and Aschenbrenner each described where the loop stands, from different angles.

## Key facts

- **DeepMind's acknowledgement (Nov 29, FT interview)**: DeepMind senior VP Koray Kavukcuoglu said the recent Gemini 4 family — Argon, Carbon, Hydrogen, Neon — and its faster release pace came partly from AI systems helping improve themselves. It is close to the first time a lab senior has said this so directly on the record. He also promised Google would never fully hand oversight of that process to AI, and said reaching AGI remains the lab's "north star." Caveat: Google has published no figures that separate this effect from more compute or ordinary engineering.
- **Aschenbrenner's figures (Nov 24 letter, spread Nov 28)**: as of late August 2026, AI agents at Anthropic worked 19 hours for every researcher hour, and 8× in OpenAI's research division. METR estimates Anthropic's capability-progress rate at roughly 2× the March 2024–October 2025 rate (1.9×, 95% interval 1.5–2.8×). As of September 2026, Anthropic was estimated to devote about 15% of its total compute to internal Claude use. Forecast: three years of past progress (median; range 2–6 years) could happen in a single year in 2027.
- **Amodei's speed limit (Nov 30 essay)**: RSI is a spectrum, not an on-off switch. Tuning chip math or filtering data is mundane; a fully autonomous successor chain is the danger. Proposal: a 60-to-90-day waiting period in which a more capable model cannot be used to raise the capabilities of the next frontier model, with narrow exceptions for alignment and security work. As a voluntary experiment, Anthropic already waits 14 days before using a new frontier model for capabilities research.
- **OpenAI's threshold declaration (earlier)**: OpenAI declared GPT-6.2 Astra the first externally deployed model to meet its High threshold for AI self-improvement. Anthropic's S-1/A says internal estimates suggest future models may imminently meet its threshold for "dramatically accelerated progress attributable to AI."
- **DeepMind's line (Nov 28 collection)**: the same DeepMind senior had said days earlier that full recursive self-improvement is still far away, while also saying agents had been handed part of the compute allocation for Gemini experiments. The position: "partial acceleration is under way; the full closed loop has not arrived."

## Why it matters (solo-developer view)

1. **'AI builds AI' now comes with numbers**: 19 agent-hours per researcher-hour, a 1.9× progress rate, 15% of compute for internal use — these are estimates, but the RSI debate is moving from philosophy to measurable figures.
2. **The planning premise for 2027 is shaking**: if three years of progress land in one year, a one-year roadmap goes stale within months. It is a reason to keep re-asking "what do I build myself, and what do I leave to AI progress?"
3. **Speed limits are entering the timetable**: concrete waiting periods — 14 days, 60–90 days — have appeared. RSI has become a variable in governance and release schedules. Roadmaps that depend on Claude should allow for longer gaps between generations.
4. **Telling 'partial' from 'full' is the practical skill**: research assistance, compute allocation, and code writing are already happening; a fully autonomous successor chain has not arrived — that is the labs' shared line. Knowing where that boundary sits is what separates exaggerated claims from real change.

## Contradiction flag (tension)

- **Aschenbrenner's 'already accelerating' vs DeepMind's and Amodei's 'full RSI is still far away'**: Aschenbrenner sees three years of progress arriving in a single year in 2027, while DeepMind said full recursive self-improvement is still far away, and Amodei drew a line against successive frontier models being created without human oversight. The November 29–30 updates narrowed one side: DeepMind's senior directly acknowledged AI's contribution to self-improvement, and Amodei proposed a concrete speed limit. But DeepMind published no figures separating the effect, and 'help' is a different stage from 'a closed loop.' Where the boundary lies between 'partial acceleration' and 'full self-improvement' remains the open question, and this page keeps tracking it.
- **Amodei's 60-to-90-day proposal vs the 14-day experiment**: the gap between the legislative sketch (60–90 days) and the voluntary experiment (14 days) is large. Fourteen days is a minimum step to break "the tightest loop," not a device that blocks a full closed loop. Treat it as a declaration until follow-ups (Responsible Scaling Policy updates) appear.

## Limitations (stated)

- DeepMind's remarks rest on an interview, with no figures separating the effect — treat them as a company narrative. Confidence medium.
- Aschenbrenner's figures rest on secondary coverage of a leaked letter and are the fund's own estimates. METR's 1.9× is an estimate with a 95% interval of 1.5–2.8×.
- Amodei's 60-to-90-day wait is a legislative sketch, not draft statutory text, and the 14-day wait carries no promise of permanence.

## Related concepts

- [[concepts/deepmind-agents-compute-allocation]] — DeepMind hands agents part of its Gemini experiment compute — the other side of the 'still far away' line
- [[concepts/amodei-pace-the-frontier-part-2]] — the source of the 60-to-90-day proposal and the 14-day experiment
- [[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]] — the 2027 three-years-of-progress forecast, the numerical case for RSI acceleration
- [[concepts/metr-anthropic-ai-rd-acceleration]] — METR's measurement of AI R&D acceleration at Anthropic, the source of the 1.9× estimate
- [[concepts/amodei-axios-free-will-rebuttal]] — Amodei's safety line on recursive self-improvement

## Sources

- [DeepMind senior: 'AI is helping AI research' — the background to the Gemini 4 generation, FT interview (Nov 29)](raw/articles/2026-11-30-deepmind-recursive-self-improvement-ft.md)
- [Amodei's 'Pace the Frontier, Part 2' — six-week pretraining delay, 14-day RSI wait (Nov 30)](raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md)
- [Aschenbrenner's Q3 letter — AI is accelerating AI research, three years of progress in 2027 (Nov 24)](raw/articles/2026-11-29-aschenbrenner-q3-letter-ai-accelerating-ai-research.md)
