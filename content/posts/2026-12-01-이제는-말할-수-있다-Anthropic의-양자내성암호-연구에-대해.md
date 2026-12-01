---
title: "이제는 말할 수 있다 - Anthropic의 양자내성암호 연구에 대해"
date: "2026-12-01"
description: "Scott Aaronson의 글에 따르면, Anthropic이 RingLWE·ModuleLWE를 준다항 시간에 푸는 양자 알고리듬 논문을 곧 공개할 것으로 보인다. 결과가 맞다면 NIST 권고로 전환 중인 일부 구조화 격자 기반 양자내성암호의 안전성 전제가 흔들린다. 다만 Aaronson은 상수가 매우 커서 현재 암호화에 임박한 위협은 아니라고 본다. 논문은 아직 공개되지 않았다."
category: "연구·과학"
tags: ["양자내성암호", "ModuleLWE", "RingLWE", "Anthropic", "Scott-Aaronson", "NIST"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=38143&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://scottaaronson.blog/?p=10405"
coverage: "full"
---

> 📌 2026-12-01 · GeekNews · [원문 보기](https://news.hada.io/topic?id=38143&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://scottaaronson.blog/?p=10405)
> 근거: GeekNews 요약 페이지 — ⚠️ 원문 기사: HTTP Error 403: Forbidden

## 한 줄 요약

Scott Aaronson의 글에 따르면, Anthropic이 RingLWE·ModuleLWE를 준다항 시간에 푸는 양자 알고리듬 논문을 곧 공개할 것으로 보인다. 결과가 맞다면 NIST 권고로 전환 중인 일부 구조화 격자 기반 양자내성암호의 안전성 전제가 흔들린다. 다만 Aaronson은 상수가 매우 커서 현재 암호화에 임박한 위협은 아니라고 본다. 논문은 아직 공개되지 않았다.

## 핵심

- 논문 제목은 “Quasi-Polynomial Quantum Algorithms for Integral Lattices and Module Lattices of Small Rank Over Power-of-Two Cyclotomic Rings”로 추정된다. 사전 브리핑을 받은 Charles Hoskinson이 올린 암호학적 해시를 근거로, Michael DeBono가 Gemini와 Fable로 후보 제목을 추측해 해시와 일치하는 제목을 찾아냈다. Reuters 보도에 따르면 Anthropic은 당일 공개 발표를 할 것으로 보인다.
- 결과가 정확하다는 전제에서, AI가 발견한 알고리듬은 RingLWE와 ModuleLWE를 n^polylog(n) 시간에 푼다. Aaronson은 이 문제들을 더는 양자 컴퓨터로 풀기 어려운 문제로 볼 수 없다고 판단한다.
- 상수가 매우 커서, Shor 알고리듬을 돌릴 수 있는 확장 가능한 양자 컴퓨터가 있어도 실용적이지 않은 것으로 보인다. 다만 상수는 개선될 수 있고 실제로 개선되는 경우도 많다.
- 일반 LWE와 일반 격자 문제는 여전히 공격에 견디는 것으로 보이지만 더 큰 키가 필요하다. Aaronson은 양자내성암호 분야가 이쪽으로 돌아가야 할 것으로 예상한다. 그는 2022년 NIST 표준 확정 때도 비구조화 격자 문제를 택하지 않는 이유를 물었으나 납득할 답을 얻지 못했다고 한다.
- Aaronson은 이번 결과를 큰 이론적 진전으로 보지만 임박한 위협은 아니라고 판단한다. 공격에 양자 컴퓨터가 필요하고, 상수가 크며, 현재 쓰이는 ModuleLWE 기반 시스템도 단독으로 쓰이지 않는 것으로 보이기 때문이다. 연구소들이 다른 임박한 위협을 확보했는지는 구체적인 정보가 없다고 밝혔다.
- Aaronson은 논문 정보를 드러낸 당사자가 자신이 아니라고 반박한다. 블로그 독자들의 질문에 가능한 한 솔직하게 답했을 뿐이라고 한다. 이전 글은 Financial Times에게서 “매우 짜증 나는” 글이라는 평가를 받았고, 소셜 미디어에서는 무책임한 소문 유포라는 비난과 D-Wave 투자자 Bull Meechum의 해고 요구가 이어졌다. 한 계정은 논쟁 중 Grok에 Aaronson이 유대인인지 질문했다.

## 자세히

이 글은 논문 자체가 아니라 논문 공개 직전의 정황과 Aaronson의 해석을 정리한 것이다. 알고리듬이 실제로 어떻게 작동하는지, 양자 알고리듬 전반에 어떤 의미가 있는지는 논문 공개 전까지 알 수 없다고 원문은 밝힌다.

Aaronson은 수십 년 분량의 수학 연구가 몇 주 만에 진행되는 전례 없는 시기라고 보기 때문에 여러 소문을 완전히 배제하지는 않는다. 다만 그 전달 경로를 추적할 수는 없다고 한다. 임박한 위협이 없다면 소문이 돌기 시작했을 때 논문을 바로 공개하지 않은 이유를 이해하기 어렵다는 입장이다.

## 왜 골랐나

AI가 수학·암호 분야의 알고리듬을 발견했다는 점이 기술혁신 연구와 AI 에이전트 개발 관점에서 눈여겨볼 대목이다. 또 NIST 표준을 따라 전환해 온 양자내성암호가 표준화 이후 흔들릴 수 있다는 점은 기술정책·표준화 연구의 사례가 될 수 있다.
