---
title: "Dexter-1 — 큰 모델은 기획하고 0.8B 작은 모델이 마우스를 움직인다"
category: concepts
tags: [steelman-labs, dexter-1, computer-use, planner-executor, open-model]
created: 2026-12-13
updated: 2026-12-13
sources:
  - "raw/articles/2026-12-13-steelman-dexter-1-cursor-model.md"
related:
  - "[[concepts/ai-orchestration]]"
  - "[[concepts/openai-gpt-6-3-astra-persistent-mode]]"
  - "[[concepts/persistent-agent]]"
status: draft
confidence: low
---

# Dexter-1 — 큰 모델은 기획하고 0.8B 작은 모델이 마우스를 움직인다

## 쉽게 읽기

화면을 보고 마우스를 클릭하는 일만 맡는 아주 작은 AI다. 어려운 생각은 큰 AI가 하고, 이 작은 AI는 '이 버튼 눌러' 같은 짧은 시키는 일만 받아서 손처럼 움직인다. 게임용 그래픽카드 한 장이면 돌아서 비싼 큰 AI를 계속 부르지 않아도 된다.

## 한줄 정의

Dexter-1 — 큰 모델은 기획하고 0.8B 작은 모델이 마우스를 움직인다

## 핵심 내용

- 0.8B 파라미터 오픈 모델. 화면을 영상으로 입력받아 짧은 지시('버튼 클릭' 등)에 따라 커서를 조작한다.
- 큰 기획 모델(planner)과 짝을 이루는 실행층(executor) 구조. OpenAI 기획 모델과 조합하면 어려운 벤치마크에서 선두 코딩 에이전트와 대등한 성적을 더 낮은 비용에 냈다고 보도 (벤치마크명·수치 미명시).
- 게이밍 그래픽카드 1장으로 구동.

## 왜 중요한가

컴퓨터 사용 에이전트의 비용은 대부분 '보고 클릭하기' 반복에서 샌다. 실행층을 0.8B 로컬 모델로 분리하면 프론티어 모델은 기획과 어려운 판단에만 쓰인다 — planner-executor 분업이 프롬프트 설계 차원을 넘어 모델 크기·배치 차원에서 벌어지는 사례다. Astra류 장기 에이전트가 늘수록 이 분리의 가치는 커진다.

## 관련 개념

- [[concepts/ai-orchestration]]
- [[concepts/openai-gpt-6-3-astra-persistent-mode]]
- [[concepts/persistent-agent]]

## 참고 소스

- [Dexter-1 — 큰 모델은 기획하고 0.8B 작은 모델이 마우스를 움직인다](raw/articles/2026-12-13-steelman-dexter-1-cursor-model.md)
