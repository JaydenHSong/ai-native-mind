---
title: "Cohere Transcribe 2 — 전사를 내려받아 돌리는 오픈웨이트 2B, 단어 단위 10ms 타임스탬프"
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

# Cohere Transcribe 2 — 전사를 내려받아 돌리는 오픈웨이트 2B, 단어 단위 10ms 타임스탬프

## 쉽게 읽기

말을 글로 바꿔주는 AI를 이제 빌려 쓰지 않고 내려받아 내 컴퓨터에서 돌릴 수 있다. 어떤 단어가 몇 초에 나왔는지 0.01초 단위까지 찍어주고, 작은 버전(450M)은 가벼운 기기에서도 돌아간다. 사용 허가(Apache 2.0)가 회사 규모를 안 가리니 사업에 써도 된다.

## 한줄 정의

Cohere Transcribe 2 — 14개 언어·단어 단위 10ms 타임스탬프·자동 언어 감지를 갖춘 Apache 2.0 오픈웨이트 2B ASR 모델과 450M Nano 변형

## 핵심 내용

- 2B 본체 + 450M Nano. verbatim/clean 전사 선택, 강제 정렬 지원, 자동 언어 감지.
- 정확도: Open ASR Leaderboard 9개 셋 평균 WER 4.97. 영어 7개 셋 기준으로는 WER 4.39%라는 별도 표기가 있어, 평가셋 구성 차이를 raw에 함께 남겼다.
- 속도: H100 1장 vLLM 기준 실시간의 4,310배 표기.

## 왜 중요한가

[[concepts/google-gemini-transcribe-1]]가 호스팅 전사의 가격 하락이었다면, Transcribe 2는 전사를 자체 인프라로 가져오는 쪽의 선택지다. 통화·회의 전사처럼 민감한 음성을 외부로 보내지 않고 처리할 수 있고, 단어 단위 타임스탬프는 자막·검색·하이라이트 같은 후처리의 재료가 된다. 한국어 지원 여부가 미확인인 점이 실무 적용의 첫 확인 사항이다.

## 관련 개념

- [[concepts/google-gemini-transcribe-1]]

## 참고 소스

- [Cohere Transcribe 2 — Apache 2.0 오픈웨이트 2B 음성인식, 단어 단위 타임스탬프·14개 언어](raw/articles/2026-12-14-cohere-transcribe-2-open-weight-asr.md)
