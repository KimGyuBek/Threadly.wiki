# Threadly CQRS UseCase와 Port 분리 설계

> **"명확한 책임 분리 - Command와 Query의 완전한 분리를 통한 확장 가능한 아키텍처"**

## CQRS 분리 원칙 개요

### **Command와 Query 분리 철학**
```
Command (상태 변경)     Query (상태 조회)
        ↓                      ↓
  CommandUseCase          QueryUseCase
        ↓                      ↓
   CommandPort            QueryPort
        ↓                      ↓
 CommandAdapter         QueryAdapter
```

Threadly는 **CQRS(Command Query Responsibility Segregation)** 패턴을 철저히 적용하여 상태 변경과 상태 조회를 완전히 분리했습니다. 각 도메인별로 Command와 Query 책임을 명확히 구분하여 확장성과 유지보수성을 확보했습니다.

---

## 디렉토리 구조별 CQRS 분리

### **Port 디렉토리 구조**

```
threadly-core/core-port/src/main/java/com/threadly/core/port/
├── post/
│   ├── in/                          # Inbound Port (UseCase)
│   │   ├── command/                 # 게시물 Command UseCase
│   │   │   └── PostCommandUseCase.java
│   │   ├── query/                   # 게시물 Query UseCase
│   │   │   └── PostQueryUseCase.java
│   │   ├── like/
│   │   │   ├── post/
│   │   │   │   ├── command/         # 게시물 좋아요 Command UseCase
│   │   │   │   └── query/           # 게시물 좋아요 Query UseCase
│   │   │   └── comment/
│   │   │       ├── command/         # 댓글 좋아요 Command UseCase
│   │   │       └── query/           # 댓글 좋아요 Query UseCase
│   │   └── comment/
│   │       ├── command/             # 댓글 Command UseCase
│   │       └── query/               # 댓글 Query UseCase
│   └── out/                         # Outbound Port (Repository Interface)
│       ├── PostCommandPort.java     # 게시물 Command Port
│       ├── PostQueryPort.java       # 게시물 Query Port
│       └── like/
│           └── post/
│               ├── PostLikeCommandPort.java
│               └── PostLikeQueryPort.java
├── user/
│   ├── in/
│   │   ├── account/
│   │   │   └── command/             # 사용자 계정 Command UseCase
│   │   ├── profile/
│   │   │   ├── command/             # 프로필 Command UseCase
│   │   │   └── query/               # 프로필 Query UseCase
│   │   └── query/                   # 사용자 Query UseCase
│   └── out/
│       ├── UserCommandPort.java     # 사용자 Command Port
│       └── UserQueryPort.java       # 사용자 Query Port
└── follow/
    ├── in/
    │   ├── command/                 # 팔로우 Command UseCase
    │   └── query/                   # 팔로우 Query UseCase
    └── out/
        ├── FollowCommandPort.java   # 팔로우 Command Port
        └── FollowQueryPort.java     # 팔로우 Query Port
```

---

## 1. Post 도메인 CQRS 분리

### **1.1 PostCommandUseCase - 게시물 상태 변경**

```java
/**
 * 게시글 command 관련 usecase
 */
public interface PostCommandUseCase {

    /**
     * 게시글 생성
     */
    CreatePostApiResponse createPost(CreatePostCommand command);

    /**
     * 게시글 삭제 상태로 변경
     */
    void softDeletePost(DeletePostCommand command);

    /**
     * 게시글 수정
     */
    UpdatePostApiResponse updatePost(UpdatePostCommand command);
}
```

### **1.2 PostQueryUseCase - 게시물 상태 조회**

```java
/**
 * 게시글 query 관련 usecase
 */
public interface PostQueryUseCase {

    /**
     * postId로 게시글 조회
     */
    PostDetails getPost(GetPostQuery query);

    /**
     * 사용자가 조회 가능한 게시글 목록 조회
     */
    CursorPageApiResponse getUserVisiblePostListByCursor(GetPostListQuery query);

    /**
     * 게시글 활동 조회
     */
    GetPostEngagementApiResponse getPostEngagement(GetPostEngagementQuery query);
}
```

### **1.3 PostCommandPort - 게시물 상태 변경 Port**

