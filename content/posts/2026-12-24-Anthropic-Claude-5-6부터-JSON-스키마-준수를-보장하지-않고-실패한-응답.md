---
title: "Anthropic, Claude 5.6부터 JSON 스키마 준수를 보장하지 않고 실패한 응답에도 과금한다고 발표"
date: "2026-12-24"
description: "Anthropic이 Structured Outputs 문서를 갱신해, Claude 5.5보다 버전 번호가 높은 모델(Claude 5.6부터)에서는 출력이 지정한 JSON 스키마와 끝내 일치하지 않을 수 있다고 밝혔다. 스키마 준수에 실패한 응답에도 요금이 부과되며, 직접 API 호출 시 HTTP 200으로 처리돼 개발자가 응답마다 실패 여부를 확인해야 한다."
category: "AI 에이전트·모델"
tags: ["Claude-5.6", "Structured-Outputs", "JSON-스키마", "schema_enforcement_failed", "max_tokens", "API-과금"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39572&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html"
coverage: "full"
---

> 📌 2026-12-24 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39572&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

Anthropic이 Structured Outputs 문서를 갱신해, Claude 5.5보다 버전 번호가 높은 모델(Claude 5.6부터)에서는 출력이 지정한 JSON 스키마와 끝내 일치하지 않을 수 있다고 밝혔다. 스키마 준수에 실패한 응답에도 요금이 부과되며, 직접 API 호출 시 HTTP 200으로 처리돼 개발자가 응답마다 실패 여부를 확인해야 한다.

## 핵심

- 적용 기준은 출시일이 아니라 버전 번호다. Claude 5.5, Fable 5.2, Mythos Preview는 기존 보장이 유지되고, 개발자가 명시적으로 선택하지 않으면 별칭이나 기본 대체 경로로 스키마 요청이 새 모델로 넘어가지 않는다.
- Anthropic API를 직접 호출하면 스키마 준수에 실패해도 HTTP 200이 반환되고 stop_reason이 schema_enforcement_failed로 표시된다. 공식 SDK는 자동 재시도나 명확한 실패 안내를 하지 않는다. 응답이 비거나 JSON이 중간에 끊기거나 도구 호출이 누락될 수 있고, 도구 호출이 빠지면 뒤에 대기하던 후속 작업도 사라질 수 있다.
- 플랫폼별 실패 처리가 다르다. Amazon Bedrock은 스키마를 지키지 못한 호출을 거부하지만, OpenAI 호환 환경에서는 응답이 길이 한도에 도달한 것으로 잘못 표시된다. Anthropic은 실패 응답을 대화 기록에서 제외하고 도구 호출도 실행하지 않은 채 재요청하라고 권장하며, 서버 측 도구는 이미 실행됐을 수 있어 중복 실행에 주의해야 한다.
- 스키마를 지키지 못한 응답에도 요금이 부과되고, 배치 작업이 succeeded로 표시돼도 그 안의 실패 응답은 과금 대상이다. JSON이나 도구 호출 전에 생성됐지만 반환되지 않은 텍스트도 과금될 수 있으며 출력 한도에 포함된다. 그래서 Anthropic은 사고 토큰을 포함한 예상 출력량의 약 2배로 max_tokens를 설정하라고 권한다.
- 유효한 JSON이어도 문제가 생길 수 있다. 빈 필드를 채우려고 내용을 지어내거나, 명시적으로 제공한 선택 항목 값을 빠뜨리거나, 목록을 한 항목만 출력하고 끝낼 수 있다. 형식 규칙이 엄격해져 이전에 허용되던 설정이 거부될 수 있다.
- 운영 제약도 있다. 서로 다른 스키마를 너무 많이 보내면 조직의 컴파일 시간 할당을 소진해 요청 한도 초과나 과부하 오류가 날 수 있고, 이미 컴파일한 스키마를 쓰는 요청까지 막힐 수 있다. 스트리밍은 더 큰 덩어리로 전송되며 전송 사이에 최대 30초 공백이 생길 수 있고, 내장 웹 검색과 함께 쓰면 출처 인용이 모두 사라진다.
- 개선점으로, 새 모델은 Claude 5.5의 스키마 복잡도 제한 일부를 없앴고, 미리 지정한 고정값을 더 충실히 따르며, 요청당 strict 도구 수 상한이 20개에서 256개로 늘었다.

## 자세히

이번 변경의 핵심은 구조화 출력이 '보장'에서 '최선의 노력'으로 바뀐다는 점이다. 직접 API 호출에서는 실패가 HTTP 오류가 아니라 성공 응답 안의 stop_reason 값으로만 드러난다. 그래서 응답을 받을 때마다 이 값을 검사하는 로직과 재시도 로직을 앱이 직접 갖춰야 한다.

비용 측면에서는 실패한 응답, 반환되지 않은 생성 텍스트, 그리고 이를 감안해 늘려야 하는 max_tokens 여유분이 모두 부담으로 작용한다. 원문은 Claude 5.6으로 전환하는 개발자가 오류 확인을 직접 하고 출력 토큰 한도를 넉넉하게 잡아야 한다고 정리한다.

원문 기사(Notebookcheck, 2026-12-22 작성, 12-23 갱신)는 Anthropic의 Claude Platform Docs 변경을 보도한 것이다. 이 글과 GeekNews 요약 모두 공식 문서를 직접 인용한 것이 아니라 2차 정리이므로, 세부 수치와 조건은 공식 문서로 확인해야 한다.

## 왜 골랐나

AI 에이전트 개발 관점에서 직접 관련된다. 도구 호출이 누락되면 후속 작업이 함께 사라질 수 있고, schema_enforcement_failed 검사와 재시도, 중복 실행 방지를 에이전트 파이프라인에 넣어야 한다. JSON 출력에 의존하는 요약·추출 파이프라인에서는 비용과 max_tokens 설정도 다시 점검해야 한다.
