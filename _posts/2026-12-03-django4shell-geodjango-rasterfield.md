---
layout: post
title: "오늘의 보안 이슈 : Django4Shell 원격 코드 실행 취약점"
description: "GeoDjango RasterField의 서버 파일 쓰기 취약점과 Django 보안 업데이트"
date: 2026-12-03 17:00:00 +0900
categories: [research]
topic: web
---

X: <https://x.com/The_Cyber_News/status/2128313436220399669>

GeoDjango의 `RasterField` 취약점(CVE-2026-124827)으로 서버 파일 쓰기가 가능하며, 환경에 따라 원격 코드 실행으로 이어질 수 있다. Django는 5.2.20·6.0.11·6.1.4에서 이 문제를 수정했다.
