---
layout: post
title: "오늘의 보안 이슈 : Linux IPv6 방화벽 우회 취약점"
description: "조작된 IPv6 분할 패킷으로 Netfilter 방화벽 규칙을 우회할 수 있는 취약점"
date: 2026-12-04 17:00:00 +0900
categories: [research]
topic: network
---

X: <https://x.com/gbhackers_news/status/2128735902021370226>

Linux 커널의 Netfilter 연결 추적 취약점(CVE-2026-139281)으로 조작된 IPv6 분할 패킷이 방화벽 규칙을 우회해 차단된 서비스에 도달할 수 있다. 영향받는 시스템은 배포판의 커널 보안 업데이트를 확인해야 한다.
