---
layout: post
title: "오늘의 보안 이슈 : Vim 악성 텍스트 파일 명령 실행 취약점"
description: "취약한 터미널 Vim에서 파일을 여는 것만으로 명령 실행 가능"
date: 2026-12-28 17:23:00 +0900
categories: [research]
topic: reversing
---

X: <https://x.com/The_Cyber_News/status/2137446188303655419>

취약한 터미널 Vim에서는 조작된 텍스트 파일을 여는 것만으로 사용자 권한의 운영체제 명령이 실행될 수 있다. Vim 프로젝트는 9.2.1608에서 수정했으며, 영향받는 버전 사용자는 업데이트해야 한다.
