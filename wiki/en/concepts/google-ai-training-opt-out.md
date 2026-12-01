---
title: "Google splits its AI-training opt-out from Search history — keep history on, refuse training, future activity only (Nov 30)"
category: concepts
tags: [google, ai-training, privacy, search-history, data-governance, opt-out]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-google-ai-training-opt-out-search-history.md"
related:
  - "[[concepts/ai-training-opt-out-robots-txt]]"
  - "[[concepts/openai-daybreak-blue-training-optout]]"
status: draft
confidence: medium
---

# Google splits its AI-training opt-out from Search history — keep history on, refuse training, future activity only (Nov 30)

## Start here

**Analogy**: imagine a library (Google) saying, "to keep borrowing books, you must agree that we may use your reading history to train our AI" — and then, after protests, changing it to "keep your reading history, and tick a separate box to keep it out of AI training." But the records already taken are not returned.

| Term | Meaning |
|------|------|
| **Search Services History** | The record of your activity across Google Search, Maps, Shopping, and more, saved to your account |
| **Opt-out** | A choice that is on by default, which the user must actively leave |
| **All-or-nothing** | A structure where you must accept everything or give up everything — no middle option |

## One-line definition

On 2026-11-30, Google announced a new setting that separates saving Search history from consenting to AI training. Users will be able to keep Search Services History on while opting out of having future Search-services activity used to train generative AI models, rolling out globally over the coming months.

## Key facts

- **The change**: a new setting lets users keep Search Services History on and opt out of having their "future activity in Search services … used to train generative AI models." Google's words: "more granular control over your data."
- **The problem with the old policy**: the policy introduced in June 2026 let activity from Google Search, Maps, Shopping, Flights, Hotels, News, and Translate be used for AI training, and the only way to refuse was to switch off Search history saving entirely — an all-or-nothing structure.
- **The pushback**: the Electronic Frontier Foundation and the Consumer Federation of America criticised the change for putting the burden of protecting data on consumers, and the consumer-protection law firm Migliaccio & Rathod opened an investigation on August 26. Google gave no reason for reversing course.
- **The limits**: the opt-out covers future activity only. Data already selected for training is disconnected from the user's account and may be retained for up to four years. The new setting's default (whether training use ships switched off, or users must find the setting and turn it off themselves) was not stated in the announcement. Since the June policy shipped on by default, the default will largely decide how many users actually end up outside training.

## Why it matters (solo-developer view)

1. **The consent standard for training data is moving**: the bundle of "saving history = consenting to training" is broken. When designing data-consent UX, separating 'storage' from 'training' is becoming the new baseline.
2. **The default is the substance**: a setting exists, but if its default leaves training on, most users stay in training. Until the default is published, the real effect is unknown.
3. **No retroactive effect**: already-collected data may be kept for up to four years. 'Delete it and it's gone' does not hold — data selected for training is stored separately after selection.
4. **Pressure worked**: advocacy criticism plus a law-firm investigation, about three months later, reversed the policy. A case where outside scrutiny and legal pressure actually changed a data policy.

## Contradiction flag (tension)

- **'More granular control' vs an undisclosed default**: Google advertises stronger control but has not said whether the new setting ships on or off. If the default leaves training on, the 'stronger control' will not be felt.
- **Future activity only vs data already collected**: the opt-out applies only to the future, and past data may be kept for up to four years — a point not stated in the announcement but confirmed in follow-up reporting by TechCrunch and How-To Geek.

## Limitations (stated)

- This page is organised from secondary reports (TechCrunch, Gizmodo, How-To Geek) cross-checked against each other, not from Google's corporate blog post. Confidence medium.
- Whether the new control covers Flights, Hotels, News, and Translate is unconfirmed — the announcement names three services as examples, and nothing in it says the other four are excluded.

## Related concepts

- [[concepts/ai-training-opt-out-robots-txt]] — the four labs' agreement on a single robots.txt token to refuse AI training, the same 'refuse training' axis in a different form
- [[concepts/openai-daybreak-blue-training-optout]] — OpenAI's Daybreak Blue sessions becoming training data with a separate opt-out promise, a contrasting case from the same period

## Sources

- [Google splits its AI-training opt-out from Search history — keep history on, refuse training, future activity only (Nov 30)](raw/articles/2026-12-01-google-ai-training-opt-out-search-history.md)
