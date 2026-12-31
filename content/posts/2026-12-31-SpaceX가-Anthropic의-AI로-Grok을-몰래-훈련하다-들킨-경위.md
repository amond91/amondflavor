---
title: "SpaceX가 Anthropic의 AI로 Grok을 몰래 훈련하다 들킨 경위"
date: "2026-12-31"
description: "뉴욕타임스 보도에 따르면 SpaceX 엔지니어들이 1년 넘게 Anthropic 모델(Claude)의 답변으로 Grok을 몰래 훈련(증류)했고, 접근이 차단될 때마다 개인 계정과 제3자 서비스로 우회했다. Anthropic이 항의하자 SpaceX는 프로젝트를 중단하고 Grok 훈련 담당자의 접근 권한을 영구 회수했다. 한편 Anthropic은 SpaceX 컴퓨팅 임대 계약의 대형 고객이기도 하다."
category: "기술경영·산업"
tags: ["증류(Distillation)", "SpaceX", "Grok", "Anthropic", "컴퓨팅-임대-계약", "이용약관"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=40026&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html"
coverage: "full"
---

> 📌 2026-12-31 · GeekNews · [원문 보기](https://news.hada.io/topic?id=40026&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html)
> 근거: GeekNews 요약 페이지 — ⚠️ 원문 기사: HTTP Error 403: Not Allowed, Forbidden, Bot Blocked

## 한 줄 요약

뉴욕타임스 보도에 따르면 SpaceX 엔지니어들이 1년 넘게 Anthropic 모델(Claude)의 답변으로 Grok을 몰래 훈련(증류)했고, 접근이 차단될 때마다 개인 계정과 제3자 서비스로 우회했다. Anthropic이 항의하자 SpaceX는 프로젝트를 중단하고 Grok 훈련 담당자의 접근 권한을 영구 회수했다. 한편 Anthropic은 SpaceX 컴퓨팅 임대 계약의 대형 고객이기도 하다.

## 핵심

- NYT는 SpaceX 전현직 직원 13명 이상을 취재해, Claude의 답변으로 Grok을 훈련하는 증류(Distillation)가 있었다고 보도했다. 증류는 업계에 널리 퍼진 관행이지만 Anthropic 등 대부분의 AI 기업은 이용약관으로 금지한다.
- 2026년 1월 Anthropic이 SpaceX 직원들의 자사 도구 사용을 차단하자, 일부 엔지니어는 개인 계정을 썼다. 이 계정들까지 막히자 Blackbox AI 같은 제3자 서비스로 우회했다.
- Grok 코딩 모델 훈련 프로젝트의 목표는 Claude가 코딩 과제를 단계별로 해결한 사례 100만 건(약 5,000억 토큰) 수집이었다. 실제로는 약 10만 건에서 중단됐다. NYT는 Anthropic 표준 요금 기준으로 수백만 달러 규모일 수 있다고 추산했다.
- 4월 SpaceX가 Anthropic에 컴퓨팅 자원을 임대하기로 하면서 관계가 개선됐다. 10월 머스크는 Grok Bot이 일부 작업을 Claude 등 외부 AI에 맡기겠다고 밝혔다. 이에 Anthropic은 Claude의 단계별 작업 기록이 SpaceX의 자체 AI 개선에 쓰일 수 있다고 우려했다.
- 11월 Anthropic 경영진이 항의하자 SpaceX는 프로젝트를 중단하고 데이터 라벨링 작업자 수백 명에게 외부 AI 사용 중지를 지시했다. 관계자 2명에 따르면 Grok 훈련 담당자의 Anthropic 모델 접근 권한은 영구히 회수됐다. 다른 관계자에 따르면 Anthropic은 SpaceX의 모델 사용을 감사할 권한도 확보했다.
- Anthropic의 SEC 공시상 SpaceX와의 컴퓨팅 임대 계약은 2029년까지 최대 1,205억 달러 규모다. 용량이 모두 공급되면 월 지급액은 약 31억 달러다. 2027년 1월과 3월까지는 해지할 수 없고, 이후에는 90일 전 서면 통보로 해지할 수 있다.
- OpenAI 쪽에서는 머스크가 4월 법정 증언에서 Grok 훈련에 OpenAI 모델 증류를 일부 활용했다고 인정했다. 12월 SpaceX는 대부분의 직원에게 OpenAI 모델의 사내 사용도 금지했고, Anthropic·OpenAI 모델 사용 시도를 면밀히 감시하겠다고 경고했다.

## 자세히

증류 탐지에 대해 기사는 거의 동일한 프롬프트가 대량으로 들어오는 비정상적 트래픽 패턴과 IP 주소 같은 단서로 출처를 추적할 수 있다고 설명한다. 머스크는 SpaceX의 AI가 경쟁사에 뒤처졌다고 거듭 경고했고, 특히 Anthropic의 코딩 도구에 큰 관심을 보였다고 한다.

이 사건은 기술 의존 관계가 얽혀 있다는 점이 특징이다. SpaceX는 AI 격차를 좁히려고 Anthropic 기술에 의존했다. Anthropic은 자사 AI 운영을 위해 SpaceX의 컴퓨팅 인프라에 의존한다. 두 회사는 일단 갈등을 봉합한 것으로 보이지만 임대 계약의 향방은 불확실하다. SpaceX는 Anthropic을 다른 고객으로 쉽게 대체할 수 있다는 입장이고, Dario Amodei CEO는 11월 CNBC 인터뷰에서 SpaceX 데이터센터의 품질을 높이 평가하면서도 향후 계획은 확답하지 않았다.

OpenAI는 8월 28일 머스크 소유 기업들의 계약 위반 전력을 이유로 Cursor에 대한 모델 제공을 11월 12일에 종료하겠다고 발표했다. 그러나 12월 2일 SpaceX와 새 계약을 맺고, 과거 Cursor로 불리던 Grok Build에 모델을 계속 제공하기로 했다. 모델과 출력물의 사용 방식을 더 엄격히 제한하는 조건으로 Astra 모델 접근도 확대하기로 했다. SpaceX와 Tesla는 NYT의 논평 요청에 응답하지 않았고, Anthropic과 OpenAI는 논평을 거절했다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 에이전트가 외부 모델에 작업을 위임할 때 그 작업 기록이 위임받는 쪽의 학습 데이터로 쓰일 수 있다는 점이 눈에 띈다. Anthropic이 Grok Bot 연동에서 이 점을 우려했다. 기술경영·기술정책 관점에서는 이용약관을 통한 증류 통제, 경쟁사이면서 고객·공급자인 관계, 컴퓨팅 임대 계약을 통한 감사권 확보가 사례가 될 수 있다.
