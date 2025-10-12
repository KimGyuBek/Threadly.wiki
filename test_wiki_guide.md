# Threadly 테스트 가이드

> 포트폴리오 프로젝트 - Threadly의 테스트 전략 및 구현 가이드

## 목차
- [개요](#개요)
- [테스트 전략](#테스트-전략)
- [프로젝트 테스트 구조](#프로젝트-테스트-구조)
- [테스트 레이어별 접근법](#테스트-레이어별-접근법)
- [주요 테스트 패턴](#주요-테스트-패턴)
- [통합 테스트 전략](#통합-테스트-전략)
- [테스트 베스트 프랙티스](#테스트-베스트-프랙티스)

---

## 개요

### 테스트 통계
- **Threadly-Service**: 70개 테스트 파일, 500+ 테스트 메서드
- **Notification-Service**: 13개 테스트 파일, 95개 테스트 메서드
- **테스트 프레임워크**: JUnit 5, Spring Boot Test, Mockito, AssertJ
- **통합 테스트**: Redis, PostgreSQL, MongoDB, Kafka

### 테스트 철학
> "실제 통합 환경에서 테스트하고, 최소한으로 Mocking하며, 철저하게 검증한다"

Threadly 프로젝트는 실제 인프라(Redis, DB, Kafka)를 사용한 통합 테스트를 중심으로, 신뢰성 높은 테스트 환경을 구축했습니다.

---

## 테스트 전략

### 1. 테스트 피라미드

```
        ┌─────────────┐
        │  Scenario   │  (End-to-End 사용자 시나리오)
        │   Tests     │
        └─────────────┘
       ┌───────────────┐
       │  Integration  │  (API + Infrastructure)
       │     Tests     │
       └───────────────┘
      ┌─────────────────┐
      │   Unit Tests    │  (도메인 로직, 유틸리티)
      └─────────────────┘
```

#### 각 레벨의 역할

**Unit Tests (30%)**
- 도메인 로직 검증
- 유틸리티 함수 테스트
- 비즈니스 규칙 검증
- 빠른 피드백 제공

**Integration Tests (60%)**
- API 엔드포인트 테스트
- 실제 인프라 통합 (Redis, DB)
- 트랜잭션 경계 검증
- 권한 및 인증 검증

**Scenario Tests (10%)**
- 실제 사용자 워크플로우
- 다단계 작업 시나리오
- 토큰 갱신, 로그인 차단 등

### 2. 테스트 범위

| 영역 | 테스트 타입 | 커버리지 |
|-----|-----------|---------|
| **인증/인가** | API Integration, Scenario | JWT, 토큰 갱신, 로그인 제한 |
| **팔로우** | API Integration | 공개/비공개 계정, 요청 승인/거절 |
| **게시글** | API Integration, Domain | CRUD, 좋아요, 댓글, 조회수 |
| **사용자 프로필** | API Integration | 프로필 생성/수정, 이미지 업로드 |
| **알림** | API Integration, Kafka | 실시간 알림, 커서 페이지네이션 |
| **배치 작업** | Batch Integration | 데이터 정리, 삭제 작업 |

---

## 프로젝트 테스트 구조

### Threadly-Service

```
threadly-service/
├── threadly-apps/
│   ├── app-api/src/test/
│   │   ├── auth/                    # 인증/인가 (11 files)
│   │   ├── follow/                  # 팔로우 기능 (9 files)
│   │   ├── post/                    # 게시글 (25+ files)
│   │   │   ├── controller/
│   │   │   ├── comment/
│   │   │   ├── like/
│   │   │   └── image/
│   │   ├── user/                    # 사용자 프로필 (10+ files)
│   │   ├── scenario/                # 시나리오 테스트 (3 files)
│   │   └── BaseApiTest.java         # 테스트 베이스 클래스
│   │
│   └── app-batch/src/test/
│       └── job/                     # 배치 작업 (6 files)
│
├── threadly-adapters/
│   └── adapter-redis/src/test/      # Redis 통합 (4 files)
│
├── threadly-core/
│   ├── core-domain/src/test/        # 도메인 로직 (2 files)
│   └── core-service/src/test/       # 서비스 레이어 (3 files)
│
└── threadly-commons/src/test/       # 유틸리티 (1 file)
```

### Notification-Service

```
notification-service/
├── notification-apps/
│   └── app-api/src/test/
│       ├── controller/              # 알림 API (9 files)
│       ├── security/                # 인증 (1 file)
│       ├── BaseApiTest.java
│       └── BaseNotificationApiTest.java
│
└── notification-adapters/
    └── adapter-redis/src/test/      # Redis 통합 (1 file)
```

---

## 테스트 레이어별 접근법

### 1. Unit Tests (단위 테스트)

#### 도메인 로직 테스트
**예시**: `PostTest.java`, `PostCommentTest.java`

```java
@Test
public void increaseViewCount_shouldAccumulateViewCount() {
    // Given
    Post post = Post.builder()
        .content("Test Post")
        .viewCount(10)
        .build();

    // When
    post.increaseViewCount(5);

    // Then
    assertThat(post.getViewCount()).isEqualTo(15);
}
```

**특징**:
- 순수 도메인 로직만 테스트
- 외부 의존성 없음
- 빠른 실행 속도

#### 유틸리티 테스트
**예시**: `RandomUtilsTest.java`

```java
@Test
public void generateUUID_shouldReturnValidUUID() {
    String uuid = RandomUtils.generateUUID();

    assertThat(uuid).isNotNull();
    assertThat(uuid).matches("[a-f0-9\\-]{36}");
}
```

### 2. Integration Tests (통합 테스트)

#### API 통합 테스트
**예시**: `LoginTest.java`

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
class LoginTest extends BaseApiTest {

    @Test
    public void login_shouldSucceed_whenUserExistsAndCorrectPassword() {
        // Given: Fixture에서 사용자 로드
        userFixtureLoader.load("/users/user-email-verified.json");

        // When: 로그인 요청
        CommonResponse<LoginTokenApiResponse> response =
            sendLoginRequest(email, password, status().isOk());

        // Then: 토큰 검증
        assertThat(response.getData().accessToken()).isNotNull();
        assertThat(response.getData().refreshToken()).isNotNull();
    }
}
```

**특징**:
- 전체 Spring Context 로드
- MockMvc를 통한 HTTP 요청 시뮬레이션
- 실제 데이터베이스 트랜잭션
- `@DirtiesContext`로 테스트 간 격리

#### Redis 통합 테스트
**예시**: `TokenRepositoryTest.java`

```java
@SpringBootTest(classes = {RedisTestApplication.class})
@ActiveProfiles("test")
class TokenRepositoryTest {

    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    @BeforeEach
    void clearRedis() {
        redisTemplate.getConnectionFactory()
            .getConnection().flushAll();
    }

    @Test
    public void upsertRefreshToken_shouldStoreNewToken() {
        // Given
        String userId = "user123";
        String oldToken = "old-refresh-token";
        String newToken = "new-refresh-token";

        // When
        tokenRepository.upsertRefreshToken(userId, oldToken, newToken, 3600L);

        // Then
        String stored = redisTemplate.opsForValue()
            .get("token:refresh:" + userId);
        assertThat(stored).isEqualTo(newToken);
    }
}
```

**특징**:
- 실제 Redis 인스턴스 사용 (TestContainers 또는 Embedded Redis)
- 각 테스트 전 데이터 초기화
- TTL 동작 검증

#### Kafka 통합 테스트
**예시**: `NotificationKafkaIntegrationTest.java`

```java
@Test
public void kafkaIntegration_PostLikeEvent_ShouldSaveToDatabase() {
    // Given: Kafka 이벤트 생성
    Map<String, Object> event = createPostLikeEvent(userId, postId);

    // When: Kafka로 이벤트 발행
    sendKafkaTest(accessToken, event, status().isOk());

    // Then: 비동기 처리 대기 후 DB 검증
    Awaitility.await()
        .atMost(10, TimeUnit.SECONDS)
        .untilAsserted(() -> {
            boolean exists = notificationRepository
                .existsByEventIdAndReceiverId(eventId, userId);
            assertThat(exists).isTrue();
        });
}
```

**특징**:
- Awaitility로 비동기 작업 검증
- Kafka → Consumer → DB 전체 플로우 테스트
- 이벤트 기반 아키텍처 검증

### 3. Batch Tests (배치 테스트)

**예시**: `PostHardDeleteDeletedStatusJobConfigTest.java`

```java
@SpringBatchTest
@SpringBootTest(classes = BatchApplication.class)
@TestPropertySource(properties = {
    "jwt.enabled=false",
    "ttl.enabled=false",
    "spring.batch.job.enabled=false"
})
class PostHardDeleteDeletedStatusJobConfigTest {

    @Autowired
    private JobLauncherTestUtils jobLauncherTestUtils;

    @Test
    public void hardDeleteJob_shouldDeleteExpiredDeletedPosts() {
        // Given: DELETED 상태 게시글 생성 (보관 기간 초과)
        LocalDateTime threshold = LocalDateTime.now()
            .minus(retentionPeriodDays, ChronoUnit.DAYS);
        createDeletedPosts(threshold.minusDays(1));

        // When: 배치 작업 실행
        JobExecution jobExecution = jobLauncherTestUtils.launchJob();

        // Then: 작업 성공 및 데이터 삭제 확인
        assertThat(jobExecution.getStatus()).isEqualTo(BatchStatus.COMPLETED);
        assertThat(postRepository.count()).isEqualTo(0);
    }
}
```

**특징**:
- `@SpringBatchTest`로 배치 환경 구성
- `JobLauncherTestUtils`로 작업 실행
- 보관 기간 기반 삭제 로직 검증

### 4. Scenario Tests (시나리오 테스트)

**예시**: `LoginScenarioTest.java`

```java
@Test
public void accessProtectedResource_shouldSucceed_afterTokenRefresh() {
    // 1. 로그인
    CommonResponse<LoginTokenApiResponse> loginResponse =
        sendLoginRequest(email, password, status().isOk());
    String accessToken = loginResponse.getData().accessToken();
    String refreshToken = loginResponse.getData().refreshToken();

    // 2. 토큰 만료 대기
    Thread.sleep(3000);

    // 3. 보호된 리소스 접근 (실패 예상)
    sendGetRequest(accessToken, "/api/users/me", status().isUnauthorized());

    // 4. 토큰 갱신
    CommonResponse<TokenReissueApiResponse> reissueResponse =
        sendPostRequest("", "/api/auth/reissue", status().isOk(),
            TokenReissueApiRequest.builder()
                .refreshToken(refreshToken)
                .build());
    String newAccessToken = reissueResponse.getData().accessToken();

    // 5. 새 토큰으로 재시도 (성공 예상)
    sendGetRequest(newAccessToken, "/api/users/me", status().isOk());
}
```

**특징**:
- 실제 사용자 워크플로우 재현
- 다단계 작업 검증
- 토큰 생명주기 전체 테스트

---

## 주요 테스트 패턴

### 1. Base Test 클래스 상속

#### 계층 구조
```
BaseApiTest (공통 HTTP 메서드, MockMvc, 인증)
├── BaseFollowApiTest (팔로우 헬퍼 메서드)
├── BasePostApiTest (게시글 헬퍼 메서드)
├── BaseMyProfileApiTest (프로필 헬퍼 메서드)
└── BaseUserApiTest (사용자 헬퍼 메서드)
```

#### BaseApiTest 주요 기능

```java
public abstract class BaseApiTest {

    @Autowired
    protected MockMvc mockMvc;

    @Autowired
    protected ObjectMapper objectMapper;

    @Autowired
    protected UserFixtureLoader userFixtureLoader;

    // 공통 요청 메서드
    protected <T> CommonResponse<T> sendGetRequest(
        String accessToken, String url, ResultMatcher status, Class<T> responseType
    ) {
        // MockMvc GET 요청 구현
    }

    protected <T> CommonResponse<T> sendPostRequest(
        String accessToken, String url, ResultMatcher status, Object body
    ) {
        // MockMvc POST 요청 구현
    }

    // 로그인 헬퍼
    protected String login(String email, String password) {
        CommonResponse<LoginTokenApiResponse> response =
            sendLoginRequest(email, password, status().isOk());
        return response.getData().accessToken();
    }
}
```

### 2. Fixture 기반 테스트 데이터 관리

#### JSON Fixture 파일
**파일**: `src/test/resources/users/user-email-verified.json`

```json
{
  "userId": "user-123",
  "email": "test@example.com",
  "password": "password123",
  "emailVerified": true,
  "status": "ACTIVE"
}
```

#### Fixture Loader 사용

```java
@BeforeEach
void setUp() {
    // 사용자 데이터 로드
    userFixtureLoader.load("/users/user-email-verified.json");

    // 게시글 데이터 로드
    postFixtureLoader.load("/posts/post-fixture.json");
}
```

**장점**:
- 테스트 데이터 재사용
- 가독성 향상
- 데이터 변경 시 JSON만 수정

### 3. Nested 테스트 구조

```java
@TestClassOrder(OrderAnnotation.class)
class FollowUserApiTest extends BaseFollowApiTest {

    @Order(1)
    @Nested
    @DisplayName("성공 케이스")
    class Success {

        @Test
        @DisplayName("공개 계정 팔로우 - 즉시 승인")
        public void followPublicAccount_shouldApproveImmediately() {
            // 테스트 구현
        }

        @Test
        @DisplayName("비공개 계정 팔로우 - 대기 상태")
        public void followPrivateAccount_shouldBePending() {
            // 테스트 구현
        }
    }

    @Order(2)
    @Nested
    @DisplayName("실패 케이스")
    class Failure {

        @Test
        @DisplayName("존재하지 않는 사용자")
        public void followNonExistentUser_shouldReturnNotFound() {
            // 테스트 구현
        }
    }
}
```

**장점**:
- 성공/실패 케이스 명확한 분리
- 테스트 리포트 가독성 향상
- 논리적 그룹화

### 4. 커서 기반 페이지네이션 테스트

```java
@Test
public void getPostList_shouldIterateAllPages_usingCursorPagination() {
    LocalDateTime cursorTimestamp = null;
    String cursorId = null;
    int totalCount = 0;

    // 모든 페이지 순회
    while (true) {
        CommonResponse<CursorPageApiResponse<PostDetails>> response =
            sendGetPostListRequest(accessToken, cursorTimestamp, cursorId, 10, status().isOk());

        totalCount += response.getData().content().size();

        // 마지막 페이지 확인
        if (response.getData().nextCursor().cursorTimestamp() == null) {
            break;
        }

        cursorTimestamp = response.getData().nextCursor().cursorTimestamp();
        cursorId = response.getData().nextCursor().cursorId();
    }

    assertThat(totalCount).isEqualTo(EXPECTED_POST_COUNT);
}
```

**검증 항목**:
- 전체 데이터 순회 가능
- 중복 없이 모든 항목 조회
- 마지막 페이지에서 nextCursor = null

### 5. 멱등성(Idempotency) 테스트

```java
@Test
public void likePost_shouldBeIdempotent() {
    // 동일한 요청 3회 실행
    for (int i = 0; i < 3; i++) {
        sendLikePostRequest(accessToken, postId, status().isOk());
    }

    // 좋아요 개수는 여전히 1
    CommonResponse<PostDetails> response =
        sendGetPostRequest(accessToken, postId, status().isOk());

    assertThat(response.getData().likeCount()).isEqualTo(1);
}
```

**멱등성 보장 대상**:
- 좋아요/좋아요 취소
- 팔로우/언팔로우
- 알림 읽음 처리
- 게시글 삭제

### 6. TTL 및 보관 기간 테스트

```java
@Test
public void loginAttempt_shouldAllowLogin_afterTtlExpires() {
    // 5회 실패로 로그인 차단
    for (int i = 0; i < 5; i++) {
        sendLoginRequest(email, "wrong-password", status().isUnauthorized());
    }

    // 차단 확인
    sendLoginRequest(email, "wrong-password", status().isTooManyRequests());

    // TTL 만료 대기 (5초)
    Thread.sleep(5200);

    // 차단 해제 확인
    sendLoginRequest(email, correctPassword, status().isOk());
}
```

**시간 기반 테스트**:
- 로그인 시도 제한 (TTL: 5분)
- 토큰 만료 (Access: 1시간, Refresh: 7일)
- 배치 작업 보관 기간 (DELETED 상태 30일)

### 7. 상태 기반 접근 제어 테스트

```java
@Test
public void likePost_shouldFail_whenPostDeleted() {
    CommonResponse<LikePostApiResponse> response =
        sendLikePostRequest(accessToken, DELETED_POST_ID, status().isBadRequest());

    assertThat(response.getCode())
        .isEqualTo(ErrorCode.POST_LIKE_NOT_ALLOWED.getCode());
}

@Test
public void getPost_shouldFail_whenPostBlocked() {
    CommonResponse response =
        sendGetPostRequest(accessToken, BLOCKED_POST_ID, status().isBadRequest());

    assertThat(response.getCode())
        .isEqualTo(ErrorCode.POST_BLOCKED.getCode());
}
```

**상태 전환 테스트**:
- User: ACTIVE → INACTIVE → DELETED
- Post: ACTIVE → DELETED / ARCHIVED / BLOCKED
- Follow: PENDING → APPROVED / REJECTED
- Image: TEMPORARY → CONFIRMED → DELETED

---

## 통합 테스트 전략

### 1. Redis 통합

#### 사용 사례
- **토큰 관리**: Access/Refresh 토큰 저장 및 블랙리스트
- **로그인 시도 제한**: 사용자별 실패 횟수 추적
- **게시글 조회수 중복 방지**: userId+postId 조합으로 24시간 내 중복 카운트 방지

#### 테스트 설정

```java
@SpringBootTest(classes = {RedisTestApplication.class})
@ActiveProfiles("test")
class TokenRepositoryTest {

    @Autowired
    private RedisTemplate<String, String> redisTemplate;

    @BeforeEach
    void clearRedis() {
        // 각 테스트 전 Redis 초기화
        redisTemplate.getConnectionFactory()
            .getConnection().flushAll();
    }
}
```

#### 주요 테스트
- 키 존재 여부 확인: `exists(key)`
- TTL 동작 검증: `getExpire(key)`
- 데이터 저장/조회: `opsForValue().set/get`
- 증가 연산: `opsForValue().increment`

### 2. PostgreSQL 통합

#### 사용 사례
- User, Post, PostComment, Follow 등 핵심 도메인 데이터
- 트랜잭션 경계 테스트
- JPA 연관관계 검증

#### 테스트 격리

```java
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
```

**효과**:
- 각 테스트 메서드 후 Spring Context 재생성
- 완전한 데이터베이스 초기화
- 테스트 간 격리 보장

**트레이드오프**:
- 느린 실행 속도 (Context 재시작 비용)
- 높은 신뢰성 (테스트 간 영향 없음)

### 3. MongoDB 통합 (Notification Service)

#### 사용 사례
- 알림 데이터 저장 (NoSQL 유연성)
- Polymorphic metadata 저장
- 커서 기반 페이지네이션

#### 테스트 패턴

```java
@BeforeEach
void setUp() {
    notificationRepository.deleteAll();
}

@Test
public void saveNotification_withPolymorphicMetadata() {
    // Given: PostLikeMeta 저장
    PostLikeMeta metadata = new PostLikeMeta("post-123");
    NotificationDoc notification = NotificationDoc.builder()
        .eventId("event-1")
        .receiverId("user-1")
        .notificationType(NotificationType.POST_LIKE)
        .metadata(metadata)
        .build();

    // When: MongoDB에 저장
    notificationRepository.save(notification);

    // Then: 조회 후 타입 캐스팅
    NotificationDoc found = notificationRepository
        .findByEventIdAndReceiverId("event-1", "user-1")
        .orElseThrow();

    assertThat(found.getMetadata()).isInstanceOf(PostLikeMeta.class);
    PostLikeMeta retrievedMeta = (PostLikeMeta) found.getMetadata();
    assertThat(retrievedMeta.getPostId()).isEqualTo("post-123");
}
```

**Jackson @JsonSubTypes 검증**:
- `POST_LIKE` → `PostLikeMeta`
- `COMMENT_ADDED` → `PostCommentMeta`
- `COMMENT_LIKE` → `CommentLikeMeta`
- `FOLLOW_REQUEST` → `FollowRequestMeta`
- `FOLLOW` → `FollowMeta`
- `FOLLOW_ACCEPT` → `FollowAcceptMeta`

### 4. Kafka 통합 (Notification Service)

#### 이벤트 플로우

```
Threadly Service (Producer)
    │
    ├─ POST_LIKE 이벤트 발행
    │
    ▼
Kafka Topic: notification-events
    │
    ▼
Notification Service (Consumer)
    │
    ├─ 이벤트 수신
    ├─ NotificationDoc 생성
    └─ MongoDB 저장
```

#### 비동기 테스트

```java
@Test
public void kafkaIntegration_bulkEvents_shouldProcessAll() {
    // Given: 10개 이벤트 생성
    List<Map<String, Object>> events = IntStream.range(0, 10)
        .mapToObj(i -> createPostLikeEvent("user-" + i, "post-" + i))
        .collect(Collectors.toList());

    // When: Kafka로 발행
    events.forEach(event ->
        sendKafkaTest(accessToken, event, status().isOk())
    );

    // Then: 비동기 처리 대기 (최대 30초)
    Awaitility.await()
        .atMost(30, TimeUnit.SECONDS)
        .untilAsserted(() -> {
            long count = notificationRepository.count();
            assertThat(count).isEqualTo(10);
        });
}
```

**Awaitility 패턴**:
- `atMost(duration)`: 최대 대기 시간
- `pollInterval(duration)`: 폴링 간격 (기본 100ms)
- `untilAsserted(assertion)`: 조건 만족 시 통과

---

## 테스트 베스트 프랙티스

### 1. 테스트 네이밍 컨벤션

**패턴**: `methodName_shouldExpectedBehavior_whenCondition`

**예시**:
```java
// ✅ 좋은 예
login_shouldSucceed_whenUserExistsAndCorrectPassword()
followUser_shouldFail_whenUserNotExists()
likePost_shouldBeIdempotent_whenUserLikesSamePostMultipleTimes()

// ❌ 나쁜 예
testLogin()
followTest()
likePostTest()
```

### 2. Given-When-Then 주석

```java
@Test
public void createPost_shouldSucceed_whenContentValid() {
    // Given: 인증된 사용자 및 유효한 게시글 데이터
    String accessToken = login(email, password);
    CreatePostRequest request = CreatePostRequest.builder()
        .content("Valid post content")
        .build();

    // When: 게시글 생성 요청
    CommonResponse<CreatePostResponse> response =
        sendCreatePostRequest(accessToken, request, status().isOk());

    // Then: 게시글 생성 성공 및 데이터 검증
    assertThat(response.getData().postId()).isNotNull();
    assertThat(response.getData().content()).isEqualTo("Valid post content");
}
```

### 3. 테스트 독립성 보장

#### DirtiesContext 사용

```java
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
```

#### BeforeEach 초기화

```java
@BeforeEach
void setUp() {
    // Repository 초기화
    notificationRepository.deleteAll();

    // Redis 초기화
    redisTemplate.getConnectionFactory()
        .getConnection().flushAll();

    // Fixture 로드
    userFixtureLoader.load("/users/user-email-verified.json");
}
```

### 4. 실패 메시지 명확화

```java
// ✅ 좋은 예
assertThat(response.getData().likeCount())
    .as("게시글 좋아요 개수는 1이어야 함")
    .isEqualTo(1);

assertThat(posts)
    .as("활성 상태 게시글만 조회되어야 함")
    .allMatch(post -> post.getStatus() == PostStatus.ACTIVE);

// ❌ 나쁜 예
assertThat(response.getData().likeCount()).isEqualTo(1);
```

### 5. 테스트 데이터 상수화

```java
public class TestConstants {
    public static final String VALID_EMAIL = "test@example.com";
    public static final String VALID_PASSWORD = "password123";
    public static final String INVALID_PASSWORD = "wrong-password";

    public static final String DELETED_POST_ID = "deleted-post-123";
    public static final String BLOCKED_POST_ID = "blocked-post-456";
    public static final String ARCHIVED_POST_ID = "archived-post-789";
}
```

### 6. 에러 케이스 명시적 검증

```java
@Test
public void createPost_shouldFail_whenContentTooLong() {
    // Given: 1000자 초과 콘텐츠
    String longContent = "a".repeat(1001);
    CreatePostRequest request = CreatePostRequest.builder()
        .content(longContent)
        .build();

    // When: 게시글 생성 요청
    CommonResponse response =
        sendCreatePostRequest(accessToken, request, status().isBadRequest());

    // Then: 에러 코드 및 메시지 검증
    assertThat(response.getCode())
        .isEqualTo(ErrorCode.INVALID_REQUEST.getCode());
    assertThat(response.getMessage())
        .contains("1000자 이하");
}
```

### 7. 성능 테스트 포함

```java
@Test
public void deleteAllNotifications_performanceTest() {
    // Given: 50개 알림 생성
    createMultipleNotifications(50);

    // When: 전체 삭제 실행 (시간 측정)
    long startTime = System.currentTimeMillis();
    deleteAllNotificationsRequest(accessToken, status().isOk());
    long endTime = System.currentTimeMillis();

    // Then: 1초 이내 완료
    assertThat(endTime - startTime)
        .as("50개 알림 삭제는 1초 이내 완료되어야 함")
        .isLessThan(1000);
}
```

### 8. 프라이버시 및 권한 검증

```java
@Test
public void getNotification_shouldFail_whenAccessingOtherUsersNotification() {
    // Given: 다른 사용자의 알림
    createTestNotification(OTHER_USER_ID);

    // When: 현재 사용자가 접근 시도
    CommonResponse response =
        getNotificationDetailsRequest(accessToken, eventId, status().isForbidden());

    // Then: 403 Forbidden
    assertThat(response.getCode())
        .isEqualTo(ErrorCode.ACCESS_DENIED.getCode());
}
```

---

## 테스트 실행

### 전체 테스트 실행

```bash
# Threadly-Service
cd threadly-service
./gradlew clean test

# Notification-Service
cd notification-service
./gradlew clean test
```

### 모듈별 테스트 실행

```bash
# API 모듈만
./gradlew :threadly-apps:app-api:test

# 배치 모듈만
./gradlew :threadly-apps:app-batch:test

# Redis 어댑터만
./gradlew :threadly-adapters:adapter-redis:test
```

### 특정 테스트 클래스 실행

```bash
./gradlew test --tests LoginTest
./gradlew test --tests "com.threadly.auth.controller.LoginTest"
```

### 테스트 리포트 확인

```
build/reports/tests/test/index.html
```

---

## 테스트 커버리지

### 목표
- **전체 라인 커버리지**: 70% 이상
- **API 엔드포인트**: 100% (모든 엔드포인트 테스트 존재)
- **도메인 로직**: 90% 이상
- **에러 케이스**: 주요 에러 시나리오 전체 커버

### 측정 도구
- JaCoCo (Java Code Coverage)

### 커버리지 확인

```bash
./gradlew test jacocoTestReport

# 리포트 위치
open build/reports/jacoco/test/html/index.html
```

---

## 결론

Threadly 프로젝트의 테스트 전략은 다음과 같은 특징을 가집니다:

### 강점
1. ✅ **실제 통합 환경 테스트** - Redis, DB, Kafka 모두 실제 인스턴스 사용
2. ✅ **최소 Mocking** - 인프라 계층은 Mocking 없이 테스트
3. ✅ **명확한 테스트 구조** - Base 클래스 상속, Nested 구조, Fixture 패턴
4. ✅ **포괄적인 커버리지** - API, 도메인, 배치, 시나리오 모두 커버
5. ✅ **한글 DisplayName** - 비즈니스 요구사항과 테스트 연결 명확

### 개선 가능한 영역
- 테스트 실행 속도 최적화 (DirtiesContext 최소화)
- 통합 테스트와 단위 테스트 분리 실행
- 성능 테스트 자동화 (JMeter 연동)
- 테스트 커버리지 가시화 (CI/CD 통합)

---

**관련 문서**:
- [전체 테스트 목록](./test_list.md)
- [ErrorCode 문서](./ErrorCode.md)
- [운영 서버 구성도](../threadly-service/infra/운영서버구성도.md)
