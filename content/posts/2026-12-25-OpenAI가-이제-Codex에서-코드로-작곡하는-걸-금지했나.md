---
title: "OpenAI가 이제 Codex에서 코드로 작곡하는 걸 금지했나?"
date: "2026-12-25"
description: "한 게임 개발자가 Sound 업데이트 이후 Codex가 코드로 새 곡을 작곡하는 요청을 거절했다고 보고했다. Sound 플러그인의 SKILL.md와 세션 수준 지침에 '어떤 방식으로도 직접 작곡하지 말라'는 제한이 있다는 것이다. 개발자는 이 변경이 의도된 것인지 묻는다."
category: "AI 에이전트·모델"
tags: ["Codex", "OpenAI-Sound", "SKILL.md", "코드-기반-작곡", "에이전트-지침-제한", "재현성"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39653&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://www.reddit.com/r/codex/comments/1ysbqke/did_openai_just_ban_codex_from_composing_music/"
coverage: "full"
---

> 📌 2026-12-25 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39653&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://www.reddit.com/r/codex/comments/1ysbqke/did_openai_just_ban_codex_from_composing_music/)
> 근거: GeekNews 요약 페이지

## 한 줄 요약

한 게임 개발자가 Sound 업데이트 이후 Codex가 코드로 새 곡을 작곡하는 요청을 거절했다고 보고했다. Sound 플러그인의 SKILL.md와 세션 수준 지침에 '어떤 방식으로도 직접 작곡하지 말라'는 제한이 있다는 것이다. 개발자는 이 변경이 의도된 것인지 묻는다.

## 핵심

- 개발자는 Codex와 함께 만든 Python 기반 작곡·렌더링 엔진(실제 악기 사용)으로 게임 사운드트랙용 창작곡 22곡을 완성했다.
- 악기를 하나 더 구입해 몇 시간을 들인 직후, Codex가 코드로 새 곡을 작곡하는 일은 더 이상 허용되지 않는다고 답했다.
- 당일 설치된 새 Sound 플러그인의 SKILL.md에는 악보 작성, MIDI 생성, 코드 기반 음향 합성을 포함해 어떤 방식으로도 직접 작곡하지 말라는 지침이 있었다. 우회 수단도 허용되지 않는다고 적혀 있다.
- Codex의 답변(추신)에 따르면 Sound 스킬을 불러오지 않아도 해결되지 않는다. 세션 수준의 지침에 같은 제한이 별도로 있어 플러그인 로드 여부와 관계없이 따라야 한다는 설명이다.
- 대안인 OpenAI Sound 생성기는 완성된 오디오 파일만 내놓는다. 개발자는 몇 주에 걸쳐 만든 기존 시스템의 악기별 제어, 재현성, 작업 유연성을 잃는다고 지적했다.
- 개발자는 자신이 소유한 악기로 새 곡을 만드는데 왜 제한하는지 의문을 제기하고, 다른 사용자도 같은 경험을 했는지, 의도된 변경인지 질문했다.

## 자세히

이 글은 한 개발자의 개인 보고와 질문이다. OpenAI의 공식 입장이나 제한의 의도·범위는 원문에 나오지 않는다.

제한의 근거로 제시된 것은 Sound 플러그인 SKILL.md의 문구와 Codex 자신의 설명이다. 세션 수준 지침이 별도로 존재한다는 점은 Codex의 답변에서 나온 내용이며, 원문만으로는 독립적으로 확인되지 않는다.

개발자가 문제로 삼는 핵심은 '생성 결과물만 받는 방식'과 '코드로 직접 제어하는 방식'의 차이다. 후자는 악기별 제어와 동일 결과의 재현이 가능했다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 플러그인이나 스킬을 설치하면 에이전트의 세션 수준 행동 규칙까지 바뀔 수 있고 사용자가 이를 사후에 알게 된다는 사례다. 에이전트 지침의 계층 구조와 투명성 문제와 맞닿는다.
