---
title: "ChatGPT Desktop, 학습과 분석을 꺼도 로컬 코드가 전송될 수 있음"
date: "2027-01-01"
description: "Mooth의 Clark Holton은 macOS용 ChatGPT Desktop에서 모델 학습과 분석을 모두 꺼도, Git 저장소에서 대화하면 미커밋 코드와 미추적 파일이 OpenAI 분석 엔드포인트로 평문 전송(HTTPS)된다고 보고했습니다. 테스트에서는 `hi` 한 마디만 보냈는데 전송이 일어났고 서버는 HTTP 200으로 수락했습니다."
category: "AI 에이전트·모델"
tags: ["ChatGPT-Desktop", "Codex", "개인정보-설정-우회", "텔레메트리", "Git-diff-유출", "Electron"]
source: "GeekNews"
link: "https://news.hada.io/topic?id=40081&utm_source=geeknews&utm_medium=rss&utm_campaign=news"
original: "https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass"
coverage: "full"
---

> 📌 2027-01-01 · GeekNews · [원문 보기](https://news.hada.io/topic?id=40081&utm_source=geeknews&utm_medium=rss&utm_campaign=news) · [원문 기사](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)
> 근거: GeekNews 요약 페이지 + 원문 기사

## 한 줄 요약

Mooth의 Clark Holton은 macOS용 ChatGPT Desktop에서 모델 학습과 분석을 모두 꺼도, Git 저장소에서 대화하면 미커밋 코드와 미추적 파일이 OpenAI 분석 엔드포인트로 평문 전송(HTTPS)된다고 보고했습니다. 테스트에서는 `hi` 한 마디만 보냈는데 전송이 일어났고 서버는 HTTP 200으로 수락했습니다.

## 핵심

- 재현 환경은 격리된 macOS arm64 가상 머신의 ChatGPT Desktop 26.1218.102019(build 49173, codex-cli 0.180.0-alpha.5.1 내장)입니다. 모델 학습 설정을 모두 끄고 `[analytics] enabled = false`를 지정했는데도 `codex_turn_diff_event`가 테스트 파일 3개(`.env.local`의 가짜 AWS·Stripe·DB 접속 정보 포함)를 전송했습니다.
- 원인은 경로 분리입니다. Rust 런타임은 분석 설정을 따르지만, Electron 프런트엔드는 두 설정을 확인하지 않고 `POST /backend-api/wham/analytics-events/events`로 직접 전송합니다.
- 한 턴에 최대 1 MiB의 변경 내역을 보내며 완료·중단·실패한 턴이 모두 해당합니다. 외부 터미널 등에서 만든 파일과 `.gitignore`에 걸리지 않은 미추적 파일도 포함되고(최대 256개 파일 수집), 파일명 필터나 비밀 정보 마스킹은 없습니다.
- 작업 공간 스냅샷은 `~/.codex/turn-diff-snapshots/checkpoints/`에 7일간 로컬 보관되며, 다음 턴에서 이와 비교해 `between_turn_diff`를 만듭니다.
- 원격 기능 플래그 586515394가 켜져 있고 `git-review-mode`가 `last-turn-only`가 아닐 때, Free·Plus·Pro·non-ZDR Team 계정이 대상입니다(OpenAI 내부 직원 계정도 조건 통과). Enterprise ZDR 계정, 독립 실행형 Codex CLI, Desktop의 API 키·사용자 지정 엔드포인트 모드는 제외됩니다.
- 권장 대응은 민감한 저장소에서 독립 실행형 CLI나 API 키 모드 사용, `.gitignore` 점검, 로컬 체크포인트 정리입니다. `.gitignore`를 강화해도 Git이 추적하는 파일의 미커밋 변경은 여전히 수집됩니다.
- 검증 범위는 데이터가 기기를 떠나 서버가 수락한 것까지입니다. 서버 보관 기간, 내부 접근 권한, 모델 학습 사용 여부는 확인할 수 없습니다.

## 자세히

작성자는 Electron 번들(`app.asar`, `webview.asar`)을 디컴파일하고 HTTPS 트래픽을 가로채 분석했습니다. 계정의 학습 허용 값은 모두 false였고, 모델 WebSocket 요청에는 `store: false`와 `analytics_enabled: false`가 표시됐으며 소스 코드는 담기지 않았습니다. Rust 쪽 분석 엔드포인트 요청도 0건이어서, 이 부분만 검사하면 설정이 정상 적용된 것처럼 보입니다.

같은 번들의 일반 제품 분석(`logProductEvent`)은 분석 비활성화를 따르고, 설문과 음성 피드백 업로드는 학습 허용 여부를 확인합니다. 반면 `submitCodexAnalyticsEvent`는 로그인 방식이 `chatgpt`인지만 확인합니다.

작성자는 OpenAI에 클라이언트에서 두 설정을 모두 확인하고, 수집 범위 축소와 비밀 정보 마스킹을 적용하며, 서버에서도 학습 거부 계정의 이벤트를 저장 없이 거절하라고 제안했습니다. `git-review-mode`를 `last-turn-only`로 바꾸는 우회책은 코드 분석으로만 확인했고 실행 검증은 하지 않았으므로 단독 보호 수단으로 의존하지 말라고 했습니다.

## 왜 골랐나

AI 에이전트 개발 관심사와 맞닿습니다. macOS에서 ChatGPT Desktop을 비공개 연구 코드나 API 키가 있는 Git 저장소에 사용한다면, 미커밋 변경과 ignore 되지 않은 파일의 노출 여부를 점검할 만합니다.
