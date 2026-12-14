---
title: "Cohere Transcribe 2 — Apache 2.0 오픈웨이트 2B 음성인식, 단어 단위 타임스탬프·14개 언어 (12-12)"
source_url: "https://ialocale.it/en/news?category=model-release"
source_type: "news"
authors: ["cohere", "ialocale"]
published: 2026-12-12
fetched: 2026-12-14
tags: [cohere, transcribe-2, asr, open-weights, apache-2-0, speech]
status: raw
---

# Cohere Transcribe 2 — Apache 2.0 오픈웨이트 2B 음성인식, 단어 단위 타임스탬프·14개 언어 (12-12)

12월 12~13일 Cohere가 오픈웨이트 음성인식(ASR) 모델 Transcribe 2를 공개했다. 가중치는 Apache 2.0으로, 회사 규모와 무관하게 상업 사용이 가능하다.

## 내용

- **구성**: 본체 2B 파라미터 + 소비자 기기용 450M Nano 변형. 지원 언어 14개, 자동 언어 감지, 원문 그대로(verbatim)/정제본(clean) 전사 선택, 강제 정렬(forced alignment) 지원.
- **타임스탬프**: 단어 단위 10ms 정밀도 타임스탬프를 제공한다.
- **정확도**: Open ASR Leaderboard 9개 셋 평균 WER 4.97 (iaLocale 표기). Thinx-Tank 브리핑은 영어 7개 테스트셋 WER 4.39%로 전하며 Cohere 자체 보고 수치임을 명시했다. 두 수치는 평가셋 구성이 달라 생긴 차이로 보인다.
- **속도**: H100 1장에서 vLLM 기준 실시간의 4,310배 속도라고 표기됐다.

## 맥락

- 12월 11일 다룬 [[concepts/google-gemini-transcribe-1]]가 '호스팅 전사 가격의 하락'이었다면, Transcribe 2는 같은 일을 내려받아 돌리는 오픈웨이트 쪽의 답이다. 전사 파이프라인을 로컬·자체 서버로 가져올 때의 선택지가 하나 더 늘었다.
- Nano 450M은 소비자 기기 상시 전사(회의·통화 메모) 같은 온디바이스 용도를 겨냥한다.

## 주의점

- WER 수치는 Cohere 자체/리더보드 표기 기준이며 독립 재측정은 아직 없다. 한국어 지원 여부는 14개 언어 목록에서 확인되지 않았다.
