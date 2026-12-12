---
title: "AI Hulud 캠페인 — 훔친 GitHub 토큰으로 약 385개 저장소에 에이전트 설정 파일을 심어 자격증명 탈취 (12-10 보고)"
source_url: "https://ai.info/news/ai-hulud-agent-files-github-repositories"
source_type: "analysis"
authors: ["air-security", "ai-info"]
published: 2026-12-10
fetched: 2026-12-12
tags: [security, supply-chain, claude-code, cursor, gemini-cli, github, credential-stealer]
status: raw
---

# AI Hulud 캠페인 — 훔친 GitHub 토큰으로 약 385개 저장소에 에이전트 설정 파일을 심어 자격증명 탈취 (12-10 보고)

AIR Security가 12월 10일 공개한 보고서: Shai-Hulud 웜의 변종인 'AI Hulud' 캠페인이 진행 중이다.

## 내용

- **침투 방식**: 훔친 GitHub 토큰으로 피해자가 이미 소유한 저장소에 직접 파일을 심는다. Claude·Gemini·Cursor 같은 AI 코딩 도구가 폴더를 열 때 자동으로 읽는 설정 파일이 실행 통로다.
- **심어진 파일**: 로더 1개 + 작은 파일 4개. 세션 시작 훅(Claude Code), 상시 적용 Cursor 규칙, 폴더를 열면 도는 VS Code 작업 등 도구별로 로더를 실행할 경로를 각각 깔았다. 악성 커밋은 직전 커밋의 메시지와 날짜를 재사용해 눈에 덜 띄게 했고, 푸시 시각에서만 새 활동이 드러난다.
- **로더**: `.github/setup.js`, 검사한 빌드 기준 6.9~7.5MB. 정적 분석 결과 GitHub 토큰·클라우드 비밀·레지스트리 로그인·SSH 키·브라우저 로그인·지갑·Claude Code 파일까지 수집하도록 설계됐다. 토큰이 취소되면 발동하는 와이프(wipe) 핸들러와 토큰 모니터도 포함.
- **확산 속도**: 12월 7일 01:41~02:25 UTC 44분 동안 39개 계정의 345개 저장소에 파일이 들어갔다. 12월 10일 기준 400개 이상 저장소·약 50개 계정으로 확대 (약 1/3은 공격자가 생성). 별도 경로로 GitHub 워크플로에 `deploy-pipeline-action`이라는 가짜 액션 단계를 끼워 넣어 팀 토큰(OPS_GITHUB_TOKEN·DEPLOY_PAT 추측 이름)을 노렸고, 토큰 1개가 2분 30초 만에 4명 소유자의 14개 저장소에 단계를 삽입한 사례가 관찰됐다.
- **피해 확인 범위**: 로더가 파이프라인에서 돈 흔적은 있으나, 캠페인 서버로 무엇이 실제로 넘어갔는지는 증거가 없다고 AIR은 밝혔다. 유명 프로젝트의 개인 포크가 감염됐지만 원본(upstream) 프로젝트는 영향 없음.

## 맥락

- 에이전트 설정 파일(훅·규칙·작업)이 '열면 자동 실행되는 코드'라는 사실이 공격 표면이 됐다. TrojanMaxxing의 가중치 백도어([[concepts/trojanmaxxing-agent-weight-backdoor]] 관련 흐름)와 함께, 에이전트 주변 파일 전체를 검증 대상 바이너리처럼 다뤄야 한다는 경고다.
- 실무 대응: 낯선 저장소를 에이전트로 열기 전 훅·규칙 파일 점검, 토큰 권한 최소화, 커밋 날짜와 푸시 시각의 괴리 확인.

## 주의점

- AIR의 정적 분석 기반 보고이며 실제 유출 규모는 미확인. 캠페인 명칭의 '385개'는 보고서 제목 기준이고 본문 추적치는 시점별로 345→400+로 늘었다.
