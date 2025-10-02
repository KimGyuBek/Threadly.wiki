# 운영환경 모니터링

## 개요

Threadly 서비스는 Loki를 통한 로그 수집과 Prometheus를 통한 메트릭 수집을 구현하여 운영환경에서 포괄적인 모니터링을 제공합니다.

## 모니터링 구성요소

### 1. 로그 모니터링 (Loki + Promtail)
- **Loki**: 로그 수집 및 저장 서버
- **Promtail**: 로그 수집 에이전트
- **Grafana**: 로그 시각화 및 대시보드

### 2. 메트릭 모니터링 (Prometheus)
- **Prometheus**: 메트릭 수집 및 저장
- **Spring Boot Actuator**: 애플리케이션 메트릭 노출
- **Node Exporter**: 시스템 메트릭 수집
- **Pushgateway**: 배치 작업 메트릭 수집

## 아키텍처 다이어그램

### 전체 모니터링 아키텍처

```mermaid
graph TB
    subgraph "Application Layer"
        API["Spring Boot API<br/>:8080"]
        BATCH["Spring Batch<br/>:배치 작업"]
        POSTGRES["PostgreSQL<br/>:5432"]
        REDIS["Redis<br/>:6379"]
    end

    subgraph "Log Collection Layer"
        PROMTAIL["Promtail<br/>:9080"]
        LOKI["Loki<br/>:3100"]
    end

    subgraph "Metrics Collection Layer"
        PROMETHEUS["Prometheus<br/>:9090"]
        PUSHGATEWAY["Pushgateway<br/>:9091"]
        NODE_EXPORTER["Node Exporter<br/>:9100"]
    end

    subgraph "Visualization Layer"
        GRAFANA["Grafana<br/>:3000"]
    end

    subgraph "Log Files"
        APP_LOGS["/app/logs/services/app/blue/app.log<br/>/app/logs/services/app/green/app.log"]
        POSTGRES_LOGS["/app/logs/services/postgres/postgresql.log"]
        REDIS_LOGS["/app/logs/services/redis/redis.log"]
        SCRIPT_LOGS["/app/logs/scripts/blue-green-deploy.log<br/>/app/logs/scripts/clean-old-images.log"]
    end

    %% Log Flow
    API --> APP_LOGS
    POSTGRES --> POSTGRES_LOGS
    REDIS --> REDIS_LOGS
    APP_LOGS --> PROMTAIL
    POSTGRES_LOGS --> PROMTAIL
    REDIS_LOGS --> PROMTAIL
    SCRIPT_LOGS --> PROMTAIL
    PROMTAIL --> LOKI

    %% Metrics Flow
    API --"/actuator/prometheus"--> PROMETHEUS
    BATCH --"Pushgateway"--> PUSHGATEWAY
    PUSHGATEWAY --> PROMETHEUS
    NODE_EXPORTER --> PROMETHEUS

    %% Visualization
    LOKI --> GRAFANA
    PROMETHEUS --> GRAFANA

    style API fill:#e1f5fe
    style BATCH fill:#e1f5fe
    style LOKI fill:#fff3e0
    style PROMETHEUS fill:#fff3e0
    style GRAFANA fill:#f3e5f5
```

## 로그 수집 흐름 (Loki)

### Promtail 구성

#### Local 환경 (config_local.yml)
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: app-log
    static_configs:
      - targets: [localhost]
        labels:
          job: app
          __path__: /var/logs/app/app.log

  - job_name: postgres-log
    static_configs:
      - targets: [localhost]
        labels:
          job: postgresql
          __path__: /var/logs/postgres/postgresql.log

  - job_name: redis-log
    static_configs:
      - targets: [localhost]
        labels:
          job: redis
          __path__: /var/logs/redis/redis.log
```

#### 운영 환경 (config.yml)
```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: app-blue
    static_configs:
      - targets: [localhost]
        labels:
          job: app-blue
          __path__: /app/logs/services/app/blue/app.log

  - job_name: app-green
    static_configs:
      - targets: [localhost]
        labels:
          job: app-green
          __path__: /app/logs/services/app/green/app.log

  - job_name: deploy
    static_configs:
      - targets: [localhost]
        labels:
          job: deploy
          __path__: /app/logs/scripts/blue-green-deploy.log

  - job_name: clean-old-images
    static_configs:
      - targets: [localhost]
        labels:
          job: clean-old-images
          __path__: /app/logs/scripts/clean-old-images.log

  - job_name: postgres-log
    static_configs:
      - targets: [localhost]
        labels:
          job: postgresql
          __path__: /app/logs/services/postgres/postgresql.log

  - job_name: redis-log
    static_configs:
      - targets: [localhost]
        labels:
          job: redis
          __path__: /app/logs/services/redis/redis.log
