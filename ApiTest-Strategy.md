# Threadly ApiTest 전략 📋

> **Threadly 프로젝트의 핵심 테스트 전략**: MockMvc 기반 API 통합 테스트

## 목차
- [개요](#개요)
- [ApiTest란?](#apitest란)
- [왜 ApiTest인가?](#왜-apitest인가)
- [아키텍처](#아키텍처)
- [테스트 통계](#테스트-통계)
- [테스트 계층 구조](#테스트-계층-구조)
- [작성 가이드](#작성-가이드)
- [Best Practices](#best-practices)
- [FAQ](#faq)

---

## 개요

Threadly 프로젝트는 **43개의 ApiTest**를 보유하고 있으며, 이는 전체 테스트의 **81%**를 차지합니다.
ApiTest는 단순한 통합 테스트가 아닌, **프로젝트의 품질을 보장하는 핵심 전략**입니다.

### 핵심 통계
```
📊 테스트 현황
├─ 총 테스트 파일: 53개
├─ ApiTest: 43개 (81%)
├─ ScenarioTest: 3개 (6%)
├─ Base 클래스: 8개
└─ 기타 테스트: 7개 (13%)

🎯 도메인별 분포
├─ Post: 19개
├─ User: 13개
├─ Follow: 10개
├─ Auth: 6개
└─ Scenario: 3개

✅ 커버리지
└─ app-api: 89.2% (Instruction)
```

---

## ApiTest란?

### 정의
**ApiTest**는 Spring의 `MockMvc`를 사용하여 **HTTP API 엔드포인트부터 데이터베이스까지 전체 레이어를 검증**하는 통합 테스트입니다.

### 특징

#### ✅ **통합 테스트 (Integration Test)**
```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
public abstract class BaseApiTest {
    @Autowired
    public MockMvc mockMvc;  // HTTP 요청 시뮬레이션
}
```

- **전체 Spring 컨텍스트 로드**: 실제 운영 환경과 동일한 Bean 구성
- **실제 데이터베이스 사용**: H2 또는 Testcontainers 기반
- **실제 Redis 사용**: Embedded Redis 또는 Testcontainers
- **MockMvc 사용**: 실제 서버 구동 없이 HTTP 요청 시뮬레이션

#### 🎯 **테스트 범위**
```
HTTP Request (MockMvc)
    ↓
Controller Layer
    ↓
Service Layer
    ↓
Domain Layer
    ↓
Repository Layer
    ↓
Database (H2/PostgreSQL)
```

#### ⚡ **E2E Test와의 차이**

| 구분 | ApiTest (현재) | E2E Test |
|------|---------------|----------|
| **테스트 대상** | 백엔드 API | 전체 시스템 (FE + BE) |
| **HTTP** | MockMvc (시뮬레이션) | 실제 HTTP 서버 |
| **프론트엔드** | ❌ 없음 | ✅ 포함 (Playwright/Selenium) |
| **데이터베이스** | 테스트 DB | 스테이징 DB |
| **외부 API** | Mock/Stub | 실제 또는 스테이징 |
| **실행 속도** | ⚡ 빠름 (수 초) | 🐢 느림 (수 분) |
| **관점** | 개발자 (API 정확성) | 사용자 (시나리오 검증) |
| **CI/CD 적합성** | ✅ 매우 적합 | ⚠️ 선택적 실행 권장 |

> **결론**: ApiTest는 E2E가 아닌 **"API Layer Integration Test"**입니다.
> 하지만 높은 커버리지(89.2%)로 **실제 E2E 수준의 신뢰성**을 제공합니다.

---

## 왜 ApiTest인가?

### 1. **높은 신뢰성**
```java
// ❌ Unit Test - Mock 의존
@Test
void createPost_shouldSuccess() {
    when(postRepository.save(any())).thenReturn(post);
    // Mock이 실제 동작을 보장할까?
}

// ✅ ApiTest - 실제 환경
@Test
void createPost_shouldSuccess() throws Exception {
    // 실제 DB에 저장되는지 검증
    mockMvc.perform(post("/api/posts")
        .header("Authorization", "Bearer " + token)
        .content(requestBody))
        .andExpect(status().isCreated());

    // DB에서 실제 조회 가능
    PostEntity saved = postRepository.findById(postId).get();
    assertThat(saved.getContent()).isEqualTo("content");
}
```

### 2. **실제 환경 재현**
- ✅ **트랜잭션 경계 검증**: `@Transactional` 동작 확인
- ✅ **JPA 매핑 검증**: Entity ↔ DB 매핑 오류 사전 발견
- ✅ **직렬화/역직렬화**: JSON ↔ DTO 변환 검증
- ✅ **인증/인가**: Spring Security 필터 체인 동작 확인

### 3. **빠른 피드백**
```bash
# 평균 실행 시간
./gradlew test  # 전체 43개 ApiTest 약 15초
```

### 4. **유지보수성**
```java
// 계층화된 Base 클래스로 중복 제거
BaseApiTest
  ├─ BaseUserApiTest
  │   ├─ BaseMyProfileApiTest
  │   └─ BaseUserProfileApiTest
  ├─ BasePostApiTest
  │   └─ BasePostImageApiTest
  └─ BaseFollowApiTest

// 재사용 가능한 헬퍼 메서드
String accessToken = getAccessToken(email);
CommonResponse<CreatePostApiResponse> response =
    sendCreatePostRequest(accessToken, "content", images, status().isCreated());
```

### 5. **높은 커버리지**
```
📊 Jacoco Coverage Report
├─ app-api: 89.2% Instruction, 89.3% Line
├─ adapter-redis: 64.6%
└─ app-batch: 19.3%

💡 ApiTest 만으로 app-api 89% 달성!
```

---

## 아키텍처

### 전체 구조

```
┌─────────────────────────────────────────────────────────┐
│                     Test Execution                       │
│                                                          │
│  @SpringBootTest + @AutoConfigureMockMvc               │
│  ┌────────────────────────────────────────────────┐    │
│  │         MockMvc (HTTP Simulator)               │    │
│  └────────────────┬───────────────────────────────┘    │
│                   ↓                                      │
│  ┌────────────────────────────────────────────────┐    │
│  │         Spring MVC Layer                       │    │
│  │  • @RestController                             │    │
│  │  • @ExceptionHandler                           │    │
│  │  • Spring Security Filters                     │    │
│  └────────────────┬───────────────────────────────┘    │
│                   ↓                                      │
│  ┌────────────────────────────────────────────────┐    │
│  │         Service Layer                          │    │
│  │  • Business Logic                              │    │
│  │  • @Transactional                              │    │
│  └────────────────┬───────────────────────────────┘    │
│                   ↓                                      │
│  ┌────────────────────────────────────────────────┐    │
│  │         Domain Layer                           │    │
│  │  • Entities                                    │    │
│  │  • Value Objects                               │    │
│  └────────────────┬───────────────────────────────┘    │
│                   ↓                                      │
│  ┌────────────────────────────────────────────────┐    │
│  │         Repository Layer                       │    │
│  │  • JPA Repositories                            │    │
│  │  • Redis Repositories                          │    │
│  └────────────────┬───────────────────────────────┘    │
│                   ↓                                      │
│  ┌────────────────────────────────────────────────┐    │
│  │         Infrastructure                         │    │
│  │  • H2 Database (in-memory)                     │    │
│  │  • Embedded Redis                              │    │
│  └────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

### Base 클래스 계층 구조

```java
/**
 * 최상위 Base 클래스
 * 모든 ApiTest의 공통 기능 제공
 */
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
public abstract class BaseApiTest {
    @Autowired
    public MockMvc mockMvc;

    @Autowired
    public UserFixtureLoader userFixtureLoader;

    // 공통 헬퍼 메서드
    public String getAccessToken(String email) { ... }
    public <T> CommonResponse<T> sendGetRequest(...) { ... }
    public <T> CommonResponse<T> sendPostRequest(...) { ... }
    public <T> CommonResponse<T> sendPatchRequest(...) { ... }
    public <T> CommonResponse<T> sendDeleteRequest(...) { ... }
}

/**
 * 도메인별 Base 클래스
 * 특정 도메인의 공통 기능 제공
 */
public abstract class BasePostApiTest extends BaseApiTest {
    @Autowired
    private PostJpaRepository postJpaRepository;

    // Post 도메인 전용 헬퍼
    public CommonResponse<CreatePostApiResponse> sendCreatePostRequest(...) { ... }
    public CommonResponse<UpdatePostApiResponse> sendUpdatePostRequest(...) { ... }
    public void validatePostStatus(String postId, PostStatus expectedStatus) { ... }
}

/**
 * 구체적인 테스트 클래스
 */
@DisplayName("게시글 생성 API 테스트")
class CreatePostApiTest extends BasePostApiTest {
    @Test
    void createPost_shouldSuccess() throws Exception {
        // 실제 테스트 로직
    }
}
```

---

## 테스트 통계

### 커버리지 분석 (Jacoco)

```
📊 Module Coverage Report

┌─────────────────────────────┬──────────────┬─────────┬────────┐
│ Module                      │ Instruction  │ Branch  │ Line   │
├─────────────────────────────┼──────────────┼─────────┼────────┤
│ ✅ app-api (ApiTest 중심)   │ 89.2%        │ 76.9%   │ 89.3%  │
│ ✅ adapter-redis            │ 64.6%        │ 0.0%    │ 60.5%  │
│ ⚠️ app-batch                │ 19.3%        │ 5.6%    │ 24.2%  │
│ 🚨 core-domain              │ 11.7%        │ 8.3%    │ 16.5%  │
│ 🚨 core-service             │ 10.0%        │ 17.5%   │ 9.1%   │
│ 🚨 commons                  │ 0.6%         │ 0.0%    │ 0.5%   │
│ 🚨 adapter-persistence      │ 0.0%         │ 0.0%    │ 0.0%   │
└─────────────────────────────┴──────────────┴─────────┴────────┘

💡 Insight: ApiTest만으로 app-api 모듈 89% 커버리지 달성
```

### ApiTest 분포

```
📂 Domain Coverage

Post Domain (19개)
├─ CreatePostApiTest
├─ UpdatePostApiTest
├─ DeletePostApiTest
├─ GetPostApiTest
├─ LikePostApiTest
├─ DeletePostLikeApiTest
├─ GetPostLikeApiTest
├─ CreatePostCommentApiTest
├─ UpdatePostCommentApiTest
├─ GetPostCommentApiTest
├─ CreatePostCommentLikeApiTest
├─ DeletePostCommentLikeApiTest
├─ GetPostCommentLikeApiTest
├─ IncreaseViewCountApiTest
├─ UpdatePostStatusApiTest
├─ UploadPostImageValidateApiTest
├─ CreatePostWithImageTest
├─ BasePostApiTest
└─ BasePostImageApiTest

User Domain (13개)
├─ GetMyProfileApiTest
├─ CreateMyProfileApiTest
├─ UpdateMyProfileApiTest
├─ ValidateMyProfileApiTest
├─ UploadProfileImageApiTest
├─ ChangePasswordApiTest
├─ WithdrawMyAccountApiTest
├─ DeactivateMyAccountApiTest
├─ GetUserProfileApiTest
├─ BaseMyProfileApiTest
├─ BaseProfileImageApiTest
├─ BaseUserProfileApiTest
└─ BaseUserApiTest

Follow Domain (10개)
├─ FollowUserApiTest
├─ UnfollowApiTest
├─ HandleFollowRequestApiTest
├─ CancelFollowRequestApiTest
├─ RemoveFollowerApiTest
├─ GetFollowersApiTest
├─ GetFollowingsApiTest
├─ GetFollowRequestsApiTest
├─ GetFollowStatsApiTest
└─ BaseFollowApiTest

Auth Domain (6개)
├─ JwtApiTest
├─ LoginTest
├─ LogoutTest
├─ UserReAuthenticationTest
├─ LoginAttemptLimiterTest
└─ AuthManagerTest

Scenario Tests (3개)
├─ LoginScenarioTest
├─ LogoutScenarioTest
└─ PasswordVerificationScenarioTest
```

---

## 테스트 계층 구조

### 1단계: BaseApiTest (공통 인프라)

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
@AutoConfigureMockMvc
@ActiveProfiles("test")
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)
public abstract class BaseApiTest {

    @Autowired
    public MockMvc mockMvc;

    @Autowired
    public UserFixtureLoader userFixtureLoader;

    @Autowired
    private ObjectMapper objectMapper;

    public static final String PASSWORD = "1234";

    /**
     * 기본 사용자 데이터 로드
     */
    @BeforeEach
    public void setUpDefaultUser() {
        userFixtureLoader.load("/users/user-email-verified.json");
        userFixtureLoader.load("/users/user-email-not-verified.json");
        userFixtureLoader.load("/users/no-profile-user.json", INCOMPLETE_PROFILE);
    }

    /**
     * 로그인 후 accessToken 추출
     */
    public String getAccessToken(String email) throws Exception {
        CommonResponse<LoginTokenApiResponse> loginResponse =
            sendLoginRequest(email, PASSWORD, new TypeReference<>() {}, status().isOk());
        return loginResponse.getData().accessToken();
    }

    /**
     * GET 요청 전송
     */
    public <T> CommonResponse<T> sendGetRequest(
        String accessToken,
        String path,
        ResultMatcher expectedStatus,
        TypeReference<CommonResponse<T>> typeRef
    ) throws Exception {
        String bearerToken = "Bearer " + accessToken;

        HttpHeaders headers = new HttpHeaders();
        headers.set("Authorization", bearerToken);
        headers.set("Accept-Charset", "utf-8");

        MvcResult result = mockMvc.perform(
            get(path).headers(headers)
        ).andExpect(expectedStatus).andReturn();

        return getResponse(result, typeRef);
    }

    // POST, PATCH, DELETE 메서드들...
}
```

### 2단계: Domain Base (도메인 특화)

```java
/**
 * Post 도메인 전용 Base 클래스
 */
public abstract class BasePostApiTest extends BaseApiTest {

    @Autowired
    private PostJpaRepository postJpaRepository;

    /**
     * 게시글 생성 요청
     */
    public CommonResponse<CreatePostApiResponse> sendCreatePostRequest(
        String accessToken,
        String content,
        List<ImageRequest> images,
        ResultMatcher expectedStatus
    ) throws Exception {
        String requestBody = generateRequestBody(
            new CreatePostRequest(content, images)
        );

        Map<String, String> headers = new HashMap<>();
        headers.put("Authorization", "Bearer " + accessToken);

        return sendPostRequest(
            requestBody,
            "/api/posts",
            expectedStatus,
            new TypeReference<>() {},
            headers
        );
    }

    /**
     * 게시글 상태 검증 (DB 직접 조회)
     */
    public void validatePostStatus(String postId, PostStatus expectedStatus) {
        PostEntity postEntity = postJpaRepository.findById(postId).get();
        assertThat(postEntity.getStatus()).isEqualTo(expectedStatus);
    }

    // 기타 Post 관련 헬퍼 메서드들...
}
```

### 3단계: Concrete Test (구체적 테스트)

```java
/**
 * 게시글 생성 API 테스트
 */
@DisplayName("게시글 생성 API 테스트")
@TestClassOrder(ClassOrderer.OrderAnnotation.class)
class CreatePostApiTest extends BasePostApiTest {

    @Order(1)
    @Nested
    @DisplayName("성공 케이스")
    class Success {

        @DisplayName("정상적으로 작성되면 요청한 content가 응답에 포함된다")
        @Test
        void createPost_shouldReturnCreatedContent_whenValidInput()
            throws Exception {
            // given
            String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);
            String content = "테스트 게시글입니다";

            // when
            CommonResponse<CreatePostApiResponse> response =
                sendCreatePostRequest(
                    accessToken,
                    content,
                    List.of(),
                    status().isCreated()
                );

            // then
            assertThat(response.getData().content()).isEqualTo(content);
            assertThat(response.isSuccess()).isTrue();
        }
    }

    @Order(2)
    @Nested
    @DisplayName("실패 케이스")
    class Fail {

        @DisplayName("게시글 내용이 비어있을 경우 400 BadRequest")
        @Test
        void createPost_shouldReturnBadRequest_whenContentIsBlank()
            throws Exception {
            // given
            String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);

            // when
            CommonResponse<CreatePostApiResponse> response =
                sendCreatePostRequest(
                    accessToken,
                    "",
                    List.of(),
                    status().isBadRequest()
                );

            // then
            assertThat(response.getCode())
                .isEqualTo(ErrorCode.INVALID_REQUEST.getCode());
        }

        @DisplayName("게시글 내용이 최대 길이 초과 시 400 BadRequest")
        @Test
        void createPost_shouldReturnBadRequest_whenContentExceedsMaxLength()
            throws Exception {
            // given
            String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);
            String content = "a".repeat(1001);  // 최대 1000자

            // when
            CommonResponse<CreatePostApiResponse> response =
                sendCreatePostRequest(
                    accessToken,
                    content,
                    List.of(),
                    status().isBadRequest()
                );

            // then
            assertThat(response.getCode())
                .isEqualTo(ErrorCode.INVALID_REQUEST.getCode());
        }
    }
}
```

---

## 작성 가이드

### Step 1: 적절한 Base 클래스 선택

```java
// User 관련 테스트
class MyNewUserApiTest extends BaseUserApiTest { }

// Post 관련 테스트
class MyNewPostApiTest extends BasePostApiTest { }

// Follow 관련 테스트
class MyNewFollowApiTest extends BaseFollowApiTest { }

// 새로운 도메인이라면 BaseApiTest 직접 상속
class MyNewDomainApiTest extends BaseApiTest { }
```

### Step 2: 테스트 구조화

```java
@DisplayName("명확한 테스트 설명")
@TestClassOrder(ClassOrderer.OrderAnnotation.class)
class MyApiTest extends BaseApiTest {

    @Order(1)
    @Nested
    @DisplayName("성공 케이스")
    class Success {
        @Test
        void 테스트_메서드명_should동작_when조건() { }
    }

    @Order(2)
    @Nested
    @DisplayName("실패 케이스")
    class Fail {
        @Test
        void 테스트_메서드명_shouldFail_when조건() { }
    }
}
```

### Step 3: Given-When-Then 패턴

```java
@Test
void updateProfile_shouldSuccess_whenValidInput() throws Exception {
    // given: 테스트 준비
    String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);
    String newNickname = "새로운닉네임";

    // when: 실제 동작
    CommonResponse<UpdateProfileApiResponse> response =
        sendUpdateProfileRequest(accessToken, newNickname, status().isOk());

    // then: 검증
    assertThat(response.isSuccess()).isTrue();
    assertThat(response.getData().nickname()).isEqualTo(newNickname);

    // 추가: DB 직접 검증 (선택적)
    UserEntity user = userRepository.findByEmail(EMAIL_VERIFIED_USER_1).get();
    assertThat(user.getUserProfile().getNickname()).isEqualTo(newNickname);
}
```

### Step 4: 실패 케이스 작성

```java
@Nested
@DisplayName("실패 케이스")
class Fail {

    @Test
    @DisplayName("인증되지 않은 사용자는 401 Unauthorized")
    void shouldReturn401_whenUnauthorized() throws Exception {
        // given
        String invalidToken = "invalid.token.here";

        // when
        CommonResponse response = sendGetRequest(
            invalidToken,
            "/api/posts",
            status().isUnauthorized()
        );

        // then
        validateFailResponse(response, ErrorCode.UNAUTHORIZED);
    }

    @Test
    @DisplayName("필수 파라미터 누락 시 400 BadRequest")
    void shouldReturn400_whenMissingRequiredParam() throws Exception {
        // given
        String accessToken = getAccessToken(EMAIL_VERIFIED_USER_1);

        // when
        CommonResponse response = sendCreatePostRequest(
            accessToken,
            null,  // content 누락
            List.of(),
            status().isBadRequest()
        );

        // then
        assertThat(response.getCode())
            .isEqualTo(ErrorCode.INVALID_REQUEST.getCode());
    }
}
```

---

## Best Practices

### ✅ DO: 권장 사항

#### 1. **명확한 테스트 이름**
```java
// ✅ Good
@Test
void createPost_shouldReturnCreated_whenValidInput() { }

// ❌ Bad
@Test
void test1() { }
```

#### 2. **Base 클래스 활용**
```java
// ✅ Good: 재사용 가능한 헬퍼 메서드
String accessToken = getAccessToken(email);
CommonResponse response = sendCreatePostRequest(accessToken, content, ...);

// ❌ Bad: 중복 코드
mockMvc.perform(post("/api/posts")
    .header("Authorization", "Bearer " + token)
    .content(requestBody))
    .andExpect(status().isCreated());
```

#### 3. **Fixture 활용**
```java
// ✅ Good: JSON fixture 사용
userFixtureLoader.load("/users/user-email-verified.json");

// ❌ Bad: 하드코딩
User user = User.builder()
    .email("test@test.com")
    .password("encoded_password_here")
    .build();
```

#### 4. **DB 직접 검증 (중요한 경우)**
```java
// ✅ Good: API + DB 이중 검증
CommonResponse<CreatePostApiResponse> response =
    sendCreatePostRequest(accessToken, content, ...);

PostEntity savedPost = postRepository.findById(response.getData().postId()).get();
assertThat(savedPost.getStatus()).isEqualTo(PostStatus.PUBLISHED);
```

#### 5. **계층화된 Nested 테스트**
```java
// ✅ Good: 구조화된 테스트
@Nested
@DisplayName("게시글 생성")
class CreatePost {
    @Nested
    @DisplayName("성공")
    class Success { }

    @Nested
    @DisplayName("실패")
    class Fail { }
}
```

### ❌ DON'T: 피해야 할 것

#### 1. **과도한 Mocking**
```java
// ❌ Bad: ApiTest에서 Mock 사용
@MockBean
private PostService postService;

@Test
void test() {
    when(postService.create(any())).thenReturn(post);
    // ApiTest의 목적은 실제 통합 검증!
}
```

#### 2. **테스트 간 의존성**
```java
// ❌ Bad: 테스트 순서에 의존
static String createdPostId;

@Test
@Order(1)
void createPost() {
    createdPostId = response.getData().postId();
}

@Test
@Order(2)
void updatePost() {
    // createdPostId 사용 - 순서 의존!
}
```

#### 3. **하드코딩된 데이터**
```java
// ❌ Bad
String email = "test@test.com";

// ✅ Good
String email = EMAIL_VERIFIED_USER_1;  // 상수 사용
```

#### 4. **불충분한 검증**
```java
// ❌ Bad: HTTP 상태만 확인
mockMvc.perform(post("/api/posts"))
    .andExpect(status().isCreated());

// ✅ Good: 응답 데이터까지 검증
CommonResponse<CreatePostApiResponse> response =
    sendCreatePostRequest(...);
assertThat(response.getData().content()).isEqualTo(expectedContent);
assertThat(response.getData().authorId()).isEqualTo(userId);
```

---

## FAQ

### Q1. ApiTest와 Unit Test의 차이는?

**ApiTest (Integration Test)**
- 전체 레이어 검증 (Controller → DB)
- 실제 Spring 컨텍스트 사용
- 실제 DB/Redis 사용
- 느림 (수 초)
- 높은 신뢰성

**Unit Test**
- 단일 클래스/메서드 검증
- Mock 의존성 사용
- 빠름 (밀리초)
- 낮은 신뢰성 (통합 문제 미발견)

### Q2. 왜 Unit Test보다 ApiTest가 많나요?

**1. 높은 투자 대비 효과 (ROI)**
```
Unit Test: 100줄 작성 → 단일 메서드만 검증
ApiTest: 50줄 작성 → 전체 레이어 검증
```

**2. 실제 버그는 통합 지점에서 발생**
- JPA 매핑 오류
- 트랜잭션 경계 문제
- JSON 직렬화 오류
- 인증/인가 필터 문제

**3. 유지보수 비용**
```java
// Service 메서드 시그니처 변경 시
// Unit Test: 10개 파일 수정 필요
// ApiTest: 수정 불필요 (인터페이스만 동일하면 OK)
```

### Q3. E2E Test는 없나요?

현재는 **ApiTest로 충분한 커버리지(89%)**를 확보하고 있습니다.

**E2E Test 추가 고려 시점:**
- 프론트엔드 개발 완료 후
- 복잡한 UI 인터랙션 검증 필요 시
- 스테이징 환경 구축 후

**현재 전략:**
```
ApiTest (89% 커버리지) + Manual QA = 충분한 품질 보장
```

### Q4. 모든 API에 ApiTest가 필요한가요?

**필수 (High Priority):**
- ✅ 인증/인가 관련 (JWT, Login)
- ✅ 핵심 비즈니스 로직 (Post CRUD, Follow)
- ✅ 금융/결제 관련
- ✅ 데이터 정합성 중요한 API

**선택 (Medium Priority):**
- ⚠️ 단순 조회 API
- ⚠️ Admin 전용 API

**불필요 (Low Priority):**
- ❌ Health Check
- ❌ Static Resources

### Q5. ApiTest 실행이 느린데 어떻게 하나요?

**병렬 실행:**
```gradle
test {
    maxParallelForks = Runtime.runtime.availableProcessors()
}
```

**선택적 실행:**
```bash
# 특정 도메인만
./gradlew test --tests "*Post*ApiTest"

# Smoke Test (핵심만)
./gradlew test --tests "*CreatePostApiTest" --tests "*LoginTest"
```

**CI/CD 전략:**
```yaml
# PR 단계: 전체 실행
- name: Run All Tests
  run: ./gradlew test

# 커밋 푸시 시: Smoke Test만
- name: Run Smoke Tests
  run: ./gradlew test --tests "*Smoke*"
```

### Q6. ApiTest에서 외부 API는 어떻게 처리하나요?

**Mock 사용 (권장):**
```java
@MockBean
private S3Client s3Client;

@Test
void uploadImage_shouldSuccess() {
    // S3는 Mock, 나머지는 실제
    when(s3Client.putObject(any())).thenReturn(response);
}
```

**Testcontainers (대안):**
```java
@Container
private static final LocalStackContainer localstack =
    new LocalStackContainer()
        .withServices(S3);
```

### Q7. 테스트 데이터는 어떻게 관리하나요?

**Fixture 파일 사용:**
```json
// src/test/resources/users/user-email-verified.json
{
  "email": "verified@test.com",
  "password": "1234",
  "emailVerified": true,
  "status": "ACTIVE"
}
```

**FixtureLoader로 로드:**
```java
@BeforeEach
void setUp() {
    userFixtureLoader.load("/users/user-email-verified.json");
}
```

**장점:**
- 재사용 가능
- 버전 관리
- 가독성 높음

---

## 관련 문서

- [테스트 목록 전체 보기](test_list.md)
- [테스트 위키 가이드](test_wiki_guide.md)
- [Jacoco 커버리지 리포트](../threadly-service/build/reports/jacoco/)

---

## 기여하기

새로운 ApiTest 추가 시:
1. 적절한 Base 클래스 상속
2. Given-When-Then 패턴 준수
3. 성공/실패 케이스 모두 작성
4. [테스트 목록](test_list.md)에 문서화

---

**마지막 업데이트**: 2025-10-12
**작성자**: Threadly Team
**커버리지**: 89.2% (app-api)
