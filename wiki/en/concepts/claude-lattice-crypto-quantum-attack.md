---
title: "Claude's lattice-crypto quantum attack — a theoretical weakness in ML-KEM and ML-DSA, no practical threat (Nov 30)"
category: concepts
tags: [anthropic, claude, lattice-cryptography, ml-kem, ml-dsa, post-quantum, lean, cryptography]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-claude-lattice-crypto-quantum-attack.md"
related:
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/recursive-self-improvement]]"
  - "[[concepts/deepmind-rsa-1024-agent-cryptanalysis]]"
status: draft
confidence: medium
---

# Claude's lattice-crypto quantum attack — a theoretical weakness in ML-KEM and ML-DSA, no practical threat (Nov 30)

## Start here

**Analogy**: imagine a lock company (Anthropic) asking its own AI, "find the weakness in our lock." The AI found a hairline crack in the lock's blueprint (the mathematics). But exploiting that crack would take an astronomical amount of time, so the locks in use today are safe. The open question is whether the blueprint will stay safe forever.

| Term | Meaning |
|------|------|
| **Lattice cryptography** | A way of protecting information by relying on mathematical problems on lattice structures (grid-like arrangements) that are hard to solve |
| **ML-KEM / ML-DSA** | The US standards (NIST) for encryption designed to resist quantum computers — ML-KEM exchanges keys, ML-DSA signs data |
| **Quasi-polynomial time** | Slower than polynomial time but far faster than exponential time — a speed that matters in theory |
| **Lean 4** | A program that checks a mathematical proof line by line, catching errors a human might miss |
| **CIRG** | A group of 21 cryptographers who independently assessed these results |

## One-line definition

On 2026-11-30, a quantum algorithm found by an unreleased Anthropic Claude research model showed that a theoretically faster attack is possible on the structured-lattice mathematics behind the NIST post-quantum standards ML-KEM and ML-DSA — but at the sizes actually used, it costs far more than the best known attacks, so there is no practical threat.

## Key facts

- **The discovery**: the lead paper (283 pages), "Galactic quasi-polynomial quantum algorithms for integral and module lattices," shows a quasi-polynomial-time quantum algorithm solving some Module-LWE and Ring-LWE variants asymptotically faster than any previously known method. Three companion papers cover worst-case-to-average-case reductions, a quantum converse to the dual attack, and tighter classical encryption reductions.
- **The target**: the structured-lattice mathematics behind NIST standards ML-KEM (FIPS 203, key exchange) and ML-DSA (FIPS 204, digital signatures). Unstructured lattices, code-based schemes, hash-based signatures, and RSA are unaffected.
- **Verification**: Lean 4 proofs for 132 main theorems were machine-checked down to the proof assistant's kernel and published in a public research repository. Drafts were shared with external cryptologists and the US government before release.
- **Independent assessment**: the Cryptography Incident Review Group (CIRG), 21 academic and industry cryptographers, published an initial assessment alongside the release. Applied to the standard parameters (ML-KEM-512, ML-DSA-44), even under attacker-favourable assumptions, 2^1000 quantum operations fall far short of the attack's cost, and the attack is far more expensive than the best previously known attacks, which are themselves far out of reach.
- **The company's position**: nothing changes for the security of systems in use today, and ML-KEM and ML-DSA remain among the strongest public-key algorithms available. But Anthropic said its long-term confidence in structured lattices has fallen — a signal that further weaknesses could emerge. The other three papers raised its confidence in unstructured-lattice cryptography.
- **Context**: in July, a Claude model recovered a signing key from HAWK-256 challenge parameters. This release is part of an ongoing programme that uses models to evaluate cryptographic resilience. Rumours that RSA-2048 had been broken are unsubstantiated (Germany's BSI noted this).

## Why it matters (solo-developer view)

1. **AI has become a subject of mathematical research**: the finding arrived as a 283-page paper plus machine-checked proofs. AI-assisted research is moving past 'help' into 'discovery' — the empirical axis of [[concepts/recursive-self-improvement]].
2. **'Broken' and 'weakened' are different**: the headlines sound alarming, but the conclusion is "no practical threat." The first question for any AI security story should be "at what size, and a threat to whom?" — separating asymptotic results from practical attacks.
3. **Standards may have a shorter life than assumed**: Anthropic itself flagged a fall in long-term confidence in structured lattices. Systems using ML-KEM and ML-DSA should be built crypto-agile — able to swap standards if the ground shifts.
4. **A case study in responsible disclosure**: drafts shared in advance with cryptographers and government, with an independent assessment published alongside. A standard for how sensitive AI-produced research should be released.

## Contradiction flag (tension)

- **'Theoretical breakthrough' vs 'practically meaningless'**: the algorithm is asymptotically faster, yet at standard sizes it is far more expensive than the best known attacks. The gap between "AI broke the encryption" headlines and "nothing changes" in the body is the core of this page. In CIRG's words, the attack's scale is "galactic."
- **The vagueness of the long-term warning**: Anthropic said confidence in structured lattices fell, but gave no figures for whether the warning spans years or decades. Treat it as "watch more closely," not a countdown.

## Limitations (stated)

- This page is organised from secondary reports (The Hacker News, Quantum Computing Report) cross-checked against each other, not from the papers themselves. Quotations follow the reports' rendering. Confidence medium.
- Anthropic left it to readers to judge how faithfully the 132 Lean theorems' formal statements match the papers' claims.
- ML-KEM and ML-DSA raise security by increasing the module rank k while holding the ring degree n fixed at 256 — a different scaling from the one the attack assumes — which is the structural reason the attack does not reach the standards.

## Related concepts

- [[concepts/amodei-pace-the-frontier-part-2]] — Amodei's frontier-pacing essay from the same day, with the RSI speed limit
- [[concepts/recursive-self-improvement]] — the concept axis for AI helping AI research, with DeepMind's acknowledgement in the same flow
- [[concepts/deepmind-rsa-1024-agent-cryptanalysis]] — DeepMind agents finding weaknesses in legacy 1024-bit RSA, the same 'AI cryptanalysis' axis
- [[concepts/openai-shared-safety-standards]] — OpenAI's shared safety-standards proposal from the same day

## Sources

- [Claude's lattice-crypto quantum attack — a theoretical weakness in ML-KEM and ML-DSA, no practical threat (Nov 30)](raw/articles/2026-12-01-claude-lattice-crypto-quantum-attack.md)
