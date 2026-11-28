---
title: "Gemini 4 Carbon Proves the Three-Dimensional Hadwiger Conjecture — 13,725 Lines of Lean Verification"
category: concepts
tags: [google, gemini-4, mathematics, hadwiger, lean, ai-for-science]
created: 2026-11-28
updated: 2026-11-28
sources:
  - "raw/articles/2026-11-28-gemini-4-hadwiger-proof.md"
related:
  - "[[concepts/google-cogentic-six-math-proofs]]"
  - "[[concepts/deepmind-gemini-4-quantum-agents-lean]]"
  - "[[concepts/gpt-6-astra-quantum-gravity]]"
  - "[[concepts/gemini-4-carbon-testing]]"
status: draft
confidence: medium
---

# Gemini 4 Carbon Proves the Three-Dimensional Hadwiger Conjecture — 13,725 Lines of Lean Verification

## Start here

**Analogy**: a math homework problem had been unsolved since 1957 — 70 years. "Can a convex three-dimensional shape be covered by 8 shrunken copies of itself?" An AI (Gemini 4 Carbon) experimented its way to the skeleton of an answer and produced a 6-page proof a human can understand. A computer verification program (Lean) then checked the proof step by step, producing 13,725 lines of checked proof. But a computer checking it is not the same as the mathematics community accepting it.

| Term | Meaning |
|------|------|
| **Hadwiger conjecture** | A covering conjecture posed by Hugo Hadwiger in 1957: in dimension d, 2^d shrunken copies suffice |
| **Lean** | A formal language and program for writing math proofs so a computer can verify each step |
| **Formal verification** | Having a machine check every step of a proof — a different layer of confirmation from a human saying "this is right" |
| **Preprint** | A paper draft posted online before peer review (verification by other experts) |
| **Parallelepiped** | A three-dimensional shape made by slanting a rectangular box. Treated separately as a boundary case in this proof |

## One-line definition

A preprint posted to arXiv on November 24, 2026 and revised November 25 (arXiv:2611.32334) — Google's Dror Aiger and Goran Žužić with Sariel Har-Peled of the University of Illinois claim to prove the three-dimensional case of the covering conjecture Hugo Hadwiger posed in 1957. The paper states the proof was found by a Gemini 4 Carbon-based experimental harness with minimal human steering.

## Key points

- **The problem**: can a convex three-dimensional shape be covered by a few shrunken copies of itself? The Hadwiger conjecture says 2^d copies suffice in dimension d — 8 in three dimensions. The previous best was 14, by Prymak in 2023.
- **The proof idea**: the "2+6=8 terminator illumination method." Light from above and below illuminates most of the shape, and the remaining boundary curve near the equator is split into 6 arcs, each illuminated by one copy. Parallelepipeds are handled separately as a boundary case. The paper's main text is about 6 pages.
- **The AI's role**: a Gemini 4 Carbon-based experimental harness found the skeleton and intuition of the proof, and an agentic harness built on the same model auto-generated the Lean 4 formal verification (34 files, about 13,725 lines). The three authors verified the mathematics and wrote the paper.
- **Verification status**: a pre-peer-review preprint. Lean verification means a machine checked the proof steps; it does not mean the mathematics community has accepted the result. Dimensions four and above remain unsolved.
- **Significance**: a case that produced two artifacts at once — a 6-page proof a human can understand and a 13,000-line machine-checked version.

## Why it matters

1. **"Proved" and "verified" are separate layers**: 13,725 lines of Lean is mechanical confirmation; acceptance by the mathematics community is separate. That distinction is the point for AI-produced scientific claims — contrasted with the GPT-6 Astra quantum gravity preprint ([[concepts/gpt-6-astra-quantum-gravity]]), this one at least has one extra layer of machine verification.
2. **Two artifacts produced at once**: a human-readable 6-page proof plus a 13,725-line machine-checked version. The pattern of an agentic harness producing "explanation" and "verification" together. In the same family as DeepMind's Lean-proved quantum algorithms ([[concepts/deepmind-gemini-4-quantum-agents-lean]]).
3. **One axis of an AI math-proof week**: together with the GPT-6 Astra quantum gravity preprint the same week, AI-for-science produced back-to-back cases of entering the "discovery" stage. It continues the flow from Cogentic and the OpenAI math manuscripts of November 24–26 ([[concepts/google-cogentic-six-math-proofs]], [[concepts/openai-math-manuscripts-omega-9-4]]).

## Limitations

- A pre-peer-review preprint — the mathematics community has not accepted the result. Lean verification is a mechanical check of the proof steps, nothing more.
- Dimensions four and above remain unsolved. The three-dimensional proof does not generalize to higher dimensions.
- The exact scope of "minimal human steering" is hard to pin down from the paper alone. The three authors verified the mathematics and wrote the paper.

## Related concepts

- [[concepts/google-cogentic-six-math-proofs]] — Google Cogentic's six math proofs in a day, a contrast with no Lean formalization
- [[concepts/deepmind-gemini-4-quantum-agents-lean]] — DeepMind's Gemini 4 agent teams improving quantum algorithms with Lean proofs
- [[concepts/gpt-6-astra-quantum-gravity]] — the GPT-6 Astra quantum gravity preprint the same week
- [[concepts/gemini-4-carbon-testing]] — Gemini 4 "Carbon" internal testing, coding performance rated near Opus 5.5

## Sources

- [Gemini 4 Carbon finds a proof of the 70-year-old Hadwiger conjecture in three dimensions — 13,725 lines of Lean verification (arXiv:2611.32334, posted Nov 24, revised Nov 25)](raw/articles/2026-11-28-gemini-4-hadwiger-proof.md)
