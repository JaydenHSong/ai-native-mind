---
title: "11월 30일 AI 종료의 날 — Sonnet 4.5 은퇴, Agent Builder·Antigravity 5종 중단 (11-30)"
source_url: "https://gptonline.ai/openai-anthropic-google-retire-ai-tools-november-30/"
source_type: "news"
authors: ["gptonline-editorial"]
published: 2026-11-30
fetched: 2026-11-30
tags: [model-deprecation, claude-sonnet-4-5, openai-agent-builder, antigravity, gemini, api-lifecycle]
status: raw
---

# 11월 30일 AI 종료의 날 — Sonnet 4.5 은퇴, Agent Builder·Antigravity 5종 중단 (11-30)

> 2026년 11월 30일 하루에 세 회사의 AI 도구·모델 종료가 겹쳤다. Anthropic은 Claude Sonnet 4.5를 API에서 은퇴시키고, OpenAI는 Agent Builder를 끄고, Google은 Antigravity에서 다섯 모델을 뺐다. 대체재는 모두 지정돼 있으나 이전은 자동으로 되지 않는다.

## 내용

- **Claude Sonnet 4.5 은퇴**: claude-sonnet-4-5-20250929가 11월 30일 Claude API에서 은퇴했다. 9월 30일 폐기 예고. 날짜 없는 별칭(alias)까지 포함해 Claude API·AWS·Google Cloud 관리형 서비스·Microsoft Foundry 전 범위에서 요청이 실패한다. 권장 대체재는 Claude Sonnet 5.5. Sonnet 4.6은 2027년 2월 17일 이전 은퇴 계획이 없다.
- **OpenAI Agent Builder 종료**: 시각적 에이전트 구축 도구 Agent Builder가 11월 30일 종료됐다. 6월 3일 예고. Evals와 재사용 프롬프트 기능도 함께 종료된다. 권장 대체재는 Agents SDK와 ChatGPT Workspace Agents. 워크스페이스 Custom GPTs는 종료 시점이 2027년 2월 28일로 미뤄졌다.
- **Antigravity 5종 제거**: Google이 11월 30일 Antigravity에서 Gemini 4 Argon, Gemini 3.8 Flash, GPT-OSS-120b, Claude Sonnet 4.6, Claude Opus 4.6을 제거했다. 11월 2일·11월 18일에 이어 세 번째로 잡힌 날짜다.
- **Claude Opus 4.8 fast mode 종료**: Claude Code 변경로그가 10월 30일 폐기를 예고했고 11월 30일 제거됐다.
- **이어지는 일정**: 12월 1일 Gemini 2.5 API 자동 라우팅 — gemini-2.5-pro 요청은 gemini-3.8-flash로, gemini-2.5-flash 요청은 gemini-3.5-flash-lite로 에러 없이 자동 전환된다. 12월 1일 OpenAI 이미지 모델 3종(gpt-image-1-mini, gpt-image-1.5, chatgpt-image-latest) 종료, 대체재 gpt-image-2.6-flare/sunburst. 12월 11일 OpenAI gpt-5·gpt-5-mini·gpt-5-nano·gpt-5-pro·o3·o3-pro 종료. 12월 1일 Gemini 4 Carbon 도입가 종료, 입력 100만 토큰당 4달러·출력 20달러로 인상.
- **주의점**: 같은 모델도 플랫폼마다 은퇴일이 다르다. 벤더가 날짜를 언제든 미룰 수 있으니 배포 전 공식 문서를 확인할 것. 잊힌 설정 파일에 고정된 모델 ID도 똑같이 깨진다.

## 맥락

- 모델 생명주기·버전 고정(pinning) 위험 축. 위키에 모델 deprecation·API 마이그레이션 관련 페이지가 있으면 교차참조할 것.
- Claude Code 변경로그·Antigravity 모델 목록 페이지와 묶을 것.
