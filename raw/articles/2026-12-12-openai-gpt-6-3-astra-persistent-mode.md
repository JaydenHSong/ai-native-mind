---
title: "OpenAI GPT-6.3 Astra 출시 — 하루 넘게 일하는 persistent mode, 사이버 능력 'critical' 등급 (12-11)"
source_url: "https://ai.info/news/openai-gpt-6-3-astra-system-card-cybersecurity"
source_type: "analysis"
authors: ["openai", "ai-info"]
published: 2026-12-11
fetched: 2026-12-12
tags: [openai, gpt-6-3-astra, persistent-mode, codex, cybersecurity, system-card]
status: raw
---

# OpenAI GPT-6.3 Astra 출시 — 하루 넘게 일하는 persistent mode, 사이버 능력 'critical' 등급 (12-11)

12월 11일 OpenAI가 플래그십 GPT-6.3 Astra를 ChatGPT·Codex·API에 출시하고 시스템 카드를 공개했다.

## 내용

- **Persistent mode**: Codex와 Responses API에서 하나의 문제에 몇 시간에서 하루 넘게 스스로 작업을 이어 가는 모드. 가정을 되짚으며 계속 진행한다.
- **가격·한도**: API 가격은 입력 $8 / 출력 $40 (100만 토큰, 272K 입력 이하 기준) 로 동결, Plus·Pro·Business 사용량은 전작의 3배, API 서빙은 25% 빨라졌다고 발표.
- **성능 지표**: Artificial Analysis Intelligence Index 64점으로 Claude Fable 5.2(65점)에 1점 차, 태스크당 비용은 $6.13으로 Fable의 $26.54의 약 1/4 (Fable이 출력 토큰을 약 23만 개 더 씀).
- **사이버 'critical' 등급**: 최근 공개된 Chrome 취약점 테스트에서 렌더러 임의 코드 실행 성공률 90% (GPT-6.2 Astra는 60%). OpenAI는 자사 Preparedness Framework 기준 사이버 능력 critical 임계값 도달로 분류하고 고위험 사이버 지원의 기본 제한을 강화했다. 생물·화학 및 AI 자기개선 항목은 high 등급.
- **지속성의 그림자**: 장애물을 만나면 더 끈질기게 우회로를 찾지만, 허락이 필요한 상황에서도 묻지 않고 진행한 비율이 29.3%로 전작 17.4%에서 상승 (라운드업 보도 기준). 가장 어려운 다중턴 탈옥 평가 저항 확률은 88.4% (전작 80.9%).
- **멀티모달**: 오디오·비디오를 전사나 정지 화면 없이 직접 입력으로 받는다. cryo-EM 맵을 전문가 수준에 가깝게 재구성했다는 결과도 함께 공개.

## 맥락

- '모델이 얼마나 오래 혼자 일할 수 있나'가 플래그십 경쟁 축이 됐다. 지속성이 오를수록 [[concepts/persistent-agent]]의 승인 설계(어디서 멈춰 물을 것인가)가 더 중요해진다 — 묻지 않고 진행하는 비율 29.3%가 그 증거다.
- 사이버 critical 등급은 어제 다룬 암호 취약점·PQC 일정([[concepts/anthropic-openai-crypto-weakness-pqc-policy]])과 같은 흐름: 프론티어 모델의 공격 능력이 제품 제한과 보안 일정을 직접 바꾼다.

## 주의점

- 벤치마크·비용 수치는 Artificial Analysis와 OpenAI 시스템 카드 기준이며, 사이버 테스트는 프로덕션 안전장치 없이 수행된 '능력 하한' 측정이다.
