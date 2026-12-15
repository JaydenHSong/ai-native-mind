---
title: "IBM ProgInf — 답 대신 검사 가능한 프로그램을 쓰는 작은 모델"
category: concepts
tags: [ibm, granite, proginf, programmatic-inference, lora, small-models]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-ibm-proginf-granite-self-checking-programs.md"
related:
  - "[[concepts/aleph-alpha-bienenelfe-mini]]"
  - "[[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]"
status: draft
confidence: low
---

# IBM ProgInf — 답 대신 검사 가능한 프로그램을 쓰는 작은 모델

## 쉽게 읽기

작은 AI에게 바로 답을 말하게 하면 틀려도 티가 안 난다. IBM은 방법을 바꿨다 — 답 대신 '스스로 정답인지 검사하는 프로그램'을 쓰게 하고, 검사를 통과할 때까지 다시 시킨다. 그러자 작은 모델(3B)이 두 배 이상 큰 모델(8B)만큼 해냈다고 한다.

## 한줄 정의

Programmatic Inference — 작은 LoRA 어댑터가 요청마다 자체 검사와 로컬 재시도를 내장한 Python 프로그램을 생성·실행해 답을 내는 추론 방식, Granite 4.1에서 3B +4.7점·8B +5.3점(지시 따르기 벤치 7종, IBM 보고)

## 핵심 내용

- 답의 형식을 자연어에서 실행 가능한 코드로 바꾼다. 검사 통과 여부가 결정적 신호가 된다.
- 성능 향상은 모델 크기가 아니라 추론 절차에서 나온다 — 어제 Mozilla의 충돌 테스트와 같은 '검증 가능한 중간 산출물' 원리.
- 적용 범위는 검사를 규칙으로 쓸 수 있는 과제에 먼저 열린다(형식 검증, 계산, 분류 규칙).

## 왜 중요한가

[[concepts/aleph-alpha-bienenelfe-mini]]의 희소화가 '파라미터를 줄이는' 작게 만들기라면, ProgInf는 '절차를 바꿔' 작게 만드는 쪽이다. 로컬 모델의 실용성이 크기 경쟁만으로 정해지지 않으며, 업무 규칙이 명확한 자리에서는 큰 모델 호출을 작은 로컬 모델+프로그램으로 대체할 여지가 생긴다.

## 관련 개념

- [[concepts/aleph-alpha-bienenelfe-mini]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## 참고 소스

- [IBM ProgInf — Granite 4.1 3B가 스스로 검사하는 프로그램을 써서 8B에 맞먹다 (12-14)](raw/articles/2026-12-15-ibm-proginf-granite-self-checking-programs.md)
