---
title: "Gemini Decision 2 — 질문 1,000개를 한 번에 채점하는 멀티모달 결정 모델, 입력 $0.10/1M"
category: concepts
tags: [gemini-decision-2, decision-model, google, multimodal, agent-judge, pricing]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-google-gemini-decision-2.md"
related:
  - "[[concepts/cloudflare-clef-2-open-weight-decision-model]]"
  - "[[concepts/nvidia-nemotron-3-5-decision]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Gemini Decision 2 — 질문 1,000개를 한 번에 채점하는 멀티모달 결정 모델, 입력 $0.10/1M

## 쉽게 읽기

글을 쓰는 AI가 아니라 **채점만 하는 AI**다. 문서·사진·영상을 주고 "이 항목을 지켰나?" 같은 질문을 최대 1,000개까지 한 번에 물으면, 각 답의 확률을 숫자로 돌려준다. 문서를 한 번 읽고 1,000문제를 푸는 셈이라 값이 싸다 — 입력 100만 토큰에 0.10달러, 출력 요금은 없다.

## 한줄 정의

Google의 2세대 결정 모델(2026-12-15) — 멀티모달 입력 + 고정 질문 최대 1,000개를 단일 패스로 평가해 확률을 반환, Decision Index 79점, $0.10/1M 입력·$0 출력

## 핵심 내용

- 질문 3종: 예/아니오, 객관식(2~255지), 루브릭 점수. 컨텍스트 262,144 토큰이라 계약서·에이전트 대화 기록 전체를 넣고 수십 개 검사를 한 번에 돌릴 수 있다.
- 공유 입력은 요청당 한 번만 과금 — 질문을 늘려도 문서 재읽기 비용이 안 붙는 구조가 핵심 경제성이다.
- 지연은 제3자 측정 기준 약 123ms/작업.

## 왜 중요한가

[[concepts/cloudflare-clef-2-open-weight-decision-model]]가 연 '판정 전용 모델' 카테고리에 프론티어 랩의 멀티모달 정식 제품이 붙었다. 에이전트 시스템의 심판·라우팅·컴플라이언스 층은 이제 범용 LLM 호출이 아니라 전용 단가표($0.10/1M, 출력 무료)를 가진 부품으로 설계할 수 있다. 같은 날 나온 [[concepts/nvidia-nemotron-3-5-decision]]와는 '클라우드 멀티모달' vs '로컬 다운로드'의 축으로 갈린다.

## 관련 개념

- [[concepts/cloudflare-clef-2-open-weight-decision-model]]
- [[concepts/nvidia-nemotron-3-5-decision]]
- [[concepts/semantic-decision-engine]]

## 참고 소스

- [Gemini Decision 2 — 글을 쓰지 않는 프론티어 결정 모델, 입력 $0.10/1M·출력 $0 (12-15)](raw/articles/2026-12-16-google-gemini-decision-2.md)
