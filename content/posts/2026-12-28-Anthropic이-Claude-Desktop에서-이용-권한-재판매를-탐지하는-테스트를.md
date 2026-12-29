---
title: "Anthropic이 Claude Desktop에서 이용 권한 재판매를 탐지하는 테스트를 종료함"
date: "2026-12-28"
description: "Anthropic이 Claude Desktop 일부 계정에서 진행한 기기 정보 조회 테스트를 중단했다. 제보자는 Windows 오프라인 테스트에서 Umber Finch 모듈이 시스템을 153회 조회해 136개 필드 보고서를 만든다고 주장했다. Anthropic은 계정 팜과 이용 권한 재판매자를 적발하려는 테스트였고 사용자 대화는 읽지 않았다고 답했다."
category: "기술경영·산업"
tags: ["Claude-Desktop", "Umber-Finch", "기기-지문", "계정-팜", "이용-권한-재판매", "프라이버시"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=39849&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://twitter.com/addyosmani/status/2137276318526148657"
coverage: "full"
---

> 📌 2026-12-28 · GeekNews · [원문 보기](https://news.hada.io/topic?id=39849&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://twitter.com/addyosmani/status/2137276318526148657)
> 근거: GeekNews 요약 페이지 — ⚠️ 원문 기사: HTTP Error 402: Payment Required

## 한 줄 요약

Anthropic이 Claude Desktop 일부 계정에서 진행한 기기 정보 조회 테스트를 중단했다. 제보자는 Windows 오프라인 테스트에서 Umber Finch 모듈이 시스템을 153회 조회해 136개 필드 보고서를 만든다고 주장했다. Anthropic은 계정 팜과 이용 권한 재판매자를 적발하려는 테스트였고 사용자 대화는 읽지 않았다고 답했다.

## 핵심

- WildVariable01의 게시물에 따르면 Claude Desktop에는 Umber Finch라는 기기 검사 모듈이 내장돼 있다. 제보자가 Windows 버전을 오프라인에서 테스트하니 이 모듈이 시스템을 153회 조회하고 136개 필드의 보고서를 생성했다.
- 공개된 검사 항목은 다음과 같다. 기기 식별자(Windows MachineGuid, TPM 공개 키, 로컬 영구 무작위 ID), 하드웨어·펌웨어, 네트워크·프록시(로컬 IP, 수신 대기 TCP 포트, DNS, 비공개 루트 인증서), 사용자 활동(5초간 키보드·마우스 조작 횟수, 유휴 시간, 화면 잠금), 보안 상태(Secure Boot, BitLocker, Windows Defender), 실행 환경(가상 머신·샌드박스, 디버거, 로드된 DLL, 후킹 도구 흔적)이다.
- Anthropic에서 Claude Code를 담당하는 Addy Osmani는 일부 Claude Desktop 계정 대상 테스트였다고 밝혔다. 목적은 계정을 대량으로 운영하는 조직과 Claude 이용 권한 재판매자를 적발하는 것이다. 재판매는 Anthropic 정책 위반이다.
- Anthropic은 테스트가 사용자 대화를 읽지 않았고 현재 중단했다고 밝혔다. 남용 방지 기능으로 채택하기로 결정하면 작동 방식을 더 자세히 공개하겠다고 했다.
- 오프라인 테스트만으로는 어떤 데이터가 실제로 Anthropic에 전송됐는지 알 수 없다.
- 추가 정보(2026-12-29 확인): LiteLoaderCC 분석팀은 Claude Desktop 20.3155.2의 macOS arm64·Windows x64 공식 설치 패키지에서 Umber Finch 모듈과 관련 식별자, 워커 호출 코드가 모두 제거된 것을 확인했다.
- 분석팀에 따르면 기존 모듈은 서버에서 임시 키를 받아 기기에 암호화돼 저장된 WebAssembly 프로그램을 복호화해 작동했다. 외부 래퍼 코드는 허용 목록 항목 중 서버가 해당 검사에서 지정한 필드만 수집했다.

## 자세히

이번 건은 제보자의 기술 분석과 Anthropic 측의 짧은 해명으로 구성된다. 제보자 분석은 오프라인 실행 결과에 근거한다. 그래서 검사 가능한 항목의 범위는 보여주지만, 실제 전송 데이터는 확인하지 못한다.

LiteLoaderCC 분석팀은 Claude 대신 node.exe로 모듈을 실행했고 일부 입력에는 임시 값을 썼다. 따라서 보고서의 프로세스 ID, 버전, 명령줄, 로드된 모듈 정보는 실제 Claude가 아니라 테스트 프로세스의 값이라고 설명한다.

## 왜 골랐나

AI 서비스 사업자가 이용 권한 재판매와 계정 팜을 막으려고 클라이언트 단에서 기기 지문을 수집하려 한 사례다. 이는 AI 에이전트 서비스의 약관 집행과 이용자 프라이버시가 부딪치는 지점이다. 데스크톱 앱 기반 에이전트를 개발할 때도 참고할 만하다.
