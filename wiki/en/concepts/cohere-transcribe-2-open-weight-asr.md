---
title: "Cohere Transcribe 2 — Downloadable 2B Transcription with 10ms Word Timestamps"
category: concepts
tags: [cohere, transcribe-2, asr, open-weights, apache-2-0, speech]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-cohere-transcribe-2-open-weight-asr.md"
related:
  - "[[concepts/google-gemini-transcribe-1]]"
status: draft
confidence: medium
---

# Cohere Transcribe 2 — Downloadable 2B Transcription with 10ms Word Timestamps

## Start here

Speech-to-text no longer has to be rented. This model can be downloaded and run on your own hardware, stamps every word to within a hundredth of a second, and ships in a small 450M version for light devices. Its Apache 2.0 licence does not care how big your company is, so it can be used in a business.

## One-line definition

Cohere Transcribe 2 — an Apache 2.0 open-weight 2B ASR model with 14 languages, 10ms word-level timestamps and automatic language detection, plus a 450M Nano variant for consumer devices

## Key points

- 2B main model plus a 450M Nano. Verbatim or clean transcripts, forced alignment, automatic language detection.
- Accuracy: WER 4.97 averaged over the 9-set Open ASR Leaderboard; a separate figure of 4.39 percent WER on seven English test sets is also reported — the raw source keeps both, since the evaluation sets differ.
- Speed: reported at 4,310x real time on a single H100 under vLLM.

## Why it matters

Where [[concepts/google-gemini-transcribe-1]] was about hosted transcription getting cheaper, Transcribe 2 is the option for bringing transcription in-house: sensitive audio such as calls and meetings never has to leave owned infrastructure, and word-level timestamps are the raw material for subtitles, search and highlight extraction. Whether Korean is among the 14 languages is unconfirmed and is the first practical check.

## Related concepts

- [[concepts/google-gemini-transcribe-1]]

## Sources

- [Cohere Transcribe 2 — Apache 2.0 오픈웨이트 2B 음성인식, 단어 단위 타임스탬프·14개 언어](raw/articles/2026-12-14-cohere-transcribe-2-open-weight-asr.md)
