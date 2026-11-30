---
title: "재귀적 자기개선 (RSI) — AI가 AI를 개선하는 닫힌 고리"
category: concepts
tags: [recursive-self-improvement, rsi, deepmind, anthropic, ai-research, compute]
created: 2026-11-30
updated: 2026-11-30
sources:
  - "raw/articles/2026-11-30-deepmind-recursive-self-improvement-ft.md"
  - "raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md"
  - "raw/articles/2026-11-29-aschenbrenner-q3-letter-ai-accelerating-ai-research.md"
related:
  - "[[concepts/deepmind-agents-compute-allocation]]"
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]]"
  - "[[concepts/metr-anthropic-ai-rd-acceleration]]"
  - "[[concepts/amodei-axios-free-will-rebuttal]]"
status: draft
confidence: medium
---

# 재귀적 자기개선 (RSI) — AI가 AI를 개선하는 닫힌 고리

## 쉽게 읽기

**비유**: 요리사가 자기가 만든 요리를 먹어 보고 레시피를 고치고, 고친 레시피로 다시 요리해서 또 고치는 식이다. 요리사가 스스로를 가르치는 속도가 빨라지면, 요리 실력이 혼자서 계속 올라간다. AI 세계에서는 "AI가 다음 AI를 만드는 연구를 돕는" 일이 그 요리사에 해당한다. 문제는 이 고리가 너무 빨리 돌면 사람이 따라잡지 못하고, 어디서 멈춰야 할지 아무도 모른다는 것이다.

| 용어 | 풀이 |
|------|------|
| **재귀적 자기개선 (RSI)** | AI가 스스로를 계속 업그레이드해서 더 똑똑해지는 닫힌 고리 |
| **부분적 가속** | AI가 연구의 일부(자료 정리·코드 작성·실험 실행)를 도와 속도를 올리는 것 — 닫힌 고리는 아님 |
| **완전한 자기개선** | 새 모델이 사람의 개입 없이 다음 모델을 만드는 단계 — 아직 오지 않았다고 보는 쪽이 많음 |
| **대기 기간 (waiting period)** | 새 모델이 나와도 바로 다음 모델 연구에 쓰지 않고 기다리는 시간 |

## 한줄 정의

재귀적 자기개선(Recursive Self-Improvement, RSI)은 AI 시스템이 자신의 후계 모델을 만드는 연구·개발 과정에 직접 기여하면서, 그 기여가 다시 자신의 능력을 키우는 닫힌 고리를 뜻한다. 2026년 11월 말, DeepMind·Anthropic·Aschenbrenner가 같은 주에 각기 다른 각도에서 이 고리의 현재 위치를 말했다.

## 핵심 내용

- **DeepMind의 인정 (11-29, FT 인터뷰)**: DeepMind 수석 부사장 Koray Kavukcuoglu는 최근 Gemini 4세대 4종(Argon·Carbon·Hydrogen·Neon)의 성과와 더 빠른 출시 속도가 AI 시스템이 스스로를 개선하는 데 도움을 받은 결과라고 말했다. 한 랩의 수석이 재귀적 자기개선을 이처럼 직접적으로 인정한 것은 처음에 가깝다. 다만 인간 감독을 AI에 완전히 넘기지는 않겠다고 약속했고, AGI 도달이 여전히 연구실의 '북극성'이라고 했다. 주의: Google은 이 효과를 컴퓨트 증가나 일반 엔지니어링과 분리한 수치를 공개하지 않았다.
- **Aschenbrenner의 수치 (11-24 서한, 11-28 확산)**: 2026년 8월 말 기준 Anthropic에서 연구자 1시간당 AI 에이전트가 19시간 일했고, OpenAI 연구 부문은 8배였다. METR 추산으로 Anthropic의 역량 진전 속도는 2024년 3월~2025년 10월 대비 약 2배(1.9배, 95% 구간 1.5~2.8배)다. 2026년 9월 기준 Anthropic은 전체 컴퓨트의 약 15%를 Claude 내부 사용에 할애한 것으로 추산했다. 전망: 2027년 한 해에 과거 3년치(중간값, 범위 2~6년) 기술 진전이 일어날 수 있다.
- **Amodei의 속도 제한 (11-30 에세이)**: RSI를 켜짐·꺼짐이 아니라 스펙트럼으로 본다. 칩 수학을 다듬거나 데이터를 거르는 일은 일상적이지만, 완전 자율적인 후계자 사슬은 위험하다고 선을 그었다. 제안: 더 유능한 모델이 차기 모델의 능력을 높이는 데 쓰이지 못하게 60~90일 대기(입법안), 정렬·보안 작업은 예외. 자발적 실험으로는 새 프론티어 모델을 능력 연구에 쓰기 전 14일 대기를 이미 시행 중이다.
- **OpenAI의 임계값 선언 (선행)**: OpenAI는 GPT-6.2 Astra를 외부 배포된 첫 'AI 자기개선 High 임계값' 충족 모델로 선언한 바 있다. Anthropic S-1/A에도 내부 추정치로 미래 모델이 'AI 덕분의 극적 가속' 임계값에 곧 도달할 수 있다는 문구가 있다.
- **DeepMind의 선 긋기 (11-28 수집분)**: 같은 DeepMind 수석은 며칠 전만 해도 완전한 재귀적 자기개선은 아직 멀다고 선을 그었고, 에이전트에 Gemini 실험 컴퓨트 배분을 위임했다는 발언도 있었다. "부분적 가속은 진행 중, 완전한 닫힌 고리는 아직"이라는 입장이다.

