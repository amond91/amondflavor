---
title: "Claude Desktop이 개인 대화 제목을 외부 사기 탐지 업체에 전송한 기록 발견"
date: "2026-12-31"
description: "한 macOS 사용자가 Claude Desktop의 로컬 캐시에서 개인 대화 제목이 계정 UUID·기기 지문과 함께 외부 사기 탐지 업체 Sift Science로 전송된 기록을 발견해 원본 파일을 공개했습니다. 해당 비콘에 메시지 본문은 없었습니다."
category: "AI 에이전트·모델"
tags: ["Claude-Desktop", "Anthropic", "Sift-Science", "CNAME-cloaking", "개인정보", "브라우저-핑거프린팅"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=40071&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
coverage: "full"
---

> 📌 2026-12-31 · GeekNews · [원문 보기](https://news.hada.io/topic?id=40071&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://github.com/DavidBellamy/claude-sift-beacon-evidence)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

한 macOS 사용자가 Claude Desktop의 로컬 캐시에서 개인 대화 제목이 계정 UUID·기기 지문과 함께 외부 사기 탐지 업체 Sift Science로 전송된 기록을 발견해 원본 파일을 공개했습니다. 해당 비콘에 메시지 본문은 없었습니다.

## 핵심

- 2026년 9월 11일 20:46:34 GMT의 비콘(`s-cdn.anthropic.com/images/497750.gif`, HTTP 200)의 URL에 "B12 and pins and needles relief - Claude"라는 건강 관련 대화 제목이 담겨 있었습니다.
- 같은 요청에 `/chat/<uuid>` 대화 경로, 계정·세션 식별자(`ui`, `uu`, `S`), 하드웨어·브라우저 지문 약 75개 항목이 포함됐습니다.
- 대화 제목은 HTTPS로 전송 구간은 암호화되지만 URL 인코딩만 적용돼, 수신 업체가 그대로 읽을 수 있는 형태였습니다.
- Sift 스크립트와 비콘은 `s-cdn.anthropic.com`이 CNAME으로 `b-0.hexagon-cdn.com`을 가리키는 CNAME cloaking 방식으로 로드됐습니다.
- 2026년 11월 24일 캐시된 `s.js`는 fingerprintjs2와 hexagon-analytics.com 관련 코드를 포함한 Sift 스크립트입니다.
- Anthropic은 하위 처리업체 목록에 Sift를 'Fraud and abuse detection' 용도(Claude for Government 제외)로 공개하고 있으나, 어떤 데이터를 보내는지는 명시하지 않았습니다.
- 제보자는 GitHub에 캐시 원본 2개와 SHA-256 체크섬, 자신의 Mac 캐시를 확인하는 명령을 공개했습니다.

## 자세히

증거는 macOS 사용자 한 명의 Claude Desktop에서 추출한 2026년 9월과 11월의 캐시 기록입니다. 다른 사용자나 운영체제에서도 같은 정보가 전송됐는지, 현재도 같은 방식으로 작동하는지는 공개 파일만으로 확인할 수 없습니다.

로컬 캐시에서 기록이 발견되지 않아도 과거에 전송되지 않았다고 단정할 수 없습니다. 확인 결과를 공유할 때는 `S`, `ui`, `uu` 값뿐 아니라 대화 제목과 URL도 남아 있지 않은지 살펴야 합니다. 이 요약에 쓴 원문에는 Anthropic의 해명이나 반론이 담겨 있지 않습니다.

## 왜 골랐나

AI 에이전트 개발 관점에서, 메시지 본문을 보내지 않아도 대화 제목 같은 메타데이터가 서드파티 사기 탐지 비콘을 통해 민감 정보를 드러낼 수 있다는 사례입니다.
