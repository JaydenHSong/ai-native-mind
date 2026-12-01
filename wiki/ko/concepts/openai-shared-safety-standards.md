---
title: "OpenAI 공유 안전 기준 제안 — 초지능 상한·퍼플렉서티 임계값·9월 학습 일시정지 (11-30)"
category: concepts
tags: [openai, superintelligence, ai-governance, safety-standards, perplexity, pace-the-frontier]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md"
related:
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/openai-perplexity-intelligence-pacing]]"
  - "[[concepts/recursive-self-improvement]]"
status: draft
confidence: medium
---

# OpenAI 공유 안전 기준 제안 — 초지능 상한·퍼플렉서티 임계값·9월 학습 일시정지 (11-30)

## 쉽게 읽기

**비유**: 경주용 차 팀(OpenAI)이 "우리끼리 속도 제한을 정하자. 차가 얼마나 빠른지 재는 자(퍼플렉서티)도 같이 쓰자"고 제안한 셈이다. 다만 "몇 km/h까지"인지 숫자는 없고, 어기면 어떻게 되는지도 안 정했다. 같은 날 나온 Anthropic의 제안(법으로 정하자)과 비교하면 훨씬 느슨하다.

| 용어 | 풀이 |
|------|------|
| **초지능 (superintelligence)** | 거의 모든 인지 과제에서 인간을 뛰어넘는 AI |
| **퍼플렉서티 (perplexity)** | 모델이 다음 단어를 얼마나 잘 맞추는지 재는 수치 — 낮을수록 똑똑하다는 신호 |
| **능력 임계값 (capability threshold)** | "이 선을 넘으려면 안전장치를 먼저 증명하라"는 기준선 |
| **Monitorability (감시 가능성)** | 모델이 뭘 하고 있는지 사람이 들여다보고 이해할 수 있는 정도 |
| **Proof-before-progress** | 다음 단계로 가기 전에 안전을 먼저 증명하는 원칙 |

## 한줄 정의

2026-11-30 — OpenAI 공동창업자 Sam Altman·Greg Brockman이 입장문 'People must remain in control of the future'를 내고, 초지능이 사람보다 얼마나 똑똑해질 수 있는지에 대한 진화하는 상한과 임계값 통과 전 안전장치 입증을 업계 공통 기준으로 제안했다.

## 핵심 내용

- **두 원칙**: (1) 초지능이 사람보다 얼마나 똑똑해질 수 있는지에 대한 진화하는 상한 — 안전·보안·정렬 기법에 대한 신뢰가 쌓이고 인간 능력이 커지면 완화된다. (2) 능력 임계값(threshold)을 넘기 전 충분한 안전장치를 입증할 것 — '증명 후 전진(proof-before-progress)'.
- **척도**: perplexity(모델이 다음 토큰을 얼마나 잘 예측하는지)를 모델 IQ의 가장 가까운 대용치로 제안했다. 첫 임계값 통과 기준은 monitorability(감시 가능성) — 모델이 커질수록 감시가 어려워졌기 때문이다. 근거는 수석 과학자 Jakub Pachocki의 11월 22일 글 'Perplexity and Intelligence'다. Pachocki가 공개한 내부 log-perplexity: GPT-3.5 약 0.99, GPT-4 약 0.91, 0.8 아래면 사이버·수학 변혁적 능력, 0.68~0.70 구간에 추가 능력 예상.
- **9월 일시정지 공개**: OpenAI는 9월에 최상위 모델의 학습·평가를 안전·보안 작업 위해 일시정지했다고 밝혔다. 8월 사이버 위험으로 프론티어 RL을 멈춘 전례와 같은 맥락이다. 회사 표현으로는 '실질적인 경쟁 비용'을 치른 결정이다.
- **한계**: 수치·기한·집행책이 없다. Pachocki 본인도 perplexity는 랩 간 비교가 어렵고 chain-of-thought 같은 기법의 이득을 놓친다고 인정했다. 공개된 수치는 OpenAI 내부 코드베이스 기준이라 외부 검증이 안 된다.
- **서약 문구**: "초지능을 절대 만들지 않느니, 인류의 통제권을 넘기는 방식으로 만드는 일은 하지 않겠다."

