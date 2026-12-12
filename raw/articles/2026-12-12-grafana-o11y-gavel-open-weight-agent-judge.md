---
title: "Grafana O11y-1 Flash·Gavel-1 — 자체 인프라에서 도는 오픈웨이트 관측 모델과 에이전트 심판 모델, Apache 2.0 (12-11)"
source_url: "https://www.computerweekly.com/blog/CW-Developer-Network/Grafana-gives-developers-open-AI-models-for-observability-agent-evaluation"
source_type: "analysis"
authors: ["grafana-labs", "computer-weekly"]
published: 2026-12-11
fetched: 2026-12-12
tags: [grafana, open-weights, apache-2-0, observability, agent-evaluation, qwen]
status: raw
---

# Grafana O11y-1 Flash·Gavel-1 — 자체 인프라에서 도는 오픈웨이트 관측 모델과 에이전트 심판 모델, Apache 2.0 (12-11)

12월 11일 Grafana Labs가 특화 모델 2종을 공개했다. 배경 수치: 자사 2026 State of Observability Report에서 응답자 80%가 LLM 기능을 만들거나 운영 중이고, 최대 난제는 비용 귀속 불명확(25%)과 출력 품질 예측 불가(23%).

## 내용

- **O11y-1 Flash (오픈웨이트)**: Qwen3.8-27B를 실제 에이전트 세션에서 뽑은 11,976개 어시스턴트 턴 예시로 파인튜닝. 대시보드 생성·쿼리 작성·장애 조사를 자기 인프라에서 수행해 민감한 텔레메트리를 외부 API로 보내지 않는다. BF16·FP8 버전, Apache 2.0.
- **o11y-bench 성적**: 공개 벤치마크에서 64개 과제 중 52개(81.3%)를 3회 시도 전부 성공 — 베이스인 Qwen3.8-27B 최고 기록 41개(64.1%)와 비교. 가중치와 벤치마크가 모두 공개라 누구나 재현 비교 가능.
- **Gavel-1 (심판 모델군)**: 에이전트 대화를 읽고 '사용자가 시킨 일을 했는지'를 판정하는 decision model 계열. 최대 모델은 Decider 1.3 파인튜닝으로 Grafana Cloud Agent Observability에서 Private Preview, 작은 Gavel-1 Flash·Nano는 오픈웨이트로 자체 실행 가능.
- **JudgeBench 성적**: 내부 테스트(94개 과제, 수백 세션)에서 기존 심판 모델 대비 88점 vs 66점, 세션당 추정 비용 약 1/4, 판정 속도 1.1초 vs 4.5초로 4배 이상 빠름.
- **문제의식**: 에이전트는 조용히 실패한다 — 빠르게 답하면서도 틀릴 수 있고 오류 신호가 없어 사람이 전수 검수할 수 없다는 것이 심판 모델을 따로 만드는 이유다.

## 맥락

- '에이전트를 만드는 모델'과 '에이전트를 검사하는 모델'을 한 회사가 한 쌍으로 낸 사례. ASSAY의 하네스 검증([[concepts/assay-harness-evolution-testing]])과 같은 축 — 에이전트 품질 관리가 모델 자체만큼 제품이 되고 있다.
- 도메인 특화 오픈웨이트 + Apache 2.0 조합은 회사 규모와 무관하게 상업 사용이 깨끗하다는 점에서, 라이선스 캡이 걸리는 모델들과 대조된다.

## 주의점

- JudgeBench는 Grafana 내부 테스트이고, o11y-bench도 Grafana가 만든 벤치마크다. 다만 가중치·벤치마크 공개로 독립 재현은 가능하다.
