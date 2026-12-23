---
title: "Claude 5.6 사용기 - 단, Anthropic이 허락하는 일에 한해"
date: "2026-12-22"
description: "Anthropic이 Claude Sonnet 5.6과 Opus 5.6을 전작과 같은 가격에 출시했습니다. 동시에 Opus 5.6부터 LLM 사전학습 연구를 차단하는 정책을 발표했고, Simon Willison은 이를 사내 연구용 모델에는 적용하지 않는 '사다리 걷어차기'라고 평가했습니다."
category: "AI 에이전트·모델"
tags: ["Claude-Opus-5.6", "Sonnet-5.6", "사전학습-연구-제한", "재귀적-자기-개선(RSI)", "MITNC-1.0", "Simon-Willison"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39486&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://simonwillison.net/2026/Dec/21/claude-5-6/"
coverage: "full"
---

> 📌 2026-12-22 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39486&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://simonwillison.net/2026/Dec/21/claude-5-6/)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

Anthropic이 Claude Sonnet 5.6과 Opus 5.6을 전작과 같은 가격에 출시했습니다. 동시에 Opus 5.6부터 LLM 사전학습 연구를 차단하는 정책을 발표했고, Simon Willison은 이를 사내 연구용 모델에는 적용하지 않는 '사다리 걷어차기'라고 평가했습니다.

## 핵심

- Sonnet 5.6과 Opus 5.6은 전작과 같은 가격입니다. 구독자에게는 연말연시 사용 한도 2배와 한도 무료 초기화를 제공하고, Sonnet 5.6은 일반 사용자용 Claude의 무료 등급 모델이 됐습니다.
- 공동 창업자 Sam McCandlish는 모델이 같은 연산량으로 더 강력한 모델을 만드는 알고리즘(compute multipliers)을 점점 더 잘 찾아낸다고 설명했습니다. 이를 이유로 다음 Opus 모델부터 LLM 사전학습 연구를 차단한다고 밝혔습니다. 우려 사항은 생물무기·사이버 공격에의 악용, 통제 불능의 지능 폭발, 권위주의 정부의 격차 좁히기입니다.
- Anthropic의 자사 연구용 모델에는 이 제한이 없습니다. 회사는 같은 위험이 자사에도 있지만 발견한 알고리즘을 보호하고, 그것으로 만든 모델을 시험하며, 필요하면 속도를 늦춘다는 입장입니다. Willison은 이를 재귀적 자기 개선(RSI) 문제로 보고, 안전 명분 아래 외부 연구자가 따라잡지 못하게 하는 조치로 해석했습니다.
- 정책에 대한 반발로 Anthropic만 제외하고 허용하는 MITNC-1.0(MIT + NO CLAUDE) 라이선스가 등장했습니다. 소스는 공개하지만 오픈소스는 아니며, 이미 저장소 1만 1천 개에 쓰였다고 합니다.
- 사용기로는 Opus 5.6(Medium)에 샌프란시스코 공항 터미널이 거대 로봇이 되어 걷는 애니메이션을 요청했습니다. 물리가 그럴듯해야 한다는 주문에 질량중심 표시 모드까지 넣었습니다.
- 'Make the most AI-slop video you possibly can'(Max)에는 50분 작업해 새우 Gary가 나오는 영상을 만들었습니다. 소리를 들을 수 없는 Opus 5.6이 소리를 이미지로 시각화해 음량을 가늠하는 모습이 관찰됐습니다.
- Sonnet 5.6과 Opus 5.6에 '자전거 타는 펠리컨' SVG를 다섯 단계 추론 강도(low~max)로 비교했습니다. Anthropic의 Alex Albert는 Blender 등 도구 안내를 더한 변형 프롬프트로 영상을 만들었습니다. Willison은 Sonnet 5.6이 현재 무료로 쓸 수 있는 가장 앞선 모델일 가능성이 크다고 봤고, 연말을 Opus 5.6·Gemini 4 Neon·GPT-6.3 Astra 3강 구도로 맞을 것이라고 전망했습니다.

## 자세히

Willison은 이번 출시가 정책 발표에 가려졌다고 봅니다. McCandlish의 글에 따르면 Anthropic은 자사 모델이 연산 효율을 높이는 알고리즘을 발견하는 능력이 커지는 것을 위험 요인으로 봅니다. 이런 알고리즘이 쉽게 퍼지면 안전장치 없는 강력한 모델이 확산할 수 있다는 논리입니다. 반면 Anthropic은 이미 모델 도움으로 자체 연구 속도를 크게 높이고 있어, 외부에는 막고 내부에는 허용하는 비대칭이 문제라는 것이 Willison의 지적입니다.

사용 실험은 모델의 창의적 문제 해결 능력을 보여주는 사례로 쓰였습니다. 영상 실험에서 Claude는 GPT-6.3 Astra보다 불리한 조건이었습니다. Astra는 ChatGPT의 이미지 생성 모델로 소재를 만들고 오디오 입력으로 자기 소리를 평가할 수 있었지만, Claude는 모든 소재를 코드로 만들어야 했고 결과를 들을 수도 없었습니다. 그럼에도 Claude는 AI 양산형 영상의 미감을 잘 이해하고 AI 관련 농담을 여럿 넣었습니다.

Willison은 Sonnet 5.6을 오래 써보지는 못했다고 밝혔습니다. 벤치마크 우위는 Anthropic이 자체 발표한 수치라고 전제하고 있습니다. 중국 모델은 DeepSeek가 2024년 크리스마스에 DeepSeek v3를 낸 전례가 있어, 며칠 안에 새 모델이 나와도 놀랍지 않다고 적었습니다.

## 왜 골랐나

AI 연구 도구의 사용 제한과 접근 비대칭은 기술정책·기술경영 관점에서 볼 만한 사례입니다. 안전을 명분으로 한 연구 접근 제한이 경쟁 구도에 어떤 영향을 주는지, 라이선스를 통한 반발이 어떻게 나타나는지가 해당됩니다. 모델이 도구 제약(청각 부재)을 우회하는 방식은 AI 에이전트 개발에도 참고가 됩니다.
