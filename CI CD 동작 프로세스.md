# CI/CD 구조

---

## 전체 흐름

![ci/cd](images/ci_cd.png)

---

## CI 전체 프로세스

> - threadly-service: [ci.yml](https://github.com/KimGyuBek/threadly-service/blob/master/.github/workflows/ci.yml)
> - notification-service: [ci.yml](https://github.com/KimGyuBek/notification-service/blob/master/.github/workflows/ci.yml)

### 트리거

> `develop`, `master` 브랜치로의 PR이 생성된 경우 실행된다.

### 단계

1. 체크아웃: github 레포 코드를 워크플로우 실행환경으로 가져온다.
2. JDK 설치: 자바 빌드환경 설치 및 세팅
3. Gradle 세팅 및 캐싱: 빌드 속도 최적화를 위해 환경을 초기화하고 캐싱 적용.
4. Docker Compose 실행: 테스트에 필요한 DB, Redis 등의 인프라를 실행한다.
5. 테스트 실행: 전체 테스트를 수행한다.
6. 테스트 레포트 업로드: 테스트 결과 레포트를 워크 플로우 이후에도 확인할 수 있도록 Artifact로 업로드한다.
7. Docker compose 종료

### 상세 문서: [CI 파이프라인 구축](CI-파이프라인-구축)

---

## CD 전체 프로세스

> - threadly-service: [cd.yml](https://github.com/KimGyuBek/threadly-service/blob/master/.github/workflows/cd.yml)
> - notification-service: [cd.yml](https://github.com/KimGyuBek/notification-service/blob/master/.github/workflows/cd.yml)

### 트리거

> `master` 브랜치로 push 되었을 경우 실행된다.

### 단계

#### 1. job: build

1. 체크아웃: github 레포 코드를 워크플로우 실행환경으로 가져온다.
2. `build-deploy,sh` 실행해서 태그를 생성한다.
3. Docker 이미지 빌드
4. Docker 로그인 후 이미지 push
5. docker-compose 파일 등 배포 리소스 준비
6. 리소스를 Artifact로 업로드

#### 2. job: deploy

1. build job에서 Artifact 다운로드
2. 환경 변수 파일 생성 및 환경 변수 설정
3. SCP로 EC2에 리소스 전송
4. EC2에 리소스 전송 및 배포 실행

### 상세 문서: [CD 파이프라인 구축](CD-파이프라인-구축)

---

## Workflow 알림

- CI, CD 워크플로우 완료시 Slack으로 성공/실패 알림을 전송한다.
- 알림 내용: 워크플로우 이름, 실행상태, 실행 링크

### 상세 문서: [Git Workflow Slack 알림](Slack-알림-파이프라인-구축)


---

## 관련 문서
- [CI 파이프라인 구축](CI-파이프라인-구축)
- [CD 파이프라인 구축](CD-파이프라인-구축)
- [Slack 기반 Github Action 알림 파이프라인 구축](Slack-알림-파이프라인-구축)
- [배포 스크립트 가이드](배포-스크립트-가이드)
