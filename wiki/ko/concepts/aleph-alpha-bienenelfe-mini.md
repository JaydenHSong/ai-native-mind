---
title: "Bienenelfe-Mini — 활성 0.65B의 극단적 희소 MoE, 8GB GGUF로 노트북에"
category: concepts
tags: [aleph-alpha, bienenelfe-mini, moe, open-weights, apache-2-0, gguf]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-aleph-alpha-bienenelfe-mini.md"
related:
  - "[[concepts/basalt-qwen-16gb-consumer-gpu]]"
  - "[[concepts/thinking-machines-inkling-2-mini-base]]"
status: draft
confidence: medium
---

# Bienenelfe-Mini — 활성 0.65B의 극단적 희소 MoE, 8GB GGUF로 노트북에

## 쉽게 읽기

전문가 100명 중 매번 5명만 불러 일하게 하는 회사처럼, 이 AI는 전체 11.9B(119억)개 부품 중 한 번에 0.65B(6.5억)개만 켠다. 그래서 파일은 8GB로 노트북에 들어가고, 도는 속도는 작은 모델처럼 가볍다. 훈련 중간 단계 파일까지 전부 공개해서, 이어서 훈련시키는 재료로도 쓸 수 있다.

## 한줄 정의

Bienenelfe-Mini — 전체 11.9B·토큰당 활성 0.65B의 영어·독일어 희소 MoE 오픈웨이트 모델로, 262K 컨텍스트와 단계별 체크포인트를 Apache 2.0으로 공개한 Aleph Alpha의 연구용 출시

## 핵심 내용

- FP8 약 12.2GB, BF16 약 23.8GB, GGUF Q4_K_M 약 8GB. 추론·도구 호출 지원, 서빙은 vLLM 권장.
- 벤치마크(전부 자체 평가): AIME 2026(영어) 86.9가 최고, Humanity's Last Exam Diamond 5.4가 최약. 독립 검증 없음.
- 제작사 스스로 연구용으로 위치 짓고 실무용으로는 상위 Bienenelfe 1.1을 안내한다.

## 왜 중요한가

'모델 크기 = 다운로드 크기 = 추론 비용'이라는 등식이 희소 MoE에서 갈라지는 극단 사례다. 활성 파라미터가 비용을 정하므로, 로컬 실행 후보를 고를 때 전체 크기가 아니라 활성 크기와 양자화 빌드를 봐야 한다는 기준을 다시 확인시킨다. 단계별 체크포인트 공개는 Inkling 2 Mini Base의 베이스 공개와 같은 '후훈련 재료' 흐름이다. 한국어 성능 미확인이 실무 적용의 한계다.

## 관련 개념

- [[concepts/basalt-qwen-16gb-consumer-gpu]]
- [[concepts/thinking-machines-inkling-2-mini-base]]

## 참고 소스

- [Aleph Alpha Bienenelfe-Mini — 11.9B MoE·활성 0.65B, GGUF 8GB로 노트북에서 도는 Apache 2.0 오픈웨이트](raw/articles/2026-12-14-aleph-alpha-bienenelfe-mini.md)
