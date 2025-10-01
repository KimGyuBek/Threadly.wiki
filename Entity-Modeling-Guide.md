# Entity Modeling Guide

이 문서는 Threadly 서비스의 도메인 엔티티와 모델링 구조를 설명합니다.

## 목차

1. [개요](#개요)
2. [도메인 엔티티 구조](#도메인-엔티티-구조)
3. [핵심 엔티티](#핵심-엔티티)
4. [관계 다이어그램](#관계-다이어그램)
5. [상태 관리](#상태-관리)
6. [도메인 규칙](#도메인-규칙)

## 개요

Threadly는 DDD(Domain-Driven Design) 패턴을 적용하여 비즈니스 로직을 도메인 엔티티에 캡슐화합니다.

### 도메인 위치
- 패키지: `com.threadly.core.domain`
- 위치: `threadly-core/core-domain/src/main/java/com/threadly/core/domain/`

## 도메인 엔티티 구조

```
domain/
├── user/
│   ├── User.java                    # 사용자 엔티티
│   ├── UserStatusType.java          # 사용자 상태 enum
│   ├── UserType.java                # 사용자 타입 enum
│   ├── UserGenderType.java          # 성별 enum
│   └── profile/
│       ├── UserProfile.java         # 사용자 프로필
│       ├── UserProfileType.java     # 프로필 타입 enum
│       └── image/
│           └── UserProfileImage.java # 프로필 이미지
├── post/
│   ├── Post.java                    # 게시글 엔티티
│   ├── PostStatus.java              # 게시글 상태 enum
│   ├── PostLike.java                # 게시글 좋아요
│   ├── PostImage.java               # 게시글 이미지
│   ├── PostCommentStatus.java       # 댓글 상태 enum
│   └── comment/
│       ├── PostComment.java         # 댓글 엔티티
│       └── CommentLike.java         # 댓글 좋아요
├── follow/
│   ├── Follow.java                  # 팔로우 관계
│   └── FollowStatusType.java        # 팔로우 상태 enum
├── notification/
│   ├── Notification.java            # 알림 엔티티
│   ├── NotificationType.java        # 알림 타입 enum
│   └── metadata/                    # 알림 메타데이터
└── token/
    └── TokenPurpose.java            # 토큰 목적 enum
```

## 핵심 엔티티

### 1. User 엔티티

```java
// 위치: com.threadly.core.domain.user.User
public class User {
    private String userId;           // NanoID로 생성된 고유 식별자
    private String userName;         // 사용자명
    private String password;         // 암호화된 비밀번호
    private String email;           // 이메일
    private String phone;           // 전화번호
    private UserType userType;      // 사용자 타입 (USER, ADMIN)
    private UserStatusType userStatusType; // 상태
    private boolean isEmailVerified; // 이메일 인증 여부
    private boolean isPrivate;      // 비공개 계정 여부
    private UserProfile userProfile; // 프로필 정보
}
```

**주요 메서드:**
- `newUser()`: 새 사용자 생성 (상태: INCOMPLETE_PROFILE)
- `verifyEmail()`: 이메일 인증 처리
- `markAsActive()`, `markAsDeleted()`, `markAsBanned()`: 상태 변경
- `setUserProfile()`: 프로필 설정

### 2. Post 엔티티

```java
// 위치: com.threadly.core.domain.post.Post
public class Post {
    private String postId;          // NanoID로 생성된 고유 식별자
    private String userId;          // 작성자 ID
    private String content;         // 게시글 내용
    private int viewCount;          // 조회수
    private PostStatus status;      // 게시글 상태
    private LocalDateTime postedAt; // 작성 시간
}
```

**주요 메서드:**
- `newPost()`: 새 게시글 생성 (상태: ACTIVE)
- `updateContent()`: 내용 수정
- `increaseViewCount()`: 조회수 증가
- `addLike()`: 좋아요 생성
- `addComment()`: 댓글 생성
- `markAsDeleted()`, `markAsBlocked()`, `markAsArchived()`: 상태 변경

### 3. Follow 엔티티

```java
// 위치: com.threadly.core.domain.follow.Follow
public class Follow {
    private String followId;        // 팔로우 관계 ID
    private String followerId;      // 팔로워 ID
    private String followingId;     // 팔로잉 ID
    private FollowStatusType statusType; // 팔로우 상태
}
```

**주요 메서드:**
- `createFollow()`: 새 팔로우 관계 생성 (상태: PENDING)
- `markAsApproved()`: 팔로우 승인

### 4. Notification 엔티티

```java
// 위치: com.threadly.core.domain.notification.Notification
public class Notification {
    private String eventId;         // 알림 ID
    private String receiverId;      // 수신자 ID
    private NotificationType notificationType; // 알림 타입
    private LocalDateTime occurredAt; // 발생 시간
    private ActorProfile actorProfile; // 행위자 프로필
    private boolean isRead;         // 읽음 여부
    private NotificationMetaData metadata; // 메타데이터
}
```

## 관계 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            ENTITY RELATIONSHIP DIAGRAM                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────┐         ┌─────────────────┐                           │
│  │      User       │◆────────│   UserProfile   │                           │
│  │  - userId       │ 1     1 │  - userId       │                           │
│  │  - userName     │         │  - nickname     │                           │
│  │  - email        │         │  - statusMessage│                           │
│  │  - userType     │         │  - bio          │                           │
│  │  - userStatus   │         │  - genderType   │                           │
│  └─────────┬───────┘         └─────────┬───────┘                           │
│            │                           │                                   │
│            │ 1                         │ 1                                 │
│            │                           │                                   │
│            │ *                         │ *                                 │
│  ┌─────────▼───────┐         ┌─────────▼───────┐                           │
│  │      Post       │         │UserProfileImage │                           │
│  │  - postId       │         │  - imageId      │                           │
│  │  - userId       │         │  - imageUrl     │                           │
│  │  - content      │         └─────────────────┘                           │
│  │  - viewCount    │                                                       │
│  │  - status       │                                                       │
│  │  - postedAt     │                                                       │
│  └─────────┬───────┘                                                       │
│            │                                                               │
│            │ 1                                                             │
│            │                                                               │
│            │ *                                                             │
│  ┌─────────▼───────┐         ┌─────────────────┐                           │
│  │   PostComment   │         │    PostLike     │                           │
│  │  - commentId    │         │  - likeId       │                           │
│  │  - postId       │         │  - postId       │                           │
│  │  - userId       │         │  - userId       │                           │
│  │  - content      │         │  - likedAt      │                           │
│  │  - status       │         └─────────────────┘                           │
│  │  - createdAt    │                   ▲                                   │
│  └─────────┬───────┘                   │                                   │
│            │                           │ *                                 │
│            │ 1                         │                                   │
│            │                    ┌──────┴──────┐                            │
│            │ *                  │    User     │                            │
│  ┌─────────▼───────┐            │ (좋아요)    │                            │
│  │   CommentLike   │            └─────────────┘                            │
│  │  - likeId       │                                                       │
│  │  - commentId    │                                                       │
│  │  - userId       │                                                       │
│  │  - likedAt      │                                                       │
│  └─────────────────┘                                                       │
│                                                                             │
│  ┌─────────────────┐         ┌─────────────────┐                           │
│  │     Follow      │         │  Notification   │                           │
│  │  - followId     │         │  - eventId      │                           │
│  │  - followerId   │         │  - receiverId   │                           │
│  │  - followingId  │         │  - type         │                           │
│  │  - statusType   │         │  - occurredAt   │                           │
│  └─────────────────┘         │  - actorProfile │                           │
│           ▲                  │  - isRead       │                           │
│           │                  │  - metadata     │                           │
│           └──────────────────└─────────────────┘                           │
│                  User-User 관계                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 상태 관리

### User 상태 전이

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             USER STATUS TRANSITIONS                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│         ┌─ newUser() ─→ INCOMPLETE_PROFILE ─ setProfile() ─→ ACTIVE         │
│         │                       │                           │               │
│         │              markAsInactive()              markAsInactive()       │
│         │                       ▼                           ▼               │
│    REGISTRATION              INACTIVE ◄────────────────── ACTIVE            │
│         │                       │              markAsActive()               │
│         │              markAsBanned()                       │               │
│         │                       ▼                   markAsBanned()          │
│         └─ markAsDeleted() ─→ BANNED ◄────────────────────────┘             │
│                               │                                             │
│                        markAsDeleted()                                      │
│                               ▼                                             │
│                           DELETED                                           │
│                                                                             │
│  제약사항:                                                                   │
│  - DELETED 상태에서는 INACTIVE, BANNED로 변경 불가                           │
│  - BANNED 상태에서는 DELETED로만 변경 가능                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Post 상태 전이

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             POST STATUS TRANSITIONS                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│         newPost() ─→ ACTIVE ─┬─ markAsDeleted() ─→ DELETED                 │
│                              ├─ markAsBlocked() ─→ BLOCKED                 │
│                              └─ markAsArchived() ─→ ARCHIVE                │
│                                         │                                   │
│                              markAsUnblocked()                             │
│                                         ▼                                   │
│                                      ACTIVE                                │
│                                                                             │
│  제약사항:                                                                   │
│  - DELETED, ARCHIVE 상태에서는 되돌릴 수 없음                               │
│  - BLOCKED 상태에서만 ACTIVE로 복구 가능                                    │
│  - 좋아요는 ACTIVE 상태에서만 가능                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Follow 상태 전이

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            FOLLOW STATUS TRANSITIONS                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    createFollow() ─→ PENDING ─ markAsApproved() ─→ APPROVED                │
│                        │                                                    │
│            markAsSelf() (자기 자신)                                         │
│                        ▼                                                    │
│                      SELF                                                  │
│                                                                             │
│  상태 설명:                                                                  │
│  - PENDING: 팔로우 요청 대기 중                                             │
│  - APPROVED: 팔로우 승인됨                                                   │
│  - SELF: 자기 자신에 대한 팔로우 (특수 상태)                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 도메인 규칙

### 1. 식별자 생성
- 모든 엔티티 ID는 `RandomUtils.generateNanoId()`로 생성
- NanoID 사용으로 URL 안전성과 고유성 보장

### 2. 상태 검증
- 각 엔티티는 상태 변경 시 도메인 규칙 검증
- 불가능한 상태 전이 시 도메인 예외 발생

### 3. 비즈니스 로직 캡슐화
- 엔티티 내부에 비즈니스 규칙 구현
- 예: `Post.validateLikable()`, `User.markAsActive()`

### 4. 팩토리 메서드
- 엔티티 생성 시 정적 팩토리 메서드 사용
- 예: `User.newUser()`, `Post.newPost()`, `Follow.createFollow()`

### 5. 불변성 보장
- 중요한 속성들은 생성 후 변경 불가
- ID, 생성 시간 등은 불변

### 6. 테스트 지원
- `@VisibleForTesting` 어노테이션으로 테스트용 메서드 제공
- 테스트 전용 생성자와 팩토리 메서드 별도 구현

## 알림 메타데이터 구조

### NotificationMetaData 하위 클래스
- `PostLikeMeta`: 게시글 좋아요 알림
- `CommentLikeMeta`: 댓글 좋아요 알림
- `PostCommentMeta`: 게시글 댓글 알림
- `FollowMeta`: 팔로우 알림
- `FollowRequestMeta`: 팔로우 요청 알림
- `FollowAcceptMeta`: 팔로우 승인 알림

각 메타데이터는 알림 타입별 특화된 정보를 포함합니다.