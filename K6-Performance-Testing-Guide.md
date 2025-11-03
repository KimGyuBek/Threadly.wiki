# K6 성능 테스트 가이드 - Threadly 프로젝트

> 💡 **이 문서는 Threadly 프로젝트에서 실제로 사용하는 K6 테스트 중심으로 작성되었습니다.**
> 더 상세한 이론과 고급 시나리오는 [K6-Performance-Testing-Guide-Full.md](./K6-Performance-Testing-Guide-Full.md)를 참고하세요.

---

## 목차
- [1. K6란?](#1-k6란)
- [2. 통합 테스트 vs K6](#2-통합-테스트-vs-k6)
- [3. Threadly에서 실제 사용 중인 테스트](#3-threadly에서-실제-사용-중인-테스트)
- [4. 실행 방법](#4-실행-방법)
- [5. 결과 해석](#5-결과-해석)
- [6. 참고 자료](#6-참고-자료)

---

## 1. K6란?

K6는 Grafana Labs에서 개발한 성능 테스트 도구입니다. JavaScript로 테스트 시나리오를 작성하고, 실제 사용자처럼 동시 다발적으로 API를 호출하여 시스템의 성능과 안정성을 측정합니다.

### 왜 K6를 사용하나?

- **개발자 친화적**: JavaScript로 작성 (러닝 커브 낮음)
- **정확한 측정**: P95, P99 같은 상세한 성능 지표 제공
- **실전 검증**: 실제 운영 환경과 유사한 부하 상황 시뮬레이션
- **빠른 피드백**: 몇 분 안에 성능 문제 발견 가능

---

## 2. 통합 테스트 vs K6

### 차이점 비교

| 구분 | 기존 통합 테스트 (JUnit) | K6 성능 테스트 |
|------|-------------------------|---------------|
| **목적** | 기능 정확성 검증 | 성능, 확장성, 안정성 검증 |
| **실행 방식** | 단일 요청/응답 | 동시 다중 사용자 시뮬레이션 |
| **측정 항목** | Success/Fail | 응답시간, TPS, 에러율, P95/P99 |
| **테스트 데이터** | Mock/Fixture 기반 | 실제 환경 데이터 |
| **실행 빈도** | 매 커밋마다 | 배포 전, 주기적으로 |

### 상호 보완 관계

**통합 테스트 (JUnit)**
```java
@Test
public void createPost_shouldCreatedContent_whenCreatePostWithValidInput() {
    // 1개 요청의 정확성 검증
    String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);
    CommonResponse<CreatePostApiResponse> response = sendCreatePostRequest(
        accessToken, "content", List.of(), status().isCreated());
    assertThat(response.getData().content()).isEqualTo(content);
}
```
✅ **검증**: "게시글 생성 기능이 올바르게 동작하는가?"

**K6 성능 테스트**
```javascript
export default function() {
    // 100명이 동시에 요청할 때 시스템이 버티는가?
    let response = http.post(`${BASE_URL}/api/posts`, payload, {
        headers: { 'Authorization': `Bearer ${token}` }
    });
    check(response, {
        'status is 201': (r) => r.status === 201,
        'response time < 500ms': (r) => r.timings.duration < 500,
    });
}
```
✅ **검증**: "100명이 동시에 게시글을 작성할 때 성능은?"

---

## 3. Threadly에서 실제 사용 중인 테스트

Threadly 프로젝트에서는 다음 3가지 K6 테스트 시나리오를 사용합니다.

### 3.1 Troubleshooting Test (트러블슈팅 검증)

**목적**: 장애 상황에서 시스템 동작 검증

**사용 사례**: [알림 발행 실패 시 전체 트랜잭션 롤백 트러블슈팅](./알림%20발행%20실패%20시%20전체%20트랜잭션%20롤백%20트러블%20슈팅.md)

**테스트 파일**:
- `threadly-service/load-test/sync-async/sync-test.js` - 동기 방식 테스트
- `threadly-service/load-test/sync-async/async-test.js` - 비동기 방식 테스트

**측정 항목**:
- 비즈니스 로직 성공률
- 트랜잭션 롤백률
- 응답시간 (P95, P99)
- HTTP 에러율

**실행 예시**:
```bash
# Kafka를 다운시킨 상태에서 실행
docker-compose stop kafka

# 동기 방식 테스트 (3분)
k6 run threadly-service/load-test/sync-async/sync-test.js

# 비동기 방식 테스트 (3분)
k6 run threadly-service/load-test/sync-async/async-test.js
```

**결과 예시**:

| 메트릭 | 동기 방식 | 비동기 방식 | 개선 효과 |
|--------|----------|------------|----------|
| 비즈니스 로직 성공률 | 0% | 100% | **100%p 개선** |
| 트랜잭션 롤백률 | 100% | 0% | **100%p 개선** |
| P95 응답시간 | 40ms | 31ms | 22% 개선 |
| P99 응답시간 | 94ms | 36ms | **62% 개선** |
| HTTP 에러율 | 49.85% | 0% | **49.85%p 개선** |

**활용**:
- 아키텍처 변경 전후 성능 비교
- 장애 대응 전략 검증
- 트러블슈팅 문서 근거 자료

---

### 3.2 기타 참고용 테스트

프로젝트에는 다음 테스트들도 포함되어 있습니다. 필요시 참고하세요.

#### Comprehensive Load Test
**파일**: `threadly-service/load-test/comprehensive-load-test.js`

**목적**: 전체 시스템 종합 부하 테스트

**시나리오**:
- Active Users (15명): 게시글 생성, 활발한 상호작용
- Casual Users (25명): 주로 조회, 가벼운 상호작용
- Heavy Users (10명): 대량 소셜 활동

**실행**:
```bash
k6 run threadly-service/load-test/comprehensive-load-test.js
```

#### Social Interactions Test
**파일**: `threadly-service/load-test/social-interactions-test.js`

**목적**: 소셜 기능 중심 부하 테스트

**시나리오**:
- Content Creators: 게시글 생성 중심
- Active Engagers: 좋아요, 댓글 등 상호작용 중심
- Social Browsers: 피드 탐색 중심

**실행**:
```bash
k6 run threadly-service/load-test/social-interactions-test.js
```

---

## 4. 실행 방법

### 4.1 K6 설치

**macOS (Homebrew)**:
```bash
brew install k6
```

**Linux**:
```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

**Windows (Chocolatey)**:
```bash
choco install k6
```

**Docker**:
```bash
docker pull grafana/k6:latest
```

### 4.2 환경 변수 설정

테스트 전에 필요한 환경 변수를 설정합니다.

```bash
export BASE_URL=http://localhost:8080
export TEST_EMAIL=test@threadly.com
export TEST_PASSWORD=1234
```

또는 실행 시 직접 전달:
```bash
k6 run -e BASE_URL=http://localhost:8080 \
       -e TEST_EMAIL=test@threadly.com \
       -e TEST_PASSWORD=1234 \
       sync-test.js
```

### 4.3 테스트 실행

**기본 실행**:
```bash
k6 run sync-test.js
```

**결과를 JSON으로 저장**:
```bash
k6 run --out json=results.json sync-test.js
```

**VU(Virtual Users) 수 조정**:
```bash
k6 run --vus 20 --duration 5m sync-test.js
```

**Docker로 실행**:
```bash
docker run --rm -i \
  -v $(pwd):/scripts \
  -e BASE_URL=http://host.docker.internal:8080 \
  grafana/k6:latest run /scripts/sync-test.js
```

---

## 5. 결과 해석

### 5.1 핵심 메트릭

K6는 테스트 종료 후 다음과 같은 메트릭을 출력합니다.

```
✓ http_req_duration..............: avg=26ms  min=10ms med=25ms max=150ms p(90)=35ms p(95)=40ms p(99)=94ms
✓ http_req_failed................: 49.85%
✓ http_reqs......................: 3430 (19.0/s)
✓ iterations.....................: 572  (9.48/s)
✓ vus............................: 10
```

#### 주요 메트릭 설명

| 메트릭 | 설명 | 좋은 값 | 나쁜 값 |
|--------|------|---------|---------|
| **http_req_duration** | 요청 응답 시간 | P95 < 500ms | P95 > 1000ms |
| **p(95)** | 95%의 요청이 이 시간 이내 | < 500ms | > 1000ms |
| **p(99)** | 99%의 요청이 이 시간 이내 | < 1000ms | > 2000ms |
| **http_req_failed** | 실패한 요청 비율 | < 1% | > 5% |
| **http_reqs** | 초당 처리 요청 수 (TPS) | 높을수록 좋음 | 목표치 미달 |
| **iterations** | 초당 시나리오 반복 횟수 | 안정적 | 급격히 감소 |

### 5.2 P95, P99가 뭔가요?

**Percentile (백분위수)**: 전체 요청 중 X%가 해당 시간 이내에 완료되었다는 의미

**예시**:
- P95 = 40ms → 100개 요청 중 95개가 40ms 이내에 응답
- P99 = 94ms → 100개 요청 중 99개가 94ms 이내에 응답

**왜 평균(avg)이 아닌 P95, P99를 보나?**
- 평균은 **이상치(outlier)에 민감**함
- 예: 대부분 20ms, 1개만 1000ms → 평균 30ms (실제 사용자 체감과 다름)
- P95, P99는 **실제 사용자 경험**을 더 잘 반영

### 5.3 언제 문제라고 판단하나?

#### 🔴 즉시 조치 필요

```
http_req_failed: 10% 이상        → 시스템 장애 의심
http_req_duration p(95): > 2초   → 사용자 체감 저하
http_req_duration p(99): > 5초   → 일부 사용자 타임아웃
```

#### 🟡 개선 검토 필요

```
http_req_failed: 5~10%           → 부분적 장애 또는 부하 초과
http_req_duration p(95): 1~2초   → 성능 개선 필요
http_req_duration p(99): 2~5초   → 최악의 경우 개선 필요
```

#### 🟢 정상

```
http_req_failed: < 1%            → 안정적
http_req_duration p(95): < 500ms → 쾌적한 사용자 경험
http_req_duration p(99): < 1초   → 거의 모든 사용자가 빠른 응답 체감
```

### 5.4 실제 트러블슈팅 사례

**상황**: Kafka 장애 시 동기 vs 비동기 방식 비교

**동기 방식 결과**:
```json
{
  "business_logic_success_rate": 0,        // 0% 성공
  "kafka_failure_rate": 1,                 // 100% Kafka 실패
  "estimated_rollback_rate": 1,            // 100% 롤백
  "http_error_rate": 0.4985,               // 49.85% HTTP 에러
  "worker_failure_rate_percent": 100       // 100% 워커 실패
}
```
**문제**: Kafka 장애로 **핵심 기능(좋아요)까지 중단**

**비동기 방식 결과**:
```json
{
  "business_logic_success_rate": 1,        // 100% 성공
  "core_feature_availability": 1,          // 100% 핵심 기능 가용
  "event_publishing_failure_rate": 0,      // 0% 이벤트 발행 실패
  "http_error_rate": 0,                    // 0% HTTP 에러
  "worker_failure_rate_percent": 0         // 0% 워커 실패
}
```
**해결**: Kafka 장애와 **핵심 기능 완전 격리**

**결론**: 비동기 방식으로 전환 → 안정성 100% 개선

---

## 6. 참고 자료

### Threadly 관련 문서
- [알림 발행 실패 시 전체 트랜잭션 롤백 트러블 슈팅](./알림%20발행%20실패%20시%20전체%20트랜잭션%20롤백%20트러블%20슈팅.md)
- [K6 Performance Testing Guide - Full Version](./K6-Performance-Testing-Guide-Full.md) (상세 가이드)

### 공식 문서
- [K6 공식 문서](https://k6.io/docs/)
- [K6 메트릭 가이드](https://k6.io/docs/using-k6/metrics/)
- [K6 시나리오 작성법](https://k6.io/docs/using-k6/scenarios/)

### K6 테스트 예제
- [Grafana K6 Examples](https://github.com/grafana/k6-example-scripts)

---

## 요약

### Threadly K6 테스트 전략

| 테스트 유형 | 목적 | 파일 | 실행 시간 | 사용 시점 |
|------------|------|------|-----------|----------|
| **Troubleshooting** | 장애 대응 검증 | sync-test.js<br>async-test.js | 6분 | 아키텍처 변경 전후 |
| **Comprehensive** | 종합 부하 테스트 | comprehensive-load-test.js | 5분 | 배포 전 검증 |
| **Social** | 소셜 기능 부하 | social-interactions-test.js | 4분 | 기능 개선 후 |

### 핵심 체크리스트

- [ ] 테스트 목적이 명확한가?
- [ ] 환경 변수가 올바르게 설정되었는가?
- [ ] 테스트 결과의 P95, P99가 목표치 이내인가?
- [ ] HTTP 에러율이 1% 미만인가?
- [ ] 테스트 중 시스템 리소스(CPU, 메모리, DB)를 모니터링했는가?

### 다음 단계

1. 로컬 환경에서 Troubleshooting 테스트 실행해보기
2. 결과 해석 연습
3. 필요시 다른 테스트 시나리오 작성

---

**문서 버전**: 1.0 (간소화 버전)
**최종 수정일**: 2025-10-15
**작성자**: Threadly Team
