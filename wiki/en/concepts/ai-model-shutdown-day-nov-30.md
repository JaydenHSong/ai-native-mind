---
title: "November 30, 2026 — AI shutdown day: Sonnet 4.5, Agent Builder, and five Antigravity models go dark together"
category: concepts
tags: [model-deprecation, claude-sonnet-4-5, openai-agent-builder, antigravity, gemini, api-lifecycle]
created: 2026-11-30
updated: 2026-11-30
sources:
  - "raw/articles/2026-11-30-ai-model-shutdown-day-nov-30.md"
related:
  - "[[concepts/gemini-4-argon]]"
  - "[[tools/claude-code]]"
  - "[[concepts/gpt-6-intelligent-ui]]"
status: draft
confidence: medium
---

# November 30, 2026 — AI shutdown day: Sonnet 4.5, Agent Builder, and five Antigravity models go dark together

## Start here

**Analogy**: imagine three companies closing their doors on the same day, each saying "this model, this tool, no longer works from today." Like three apartment blocks giving notice to move on the same day. Replacements were named, but the move does not happen by itself. Anyone who wrote an old model name into a settings file has to find it and change it by hand.

| Term | Meaning |
|------|------|
| **Model retirement** | A model is removed from the API entirely, so calling that name returns an error |
| **Deprecation** | Advance notice — "we will remove this someday, so migrate early" |
| **Model pinning** | Writing a model name exactly into a settings file and never changing it — convenient, but it breaks at retirement |
| **Automatic rerouting** | Calling an old name quietly answers with a new model — no error, but the answer can change |

## One-line definition

On 2026-11-30, three companies' AI tool and model shutdowns landed on the same day. Anthropic retired Claude Sonnet 4.5 from its API, OpenAI switched off Agent Builder, and Google removed five models from Antigravity. Replacements were named for all of them, but nothing migrates itself.

## Key facts

- **Claude Sonnet 4.5 retires**: claude-sonnet-4-5-20250929 retired from the Claude API on November 30, 2026. Deprecation was announced on September 30, 2026. The undated alias is included, and requests fail across the Claude API, AWS and Google Cloud managed offerings, and Microsoft Foundry. The recommended replacement is Claude Sonnet 5.5. Sonnet 4.6 has no retirement planned before February 17, 2027.
- **OpenAI Agent Builder shuts down**: the visual agent-building tool Agent Builder shut down on November 30, announced June 3, 2026. Evals and reusable prompts shut down with it. Recommended replacements are the Agents SDK and ChatGPT Workspace Agents. Workspace Custom GPTs were given longer — their cutoff was pushed to February 28, 2027.
- **Antigravity loses five models**: Google removed Gemini 4 Argon, Gemini 3.8 Flash, GPT-OSS-120b, Claude Sonnet 4.6, and Claude Opus 4.6 from Antigravity on November 30 — the third date Google set, after November 2 and November 18.
- **Claude Opus 4.8 fast mode ends**: Claude Code's changelog deprecated it on October 30 and removed it on November 30.
- **What follows**: on December 1, Gemini 2.5 API automatic rerouting — requests to gemini-2.5-pro route to gemini-3.8-flash, and gemini-2.5-flash to gemini-3.5-flash-lite, with no error. On December 1, three OpenAI image models shut down (gpt-image-1-mini, gpt-image-1.5, chatgpt-image-latest), replaced by gpt-image-2.6-flare and gpt-image-2.6-sunburst. On December 11, OpenAI shuts down gpt-5, gpt-5-mini, gpt-5-nano, gpt-5-pro, o3, and o3-pro. On December 1, Gemini 4 Carbon's introductory price ends, rising to $4 input and $20 output per million tokens.

## Why it matters (solo-developer view)

1. **Pinned model IDs break as they are**: a model ID sitting in a forgotten settings file fails just as hard. Retirement is not a "warning" — it is an error. Audit every model ID before deploying.
2. **Retirement and automatic rerouting are opposites**: Sonnet 4.5 requests fail outright, while Gemini 2.5 quietly answers with a different model. The second is more dangerous, because the answer can change without any error. Rerouting changes deserve as much attention as retirements.
3. **The same model can retire on different dates per platform**: vendors can move a date at any time, so check official documentation before changing production. The schedule arrives in "this week" units, not "someday" — the December 1 and 11 dates follow immediately.
4. **A tool shutdown hits harder than a model retirement**: when a tool like Agent Builder disappears, every workflow built on it has to be rebuilt. A model swap changes one name; a tool swap changes the structure.

## Limitations (stated)

- Cross-verified across secondary reports (GPTOnline, UltraGamerz, Techbytes), but not checked directly against each vendor's official deprecation documentation. Confidence medium.
- The Gemini 4 Carbon price rise follows the end of an introductory price; the full context of the pricing structure is unconfirmed.

## Related concepts

- [[concepts/gemini-4-argon]] — the original page for Gemini 4 Argon, one of the models removed from Antigravity
- [[tools/claude-code]] — the Claude Code changelog that removed Opus 4.8 fast mode
- [[concepts/gpt-6-intelligent-ui]] — context for OpenAI's model generation changes

## Sources

- [November 30 AI shutdown day — Sonnet 4.5 retires, Agent Builder and five Antigravity models stop (Nov 30)](raw/articles/2026-11-30-ai-model-shutdown-day-nov-30.md)
