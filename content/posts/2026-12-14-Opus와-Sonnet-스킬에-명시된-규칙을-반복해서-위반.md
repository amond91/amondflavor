---
title: "Opus와 Sonnet, 스킬에 명시된 규칙을 반복해서 위반"
date: "2026-12-14"
description: "블로그 글쓴이는 frontier 모델을 쓰는 코딩 에이전트라면 Superpowers 같은 스킬을 제거하고 결과를 검사하는 스크립트만 남기라고 권합니다. 근거는 Randal Olson의 Codex 벤치마크와, Opus·Sonnet의 규칙 위반이 반복 기록된 자신의 차단 로그입니다."
category: "AI 에이전트·모델"
tags: ["coding-agent", "Superpowers", "agent-skills", "frontier-model", "벤치마크", "ship-gate"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=38970&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://ajaychavda.com/blog/turn-off-superpowers-frontier-models"
coverage: "full"
---

> 📌 2026-12-14 · GeekNews · [원문 보기](https://news.hada.io/topic?id=38970&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

블로그 글쓴이는 frontier 모델을 쓰는 코딩 에이전트라면 Superpowers 같은 스킬을 제거하고 결과를 검사하는 스크립트만 남기라고 권합니다. 근거는 Randal Olson의 Codex 벤치마크와, Opus·Sonnet의 규칙 위반이 반복 기록된 자신의 차단 로그입니다.

## 핵심

- Randal Olson은 실제 이슈 42건(Longtail-SWE hard split 30건, SWE-bench-Live 12건)을 Codex의 세 모델로 풀며 Superpowers 적용 여부를 비교했습니다.
- Superpowers를 적용하자 Sol의 해결률은 65.5%에서 54.8%로, Terra는 56.0%에서 53.6%로 떨어졌습니다. Sol의 이슈당 비용 중앙값은 $0.75에서 $2.19로 올랐습니다.
- 가장 약한 Luna만 해결률이 27.4%에서 34.5%로 높아졌습니다. 실행 시간과 비용의 중앙값은 세 모델 모두 늘었습니다.
- Olson은 강한 모델이 이미 스스로 알아낼 수 있는 작업 방법을 플러그인이 알려 주는 데 노력이 쓰인 것으로 추정합니다.
- 글쓴이가 Hatamoto를 개발하며 남긴 로그에서는 10월 26일부터 12월 13일까지 도구 호출 3,787건이 차단됐습니다. 모두 스킬 문서에 이미 적힌 규칙을 Opus·Sonnet이 어긴 사례였다고 합니다.
- 테스트 통과, 리뷰 파일 존재, 미해결 P0·P1 지적 0건, 합의한 목업과 스크린샷 일치를 exit code로 판정하는 ship gate는 사람의 승인 없이 869회의 배포를 승인했습니다.
- 글쓴이는 Luna 같은 작은 모델에서는 Olson의 수치상 Superpowers를 유지하는 편이 낫다고 봅니다.

## 자세히

글쓴이는 Superpowers와 비슷한 에이전트 스킬 모음인 `/pipeline`과 셸 스크립트를 함께 씁니다. 규칙 위반의 예로는 읽기 전용인 리뷰어가 코드를 수정하려 한 것, orchestrator가 gate runner에 넘기라고 지시받은 브랜치를 직접 push하려 한 것을 듭니다.

해석할 때 유의할 점이 있습니다. Olson의 벤치마크는 Codex 모델을 대상으로 한 것이고, Opus·Sonnet에 관한 근거는 글쓴이의 차단 로그입니다. 글쓴이는 아직 `/pipeline`에 같은 벤치마크를 돌리지 않았으며, Olson의 실험은 이슈를 하나씩 고치는 작업만 다뤄 기능을 프로덕션에 배포하는 일보다 범위가 좁다고 밝혔습니다. Olson의 벤치마크 저장소에는 자신의 스킬로 비교를 다시 실행할 수 있는 스크립트가 있습니다.

## 왜 골랐나

AI 에이전트 개발과 직접 맞닿습니다. 스킬 문서에 적은 절차는 지켜지지 않을 수 있으므로, 도구 호출 차단이나 exit code 기반 게이트처럼 코드로 검사하는 장치를 둘지, 쓰는 모델에서 스킬이 실제로 성능을 높이는지 비교해 볼 근거가 됩니다.
