---
title: "Anthropic, 새 AI 모델 사전학습에 Claude 활용 막기로"
date: "2026-12-21"
description: "Anthropic은 차세대 Opus가 모델 규모와 무관하게 LLM 사전학습 데이터, 토크나이저, 모델 아키텍처, 옵티마이저, 스케일링 관련 작업을 돕지 않도록 막겠다고 발표했다. 알고리듬 개선(compute multipliers)이 AI 칩보다 확산 통제가 어렵고, 위험한 모델의 확산과 통제 불능의 지능 폭발로 이어질 수 있다는 이유다. Musk, Delangue, Nvidia 등은 정당한 연구를 저해하고 권력을 집중시킨다며 비판했다."
category: "기술경영·산업"
tags: ["Anthropic", "Claude-Opus", "사전학습-제한", "compute-multipliers", "AI-안전", "AI-확산-통제"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39408&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html"
coverage: "full"
---

> 📌 2026-12-21 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39408&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

Anthropic은 차세대 Opus가 모델 규모와 무관하게 LLM 사전학습 데이터, 토크나이저, 모델 아키텍처, 옵티마이저, 스케일링 관련 작업을 돕지 않도록 막겠다고 발표했다. 알고리듬 개선(compute multipliers)이 AI 칩보다 확산 통제가 어렵고, 위험한 모델의 확산과 통제 불능의 지능 폭발로 이어질 수 있다는 이유다. Musk, Delangue, Nvidia 등은 정당한 연구를 저해하고 권력을 집중시킨다며 비판했다.

## 핵심

- 공동 창업자 Sam McCandlish가 금요일 늦게 올린 블로그 글에서, 차세대 Opus는 "LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes" 관련 작업을 차단한다고 밝혔다. 향후 모델에서도 사전학습 기법, AI 아키텍처, 커널 관련 역량을 제한하고 Claude를 이용한 AI 모델 개선 시도를 막을 계획이다.
- 금융 모델, 추천 시스템, 사기 방지 도구 연구처럼 모든 AI 연구를 막는 것은 아니며 계속 허용한다. Anthropic은 자체 최첨단 모델로 더 발전된 AI를 만드는 작업은 계속한다.
- Claude는 더 적은 AI 칩과 컴퓨터로 더 많은 출력을 내게 하는 알고리듬 개선책, 즉 "compute multipliers"를 찾아낼 수 있다. 예전에는 숙련된 연구자의 상당한 노력이 필요했지만, 모델이 이를 더 잘 찾게 되면 더 많은 개발자가 적은 연산으로 강력한 모델을 만들 수 있다는 것이 Anthropic의 우려다.
- Anthropic은 AI 칩 확산을 관리하기는 비교적 쉽지만 알고리듬 개선의 확산은 통제하기 어렵다고 본다. compute multipliers가 충분히 쌓이면 생물무기 개발이나 사이버 공격이 가능한 위험한 모델이 퍼지고, 인간 개입 없이 스스로를 개발하는 AI가 나올 수 있다고 경고했다. 중국 기업이 미국 최고 수준 모델을 따라잡는 데 도움이 된다는 점도 언급했고, 이전에 지식 증류(distillation)도 제한한 바 있다.
- Elon Musk(SpaceX CEO)는 과거 이런 안전장치의 "blast radius"가 너무 커서 Anthropic과 직접 경쟁하지 않는 작업까지 차질을 빚었다고 비판했다. Clement Delangue(Hugging Face CEO)는 "극단적 힘과 역량이 소수에게 더 빠르게 집중돼 세상이 훨씬 덜 안전해진다"는 취지로 반박했다.
- Nvidia(현재 Hugging Face 인수 진행 중)는 X에 "Trying to restrict research confuses us"라는 문구와 함께 Jensen Huang이 3월 Lex Fridman 인터뷰에서 "모든 것이 독점이면 연구도, 그 위의 혁신도 어렵다"고 말하는 영상을 올렸다. McCandlish는 이 방침이 인기가 없을 것이고 이미 일부 고객이 불편을 겪고 있음을 안다고 밝혔다.
- 배경으로, Anthropic은 11월 기록적인 IPO 이후 초반 부진을 겪었으나 금요일 주가가 12% 급등해 종가 기준 시가총액이 처음 2조 달러를 넘었다. CEO Dario Amodei는 상장 첫날 회사가 창업 때부터 안전에 "집착"해 왔다고 말했다.

## 자세히

이번 조치의 핵심 논리는 AI 안전을 위한 통제 지점을 하드웨어(칩)에서 알고리듬 지식으로 넓혀야 한다는 것이다. Anthropic은 칩 확산은 비교적 관리하기 쉽지만, compute multipliers 같은 알고리듬 개선은 한번 퍼지면 통제하기 어렵다고 본다. 그래서 Claude가 사전학습 관련 수학·알고리듬 작업을 돕는 것 자체를 제한하겠다는 것이다.

제한 범위는 사전학습 데이터, 토크나이저, 모델 아키텍처, 옵티마이저, 스케일링으로 명시됐다. 금융 모델·추천 시스템·사기 방지 도구 같은 응용 AI 연구는 허용된다. 다만 Anthropic 자신은 최첨단 모델로 AI 개발을 계속하므로, 반대 진영은 이를 권력 집중 논거로 삼는다.

반응은 크게 갈렸다. 비판 측은 정당한 연구 위축, 경쟁과 무관한 작업까지 막는 과도한 범위, 소수 기업으로의 역량 집중을 지적했다. Anthropic은 반발을 예상했다고 밝혔다. 원문 기사에는 구체적인 차단 방식이나 판정 기준에 대한 설명은 없다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 모델 제공사가 특정 연구·개발 영역에 사용 제한을 거는 정책이 생겼다는 점이 직접 관련된다. 기술정책·기술경영 연구에서는 AI 확산 통제의 대상이 칩에서 알고리듬 지식으로 이동하는 점, 그리고 폐쇄 대 개방 논쟁(Huang, Delangue)을 사례로 볼 수 있다.