```

### Loki 구성 (config.yml)

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

ingester:
  wal:
    enabled: true
    dir: /tmp/loki/wal
  lifecycler:
    ring:
      kvstore:
        store: inmemory
      replication_factor: 1
  chunk_idle_period: 5m
  max_chunk_age: 1h
  chunk_retain_period: 30s

schema_config:
  configs:
    - from: 2022-01-01
      store: boltdb-shipper
      object_store: filesystem
      schema: v11
      index:
        prefix: index_
        period: 24h

storage_config:
  boltdb_shipper:
    active_index_directory: /tmp/loki/index
    cache_location: /tmp/loki/boltdb-cache
    shared_store: filesystem
  filesystem:
    directory: /tmp/loki/chunks

limits_config:
  enforce_metric_name: false
  reject_old_samples: true
  reject_old_samples_max_age: 168h

table_manager:
  retention_deletes_enabled: true
  retention_period: 168h
```

### 로그 수집 흐름도

```mermaid
sequenceDiagram
    participant APP as Spring Boot App
    participant LOG as Log Files
    participant PROMTAIL as Promtail
    participant LOKI as Loki
    participant GRAFANA as Grafana

    APP->>LOG: 애플리케이션 로그 작성
    Note over LOG: /app/logs/services/app/blue/app.log<br/>/app/logs/services/app/green/app.log

    PROMTAIL->>LOG: 로그 파일 모니터링 (tail -f 방식)
    LOG->>PROMTAIL: 새로운 로그 라인 감지

    PROMTAIL->>PROMTAIL: 로그 라벨링 및 파싱
    Note over PROMTAIL: job, __path__ 라벨 추가

    PROMTAIL->>LOKI: HTTP POST /loki/api/v1/push
    Note over PROMTAIL,LOKI: JSON 형태로 로그 스트림 전송

    LOKI->>LOKI: 로그 인덱싱 및 저장
    Note over LOKI: BoltDB + FileSystem

    GRAFANA->>LOKI: LogQL 쿼리 실행
    LOKI->>GRAFANA: 로그 데이터 반환

    Note over GRAFANA: 로그 시각화 및 알림
```

## 메트릭 수집 흐름 (Prometheus)

### Spring Boot Actuator 설정

#### API 서비스 (application.yml)
```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - prometheus
          - health
          - info
  endpoint:
    health:
      show-details: always
```

#### 배치 서비스 (application-metrics.yml)
```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,metrics,prometheus"
      base-path: "/actuator"
  endpoint:
    prometheus:
      enabled: true
  metrics:
    enable:
      spring.batch: true
      jvm: true
      system: true
      executor: true
      hikaricp: true
    export:
      prometheus:
        enabled: true
        pushgateway:
          enabled: true
          base-url: ${prometheus.pushgateway.url:http://localhost:9091}
          job: ${prometheus.job.name:pushgateway}
          push-rate: 2s
          push-on-shutdown: true
    tags:
      application: threadly-batch
      environment: ${spring.profiles.active:dev}
```

### Prometheus 구성

#### Local 환경 (prometheus-local.yml)
```yaml
global:
  scrape_interval: 5s
  evaluation_interval: 5s

scrape_configs:
  - job_name: 'threadly'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: [ 'host.docker.internal:8080' ]

  - job_name: 'cadvisor'
    static_configs:
      - targets: [ 'host.docker.internal:8081' ]

  - job_name: 'pushgateway'
    honor_labels: true
    static_configs:
      - targets: [ 'pushgateway:9091' ]
```

#### 운영 환경 (prometheus.prod.yml)
```yaml
scrape_configs:
  - job_name: 'threadly'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s
    scheme: https
    static_configs:
      - targets: [ 'api.threadly.kr' ]

  - job_name: notification
    metrics_path: /actuator/prometheus
    static_configs:
      - targets:
          - notification-blue:8081
          - notification-green:8081

  - job_name: 'node'
    static_configs:
      - targets: [ 'node-exporter:9100']
```

### 메트릭 수집 흐름도

```mermaid
sequenceDiagram
    participant API as Spring Boot API
    participant BATCH as Spring Batch
    participant ACTUATOR as Actuator Endpoint
    participant PUSHGATEWAY as Pushgateway
    participant PROMETHEUS as Prometheus
    participant NODE as Node Exporter
    participant GRAFANA as Grafana

    Note over API,BATCH: 애플리케이션 메트릭 생성
    API->>ACTUATOR: Micrometer 메트릭 수집
    ACTUATOR->>ACTUATOR: /actuator/prometheus 엔드포인트 노출

    BATCH->>PUSHGATEWAY: 배치 메트릭 Push (2초 간격)
    Note over BATCH,PUSHGATEWAY: Spring Batch 메트릭<br/>JVM 메트릭<br/>시스템 메트릭

    NODE->>NODE: 시스템 메트릭 수집
    Note over NODE: CPU, Memory, Disk, Network

    PROMETHEUS->>ACTUATOR: HTTP GET /actuator/prometheus (5초 간격)
    ACTUATOR->>PROMETHEUS: Prometheus 형태 메트릭 반환

    PROMETHEUS->>PUSHGATEWAY: HTTP GET /metrics
    PUSHGATEWAY->>PROMETHEUS: 배치 메트릭 반환

    PROMETHEUS->>NODE: HTTP GET :9100/metrics
    NODE->>PROMETHEUS: 시스템 메트릭 반환

    PROMETHEUS->>PROMETHEUS: 메트릭 저장 (TSDB)
    Note over PROMETHEUS: 2일 보존 정책

    GRAFANA->>PROMETHEUS: PromQL 쿼리 실행
    PROMETHEUS->>GRAFANA: 메트릭 데이터 반환

    Note over GRAFANA: 메트릭 시각화 및 알림
```

