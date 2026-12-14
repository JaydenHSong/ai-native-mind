---
title: "아마존, 외부 AI 에이전트 차단 재확인 — 12-5부터 Claude in Chrome도 Seller Central 접속 불가 (12-13)"
source_url: "https://georges.blog/feed/7537161460745990145"
source_type: "analysis"
authors: ["akbar-shah", "georges-blog"]
published: 2026-12-13
fetched: 2026-12-13
tags: [amazon, ai-agents, seller-central, ecommerce, agent-policy, claude-in-chrome]
status: raw
---

# 아마존, 외부 AI 에이전트 차단 재확인 — 12-5부터 Claude in Chrome도 Seller Central 접속 불가 (12-13)

12월 13일 정리 보도. 12월 5일 판매자들이 Claude in Chrome이 아마존 사이트를 전혀 열지 못하게 된 것을 보고했다 — Seller Central, 광고 대시보드, 리포트 전부, 사전 경고·우회·설명 없이.

## 내용

- **반복되는 차단**: 아마존은 9월 Meta의 Muse 쇼핑 에이전트를 출시 12일 만에 차단했다. 현재 robots 파일은 OpenAI·Google·Meta·Perplexity·xAI의 쇼핑 에이전트를 모두 막는다.
- **아마존의 논리**: 외부 에이전트가 자동화 시스템임을 제대로 밝히지 않고, 고객 계정에 대한 접근 허가도 받은 적이 없다는 것. 그리고 자사 쇼핑 도우미 Alexa for Shopping이 아마존 내 AI 쇼핑의 유일한 길이어야 한다는 것.
- **비대칭 수치**: 12월 2일 연구 기준, 대형 소매업체 193곳 중 191곳은 아마존의 자체 에이전트를 받아들인다 — 아마존의 AI는 어디서든 쇼핑하는데, 남의 AI는 아마존에서 쇼핑할 수 없다.
- **판매자 함의**: 브라우저 확장 안에서 도는 Seller Central 도구는 예고 없이 멈출 수 있고, 매일 아침 숫자를 긁어 오는 자동 작업은 시트가 빌 때까지 조용히 실패할 수 있다. 계정이 밥줄이면 남이 끄는 스위치 위에 업무를 얹지 말라는 것이 보도의 결론.

## 맥락

- 훈 본인의 환경에서도 이미 확인된 사실(Muse 브라우저의 아마존 접속 차단, 2026-12-05)과 정확히 겹친다. 이번 보도는 그 차단이 일회성 오류가 아니라 정책이며, 판매자 도구 전반으로 번지고 있다는 확인이다.
- 2026년 3월 발효된 아마존 Business Solutions Agreement의 Agent Policy(자동화임을 밝히고, 공식 API로만 접근하고, 아마존이 멈추라면 멈출 것)와 같은 선: 접근 경로는 SP-API 같은 '정문'만 남고, 브라우저 자동화는 구조적으로 배제된다. Spigen처럼 아마존 매출이 큰 사업에서는 CS·광고·리포트 자동화를 설계할 때 이 전제가 기본값이어야 한다.

## 주의점

- 출처는 판매자 커뮤니티발 정리 보도(LinkedIn 원글 큐레이션)로, 차단 범위·시점의 1차 공지는 아마존·Anthropic 어느 쪽에서도 나오지 않았다. '전면 차단'의 정확한 기술적 범위는 미확인으로 둔다.
