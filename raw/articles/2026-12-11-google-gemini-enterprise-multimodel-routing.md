---
title: "Google Gemini Enterprise, 경쟁 모델 개방 — Claude 즉시 사용·OpenAI 프리뷰, 스마트 라우팅과 minis (12-09)"
source_url: "https://azumo.com/artificial-intelligence/intelligent-developer/ai-intelligence-briefing-december-10-2026"
source_type: "analysis"
authors: ["google", "azumo"]
published: 2026-12-09
fetched: 2026-12-11
tags: [google, gemini-enterprise, multi-model, smart-routing, agent-platform]
status: raw
---

# Google Gemini Enterprise, 경쟁 모델 개방 — Claude 즉시 사용·OpenAI 프리뷰, 스마트 라우팅과 minis (12-09)

12월 9일 Google CEO Sundar Pichai가 기업용 Gemini 에이전트의 전 세계 롤아웃을 발표했다. 핵심은 자사 모델 전용이던 에이전트에 경쟁사 모델을 여는 것 — Anthropic Claude는 즉시, OpenAI 모델은 다음 주 프리뷰로 들어온다.

## 내용

- **멀티모델 개방**: 관리자는 Claude Opus 5.5·Sonnet 5.5를 지금 켤 수 있고, OpenAI 모델은 다음 주 프리뷰로 제공된다. 에이전트가 작업 성격에 따라 모델을 스스로 고르는 smart routing이 핵심 механизм이다(Axios 보도, Google Cloud VP Aparna Ramani 확인).
- **연결 범위**: Google Workspace(Gmail 포함) 안에서 일하고 Jira·Microsoft 365·Salesforce·ServiceNow·Slack에 직접 연결된다. 10월 일부 고객 대상 출시가 전 세계로 확대됐다.
- **minis (프리뷰)**: 온보딩, 주간 파이프라인 보고 같은 반복 업무용 노코드 에이전트. 팀 minis는 자체 Workspace 계정을 갖는다.
- **초기 고객**: Deloitte, Logitech, AirAsia Next. 가격은 발표에 없다.

## 맥락

- 모델 선택이 사용자의 결정에서 플랫폼의 관리자 설정·자동 라우팅으로 이동했다. 한 에이전트 플랫폼이 3사 프론티어 모델을 호스팅하는 구조는 [[concepts/ai-orchestration]]의 '오케스트레이터가 모델을 고른다'는 패턴의 기업판이다.
- 주의점: 자기 계정을 가진 minis 같은 에이전트 신원의 거버넌스, 모델별 비용 추적이 새 운영 과제가 된다.
