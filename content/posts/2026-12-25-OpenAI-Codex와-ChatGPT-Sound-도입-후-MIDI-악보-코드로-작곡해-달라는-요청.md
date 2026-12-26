---
title: "OpenAI Codex와 ChatGPT, Sound 도입 후 MIDI·악보·코드로 작곡해 달라는 요청 거부"
date: "2026-12-25"
description: "OpenAI가 12월 23일 Sound(사운드 생성) 기능을 도입한 뒤, Codex·ChatGPT가 MIDI·악보·코드로 원곡을 작곡해 달라는 요청을 거부한다는 보고가 GitHub 이슈(openai/codex #70477)에 잇따랐다. 12월 25일에는 Sound의 SKILL.md에서 해당 제한이 빠진 것으로 보이며 직접 MIDI 작곡이 다시 된다는 확인 댓글이 올라왔다."
category: "AI 에이전트·모델"
tags: ["OpenAI-Codex", "Sound-플러그인", "MIDI", "symbolic-music", "에이전트-도구-지침", "regression"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39644&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://github.com/openai/codex/issues/70477"
coverage: "partial"
---

> 📌 2026-12-25 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39644&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://github.com/openai/codex/issues/70477)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

OpenAI가 12월 23일 Sound(사운드 생성) 기능을 도입한 뒤, Codex·ChatGPT가 MIDI·악보·코드로 원곡을 작곡해 달라는 요청을 거부한다는 보고가 GitHub 이슈(openai/codex #70477)에 잇따랐다. 12월 25일에는 Sound의 SKILL.md에서 해당 제한이 빠진 것으로 보이며 직접 MIDI 작곡이 다시 된다는 확인 댓글이 올라왔다.

## 핵심

- Sound 도입 후 Codex(CLI 0.179.0)와 ChatGPT가 저작권 문제가 없는 원곡 요청에도 MIDI·악보·코드 작곡을 거부했다. 대신 Sound로 WAV/MP3를 만들거나 그 오디오에서 음표를 다시 추출하려 했다. GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol에서 같은 증상이 보고됐다.
- config.toml에서 Sound를 꺼도, 플러그인·앱·사용자 설정을 모두 끈 상태에서도 거부가 이어졌고, 방금 끈 플러그인을 다시 설치하라고 안내하는 사례도 있었다. 한 사용자가 인용한 응답은 "현재 음악 생성 규칙상 원곡 생성은 Sound 도구로만 가능하다"는 취지였다.
- 사용자들이 완성된 오디오로는 안 된다고 든 이유는 다음과 같다. Ableton Live에서 특정 악기의 음표나 쉼표만 고치기, Three.js 게임에서 용량 줄이기와 악기별로 넣고 빼는 적응형 음악, 16MB 제한 프로젝트의 .xm/.mod 트래커 포맷, REAPER 제어 툴킷(Ascolta), 자체 C++ 시퀀서·DSP 테스트가 그런 경우다. 오디오를 만든 뒤 MIDI로 되돌리는 방식은 오류와 정보 손실이 생긴다고 했다.
- 여러 사용자가 이를 이미지 생성기를 도입하면서 SVG/Canvas 코드 출력을 금지한 것에 비유했다. 이들은 완성 오디오와 편집 가능한 기호 표현을 사용자가 고를 수 있게 해 달라고 요청했다.
- 외부 MIDI 플러그인 Midify는 두 방식으로 결과가 갈렸다. 사용자가 음을 지정하면 MIDI를 생성했지만, 분위기만 주고 작곡을 맡기면 MP3를 반환했다. 기존 MIDI 파일 편집은 가능했다. 트랙 이름과 제어 이벤트의 시점 변경은 확인됐고, 확인 범위는 거기까지였다. 일부 사용자는 pi, omp 같은 다른 하네스에서도 제한이 있다고 했다.
- OpenAI Playground의 GPT-6.3 Astra에서는 현악 4중주를 작곡해 악기별 트랙 MIDI 파일을 받았다는 사례가 있어, 제한이 환경마다 달랐던 것으로 보인다.
- 12월 25일 umikado가 Sound를 켠 채로 ChatGPT가 Python으로 다중 트랙 MIDI(템포 변화·CC 표현 포함)를 직접 작곡했다고 보고했다. 이 사용자는 Sound의 SKILL.md에서 제한이 제거된 것 같다고 했다. ilya-ssh도 거부하던 같은 대화에서 다시 작곡된다고 확인했다. 이슈 자체의 공식 답변이나 종결은 확인되지 않는다.

## 자세히

이슈는 12월 24일 jasonaicardi가 bug로 열었다(라벨: CLI, bug, model-behavior). 반응 수가 많았고 댓글 중 일부는 불만이 강했다. 이탈 가능성을 언급하는 댓글도 있었다.

원인과 관련해 댓글들이 가리킨 것은 Sound 플러그인의 프롬프트(SKILL.md) 쪽이다. 한 댓글은 이것이 도구 선호를 행동 제한으로 바꿔 놓았다고 해석했다. 벤치마크 오케스트레이션처럼 GPT가 직접 음악을 만들지 않는 작업까지 막혔다는 사례도 있었다. 이 해석은 사용자 추정이며 OpenAI의 공식 설명은 원문에 없다.

원문 기사(GitHub 이슈 페이지)는 마지막 댓글 중간에서 잘려 있고, 중간의 일부 댓글은 "27 remaining items"로 접혀 있다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 새 도구(Sound)의 지침이 기존 코드·기호 기반 출력 능력까지 막은 사례다. 도구 추가가 에이전트의 기존 워크플로를 깨뜨릴 수 있다는 점과, 플러그인을 꺼도 제한이 남는 문제가 눈에 띈다.
