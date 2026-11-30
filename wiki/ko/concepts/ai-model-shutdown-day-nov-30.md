---
title: "2026-11-30 AI 종료의 날 — Sonnet 4.5·Agent Builder·Antigravity 5종 동시 중단"
category: concepts
tags: [model-deprecation, claude-sonnet-4-5, openai-agent-builder, antigravity, gemini, api-lifecycle]
created: 2026-11-30
updated: 2026-11-30
sources:
  - "raw/articles/2026-11-30-ai-model-shutdown-day-nov-30.md"
related:
  - "[[concepts/gemini-4-argon]]"
  - "[[tools/claude-code]]"
  - "[[concepts/gpt-6-intelligent-ui]]"
status: draft
confidence: medium
---

# 2026-11-30 AI 종료의 날 — Sonnet 4.5·Agent Builder·Antigravity 5종 동시 중단

## 쉽게 읽기

**비유**: 세 회사가 같은 날 "이 모델·이 도구는 오늘부로 안 됩니다"라고 한꺼번에 문을 닫은 셈이다. 마치 아파트 세 동이 같은 날 이사를 통보한 것과 같다. 갈아탈 곳은 알려 줬지만, 이사는 자동으로 안 된다. 설정 파일 어딘가에 옛날 모델 이름을 적어 둔 사람은 직접 찾아서 바꿔야 한다.

| 용어 | 풀이 |
|------|------|
| **모델 은퇴 (retirement)** | 모델을 API에서 완전히 없애서, 그 이름을 부르면 아예 오류가 나는 상태 |
| **폐기 예고 (deprecation)** | "언젠가 없앨 테니 미리 갈아타세요"라는 사전 통보 |
| **모델 고정 (pinning)** | 설정 파일에 모델 이름을 정확히 적어 두고 바꾸지 않는 것 — 편하지만 은퇴 때 깨짐 |
| **자동 라우팅** | 옛날 이름을 부르면 새 모델로 조용히 바꿔서 답해 주는 것 — 에러는 안 나지만 답이 달라질 수 있음 |

## 한줄 정의

2026-11-30 — 하루에 세 회사의 AI 도구·모델 종료가 겹쳤다. Anthropic은 Claude Sonnet 4.5를 API에서 은퇴시키고, OpenAI는 Agent Builder를 끄고, Google은 Antigravity에서 다섯 모델을 뺐다. 대체재는 모두 지정돼 있으나 이전은 자동으로 되지 않는다.

## 핵심 내용

- **Claude Sonnet 4.5 은퇴**: claude-sonnet-4-5-20250929가 11월 30일 Claude API에서 은퇴했다. 9월 30일 폐기 예고. 날짜 없는 별칭(alias)까지 포함해 Claude API·AWS·Google Cloud 관리형 서비스·Microsoft Foundry 전 범위에서 요청이 실패한다. 권장 대체재는 Claude Sonnet 5.5. Sonnet 4.6은 2027년 2월 17일 이전 은퇴 계획이 없다.
- **OpenAI Agent Builder 종료**: 시각적 에이전트 구축 도구 Agent Builder가 11월 30일 종료됐다. 6월 3일 예고. Evals와 재사용 프롬프트 기능도 함께 종료된다. 권장 대체재는 Agents SDK와 ChatGPT Workspace Agents. 워크스페이스 Custom GPTs는 종료 시점이 2027년 2월 28일로 미뤄졌다.
- **Antigravity 5종 제거**: Google이 11월 30일 Antigravity에서 Gemini 4 Argon, Gemini 3.8 Flash, GPT-OSS-120b, Claude Sonnet 4.6, Claude Opus 4.6을 제거했다. 11월 2일·11월 18일에 이어 세 번째로 잡힌 날짜다.
- **Claude Opus 4.8 fast mode 종료**: Claude Code 변경로그가 10월 30일 폐기를 예고했고 11월 30일 제거됐다.
- **이어지는 일정**: 12월 1일 Gemini 2.5 API 자동 라우팅 — gemini-2.5-pro 요청은 gemini-3.8-flash로, gemini-2.5-flash 요청은 gemini-3.5-flash-lite로 에러 없이 자동 전환된다. 12월 1일 OpenAI 이미지 모델 3종(gpt-image-1-mini, gpt-image-1.5, chatgpt-image-latest) 종료, 대체재 gpt-image-2.6-flare/sunburst. 12월 11일 OpenAI gpt-5·gpt-5-mini·gpt-5-nano·gpt-5-pro·o3·o3-pro 종료. 12월 1일 Gemini 4 Carbon 도입가 종료, 입력 100만 토큰당 4달러·출력 20달러로 인상.

## 왜 중요한가 (1인 개발자 관점)

1. **고정된 모델 ID가 그대로 깨진다**: 잊힌 설정 파일에 박힌 모델 ID도 똑같이 실패한다. 은퇴는 "경고"가 아니라 "오류"다. 배포 전 모델 ID 전수 점검이 필요하다.
2. **은퇴와 자동 라우팅은 정반대다**: Sonnet 4.5는 요청이 실패하지만, Gemini 2.5는 에러 없이 다른 모델로 바꿔 답한다. 후자는 조용히 답이 달라질 수 있어 더 위험하다. 라우팅 변경도 은퇴만큼 챙겨야 한다.
3. **같은 모델도 플랫폼마다 은퇴일이 다르다**: 벤더가 날짜를 언제든 미룰 수 있으니, 배포 전 공식 문서를 확인할 것. "언젠가"가 아니라 "이번 주" 단위로 일정이 온다 — 12월 1일·11일 일정이 바로 뒤에 있다.
4. **도구 종료는 모델 은퇴보다 파급이 크다**: Agent Builder처럼 도구가 사라지면, 그 위에 만든 워크플로 전체를 다시 짜야 한다. 모델 교체는 이름 하나지만, 도구 교체는 구조 교체다.

## 한계 (명시)

- 2차 보도(gptonline·ultragamerz·techbytes) 교차 확인이나, 각 벤더의 공식 폐기 문서를 직접 대조하지는 않았다. confidence medium.
- Gemini 4 Carbon 가격 인상은 도입가 종료에 따른 것으로, 정가 체계의 전체 맥락은 미확인이다.

## 관련 개념

- [[concepts/gemini-4-argon]] — Antigravity에서 제거된 Gemini 4 Argon의 원본 페이지
- [[tools/claude-code]] — Opus 4.8 fast mode가 제거된 Claude Code의 변경 이력
- [[concepts/gpt-6-intelligent-ui]] — OpenAI 모델 세대교체의 맥락

## 참고 소스

- [11월 30일 AI 종료의 날 — Sonnet 4.5 은퇴, Agent Builder·Antigravity 5종 중단 (11-30)](raw/articles/2026-11-30-ai-model-shutdown-day-nov-30.md)
