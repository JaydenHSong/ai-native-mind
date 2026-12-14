---
title: "Mozilla, GPT-6 Cyber 에이전트 워크플로로 Firefox 버그 146개 발견 — 충돌 재현+2차 에이전트 검증이 관문 (12-13)"
source_url: "https://blog.thinxai.net/posts/ai-news-briefing-2026-12-14/"
source_type: "news"
authors: ["thinx-tank", "mozilla"]
published: 2026-12-13
fetched: 2026-12-14
tags: [mozilla, firefox, gpt-6-cyber, codex-sdk, security, agent-verification]
status: raw
---

# Mozilla, GPT-6 Cyber 에이전트 워크플로로 Firefox 버그 146개 발견 — 충돌 재현+2차 에이전트 검증이 관문 (12-13)

12월 13~14일 보도에 따르면 Mozilla가 GPT-6 Cyber를 중심으로 한 에이전트 워크플로를 Firefox 소스코드에 약 3주간 돌려 버그 146개(심각도 high 17개)를 찾아냈다.

## 내용

- **구조**: Codex SDK 위에 얇은 Python 래퍼를 얹어 선택 코드 스캔·커밋 스캔·기존 버그 패턴 검색을 수행. 대상마다 에이전트 1개가 Firefox 소스와 Mozilla 퍼징 도구가 있는 전용 VM에서 작업한다.
- **검증 관문**: 발견으로 인정되려면 실제로 Firefox를 충돌시키는 테스트 케이스를 만들어야 한다. 그 뒤 2차 에이전트가 발견의 유효성, 첫 에이전트가 충돌을 조작하려고 코드를 바꿨는지, Mozilla 위협 모델 기준 심각도를 점검한다. 파이프라인은 패치 초안까지 만든다.
- **사람의 자리**: 최종 병합 전 브라우저 엔지니어가 패치가 원인인지 증상만 막는지 판단하고, 두 번째 엔지니어가 리뷰한다.
- **변형 스캔 결과**: 2023년에 패치된 high 버그에서 파생한 표적 198개 스캔에서 새 버그 14개(high 3개)가 추가로 나왔다.

## 맥락

- 어제 다룬 ASSAY([[concepts/assay-harness-evolution-testing]])의 '반사실 검증'과 같은 방향 — 에이전트 산출물을 그대로 믿지 않고 재현 가능한 증거를 요구하는 설계가 보안 워크플로에서 실전 성과를 냈다.
- 위키의 [[concepts/ai-code-review]]·[[patterns/harness-engineering-casebook]] 계보에 '결정적 검증(deterministic crash test) + 독립 2차 에이전트' 조합이 추가된다.

## 주의점

- 수치는 Thinx-Tank 브리핑이 NextFor 보도를 인용한 2차 정리 기준이며, Mozilla 원문 블로그로 교차 확인되지는 않았다. 모델명 'GPT-6 Cyber'의 정확한 제공 형태도 원문 확인이 필요하다.
