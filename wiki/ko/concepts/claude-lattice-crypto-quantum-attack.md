---
title: "Claude가 찾은 격자 암호 양자 공격 — ML-KEM·ML-DSA 이론적 약점, 실용 위협 없음 (11-30)"
category: concepts
tags: [anthropic, claude, lattice-cryptography, ml-kem, ml-dsa, post-quantum, lean, cryptography]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-claude-lattice-crypto-quantum-attack.md"
related:
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/recursive-self-improvement]]"
  - "[[concepts/deepmind-rsa-1024-agent-cryptanalysis]]"
status: draft
confidence: medium
---

# Claude가 찾은 격자 암호 양자 공격 — ML-KEM·ML-DSA 이론적 약점, 실용 위협 없음 (11-30)

## 쉽게 읽기

**비유**: 자물쇠 회사(Anthropic)가 자기 AI에게 "우리 자물쇠에 약점이 있는지 찾아봐"라고 시켰더니, AI가 자물쇠 설계도(수학)에 아주 작은 금을 찾아냈다. 다만 그 금을 이용해 자물쇠를 따려면 천문학적인 시간이 걸려서, 지금 쓰는 자물쇠는 안전하다. 그래도 "이 설계도가 영원히 안전할까?"라는 의문은 남았다.

| 용어 | 풀이 |
|------|------|
| **격자 암호 (lattice cryptography)** | 복잡한 격자(바둑판 같은 수학 구조) 문제를 풀기 어렵다는 점에 기대어 정보를 지키는 암호 방식 |
| **ML-KEM / ML-DSA** | 미국 표준(NIST)이 정한 양자컴퓨터에도 견디는 암호 표준 — ML-KEM은 키 교환, ML-DSA는 전자서명 |
| **준(準)다항 시간 (quasi-polynomial)** | 다항 시간보다 느리지만 지수 시간보다 훨씬 빠른 계산 속도 — 이론적으로 의미 있는 속도 |
| **Lean 4** | 수학 증명을 컴퓨터가 한 줄씩 검증해 주는 프로그램 — 사람이 쓴 증명의 오류를 잡아냄 |
| **CIRG** | 암호학자 21명이 모여 이번 결과를 독립적으로 평가한 그룹 |

## 한줄 정의

2026-11-30 — Anthropic의 미공개 Claude 연구 모델이 찾아낸 양자 알고리즘이 NIST 양자내성 표준 ML-KEM·ML-DSA의 기반인 구조 격자 수학에 이론적으로 더 빠른 공격이 가능함을 보였으나, 실제 쓰는 크기에서는 기존 공격보다 훨씬 비싸 실용적 위협은 없다는 결론이 나왔다.

## 핵심 내용

- **발견**: 대표 논문(283쪽) "Galactic quasi-polynomial quantum algorithms for integral and module lattices" — 준다항 시간 양자 알고리즘이 Module-LWE·Ring-LWE 일부 버전을 기존 최선 방법보다 점근적으로 더 빠르게 푼다. 나머지 3편은 최악-평균 사례 축소, 듀얼 공격의 양자 역방향, 고전 암호 축소 강화 등 동반 결과다.
- **대상**: NIST 표준 ML-KEM(FIPS 203, 키 교환)·ML-DSA(FIPS 204, 전자서명)가 의존하는 구조 격자 수학. 비구조 격자·코드 기반·해시 기반 서명·RSA는 영향 없음.
- **검증**: Lean 4 증명 132개 주요 정리를 증명 보조기 커널까지 기계 검증해 공개 저장소에 올렸다. 초안은 공개 전 외부 암호학자와 미국 정부에 공유했다.
- **독립 평가**: 21명 암호학자로 구성된 Cryptography Incident Review Group(CIRG)이 같은 날 초기 평가를 냈다. 표준 파라미터(ML-KEM-512·ML-DSA-44)에 적용하면 공격자 유리한 가정 하에서도 2^1000 양자 연산이 공격 비용에 한참 못 미치고, 실제 공격은 알려진 최선 공격보다 훨씬 비싸다.
- **회사의 입장**: 현재 시스템 보안은 변하지 않으며 ML-KEM·ML-DSA는 여전히 가장 강한 공개키 알고리즘 중 하나라고 했다. 다만 구조 격자에 대한 장기 신뢰는 낮아졌다고 밝혔다 — 앞으로 약점이 더 나올 수 있다는 신호다. 나머지 3편은 비구조 격자 암호에 대한 신뢰를 높였다.
- **맥락**: 7월에는 Claude 모델로 HAWK-256 챌린지 파라미터의 서명키를 복구한 사례가 있었다. 이번 공개는 모델로 암호 강도를 평가하는 지속 프로그램의 일부다. RSA-2048이 깨졌다는 소문은 근거 없음(독일 BSI 언급).

