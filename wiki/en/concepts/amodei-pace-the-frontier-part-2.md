---
title: "Amodei's 'Pace the Frontier, Part 2' — six-week pretraining delay and an RSI speed limit (Nov 30)"
category: concepts
tags: [amodei, anthropic, pace-the-frontier, recursive-self-improvement, ai-governance, pretraining]
created: 2026-11-30
updated: 2026-12-01
sources:
  - "raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md"
  - "raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md"
related:
  - "[[concepts/amodei-axios-free-will-rebuttal]]"
  - "[[concepts/recursive-self-improvement]]"
  - "[[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]]"
  - "[[concepts/deepmind-agents-compute-allocation]]"
  - "[[concepts/openai-shared-safety-standards]]"
status: draft
confidence: medium
---

# Amodei's 'Pace the Frontier, Part 2' — six-week pretraining delay and an RSI speed limit (Nov 30)

## Start here

**Analogy**: imagine a race-car team principal saying, "We are delaying the build of our next race engine by six weeks so we can first make the safety systems and brakes stronger." The race is not being abandoned — speed is being managed through the most dangerous stretch. And he proposes a law putting a 60-to-90-day waiting period on "an engine designing the next engine by itself."

| Term | Meaning |
|------|------|
| **Pretraining** | The first stage, in which a model reads vast amounts of data and builds its base abilities — the most expensive and longest step |
| **Recursive self-improvement (RSI)** | A closed loop in which AI keeps upgrading itself and getting smarter |
| **Embedded evaluator** | An outside evaluator stationed inside the company, with employee-like access to internal material, checking for risks |
| **Weight security** | Protecting a model's core design (its weights) from theft or leaks |
| **Pacing** | Slowing down through dangerous stretches without stopping development |

## One-line definition

On 2026-11-30, Anthropic CEO Dario Amodei published 'We Must Pace the Frontier, Part 2' on darioamodei.com. He delayed the start of pretraining for Anthropic's next frontier model by at least six weeks — from November to January — and set out five principles for frontier AI law. It is the first statement since the IPO, and the first to tie these ideas to a concrete training calendar.

## Key facts

- **The six-week delay**: pretraining for the next frontier model is delayed by at least six weeks (November start → January start), because weight-security and alignment bars have not yet been met. It is a proactive step, not one forced by an incident. The delayed model's name, scale, and compute are undisclosed, and the bar for "satisfactory" is unpublished, leaving the door open to a further delay past January. Smaller-scale internal R&D was not paused.
- **Five legislative principles**: (1) risk-assessment duties — assessments at training and internal-deployment time, not only at public launch, with serious incidents disclosed. (2) Testing and auditing — government or licensed third parties run mandatory tests on biology, cybersecurity, loss of control, and other national-security risks, with an administrative process that can block releases or training. (3) Embedded evaluators with employee-like access — standing on-site evaluation modelled on bank supervision. (4) A speed limit on full recursive self-improvement — a 60-to-90-day waiting period in which a more capable model cannot be used to raise the capabilities of the next frontier model, with narrow exceptions for alignment and security work. (5) Pacing the frontier — capability thresholds paired with safety and security requirements, rather than raw compute caps. A federal bill should be a floor, letting states go further, and compliance must not immunise labs from liability suits.
- **Voluntary steps**: a 14-day RSI wait before a new frontier model is used for capabilities research. General release of some frontier models paused until misuse classifiers meet a higher standard. Dozens of senior capabilities researchers moved indefinitely to alignment, security, monitoring, and safeguards, with over 100 more moves planned. AI-assisted review found and fixed 18,000+ internal security issues. The most sensitive inference and training moved to restricted clusters, and third-party software is being replaced with internally built tools to shrink the supply-chain attack surface.
- **'Pacing is not pausing'**: Amodei repeats that he does not support halting AI. The position is to slow down enough to navigate the most dangerous stretch, not to stop the car. In his framing, US frontier labs are often only months apart, and six to twelve months ahead of Chinese models, so a six-week delay is large in industry time.
- **Prior context**: 1,178 Anthropic employees had already asked governments for tools to pace automated R&D, and OpenAI paused frontier RL over cyber risk in August. Amodei also urged Congress to pass the MATCH, AI OVERWATCH, and Chip Security bills inside the NDAA.

