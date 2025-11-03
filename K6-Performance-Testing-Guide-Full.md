# K6 성능 테스트 가이드 - Threadly MSA 프로젝트

## 목차
- [1. 소개](#1-소개)
- [2. K6 vs 기존 통합 테스트](#2-k6-vs-기존-통합-테스트)
- [3. 테스트 유형별 전략](#3-테스트-유형별-전략)
- [4. Threadly 실무 테스트 시나리오](#4-threadly-실무-테스트-시나리오)
- [5. MSA 특화 테스트](#5-msa-특화-테스트)
- [6. 테스트 환경 구성](#6-테스트-환경-구성)
- [7. 메트릭 수집 및 분석](#7-메트릭-수집-및-분석)
- [8. 실전 예제 코드](#8-실전-예제-코드)
- [9. 모범 사례 및 권장사항](#9-모범-사례-및-권장사항)

---

## 1. 소개

### 1.1 K6란?
K6는 Grafana Labs에서 개발한 현대적인 부하 테스트 도구로, JavaScript/TypeScript로 테스트 시나리오를 작성하고 실행할 수 있습니다.

### 1.2 왜 K6를 사용하는가?
- **개발자 친화적**: JavaScript로 테스트 작성 (러닝 커브 낮음)
- **CI/CD 통합 용이**: GitHub Actions, Jenkins 등과 쉽게 연동
- **정확한 메트릭**: 응답 시간, 처리량, 에러율 등 상세 측정
- **확장 가능**: 로컬부터 클라우드까지 다양한 규모의 테스트 가능
- **실무 시나리오 구현**: 사용자 행동 패턴을 정교하게 시뮬레이션

### 1.3 실무 활용 사례
```
배포 전 성능 검증 → 병목 지점 식별 → 용량 계획 수립 → SLA 기준 설정
```

---

## 2. K6 vs 기존 통합 테스트

### 2.1 차이점 비교

| 구분 | 기존 통합 테스트 (JUnit) | K6 성능 테스트 |
|------|-------------------------|---------------|
| **목적** | 기능 정확성 검증 | 성능, 확장성, 안정성 검증 |
| **실행 방식** | 단일 요청/응답 | 동시 다중 사용자 시뮬레이션 |
| **측정 항목** | Success/Fail | 응답시간, TPS, 에러율, P95/P99 |
| **테스트 데이터** | Mock/Fixture 기반 | 실제 환경 데이터 |
| **실행 환경** | CI/CD 파이프라인 (빠름) | 별도 성능 테스트 환경 (느림) |
| **실행 빈도** | 매 커밋마다 | 주요 배포 전, 주기적으로 |

### 2.2 상호 보완 관계

**기존 통합 테스트 (CreatePostApiTest.java)**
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

## 3. 테스트 유형별 전략

### 3.1 부하 테스트 (Load Test)
**목적**: 예상 트래픽 처리 능력 검증

```
시나리오: 평균 동시 사용자 100명이 5분간 서비스를 사용
목표:
- 평균 응답 시간 < 500ms
- P95 응답 시간 < 1000ms
- 에러율 < 1%
```

**적용 시점**:
- 새로운 기능 배포 전
- 인프라 변경 후 (DB 스케일업 등)

### 3.2 스트레스 테스트 (Stress Test)
**목적**: 시스템 한계점 파악 및 장애 지점 발견

```
시나리오: 사용자를 점진적으로 증가시켜 시스템이 느려지거나
          에러가 발생하는 시점 찾기
100명 → 200명 → 500명 → 1000명 → 시스템 장애 발생 지점
```

**측정 목표**:
- 최대 처리 가능한 동시 사용자 수
- 장애 시작 지점의 에러 메시지 수집
- 복구 시간 측정

### 3.3 스파이크 테스트 (Spike Test)
**목적**: 갑작스런 트래픽 급증 대응 능력 검증

```
시나리오: 이벤트 시작, 바이럴 게시글 등으로 인한 급격한 트래픽 증가
정상 (50명) → 급증 (500명, 1분간) → 정상 (50명)
```

**실무 예시**:
- 인플루언서 게시글 발행
- 푸시 알림 일괄 발송 후 앱 접속 폭주

### 3.4 내구성 테스트 (Soak Test)
**목적**: 장시간 운영 시 메모리 누수, 리소스 고갈 검증

```
시나리오: 중간 부하(100명)로 2~4시간 지속 실행
측정 항목:
- 메모리 사용량 추이 (증가 추세 확인)
- 데이터베이스 커넥션 풀 상태
- 응답 시간 저하 여부
```

### 3.5 확장성 테스트 (Scalability Test)
**목적**: 서버 증설 시 선형적으로 성능이 향상되는지 확인

```
테스트 케이스:
1 Pod: 100 TPS 처리
2 Pods: 200 TPS 처리? (이상적)
2 Pods: 180 TPS 처리 → 병목 구간 존재 (DB, 공유 캐시 등)
```

---

## 4. Threadly 실무 테스트 시나리오

### 4.1 인증/인가 플로우 테스트

**시나리오**: 사용자 로그인 및 토큰 갱신
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
    stages: [
        { duration: '2m', target: 100 }, // 100명까지 증가
        { duration: '5m', target: 100 }, // 5분간 유지
        { duration: '2m', target: 0 },   // 종료
    ],
    thresholds: {
        'http_req_duration': ['p(95)<800'], // 95%의 요청이 800ms 이하
        'http_req_failed': ['rate<0.01'],   // 에러율 1% 미만
    },
};

const BASE_URL = 'http://localhost:8080';

export default function () {
    // 1. 로그인
    let loginPayload = JSON.stringify({
        email: 'user@test.com',
        password: '1234'
    });

    let loginRes = http.post(`${BASE_URL}/api/auth/login`, loginPayload, {
        headers: { 'Content-Type': 'application/json' },
    });

    check(loginRes, {
        'login success': (r) => r.status === 200,
        'has access token': (r) => r.json('data.accessToken') !== undefined,
    });

    let accessToken = loginRes.json('data.accessToken');

    // 2. 인증이 필요한 API 호출
    let profileRes = http.get(`${BASE_URL}/api/users/me`, {
        headers: { 'Authorization': `Bearer ${accessToken}` },
    });

    check(profileRes, {
        'profile fetch success': (r) => r.status === 200,
    });

    sleep(1); // 사용자의 다음 행동까지 대기
}
```

**측정 목표**:
- JWT 발급 시간 < 200ms
- 인증 검증 오버헤드 < 50ms

---

### 4.2 게시글 CRUD 성능 테스트

**시나리오**: 읽기/쓰기 비율 90:10 (실제 소셜 미디어 패턴)

```javascript
import http from 'k6/http';
import { check, sleep, group } from 'k6';
import { SharedArray } from 'k6/data';

export let options = {
    stages: [
        { duration: '3m', target: 200 }, // 200명 동시 사용자
        { duration: '10m', target: 200 },
        { duration: '2m', target: 0 },
    ],
    thresholds: {
        'http_req_duration{endpoint:post_read}': ['p(95)<300'],  // 읽기 300ms
        'http_req_duration{endpoint:post_write}': ['p(95)<800'], // 쓰기 800ms
        'http_req_failed': ['rate<0.02'],
    },
};

const BASE_URL = 'http://localhost:8080';
const users = new SharedArray('users', function () {
    return JSON.parse(open('./users.json')); // 테스트 계정 목록
});

export function setup() {
    // 테스트 데이터 준비: 게시글 100개 사전 생성
    let token = getAuthToken();
    for (let i = 0; i < 100; i++) {
        http.post(`${BASE_URL}/api/posts`, JSON.stringify({
            content: `Test post ${i}`,
            imageUrls: []
        }), {
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            },
        });
    }
}

export default function () {
    let user = users[__VU % users.length]; // 가상 사용자 선택
    let token = getAuthToken(user.email, user.password);

    // 90% 읽기 작업
    if (Math.random() < 0.9) {
        group('Read Operations', function () {
            // 피드 조회
            let feedRes = http.get(`${BASE_URL}/api/posts/feed?page=0&size=20`, {
                headers: { 'Authorization': `Bearer ${token}` },
                tags: { endpoint: 'post_read' },
            });
            check(feedRes, { 'feed load success': (r) => r.status === 200 });

            // 특정 게시글 조회
            if (feedRes.json('data.posts.length') > 0) {
                let postId = feedRes.json('data.posts.0.postId');
                let postRes = http.get(`${BASE_URL}/api/posts/${postId}`, {
                    headers: { 'Authorization': `Bearer ${token}` },
                    tags: { endpoint: 'post_read' },
                });
                check(postRes, { 'post detail success': (r) => r.status === 200 });
            }
        });
    }
    // 10% 쓰기 작업
    else {
        group('Write Operations', function () {
            // 게시글 작성
            let createRes = http.post(`${BASE_URL}/api/posts`, JSON.stringify({
                content: `User ${__VU} post at ${Date.now()}`,
                imageUrls: []
            }), {
                headers: {
                    'Authorization': `Bearer ${token}`,
                    'Content-Type': 'application/json'
                },
                tags: { endpoint: 'post_write' },
            });
            check(createRes, { 'post create success': (r) => r.status === 201 });

            // 좋아요 클릭 (50% 확률)
            if (Math.random() < 0.5 && createRes.status === 201) {
                let postId = createRes.json('data.postId');
                http.post(`${BASE_URL}/api/posts/${postId}/likes`, null, {
                    headers: { 'Authorization': `Bearer ${token}` },
                    tags: { endpoint: 'post_write' },
                });
            }
        });
    }

    sleep(Math.random() * 3 + 2); // 2~5초 대기 (실제 사용자 행동 모방)
}

function getAuthToken(email, password) {
    let res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: email || 'default@test.com',
        password: password || '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}
```

**측정 목표**:
- 피드 조회 (20개): P95 < 300ms
- 게시글 작성: P95 < 800ms
- 좋아요 클릭: P95 < 200ms
- 전체 에러율 < 2%

---

### 4.3 팔로우 시스템 부하 테스트

**시나리오**: 인플루언서 계정에 동시 팔로우 요청 폭주

```javascript
import http from 'k6/http';
import { check } from 'k6';

export let options = {
    scenarios: {
        spike_follow: {
            executor: 'ramping-arrival-rate',
            startRate: 10,    // 초당 10개 요청으로 시작
            timeUnit: '1s',
            preAllocatedVUs: 500,
            maxVUs: 1000,
            stages: [
                { target: 50, duration: '30s' },   // 초당 50개로 증가
                { target: 200, duration: '1m' },   // 초당 200개로 급증
                { target: 50, duration: '30s' },   // 다시 감소
            ],
        },
    },
    thresholds: {
        'http_req_duration': ['p(99)<2000'], // 99%의 요청이 2초 이하
        'http_req_failed': ['rate<0.05'],    // 에러율 5% 미만
    },
};

const BASE_URL = 'http://localhost:8080';
const INFLUENCER_USER_ID = 'test-influencer-id'; // 팔로우 대상

export default function () {
    let token = getAuthToken();

    let followRes = http.post(
        `${BASE_URL}/api/follow/${INFLUENCER_USER_ID}`,
        null,
        {
            headers: { 'Authorization': `Bearer ${token}` },
        }
    );

    check(followRes, {
        'follow request accepted': (r) => r.status === 200,
        'no database deadlock': (r) => !r.body.includes('deadlock'),
    });
}

function getAuthToken() {
    // 각 VU별로 다른 사용자로 로그인
    let res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: `user${__VU}@test.com`,
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}
```

**측정 목표**:
- 동시 팔로우 요청 처리: P99 < 2000ms
- 데이터베이스 데드락 발생 여부 확인
- 팔로워 카운트 정확성 검증 (Race Condition 방지)

---

### 4.4 실시간 알림 WebSocket 테스트

**시나리오**: 다수의 사용자가 WebSocket 연결을 유지하며 알림 수신

```javascript
import ws from 'k6/ws';
import { check } from 'k6';
import http from 'k6/http';

export let options = {
    stages: [
        { duration: '1m', target: 500 },  // 500개 WebSocket 연결
        { duration: '3m', target: 500 },  // 3분간 유지
        { duration: '1m', target: 0 },
    ],
};

const BASE_URL = 'http://localhost:9080'; // notification-service
const WS_URL = 'ws://localhost:9080/ws/notifications';

export default function () {
    let token = getAuthToken();

    let url = `${WS_URL}?token=${token}`;
    let response = ws.connect(url, {}, function (socket) {
        socket.on('open', () => {
            console.log('WebSocket connected');
        });

        socket.on('message', (data) => {
            let notification = JSON.parse(data);
            check(notification, {
                'has notification type': (n) => n.type !== undefined,
                'has content': (n) => n.content !== undefined,
            });
        });

        socket.on('error', (e) => {
            console.error('WebSocket error:', e);
        });

        // 3분간 연결 유지
        socket.setTimeout(function () {
            socket.close();
        }, 180000);
    });

    check(response, { 'WebSocket connected successfully': (r) => r && r.status === 101 });
}

function getAuthToken() {
    let res = http.post('http://localhost:8080/api/auth/login', JSON.stringify({
        email: `user${__VU}@test.com`,
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}
```

**측정 목표**:
- 동시 WebSocket 연결 수: 500개 이상
- 알림 전송 지연 시간 < 1초
- 연결 끊김 비율 < 1%

---

### 4.5 캐시 효과 검증 테스트

**시나리오**: Redis 캐싱 적용 전후 성능 비교

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend } from 'k6/metrics';

let cacheHitDuration = new Trend('cache_hit_duration');
let cacheMissDuration = new Trend('cache_miss_duration');

export let options = {
    stages: [
        { duration: '5m', target: 100 },
    ],
};

const BASE_URL = 'http://localhost:8080';

export default function () {
    let token = getAuthToken();

    // 인기 게시글 조회 (캐시 히트 예상)
    let popularPostRes = http.get(`${BASE_URL}/api/posts/trending`, {
        headers: { 'Authorization': `Bearer ${token}` },
    });

    if (popularPostRes.headers['X-Cache-Hit'] === 'true') {
        cacheHitDuration.add(popularPostRes.timings.duration);
    } else {
        cacheMissDuration.add(popularPostRes.timings.duration);
    }

    check(popularPostRes, {
        'trending posts loaded': (r) => r.status === 200,
    });

    sleep(1);
}

export function handleSummary(data) {
    return {
        'cache_performance.json': JSON.stringify({
            cache_hit_avg: data.metrics.cache_hit_duration.values.avg,
            cache_miss_avg: data.metrics.cache_miss_duration.values.avg,
            improvement: ((data.metrics.cache_miss_duration.values.avg -
                          data.metrics.cache_hit_duration.values.avg) /
                          data.metrics.cache_miss_duration.values.avg * 100).toFixed(2) + '%'
        }),
    };
}

function getAuthToken() {
    let res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: 'user@test.com',
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}
```

**측정 목표**:
- 캐시 히트: 평균 응답 시간 < 50ms
- 캐시 미스: 평균 응답 시간 < 300ms
- 캐시 개선율: 80% 이상

---

## 5. MSA 특화 테스트

### 5.1 서비스 간 통신 지연 측정

**시나리오**: threadly-service → Kafka → notification-service 전체 플로우

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Trend } from 'k6/metrics';

let e2eLatency = new Trend('end_to_end_notification_latency');
let notificationFailed = new Counter('notification_delivery_failed');

export let options = {
    scenarios: {
        notification_flow: {
            executor: 'constant-vus',
            vus: 50,
            duration: '5m',
        },
    },
};

const THREADLY_URL = 'http://localhost:8080';
const NOTIFICATION_URL = 'http://localhost:9080';

export default function () {
    let token = getAuthToken();
    let startTime = Date.now();

    // 1. threadly-service: 게시글에 좋아요 (이벤트 발행)
    let likeRes = http.post(`${THREADLY_URL}/api/posts/test-post-id/likes`, null, {
        headers: { 'Authorization': `Bearer ${token}` },
    });

    check(likeRes, { 'like success': (r) => r.status === 200 });

    // 2. 알림 수신 대기 (폴링 방식, 최대 5초)
    let notificationReceived = false;
    for (let i = 0; i < 10; i++) {
        sleep(0.5);

        let notifRes = http.get(`${NOTIFICATION_URL}/api/notifications`, {
            headers: { 'Authorization': `Bearer ${token}` },
        });

        if (notifRes.status === 200) {
            let notifications = notifRes.json('data.notifications');
            if (notifications && notifications.length > 0) {
                notificationReceived = true;
                let endTime = Date.now();
                e2eLatency.add(endTime - startTime);
                break;
            }
        }
    }

    if (!notificationReceived) {
        notificationFailed.add(1);
    }
}

function getAuthToken() {
    let res = http.post(`${THREADLY_URL}/api/auth/login`, JSON.stringify({
        email: 'user@test.com',
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}
```

**측정 목표**:
- End-to-End 알림 전송 시간: P95 < 3000ms
- 알림 전송 실패율: < 1%
- Kafka Consumer Lag: < 100개

---

### 5.2 데이터베이스 병목 지점 파악

**시나리오**: 복잡한 조인 쿼리와 인덱스 효과 검증

```javascript
import http from 'k6/http';
import { check } from 'k6';
import { Trend } from 'k6/metrics';

let queryDuration = new Trend('complex_query_duration', true);

export let options = {
    stages: [
        { duration: '2m', target: 200 }, // DB 부하 증가
    ],
    thresholds: {
        'complex_query_duration': ['p(95)<1500'], // 복잡한 쿼리도 1.5초 이하
    },
};

const BASE_URL = 'http://localhost:8080';

export default function () {
    let token = getAuthToken();

    // 복잡한 쿼리: 팔로잉 사용자들의 최신 게시글 + 좋아요 수 + 댓글 수
    let startTime = Date.now();
    let feedRes = http.get(`${BASE_URL}/api/posts/following-feed?page=0&size=20`, {
        headers: { 'Authorization': `Bearer ${token}` },
    });
    let duration = Date.now() - startTime;

    queryDuration.add(duration);

    check(feedRes, {
        'feed loaded': (r) => r.status === 200,
        'no slow query': (r) => duration < 2000, // 2초 이상이면 슬로우 쿼리
    });
}

function getAuthToken() {
    let res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: 'user@test.com',
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}

export function handleSummary(data) {
    // Prometheus Pushgateway로 메트릭 전송 (선택 사항)
    let slowQueries = data.metrics.complex_query_duration.values['p(95)'];
    console.log(`P95 query duration: ${slowQueries}ms`);

    return {
        'summary.json': JSON.stringify(data),
    };
}
```

**분석 방법**:
1. 테스트 실행 중 PostgreSQL slow query log 확인
2. Grafana 대시보드에서 DB 커넥션 풀 사용률 모니터링
3. P95가 목표치를 초과하면 인덱스 추가 검토

---

### 5.3 Kafka 이벤트 처리 성능 테스트

**시나리오**: 대량 이벤트 발행 시 Consumer Lag 측정

```javascript
import http from 'k6/http';
import { check } from 'k6';
import exec from 'k6/execution';

export let options = {
    scenarios: {
        burst_events: {
            executor: 'constant-arrival-rate',
            rate: 100,        // 초당 100개 이벤트 발행
            timeUnit: '1s',
            duration: '2m',
            preAllocatedVUs: 200,
        },
    },
};

const BASE_URL = 'http://localhost:8080';

export default function () {
    let token = getAuthToken();

    // 알림을 발생시키는 액션 (좋아요, 댓글, 팔로우 등)
    let actions = [
        () => http.post(`${BASE_URL}/api/posts/test-post-id/likes`, null, {
            headers: { 'Authorization': `Bearer ${token}` }
        }),
        () => http.post(`${BASE_URL}/api/posts/test-post-id/comments`, JSON.stringify({
            content: 'Test comment'
        }), {
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            }
        }),
        () => http.post(`${BASE_URL}/api/follow/test-user-id`, null, {
            headers: { 'Authorization': `Bearer ${token}` }
        }),
    ];

    let action = actions[Math.floor(Math.random() * actions.length)];
    let res = action();

    check(res, {
        'event published': (r) => r.status >= 200 && r.status < 300,
    });
}

function getAuthToken() {
    let res = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: `user${exec.vu.idInTest}@test.com`,
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
    });
    return res.json('data.accessToken');
}

// 테스트 후 Kafka Consumer Lag 확인
export function teardown(data) {
    console.log('테스트 종료. Kafka Consumer Lag을 확인하세요:');
    console.log('docker exec -it kafka kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group notification-service');
}
```

**모니터링 체크리스트**:
- Kafka Consumer Lag (Grafana 대시보드)
- notification-service의 처리 속도 (초당 이벤트 소비 개수)
- Dead Letter Queue에 쌓인 실패 메시지 개수

---

## 6. 테스트 환경 구성

### 6.1 로컬 테스트 환경 설정

**docker-compose.k6-test.yml**
```yaml
version: '3.8'

services:
  # 기존 서비스들 (threadly-service, notification-service, DB 등)

  # K6 테스트 실행 컨테이너
  k6:
    image: grafana/k6:latest
    networks:
      - threadly-network
    volumes:
      - ./k6-tests:/scripts
    command: run /scripts/load-test.js
    depends_on:
      - threadly-service
      - notification-service
    environment:
      - BASE_URL=http://threadly-service:8080
      - NOTIFICATION_URL=http://notification-service:9080

  # K6 결과를 Prometheus로 전송
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    networks:
      - threadly-network

networks:
  threadly-network:
    driver: bridge
```

**실행 명령어**
```bash
# 1. 테스트 환경 시작
docker-compose -f docker-compose.k6-test.yml up -d

# 2. K6 테스트 실행
docker-compose -f docker-compose.k6-test.yml run --rm k6 run /scripts/load-test.js

# 3. 결과 확인
docker-compose -f docker-compose.k6-test.yml logs k6

# 4. 환경 종료
docker-compose -f docker-compose.k6-test.yml down
```

---

### 6.2 CI/CD 파이프라인 통합

**GitHub Actions 예제 (.github/workflows/performance-test.yml)**

```yaml
name: Performance Test

on:
  schedule:
    - cron: '0 2 * * 0'  # 매주 일요일 새벽 2시 실행
  workflow_dispatch:      # 수동 실행 가능

jobs:
  k6-load-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Start test infrastructure
        run: |
          docker-compose -f docker-compose.k6-test.yml up -d
          sleep 30  # 서비스 준비 대기

      - name: Run K6 load test
        uses: grafana/k6-action@v0.3.0
        with:
          filename: k6-tests/load-test.js
          flags: --out json=results.json

      - name: Upload test results
        uses: actions/upload-artifact@v3
        with:
          name: k6-results
          path: results.json

      - name: Analyze results
        run: |
          # 임계값 초과 시 실패 처리
          P95=$(jq '.metrics.http_req_duration.values["p(95)"]' results.json)
          if (( $(echo "$P95 > 1000" | bc -l) )); then
            echo "Performance degradation detected: P95 = ${P95}ms"
            exit 1
          fi

      - name: Cleanup
        if: always()
        run: docker-compose -f docker-compose.k6-test.yml down
```

---

### 6.3 테스트 데이터 준비

**setup-test-data.sh**
```bash
#!/bin/bash

# 테스트용 사용자 100명 생성
BASE_URL="http://localhost:8080"

for i in {1..100}; do
  curl -X POST "${BASE_URL}/api/auth/register" \
    -H "Content-Type: application/json" \
    -d "{
      \"email\": \"user${i}@test.com\",
      \"password\": \"1234\",
      \"username\": \"testuser${i}\"
    }"
done

# 테스트용 게시글 1000개 생성
TOKEN=$(curl -X POST "${BASE_URL}/api/auth/login" \
  -H "Content-Type: application/json" \
  -d '{"email": "user1@test.com", "password": "1234"}' \
  | jq -r '.data.accessToken')

for i in {1..1000}; do
  curl -X POST "${BASE_URL}/api/posts" \
    -H "Authorization: Bearer ${TOKEN}" \
    -H "Content-Type: application/json" \
    -d "{\"content\": \"Test post ${i}\", \"imageUrls\": []}"
done

echo "Test data setup completed!"
```

---

## 7. 메트릭 수집 및 분석

### 7.1 핵심 성능 지표 (Key Metrics)

| 지표 | 설명 | 목표값 (Threadly) |
|-----|------|------------------|
| **http_req_duration** | 요청당 응답 시간 | P95 < 800ms, P99 < 1500ms |
| **http_req_failed** | 실패한 요청 비율 | < 1% |
| **http_reqs** | 초당 처리 요청 수 (TPS) | > 500 TPS |
| **vus** | 동시 가상 사용자 수 | 목표: 500 VUs |
| **data_received** | 수신 데이터량 | 네트워크 대역폭 모니터링 |
| **checks** | 검증 통과율 | > 99% |

---

### 7.2 Grafana 대시보드 설정

**K6 메트릭을 Grafana에 표시**

```javascript
// k6 스크립트에서 InfluxDB로 전송
export let options = {
    ext: {
        loadimpact: {
            projectID: 1234567,
            name: 'Threadly Load Test'
        }
    }
};

// 또는 Prometheus Remote Write 사용
```

**Grafana Dashboard JSON 스니펫**
```json
{
  "dashboard": {
    "title": "K6 Performance Test - Threadly",
    "panels": [
      {
        "title": "Response Time (P95, P99)",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rate(http_req_duration_bucket[5m]))",
            "legendFormat": "P95"
          },
          {
            "expr": "histogram_quantile(0.99, rate(http_req_duration_bucket[5m]))",
            "legendFormat": "P99"
          }
        ]
      },
      {
        "title": "Requests per Second",
        "targets": [
          {
            "expr": "rate(http_reqs_total[1m])"
          }
        ]
      },
      {
        "title": "Error Rate",
        "targets": [
          {
            "expr": "rate(http_req_failed_total[1m]) / rate(http_reqs_total[1m]) * 100"
          }
        ]
      }
    ]
  }
}
```

---

### 7.3 병목 지점 식별 방법

**1단계: 응답 시간 분석**
```javascript
export function handleSummary(data) {
    let slowEndpoints = [];

    for (const [name, metric] of Object.entries(data.metrics)) {
        if (name.includes('http_req_duration') && metric.values['p(95)'] > 1000) {
            slowEndpoints.push({
                endpoint: name,
                p95: metric.values['p(95)']
            });
        }
    }

    return {
        'slow-endpoints.json': JSON.stringify(slowEndpoints, null, 2)
    };
}
```

**2단계: 시스템 리소스 확인**
```bash
# 테스트 실행 중 모니터링
docker stats  # CPU, 메모리 사용률

# PostgreSQL 슬로우 쿼리 로그
docker exec -it postgres psql -U postgres -c "
  SELECT query, mean_exec_time, calls
  FROM pg_stat_statements
  ORDER BY mean_exec_time DESC
  LIMIT 10;
"

# Redis 히트율
docker exec -it redis redis-cli INFO stats | grep keyspace
```

**3단계: 애플리케이션 프로파일링**
- Spring Boot Actuator의 `/actuator/metrics` 엔드포인트 활용
- JVM 힙 덤프 분석 (메모리 누수 확인)
- Thread Dump 분석 (데드락 확인)

---

## 8. 실전 예제 코드

### 8.1 종합 시나리오 테스트

**comprehensive-test.js** (모든 기능을 포함한 실전 시나리오)

```javascript
import http from 'k6/http';
import { check, group, sleep } from 'k6';
import { Rate, Trend, Counter } from 'k6/metrics';
import exec from 'k6/execution';

// 커스텀 메트릭 정의
let errorRate = new Rate('errors');
let loginDuration = new Trend('login_duration');
let postCreationDuration = new Trend('post_creation_duration');
let totalUsers = new Counter('total_active_users');

// 테스트 설정
export let options = {
    scenarios: {
        // 시나리오 1: 일반 사용자 (80%)
        normal_users: {
            executor: 'ramping-vus',
            startVUs: 0,
            stages: [
                { duration: '2m', target: 160 },  // 160명까지 증가
                { duration: '10m', target: 160 }, // 10분간 유지
                { duration: '2m', target: 0 },    // 종료
            ],
            gracefulRampDown: '30s',
            exec: 'normalUserScenario',
        },
        // 시나리오 2: 파워 유저 (20%)
        power_users: {
            executor: 'ramping-vus',
            startVUs: 0,
            stages: [
                { duration: '2m', target: 40 },
                { duration: '10m', target: 40 },
                { duration: '2m', target: 0 },
            ],
            gracefulRampDown: '30s',
            exec: 'powerUserScenario',
        },
    },
    thresholds: {
        'http_req_duration': ['p(95)<1000', 'p(99)<2000'],
        'http_req_failed': ['rate<0.02'],
        'errors': ['rate<0.02'],
        'login_duration': ['p(95)<500'],
        'post_creation_duration': ['p(95)<800'],
    },
};

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';
const NOTIFICATION_URL = __ENV.NOTIFICATION_URL || 'http://localhost:9080';

// 일반 사용자 시나리오: 주로 읽기 작업
export function normalUserScenario() {
    let userId = `user${exec.vu.idInInstance}`;
    let token = login(userId);

    if (!token) {
        errorRate.add(1);
        return;
    }

    totalUsers.add(1);

    group('Browse Feed', function () {
        // 피드 조회
        let feedRes = http.get(`${BASE_URL}/api/posts/feed?page=0&size=20`, {
            headers: { 'Authorization': `Bearer ${token}` },
            tags: { name: 'FeedLoad' },
        });

        check(feedRes, {
            'feed loaded successfully': (r) => r.status === 200,
            'feed has posts': (r) => r.json('data.posts') && r.json('data.posts').length > 0,
        }) || errorRate.add(1);

        sleep(2);

        // 특정 게시글 클릭
        if (feedRes.status === 200) {
            let posts = feedRes.json('data.posts');
            if (posts && posts.length > 0) {
                let randomPost = posts[Math.floor(Math.random() * posts.length)];
                let postDetailRes = http.get(`${BASE_URL}/api/posts/${randomPost.postId}`, {
                    headers: { 'Authorization': `Bearer ${token}` },
                    tags: { name: 'PostDetail' },
                });

                check(postDetailRes, {
                    'post detail loaded': (r) => r.status === 200,
                }) || errorRate.add(1);

                // 30% 확률로 좋아요
                if (Math.random() < 0.3) {
                    http.post(`${BASE_URL}/api/posts/${randomPost.postId}/likes`, null, {
                        headers: { 'Authorization': `Bearer ${token}` },
                        tags: { name: 'LikePost' },
                    });
                }
            }
        }

        sleep(3);
    });

    group('Check Notifications', function () {
        // 알림 확인
        let notifRes = http.get(`${NOTIFICATION_URL}/api/notifications?page=0&size=10`, {
            headers: { 'Authorization': `Bearer ${token}` },
            tags: { name: 'GetNotifications' },
        });

        check(notifRes, {
            'notifications loaded': (r) => r.status === 200,
        }) || errorRate.add(1);

        sleep(1);
    });

    sleep(Math.random() * 5 + 3); // 3~8초 대기
}

// 파워 유저 시나리오: 읽기 + 쓰기 활발
export function powerUserScenario() {
    let userId = `poweruser${exec.vu.idInInstance}`;
    let token = login(userId);

    if (!token) {
        errorRate.add(1);
        return;
    }

    totalUsers.add(1);

    group('Create Content', function () {
        // 게시글 작성
        let createStart = Date.now();
        let createRes = http.post(`${BASE_URL}/api/posts`, JSON.stringify({
            content: `Power user post from VU ${exec.vu.idInInstance} at ${Date.now()}`,
            imageUrls: []
        }), {
            headers: {
                'Authorization': `Bearer ${token}`,
                'Content-Type': 'application/json'
            },
            tags: { name: 'CreatePost' },
        });

        let createDuration = Date.now() - createStart;
        postCreationDuration.add(createDuration);

        check(createRes, {
            'post created successfully': (r) => r.status === 201,
            'post has ID': (r) => r.json('data.postId') !== undefined,
        }) || errorRate.add(1);

        sleep(2);

        // 다른 사용자 팔로우
        let randomUserId = `user${Math.floor(Math.random() * 100) + 1}`;
        http.post(`${BASE_URL}/api/follow/${randomUserId}`, null, {
            headers: { 'Authorization': `Bearer ${token}` },
            tags: { name: 'FollowUser' },
        });

        sleep(1);
    });

    group('Engage with Content', function () {
        // 다른 게시글에 댓글 작성
        let feedRes = http.get(`${BASE_URL}/api/posts/feed?page=0&size=10`, {
            headers: { 'Authorization': `Bearer ${token}` },
        });

        if (feedRes.status === 200) {
            let posts = feedRes.json('data.posts');
            if (posts && posts.length > 0) {
                let targetPost = posts[0];
                http.post(`${BASE_URL}/api/posts/${targetPost.postId}/comments`, JSON.stringify({
                    content: 'Great post!'
                }), {
                    headers: {
                        'Authorization': `Bearer ${token}`,
                        'Content-Type': 'application/json'
                    },
                    tags: { name: 'CreateComment' },
                });
            }
        }

        sleep(2);
    });

    sleep(Math.random() * 3 + 2); // 2~5초 대기
}

// 로그인 헬퍼 함수
function login(username) {
    let loginStart = Date.now();
    let loginRes = http.post(`${BASE_URL}/api/auth/login`, JSON.stringify({
        email: `${username}@test.com`,
        password: '1234'
    }), {
        headers: { 'Content-Type': 'application/json' },
        tags: { name: 'Login' },
    });

    let loginTime = Date.now() - loginStart;
    loginDuration.add(loginTime);

    if (loginRes.status !== 200) {
        console.error(`Login failed for ${username}: ${loginRes.status}`);
        return null;
    }

    return loginRes.json('data.accessToken');
}

// 테스트 결과 요약
export function handleSummary(data) {
    let summary = {
        test_start: new Date(data.state.testRunDurationMs).toISOString(),
        duration_seconds: data.state.testRunDurationMs / 1000,
        total_requests: data.metrics.http_reqs.values.count,
        requests_per_second: data.metrics.http_reqs.values.rate,
        error_rate: data.metrics.errors.values.rate * 100,
        response_times: {
            p50: data.metrics.http_req_duration.values['p(50)'],
            p95: data.metrics.http_req_duration.values['p(95)'],
            p99: data.metrics.http_req_duration.values['p(99)'],
            max: data.metrics.http_req_duration.values.max,
        },
        login_performance: {
            avg: data.metrics.login_duration.values.avg,
            p95: data.metrics.login_duration.values['p(95)'],
        },
        post_creation_performance: {
            avg: data.metrics.post_creation_duration.values.avg,
            p95: data.metrics.post_creation_duration.values['p(95)'],
        },
        total_active_users: data.metrics.total_active_users.values.count,
    };

    return {
        'stdout': JSON.stringify(summary, null, 2),
        'summary.json': JSON.stringify(summary),
        'summary.html': generateHTMLReport(summary),
    };
}

function generateHTMLReport(summary) {
    return `
<!DOCTYPE html>
<html>
<head>
    <title>Threadly K6 Test Report</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .metric { margin: 10px 0; padding: 10px; background: #f0f0f0; border-radius: 5px; }
        .pass { color: green; }
        .fail { color: red; }
    </style>
</head>
<body>
    <h1>Threadly Performance Test Report</h1>
    <div class="metric">
        <h2>Test Duration</h2>
        <p>${summary.duration_seconds} seconds</p>
    </div>
    <div class="metric">
        <h2>Throughput</h2>
        <p><strong>${summary.requests_per_second.toFixed(2)}</strong> requests/second</p>
        <p>Total Requests: ${summary.total_requests}</p>
    </div>
    <div class="metric">
        <h2>Error Rate</h2>
        <p class="${summary.error_rate < 2 ? 'pass' : 'fail'}">
            ${summary.error_rate.toFixed(2)}%
            ${summary.error_rate < 2 ? '✓ PASS' : '✗ FAIL (threshold: <2%)'}
        </p>
    </div>
    <div class="metric">
        <h2>Response Times</h2>
        <p>P50: ${summary.response_times.p50.toFixed(2)}ms</p>
        <p>P95: ${summary.response_times.p95.toFixed(2)}ms</p>
        <p>P99: ${summary.response_times.p99.toFixed(2)}ms</p>
        <p>Max: ${summary.response_times.max.toFixed(2)}ms</p>
    </div>
    <div class="metric">
        <h2>Login Performance</h2>
        <p>Average: ${summary.login_performance.avg.toFixed(2)}ms</p>
        <p>P95: ${summary.login_performance.p95.toFixed(2)}ms</p>
    </div>
    <div class="metric">
        <h2>Post Creation Performance</h2>
        <p>Average: ${summary.post_creation_performance.avg.toFixed(2)}ms</p>
        <p>P95: ${summary.post_creation_performance.p95.toFixed(2)}ms</p>
    </div>
</body>
</html>
    `;
}
```

**실행 방법**:
```bash
k6 run --out json=results.json comprehensive-test.js
```

---

### 8.2 시나리오별 실행 스크립트

**run-tests.sh**
```bash
#!/bin/bash

# 컬러 출력
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color

echo "========================================"
echo "Threadly K6 Performance Test Suite"
echo "========================================"

# 1. 부하 테스트
echo -e "\n${GREEN}[1/5] Running Load Test...${NC}"
k6 run --out json=results/load-test.json k6-tests/load-test.js
if [ $? -eq 0 ]; then
    echo -e "${GREEN}✓ Load Test PASSED${NC}"
else
    echo -e "${RED}✗ Load Test FAILED${NC}"
fi

# 2. 스트레스 테스트
echo -e "\n${GREEN}[2/5] Running Stress Test...${NC}"
k6 run --out json=results/stress-test.json k6-tests/stress-test.js
if [ $? -eq 0 ]; then
    echo -e "${GREEN}✓ Stress Test PASSED${NC}"
else
    echo -e "${RED}✗ Stress Test FAILED${NC}"
fi

# 3. 스파이크 테스트
echo -e "\n${GREEN}[3/5] Running Spike Test...${NC}"
k6 run --out json=results/spike-test.json k6-tests/spike-test.js
if [ $? -eq 0 ]; then
    echo -e "${GREEN}✓ Spike Test PASSED${NC}"
else
    echo -e "${RED}✗ Spike Test FAILED${NC}"
fi

# 4. 내구성 테스트 (장시간)
echo -e "\n${GREEN}[4/5] Running Soak Test (this will take 2 hours)...${NC}"
# k6 run --out json=results/soak-test.json k6-tests/soak-test.js
echo "(Skipped in demo mode)"

# 5. MSA 통신 테스트
echo -e "\n${GREEN}[5/5] Running MSA Communication Test...${NC}"
k6 run --out json=results/msa-test.json k6-tests/msa-communication-test.js
if [ $? -eq 0 ]; then
    echo -e "${GREEN}✓ MSA Test PASSED${NC}"
else
    echo -e "${RED}✗ MSA Test FAILED${NC}"
fi

echo -e "\n========================================"
echo "All tests completed!"
echo "Results saved in results/ directory"
echo "========================================"

# 결과 요약 생성
python3 scripts/generate-report.py results/
```

---

## 9. 모범 사례 및 권장사항

### 9.1 테스트 설계 원칙

1. **점진적 부하 증가**
   - 갑작스런 최대 부하보다 단계적으로 증가시키기
   - 시스템이 안정화될 시간 제공

2. **실제 사용자 패턴 반영**
   - 읽기:쓰기 비율 (Threadly: 90:10)
   - Think time 추가 (사용자가 다음 행동까지 대기하는 시간)
   - 다양한 시나리오 혼합 (일반 사용자 + 파워 유저)

3. **명확한 성공 기준 설정**
   ```javascript
   thresholds: {
       'http_req_duration': ['p(95)<800'],  // 구체적인 숫자
       'http_req_failed': ['rate<0.01'],    // 비즈니스 영향 고려
   }
   ```

4. **격리된 테스트 환경**
   - 운영 환경과 분리
   - 일관된 인프라 (Blue-Green 같은 구조 유지)
   - 테스트 데이터 정리 스크립트 준비

---

### 9.2 실무 체크리스트

**테스트 실행 전**
- [ ] 테스트 환경이 운영 환경과 유사한가? (DB, 캐시, 네트워크)
- [ ] 충분한 테스트 데이터가 준비되었는가?
- [ ] 모니터링 도구가 정상 작동하는가? (Grafana, Prometheus)
- [ ] 테스트 시나리오가 실제 사용 패턴을 반영하는가?
- [ ] 임계값(threshold)이 비즈니스 요구사항에 맞는가?

**테스트 실행 중**
- [ ] 실시간으로 메트릭 모니터링 (Grafana 대시보드)
- [ ] 에러 로그 확인 (애플리케이션, DB)
- [ ] 시스템 리소스 사용률 확인 (CPU, 메모리, 디스크)
- [ ] 예상치 못한 동작 발견 시 즉시 중단

**테스트 실행 후**
- [ ] 결과 분석 및 보고서 작성
- [ ] 병목 지점 식별 및 개선 방안 도출
- [ ] 다음 테스트를 위한 개선 사항 기록
- [ ] 테스트 환경 정리 (데이터 삭제, 리소스 해제)

---

### 9.3 일반적인 실수와 해결책

| 실수 | 문제점 | 해결책 |
|-----|-------|-------|
| **Think time 없이 테스트** | 비현실적으로 높은 부하 | `sleep()` 추가로 사용자 행동 모방 |
| **Cold Start 미고려** | 초기 응답 시간 왜곡 | Warm-up 단계 추가 |
| **단일 엔드포인트만 테스트** | 전체 시스템 병목 미발견 | 다양한 API 혼합 시나리오 |
| **고정된 테스트 데이터** | 캐시 히트율 과도하게 높음 | 동적 데이터 생성 |
| **에러 무시** | 실패한 요청도 성공으로 간주 | `check()` 함수로 검증 |

**안티패턴 예시**:
```javascript
// ❌ 나쁜 예: 모든 사용자가 동일한 행동
export default function() {
    http.get('http://api/posts/1'); // 항상 게시글 1번 조회
}

// ✅ 좋은 예: 다양한 행동 패턴
export default function() {
    let randomPostId = Math.floor(Math.random() * 1000) + 1;
    http.get(`http://api/posts/${randomPostId}`);
    sleep(Math.random() * 3 + 1); // 1~4초 랜덤 대기
}
```

---

### 9.4 성능 최적화 우선순위

테스트 결과를 바탕으로 다음 순서로 최적화:

1. **데이터베이스 최적화** (가장 큰 영향)
   - 슬로우 쿼리 개선
   - 인덱스 추가
   - 쿼리 튜닝 (N+1 문제 해결)

2. **캐싱 전략** (빠른 효과)
   - Redis 캐싱 적용 (조회 API)
   - 캐시 무효화 전략 수립
   - CDN 활용 (정적 파일)

3. **애플리케이션 로직**
   - 비동기 처리 (Kafka 이벤트)
   - 불필요한 연산 제거
   - Connection Pool 튜닝

4. **인프라 확장**
   - 수평 확장 (Pod 증설)
   - DB Read Replica
   - 로드 밸런서 최적화

---

### 9.5 Threadly 프로젝트 맞춤 권장사항

1. **Blue-Green 배포 검증**
   ```javascript
   // 배포 중에도 성능 저하 없는지 확인
   export let options = {
       scenarios: {
           during_deployment: {
               executor: 'constant-vus',
               vus: 100,
               duration: '10m', // 배포 시간 동안 지속
           },
       },
   };
   ```

2. **Kafka Consumer Lag 모니터링**
   - 테스트 중 Kafka Consumer Lag 추이 관찰
   - 임계값 초과 시 Consumer 인스턴스 증설 검토

3. **WebSocket 연결 관리**
   - 동시 연결 수 제한 확인 (notification-service)
   - 연결 끊김 후 재연결 로직 검증

4. **JWT 토큰 갱신 테스트**
   - 장시간 테스트 시 토큰 만료 대응
   - Refresh Token 플로우 검증

---

## 10. 참고 자료

### 공식 문서
- [K6 공식 문서](https://k6.io/docs/)
- [Grafana K6 Examples](https://github.com/grafana/k6-example-scripts)

### Threadly 관련 문서
- [Threadly Platform Architecture](../THREADLY_PLATFORM_ARCHITECTURE.md)
- [기존 통합 테스트](./test_wiki_guide.md)

### 추가 학습 자료
- Martin Kleppmann, "Designing Data-Intensive Applications"
- [AWS Well-Architected Framework - Performance Efficiency](https://aws.amazon.com/architecture/well-architected/)

---

## 결론

K6를 활용한 성능 테스트는 Threadly MSA 프로젝트의 안정성과 확장성을 보장하는 핵심 전략입니다.

**핵심 요약**:
1. **기존 JUnit 통합 테스트**: 기능 정확성 검증
2. **K6 성능 테스트**: 부하, 스트레스, 확장성 검증
3. **실무 시나리오 반영**: 90:10 읽기/쓰기 비율, Think time 추가
4. **MSA 특화 테스트**: Kafka 이벤트 지연, 서비스 간 통신 측정
5. **지속적 개선**: 테스트 → 분석 → 최적화 → 재테스트

**다음 단계**:
- [ ] 로컬 환경에서 기본 부하 테스트 실행
- [ ] CI/CD 파이프라인에 성능 테스트 통합
- [ ] 주기적인 성능 리그레션 테스트 자동화
- [ ] 프로덕션 배포 전 필수 검증 항목으로 설정

이 가이드를 바탕으로 Threadly 프로젝트의 성능 목표를 달성하고, 사용자에게 안정적인 서비스를 제공할 수 있습니다.
