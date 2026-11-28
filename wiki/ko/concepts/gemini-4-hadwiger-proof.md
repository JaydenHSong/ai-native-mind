---
title: "Gemini 4 Carbon, 하드비거 추측 3차원 증명 — Lean 13,725줄 검증"
category: concepts
tags: [google, gemini-4, mathematics, hadwiger, lean, ai-for-science]
created: 2026-11-28
updated: 2026-11-28
sources:
  - "raw/articles/2026-11-28-gemini-4-hadwiger-proof.md"
related:
  - "[[concepts/google-cogentic-six-math-proofs]]"
  - "[[concepts/deepmind-gemini-4-quantum-agents-lean]]"
  - "[[concepts/gpt-6-astra-quantum-gravity]]"
  - "[[concepts/gemini-4-carbon-testing]]"
status: draft
confidence: medium
---

# Gemini 4 Carbon, 하드비거 추측 3차원 증명 — Lean 13,725줄 검증

## 쉽게 읽기

**비유**: 1957년부터 70년 동안 안 풀리던 수학 숙제가 있다. "볼록한 3차원 도형을 자기 자신을 조금 줄인 복사본 8개로 덮을 수 있는가?" AI(Gemini 4 Carbon)가 실험하듯 이리저리 시도해 답의 뼈대를 찾았고, 사람이 이해할 6쪽짜리 증명을 만들었다. 그리고 컴퓨터 검증 프로그램(Lean)이 증명 단계를 한 줄 한 줄 확인한 결과물이 13,725줄이다. 단, 컴퓨터가 확인했다는 것과 수학계가 인정했다는 것은 다르다.

| 용어 | 풀이 |
|------|------|
| **하드비거 추측** | 1957년 Hugo Hadwiger가 제기한 피복(덮기) 추측. 차원 d마다 2^d개의 축소 복사본이면 충분하다고 본다 |
| **Lean** | 수학 증명을 컴퓨터가 단계별로 검증할 수 있게 적는 형식 언어·프로그램 |
| **형식 검증** | 증명의 모든 단계를 기계가 확인하는 것. 사람이 "맞다"고 하는 것과는 다른 층위의 확인 |
| **프리프린트** | 동료 심사(다른 전문가의 검증)를 받기 전에 인터넷에 먼저 공개한 논문 초안 |
| **평행육면체** | 직육면체를 비스듬히 눌러 만든 3차원 도형. 이번 증명에서 경계 사례로 따로 처리됨 |

## 한줄 정의

2026-11-24 arXiv 프리프린트(arXiv:2611.32334, 11월 24일 게시·11월 25일 개정) — Google의 Dror Aiger·Goran Žužić과 일리노이대 Sariel Har-Peled가 1957년 Hugo Hadwiger가 제기한 피복 추측의 3차원 경우를 증명했다고 주장한다. 증명은 Gemini 4 Carbon 기반 실험 하네스가 최소한의 인간 조향으로 찾았다고 논문에 명시했다.

## 핵심 내용

- **문제**: 볼록한 3차원 도형은 자기 자신을 조금 축소한 복사본 몇 개로 덮을 수 있는가. 하드비거 추측은 차원 d마다 2^d개면 충분하다고 본다. 3차원이면 8개다. 기존 최선은 2023년 Prymak의 14개였다.
- **증명 아이디어**: '2+6=8 종결선 조명법'. 위·아래 두 방향의 빛으로 대부분을 비추고, 남은 적도 부근의 경계 곡선을 6개의 호로 나눠 각각 하나씩 비춘다. 평행육면체는 경계 사례로 따로 처리한다. 논문 본문은 약 6쪽.
- **AI의 역할**: Gemini 4 Carbon 기반 실험 하네스가 증명의 뼈대와 직관을 찾았고, 같은 모델의 에이전틱 하네스가 Lean 4 형식 검증(34개 파일, 약 13,725줄)을 자동 생성했다. 저자 3인이 수학을 검증하고 논문을 작성했다.
- **검증 상태**: 동료심사 전 프리프린트. Lean 검증은 기계가 증명 단계를 확인했다는 뜻이지, 수학계가 결과를 인정했다는 뜻은 아니다. 4차원 이상은 여전히 미해결이다.
- **의미**: 사람이 이해할 6쪽 증명과 컴퓨터가 확인하는 1만 3천 줄 검증본이라는 두 가지 결과물을 동시에 낸 사례다.

## 왜 중요한가 (1인 개발자 관점)

1. **'증명했다'와 '검증됐다'의 층위가 나뉜다**: Lean 13,725줄은 기계적 확인이고, 수학계의 인정은 별개다. AI가 만든 과학 주장일수록 이 구분이 핵심이다 — [[concepts/gpt-6-astra-quantum-gravity]]의 프리프린트와 대조하면, 이쪽은 최소한 기계 검증이라는 한 층을 더 가졌다.
2. **두 가지 결과물의 동시 생산**: 사람이 읽는 6쪽 증명 + 기계가 확인하는 13,725줄. 에이전틱 하네스가 '설명'과 '검증'을 함께 뽑아내는 패턴이다. [[concepts/deepmind-gemini-4-quantum-agents-lean]]의 양자 알고리즘 Lean 증명과 같은 계열이다.
3. **AI 수학 증명 주간의 한 축**: 같은 주 GPT-6 Astra 양자중력 프리프린트와 함께, AI-for-science가 '발견' 단계에 들어간 사례가 연달아 나왔다. 11월 24~26일 Cogentic·OpenAI 수학 원고([[concepts/google-cogentic-six-math-proofs]], [[concepts/openai-math-manuscripts-omega-9-4]])와 이어지는 흐름이다.

## 한계 (명시)

- 동료심사 전 프리프린트 — 수학계가 결과를 인정했다는 뜻이 아니다. Lean 검증은 증명 단계의 기계적 확인일 뿐이다.
- 4차원 이상은 여전히 미해결이다. 3차원 증명이 고차원으로 일반화되는 것은 아니다.
- '최소한의 인간 조향'이라는 표현의 정확한 범위는 논문만으로는 알기 어렵다. 저자 3인이 수학 검증과 논문 작성을 맡았다.

## 관련 개념

- [[concepts/google-cogentic-six-math-proofs]] — Google Cogentic, 하루 만에 수학 증명 6편, Lean 형식화 부재와 대조
- [[concepts/deepmind-gemini-4-quantum-agents-lean]] — DeepMind Gemini 4 에이전트 팀의 Lean 증명 양자 알고리즘 개선
- [[concepts/gpt-6-astra-quantum-gravity]] — 같은 주 GPT-6 Astra와 함께 쓴 양자중력 프리프린트
- [[concepts/gemini-4-carbon-testing]] — Gemini 4 'Carbon' 내부 테스트, 코딩 성능 Opus 5.5급 평가

## 참고 소스

- [Gemini 4 Carbon, 70년 된 하드비거 추측 3차원 증명 찾았다 — Lean 13,725줄 검증 (arXiv:2611.32334, 11-24 게시·11-25 개정)](raw/articles/2026-11-28-gemini-4-hadwiger-proof.md)