## 왜 중요한가 (1인 개발자 관점)

1. **AI가 수학 연구의 주체가 됐다**: 모델이 찾아낸 결과가 283쪽 논문 + 기계 검증 증명으로 나왔다. AI 보조 연구가 '도움' 단계를 넘어 '발견' 단계에 들어섰다는 증거다. [[concepts/recursive-self-improvement]]의 실증 축이다.
2. **'깨졌다'와 '약점이 있다'는 다르다**: 언론 자극과 달리 실제 결론은 "실용 위협 없음"이다. AI 보안 뉴스를 읽을 때 '점근적 결과'와 '실용적 공격'을 구분하는 잣대가 된다.
3. **표준의 수명이 흔들릴 수 있다**: Anthropic 스스로 구조 격자에 대한 장기 신뢰 하락을 말했다. ML-KEM·ML-DSA를 쓰는 시스템은 '표준이 바뀌면 갈아탈 수 있는 구조'(crypto-agility)를 갖춰야 한다는 실무 함의가 있다.
4. **책임 있는 공개의 사례**: 외부 암호학자·정부에 사전 공유하고, 독립 평가단의 평가를 함께 냈다. AI가 만든 민감한 연구 결과를 공개하는 방식의 기준이 된다.

## 모순 플래그 (긴장)

- **'이론적 돌파' vs '실용적 무의미'**: 알고리즘은 기존 방법보다 점근적으로 빠르지만, 표준 크기에서는 알려진 최선 공격보다 훨씬 비싸다. "AI가 암호를 깼다"는 헤드라인과 "아무것도 안 바뀐다"는 본문의 간극이 이 페이지의 핵심이다. CIRG 표현으로는 공격 규모가 "galactic(천문학적)"이다.
- **장기 신뢰 하락의 모호함**: Anthropic은 구조 격자 신뢰가 낮아졌다고 했지만, 그게 몇 년 단위 경고인지 수십 년 단위 경고인지 수치를 내놓지 않았다. '더 지켜보자'는 수준으로 다룰 것.

## 한계 (명시)

- 논문 원문이 아니라 The Hacker News·Quantum Computing Report 등 2차 보도 교차 확인으로 정리했다. 원문 인용은 보도 전달을 따른다. confidence medium.
- 132개 Lean 정리의 형식 명제가 논문의 주장과 얼마나 충실히 대응하는지는 Anthropic 스스로 독자의 판단에 맡겼다.
- ML-KEM·ML-DSA는 랭크 k를 늘리고 링 차수 n=256을 고정해 보안을 키우는 방식이라, 이번 공격의 전제(차수를 키워 보안 강화)와 다르다 — 공격이 표준에 닿지 않는 구조적 이유다.

## 관련 개념

- [[concepts/amodei-pace-the-frontier-part-2]] — 같은 날 나온 Amodei의 프론티어 페이싱 에세이, RSI 속도 제한
- [[concepts/recursive-self-improvement]] — AI가 AI 연구를 돕는다는 DeepMind 인정과 같은 흐름
- [[concepts/deepmind-rsa-1024-agent-cryptanalysis]] — DeepMind 에이전트의 레거시 RSA 약점 발견, 같은 'AI 암호 분석' 축
- [[concepts/openai-shared-safety-standards]] — 같은 날 나온 OpenAI의 공유 안전 기준 제안

## 참고 소스

- [Claude가 찾은 격자 암호 양자 공격 — ML-KEM·ML-DSA 이론적 약점, 실용 위협 없음 (11-30)](raw/articles/2026-12-01-claude-lattice-crypto-quantum-attack.md)
