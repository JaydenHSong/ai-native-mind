---
title: "OpenAI 'People must remain in control' — 초지능 공유 안전 기준 제안, 9월 학습 일시정지 공개 (11-30)"
source_url: "https://openai.com/index/people-must-remain-in-control-of-the-future"
source_type: "analysis"
authors: ["sam-altman", "greg-brockman"]
published: 2026-11-30
fetched: 2026-12-01
tags: [openai, superintelligence, ai-governance, safety-standards, perplexity, pace-the-frontier]
status: raw
---

# OpenAI 'People must remain in control' — 초지능 공유 안전 기준 제안, 9월 학습 일시정지 공개 (11-30)

> 11월 30일 OpenAI 공동창업자 Sam Altman·Greg Brockman이 입장문 'People must remain in control of the future'를 냈다. Amodei의 'Pace the Frontier Part 2' 공개 몇 시간 뒤 나온, 같은 취지의 자발적 업계 합의 제안이다. 법이나 집행 기구는 제안하지 않았고, 수치·기한도 없다.

## 내용

- **두 원칙**: (1) 초지능이 사람보다 얼마나 똑똑해질 수 있는지에 대한 진화하는 상한 — 안전·보안·정렬 기법에 대한 신뢰가 쌓이고 인간 능력이 커지면 완화된다. (2) 능력 임계값(threshold)을 넘기 전 충분한 안전장치를 입증할 것 — '증명 후 전진(proof-before-progress)'.
- **척도**: perplexity(모델이 다음 토큰을 얼마나 잘 예측하는지)를 모델 IQ의 가장 가까운 대용치로 제안했다. 첫 임계값 통과 기준은 monitorability(감시 가능성) — 모델이 커질수록 감시가 어려워졌기 때문이다. 근거는 수석 과학자 Jakub Pachocki의 11월 22일 글 'Perplexity and Intelligence'다. Pachocki가 공개한 내부 log-perplexity: GPT-3.5 약 0.99, GPT-4 약 0.91, 0.8 아래면 사이버·수학 변혁적 능력, 0.68~0.70 구간에 추가 능력 예상.
- **9월 일시정지 공개**: OpenAI는 9월에 최상위 모델의 학습·평가를 안전·보안 작업 위해 일시정지했다고 밝혔다. 8월 사이버 위험으로 프론티어 RL을 멈춘 전례와 같은 맥락이다. 회사 표현으로는 '실질적인 경쟁 비용'을 치른 결정이다.
- **한계**: 수치·기한·집행책이 없다. Pachocki 본인도 perplexity는 랩 간 비교가 어렵고 chain-of-thought 같은 기법의 이득을 놓친다고 인정했다. 공개된 수치는 OpenAI 내부 코드베이스 기준이라 외부 검증이 안 된다.
- **Amodei안과 대비**: Amodei는 의회 입법·60~90일 RSI 대기 의무·신설 기관 CAISSI의 릴리스 차단 권한을 요구했다. OpenAI안은 자발적 합의에 가깝고 구체성이 떨어진다. 서약 문구: "초지능을 절대 만들지 않느니, 인류의 통제권을 넘기는 방식으로 만드는 일은 하지 않겠다."

## 맥락

- 위키 AI 거버넌스·프론티어 페이싱 축. Amodei 'Pace the Frontier Part 2'(11-30 수집분)와 같은 날 나온 대응 제안으로 묶어 비교 페이지로 정리할 것.
- confidence는 medium 이하로 다룰 것 — 입장문 자체는 1차 출처이나, 제안의 실효성은 미검증이다.
