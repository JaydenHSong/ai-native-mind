---
title: "Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기·RSI 속도 제한 (11-30)"
category: concepts
tags: [amodei, anthropic, pace-the-frontier, recursive-self-improvement, ai-governance, pretraining]
created: 2026-11-30
updated: 2026-12-01
sources:
  - "raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md"
  - "raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md"
related:
  - "[[concepts/amodei-axios-free-will-rebuttal]]"
  - "[[concepts/recursive-self-improvement]]"
  - "[[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]]"
  - "[[concepts/deepmind-agents-compute-allocation]]"
  - "[[concepts/openai-shared-safety-standards]]"
status: draft
confidence: medium
---

# Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기·RSI 속도 제한 (11-30)

## 쉽게 읽기

**비유**: 경주용 차 팀 감독이 "다음 경주용 엔진을 만드는 걸 6주 미루겠다. 안전장치와 브레이크를 먼저 더 튼튼하게 만들겠다"고 선언한 셈이다. 경주를 그만두는 게 아니라, 너무 빨리 달리다 사고 날 구간에서 속도를 조절하겠다는 것이다. 그리고 "엔진이 스스로 다음 엔진을 설계하는 일"에는 60~90일의 대기 시간을 두자고 법으로 만들자고 제안했다.

| 용어 | 풀이 |
|------|------|
| **사전학습 (pretraining)** | 모델이 방대한 데이터를 읽으며 기본 능력을 익히는 첫 단계 — 가장 비싸고 오래 걸림 |
| **재귀적 자기개선 (RSI)** | AI가 스스로를 계속 업그레이드해서 더 똑똑해지는 닫힌 고리 |
| **내장 평가자 (embedded evaluator)** | 회사 안에 상주하며 직원처럼 내부 자료를 보고 위험을 점검하는 외부 평가자 |
| **가중치 보안** | 모델의 핵심 설계도(가중치)가 도난·유출되지 않게 지키는 일 |
| **페이싱 (pacing)** | 개발을 멈추지 않고, 위험한 구간에서 속도를 조절하는 것 |

## 한줄 정의

2026-11-30 — Anthropic CEO Dario Amodei가 darioamodei.com에 'We Must Pace the Frontier, Part 2'를 게재했다. 차기 프론티어 모델의 사전학습 시작을 11월에서 최소 6주 미뤄 1월로 옮기고, 프론티어 AI 법의 다섯 가지 원칙을 제시했다. IPO 이후 첫 성명으로, 구체적인 학습 일정과 연결한 점이 새롭다.

## 핵심 내용

- **6주 연기**: 차기 프론티어 모델 사전학습을 최소 6주 연기(11월 시작 → 1월 시작). 이유는 가중치 보안과 정렬 기준이 아직 미달이라서다. 사고가 원인이 아닌 선제 조치다. 연기된 모델명·규모·컴퓨트량은 공개하지 않았고, '만족' 기준도 공개하지 않아 1월 이후 추가 연기 가능성을 열어뒀다. 소규모 내부 R&D는 멈추지 않았다.
- **다섯 가지 입법 원칙**: (1) 위험 평가 의무 — 공개 시점이 아니라 학습·내부 배포 시점에도 평가하고 중대 사고를 공개한다. (2) 테스트·감사 — 정부 또는 면허 받은 제3자가 생물·사이버·통제 상실 등 국가안보 위험을 의무 테스트하고, 릴리스·학습을 차단할 수 있는 행정 절차를 둔다. (3) 직원 수준 접근 권한을 가진 내장 평가자 — 은행 감독을 모델로 한 상주 평가. (4) 완전 재귀적 자기개선 속도 제한 — 더 유능한 모델이 차기 모델의 능력을 높이는 데 쓰이지 못하게 60~90일 대기, 정렬·보안 작업은 예외. (5) 프론티어 페이싱 — 컴퓨트 상한보다 능력 임계값과 안전·보안 요건을 함께 적용한다. 연방 법안은 하한(floor)으로 두고 주가 더 강하게 규제할 수 있어야 하며, 규제 준수가 손해배상 소송 면책이 돼서는 안 된다고 했다.
- **자발적 조치**: 새 프론티어 모델을 능력 연구에 쓰기 전 14일 대기(RSI 실험). 오용 분류기 기준이 미달인 일부 모델의 일반 공개 보류. 수십 명의 시니어 능력 연구자를 정렬·보안·모니터링으로 무기한 이동했고 100명 이상 추가 이동 예정. AI 보조 검토로 내부 보안 이슈 18,000개 이상을 찾아 수정했다. 가장 민감한 추론·학습은 제한 클러스터로 옮겼고, 서드파티 소프트웨어를 Claude로 만든 내부 도구로 교체해 공급망 공격 면적을 줄인다.
- **'페이싱은 중단이 아니다'**: Amodei는 개발 중단을 지지하지 않는다고 반복했다. 멈추는 게 아니라 위험한 구간을 안전하게 지나는 속도를 조절한다는 입장이다. 미국 프론티어 랩은 서로 수개월 차이, 중국 모델보다 6~12개월 앞서 있다는 게 그의 프레임이라 6주 지연도 업계 시간으로는 크다고 했다.
- **선행 맥락**: Anthropic 직원 1,178명이 정부에 자동화 R&D 페이싱 도구를 요청한 바 있고, OpenAI는 8월 사이버 위험으로 프론티어 RL을 일시정지한 전례가 있다. Amodei는 의회에 MATCH·AI OVERWATCH·Chip Security 법안의 NDAA 포함도 촉구했다.

