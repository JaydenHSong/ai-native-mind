---
title: "Meta Muse Ember 1.1 — 에이전트 워커 모델 30% 인하, 12-15까지 무료·장문맥 할증 폐지 (12-08)"
source_url: "https://www.pymnts.com/news/artificial-intelligence/2026/ais-latest-releases-target-the-cost-of-getting-work-done/"
source_type: "analysis"
authors: ["meta", "pymnts", "venturebeat"]
published: 2026-12-08
fetched: 2026-12-11
tags: [meta, muse-ember, small-model, agent-cost, pricing]
status: raw
---

# Meta Muse Ember 1.1 — 에이전트 워커 모델 30% 인하, 12-15까지 무료·장문맥 할증 폐지 (12-08)

12월 8일 Meta가 가장 작은 모델 Muse Ember 1.1을 내놨다. Ember 1.0 출시 한 달 만의 업데이트로, 큰 모델이 계획을 짜면 반복 단계를 실행하는 '워커 모델'이 표적이다.

## 내용

- **가격**: 12월 15일까지 Meta Model API와 Muse Code에서 무료. 이후 입력 100만 토큰당 $0.07, 출력 $0.35 — Ember 1.0보다 30% 저렴하다(VentureBeat).
- **장문맥 할증 폐지**: 20만 토큰 초과 프롬프트에 붙던 3배 할증을 없애 100만 토큰 컨텍스트 전 구간 동일 가격.
- **성능·비용 (회사·VB 인용)**: Artificial Analysis Intelligence Index 40.8점, 태스크당 약 $0.077 — Claude Haiku 5.5의 36.5점·$0.411과 비교 제시. 코드 마이그레이션 사례: 계획 모델 + Ember 1.0 41개 조합 $5.78 걸리던 작업이 Ember 1.1 단일 에이전트로 $0.24 (Meta 주장).
- **주의점**: 벤치마크는 출시 시점 독립 검증이 끝나지 않았고, 태스크당 비용 비교는 작업 구성에 크게 좌우된다.

## 맥락

- 에이전트 비용은 서브에이전트가 하루 수천 번 도는 워커 층에서 쌓인다. 워커 모델 가격 경쟁(30% 인하·무료 체험·할증 폐지)은 [[concepts/ai-orchestration]]의 planner/worker 분업이 경제적으로 굳어지고 있다는 신호다.
