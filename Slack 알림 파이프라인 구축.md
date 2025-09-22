# Slack 기반 GitHub Action 알림 파이프라인 구축

## 개요

> **Slack Webhook**을 활용한 완전 자동화된 알림 시스템을 구축하여 Git Action Workflow관련 **신속한 이슈 대응**을 지원한다. CI/CD
> 워크플로우의 성공 및 실패, PR 생성 알림 기능을 제공한다.

--- 

## Slack 알림 파이프라인 흐름

```
┌─────────────────────────────────────────────────────────────────┐
│                    GitHub Events Trigger                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐   ┌──────────────┐   ┌────────────────┐       │
│  │ PR Created   │   │ CI Success   │   │   CD Success   │       │
│  ├──────────────┤   ├──────────────┤   ├────────────────┤       │
│  │ notify-on-pr │   │ notify-on-   │   │  notify-on-    │       │
│  │              │   │ success      │   │  success       │       │
│  └──────┬───────┘   └──────┬───────┘   └──────┬─────────┘       │
│         │                  │                  │                 │
│         ▼                  ▼                  ▼                 │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │              Slack Webhook API                             │ │
│  │         SLACK_CICD_FAIL_WEBHOOK_URL                        │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                   │                             │
└───────────────────────────────────┼─────────────────────────────┘
                                    ▼
                        ┌─────────────────────────┐
                        │    Slack Channel        │
                        ├─────────────────────────┤
                        │  #development-alerts    │
                        │                         │
                        │  - PR 생성 알림           │
                        │  - 성공 알림              │
                        │  - 실패 알림              │
                        └─────────────────────────┘
```

---

## 알림 워크 플로우 상세 분석

## 1. `CI`, `CD` Workflow 알림
> - [`notify-on-success.yml`](https://github.com/KimGyuBek/threadly-service/blob/master/.github/workflows/notify-on-success.yml)
> - [`notify-on-failure.yml`](https://github.com/KimGyuBek/threadly-service/blob/master/.github/workflows/notify-on-failure.yml)
 
### 트리거 조건

```yaml
on:
  workflow_run:
    workflows: [ "CI", "CD" ]
    types:
      - completed
```

`CI`, `CD` 등 워크 플로우 완료 시 실행된다.

### 1. 성공 알림 (`notify-on-success.yml`)

**조건부 실행**

```yaml
jobs:
  notify:
    if: ${{ github.event.workflow_run.conclusion == 'success'}}
```

- `conclusion == 'success'`: **성공 시에만** 알림 발송
- **실패/취소 시 실행 안함**: 노이즈 방지

**메시지 구성 및 전송**

```bash
WORKFLOW_NAME="${{ github.event.workflow_run.name }}"
WORKFLOW_URL="${{ github.event.workflow_run.html_url }}"

#message body 생성
message="✅ 워크플로우 \"$WORKFLOW_NAME\" 이(가) 성공했습니다.
🔗 <$WORKFLOW_URL|성공 내역 보러가기>"

json=$(jq -nc --arg msg "$message" '{ text: $msg }')

curl -X POST -H 'Content-type: application/json' \
  --data "$json" \
  "$SLACK_WEBHOOK_URL"
```

**성공 메세지:**

- 동적 워크플로우명: CI/CD 등 Workflow명 구분하여 표시
- 결과 링크: GitHub 결과 페이지로 바로 이동
 
예시:
```
✅ 워크플로우 "CI" 이(가) 성공했습니다.
🔗 성공 내역 보러가기
```



### 2. 실패 알림 (`notify-on-failure.yml`)

**조건부 실행**

```yaml
jobs:
  notify:
    if: ${{ github.event.workflow_run.conclusion == 'failure'}}
```
- `conclusion == 'failure'`: **실패 시에만** 알림 발송

**실패 메시지**

```bash
message="⚠️ 워크플로우 \"$WORKFLOW_NAME\" 이(가) 실패했습니다.
🔗 <$WORKFLOW_URL|실패 내역 보러가기>"
```

- **동적 워크플로우명**: CI/CD 등 Workflow명 구분하여 표시
- **결과 링크**: GitHub 결과 페이지로 바로 이동

예시:
```
⚠️ 워크플로우 "CD" 이(가) 실패했습니다.
🔗 실패 내역 보러가기
```

## 2. Pull Request 알림 (`notify-on-pr.yml`)

> 상세 문서:[`notify-on-pr.yml`](https://github.com/KimGyuBek/threadly-service/blob/master/.github/workflows/notify-on-pr.yml)

### 트리거

```yaml
on:
  pull_request:
    types: [ opened, reopened ]
```
- `opened`: 새로운 PR이 생성될 때 실행된다.
- `reopened`: 닫혔던 PR이 다시 열릴 때 실행된다.

### 알림 메세지

```bash
#PR 정보 추출
PR_TITLE="${{ github.event.pull_request.title }}"
PR_URL="${{ github.event.pull_request.html_url }}"
PR_AUTHOR="${{ github.event.pull_request.user.login }}"

#메세지 body
message="📌 *새 Pull Request 알림!*
*작성자:* $PR_AUTHOR
*제목:* $PR_TITLE
🔗 <$PR_URL|PR 바로 가기>"
```
- **PR 타이틀**: PR 타이틀을 동적으로 메세지 바디에 적용
- **PR 작성자**: PR 작성자를 동적으로 바디에 적용
- **PR 링크**: GitHub PR 페이지로 바로 이동

예시:
```
📌 새 Pull Request 알림!
작성자: gimgyubaeg
제목: Add user authentication feature
🔗 PR 바로 가기
```

--- 

## 기술적 구현 세부사항

### 1. Slack Webhook 통합

#### Webhook URL 보안 관리

```yaml
env:
  SLACK_WEBHOOK_URL: ${{ secrets.SLACK_CICD_FAIL_WEBHOOK_URL }}
```

**보안 특징**:

- **GitHub Secrets**: 민감한 Webhook URL 암호화 저장
- **환경변수 주입**: 런타임에만 URL 노출
- **공통 Webhook**: 모든 알림이 동일한 채널로 전송

#### JSON 타입 메시지 생성

```bash
json=$(jq -nc --arg msg "$message" '{ text: $msg }')
```

### 2. HTTP 요청 처리

#### cURL 기반 전송

```bash
curl -X POST -H 'Content-type: application/json' \
  --data "$json" \
  "$SLACK_WEBHOOK_URL"
```