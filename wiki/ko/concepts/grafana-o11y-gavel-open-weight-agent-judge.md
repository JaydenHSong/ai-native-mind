---
title: "Grafana O11y-1 Flash·Gavel-1 — 관측 모델과 에이전트 심판 모델의 오픈웨이트 쌍"
category: concepts
tags: [grafana, open-weights, apache-2-0, observability, agent-evaluation]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-grafana-o11y-gavel-open-weight-agent-judge.md"
related:
  - "[[concepts/assay-harness-evolution-testing]]"
  - "[[concepts/llm-evaluation]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Grafana O11y-1 Flash·Gavel-1 — 관측 모델과 에이전트 심판 모델의 오픈웨이트 쌍

## 쉽게 읽기

회사 시스템 상태를 살펴보는 AI와, 그 AI가 일을 제대로 했는지 검사하는 AI를 한 쌍으로 내놨다. 둘 다 내려받아 내 컴퓨터에서 돌릴 수 있고 공짜로 쓸 수 있는 허가(Apache 2.0)라, 민감한 기록을 남의 회사 서버로 보내지 않아도 된다.

## 한줄 정의

Grafana O11y-1 Flash·Gavel-1 — 관측 모델과 에이전트 심판 모델의 오픈웨이트 쌍

## 핵심 내용

- O11y-1 Flash: Qwen3.8-27B를 실제 에이전트 세션 11,976턴으로 파인튜닝, 대시보드·쿼리·장애 조사를 자체 인프라에서 수행. BF16·FP8, Apache 2.0.
- 공개 o11y-bench에서 64개 중 52개(81.3%) 3회 전부 성공 vs 베이스 모델 최고 41개(64.1%). 가중치·벤치마크 공개로 재현 가능.
- Gavel-1: 에이전트 대화를 읽고 지시 수행 여부를 판정하는 decision model군. 최대 모델은 클라우드 프리뷰, Flash·Nano는 오픈웨이트.
- 내부 JudgeBench 88점 vs 기존 66점, 세션당 비용 약 1/4, 판정 1.1초 vs 4.5초.
- 배경: LLM 기능 운영 80%, 최대 난제는 비용 귀속(25%)과 출력 품질 예측 불가(23%) — 에이전트는 조용히 실패한다는 문제의식이 출발점.

## 왜 중요한가

에이전트 품질 관리가 모델 자체만큼 제품이 되는 흐름의 실물 사례다. 만드는 모델과 검사하는 모델을 함께 열고, 검사 벤치마크까지 공개한 점이 ASSAY식 검증 문화와 맞닿는다. Apache 2.0이라 회사 규모와 무관하게 상업 사용도 깨끗하다.

## 관련 개념

- [[concepts/assay-harness-evolution-testing]]
- [[concepts/llm-evaluation]]
- [[concepts/semantic-decision-engine]]

## 참고 소스

- [Grafana O11y-1 Flash·Gavel-1 — 자체 인프라에서 도는 오픈웨이트 관측 모델과 에이전트 심판 모델, Apache 2.0 (12-11)](raw/articles/2026-12-12-grafana-o11y-gavel-open-weight-agent-judge.md)