## Docker Compose 구성

### Local 환경
```yaml
services:
  loki:
    image: grafana/loki:2.9.0
    container_name: loki
    ports:
      - "3100:3100"
    volumes:
      - ./infra/loki-stack/loki/config.yml:/etc/loki/config.yml

  promtail:
    image: grafana/promtail:2.9.0
    container_name: promtail
    volumes:
      - ./logs:/var/logs
      - ./infra/loki-stack/promtail/config_local.yml:/etc/promtail/config.yml

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./infra/config/prometheus-local.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:10.0.3
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_PASSWORD=admin
```

### 운영 환경
```yaml
services:
  loki:
    image: grafana/loki:2.9.0
    container_name: loki
    mem_limit: 512m
    cpus: 0.4
    restart: unless-stopped

  promtail:
    image: grafana/promtail:2.9.0
    container_name: promtail
    volumes:
      - /home/ubuntu/threadly/logs:/app/logs
      - /home/ubuntu/threadly/infra/loki-stack/promtail/config.yml:/etc/promtail/config.yml:ro
    mem_limit: 128m
    cpus: 0.1
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    command: [
      "--config.file=/etc/prometheus/prometheus.yml",
      "--storage.tsdb.retention.time=2d"
    ]
    mem_limit: 450m
    cpus: 0.4
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    pid: "host"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    mem_limit: 64m
    cpus: 0.1
    restart: unless-stopped

  grafana:
    image: grafana/grafana:10.0.3
    container_name: grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin
    mem_limit: 256m
    cpus: 0.2
    restart: unless-stopped
```

## 수집되는 메트릭 유형

### 1. 애플리케이션 메트릭
- **HTTP 요청 메트릭**: 요청 수, 응답 시간, 상태 코드
- **JVM 메트릭**: 힙 메모리, GC, 스레드 수
- **데이터베이스 연결 풀**: HikariCP 메트릭
- **Spring Boot 메트릭**: 액추에이터 기본 메트릭

### 2. 배치 작업 메트릭
- **Spring Batch 메트릭**: 작업 실행 시간, 성공/실패율
- **Pushgateway를 통한 수집**: 2초 간격으로 push
- **작업 완료 시 메트릭 전송**: push-on-shutdown 설정

### 3. 시스템 메트릭
- **CPU 사용률**: Node Exporter 수집
- **메모리 사용률**: 시스템 메모리 정보
- **디스크 I/O**: 디스크 사용량 및 I/O 성능
- **네트워크**: 네트워크 인터페이스 통계

### 4. 로그 유형
- **애플리케이션 로그**: Blue/Green 배포 환경별 분리
- **데이터베이스 로그**: PostgreSQL 로그
- **캐시 로그**: Redis 로그
- **배포 스크립트 로그**: 배포 및 이미지 정리 스크립트

## 데이터 보존 정책

### Prometheus
- **보존 기간**: 2일 (`--storage.tsdb.retention.time=2d`)
- **스크래핑 간격**: 5초

### Loki
- **보존 기간**: 168시간 (7일)
- **오래된 샘플 거부**: 168시간 초과 시 거부

## 리소스 할당 (운영환경)

| 서비스 | 메모리 제한 | CPU 제한 |
|--------|-------------|----------|
| Loki | 512MB | 0.4 CPU |
| Promtail | 128MB | 0.1 CPU |
| Prometheus | 450MB | 0.4 CPU |
| Grafana | 256MB | 0.2 CPU |
| Node Exporter | 64MB | 0.1 CPU |

## 모니터링 대시보드 접근

- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090
- **Loki**: http://localhost:3100

## 주요 특징

1. **Blue/Green 배포 지원**: 각 배포 환경별 로그 분리 수집
2. **배치 작업 모니터링**: Pushgateway를 통한 배치 메트릭 수집
3. **시스템 리소스 모니터링**: Node Exporter 통합
4. **로그 중앙화**: 모든 서비스 로그 통합 수집
5. **리소스 최적화**: 운영 환경에서 메모리/CPU 제한 설정