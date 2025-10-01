# Systemd 서비스 설정

---

## 개요
> EC2 운영 서버에서 Threadly 서비스를 `systemd` 서비스로 관리한다.
> 
> 서버 재부팅에도 자동 실행한다.

---

## 구성 및 실행 순서
### 구성
- `db.service`
    - PostgreSQL
    - MongoDB
    - Redis
- `kafka.service`
    - Kafka
- `threadly-service.service`
    - 메인 서비스
- `notification-service.service`
    - 알림 서비스

### 실행 순서
![systemd_sequence_flow](images/systemd_sequence_flow.png)

---

##  서비스 파일

### 1. db.service
```shell
[Unit]
Description=Database Docker Compose Service  
Requires=docker.service # docker.service가 반드시 실행되어야 함
After=docker.service # docker.service 실행 직후 실행

[Service]
Type=simple
RemainAfterExit=yes                           # 프로세스 종료 후에도 활성화 상태 유지
WorkingDirectory=/home/ubuntu/threadly/infra/db
ExecStart=/bin/bash -c "/usr/bin/docker compose up -d"   # docker compose up 실행
Restart=always # 프로세스 종료 시 항상 재시작                                 
RestartSec=5 # 실패 시 5초 후 재시작
TimeoutStartSec=0 # 서비스 실행 무제한 대기

[Install]
WantedBy=multi-user.target
```
### 2. kafka.service
```shell
[Unit]
Description=Kafka Docker Compose Service    # kafka 서비스 설명
Requires=docker.service # docker.service가 반드시 실행되어야 함
After=docker.service # docker.service 실행 직후 실행

[Service]
Type=simple
RemainAfterExit=yes
WorkingDirectory=/home/ubuntu/threadly/infra/kafka
ExecStart=/bin/bash -c "/usr/bin/docker compose up -d"   # kafka docker compose up 실행
Restart=always # 프로세스 종료 시 항상 재시작                                 
RestartSec=5 # 실패 시 5초 후 재시작
TimeoutStartSec=0 # 서비스 실행 무제한 대기

[Install]
WantedBy=multi-user.target
```
### 3. threadly-service.service
```shell
[Unit]
Description=Threadly service Docker Compose Service
Requires=docker.service # docker.service가 반드시 실행되어야함
After=docker.service db.service kafka.service   # docker, DB, Kafka가 먼저 실행된 뒤 실행

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/threadly/infra/scripts

# Postgres 준비 체크 (pg_isready로 대기)
ExecStartPre=/bin/bash -c 'until docker exec postgresql pg_isready; do sleep 1; done'
# Kafka 준비 체크 (포트 확인)
ExecStartPre=/bin/bash -c 'until nc -z localhost 9092; do sleep 1; done'

# Threadly 애플리케이션 시작 스크립트
ExecStart=/bin/bash /home/ubuntu/threadly/infra/scripts/start-threadly.sh

Restart=on-failure    # 실패 시에만 재시작
RestartSec=5 # 실패 시 5초 후 재시작
TimeoutStartSec=0 # 서비스 실행 무제한 대기

[Install]
WantedBy=multi-user.target
```
### 4. notification-service.service
```shell
[Unit]
Description=Notification service Docker Compose Service  
Requires=docker.service  # docker.service가 반드시 실행되어야함
After=docker.service db.service kafka.service            # docker, db, kafka 이후 실행

[Service]
Type=simple
WorkingDirectory=/home/ubuntu/threadly/infra/scripts

# kafka 준비 체크
ExecStartPre=/bin/bash -c 'until nc -z localhost 9092; do sleep 1; done'
# mongo 준비 체크
ExecStartPre=/bin/bash -c 'until nc -z localhost 27017; do sleep 1; done'

# 실제 알림 서비스 실행
ExecStart=/bin/bash /home/ubuntu/threadly/infra/scripts/start-notification.sh

Restart=on-failure    # 실패 시에만 재시작
RestartSec=5 # 실패 시 5초 후 재시작
TimeoutStartSec=0 # 서비스 실행 무제한 대기

[Install]
WantedBy=multi-user.target
```


---

## 관련 명령어

#### 서비스 실행
```shell
# 서비스 파일 변경 후 적용
sudo systemctl daemon-reload

# 서비스 재시작
sudo systemctl restart <*.service>

# 서비스 강제 중지
sudo systemctl stop <*.service>

# 서비스 시작
sudo systemctl start <*.service>

# 서비스 자동 실행 해제
sudo systemctl disable <*.service>
```
### 서비스 등록
```shell
# 부팅 시 자동 실행 등록
sudo systemctl enable <*.service>

# [Install] 섹션 수정 or 서비스 파일 이름/경로 변경 시
sudo systemctl reenable <*.service>
```

### 상태 확인
```shell
# 서비스 상태 확인
sudo systemctl status  <*.service>

#실행 여부만 확인
sudo sytsemctl is-active <*.service> 
```

### 로그 확인
```shell
# 실시간 로그 확인
sudo journalctl -u <*.service> -f
```

---

## 고려사항
### 1. 서비스 실행 순서
- `Requires`, `After` 설정을 잘 못하면 서비스가 정상적으로 실행되지 않음. 
- 예. `threadly-service`는 `db.service`, `kafka.service` 실행 후 실행되어야함

### 2. 재시작 정책
- `Restart=always`는 컨테이너가 죽어도 계속 재시작한다.(**장애 발생 시 무한 루프 주의**)
- `Restart=on-failure`는 실패했을때만 재시작한다. (일반적인 애플리케이션 서비스에 권장)

### 3. Systemd 의존성 설정
- `Requires=`
  - 해당 서비스가 반드시 실행되어야함을 의미한다.
  - 예) `Requires=docker.service`: Docker가 반드시 실행중이어야 내 해당 서비스도 실행 가능, Docker가 중단되면 해당 서비스도 같이 중단된다.
- `After=`
  - 단순히 실행 순서만 보장한다.
  - 예) `After=docker.service`: Docker가 먼저 실행된 후 해당 서비스 실행. Docker가 죽더라도 해당 서비스는 계속 유지된다.
- `Requires` + `After` 조합: **필수 의존** + **실행 순서 보장**을 동시에 충족한다.
  - 없으면 죽는 서비스: `Requries` + `After`
  - 순서만 필요한 경우: `After` 단독

---

## 관련 문서
