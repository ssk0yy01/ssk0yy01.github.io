---
layout: post
title: "오픈소스 취약점 찾기"
description: "Weblate 백업 복원 시 GitHub App 저장소 제한을 우회해 다른 저장소로 인증된 강제 푸시가 가능했던 취약점을 분석합니다."
date: 2026-11-29 16:00:00 +0900
categories: [bug-bounty]
compact_text: true
---

### <b>Weblate 백업 복원 시 GitHub App 저장소 제한 우회로 다른 저장소에 인증된 강제 푸시 가능 취약점</b>

## 목차

[간단 요약](#summary)<br />[타겟 선정](#target-selection)<br />[취약점 분석](#vulnerability-analysis)<br />[익스플로잇](#exploit)<br />[제보](#report)

## 간단 요약 {#summary}

- <b>대상:</b> Weblate 2026.11.2
- <b>취약점:</b> GHSA-wg7h-5rfx-h5f2
- <b>분류:</b> CWE-863 Incorrect Authorization / CWE-284 Improper Access Control
- <b>점수:</b> CVSS 3.1 6.8 (Moderate)
- <b>결과:</b> 수정 PR #23172 병합, Private Advisory Closed
- <b>크레딧:</b> ssk0yy01 Reporter 등록 완료

## 타깃 선정 {#target-selection}

### 왜 Weblate를 선택했나

오픈소스 보안 분석에서 가장 먼저 한 일은 무작정 코드를 읽는 것이 아니라, <b>검증 가능한 배포물과 복잡한 신뢰 경계가 있는 프로젝트</b>를 고르는 것이었다.

Weblate는 Django 기반의 대형 번역 플랫폼으로 다음과 같은 공격 표면을 함께 가지고 있었다.

- 프로젝트·컴포넌트 백업 및 복원
- GitHub App 설치 토큰과 외부 저장소 연동
- ZIP·JSON 기반의 데이터 import
- REST API와 관리자 UI라는 여러 입력 경로
- Celery 비동기 작업과 Git 명령 실행

#### 우선순위 선정 기준

1. 공식 소스와 Docker 이미지로 동일한 버전을 재현할 수 있는가?
2. UI·API·백업처럼 동일 데이터를 처리하는 입력 경로가 여러 개인가?

### 제보서 구성

유지보수자가 빠르게 판단할 수 있도록 보고서를 다음 순서로 작성했다.

1. <b>Summary</b> · 어떤 보안 규칙이 어느 경로에서 우회되는지 한 문단으로 설명
2. <b>Details</b> · 정상 경로와 취약 경로의 코드 차이
3. <b>Root cause</b> · 검증 누락과 bulk\_create() 저장 지점
4. <b>Proof of concept</b> · 재현 설정, assertion, 관찰 결과
5. <b>Safety boundary</b> · 실행하지 않은 외부 동작
6. <b>Impact</b> · 직접 증명과 조건부 영향 분리
7. <b>Recommended remediation</b> · 입력·저장·권한·실행 직전 단계별 방어

#### 제출한 보안 메타데이터

```txt
Ecosystem: pip
Package: weblate
Affected: >= 2026.7, <= 2026.11.2
Patched: None (제보 당시)
CWE-863: Incorrect Authorization
CWE-284: Improper Access Control
CVSS:3.1/AV:N/AC:L/PR:H/UI:N/S:C/C:N/I:H/A:N
Base Score: 6.8 (Moderate)
```

### 유지보수자 응답

- <b>2026-11-27:</b> GitHub Private Vulnerability Report 제출
- <b>유지보수자 답변:</b> Thanks for your report, #23172 fixes this.
- <b>2026-11-28:</b> 수정 PR #23172가 main 브랜치에 병합됨
- <b>Private Advisory:</b> Closed
- <b>Reporter:</b> ssk0yy01 크레딧 등록 완료
- <b>공개 Advisory / CVE:</b> 현재 결정 대기

### 수정 내용 검증

PR #23172는 단순히 한 입력값만 막지 않고 공격 흐름의 여러 단계에 방어를 추가했다.

1. 백업 검증 시 push와 push\_branch를 제거한다.
2. 목적지 워크스페이스에 정확한 source owner/repository의 GitHub App 설치가 있는지 확인한다.
3. 복원 사용자가 해당 설치를 사용할 권한이 있는지 확인한다.
4. 승인된 저장소 목록을 비동기 작업에 전달하고 실행 전에 다시 비교한다.
5. 실제 push 전에 기존 origin.pushurl을 제거한다.
6. git remote get-url --push --all origin 결과가 component.repo와 일치하는지 확인한다.
7. 목적지가 다르면 설치 토큰을 요청하기 전에 중단한다.
8. 데이터 마이그레이션으로 기존 github-app 컴포넌트의 오래된 push 값도 제거한다.
9. 원래 PoC를 반영한 회귀 테스트를 추가한다.

> <b>최종 판단</b>  입력 → 권한 → 비동기 작업 → 기존 데이터 → 실제 push 직전까지 방어가 추가되었으므로, 보고한 공격 체인은 직접적으로 차단되었다. 수정 사항은 Weblate 2026.12의 Security fixes에 포함되었다.

1. 토큰·저장소·워크스페이스처럼 권한 경계가 분명한가?
2. 외부 시스템을 건드리지 않고도 로컬 테스트로 증명할 수 있는가?
3. 수정 여부를 회귀 테스트로 명확히 판단할 수 있는가?

> <b>선정 결론</b>  Weblate의 GitHub App 연동과 프로젝트 백업 복원은 같은 컴포넌트 설정을 서로 다른 경로로 처리한다. 따라서 정상 경로의 보안 규칙이 백업 경로에서도 동일하게 적용되는지 비교하기 좋은 타깃이었다.

## 취약점 분석 {#vulnerability-analysis}

### 1. 보안 불변조건 확인

먼저 GitHub App 백엔드가 정상적으로 지켜야 하는 규칙을 찾았다.

```py
manual_component_creation = False
component_clear_fields = ("push", "push_branch")
component_lock_fields = ("vcs", "repo", "push", "push_branch")
```

> GitHub App 토큰은 연동된 특정 저장소를 위해 발급된다. 따라서 사용자가 repo나 push 목적지만 다른 저장소로 바꿀 수 있어서는 안 된다.

### 2. 정상 경로와 백업 경로 비교

#### 정상 API 경로

1. 사용자가 컴포넌트 설정을 전송한다.
2. Component.clean()과 clean\_repo()가 실행된다.
3. component\_clear\_fields가 적용된다.
4. push와 push\_branch가 빈 값으로 정리된다.
5. 정리된 값만 데이터베이스에 저장된다.

#### 프로젝트 백업 복원 경로

1. 백업 ZIP에서 컴포넌트 JSON을 읽는다.
2. validate\_component\_object()가 필드 형식과 URL을 검사한다.
3. Component.clean()이나 clean\_repo()는 호출하지 않았다.
4. 원본 백업 딕셔너리를 복사했다.
5. bulk\_create()로 값을 그대로 저장했다.

> <b>Root cause</b>  형식 검증은 있었지만 GitHub App 통합의 보안 규칙은 적용되지 않았다. bulk\_create()는 일반적인 model clean/save 검증도 자동으로 실행하지 않는다.

### 3. 자격 증명과 실제 push 목적지 추적

백업에서 살아남은 push 값은 Git 설정과 자격 증명 선택 과정으로 이어졌다.

```txt
조작된 백업 JSON
    ↓
push / push_branch 정리 누락
    ↓
bulk_create()로 공격자 값 저장
    ↓
push URL이 origin.pushurl로 설정
    ↓
원본 저장소의 GitHub App 설치 토큰 사용
    ↓
다른 저장소를 향한 강제 push 명령 구성 가능
```

> 같은 [github.com](http://github.com/) 호스트라는 사실과 같은 저장소라는 사실은 다르다. 자격 증명은 host가 아니라 정확한 owner/repository와 묶여야 한다.

## 익스플로잇 {#exploit}

### 안전한 2단계 PoC

원격 저장소를 실제로 변경하지 않으면서 취약한 상태와 명령 구성을 각각 증명하도록 테스트를 분리했다.

#### PoC 1 · 금지된 필드가 복원 후 남는지 확인

정상 백업의 컴포넌트 JSON만 다음과 같이 수정했다.

```json
{
  "vcs": "github-app",
  "repo": "https://github.com/victim-org/source-repository",
  "push": "https://github.com/victim-org/sensitive-repository",
  "push_branch": "audit-target",
  "vcs_params": {
    "git_force_push": true
  }
}
```

1. 조작한 백업을 새로운 프로젝트로 복원한다.
2. 복원된 컴포넌트의 push와 push\_branch를 읽는다.
3. GitHub App 규칙대로 빈 값이어야 한다고 assertion을 건다.

```txt
AssertionError:
'https://github.com/victim-org/sensitive-repository' != ''
```

> 원격 동작을 실행하지 않아도 백업 복원 경로가 금지된 값을 저장한다는 사실을 직접 증명할 수 있었다.

#### PoC 2 · 인증과 push 명령 구성 확인

외부 효과는 mock 처리하고 취약점의 핵심 로직은 실제 코드 그대로 실행했다.

<b>Mock 처리한 부분</b>

- 실제 Git 프로세스 실행
- 토큰 발급 API와 네트워크 호출
- 실제 원격 저장소 설정
- 최종 pull request 생성

<b>실제 실행한 부분</b>

- 복원된 컴포넌트의 저장 값 확인
- <code>GithubAppRepository.get_credentials()</code>의 동일 호스트 자격 증명 선택
- <code>get_auth_environment()</code>의 Git 인증 헤더 구성
- <code>push()</code>의 원격 Git 명령 구성

```txt
git push --force origin main:audit-target
```

첫 테스트는 취약 버전에서 금지 필드가 남아 실패했고, 두 번째 테스트는 자격 증명 선택과 강제 push 명령 구성을 확인해 통과했다. 실제 <code>origin</code>의 런타임 URL, Git 객체 전송, 원격 저장소 변경은 PoC에서 관찰하지 않았다. <code>origin.pushurl</code>이 복원된 <code>push</code> 값으로 설정되는 관계는 별도로 운영 코드 <code>weblate/vcs/git.py:1715-1718</code>에서 확인했다.

### 재현 결과와 영향

두 PoC에서 확인한 결과는 다음과 같다.

- 백업 복원 후에도 <code>push</code>와 <code>push_branch</code>가 남았다.
- 같은 GitHub 호스트의 다른 저장소 경로에 원본 설치 자격 증명이 선택됐다.
- 인증 헤더를 포함한 <code>git push --force origin main:audit-target</code> 명령이 구성됐다.

실제 Git 명령과 원격 push는 실행하지 않았다. <code>origin.pushurl</code>이 복원된 <code>push</code> 값으로 설정되는 것은 운영 코드에서 따로 확인했다.

원격 저장소의 무결성 영향이 발생하려면 다음 조건도 필요하다.

1. 공격자에게 대상 워크스페이스의 <code>workspace.add_project</code> 권한이 있다.
2. GitHub App 설치가 원본과 대상 저장소를 모두 포함하고 대상 저장소에 쓰기 권한이 있다.
3. 컴포넌트 push가 발생하며 GitHub의 브랜치 정책이 이를 허용한다.

따라서 제보서에는 직접 확인한 명령 구성과 조건이 충족될 때 가능한 원격 영향을 구분해서 적었다.

## 제보 {#report}

### 기존 수정과의 차이

기존 공개 권고 GHSA-rg57-5c8r-3p43의 수정 범위를 먼저 확인했다.

- REST API serializer, 정리 마이그레이션, GitHub App 호스트 검사에는 수정이 적용됐다.
- 백업 복원 경로에는 같은 불변조건이 적용되지 않았다.
- 이번 보고서는 다른 호스트로 자격 증명이 유출되는 문제가 아니라, 같은 호스트의 다른 저장소 경로에 복원된 <code>push</code> 값이 사용되는 문제다.

기존 수정과 겹치지 않는 쓰기 경로라는 점을 제보서에 명시했다.

### 보고서 작성과 제출

보고서에는 다음 내용을 담았다.

- 영향 버전과 소스 커밋
- 공격에 필요한 워크스페이스 권한과 GitHub App 설치 조건
- 정상 API 경로와 백업 복원 경로의 검증 차이
- 두 단계의 로컬 PoC와 관찰 결과
- 직접 확인한 영향과 조건부 원격 영향
- 입력 검증, 저장 값 정리, 저장소 단위 권한 확인을 위한 수정 권고

<code>Component.clean()</code>과 <code>clean_repo()</code>에 해당하는 검증을 복원 전에 적용하고, 정리된 값을 저장하며, 토큰 사용 대상을 정확한 저장소 owner/path에 묶도록 제안했다. 2026-11-27 GitHub Private Vulnerability Report로 제출했다.

### 유지보수자 답변과 수정 확인

유지보수자는 PR #23172로 수정했다고 답했다. 2026-11-28 병합된 변경에서 다음을 확인했다.

- 백업 입력값에서 금지된 필드 정리
- GitHub App 설치와 복원 사용자 권한 확인
- 비동기 작업에서 승인된 저장소 재검증
- 실제 push 직전 목적지 확인
- 기존 데이터 정리와 회귀 테스트 추가

Private Advisory는 Closed로 전환됐고 Reporter 크레딧이 등록됐다. 공개 Advisory 또는 CVE 발급 여부는 아직 확인되지 않았다.

## 배운 점

이번에 Weblate를 분석하면서 취약점은 꼭 복잡한 코드에서만 나오는 것이 아니라는 점을 느꼈다. 정상 API 경로에서는 `push`와 `push_branch`가 잘 정리되고 있었지만, 같은 컴포넌트를 만드는 백업 복원 경로에서는 그 규칙이 빠져 있었다. 처음에는 각 기능을 따로 봤지만 두 경로를 나란히 비교하니 "여기서는 왜 같은 검증을 하지 않지?"라는 의문이 들었고, 그 부분이 실제 취약점으로 이어졌다.

가장 신경 쓴 부분은 실제 저장소에 피해를 주지 않으면서 어디까지 확실하게 증명할 수 있는지였다. 그래서 금지된 값이 복원 후에도 남는지 확인하는 과정과 인증된 강제 push 명령이 만들어지는 과정을 나눠서 검증했다. 실제 Git 명령이나 원격 push를 실행하지 않았기 때문에 직접 확인한 사실과 조건이 충족됐을 때 발생할 수 있는 영향을 구분해서 제보서에 적었다. 취약점을 찾는 것도 중요하지만, 내가 확인하지 않은 내용을 과장하지 않는 것도 그만큼 중요하다는 것을 배웠다.

보고서를 제출한 뒤 수정 PR이 병합되고 Reporter에 내 닉네임이 등록된 것을 봤을 때는 꽤 뿌듯했다. 단순히 이상한 동작을 발견한 것에서 끝난 것이 아니라, 내가 찾은 문제가 실제 코드 수정과 회귀 테스트로 이어졌다는 점이 가장 기억에 남았다.

이번 경험을 통해 정상 경로의 보안 규칙을 먼저 정리하고, 같은 데이터를 처리하는 다른 경로에서도 그 규칙이 똑같이 지켜지는지 비교하는 것이 중요하다는 것을 알게 되었다. 앞으로 오픈소스를 분석할 때도 API 하나만 보고 끝내지 않고 백업, import, 비동기 작업처럼 같은 데이터를 다루는 여러 경로를 함께 살펴볼 생각이다.