```java
/**
 * Post command 관련 port
 */
public interface PostCommandPort {

    /**
     * post 저장
     */
    Post savePost(Post post);

    /**
     * post 업데이트
     */
    void updatePost(Post post);

    /**
     * 게시글 상태 변경
     */
    void changeStatus(Post post);

    /**
     * 게시글 조회 수 증가
     */
    void increaseViewCount(String postId);
}
```

### **1.4 PostQueryPort - 게시물 상태 조회 Port**

```java
/**
 * 게시글 조회 관련 port
 */
public interface PostQueryPort {

    /**
     * postId로 post 조회
     */
    Optional<Post> fetchById(String postId);

    /**
     * postId로 게시글 상세 조회
     */
    Optional<PostDetailProjection> fetchPostDetailsByPostIdAndUserId(String postId, String userId);

    /**
     * 사용자 조회 가능한 커서기반 게시글 목록 조회
     */
    List<PostDetailProjection> fetchUserVisiblePostListByCursor(String userId,
        LocalDateTime cursorPostedAt, String cursorPostId, int limit);

    /**
     * postId로 게시글 status 조회
     */
    Optional<PostStatus> fetchPostStatusByPostId(String postId);

    /**
     * 게시글 좋아요 정보 조회
     */
    Optional<PostEngagementProjection> fetchPostEngagementByPostIdAndUserId(String postId, String userId);

    /**
     * postId로 게시글 유효성 검증
     */
    boolean existsById(String postId);

    /**
     * postId로 작성자 userId 조회
     */
    Optional<String> fetchUserIdByPostId(String postId);
}
```

---

## 2. User 도메인 CQRS 분리

### **2.1 UserAccountCommandUseCase - 사용자 계정 상태 변경**

```java
/**
 * 사용자 계정 관련 command usecase
 */
public interface UserAccountCommandUseCase {

    /**
     * 비밀번호 변경
     */
    void changePassword(ChangePasswordCommand command);

    /**
     * 내 계정 탈퇴처리
     */
    void withdrawMyAccount(String userId, String bearerToken);

    /**
     * 사용자 회원 가입
     */
    RegisterUserApiResponse register(RegisterUserCommand request);

    /**
     * 주어진 파라미터로 내 계정 비활성화
     */
    void deactivateMyAccount(String userId, String bearerToken);

    /**
     * 내 프로필 공개 여부 관련 요청
     */
    void updatePrivacy(UpdateMyPrivacySettingCommand command);
}
```

### **2.2 UserQueryUseCase - 사용자 상태 조회**

```java
/**
 * User query Usecase
 */
public interface UserQueryUseCase {

    /**
     * Email로 User 조회
     */
    UserResponse findUserByEmail(String email);

    /**
     * userId로 User 조회
     */
    UserResponse findUserByUserId(String userId);
}
```

---

## 3. Follow 도메인 CQRS 분리

### **3.1 FollowCommandUseCase - 팔로우 관계 상태 변경**

```java
/**
 * 사용자 팔로우 관련 command usecase
 */
public interface FollowCommandUseCase {

    /**
     * 사용자 팔로우 처리
     */
    FollowUserApiResponse followUser(FollowUserCommand command);

    /**
     * 주어진 followId에 해당하는 팔로우 요청 수락
     */
    void approveFollowRequest(HandleFollowRequestCommand command);

    /**
     * 주어진 followId에 해당하는 팔로우 요청 거절
     */
    void rejectFollowRequest(HandleFollowRequestCommand command);

    /**
     * 주어진 targetUserId에 해당하는 사용자에 대한 팔로우 요청 취소
     */
    void cancelFollowRequest(FollowRelationCommand command);

    /**
     * 주어진 targetUserId에 해당하는 사용자 언팔로우
     */
    void unfollowUser(FollowRelationCommand command);

    /**
     * 주어진 targetUserId에 해당하는 사용자 팔로워 삭제
     */
    void removeFollower(FollowRelationCommand command);
}
```

### **3.2 FollowQueryUseCase - 팔로우 관계 조회**