## Why it matters (solo-developer view)

1. **The next Claude generation's schedule actually slipped**: January is only the pretraining *start*; post-training, evaluation, and release each add weeks. Roadmaps that depend on Claude should be replanned around a January pretraining start plus normal post-training time.
2. **RSI now has concrete numbers**: a 60-to-90-day wait (legislative proposal) and a 14-day wait (voluntary experiment). The recursive self-improvement debate is moving from philosophy to a timetable. It is the guardrail axis of [[concepts/recursive-self-improvement]].
3. **Weight security became a precondition for frontier development**: restricted clusters, dependency reduction, and AI-driven vulnerability sweeps are now pre-release requirements, not bonus hardening. The checklist transfers directly to anyone hosting or operating models.
4. **Safety is proven with schedule cost, not just language**: a six-week delay is a real schedule cost, not a press-release metaphor. Read together with the post-IPO timing, it becomes a yardstick for the gap between safety language and shipping speed.

## 2026-11-30 follow-up — OpenAI's answer: the same direction, looser strength

Hours after Amodei's essay, OpenAI co-founders Sam Altman and Greg Brockman published 'People must remain in control of the future.' Same direction, different strength.

- **Two principles**: (1) an evolving ceiling on how smart superintelligence becomes relative to people. (2) Proof of adequate safeguards before crossing a capability threshold. The yardstick is perplexity (a proxy for model IQ), and the first gate is monitorability.
- **The difference**: where Amodei called for legislation in Congress, a mandatory 60-to-90-day RSI wait, and a new agency with blocking powers, OpenAI's proposal is close to voluntary industry agreement, with no numbers, timelines, or enforcement. Pachocki himself concedes that perplexity is hard to compare across labs.
- **A disclosed fact**: OpenAI said it paused training and evaluation of its most capable models in September for safety and security work — another public case of 'pausing,' alongside Amodei's six-week delay.
- Details: [[concepts/openai-shared-safety-standards]]

## Contradiction flag (tension)

- **'Pacing is not pausing' vs the real schedule cost**: Amodei says he does not support halting AI, yet paid a real cost — a six-week pretraining delay and the move of 100+ researchers. Critics call six weeks symbolic; supporters call it the first case of paying a schedule cost. Which it is will be settled by whether the delay lifts in January.
- **The gap between voluntary experiments and legislation**: the 14-day RSI wait is a voluntary experiment with no promise of permanence. The 60-to-90-day wait is a legislative sketch, not draft statutory text. The structure is "experiment, but do not commit," so treat it as a declaration until follow-ups (Responsible Scaling Policy updates, system cards) appear.

## Limitations (stated)

- This page is organised from a detailed summary report, not the essay's original text. Quotations follow the summary's rendering. Confidence medium.
- The delayed model's name, scale, compute, and the 'satisfactory' bar are undisclosed, so the real size of the delay cannot be gauged.
- Amodei himself concedes that a capability yardstick for measuring capability does not exist, so principle 5 (blocking by capability threshold) cannot be written into statute today.

## Related concepts

- [[concepts/amodei-axios-free-will-rebuttal]] — Amodei's free-will rebuttal, a governance statement from the same month
- [[concepts/recursive-self-improvement]] — the concept axis for the RSI speed limit (60–90 days, 14-day wait)
- [[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]] — the 2027 three-years-of-progress forecast, the opposite claim from the same week
- [[concepts/deepmind-agents-compute-allocation]] — DeepMind's line on RSI, the same direction in different words
- [[concepts/openai-shared-safety-standards]] — OpenAI's answer from the same day, legislation vs voluntary agreement compared

## Sources

- [Amodei's 'Pace the Frontier, Part 2' — six-week pretraining delay, 14-day RSI wait (Nov 30)](raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md)
- [OpenAI's 'People must remain in control' — a shared safety-standards proposal for superintelligence, and a September training pause disclosed (Nov 30)](raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md)
