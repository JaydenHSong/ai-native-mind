---
title: "ASSAY — 하네스 수정을 실패 지점에서 반사실로 검증하기"
category: concepts
tags: [harness-engineering, agent-evaluation, counterfactual, arxiv, llm-agents]
created: 2026-12-11
updated: 2026-12-11
sources:
  - "raw/articles/2026-12-11-assay-harness-evolution-testing.md"
related:
  - "[[concepts/harness-engineering]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: medium
---

# ASSAY — 하네스 수정을 실패 지점에서 반사실로 검증하기

## 쉽게 읽기

AI를 둘러싼 안내문과 도구를 고쳤을 때, 정말 그 수정 때문에 잘된 건지 알기 어렵다. ASSAY는 성공과 실패가 갈라지는 바로 그 지점으로 돌아가, 고친 버전과 안 고친 버전을 나란히 돌려 비교한다. 운 좋게 성공한 경우를 걸러내는 방법이다.

## 한줄 정의

ASSAY — 하네스 수정을 실패 지점에서 반사실로 검증하기

## 핵심 내용

- 문제: 궤적의 최종 결과만으로는 실패 지점도, 수정이 실제로効했는지도 알 수 없다.
- 방법: 궤적을 prefix tree로 묶어 성공/실패 분기점을 찾고, 같은 상태에서 수정 유·무 반사실 쌍 실행, held-out 상태에서 순차 검정으로 채택 결정.
- 결과: WebShop·ScienceWorld·AppWorld·GAIA2 × Qwen3.8-27B·DeepSeek V4.1-Flash 8개 설정 전부 최고, 동일 예산에서 최강 베이스라인 대비 평균 +5.6점.

## 왜 중요한가

하네스 엔지니어링의 다음 병목은 수정 아이디어가 아니라 검증이다. '개입 지점에서의 쌍 실험'은 에이전트 개선을 감이 아니라 실험으로 바꾸는 틀이다.

## 관련 개념

- [[concepts/harness-engineering]]
- [[concepts/llm-evaluation]]

## 참고 소스

- [ASSAY 논문 — 하네스 수정을 '실패가 갈리는 지점'에서 반사실로 검증, 8개 설정 전부 최고·평균 +5.6점 (arXiv 2612.17171, 12-10)](raw/articles/2026-12-11-assay-harness-evolution-testing.md)