## 왜 중요한가 (1인 개발자 관점)

1. **'AI가 AI를 만든다'는 말이 측정 가능한 수치가 됐다**: 연구자 1시간당 에이전트 19시간, 진전 속도 1.9배, 내부 컴퓨트 15% — 추정치이긴 하지만, RSI 논의가 철학에서 수치로 넘어가는 중이다.
2. **2027년 계획의 전제가 흔들린다**: 한 해에 3년치 진전이 일어난다면, 지금 짜는 1년짜리 로드맵은 몇 달 만에 낡는다. "무엇을 직접 만들고, 무엇을 AI 발전에 맡길 것인가"를 자주 다시 물어야 한다.
3. **속도 제한이 일정표에 들어오기 시작했다**: 14일·60~90일이라는 구체적인 대기 기간이 나왔다. RSI가 거버넌스·릴리스 일정의 변수로 들어왔다는 뜻이다. Claude 의존 로드맵을 짤 때 다음 세대 출시 간격이 늘어날 수 있음을 감안해야 한다.
4. **'부분'과 '완전'을 구분하는 게 실무의 핵심이다**: 연구 보조·컴퓨트 배분·코드 작성은 이미 일어나고 있고, 완전 자율 후계자 사슬은 아직 오지 않았다는 게 랩들의 공통된 선이다. 이 경계가 어디인지를 아는 것이 과장된 주장과 실제 변화를 가르는 기준이다.

## 모순 플래그 (긴장)

- **Aschenbrenner의 '이미 가속 중' vs DeepMind·Amodei의 '완전한 RSI는 아직'**: Aschenbrenner는 2027년 한 해에 3년치 진전을 점치지만, DeepMind는 완전한 재귀적 자기개선이 아직 멀다고 했고, Amodei는 인간 감독 없는 연속 프론티어 모델 자기 생성은 안전하지 않다고 선을 그었다. 11-29/30 업데이트: DeepMind 수석이 "AI가 스스로를 개선하는 데 도움을 줬다"고 직접 인정하면서, 한쪽의 주장이 수석 발언으로 뒷받침되는 모양이 됐다. 다만 DeepMind는 효과를 분리한 수치를 내놓지 않았고, '도움'과 '닫힌 고리'는 다른 단계다. 쟁점은 여전히 '부분적 가속'과 '완전한 자기개선'의 경계이며, 이 페이지는 그 경계를 계속 추적한다.
- **Amodei의 60~90일 대기 vs 14일 실험**: 입법안(60~90일)과 자발적 실험(14일) 사이의 간극이 크다. 14일은 "가장 빡빡한 고리를 끊기" 위한 최소 조치로, 완전한 닫힌 고리를 막는 장치라기보다 속도 조절의 시범이다. 후속 조치(Responsible Scaling Policy 업데이트)가 나올 때까지 선언 단계로 다룰 것.

## 한계 (명시)

- DeepMind 발언은 인터뷰 기반이며 효과를 분리한 수치가 없다 — 회사 서사로 다룰 것. confidence medium.
- Aschenbrenner 수치는 유출 서한의 2차 요약 보도에 의존하며 펀드 자체 추산이다. METR 1.9배는 95% 구간(1.5~2.8배)이 있는 추정치다.
- Amodei의 60~90일 대기는 입법안일 뿐 초안 법안도 아니고, 14일 대기는 영구화를 약속하지 않았다.

## 관련 개념

- [[concepts/deepmind-agents-compute-allocation]] — DeepMind, 에이전트에 Gemini 실험 컴퓨트 배분 — '아직 멀다'는 선 긋기의 반대쪽 증거
- [[concepts/amodei-pace-the-frontier-part-2]] — 60~90일 대기 제안·14일 실험의 원천
- [[concepts/aschenbrenner-q3-letter-ai-accelerating-ai-research]] — 2027년 3년치 진전 전망, RSI 가속 주장의 수치 근거
- [[concepts/metr-anthropic-ai-rd-acceleration]] — METR의 Anthropic AI 연구 가속 측정, 1.9배 추정치의 원천
- [[concepts/amodei-axios-free-will-rebuttal]] — Amodei의 재귀적 자기개선 안전선

## 참고 소스

- [DeepMind 수석 'AI가 AI 연구를 돕는다' — Gemini 4세대 성과 배경, FT 인터뷰 (11-29)](raw/articles/2026-11-30-deepmind-recursive-self-improvement-ft.md)
- [Amodei 'Pace the Frontier Part 2' — 차기 모델 사전학습 6주 연기, RSI 14일 대기 (11-30)](raw/articles/2026-11-30-amodei-pace-the-frontier-part-2.md)
- [Aschenbrenner Q3 서한 — AI가 AI 연구를 가속, 2027년에 3년치 진전 (11-24)](raw/articles/2026-11-29-aschenbrenner-q3-letter-ai-accelerating-ai-research.md)
