---
title: "IBM ProgInf — Granite 4.1 3B가 스스로 검사하는 프로그램을 써서 8B에 맞먹다 (12-14)"
source_url: "https://explainx.ai/blog/topics/open-models"
source_type: "news"
authors: ["explainx", "ibm-research"]
published: 2026-12-14
fetched: 2026-12-15
tags: [ibm, granite, proginf, programmatic-inference, lora, small-models, self-checking]
status: raw
---

# IBM ProgInf — Granite 4.1 3B가 스스로 검사하는 프로그램을 써서 8B에 맞먹다 (12-14)

12월 14일 IBM Research가 Programmatic Inference(ProgInf)를 공개했다. 작은 모델이 답을 바로 말하는 대신, 요청마다 검사가 내장된 Python 프로그램을 쓰고 그 프로그램을 실행해 답을 내는 방식이다.

## 내용

- **구조**: 작은 LoRA 어댑터가 요청마다 Python 프로그램을 생성한다. 프로그램에는 자체 검사(checks)와 로컬 재시도가 들어 있어, 실행 결과가 검사를 통과하지 못하면 그 자리에서 다시 시도한다.
- **효과**: 지시 따르기(instruction-following) 벤치마크 7종에서 3B 모델 +4.7점, 8B 모델 +5.3점 향상을 IBM이 보고했다. 제목 그대로 3B가 이 방식을 쓰면 8B의 기본 성능에 맞먹는다는 주장이다.
- **왜 프로그램인가**: 자연어 답은 틀려도 티가 안 나지만, 프로그램은 실행 결과와 검사 통과 여부라는 결정적 신호를 준다. 어제 Mozilla 사례의 '충돌 테스트'와 같은 원리 — 검증 가능한 중간 산출물을 강제하면 작은 모델도 커진다.

## 맥락

- [[concepts/aleph-alpha-bienenelfe-mini]](활성 파라미터를 줄이는 희소화)와는 다른 방향의 '작게 만들기' — 파라미터가 아니라 추론 절차를 바꿔 성능을 산다. 로컬 실행 모델의 실용성이 모델 크기 경쟁만으로 결정되지 않는다는 사례.
- 검사가 도메인 규칙으로 표현 가능한 업무(형식 검증, 계산, 분류 규칙)에서는 큰 모델 호출을 작은 로컬 모델+프로그램으로 바꿀 여지가 생긴다.

## 주의점

- explainx가 IBM 발표를 정리한 2차 요약 기준이며 수치는 IBM 자체 보고다. 적용 가능한 과제 범위가 지시 따르기 벤치 7종 밖으로 얼마나 넓은지는 미확인.