```java
/**
 * follow 요청 조회 관련 usecase
 */
public interface FollowQueryUseCase {

    /**
     * 커서 기반 팔로우 요청 목록 조회 usecase
     */
    CursorPageApiResponse getFollowRequestsByCursor(GetFollowRequestsQuery query);

    /**
     * 커서 기반 팔로워 목록 조회
     */
    CursorPageApiResponse getFollowers(GetFollowersQuery query);

    /**
     * 커서 기반 팔로잉 목록 조회
     */
    CursorPageApiResponse getFollowings(GetFollowingsQuery query);

    /**
     * 주어진 userId에 해당하는 사용자의 팔로워, 팔로잉 수 조회
     */
    GetUserFollowStatsApiResponse getUserFollowStats(String userId);
}
```

---

## 4. 세분화된 CQRS: PostLike 도메인

### **4.1 PostLikeCommandUseCase - 게시물 좋아요 상태 변경**

```java
/**
 * 게시글 좋아요 command UseCase
 */
public interface PostLikeCommandUseCase {

    /**
     * 게시글 좋아요 취소
     */
    LikePostApiResponse cancelLikePost(LikePostCommand command);

    /**
     * 게시글 좋아요
     */
    LikePostApiResponse likePost(LikePostCommand command);
}
```

### **4.2 GetPostLikeQueryUseCase - 게시물 좋아요 상태 조회**

```java
/**
 * 게시글 좋아요 누른 사용자 조회 관련 UseCase
 */
public interface GetPostLikeQueryUseCase {

    /**
     * 게시글에 좋아요를 누른 사용자 조회
     */
    CursorPageApiResponse getPostLikers(GetPostLikersQuery query);
}
```

### **4.3 PostLikeCommandPort - 게시물 좋아요 상태 변경 Port**

```java
/**
 * 게시글 좋아요 command 관련 Port
 */
public interface PostLikeCommandPort {

    /**
     * 게시글 좋아요 저장
     */
    void createPostLike(PostLike postLike);

    /**
     * posId와 userId에 해당하는 좋아요 삭제
     */
    int deleteByPostIdAndUserId(String postId, String userId);

    /**
     * 특정 게시글의 좋아요 전체 삭제
     */
    void deleteAllByPostId(String postId);
}
```

### **4.4 PostLikeQueryPort - 게시물 좋아요 상태 조회 Port**

```java
/**
 * 게시글 좋아요 query 관련 Port
 */
public interface PostLikeQueryPort {

    /**
     * postId, userId에 행당하는 게시글 좋아요가 있는지 검증
     */
    boolean existsByPostIdAndUserId(String postId, String userId);

    /**
     * postId에 해당하는 좋아요 수 조회
     */
    long fetchLikeCountByPostId(String postId);

    /**
     * 특정 게시글에 좋아요를 누른 사람 목록을 커서 기반으로 조회
     */
    List<PostLikerProjection> fetchPostLikersBeforeCreatedAt(String postId,
        LocalDateTime cursorLikedAt, String likerId, int limit);
}
```

---

## CQRS 분리의 핵심 설계 원칙

### **1. 명확한 책임 분리**

| 구분 | Command | Query |
|------|---------|-------|
| **목적** | 상태 변경 | 상태 조회 |
| **반환 타입** | void, Response DTO | 데이터 객체, Projection |
| **트랜잭션** | @Transactional | @Transactional(readOnly = true) |
| **성능 최적화** | 쓰기 최적화 | 읽기 최적화 |
| **캐싱** | 캐시 무효화 | 캐시 활용 |

### **2. UseCase 수준의 CQRS 분리**

```
PostCommandUseCase          PostQueryUseCase
       ↓                           ↓
createPost()                  getPost()
updatePost()                  getUserVisiblePostListByCursor()
softDeletePost()              getPostEngagement()
```

### **3. Port 수준의 CQRS 분리**

```
PostCommandPort             PostQueryPort
       ↓                           ↓
savePost()                    fetchById()
updatePost()                  fetchPostDetailsByPostIdAndUserId()
changeStatus()                fetchUserVisiblePostListByCursor()
increaseViewCount()           existsById()
```

### **4. 세분화된 도메인별 분리**