## 왜 중요한가 (1인 개발자 관점)

1. **다음 Claude 세대의 일정이 실제로 밀렸다**: 1월은 사전학습 '시작'일 뿐, 후처리·평가·출시까지 합하면 출시 일정은 더 뒤로 간다. Claude 의존 로드맵은 1월 시작 + 후처리 기간으로 다시 짜야 한다.
2. **RSI에 처음으로 구체적인 숫자가 붙었다**: 60~90일 대기(입법안)와 14일 대기(자발적 실험). 재귀적 자기개선 논의가 철학에서 일정표로 넘어가는 중이다. [[concepts/recursive-self-improvement]]의 guardrail 축이다.
3. **가중치 보안이 프론티어 개발의 전제 조건이 됐다**: 제한 클러스터·의존성 축소·AI 보조 취약점 스윕이 "보너스 강화"가 아니라 "출시 전제"로 격상됐다. 모델을 호스팅·운영하는 쪽의 체크리스트로 그대로 쓸 수 있다.
4. **안전 언어가 아니라 일정 비용으로 증명됐다**: 6주 연기는 말뿐인 안전 서사가 아니라 실제 스케줄 비용이다. IPO 직후라는 시점과 합쳐 읽으면, 안전 서사와 출시 속도의 간극을 재는 잣대가 된다.

## 2026-11-30 후속 — OpenAI의 대응 제안: 같은 방향, 느슨한 강도

Amodei 에세이 공개 몇 시간 뒤, OpenAI 공동창업자 Sam Altman·Greg Brockman이 입장문 'People must remain in control of the future'를 냈다. 방향은 같고 강도는 다르다.

- **두 원칙**: (1) 초지능이 사람보다 얼마나 똑똑해질 수 있는지에 대한 진화하는 상한. (2) 능력 임계값을 넘기 전 충분한 안전장치 입증. 척도는 perplexity(모델 IQ 대용치), 첫 관문은 monitorability(감시 가능성)다.
- **차이점**: Amodei가 의회 입법·60~90일 RSI 대기 의무·신설 기관의 차단 권한을 요구한 반면, OpenAI안은 자발적 업계 합의에 가깝고 수치·기한·집행책이 없다. Pachocki 본인도 perplexity는 랩 간 비교가 어렵다고 인정했다.
- **공개된 사실**: OpenAI는 9월에 최상위 모델의 학습·평가를 안전·보안 작업 위해 일시정지했다고 밝혔다. Amodei의 6주 연기와 같은 '멈춤'의 공개 사례다.
- 상세: [[concepts/openai-shared-safety-standards]]

## 모순 플래그 (긴장)

- **'페이싱은 중단이 아니다' vs 실제 일정 비용**: Amodei는 중단을 지지하지 않는다고 하면서도, 사전학습 6주 연기와 100명 이상의 연구자 이동이라는 실질적 비용을 치렀다. 비판자들은 "6주는 상징적"이라고 하고, 지지자들은 "일정 비용을 치른 첫 사례"라고 본다. 어느 쪽인지는 1월에 연기가 풀리는지로 가려진다.
- **자발적 실험 vs 법제화의 간극**: 14일 RSI 대기는 자발적 실험이고 영구화를 약속하지 않았다. 60~90일 대기는 입법안일 뿐 초안 법안도 아니다. "실험은 하되 약속은 안 한다"는 구조라, 후속 조치(Responsible Scaling Policy 업데이트·시스템 카드)가 나올 때까지는 선언 단계로 다룰 것.

## 한계 (명시)

- 에세이 원문이 아니라 상세 요약 보도를 통해 정리했다. 원문 인용은 요약본의 전달을 따른다. confidence medium.
- 연기된 모델명·규모·컴퓨트량·'만족' 기준이 미공개라, 연기의 실질 규모를 가늠할 수 없다.
- 능력 측정 기준(capability yardstick)이 없어서 원칙 5(능력 임계값 기반 차단)는 오늘 당장 법으로 쓸 수 없는 상태라고 Amodei 스스로 인정했다.

## 관련 개념

- [[concepts/amodei-axios-free-will-rebuttal]] — Amodei의 자유의지 반박, 같은 달의 거버넌스 발언
- [[concepts/recursive-self-improvement]] — RSI 속도 제한(60~90일·14일 대기)의 개념 축
- [[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]] — 2027년 3년치 진전 전망, 같은 주간의 반대쪽 주장
- [[concepts/deepmind-agents-compute-allocation]] — DeepMind의 RSI 선 긋기, Amodei와 같은 방향의 다른 표현
- [[concepts/openai-shared-safety-standards]] — 같은 날 나온 OpenAI의 대응 제안, 입법안 vs 자발안 비교

## 참고 소스

- [Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기, RSI 14일 대기 (11-30)](raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md)
- [OpenAI 'People must remain in control' — 초지능 공유 안전 기준 제안, 9월 학습 일시정지 공개 (11-30)](raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md)
