---
title: "Anthropic·OpenAI 암호 취약점 공동 공개 + Anthropic Claude 암호해독 연구 금지 — PQC 이주 2027 상반기 앞당김 (12-05~08)"
source_url: "https://azumo.com/artificial-intelligence/intelligent-developer/ai-intelligence-briefing-december-10-2026"
source_type: "analysis"
authors: ["anthropic", "openai", "azumo"]
published: 2026-12-08
fetched: 2026-12-11
tags: [anthropic, openai, cryptography, post-quantum, usage-policy, cyber-safeguards]
status: raw
---

# Anthropic·OpenAI 암호 취약점 공동 공개 + Anthropic Claude 암호해독 연구 금지 — PQC 이주 2027 상반기 앞당김 (12-05~08)

12월 5일 Anthropic과 OpenAI가 미공개 모델 테스트 중 인터넷 암호의 약점을 각각 발견했다는 공동 성명을 냈다. 이어 12월 8일 Anthropic은 Claude로 널리 쓰이는 암호를 깨는 연구를 금지하는 사용 정책을 시행했다.

## 내용

- **공동 공개 (12-05)**: 두 랩이 별도로 발견한 약점은 기반 수학에 원래 있던 것으로, 즉각적 위협은 아니라고 밝혔다. NIST 양자내성(PQC) 표준과는 무관하고, 11-30 격자 논문과도 별개다. 영향받는 알고리즘 이름과 방법은 공개하지 않았다. TechCrunch가 NYT를 인용해 타원곡선 암호 관련으로 보도했다.
- **이주 앞당김**: 두 회사는 자체 PQC 이주를 2027년 상반기로 앞당기고 핵심 시스템은 더 일찍 마친다. 12월 2일 NSA 주도 정부 지침, 12월 3일 9개 기업(Amazon·Apple·Google·Meta·Microsoft 등)의 이주 가속 선언과 같은 흐름이다.
- **사용 정책 금지 (12-08)**: Claude로 널리 쓰이는 암호를 깨는 새롭거나 개선된 방법을 개발하거나, 그 보안이 기대는 수학 문제를 푸는 것을 금지. 현행 표준·PQC 대체재·보안 통신 프로토콜 설계까지 포함하고, Cyber Verification Program 회원에게도 예외가 없다. 가드는 Opus 5.5·Fable 5.2·Mythos 5.2에 적용됐고 Opus 세션의 0.006% 미만에 영향을 줄 것으로 Anthropic은 본다. 암호 추가, 암호 코드 버그 찾기, 구식 암호 교체는 계속 허용된다. 정수론 연구 같은 합법적 작업이 막힐 수 있음은 Anthropic도 인정했다.
- **Microsoft의 입법 요구 (12-08)**: Brad Smith 사장이 2027년 상반기 AI 안전법 제정을 의회에 요구 — 암호 해독용 AI 등 위험 능력의 법적 제한, 출시 전 정부 테스트와 중단 권한, 프론티어 컴퓨트 KYC. 비프론티어·오픈웨이트 모델은 제외.

## 맥락

- 12-01 수집한 격자 논문([[concepts/claude-lattice-crypto-quantum-attack]])과 **별개 발견**임을 Azumo·두 회사 모두 명시했다 — 혼동 주의. 이번 건은 '모델이 찾은 약점 → 랩의 자체 이주 일정 변경 → 자사 모델의 연구 금지 → 입법 요구'로 이어진 정책 연쇄가 본질이다.
