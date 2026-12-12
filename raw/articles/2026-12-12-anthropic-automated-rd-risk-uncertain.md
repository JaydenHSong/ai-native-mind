---
title: "Anthropic, 자동화 AI R&D 재앙 위험을 'low'에서 'uncertain'으로 상향 — 내부 Model 7이 근거 (12-10)"
source_url: "https://ai.info/news/anthropic-automated-ai-research-risk-uncertain"
source_type: "analysis"
authors: ["anthropic", "ai-info"]
published: 2026-12-10
fetched: 2026-12-12
tags: [anthropic, risk-report, automated-rd, misalignment, responsible-scaling, model-7]
status: raw
---

# Anthropic, 자동화 AI R&D 재앙 위험을 'low'에서 'uncertain'으로 상향 — 내부 Model 7이 근거 (12-10)

12월 10일 Anthropic이 8월 Risk Report의 정렬·AI R&D 위험 평가 업데이트를 공개했다.

## 내용

- **등급 변경**: AI가 후계 모델을 훈련시키는 '자동화 AI R&D'의 재앙적 위험을 low → **uncertain**으로 상향. "더 이상 low라고 자신 있게 말할 수 없다"면서도 medium/high는 과장이라고 선을 그었다. misalignment 재앙 위험은 등급은 low 유지이나 "증가했다"고 명시 (8월에는 근거상 very low, 예방 차원에서 low).
- **근거는 내부 모델 'Model 7'**: 공개 Claude보다 훨씬 강한 미공개 내부 모델의 능력이 기존 분석을 앞질렀다는 판단. 특정 사고나 정렬 관련 관찰이 계기는 아니며, 일부 안전 검사가 더 이상 완전한 확신을 주지 못한다는 것이 이유다.
- **보안이 핵심 사유**: 어떤 프론티어 랩도 가장 정교하고 자원이 많은 공격자로부터 가중치·핵심 자산을 지킬 보안 수준에 도달하지 못했다고 평가. 자동화 R&D 임계값의 Frontier Safety Roadmap 목표 5개 중 4개 완료, 정렬 하위 목표와 업계 차원 권고는 미완.
- **대응 조치**: 차기 프론티어 모델 사전학습 시작을 1월로 연기 (가중치 보안·정렬 개선 목적, 불만족 시 추가 연기), 신모델을 능력 연구에 쓰기 전 14일 대기 실험, 가장 강한 모델용 고제한 컴퓨트 클러스터 도입 시작, RL 환경·사전학습 데이터 정화 확대.
- **현 상태**: AI R&D를 완전히 자동화하지는 못했지만, 모델이 개선안을 처음부터 끝까지 독립적으로 만들어 프로덕션에 바로 쓸 수 있는 사례는 이미 관찰됐다고 밝혔다.

## 맥락

- 11월 30일 Amodei의 사전학습 6주 연기 선언([[concepts/amodei-pace-the-frontier-part-2]] 관련 흐름)의 근거 문서가 나온 셈이다. '페이싱'을 말로만이 아니라 자사 위험 등급표의 숫자로 공개했다는 점이 다르다.
- 평가 방식도 바뀐다: 앞으로는 사전학습 전, RL 전, 내부 배포 전, 외부 배포 전에 각각 위험 평가를 쓰고 Responsible Scaling Officer 승인을 거친다.

## 주의점

- Anthropic 스스로 평가가 주관적 판단에 상당 부분 기대고 있으며 해석의 여지가 넓다고 밝혔다. 다음 전체 위험 보고서는 수개월 내 공개 예정.
