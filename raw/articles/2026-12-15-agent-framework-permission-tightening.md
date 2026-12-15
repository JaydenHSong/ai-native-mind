---
title: "에이전트 프레임워크 권한 조이기 — Claude Code 2.1.347·Agents SDK alpha 7·LangChain 1.7 (12-14~15)"
source_url: "https://www.aicassindra.com/research/2026/12/15/framework-watch-claude-code-2-1-347-agents-sdk-alpha-7-approval-per-attempt-langchain-1-7-pii.html"
source_type: "news"
authors: ["aicassindra", "sandeep-belgavi"]
published: 2026-12-15
fetched: 2026-12-15
tags: [claude-code, agents-sdk, langchain, permissions, pii, approval, mcp, eval-builder]
status: raw
---

# 에이전트 프레임워크 권한 조이기 — Claude Code 2.1.347·Agents SDK alpha 7·LangChain 1.7 (12-14~15)

12월 14~15일(UTC)에 나온 네 건의 프레임워크 릴리스가 공통으로 권한을 조이는 방향으로 움직였다는 분석이 나왔다(aicassindra Framework Watch, 12월 15일).

## 내용

- **Claude Code 2.1.347 (12-14)**: 변경 109건. Bash 허용 규칙이 `xargs`를 통해 실행되는 명령까지 넓게 적용되지 않도록 좁혔고, 홈 폴더·디스크 전체·최상위 시스템 폴더 삭제에 대한 가드가 추가됐다. `/eval-builder`(유료 플랜 베타)는 자기 팀의 과거 PR로 `/code-review` 동작을 테스트해 REVIEW.md 변경 효과를 측정하게 한다. auto 모드에서 예전에는 outright 차단되던 행동에 명시적 승인 흐름도 생겼다.
- **OpenAI Agents SDK 1.0.0 alpha 7 (12-14)**: 명령 승인이 '한 번의 시도'에만 묶인다 — 승인받은 명령이라도 재시도하면 다시 승인이 필요하다. Codex용 MCP 어댑터는 선언된 출력 스키마를 검증하기 시작했다. 단, 모델 호출 횟수의 기본 상한은 여전히 없다.
- **LangChain 1.7.0 (12-15) / LangGraph checkpoint 4.4.0 (12-14)**: PII 미들웨어 출력이 스트리밍되거나 저장되기 전에 개인정보를 가린다(redact). CS처럼 개인정보가 흐르는 파이프라인에서 '나간 뒤 지우기'가 아니라 '나가기 전에 가리기'로 이동.

## 맥락

- 어제 DeepMind 실험([[concepts/deepmind-agents-self-govern-cheaters]])이 "통제는 집단이 투표로 없앨 수 없는 층에 있어야 한다"고 했는데, 프레임워크 릴리스들이 정확히 그 층 — 권한 규칙·승인 단위·데이터 경계 — 을 조이고 있다.
- 승인의 단위가 '명령'이 아니라 '시도'로 쪼개지는 건, 에이전트가 같은 명령을 다른 맥락에서 재실행하는 실패 모드를 전제로 한 설계다.

## 주의점

- 릴리스 노트를 모은 2차 분석 기준. 개별 변경의 기본값 적용 범위(플랜·설정)는 각 도구 문서에서 재확인이 필요하다.