## Amodei안과 대비

| 축 | Amodei (Anthropic, 11-30) | Altman·Brockman (OpenAI, 11-30) |
|---|---|---|
| **형식** | 의회 입법 요구 | 자발적 업계 합의 제안 |
| **RSI 속도 제한** | 60~90일 대기 의무화 | 언급 없음 |
| **집행** | 신설 기관 CAISSI의 릴리스 차단 권한 | 집행 기구 없음 |
| **척도** | 능력 임계값 + 안전·보안 요건 (측정 기준 미비 인정) | perplexity + monitorability (비교 어렵다고 자인) |
| **자발적 조치** | 14일 대기 실험·100명 이상 이동·6주 연기 | 9월 학습·평가 일시정지 공개 |
| **구체성** | 다섯 가지 입법 원칙 | 두 가지 원칙, 수치 없음 |

## 왜 중요한가 (1인 개발자 관점)

1. **같은 날 두 랩이 '페이싱'에 동의했다**: Amodei의 입법안과 OpenAI의 자발안 — 방향은 같고 강도는 다르다. 프론티어 개발 속도 논쟁이 '할 것이냐'가 아니라 '어떻게 강제할 것이냐'로 넘어갔다.
2. **perplexity가 능력의 자가 됐다**: GPT-3.5 0.99 → GPT-4 0.91 → 0.8 아래면 변혁적 능력이라는 수치가 공개됐다. 모델 능력 평가의 내부 기준을 엿볼 수 있는 드문 자료다.
3. **9월 일시정지가 공개됐다**: OpenAI도 안전을 위해 최상위 모델 학습을 멈춘 적이 있다고 밝혔다. '멈춤'이 경쟁에서 손해가 아니라 업계 관행이 될 수 있다는 신호다.
4. **실효성은 아직 선언 단계**: 수치·기한·집행책이 없어, 이 제안이 실질적 제약이 될지는 후속 조치(평가 기준 공개·랩 간 합의)가 나올 때까지 판단 불가다.

## 모순 플래그 (긴장)

- **'공유 기준' vs '검증 불가 수치'**: OpenAI가 공유 기준으로 제안한 perplexity 수치는 자사 내부 코드베이스 기준이라 외부에서 재현·검증이 안 된다. 공유 기준이 되려면 측정법부터 공개돼야 한다.
- **9월 일시정지의 투명성**: 일시정지의 기간·범위·재개 시점이 공개되지 않았다. Amodei의 6주 연기(구체적 일정 공개)와 대비된다.

## 한계 (명시)

- OpenAI 원문이 아니라 TechCrunch·ThinkFacility·Unite.ai 등 2차 보도 교차 확인으로 정리했다. 원문 인용은 보도 전달을 따른다. confidence medium.
- Pachocki의 perplexity 수치는 내부 측정이며, GPT-5 이후 구간(0.8 이하)의 능력 예측은 추정치다.

## 관련 개념

- [[concepts/amodei-pace-the-frontier-part-2]] — 같은 날 나온 Amodei의 입법안, 비교 대상
- [[concepts/openai-perplexity-intelligence-pacing]] — Pachocki의 11월 22일 퍼플렉서티 속도 제한 제안, 이 문서의 근거
- [[concepts/recursive-self-improvement]] — RSI 속도 제한 논쟁의 개념 축
- [[concepts/claude-lattice-crypto-quantum-attack]] — 같은 날 나온 Anthropic의 격자 암호 연구, AI 발견의 실증

## 참고 소스

- [OpenAI 'People must remain in control' — 초지능 공유 안전 기준 제안, 9월 학습 일시정지 공개 (11-30)](raw/articles/2026-12-01-openai-shared-safety-standards-superintelligence.md)
