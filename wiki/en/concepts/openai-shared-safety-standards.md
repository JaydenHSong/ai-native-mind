---
title: "OpenAI's shared safety-standards proposal — a superintelligence ceiling, perplexity thresholds, and a September training pause (Nov 30)"
category: concepts
tags: [openai, superintelligence, ai-governance, safety-standards, perplexity, pace-the-frontier]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md"
related:
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/openai-perplexity-intelligence-pacing]]"
  - "[[concepts/recursive-self-improvement]]"
status: draft
confidence: medium
---

# OpenAI's shared safety-standards proposal — a superintelligence ceiling, perplexity thresholds, and a September training pause (Nov 30)

## Start here

**Analogy**: imagine one race-car team (OpenAI) saying, "let's agree among ourselves on a speed limit, and let's all use the same speedometer (perplexity)." But the proposal says nothing about how many km/h the limit is, or what happens to anyone who breaks it. Compared with Anthropic's proposal the same day — make it law — this one is far looser.

| Term | Meaning |
|------|------|
| **Superintelligence** | AI that exceeds human ability across most cognitive tasks |
| **Perplexity** | A number measuring how well a model predicts the next token — lower means smarter |
| **Capability threshold** | A line that says "prove your safeguards first before you cross this" |
| **Monitorability** | How far humans can look inside a model and understand what it is doing |
| **Proof-before-progress** | The principle of proving safety before moving to the next step |

## One-line definition

On 2026-11-30, OpenAI co-founders Sam Altman and Greg Brockman published 'People must remain in control of the future,' proposing shared industry standards: an evolving ceiling on how much smarter superintelligence may become than people, and a requirement to demonstrate adequate safeguards before crossing each new capability threshold.

## Key facts

- **Two principles**: (1) an evolving ceiling on how smart superintelligence becomes relative to people — loosening as confidence in safety, security, and alignment techniques grows and as human capabilities increase. (2) Proof-before-progress — before a developer may move a model past a given capability threshold, it must demonstrate adequate safeguards.
- **The yardstick**: perplexity (how well a model predicts the next token) is proposed as the closest proxy for model IQ. The test for passing the first threshold is monitorability — because models have become harder to monitor as they have grown more capable. The basis is chief scientist Jakub Pachocki's November 22 essay, 'Perplexity and Intelligence.' His published internal log-perplexity figures: GPT-3.5 about 0.99, GPT-4 about 0.91, below 0.8 associated with transformative cybersecurity and mathematics capabilities, and the 0.68–0.70 window expected to hold further capabilities.
- **The September pause, disclosed**: OpenAI said it paused training and evaluation of its most capable models in September for safety and security work — in the same vein as the August pause of frontier RL over cyber risk. In the company's words, a decision with a real competitive cost.
- **The limits**: no numbers, no timelines, no enforcement. Pachocki himself concedes that perplexity is hard to compare across labs and misses gains from techniques like chain-of-thought reasoning. The published figures come from OpenAI's internal codebase and cannot be verified externally.
- **The pledge**: "We would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future."

## Amodei's proposal vs OpenAI's

| Axis | Amodei (Anthropic, Nov 30) | Altman and Brockman (OpenAI, Nov 30) |
|---|---|---|
| **Form** | Calls for legislation in Congress | Proposes voluntary industry agreement |
| **RSI speed limit** | A mandatory 60-to-90-day wait | Not mentioned |
| **Enforcement** | A new agency, CAISSI, with power to block releases | No enforcement body |
| **Yardstick** | Capability thresholds plus safety and security requirements (concedes the yardstick is missing) | Perplexity plus monitorability (concedes cross-lab comparison is hard) |
| **Voluntary steps** | A 14-day wait experiment, 100+ researchers moved, a six-week delay | The September training and evaluation pause, disclosed |
| **Specificity** | Five legislative principles | Two principles, no numbers |

## Why it matters (solo-developer view)

1. **Two labs agreed on 'pacing' on the same day**: Amodei's legislative proposal and OpenAI's voluntary one point the same way at different strengths. The frontier-speed debate has moved from 'whether' to 'how it is enforced.'
2. **Perplexity became a public yardstick for capability**: GPT-3.5 at 0.99, GPT-4 at 0.91, below 0.8 transformative — a rare public look at the internal numbers labs use to judge model capability.
3. **A September pause is now public**: OpenAI also stopped training its most capable models for safety. 'Pausing' may be becoming industry practice rather than a competitive sacrifice.
4. **Effectiveness is still at the declaration stage**: with no numbers, timelines, or enforcement, whether the proposal becomes a real constraint depends on follow-ups — published evaluation criteria, inter-lab agreement.

## Contradiction flag (tension)

- **'Shared standards' vs unverifiable numbers**: the perplexity figures OpenAI proposes as a shared yardstick come from its own internal codebase and cannot be reproduced externally. For a standard to be shared, the measurement method has to be public first.
- **The opacity of the September pause**: the pause's duration, scope, and restart date were not disclosed. It contrasts with Amodei's six-week delay, which came with a concrete calendar.

## Limitations (stated)

- This page is organised from secondary reports (TechCrunch, ThinkFacility, Unite.ai) cross-checked against each other, not from OpenAI's original post. Quotations follow the reports' rendering. Confidence medium.
- Pachocki's perplexity figures are internal measurements, and the capability predictions below 0.8 are estimates.

## Related concepts

- [[concepts/amodei-pace-the-frontier-part-2]] — Amodei's legislative proposal from the same day, the comparison target
- [[concepts/openai-perplexity-intelligence-pacing]] — Pachocki's November 22 perplexity speed-limit proposal, the basis of this document
- [[concepts/recursive-self-improvement]] — the concept axis of the RSI speed-limit debate
- [[concepts/claude-lattice-crypto-quantum-attack]] — Anthropic's lattice-crypto research from the same day, evidence of AI discovery

## Sources

- [OpenAI's 'People must remain in control' — a shared safety-standards proposal for superintelligence, and a September training pause disclosed (Nov 30)](raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md)
