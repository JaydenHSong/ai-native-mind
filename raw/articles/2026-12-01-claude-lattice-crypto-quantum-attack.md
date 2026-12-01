---
title: "Claude가 찾은 격자 암호 양자 공격 — ML-KEM·ML-DSA 이론적 약점, 실용 위협 없음 (11-30)"
source_url: "https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html"
source_type: "news"
authors: ["anthropic"]
published: 2026-11-30
fetched: 2026-12-01
tags: [anthropic, claude, lattice-cryptography, ml-kem, ml-dsa, post-quantum, lean, cryptography]
status: raw
---

# Claude가 찾은 격자 암호 양자 공격 — ML-KEM·ML-DSA 이론적 약점, 실용 위협 없음 (11-30)

> 11월 30일 Anthropic이 미공개 Claude 연구 모델이 찾아낸 양자 알고리즘을 담은 논문 4편과 Lean 4 기계 검증 증명을 공개했다. NIST 양자내성 표준 ML-KEM·ML-DSA의 기반인 구조 격자(structured lattice) 수학에 이론적으로 더 빠른 공격이 가능해졌지만, 실제 쓰는 크기에서는 기존 공격보다 훨씬 비싸 실용적 위협은 없다는 게 회사와 독립 평가단의 공통 결론이다.

## 내용

- **발견**: 대표 논문(283쪽) "Galactic quasi-polynomial quantum algorithms for integral and module lattices" — 준다항 시간(quasi-polynomial) 양자 알고리즘이 Module-LWE·Ring-LWE 일부 버전을 기존 최선 방법보다 점근적으로 더 빠르게 푼다. 나머지 3편은 최악-평균 사례 축소, 듀얼 공격의 양자 역방향, 고전 암호 축소 강화 등 동반 결과다.
- **대상**: NIST 표준 ML-KEM(FIPS 203, 키 교환)·ML-DSA(FIPS 204, 전자서명)가 의존하는 구조 격자 수학. 비구조 격자·코드 기반·해시 기반 서명·RSA는 영향 없음.
- **검증**: Lean 4 증명 132개 주요 정리를 증명 보조기 커널까지 기계 검증해 공개 저장소에 올렸다. 초안은 공개 전 외부 암호학자와 미국 정부에 공유했다.
- **독립 평가**: 21명 암호학자로 구성된 Cryptography Incident Review Group(CIRG)이 같은 날 초기 평가를 냈다. 표준 파라미터(ML-KEM-512·ML-DSA-44)에 적용하면 공격자 유리한 가정 하에서도 2^1000 양자 연산이 공격 비용에 한참 못 미치고, 실제 공격은 알려진 최선 공격보다 훨씬 비싸다.
- **회사의 입장**: 현재 시스템 보안은 변하지 않으며 ML-KEM·ML-DSA는 여전히 가장 강한 공개키 알고리즘 중 하나라고 했다. 다만 구조 격자에 대한 장기 신뢰는 낮아졌다고 밝혔다 — 앞으로 약점이 더 나올 수 있다는 신호다. 나머지 3편은 비구조 격자 암호에 대한 신뢰를 높였다.
- **맥락**: 7월에는 Claude 모델로 HAWK-256 챌린지 파라미터의 서명키를 복구한 사례가 있었다. 이번 공개는 모델로 암호 강도를 평가하는 지속 프로그램의 일부다. RSA-2048이 깨졌다는 소문은 근거 없음(독일 BSI 언급).

## 맥락

- 위키 암호·AI 안전 축의 핵심 1차 자료. Amodei 'Pace the Frontier Part 2'(11-30 수집분)·OpenAI 공유 안전 기준 제안(12-01 수집분)과 같은 주의 '프론티어 페이싱' 흐름으로 묶을 것.
- confidence는 medium 이하로 다룰 것 — 수학 결과 자체는 기계 검증됐으나, 장기적 함의는 회사·평가단 해석이다.