각 하위 도메인도 Command/Query 분리:
- **PostLike**: `PostLikeCommandUseCase` / `GetPostLikeQueryUseCase`
- **PostComment**: `PostCommentCommandUseCase` / `PostCommendQueryUseCase`
- **UserProfile**: `UserProfileCommandUseCase` / `UserProfileQueryUseCase`

---

## 실제 구현에서의 장점

### **1. 독립적인 확장성**

**Command 최적화**:
```java
// 상태 변경에 집중, 트랜잭션 보장
@Transactional
public class PostCommandService implements PostCommandUseCase {
    // 도메인 로직 중심의 구현
    // 이벤트 발행, 비즈니스 규칙 검증
}
```

**Query 최적화**:
```java
// 읽기 성능에 집중, 복잡한 조인 쿼리
@Transactional(readOnly = true)
public class PostQueryService implements PostQueryUseCase {
    // 읽기 전용 최적화
    // 캐싱, Projection 활용
}
```

### **2. 테스트 용이성**

```java
// Command 테스트: 상태 변경 확인
@Test
void 게시물_생성_테스트() {
    // given
    CreatePostCommand command = new CreatePostCommand(userId, content);

    // when
    CreatePostApiResponse response = postCommandUseCase.createPost(command);

    // then
    assertThat(response.getPostId()).isNotNull();
    verify(postCommandPort).savePost(any(Post.class));
}

// Query 테스트: 조회 결과 확인
@Test
void 게시물_조회_테스트() {
    // given
    GetPostQuery query = new GetPostQuery(postId, userId);

    // when
    PostDetails result = postQueryUseCase.getPost(query);

    // then
    assertThat(result.getPostId()).isEqualTo(postId);
    verify(postQueryPort).fetchPostDetailsByPostIdAndUserId(postId, userId);
}
```

### **3. 성능 최적화**

**Command Port - 쓰기 최적화**:
```java
public interface PostCommandPort {
    Post savePost(Post post);           // 단순 저장
    void updatePost(Post post);         // 부분 업데이트
    void changeStatus(Post post);       // 상태 변경
    void increaseViewCount(String postId); // 카운터 증가
}
```

**Query Port - 읽기 최적화**:
```java
public interface PostQueryPort {
    Optional<PostDetailProjection> fetchPostDetailsByPostIdAndUserId(String postId, String userId);
    // 복잡한 JOIN, Projection 활용

    List<PostDetailProjection> fetchUserVisiblePostListByCursor(String userId,
        LocalDateTime cursorPostedAt, String cursorPostId, int limit);
    // 커서 기반 페이징, 성능 최적화
}
```

### **4. 진화 가능한 아키텍처**

새로운 기능 추가시:
```java
// 새로운 Command 기능 추가
public interface PostCommandUseCase {
    // 기존 메서드들...

    void archivePost(ArchivePostCommand command);  // 새 기능 추가
}

// 새로운 Query 기능 추가
public interface PostQueryUseCase {
    // 기존 메서드들...

    CursorPageApiResponse getArchivedPosts(GetArchivedPostsQuery query);  // 새 기능 추가
}
```

---

## 계층별 CQRS 구현

### **1. UseCase Layer (Application)**
- **목적**: 비즈니스 유스케이스 정의
- **특징**: Command/Query 책임 명확히 분리
- **위치**: `core-port/src/main/java/*/in/`

### **2. Port Layer (Interface)**
- **목적**: 인프라스트럭처 추상화
- **특징**: 도메인 타입 사용, 기술 중립적
- **위치**: `core-port/src/main/java/*/out/`

### **3. Service Layer (Implementation)**
- **목적**: UseCase 구현체
- **특징**: 트랜잭션, 캐싱 등 기술적 관심사
- **위치**: `core-service/src/main/java/`

### **4. Adapter Layer (Infrastructure)**
- **목적**: Port 구현체
- **특징**: JPA, Redis 등 기술 특화
- **위치**: `adapter-persistence/src/main/java/`

이러한 CQRS 분리 설계를 통해 Threadly는 **명확한 책임 분리**와 **독립적인 확장성**을 확보했으며, 복잡한 소셜미디어 도메인을 체계적으로 관리할 수 있는 아키텍처를 구축했습니다.