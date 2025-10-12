# Threadly 테스트 데이터 관리 전략 📦

> **Fixture 기반의 체계적인 테스트 데이터 관리**

## 목차
- [개요](#개요)
- [아키텍처](#아키텍처)
- [디렉토리 구조](#디렉토리-구조)
- [핵심 컴포넌트](#핵심-컴포넌트)
- [사용 방법](#사용-방법)
- [실전 예시](#실전-예시)
- [솔직한 평가](#솔직한-평가)
- [Best Practices](#best-practices)
- [FAQ](#faq)

---

## 개요

### 테스트 데이터 관리 철학

> **"실제 데이터와 유사한 Fixture로 재사용 가능하고 일관된 테스트 환경 구축"**

Threadly 프로젝트는 **JSON 기반 Fixture** 시스템으로 테스트 데이터를 관리합니다.
이를 통해 **높은 재사용성**, **버전 관리 가능**, **실제 데이터 재현**을 동시에 달성했습니다.

### 핵심 통계

```
📊 Fixture 현황
├─ JSON 파일: 73개
├─ 문서 파일 (.md): 27개
├─ FixtureLoader: 5개
├─ FixtureDto: 5개
└─ FixtureMapper: 5개

🎯 데이터 규모
├─ Users: 100명 (1,600줄 JSON)
├─ Posts: 100개+ (660줄 JSON)
├─ Comments: 다수
├─ Likes: 다수
└─ Follows: 다수

📁 디렉토리 구조
src/test/
├─ resources/fixtures/     (JSON 데이터)
│   ├─ users/
│   └─ posts/
└─ java/.../testsupport/   (로딩 코드)
    ├─ dto/
    ├─ fixture/
    └─ mapper/
```

### 왜 JSON Fixture인가?

#### ✅ **장점**
1. **재사용성**: 한 번 정의한 데이터를 여러 테스트에서 사용
2. **버전 관리**: Git으로 데이터 변경 이력 추적
3. **가독성**: JSON 형식으로 데이터 구조 명확
4. **일관성**: 모든 테스트가 동일한 기준 데이터 사용
5. **실제 재현**: 운영 환경과 유사한 데이터로 테스트

#### ⚠️ **단점** (뒤에서 상세히 다룸)
1. 초기 설정 비용
2. 파일 관리 복잡도
3. 의존성 관리 필요

---

## 아키텍처

### 전체 데이터 플로우

```
┌─────────────────────────────────────────────────────────────┐
│                    Test Execution Flow                       │
└─────────────────────────────────────────────────────────────┘

1️⃣ JSON Fixture 파일
   ↓
   📄 /fixtures/users/user-fixture.json
   📄 /fixtures/posts/post-fixture.json

2️⃣ FixtureLoader (파일 읽기)
   ↓
   🔧 FixtureLoader.load(path, TypeReference)
   └─ Jackson ObjectMapper로 JSON → DTO 변환

3️⃣ FixtureDto (중간 데이터 객체)
   ↓
   📦 UserFixtureDto
   📦 PostFixtureDto

4️⃣ FixtureMapper (DTO → Domain 변환)
   ↓
   🔄 UserFixtureMapper.toUser()
   🔄 PostFixtureMapper.toPost()

5️⃣ Domain Entity
   ↓
   🏢 User (Domain Object)
   🏢 Post (Domain Object)

6️⃣ PersistenceAdapter (DB 저장)
   ↓
   💾 userPersistenceAdapter.save(user)
   💾 postPersistenceAdapter.save(post)

7️⃣ Database (H2/PostgreSQL)
   ↓
   🗄️ users 테이블
   🗄️ posts 테이블
```

### 3계층 아키텍처

```java
testsupport/
├─ dto/              // 1️⃣ 데이터 전송 객체 (JSON 구조 매핑)
│   ├─ users/
│   │   └─ UserFixtureDto.java
│   └─ posts/
│       └─ PostFixtureDto.java
│
├─ fixture/          // 2️⃣ 데이터 로딩 & DB 저장
│   ├─ FixtureLoader.java         (공통)
│   ├─ users/
│   │   └─ UserFixtureLoader.java
│   └─ posts/
│       └─ PostFixtureLoader.java
│
└─ mapper/           // 3️⃣ DTO → Domain 변환
    ├─ users/
    │   └─ UserFixtureMapper.java
    └─ posts/
        └─ PostFixtureMapper.java
```

#### 각 계층의 역할

**1️⃣ DTO (Data Transfer Object)**
- JSON 필드와 1:1 매핑
- Jackson 역직렬화 대상
- 비즈니스 로직 없음

**2️⃣ Fixture Loader**
- JSON 파일 읽기
- DTO → Domain 변환 (Mapper 사용)
- DB 저장 (PersistenceAdapter 사용)
- 트랜잭션 관리

**3️⃣ Mapper**
- DTO → Domain Entity 변환
- 정적 메서드 제공
- 순수 변환 로직만 포함

---

## 디렉토리 구조

### resources/fixtures 구조

```
📂 fixtures/
│
├─📂 users/                                   (사용자 도메인)
│  │
│  ├─ user-fixture.json                       (100명 기본 사용자)
│  ├─ user-fixture.md                         (설명 문서)
│  ├─ user-email-verified.json                (이메일 인증 완료 사용자 2명)
│  ├─ user-email-verified.md
│  ├─ user-email-not-verified.json            (이메일 미인증 사용자)
│  ├─ no-profile-user.json                    (프로필 없는 사용자)
│  │
│  ├─📂 profile/                              (프로필 관련)
│  │  ├─ user.json
│  │  ├─ user2.json
│  │  ├─ user-fixture.md
│  │  │
│  │  ├─📂 get-user-profile/                 (프로필 조회 시나리오)
│  │  │  ├─ public-users.json
│  │  │  ├─ private-users.json
│  │  │  ├─ follow-relationships.json
│  │  │  └─ get-user-profile-fixture.md
│  │  │
│  │  └─📂 images/                           (프로필 이미지)
│  │     ├─ get/
│  │     └─ update/
│  │
│  └─📂 follow/                               (팔로우 관련)
│     ├─📂 followers/
│     │  ├─ users.json
│     │  ├─ user-follows.json
│     │  └─ follow-requests.md
│     │
│     ├─📂 followings/
│     ├─📂 follow-requests/
│     ├─📂 follow-stats/
│     ├─📂 handle-request/
│     ├─📂 cancel-follow-request/
│     └─📂 unfollow/
│
└─📂 posts/                                    (게시글 도메인)
   │
   ├─ post-fixture.json                        (100개 기본 게시글)
   ├─ post-fixture.md
   ├─ post-archived.json                       (보관된 게시글)
   ├─ post-blocked.json                        (차단된 게시글)
   ├─ post-deleted.json                        (삭제된 게시글)
   │
   ├─📂 delete/                                (게시글 삭제 시나리오)
   │  ├─ post.json
   │  ├─ user.json
   │  ├─ post-like.json
   │  ├─ post-comment.json
   │  ├─ comment-like.json
   │  └─ delete.md
   │
   ├─📂 likes/                                 (게시글 좋아요)
   │  ├─📂 like-post/
   │  │  ├─ post.json
   │  │  ├─ user.json
   │  │  └─ like-post.md
   │  │
   │  └─📂 post-like-list/
   │     ├─ post.json
   │     ├─ post-likes.json
   │     ├─ post-like-user.json
   │     └─ post-like-list.md
   │
   ├─📂 comments/                              (댓글)
   │  ├─📂 create-comment/
   │  │  ├─ post.json
   │  │  ├─ user.json
   │  │  └─ create-post.md
   │  │
   │  ├─📂 get-comment/
   │  ├─📂 update-comment/
   │  │
   │  └─📂 likes/                              (댓글 좋아요)
   │     ├─📂 create-comment-like/
   │     ├─📂 get-comment-like/
   │     └─📂 delete-comment-like/
   │
   ├─📂 post-delete/                           (게시글 삭제)
   ├─📂 post-view/                             (조회수)
   └─ ...
```

### 조직화 원칙

#### 1️⃣ **도메인별 분류**
```
users/    - 사용자 관련
posts/    - 게시글 관련
```

#### 2️⃣ **기능별 세분화**
```
follow/followers/    - 팔로워 조회
follow/followings/   - 팔로잉 조회
follow/unfollow/     - 언팔로우
```

#### 3️⃣ **시나리오 중심**
```
posts/delete/
├─ post.json           (게시글)
├─ user.json           (작성자)
├─ post-like.json      (좋아요)
├─ post-comment.json   (댓글)
└─ comment-like.json   (댓글 좋아요)

→ 게시글 삭제 시나리오에 필요한 모든 데이터 한 곳에
```

#### 4️⃣ **문서화**
```
각 fixture 디렉토리마다 .md 파일 제공
├─ 데이터 설명
├─ 실행 순서
├─ 샘플 요약
└─ 테스트용 상수 정의
```

---

## 핵심 컴포넌트

### 1. FixtureLoader (공통 로더)

```java
/**
 * JSON Fixture 파일을 읽어 DTO로 변환하는 공통 유틸리티
 */
public class FixtureLoader {

    private static final ObjectMapper objectMapper = new ObjectMapper();

    /**
     * JSON 파일을 읽어 지정된 타입으로 변환
     *
     * @param path Fixture 파일 경로 (예: "/users/user-fixture.json")
     * @param typeReference 변환할 타입
     * @return 변환된 객체
     */
    public static <T> T load(String path, TypeReference<T> typeReference) {
        try (InputStream is = new FileInputStream(
                "src/test/resources/fixtures" + path)) {
            return objectMapper.readValue(is, typeReference);
        } catch (IOException e) {
            throw new UncheckedIOException("Fixture 로딩 실패 : " + path, e);
        }
    }
}
```

**특징:**
- 정적 메서드로 어디서든 호출 가능
- Jackson `ObjectMapper` 사용
- Generic 타입 지원 (`TypeReference`)
- 경로 자동 접두어 (`src/test/resources/fixtures`)

---

### 2. UserFixtureDto (데이터 구조)

```java
/**
 * User Fixture JSON 구조와 매핑되는 DTO
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class UserFixtureDto {

    private String userId;
    private String userName;
    private String password;              // BCrypt 인코딩된 값
    private String email;
    private String phone;

    @JsonProperty("userType")
    private UserRoleType userRoleType;   // USER, ADMIN

    private UserStatus userStatus;        // ACTIVE, INACTIVE, etc.

    @JsonProperty("isEmailVerified")
    private boolean isEmailVerified;

    private UserProfileFixtureDto userProfile;  // 중첩 객체

    /**
     * UserProfile 중첩 DTO
     */
    @Data
    @NoArgsConstructor
    @AllArgsConstructor
    public static class UserProfileFixtureDto {
        private String nickname;
        private String statusMessage;
        private String bio;
        private UserGenderType gender;
        private UserProfileType profileType;
    }
}
```

**JSON 예시:**
```json
{
  "userId": "usr1",
  "userName": "sunset_gazer_1",
  "password": "$2a$10$ETO27eRm0V3M93i00eCNoeHupoHzlKqhbGEhfP.Ej8mXgQSDPHS4e",
  "email": "sunset_gazer1@threadly.com",
  "phone": "010-3178-6830",
  "userType": "USER",
  "isEmailVerified": true,
  "userProfile": {
    "nickname": "sunset_gazer",
    "statusMessage": "혼자가 좋은",
    "bio": "아침형 인간",
    "gender": "MALE",
    "profileType": "USER"
  }
}
```

---

### 3. UserFixtureMapper (DTO → Domain 변환)

```java
/**
 * UserFixtureDto를 Domain 객체로 변환
 */
public class UserFixtureMapper {

    /**
     * UserFixtureDto → User Domain
     */
    public static User toUser(UserFixtureDto fixture) {
        return User.newTestUser(
            fixture.getUserId(),
            fixture.getUserName(),
            fixture.getPassword(),      // 이미 BCrypt 인코딩됨
            fixture.getEmail(),
            fixture.getPhone()
        );
    }

    /**
     * UserFixtureDto → UserProfile Domain
     */
    public static UserProfile toProfile(UserFixtureDto fixture) {
        return UserProfile.newTestProfile(
            fixture.getUserId(),
            fixture.getUserProfile().getNickname(),
            fixture.getUserProfile().getStatusMessage(),
            fixture.getUserProfile().getBio(),
            fixture.getUserProfile().getGender(),
            fixture.getUserProfile().getProfileType()
        );
    }
}
```

**특징:**
- 정적 메서드 제공
- Domain의 `newTestUser()` 팩토리 메서드 활용
- 단순 변환 로직만 포함 (비즈니스 로직 없음)

---

### 4. UserFixtureLoader (데이터 로딩 & 저장)

```java
/**
 * User Fixture를 DB에 로딩
 */
@RequiredArgsConstructor
@Component
public class UserFixtureLoader {

    private final UserPersistenceAdapter userPersistenceAdapter;
    private final UserProfilePersistenceAdapter userProfilePersistenceAdapter;

    @PersistenceContext
    private final EntityManager entityManager;

    /**
     * 전체 사용자 데이터 삽입
     *
     * @param path Fixture 파일 경로
     */
    @Transactional
    public void load(String path) {
        List<UserFixtureDto> userData = getUserData(path);
        generateUser(userData, userData.size(), UserStatus.ACTIVE, false);
    }

    /**
     * UserStatus 지정하여 로딩
     */
    @Transactional
    public void load(String path, UserStatus userStatus) {
        List<UserFixtureDto> userData = getUserData(path);
        generateUser(userData, userData.size(), userStatus, false);
    }

    /**
     * UserStatus + 공개/비공개 지정
     */
    @Transactional
    public void load(String path, UserStatus userStatus, boolean isPrivate) {
        List<UserFixtureDto> userData = getUserData(path);
        generateUser(userData, userData.size(), userStatus, isPrivate);
    }

    /**
     * 사용자 생성 및 DB 저장
     */
    private void generateUser(
        List<UserFixtureDto> userFixtureDtoList,
        int count,
        UserStatus userStatus,
        boolean isPrivate
    ) {
        for (int i = 0; i < count; i++) {
            UserFixtureDto dto = userFixtureDtoList.get(i);

            // 1. DTO → Domain 변환
            User user = UserFixtureMapper.toUser(dto);

            // 2. 이메일 인증 상태 설정
            if (dto.isEmailVerified()) {
                user.verifyEmail();
            }

            // 3. 사용자 상태 설정
            switch (userStatus) {
                case ACTIVE -> user.markAsActive();
                case INACTIVE -> user.markAsInactive();
                case DELETED -> user.markAsDeleted();
                case BANNED -> user.markAsBanned();
                case INCOMPLETE_PROFILE -> user.markAsIncompleteProfile();
            }

            // 4. 공개/비공개 설정
            if (isPrivate) {
                user.markAsPrivate();
            } else {
                user.markAsPublic();
            }

            // 5. User 저장
            userPersistenceAdapter.save(user);

            // 6. UserProfile 저장 (있는 경우)
            if (dto.getUserProfile() != null) {
                UserProfile userProfile = UserFixtureMapper.toProfile(dto);
                userProfilePersistenceAdapter.saveUserProfile(userProfile);
            }
        }

        // 7. 트랜잭션 커밋 전에 강제 flush
        entityManager.flush();
        entityManager.clear();

        TestLogUtils.log("사용자 데이터 생성 완료 : 총 " + count + "개");
    }

    /**
     * JSON 파일 읽기
     */
    private static List<UserFixtureDto> getUserData(String path) {
        return FixtureLoader.load(path, new TypeReference<>() {});
    }
}
```

**핵심 기능:**
1. **다양한 오버로딩**: 상태별, 공개여부별 로딩
2. **Domain 로직 활용**: `verifyEmail()`, `markAsActive()` 등
3. **트랜잭션 관리**: `@Transactional` + `flush()` + `clear()`
4. **로그 출력**: 로딩 완료 확인

---

## 사용 방법

### 1. BaseApiTest에서 기본 데이터 로딩

```java
@SpringBootTest
@AutoConfigureMockMvc
public abstract class BaseApiTest {

    @Autowired
    public UserFixtureLoader userFixtureLoader;

    /**
     * 모든 테스트 전에 기본 사용자 데이터 로딩
     */
    @BeforeEach
    public void setUpDefaultUser() {
        // 이메일 인증 완료 사용자 2명
        userFixtureLoader.load("/users/user-email-verified.json");

        // 이메일 미인증 사용자
        userFixtureLoader.load("/users/user-email-not-verified.json");

        // 프로필 없는 사용자 (INCOMPLETE_PROFILE 상태)
        userFixtureLoader.load(
            "/users/no-profile-user.json",
            UserStatus.INCOMPLETE_PROFILE
        );
    }
}
```

### 2. 개별 테스트에서 추가 데이터 로딩

```java
@Test
void getUserProfile_shouldReturnPublicProfile_whenUserIsPublic()
    throws Exception {

    // given: 공개 계정 사용자 로딩
    userFixtureLoader.load(
        "/users/profile/user.json",
        UserStatus.ACTIVE,
        false  // isPrivate = false
    );

    // when & then
    // ...
}
```

### 3. 의존 관계가 있는 데이터 로딩

```java
@Component
@RequiredArgsConstructor
public class PostFixtureLoader {

    private final PostCommandPersistenceAdapter postPersistenceAdapter;
    private final UserFixtureLoader userFixtureLoader;

    /**
     * User + Post 함께 로딩
     */
    @Transactional
    public void load(String userDataPath, String postDataPath) {
        // 1. 먼저 User 데이터 로딩 (FK 관계)
        userFixtureLoader.load(userDataPath);

        // 2. Post 데이터 로딩
        List<PostFixtureDto> postData = getPostData(postDataPath);
        generatePost(postData, postData.size());
    }
}
```

---

## 실전 예시

### 예시 1: 기본 사용자 로딩

```java
@Test
void createPost_shouldSuccess_whenValidInput() throws Exception {
    // BaseApiTest의 @BeforeEach에서 이미 로딩됨
    // - user-email-verified.json (2명)
    // - user-email-not-verified.json
    // - no-profile-user.json

    // given
    String accessToken = getAccessToken("sunset_gazer1@threadly.com");

    // when
    CommonResponse<CreatePostApiResponse> response =
        sendCreatePostRequest(accessToken, "테스트 게시글", ...);

    // then
    assertThat(response.isSuccess()).isTrue();
}
```

### 예시 2: 팔로우 시나리오 데이터 로딩

```java
@Test
void getFollowers_shouldReturnFollowerList_whenHasFollowers()
    throws Exception {

    // given: 팔로우 시나리오용 데이터 로딩
    userFixtureLoader.load("/users/follow/followers/users.json");
    userFollowFixtureLoader.load(
        "/users/follow/followers/users.json",
        "/users/follow/followers/user-follows.json"
    );

    // when
    String accessToken = getAccessToken("target@threadly.com");
    CommonResponse<List<FollowerDto>> response =
        sendGetFollowersRequest(accessToken, status().isOk());

    // then
    assertThat(response.getData()).hasSize(5);
}
```

**데이터 구조:**
```
/users/follow/followers/
├─ users.json               (6명: target + followers 5명)
├─ user-follows.json        (5개 팔로우 관계)
└─ follow-requests.md       (설명 문서)
```

### 예시 3: 게시글 삭제 시나리오 (복잡한 의존성)

```java
@Test
void deletePost_shouldDeleteAllRelatedData_whenPostExists()
    throws Exception {

    // given: 게시글 + 댓글 + 좋아요 모두 로딩
    postFixtureLoader.load(
        "/posts/delete/user.json",
        "/posts/delete/post.json"
    );
    postCommentFixtureLoader.load("/posts/delete/post-comment.json");
    postLikeFixtureLoader.load("/posts/delete/post-like.json");
    postCommentLikeFixtureLoader.load("/posts/delete/comment-like.json");

    // when: 게시글 삭제
    String accessToken = getAccessToken("writer@threadly.com");
    sendDeletePostRequest(accessToken, "post1", status().isOk());

    // then: 연관 데이터 모두 삭제 확인
    assertThat(postRepository.findById("post1")).isEmpty();
    assertThat(postCommentRepository.findByPostId("post1")).isEmpty();
    assertThat(postLikeRepository.findByPostId("post1")).isEmpty();
}
```

### 예시 4: 다양한 상태의 사용자

```java
@Test
void login_shouldFail_whenUserIsInactive() throws Exception {
    // given: INACTIVE 상태 사용자 로딩
    userFixtureLoader.load(
        "/users/user-fixture.json",
        UserStatus.INACTIVE  // 비활성 상태로 로딩
    );

    // when & then: 로그인 실패 예상
    sendLoginRequest("usr1@threadly.com", "1234", status().isForbidden());
}

@Test
void followUser_shouldFail_whenTargetIsPrivate() throws Exception {
    // given: 비공개 계정 사용자 로딩
    userFixtureLoader.load(
        "/users/profile/user.json",
        UserStatus.ACTIVE,
        true  // isPrivate = true
    );

    // when & then: 팔로우 요청 → PENDING 상태
    // ...
}
```

---

## 솔직한 평가

### ✅ 장점

#### 1. **재사용성 극대화**
```java
// ❌ Before: 매번 반복 코드
@BeforeEach
void setUp() {
    User user1 = User.builder()
        .userId("usr1")
        .email("test1@test.com")
        .password(passwordEncoder.encode("1234"))
        .build();
    userRepository.save(user1);

    User user2 = User.builder()...  // 반복 반복
}

// ✅ After: 한 줄로 해결
@BeforeEach
void setUp() {
    userFixtureLoader.load("/users/user-fixture.json");
}
```

**효과**: 100명 사용자 데이터를 1초 만에 로딩

#### 2. **버전 관리 가능**
```bash
$ git diff fixtures/users/user-fixture.json
- "email": "old@test.com"
+ "email": "new@test.com"

# 데이터 변경 이력 추적 가능
# 필요시 롤백 가능
```

#### 3. **실제 데이터 재현**
```json
{
  "content": "퇴근 후 걷는 이 길이 요즘 내 힐링 루트",
  "viewCount": 1175
}
```
- 하드코딩된 "test1", "test2"가 아닌 **실제 사용자가 작성할 법한 내용**
- 실제 운영 환경의 데이터 패턴 재현

#### 4. **일관성 보장**
- 모든 테스트가 동일한 기준 데이터 사용
- "usr1"은 항상 `sunset_gazer1@threadly.com`
- 테스트 간 데이터 충돌 없음

#### 5. **문서화 자동화**
```
fixtures/posts/delete/
├─ delete.md        ← 시나리오 설명, 실행 순서, 상수 정의
├─ post.json
├─ user.json
└─ ...
```
- 새 팀원도 MD 문서 읽고 바로 이해
- 유지보수 용이

---

### ⚠️ 단점

#### 1. **초기 설정 비용**
```
❌ 문제점:
- 73개 JSON 파일 작성
- 27개 MD 문서 작성
- Loader, Dto, Mapper 클래스 구현
- 총 초기 투자: 약 20~30시간
```

**완화 방법:**
- 핵심 도메인(User, Post)부터 시작
- 필요할 때마다 점진적으로 추가
- 템플릿 스크립트 작성

#### 2. **파일 관리 복잡도**
```
❌ 문제점:
- 73개 파일 → 어디에 뭐가 있는지 찾기 어려움
- 중복 데이터 발생 가능 (user.json이 여러 곳에)
- 파일명 규칙 일관성 유지 필요
```

**완화 방법:**
```bash
# 명확한 네이밍 규칙
{domain}/{feature}/{scenario}/{entity}.json

# 예:
users/follow/followers/users.json
posts/likes/like-post/post.json
```

#### 3. **의존성 관리 필요**
```java
❌ 문제점:
// Post 로딩하려면 User가 먼저 있어야 함 (FK 관계)
postFixtureLoader.load("/posts/post.json");  // ❌ 실패 (User 없음)

✅ 해결:
// 순서 지켜서 로딩
userFixtureLoader.load("/users/user.json");    // 1. User 먼저
postFixtureLoader.load("/posts/post.json");    // 2. Post 나중에
```

**완화 방법:**
- Loader에서 의존성 자동 로딩
  ```java
  public void load(String userPath, String postPath) {
      userFixtureLoader.load(userPath);  // 자동으로 User 먼저
      // ...
  }
  ```

#### 4. **대용량 데이터 처리 시 느림**
```
❌ 문제점:
- user-fixture.json: 1,600줄 (100명)
- 로딩 시간: 약 500ms
- 전체 테스트에서 반복되면 누적
```

**완화 방법:**
```java
// 필요한 만큼만 로딩
userFixtureLoader.load("/users/user-fixture.json", 10);  // 10명만

// 또는 작은 fixture 별도 생성
userFixtureLoader.load("/users/user-small.json");  // 5명
```

#### 5. **JSON 수정 시 타입 안정성 없음**
```json
❌ 컴파일 타임에 감지 안 됨:
{
  "email": 123  ← String이어야 하는데 int
}

→ 런타임에 Jackson 역직렬화 오류로 발견
```

**완화 방법:**
- DTO에 `@JsonProperty` validation 추가
- JSON Schema 검증 도구 사용
- 테스트 실행 전 CI에서 JSON 검증

---

### 💡 개선 제안

#### 1. **Faker 라이브러리 도입 (랜덤 데이터)**
```java
// ❌ Before: JSON 파일 직접 작성
{
  "email": "user1@test.com",
  "email": "user2@test.com",
  ...
}

// ✅ After: Faker로 동적 생성
@Test
void bulkTest() {
    for (int i = 0; i < 1000; i++) {
        User user = User.builder()
            .email(faker.internet().emailAddress())
            .name(faker.name().fullName())
            .build();
    }
}
```

**언제 사용?**
- 대용량 테스트 데이터 필요 시
- 데이터 내용이 중요하지 않을 때

**언제 사용 안 함?**
- 특정 시나리오 재현 시 (JSON Fixture 사용)

#### 2. **Builder 패턴 추가**
```java
// 현재: JSON 파일만 사용
userFixtureLoader.load("/users/user.json");

// 제안: Builder 패턴 병행
User testUser = TestUserBuilder.create()
    .withEmail("test@test.com")
    .withStatus(UserStatus.ACTIVE)
    .withProfile("nickname", "bio")
    .build();
```

**장점:**
- 간단한 테스트는 Builder로 빠르게
- 복잡한 시나리오는 JSON Fixture 사용

#### 3. **Fixture Factory 패턴**
```java
public class UserFixtureFactory {
    public static User createActiveUser(String userId) {
        // 자주 사용하는 패턴 미리 정의
    }

    public static User createPrivateUser(String userId) {
        // ...
    }
}

// 사용
User user = UserFixtureFactory.createActiveUser("usr1");
```

#### 4. **Fixture 캐싱**
```java
// 같은 fixture를 여러 번 로딩하지 않도록 캐싱
@Component
public class CachedFixtureLoader {
    private Map<String, List<?>> cache = new HashMap<>();

    public <T> List<T> load(String path) {
        if (cache.containsKey(path)) {
            return (List<T>) cache.get(path);
        }
        // ...
    }
}
```

---

### 🎯 결론: 언제 이 방식이 적합한가?

#### ✅ **추천하는 경우**
1. **복잡한 도메인 관계**
   - User ↔ Post ↔ Comment ↔ Like
   - 의존성이 많고 시나리오가 복잡

2. **재사용성 중요**
   - 동일한 데이터를 여러 테스트에서 사용
   - 일관된 기준 데이터 필요

3. **실제 환경 재현**
   - 운영 환경과 유사한 데이터 패턴 필요
   - 엣지 케이스 재현

4. **팀 협업**
   - 여러 개발자가 동일한 테스트 데이터 공유
   - 신규 팀원 온보딩 용이

#### ❌ **비추천하는 경우**
1. **단순한 유닛 테스트**
   - Mock 객체로 충분
   - 실제 DB 불필요

2. **프로토타입 프로젝트**
   - 도메인이 계속 변경됨
   - JSON 유지보수 비용 > 효과

3. **대용량 랜덤 데이터 필요**
   - Faker 라이브러리가 더 적합

---

## Best Practices

### 1. JSON 파일 네이밍 규칙

```
✅ Good:
user-fixture.json          (일반적인 fixture)
user-email-verified.json   (특정 상태)
post-archived.json         (특정 상태)

❌ Bad:
test.json
data.json
users.json  (애매함)
```

### 2. 디렉토리 구조

```
✅ Good: 시나리오 중심
posts/delete/
├─ post.json
├─ user.json
├─ post-like.json
└─ delete.md

❌ Bad: 엔티티 중심
posts/
├─ all-posts.json
users/
├─ all-users.json
→ 시나리오별로 필요한 데이터 찾기 어려움
```

### 3. MD 문서 작성

```markdown
# {scenario-name} 설명

## 구성 파일
- users.json: 설명
- posts.json: 설명

## 실행 순서
1. users.json 로딩
2. posts.json 로딩

## 샘플 요약
| userId | email | status |
|--------|-------|--------|
| usr1   | ...   | ACTIVE |

## 테스트용 상수
```java
public static final String USER_EMAIL = "...";
```
```

### 4. Loader 오버로딩

```java
// ✅ Good: 다양한 use case 지원
public void load(String path);
public void load(String path, UserStatus status);
public void load(String path, UserStatus status, boolean isPrivate);
public void load(String path, int count);

// ❌ Bad: 하나의 메서드에 모든 파라미터
public void load(String path, UserStatus status, boolean isPrivate,
                 int count, boolean loadProfile, ...);
```

### 5. Fixture 재사용 전략

```java
// ✅ Good: 공통 fixture 먼저, 특수 fixture 나중에
@BeforeEach
void setUp() {
    // 모든 테스트에서 필요한 기본 데이터
    userFixtureLoader.load("/users/user-email-verified.json");
}

@Test
void specificScenario() {
    // 이 테스트에만 필요한 추가 데이터
    userFixtureLoader.load("/users/follow/followers/users.json");
}
```

---

## FAQ

### Q1. Fixture JSON을 직접 수정해도 되나요?

**A**: 가능하지만 주의 필요
```
✅ OK:
- 새로운 데이터 추가
- 오타 수정
- 필드 값 변경

⚠️ 주의:
- 구조 변경 시 DTO도 수정 필요
- 다른 테스트에 영향 확인
- Git commit 전 테스트 실행
```

### Q2. 대용량 데이터 (1000명 이상) 어떻게 생성?

**A**: 스크립트 사용
```java
// UserFixtureGenerator.java (테스트 유틸)
public class UserFixtureGenerator {
    public static void main(String[] args) {
        List<UserFixtureDto> users = new ArrayList<>();
        for (int i = 1; i <= 1000; i++) {
            users.add(createUser("usr" + i, "user" + i + "@test.com"));
        }

        // JSON 파일로 저장
        ObjectMapper mapper = new ObjectMapper();
        mapper.writeValue(
            new File("src/test/resources/fixtures/users/user-1000.json"),
            users
        );
    }
}
```

### Q3. Fixture 변경 시 모든 테스트가 깨질까요?

**A**: 적절히 격리하면 방지 가능
```
전략 1: 시나리오별 전용 Fixture
posts/delete/post.json  ← DeletePostApiTest 전용
posts/create/post.json  ← CreatePostApiTest 전용
→ 변경 영향 최소화

전략 2: 공통 Fixture는 신중히 수정
users/user-fixture.json  ← 많은 테스트가 사용
→ 수정 전 전체 테스트 실행 필수
```

### Q4. FixtureLoader vs FixtureMonkey 차이?

| 구분 | FixtureLoader (현재) | FixtureMonkey |
|------|---------------------|---------------|
| 방식 | JSON 파일 읽기 | 랜덤 객체 생성 |
| 일관성 | ✅ 높음 (동일 데이터) | ❌ 낮음 (매번 랜덤) |
| 재사용성 | ✅ 높음 | ❌ 낮음 |
| 초기 비용 | ⚠️ 높음 (JSON 작성) | ✅ 낮음 |
| 사용처 | 시나리오 테스트 | 유닛 테스트 |

**추천**: 두 가지 병행
- FixtureLoader: 통합 테스트 (ApiTest)
- FixtureMonkey: 단위 테스트 (Service 테스트)

### Q5. 테스트 속도가 느린데 개선 방법은?

**방법 1**: 필요한 만큼만 로딩
```java
// ❌ Before: 100명 전체 로딩
userFixtureLoader.load("/users/user-fixture.json");

// ✅ After: 5명만 로딩
userFixtureLoader.load("/users/user-fixture.json", 5);
```

**방법 2**: 작은 Fixture 별도 생성
```
users/user-small.json     (5명)
users/user-medium.json    (20명)
users/user-large.json     (100명)
```

**방법 3**: `@DirtiesContext` 최소화
```java
// ❌ 느림: 매 테스트마다 Context 재시작
@DirtiesContext(classMode = AFTER_EACH_TEST_METHOD)

// ✅ 빠름: 필요할 때만
@DirtiesContext(classMode = AFTER_CLASS)
```

---

## 관련 문서

- [ApiTest 전략](ApiTest-Strategy.md)
- [테스트 목록](../test_list.md)
- [테스트 위키 가이드](../test_wiki_guide.md)

---

**마지막 업데이트**: 2025-10-12
**작성자**: Threadly Team
**Fixture 파일**: 73개 JSON, 27개 MD
