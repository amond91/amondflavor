---
title: "OpenAI, abc 추측 증명 논문과 Lean 형식 증명 공개 [pdf]"
date: "2026-12-13"
description: "GeekNews에 따르면 OpenAI가 내부 AI 모델로 정수론 난제인 abc 추측의 증명을 도출해 논문과 Lean 형식 증명 코드를 함께 공개했습니다. 형식 증명의 정확성과 실제 수학적 명제와의 일치 여부에 대한 독립 검증은 중요한 과제로 남아 있습니다."
category: "연구·과학"
tags: ["abc-추측", "OpenAI", "Lean", "형식-증명", "AI-수학-연구", "정수론"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=38865&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf"
coverage: "summary-only"
---

> 📌 2026-12-13 · GeekNews · [원문 보기](https://news.hada.io/topic?id=38865&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

GeekNews에 따르면 OpenAI가 내부 AI 모델로 정수론 난제인 abc 추측의 증명을 도출해 논문과 Lean 형식 증명 코드를 함께 공개했습니다. 형식 증명의 정확성과 실제 수학적 명제와의 일치 여부에 대한 독립 검증은 중요한 과제로 남아 있습니다.

## 핵심

- abc 추측은 1985년 David Masser와 Joseph Oesterlé가 제안했습니다. 서로소인 양의 정수 a + b = c에서 임의의 ε>0에 대해 c > rad(abc)^(1+ε)인 조합은 유한하다는 내용이며, rad(abc)는 abc의 서로 다른 소인수를 한 번씩 곱한 값입니다.
- 이번 결과는 Vojta 추측 관련 연구를 이용해 c / rad(abc)^(1+ε)의 상한을 명시적으로 제시합니다. ε이 양의 유리수이면 가능한 가장 작은 상한을 계산하는 방법까지 제시하며, 예외적 조합이 존재할 수 있는 구간 수를 제한하는 독립적인 증명도 담았습니다.
- 행렬 곱셈·정수 곱셈의 계산 복잡도 연구에 썼던 '텐서의 유클리드 기하학'이 이 정수론 문제에도 활용됐습니다. 관련 계산 복잡도 연구 결과는 11월 24일 공개된 바 있습니다.
- 일반형과 명시적 상한형 모두 Lean 형식 증명이 공개돼 외부 연구자가 직접 검증할 수 있습니다. 다만 OpenAI는 공개 원고를 완성된 학술 논문보다는 가공되지 않은 연구 데이터로 이해해 달라고 밝혔습니다.
- 12월 7일에는 수학자 Levent Alpöge와 동료가 Claude를 이용해 일부 겹치는 난제에서 성과를 얻었다고 발표했으며, 당시에는 증명 없이 Lean 명제만 공개했습니다. OpenAI는 그 증명 내용을 모른 채 독립적으로 연구했고 우선권을 주장하지 않는다고 명시했습니다.
- 같은 날 확장 리만 가설, Schanuel 추측, Vojta 추측 등을 포함한 수학 연구 원고 12편도 추가 공개됐습니다.

## 자세히

예를 들어 1 + 8 = 9에서는 rad(abc) = 6이고, 3 + 125 = 128에서는 rad(abc) = 30입니다. 이처럼 c가 rad(abc)보다 커질 수는 있지만, 서로 다른 소인수가 적으면서 c가 지나치게 커지는 데에는 한계가 있다는 것이 추측의 핵심입니다. 덧셈과 소인수분해의 관계를 다루는 문제여서, 수많은 디오판토스 방정식과 정수론 문제의 해결로 이어질 수 있다고 소개됐습니다.

원문 링크인 GitHub의 paper.pdf는 본문이 로드되지 않았습니다. 따라서 위 내용은 GeekNews 요약 페이지에 근거하며, 증명의 구체적인 논증은 확인하지 못했습니다.

## 왜 골랐나

AI 모델이 연구 성과를 내고 Lean 형식 증명으로 검증 가능성을 함께 제시한 사례여서, AI 에이전트 개발과 AI가 연구개발·기술혁신 방식에 미치는 영향을 보는 데 참고가 될 수 있습니다.
