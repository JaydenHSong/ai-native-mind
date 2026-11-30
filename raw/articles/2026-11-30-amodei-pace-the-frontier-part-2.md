---
title: "Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기, RSI 14일 대기 (11-30)"
source_url: "https://explainx.ai/blog/dario-amodei-pace-frontier-part-2-six-week-pretraining-delay-november-2026"
source_type: "analysis"
authors: ["dario-amodei"]
published: 2026-11-30
fetched: 2026-11-30
tags: [amodei, anthropic, pace-the-frontier, recursive-self-improvement, ai-governance, pretraining]
status: raw
---

# Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기, RSI 14일 대기 (11-30)

> Anthropic CEO Dario Amodei가 11월 30일 darioamodei.com에 'We Must Pace the Frontier, Part 2'를 게재했다. 차기 프론티어 모델 사전학습 시작을 11월에서 최소 6주 미뤄 1월로 옮기고, 프론티어 AI 법의 다섯 가지 원칙을 제시했다. IPO 이후 첫 성명으로, 구체적인 학습 일정과 연결한 점이 새롭다.

## 내용

- **6주 연기**: 차기 프론티어 모델 사전학습을 최소 6주 연기(11월 시작 → 1월 시작). 이유는 가중치 보안(weight security)과 정렬(alignment) 기준이 아직 미달이라서다. 사고가 원인이 아닌 선제 조치다. 연기된 모델명·규모·컴퓨트량은 공개하지 않았다. '만족' 기준도 공개하지 않아 1월 이후 추가 연기 가능성을 열어뒀다. 소규모 내부 R&D는 멈추지 않았다.
- **다섯 가지 입법 원칙**: (1) 위험 평가 의무 — 공개 시점이 아니라 학습·내부 배포 시점에도 평가하고 중대 사고를 공개한다. (2) 테스트·감사 — 정부 또는 면허 받은 제3자가 생물·사이버·통제 상실 등 국가안보 위험을 의무 테스트하고, 릴리스·학습을 차단할 수 있는 행정 절차를 둔다. (3) 직원 수준 접근 권한을 가진 내장 평가자(embedded evaluators) — 은행 감독을 모델로 한 상주 평가. (4) 완전 재귀적 자기개선(RSI) 속도 제한 — 더 유능한 모델이 차기 모델의 능력을 높이는 데 쓰이지 못하게 60~90일 대기, 정렬·보안 작업은 예외. (5) 프론티어 페이싱 — 컴퓨트 상한보다 능력 임계값과 안전·보안 요건을 함께 적용한다. 연방 법안은 하한(floor)으로 두고 주가 더 강하게 규제할 수 있어야 하며, 규제 준수가 손해배상 소송 면책이 돼서는 안 된다고 했다.
- **자발적 조치**: 새 프론티어 모델을 능력 연구에 쓰기 전 14일 대기(RSI 실험). 오용 분류기 기준이 미달인 일부 모델의 일반 공개 보류. 수십 명의 시니어 능력 연구자를 정렬·보안·모니터링으로 무기한 이동했고 100명 이상 추가 이동 예정. AI 보조 검토로 내부 보안 이슈 18,000개 이상을 찾아 수정했다. 가장 민감한 추론·학습은 제한 클러스터로 옮겼고, 서드파티 소프트웨어를 Claude로 만든 내부 도구로 교체해 공급망 공격 면적을 줄인다.
- **'페이싱은 중단이 아니다'**: Amodei는 개발 중단을 지지하지 않는다고 반복했다. 멈추는 게 아니라 위험한 구간을 안전하게 지나는 속도를 조절한다는 입장이다. 미국 프론티어 랩은 서로 수개월 차이, 중국 모델보다 6~12개월 앞서 있다는 게 그의 프레임이라 6주 지연도 업계 시간으로는 크다고 했다.
- **선행 맥락**: Anthropic 직원 1,178명이 정부에 자동화 R&D 페이싱 도구를 요청한 바 있고, OpenAI는 8월 사이버 위험으로 프론티어 RL을 일시정지한 전례가 있다. Amodei는 의회에 MATCH·AI OVERWATCH·Chip Security 법안의 NDAA 포함도 촉구했다.

## 맥락

- 위키 거버넌스·RSI 축의 핵심 1차 자료. Aschenbrenner Q3 서한(11-29 수집분)·DeepMind RSI 발언(11-30 수집분)과 같은 주간의 흐름으로 묶을 것.
- Responsible Scaling Policy·embedded evaluator·재귀적 자기개선 관련 페이지와 교차참조할 것.
- confidence는 medium 이하로 다룰 것 — 에세이 자체는 1차 출처이나, 수치·기준의 상당 부분이 미공개다.
