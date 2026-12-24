---
title: "Cloudflare, Responsible AI 페이지에서 고객 데이터를 LLM 학습에 쓰지 않는다는 문구 삭제"
date: "2026-12-23"
description: "Cloudflare의 Responsible AI 페이지에서 \"LLM을 직접 학습하지 않으므로 고객 데이터가 LLM 학습에 쓰일까 걱정할 필요가 없다\"는 문장이 12월 8일~15일 아카이브 사이에 삭제됐다. HN 댓글에서는 10월 자체 모델 출시로 문구가 사실과 달라졌다는 설명이 나왔지만, 고객 데이터를 학습에 쓰는지는 확인되지 않았다."
category: "기술경영·산업"
tags: ["Cloudflare", "Responsible-AI", "LLM-학습-데이터", "AI-Gateway", "데이터-거버넌스", "플랫폼-종속"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39548&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://news.ycombinator.com/item?id=51016411"
coverage: "partial"
---

> 📌 2026-12-23 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39548&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://news.ycombinator.com/item?id=51016411)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

Cloudflare의 Responsible AI 페이지에서 "LLM을 직접 학습하지 않으므로 고객 데이터가 LLM 학습에 쓰일까 걱정할 필요가 없다"는 문장이 12월 8일~15일 아카이브 사이에 삭제됐다. HN 댓글에서는 10월 자체 모델 출시로 문구가 사실과 달라졌다는 설명이 나왔지만, 고객 데이터를 학습에 쓰는지는 확인되지 않았다.

## 핵심

- 12월 8일 웹 아카이브에는 "What sets us apart is we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs"라는 문구가 있었다. 다음 스냅샷인 12월 15일에는 이 문장이 없다.
- HN 댓글(dmk)에 따르면 Cloudflare는 10월에 Qwen을 파인튜닝한 자체 모델 Clef, Clef-flash를 공개했다. 그래서 "LLM을 직접 학습하지 않는다"는 문장은 더 이상 사실이 아니었다는 설명이다. 이 내용은 댓글 주장이며 원문에서 따로 검증되지는 않았다.
- dmk는 Clef와 함께 출시된 RL fine tuning 기능이 AI Gateway 트래픽으로 학습된다고 언급했다. 고객 자신의 트래픽만 쓰는 것으로 추정하지만 Cloudflare가 명시하지 않았다는 점을 지적했다.
- 글쓴이(brushfoot)는 두 절이 문법적으로나 논리적으로 독립적이라고 반박했다. 앞부분만 지우고 "고객 데이터가 LLM 학습에 쓰일까 걱정할 필요 없다"는 약속은 남기거나 "동의 없이는"을 붙일 수 있었는데, 전체를 삭제한 이유를 물었다. 반면 dmk는 뒷부분이 앞부분을 전제로 한 문장이라고 보았다.
- kylehotchkiss는 Cloudflare가 소형 모델 기반의 새 WAF(autonomous-waf 블로그)를 발표했다고 언급했다. 네트워크 사용 데이터가 여기에 쓰일 수 있다는 추정이다. brushfoot는 AI 학습과 LLM 학습은 다르다고 답했다.
- tremon은 트래픽 패턴과 메타데이터를 "고객 데이터"로 볼 필요가 없고, 응답 본문만 고객 데이터로 정의해도 된다고 보았다. 그러면 요청 본문, HTTP 헤더, 하위 계층 데이터는 학습에 쓸 수 있다는 논리다.
- 댓글 후반은 Cloudflare 독점·종속 우려, 대안 CDN(Bunny, GitHub Pages, VPS), CEO의 암호 관련 발언 논란으로 번졌다.

## 자세히

이 글은 HN에서 814 points, 댓글 106개를 받았다. 핵심 사실은 문구 삭제 하나뿐이고, 삭제 이유와 고객 데이터의 실제 학습 여부는 원문에 나오지 않는다. 글쓴이도 질문 형태로 올렸고, Cloudflare의 공식 해명은 스레드에 없다.

댓글의 해석은 크게 둘로 갈린다. 하나는 자체 LLM 학습 때문에 문장이 거짓이 되어 단순히 삭제됐다는 해석이다. 다른 하나는 뒷부분의 약속까지 함께 지운 것은 고객 데이터를 학습에 쓸 가능성을 열어 두려는 것일 수 있다는 의심이다. hizlikovboy27은 신뢰 페이지는 마케팅 문구에 가깝고, 실제 답은 DPA, AI Gateway, Workers AI의 약관에 있다고 지적했다. gruez는 법적으로는 common crawl 같은 외부 수집 데이터도 "고객 데이터"라는 주장이 가능하다는 점을 들었다.

스레드 마지막 부분은 사이버보안 모델과 0-day를 둘러싼 논쟁 중에 잘려 있다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 인프라·게이트웨이 사업자의 "학습에 쓰지 않는다"는 약속이 마케팅 페이지인지 약관인지, 그리고 "고객 데이터"의 범위를 어떻게 정의하는지가 데이터 거버넌스 점검 사항이 될 수 있다. 플랫폼 독점과 종속에 대한 논의도 기술정책 연구와 닿는다.
