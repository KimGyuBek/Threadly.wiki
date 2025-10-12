# Threadly 전체 테스트 목록

> Threadly-Service (70개 파일) + Notification-Service (13개 파일) = 총 83개 테스트 파일

## 목차
- [Threadly-Service 테스트](#threadly-service-테스트)
  - [인증/인가 (11개)](#1-인증인가-11개-파일)
  - [팔로우 (9개)](#2-팔로우-9개-파일)
  - [게시글 (25개)](#3-게시글-25개-파일)
  - [사용자 프로필 (10개)](#4-사용자-프로필-10개-파일)
  - [배치 작업 (7개)](#5-배치-작업-7개-파일)
  - [Redis 어댑터 (4개)](#6-redis-어댑터-4개-파일)
  - [도메인 (2개)](#7-도메인-2개-파일)
  - [서비스 (3개)](#8-서비스-3개-파일)
  - [공통 유틸리티 (1개)](#9-공통-유틸리티-1개-파일)
- [Notification-Service 테스트](#notification-service-테스트)

---

## Threadly-Service 테스트

**총 70개 테스트 파일, 500+ 테스트 메서드**

---

### 1. 인증/인가 (11개 파일)

#### 1.1 BaseApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/BaseApiTest.java`
**타입**: Base Class (테스트 메서드 없음)

**역할**: 모든 API 테스트의 기반 클래스
- MockMvc 기반 HTTP 요청 메서드 제공
- 공통 인증 헬퍼 메서드
- JSON 직렬화/역직렬화 유틸리티

**주요 메서드**:
- `sendGetRequest(accessToken, url, status)` - GET 요청
- `sendPostRequest(accessToken, url, status, body)` - POST 요청
- `sendPatchRequest(accessToken, url, status, body)` - PATCH 요청
- `sendDeleteRequest(accessToken, url, status)` - DELETE 요청
- `login(email, password)` - 로그인 헬퍼
- `validateFailResponse(response, errorCode)` - 실패 응답 검증

---

#### 1.2 LoginTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/controller/LoginTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `login_shouldSucceed_whenUserExistsAndCorrectPassword` | 정상 로그인 (이메일 인증 완료) |
| 2 | `login_shouldFail_whenUserNotExists` | 존재하지 않는 사용자 로그인 실패 |
| 3 | `login_shouldFail_whenPasswordIncorrect` | 잘못된 비밀번호 로그인 실패 |
| 4 | `login_shouldFail_whenEmailNotVerified` | 이메일 미인증 사용자 로그인 실패 |
| 5 | `login_shouldReturnAccessAndRefreshTokens_whenSuccessful` | Access/Refresh 토큰 모두 반환 검증 |
| 6 | `login_shouldIncreaseLoginAttempt_whenPasswordIncorrect` | 실패 시 시도 횟수 증가 |

**검증 항목**:
- JWT 토큰 발급
- 이메일 인증 상태 확인
- 로그인 실패 시 에러 코드
- 로그인 시도 횟수 추적

---

#### 1.3 LogoutTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/controller/LogoutTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `logout_shouldSucceed_whenAccessTokenValid` | 정상 로그아웃 |
| 2 | `logout_shouldFail_whenAccessTokenInvalid` | 잘못된 토큰으로 로그아웃 실패 |
| 3 | `logout_shouldBlacklistAccessToken_afterLogout` | 로그아웃 후 Access Token 블랙리스트 등록 |
| 4 | `logout_shouldDeleteRefreshToken_afterLogout` | Refresh Token Redis에서 삭제 |
| 5 | `logout_shouldFail_whenAlreadyLoggedOut` | 이미 로그아웃된 토큰 재사용 실패 |

**검증 항목**:
- Access Token 블랙리스트 처리
- Refresh Token 삭제
- 로그아웃 후 토큰 재사용 불가

---

#### 1.4 UserReAuthenticationTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/controller/UserReAuthenticationTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `reAuthenticate_shouldSucceed_whenPasswordCorrect` | 비밀번호 재인증 성공 |
| 2 | `reAuthenticate_shouldFail_whenPasswordIncorrect` | 잘못된 비밀번호 재인증 실패 |
| 3 | `reAuthenticate_shouldFail_whenUserNotAuthenticated` | 미인증 사용자 재인증 실패 |
| 4 | `reAuthenticate_shouldVerifyPasswordWithoutIssuingNewToken` | 토큰 재발급 없이 비밀번호만 검증 |

**검증 항목**:
- 민감한 작업 전 비밀번호 재확인
- 토큰 재발급 없이 검증만 수행

---

#### 1.5 JwtApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/controller/JwtApiTest.java`
**타입**: API Integration Test
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `accessProtectedResource_shouldSucceed_whenTokenValid` | 유효한 토큰으로 보호된 리소스 접근 |
| 2 | `accessProtectedResource_shouldFail_whenTokenExpired` | 만료된 토큰으로 접근 실패 |
| 3 | `accessProtectedResource_shouldFail_whenTokenInvalid` | 잘못된 토큰으로 접근 실패 |
| 4 | `accessProtectedResource_shouldFail_whenTokenMissing` | 토큰 없이 접근 실패 |
| 5 | `accessProtectedResource_shouldFail_whenUserProfileNotSet` | 프로필 미설정 사용자 접근 제한 |
| 6 | `reissueToken_shouldSucceed_whenRefreshTokenValid` | Refresh Token으로 토큰 갱신 |
| 7 | `reissueToken_shouldFail_whenRefreshTokenExpired` | 만료된 Refresh Token으로 갱신 실패 |
| 8 | `reissueToken_shouldRotateRefreshToken_whenReissued` | 토큰 갱신 시 Refresh Token도 갱신 |

**검증 항목**:
- JWT 검증 로직
- 토큰 만료 처리
- 프로필 설정 완료 여부 확인
- Refresh Token Rotation

---

#### 1.6 AuthManagerTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/AuthManagerTest.java`
**타입**: Integration Test
**테스트 수**: 0개 (주석 처리됨)

**비고**: 토큰 재발급 테스트가 주석 처리되어 있음

---

#### 1.7 LoginAttemptLimiterTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/auth/LoginAttemptLimiterTest.java`
**타입**: Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `checkLoginAttempt_shouldAllowLogin_whenAttemptCountBelowMax` | 시도 횟수가 5회 미만일 때 로그인 허용 |
| 2 | `checkLoginAttempt_shouldBlockLogin_whenAttemptCountReachesMax` | 5회 실패 시 로그인 차단 |
| 3 | `checkLoginAttempt_shouldResetAttemptCount_onSuccessfulLogin` | 성공 로그인 시 시도 횟수 초기화 |
| 4 | `checkLoginAttempt_shouldAllowLogin_afterTtlExpires` | TTL 만료 후 차단 해제 |
| 5 | `increaseLoginAttempt_shouldIncrementAttemptCount` | 실패 시 시도 횟수 증가 |

**검증 항목**:
- Redis 기반 로그인 시도 추적
- 5회 실패 시 차단 (429 Too Many Requests)
- TTL 기반 자동 차단 해제 (5분)

---

#### 1.8 LoginScenarioTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/scenario/auth/LoginScenarioTest.java`
**타입**: Scenario Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `loginAndAccessProtectedResource_shouldSucceed` | 로그인 후 보호된 리소스 접근 |
| 2 | `accessProtectedResource_shouldSucceed_afterTokenRefresh` | 토큰 만료 → 갱신 → 재접근 시나리오 |
| 3 | `multipleFailedLogins_shouldBlockUser_andUnblockAfterTtl` | 5회 실패 → 차단 → TTL 만료 → 차단 해제 시나리오 |
| 4 | `logout_shouldInvalidateTokens_andPreventAccessAfterLogout` | 로그아웃 → 토큰 무효화 → 접근 차단 시나리오 |

**검증 항목**:
- End-to-End 사용자 워크플로우
- 토큰 생명주기 전체 테스트
- 로그인 차단/해제 메커니즘

---

#### 1.9 LogoutScenarioTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/scenario/auth/LogoutScenarioTest.java`
**타입**: Scenario Test
**테스트 수**: 2개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `logout_shouldInvalidateAccessToken` | 로그아웃 후 Access Token 무효화 확인 |
| 2 | `logout_shouldDeleteRefreshToken_fromRedis` | 로그아웃 후 Refresh Token Redis 삭제 확인 |

---

#### 1.10 PasswordVerificationScenarioTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/scenario/auth/PasswordVerificationScenarioTest.java`
**타입**: Scenario Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `verifyPassword_shouldSucceed_whenPasswordCorrect` | 비밀번호 검증 성공 시나리오 |
| 2 | `verifyPassword_shouldFail_whenPasswordIncorrect` | 비밀번호 검증 실패 시나리오 |
| 3 | `sensitiveOperation_shouldRequirePasswordVerification_beforeExecution` | 민감한 작업 전 비밀번호 재확인 시나리오 |

---

#### 1.11 SampleTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/SampleTest.java`
**타입**: Sample Test
**테스트 수**: 1개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `sampleTest` | 테스트 환경 설정 확인용 샘플 테스트 |

---

### 2. 팔로우 (9개 파일)

#### 2.1 BaseFollowApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/BaseFollowApiTest.java`
**타입**: Base Class
**테스트 수**: 0개 (헬퍼 클래스)

**주요 메서드**:
- `sendFollowUserRequest()` - 팔로우 요청
- `sendUnfollowRequest()` - 언팔로우 요청
- `sendHandleFollowRequestRequest()` - 팔로우 요청 승인/거절
- `sendGetFollowersRequest()` - 팔로워 목록 조회
- `sendGetFollowingsRequest()` - 팔로잉 목록 조회
- `sendGetFollowRequestsRequest()` - 팔로우 요청 목록 조회
- `sendCancelFollowRequestRequest()` - 팔로우 요청 취소
- `sendRemoveFollowerRequest()` - 팔로워 제거

---

#### 2.2 FollowUserApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/FollowUserApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `followUser_shouldApproveImmediately_whenTargetUserPublic` | 공개 계정 팔로우 시 즉시 APPROVED |
| 2 | `followUser_shouldBePending_whenTargetUserPrivate` | 비공개 계정 팔로우 시 PENDING 상태 |
| 3 | `followUser_shouldFail_whenUserNotExists` | 존재하지 않는 사용자 팔로우 실패 |
| 4 | `followUser_shouldFail_whenSelfFollow` | 자기 자신 팔로우 실패 |
| 5 | `followUser_shouldBeIdempotent_whenAlreadyFollowing` | 이미 팔로우 중일 때 멱등성 |
| 6 | `followUser_shouldFail_whenUserInactive` | 비활성 사용자 팔로우 실패 |

**검증 항목**:
- 공개/비공개 계정 팔로우 로직
- 팔로우 상태 (PENDING/APPROVED)
- 자기 팔로우 방지
- 멱등성 보장

---

#### 2.3 UnfollowApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/UnfollowApiTest.java`
**타입**: API Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `unfollow_shouldSucceed_whenFollowRelationExists` | 팔로우 관계 존재 시 언팔로우 성공 |
| 2 | `unfollow_shouldFail_whenFollowRelationNotExists` | 팔로우 관계 없을 때 언팔로우 실패 |
| 3 | `unfollow_shouldBeIdempotent_whenCalledMultipleTimes` | 언팔로우 멱등성 |

---

#### 2.4 HandleFollowRequestApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/HandleFollowRequestApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `handleFollowRequest_shouldApprove_whenActionIsAccept` | 팔로우 요청 승인 |
| 2 | `handleFollowRequest_shouldReject_whenActionIsReject` | 팔로우 요청 거절 |
| 3 | `handleFollowRequest_shouldFail_whenRequestNotExists` | 존재하지 않는 요청 처리 실패 |
| 4 | `handleFollowRequest_shouldFail_whenUserNotAuthorized` | 권한 없는 사용자의 요청 처리 실패 |
| 5 | `handleFollowRequest_shouldFail_whenRequestAlreadyHandled` | 이미 처리된 요청 재처리 실패 |
| 6 | `handleFollowRequest_shouldCreateFollowRelation_whenApproved` | 승인 시 팔로우 관계 생성 |

---

#### 2.5 GetFollowersApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/GetFollowersApiTest.java`
**타입**: API Integration Test
**테스트 수**: 11개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getFollowers_shouldReturnAllFollowers_whenNoFilters` | 팔로워 전체 목록 조회 |
| 2 | `getFollowers_shouldReturnEmptyList_whenNoFollowers` | 팔로워 없을 때 빈 목록 반환 |
| 3 | `getFollowers_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 (30명 팔로워) |
| 4 | `getFollowers_shouldExcludeDeletedUsers` | DELETED 상태 사용자 제외 |
| 5 | `getFollowers_shouldExcludeInactiveUsers` | INACTIVE 상태 사용자 제외 |
| 6 | `getFollowers_shouldReturnPrivateAccountFollowers_whenOwner` | 비공개 계정 본인의 팔로워 조회 |
| 7 | `getFollowers_shouldFail_whenPrivateAccountAndNotOwner` | 비공개 계정 타인의 팔로워 조회 실패 |
| 8 | `getFollowers_shouldSortByFollowedAt_descending` | 팔로우 날짜 기준 내림차순 정렬 |
| 9 | `getFollowers_shouldReturnCorrectFollowerInfo` | 팔로워 정보 (닉네임, 프로필 이미지) 검증 |
| 10 | `getFollowers_shouldHandleLargeFollowerCount` | 대량 팔로워 처리 (100명) |
| 11 | `getFollowers_shouldReturnOnlyApprovedFollows` | APPROVED 상태만 조회 |

---

#### 2.6 GetFollowingsApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/GetFollowingsApiTest.java`
**타입**: API Integration Test
**테스트 수**: 10개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getFollowings_shouldReturnAllFollowings_whenNoFilters` | 팔로잉 전체 목록 조회 |
| 2 | `getFollowings_shouldReturnEmptyList_whenNoFollowings` | 팔로잉 없을 때 빈 목록 반환 |
| 3 | `getFollowings_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 4 | `getFollowings_shouldExcludeDeletedUsers` | DELETED 상태 사용자 제외 |
| 5 | `getFollowings_shouldExcludeInactiveUsers` | INACTIVE 상태 사용자 제외 |
| 6 | `getFollowings_shouldReturnPrivateAccountFollowings_whenOwner` | 비공개 계정 본인의 팔로잉 조회 |
| 7 | `getFollowings_shouldFail_whenPrivateAccountAndNotOwner` | 비공개 계정 타인의 팔로잉 조회 실패 |
| 8 | `getFollowings_shouldSortByFollowedAt_descending` | 팔로우 날짜 기준 내림차순 정렬 |
| 9 | `getFollowings_shouldReturnCorrectFollowingInfo` | 팔로잉 정보 검증 |
| 10 | `getFollowings_shouldReturnOnlyApprovedFollows` | APPROVED 상태만 조회 |

---

#### 2.7 GetFollowRequestsApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/GetFollowRequestsApiTest.java`
**타입**: API Integration Test
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getFollowRequests_shouldReturnAllPendingRequests` | 대기 중인 팔로우 요청 전체 조회 |
| 2 | `getFollowRequests_shouldReturnEmptyList_whenNoRequests` | 요청 없을 때 빈 목록 반환 |
| 3 | `getFollowRequests_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 4 | `getFollowRequests_shouldOnlyReturnPendingStatus` | PENDING 상태만 조회 (APPROVED/REJECTED 제외) |
| 5 | `getFollowRequests_shouldExcludeDeletedUsers` | DELETED 상태 사용자 제외 |
| 6 | `getFollowRequests_shouldExcludeInactiveUsers` | INACTIVE 상태 사용자 제외 |
| 7 | `getFollowRequests_shouldSortByRequestedAt_descending` | 요청 날짜 기준 내림차순 정렬 |
| 8 | `getFollowRequests_shouldReturnCorrectRequesterInfo` | 요청자 정보 검증 |

---

#### 2.8 GetFollowStatsApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/GetFollowStatsApiTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getFollowStats_shouldReturnCorrectCounts` | 팔로워/팔로잉 개수 정확성 |
| 2 | `getFollowStats_shouldExcludeDeletedUsers` | DELETED 사용자 제외 |
| 3 | `getFollowStats_shouldExcludeInactiveUsers` | INACTIVE 사용자 제외 |
| 4 | `getFollowStats_shouldOnlyCountApprovedFollows` | APPROVED 상태만 카운트 |

---

#### 2.9 CancelFollowRequestApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/CancelFollowRequestApiTest.java`
**타입**: API Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `cancelFollowRequest_shouldSucceed_whenRequestExists` | 팔로우 요청 취소 성공 |
| 2 | `cancelFollowRequest_shouldFail_whenRequestNotExists` | 존재하지 않는 요청 취소 실패 |
| 3 | `cancelFollowRequest_shouldBeIdempotent` | 요청 취소 멱등성 |

---

#### 2.10 RemoveFollowerApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/follow/RemoveFollowerApiTest.java`
**타입**: API Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `removeFollower_shouldSucceed_whenFollowerExists` | 팔로워 제거 성공 |
| 2 | `removeFollower_shouldFail_whenFollowerNotExists` | 팔로워 아닐 때 제거 실패 |
| 3 | `removeFollower_shouldBeIdempotent` | 팔로워 제거 멱등성 |

---

### 3. 게시글 (25개 파일)

#### 3.1 BasePostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/BasePostApiTest.java`
**타입**: Base Class
**테스트 수**: 0개 (헬퍼 클래스)

**주요 메서드**:
- `sendCreatePostRequest()` - 게시글 생성
- `sendUpdatePostRequest()` - 게시글 수정
- `sendDeletePostRequest()` - 게시글 삭제
- `sendGetPostRequest()` - 게시글 단건 조회
- `sendGetPostListRequest()` - 게시글 목록 조회
- `sendLikePostRequest()` - 게시글 좋아요
- `sendUnlikePostRequest()` - 게시글 좋아요 취소

---

#### 3.2 CreatePostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/CreatePostApiTest.java`
**타입**: API Integration Test
**테스트 수**: 7개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createPost_shouldSucceed_whenContentValid` | 유효한 콘텐츠로 게시글 생성 |
| 2 | `createPost_shouldFail_whenContentEmpty` | 빈 콘텐츠로 생성 실패 |
| 3 | `createPost_shouldFail_whenContentTooLong` | 1000자 초과 콘텐츠 생성 실패 |
| 4 | `createPost_shouldFail_whenUserNotAuthenticated` | 미인증 사용자 생성 실패 |
| 5 | `createPost_shouldInitializeViewCountToZero` | 조회수 0으로 초기화 |
| 6 | `createPost_shouldSetStatusToActive_byDefault` | 기본 상태 ACTIVE |
| 7 | `createPost_shouldReturnCreatedPostDetails` | 생성된 게시글 정보 반환 검증 |

---

#### 3.3 UpdatePostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/UpdatePostApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `updatePost_shouldSucceed_whenOwnerUpdates` | 작성자가 게시글 수정 |
| 2 | `updatePost_shouldFail_whenNonOwnerUpdates` | 타인의 게시글 수정 실패 |
| 3 | `updatePost_shouldFail_whenPostNotExists` | 존재하지 않는 게시글 수정 실패 |
| 4 | `updatePost_shouldFail_whenPostDeleted` | DELETED 상태 게시글 수정 실패 |
| 5 | `updatePost_shouldUpdateOnlyContent_notMetadata` | 콘텐츠만 수정 (메타데이터 불변) |
| 6 | `updatePost_shouldValidateContentLength` | 콘텐츠 길이 검증 |

---

#### 3.4 DeletePostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/DeletePostApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `deletePost_shouldSucceed_whenOwnerDeletes` | 작성자가 게시글 삭제 (Soft Delete) |
| 2 | `deletePost_shouldFail_whenNonOwnerDeletes` | 타인의 게시글 삭제 실패 |
| 3 | `deletePost_shouldFail_whenPostNotExists` | 존재하지 않는 게시글 삭제 실패 |
| 4 | `deletePost_shouldSetStatusToDeleted_notHardDelete` | 상태만 DELETED로 변경 (Hard Delete 아님) |
| 5 | `deletePost_shouldBeIdempotent` | 이미 삭제된 게시글 재삭제 멱등성 |

---

#### 3.5 GetPostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/GetPostApiTest.java`
**타입**: API Integration Test
**테스트 수**: 12개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getPost_shouldSucceed_whenPostExists` | 게시글 단건 조회 |
| 2 | `getPost_shouldFail_whenPostNotExists` | 존재하지 않는 게시글 조회 실패 |
| 3 | `getPost_shouldFail_whenPostDeleted` | DELETED 게시글 조회 실패 |
| 4 | `getPost_shouldFail_whenPostBlocked` | BLOCKED 게시글 조회 실패 |
| 5 | `getPost_shouldReturnPostWithAuthorInfo` | 작성자 정보 포함 반환 |
| 6 | `getPostList_shouldReturnAllActivePosts` | 활성 게시글 목록 조회 |
| 7 | `getPostList_shouldExcludeDeletedPosts` | DELETED 게시글 제외 |
| 8 | `getPostList_shouldExcludeBlockedPosts` | BLOCKED 게시글 제외 |
| 9 | `getPostList_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 10 | `getPostList_shouldSortByCreatedAt_descending` | 생성 날짜 내림차순 정렬 |
| 11 | `getPostList_shouldFilterByAuthor` | 작성자별 필터링 |
| 12 | `getPostList_shouldReturnEmptyList_whenNoPosts` | 게시글 없을 때 빈 목록 |

---

#### 3.6 UpdatePostStatusApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/UpdatePostStatusApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `updatePostStatus_shouldArchive_whenOwnerArchives` | 작성자가 ARCHIVED로 변경 |
| 2 | `updatePostStatus_shouldUnarchive_whenOwnerUnarchives` | ARCHIVED → ACTIVE 변경 |
| 3 | `updatePostStatus_shouldFail_whenNonOwnerUpdatesStatus` | 타인이 상태 변경 실패 |
| 4 | `updatePostStatus_shouldFail_whenInvalidTransition` | 잘못된 상태 전환 실패 |
| 5 | `updatePostStatus_shouldFail_whenPostDeleted` | DELETED 게시글 상태 변경 불가 |
| 6 | `updatePostStatus_shouldValidateAllowedTransitions` | 허용된 상태 전환만 가능 |

---

#### 3.7 IncreaseViewCountApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/view/IncreaseViewCountApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `increaseViewCount_shouldIncrement_whenUserFirstView` | 첫 조회 시 조회수 증가 |
| 2 | `increaseViewCount_shouldNotIncrement_whenUserViewedWithin24Hours` | 24시간 내 재조회 시 증가 안 함 (Redis 중복 방지) |
| 3 | `increaseViewCount_shouldIncrement_after24Hours` | 24시간 후 재조회 시 증가 |
| 4 | `increaseViewCount_shouldTrackPerUser` | 사용자별 조회 추적 |
| 5 | `increaseViewCount_shouldHandleConcurrentRequests` | 동시 요청 처리 (Race Condition 방지) |

**검증 항목**:
- Redis 기반 중복 조회 방지
- TTL 24시간 설정
- 사용자별 조회 이력 관리

---

#### 3.8 LikePostApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/like/LikePostApiTest.java`
**타입**: API Integration Test
**테스트 수**: 7개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `likePost_shouldSucceed_whenUserLikesPost` | 게시글 좋아요 |
| 2 | `likePost_shouldBeIdempotent_whenUserLikesTwice` | 중복 좋아요 멱등성 |
| 3 | `likePost_shouldFail_whenPostNotExists` | 존재하지 않는 게시글 좋아요 실패 |
| 4 | `likePost_shouldFail_whenPostDeleted` | DELETED 게시글 좋아요 불가 |
| 5 | `likePost_shouldFail_whenPostBlocked` | BLOCKED 게시글 좋아요 불가 |
| 6 | `likePost_shouldIncrementLikeCount` | 좋아요 개수 증가 |
| 7 | `likePost_shouldCreateLikeRelation` | 좋아요 관계 생성 |

---

#### 3.9 DeletePostLikeApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/like/DeletePostLikeApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `unlikePost_shouldSucceed_whenUserHasLiked` | 좋아요 취소 성공 |
| 2 | `unlikePost_shouldFail_whenUserHasNotLiked` | 좋아요 안 한 게시글 취소 실패 |
| 3 | `unlikePost_shouldBeIdempotent` | 좋아요 취소 멱등성 |
| 4 | `unlikePost_shouldDecrementLikeCount` | 좋아요 개수 감소 |
| 5 | `unlikePost_shouldDeleteLikeRelation` | 좋아요 관계 삭제 |

---

#### 3.10 GetPostLikeApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/like/GetPostLikeApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getPostLikes_shouldReturnAllLikes` | 게시글 좋아요 목록 조회 |
| 2 | `getPostLikes_shouldReturnEmptyList_whenNoLikes` | 좋아요 없을 때 빈 목록 |
| 3 | `getPostLikes_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 4 | `getPostLikes_shouldReturnLikerInfo` | 좋아요 누른 사용자 정보 포함 |
| 5 | `getPostLikes_shouldSortByLikedAt_descending` | 좋아요 날짜 내림차순 정렬 |
| 6 | `getPostLikes_shouldExcludeDeletedUsers` | DELETED 사용자 제외 |

---

#### 3.11 CreatePostCommentApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/CreatePostCommentApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createComment_shouldSucceed_whenContentValid` | 댓글 작성 성공 |
| 2 | `createComment_shouldFail_whenContentEmpty` | 빈 내용 댓글 작성 실패 |
| 3 | `createComment_shouldFail_whenPostNotExists` | 존재하지 않는 게시글에 댓글 실패 |
| 4 | `createComment_shouldFail_whenPostDeleted` | DELETED 게시글 댓글 불가 |
| 5 | `createComment_shouldFail_whenPostBlocked` | BLOCKED 게시글 댓글 불가 |
| 6 | `createComment_shouldIncrementCommentCount` | 게시글 댓글 개수 증가 |

---

#### 3.12 GetPostCommentApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/GetPostCommentApiTest.java`
**타입**: API Integration Test
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getComments_shouldReturnAllComments` | 게시글 댓글 전체 조회 |
| 2 | `getComments_shouldReturnEmptyList_whenNoComments` | 댓글 없을 때 빈 목록 |
| 3 | `getComments_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 4 | `getComments_shouldExcludeDeletedComments` | DELETED 댓글 제외 |
| 5 | `getComments_shouldExcludeBlockedComments` | BLOCKED 댓글 제외 |
| 6 | `getComments_shouldReturnCommenterInfo` | 댓글 작성자 정보 포함 |
| 7 | `getComments_shouldSortByCreatedAt_descending` | 작성 날짜 내림차순 정렬 |
| 8 | `getComments_shouldExcludeCommentsFromDeletedUsers` | DELETED 사용자 댓글 제외 |

---

#### 3.13 UpdatePostCommentApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/UpdatePostCommentApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `updateComment_shouldSucceed_whenOwnerUpdates` | 작성자가 댓글 수정 |
| 2 | `updateComment_shouldFail_whenNonOwnerUpdates` | 타인의 댓글 수정 실패 |
| 3 | `updateComment_shouldFail_whenCommentNotExists` | 존재하지 않는 댓글 수정 실패 |
| 4 | `updateComment_shouldFail_whenCommentDeleted` | DELETED 댓글 수정 불가 |
| 5 | `updateComment_shouldUpdateOnlyContent` | 내용만 수정 |

---

#### 3.14 CreatePostCommentLikeApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/like/CreatePostCommentLikeApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `likeComment_shouldSucceed_whenUserLikesComment` | 댓글 좋아요 |
| 2 | `likeComment_shouldBeIdempotent` | 댓글 좋아요 멱등성 |
| 3 | `likeComment_shouldFail_whenCommentNotExists` | 존재하지 않는 댓글 좋아요 실패 |
| 4 | `likeComment_shouldFail_whenCommentDeleted` | DELETED 댓글 좋아요 불가 |
| 5 | `likeComment_shouldFail_whenCommentBlocked` | BLOCKED 댓글 좋아요 불가 |
| 6 | `likeComment_shouldIncrementLikeCount` | 댓글 좋아요 개수 증가 |

---

#### 3.15 DeletePostCommentLikeApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/like/DeletePostCommentLikeApiTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `unlikeComment_shouldSucceed_whenUserHasLiked` | 댓글 좋아요 취소 |
| 2 | `unlikeComment_shouldFail_whenUserHasNotLiked` | 좋아요 안 한 댓글 취소 실패 |
| 3 | `unlikeComment_shouldBeIdempotent` | 댓글 좋아요 취소 멱등성 |
| 4 | `unlikeComment_shouldDecrementLikeCount` | 댓글 좋아요 개수 감소 |

---

#### 3.16 GetPostCommentLikeApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/controller/comment/like/GetPostCommentLikeApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getCommentLikes_shouldReturnAllLikes` | 댓글 좋아요 목록 조회 |
| 2 | `getCommentLikes_shouldReturnEmptyList_whenNoLikes` | 좋아요 없을 때 빈 목록 |
| 3 | `getCommentLikes_shouldPaginate_usingCursor` | 커서 기반 페이지네이션 |
| 4 | `getCommentLikes_shouldReturnLikerInfo` | 좋아요 누른 사용자 정보 |
| 5 | `getCommentLikes_shouldExcludeDeletedUsers` | DELETED 사용자 제외 |

---

#### 3.17 BasePostImageApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/image/BasePostImageApiTest.java`
**타입**: Base Class
**테스트 수**: 0개 (헬퍼 클래스)

**주요 메서드**:
- `sendUploadPostImageRequest()` - 이미지 업로드
- `createMockMultipartFile()` - MockMultipartFile 생성
- `createValidImage()` - 유효한 이미지 생성
- `createInvalidImage()` - 잘못된 이미지 생성

---

#### 3.18 UploadPostImageValidateApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/image/UploadPostImageValidateApiTest.java`
**타입**: API Integration Test
**테스트 수**: 10개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `uploadImage_shouldSucceed_whenImageValid` | 유효한 이미지 업로드 |
| 2 | `uploadImage_shouldFail_whenImageTooLarge` | 5MB 초과 이미지 업로드 실패 |
| 3 | `uploadImage_shouldFail_whenInvalidExtension` | 허용되지 않은 확장자 (txt, pdf) 실패 |
| 4 | `uploadImage_shouldFail_whenInvalidMimeType` | 잘못된 MIME 타입 실패 |
| 5 | `uploadImage_shouldFail_whenAspectRatioInvalid` | 허용되지 않은 비율 (예: 16:9) 실패 |
| 6 | `uploadImage_shouldSucceed_whenAspectRatio1to1` | 1:1 비율 허용 |
| 7 | `uploadImage_shouldSucceed_whenAspectRatio4to5` | 4:5 비율 허용 |
| 8 | `uploadImage_shouldFail_whenImageCountExceeds10` | 최대 10장 초과 업로드 실패 |
| 9 | `uploadImage_shouldSetTemporaryStatus_afterUpload` | 업로드 후 TEMPORARY 상태 설정 |
| 10 | `uploadImage_shouldGenerateUniqueImageId` | 고유 이미지 ID 생성 |

**검증 항목**:
- 파일 크기: 최대 5MB
- 허용 확장자: jpg, jpeg, png, gif, webp
- 허용 비율: 1:1, 4:5
- 최대 업로드: 10장
- 임시 상태: TEMPORARY (게시글 생성 전)

---

#### 3.19 CreatePostWithImageTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/post/image/CreatePostWithImageTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createPost_shouldSucceed_withSingleImage` | 이미지 1장 포함 게시글 생성 |
| 2 | `createPost_shouldSucceed_withMultipleImages` | 이미지 여러 장 포함 게시글 생성 |
| 3 | `createPost_shouldFail_withoutImage` | 이미지 없이 게시글 생성 실패 |
| 4 | `createPost_shouldChangeImageStatusToConfirmed` | TEMPORARY → CONFIRMED 상태 변경 |
| 5 | `createPost_shouldFail_whenImageNotOwned` | 타인의 이미지로 게시글 생성 실패 |
| 6 | `createPost_shouldFail_whenImageExpired` | 만료된 임시 이미지로 생성 실패 |

---

### 4. 사용자 프로필 (10개 파일)

#### 4.1 BaseUserApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/BaseUserApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

**주요 메서드**:
- 사용자 관련 공통 HTTP 요청 메서드

---

#### 4.2 BaseMyProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/BaseMyProfileApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

**주요 메서드**:
- `sendCreateMyProfileRequest()` - 프로필 생성
- `sendGetMyProfileRequest()` - 내 프로필 조회
- `sendUpdateMyProfileRequest()` - 프로필 수정
- `sendValidateNicknameRequest()` - 닉네임 중복 확인

---

#### 4.3 CreateMyProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/CreateMyProfileApiTest.java`
**타입**: API Integration Test
**테스트 수**: 7개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createProfile_shouldSucceed_whenDataValid` | 프로필 생성 성공 |
| 2 | `createProfile_shouldFail_whenNicknameEmpty` | 닉네임 없이 생성 실패 |
| 3 | `createProfile_shouldFail_whenNicknameDuplicate` | 중복 닉네임 생성 실패 |
| 4 | `createProfile_shouldFail_whenAlreadyHasProfile` | 이미 프로필 있을 때 생성 실패 |
| 5 | `createProfile_shouldSetDefaultValues_whenOptionalFieldsEmpty` | 선택 필드 기본값 설정 |
| 6 | `createProfile_shouldAllowPublicAccount_byDefault` | 기본 공개 계정 설정 |
| 7 | `createProfile_shouldAllowPrivateAccount_whenSpecified` | 비공개 계정 설정 가능 |

---

#### 4.4 GetMyProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/GetMyProfileApiTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getMyProfile_shouldSucceed_whenProfileExists` | 내 프로필 조회 성공 |
| 2 | `getMyProfile_shouldFail_whenProfileNotSet` | 프로필 미설정 시 조회 실패 |
| 3 | `getMyProfile_shouldReturnAllProfileFields` | 모든 프로필 필드 반환 |
| 4 | `getMyProfile_shouldReturnFollowStats` | 팔로워/팔로잉 통계 포함 |

---

#### 4.5 UpdateMyProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/UpdateMyProfileApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `updateProfile_shouldSucceed_whenDataValid` | 프로필 수정 성공 |
| 2 | `updateProfile_shouldFail_whenNicknameDuplicate` | 중복 닉네임으로 수정 실패 |
| 3 | `updateProfile_shouldAllowPartialUpdate` | 일부 필드만 수정 |
| 4 | `updateProfile_shouldChangePrivacy_toPrivate` | 공개 → 비공개 전환 |
| 5 | `updateProfile_shouldChangePrivacy_toPublic` | 비공개 → 공개 전환 |
| 6 | `updateProfile_shouldUpdateStatusMessage` | 상태 메시지 수정 |

---

#### 4.6 ValidateMyProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/ValidateMyProfileApiTest.java`
**타입**: API Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `validateNickname_shouldReturnAvailable_whenNicknameNotExists` | 사용 가능한 닉네임 |
| 2 | `validateNickname_shouldReturnUnavailable_whenNicknameDuplicate` | 중복 닉네임 |
| 3 | `validateNickname_shouldReturnAvailable_whenOwnNickname` | 본인 닉네임은 사용 가능 |

---

#### 4.7 BaseProfileImageApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/image/BaseProfileImageApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

---

#### 4.8 UploadProfileImageApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/image/UploadProfileImageApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `uploadProfileImage_shouldSucceed_whenImageValid` | 프로필 이미지 업로드 |
| 2 | `uploadProfileImage_shouldFail_whenImageTooLarge` | 5MB 초과 업로드 실패 |
| 3 | `uploadProfileImage_shouldFail_whenInvalidExtension` | 잘못된 확장자 실패 |
| 4 | `uploadProfileImage_shouldReplacePreviousImage` | 기존 이미지 교체 |
| 5 | `uploadProfileImage_shouldDeleteOldImage_afterUpload` | 이전 이미지 삭제 |
| 6 | `uploadProfileImage_shouldUpdateProfileImageUrl` | 프로필 이미지 URL 업데이트 |

---

#### 4.9 ChangePasswordApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/account/ChangePasswordApiTest.java`
**타입**: API Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `changePassword_shouldSucceed_whenCurrentPasswordCorrect` | 비밀번호 변경 성공 |
| 2 | `changePassword_shouldFail_whenCurrentPasswordIncorrect` | 현재 비밀번호 틀림 실패 |
| 3 | `changePassword_shouldFail_whenNewPasswordSameAsCurrent` | 현재와 동일한 비밀번호 실패 |
| 4 | `changePassword_shouldRequireReAuthentication` | 비밀번호 재확인 필요 |
| 5 | `changePassword_shouldHashNewPassword` | 새 비밀번호 해싱 검증 |

---

#### 4.10 DeactivateMyAccountApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/account/DeactivateMyAccountApiTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `deactivateAccount_shouldSucceed_whenPasswordCorrect` | 계정 비활성화 성공 |
| 2 | `deactivateAccount_shouldFail_whenPasswordIncorrect` | 비밀번호 틀림 실패 |
| 3 | `deactivateAccount_shouldSetStatusToInactive` | 상태 INACTIVE로 변경 |
| 4 | `deactivateAccount_shouldBeReversible` | 재활성화 가능 (로그인 시) |

---

#### 4.11 WithdrawMyAccountApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/me/account/WithdrawMyAccountApiTest.java`
**타입**: API Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `withdrawAccount_shouldSucceed_whenPasswordCorrect` | 계정 탈퇴 성공 |
| 2 | `withdrawAccount_shouldFail_whenPasswordIncorrect` | 비밀번호 틀림 실패 |
| 3 | `withdrawAccount_shouldSetStatusToDeleted` | 상태 DELETED로 변경 |
| 4 | `withdrawAccount_shouldNotBeReversible` | 탈퇴 후 재가입 불가 (영구 삭제) |

---

#### 4.12 BaseUserProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/profile/BaseUserProfileApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

---

#### 4.13 GetUserProfileApiTest.java
**경로**: `threadly-apps/app-api/src/test/java/com/threadly/user/controller/profile/GetUserProfileApiTest.java`
**타입**: API Integration Test
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getUserProfile_shouldSucceed_whenPublicAccount` | 공개 계정 프로필 조회 |
| 2 | `getUserProfile_shouldFail_whenPrivateAccountAndNotFollowing` | 비공개 계정 미팔로우 시 조회 실패 |
| 3 | `getUserProfile_shouldSucceed_whenPrivateAccountAndFollowing` | 비공개 계정 팔로우 중이면 조회 가능 |
| 4 | `getUserProfile_shouldFail_whenUserNotExists` | 존재하지 않는 사용자 조회 실패 |
| 5 | `getUserProfile_shouldFail_whenUserDeleted` | DELETED 사용자 조회 실패 |
| 6 | `getUserProfile_shouldReturnFollowStats` | 팔로워/팔로잉 통계 포함 |

---

### 5. 배치 작업 (7개 파일)

#### 5.1 BaseBatchTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/BaseBatchTest.java`
**타입**: Base Class
**테스트 수**: 0개

**주요 기능**:
- `@SpringBatchTest` 설정
- `JobLauncherTestUtils` 주입
- 배치 작업 실행 헬퍼 메서드

---

#### 5.2 PostHardDeleteDeletedStatusJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/post/PostHardDeleteDeletedStatusJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredDeletedPosts` | 보관 기간 초과 DELETED 게시글 Hard Delete |
| 2 | `hardDeleteJob_shouldNotDeleteRecentDeletedPosts` | 보관 기간 미초과 DELETED 게시글 유지 |
| 3 | `hardDeleteJob_shouldNotDeleteActivePosts` | ACTIVE 상태 게시글 유지 |
| 4 | `hardDeleteJob_shouldCompleteSuccessfully` | 배치 작업 성공 검증 |

**검증 항목**:
- 보관 기간: 30일 (설정 가능)
- DELETED 상태 게시글만 대상
- modified_at < threshold 조건

---

#### 5.3 PostImageHardDeleteTemporaryStatusJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/postImage/PostImageHardDeleteTemporaryStatusJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredTemporaryImages` | 보관 기간 초과 TEMPORARY 이미지 삭제 |
| 2 | `hardDeleteJob_shouldNotDeleteRecentTemporaryImages` | 보관 기간 미초과 TEMPORARY 이미지 유지 |
| 3 | `hardDeleteJob_shouldNotDeleteConfirmedImages` | CONFIRMED 이미지 유지 |
| 4 | `hardDeleteJob_shouldCompleteSuccessfully` | 배치 작업 성공 검증 |

**검증 항목**:
- TEMPORARY 상태 이미지 대상
- 게시글에 첨부되지 않은 임시 이미지 삭제

---

#### 5.4 PostImageHardDeleteDeletedStatusJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/postImage/PostImageHardDeleteDeletedStatusJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredDeletedImages` | 보관 기간 초과 DELETED 이미지 삭제 |
| 2 | `hardDeleteJob_shouldNotDeleteRecentDeletedImages` | 보관 기간 미초과 DELETED 이미지 유지 |
| 3 | `hardDeleteJob_shouldNotDeleteActiveImages` | ACTIVE 이미지 유지 |
| 4 | `hardDeleteJob_shouldCompleteSuccessfully` | 배치 작업 성공 검증 |

---

#### 5.5 ImageHardDeleteTemporaryJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/image/temporary/ImageHardDeleteTemporaryJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredTemporaryImages` | 만료된 임시 이미지 삭제 |
| 2 | `hardDeleteJob_shouldNotDeleteRecentImages` | 최근 이미지 유지 |
| 3 | `hardDeleteJob_shouldCompleteSuccessfully` | 작업 완료 검증 |

---

#### 5.6 ImageHardDeleteDeletedJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/image/deleted/ImageHardDeleteDeletedJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredDeletedImages` | 만료된 삭제 이미지 Hard Delete |
| 2 | `hardDeleteJob_shouldNotDeleteRecentDeletedImages` | 최근 삭제 이미지 유지 |
| 3 | `hardDeleteJob_shouldCompleteSuccessfully` | 작업 완료 검증 |

---

#### 5.7 UserHardDeleteDeletedStatusJobConfigTest.java
**경로**: `threadly-apps/app-batch/src/test/java/com/threadly/batch/job/user/UserHardDeleteDeletedStatusJobConfigTest.java`
**타입**: Batch Integration Test
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `hardDeleteJob_shouldDeleteExpiredDeletedUsers` | 보관 기간 초과 DELETED 사용자 삭제 |
| 2 | `hardDeleteJob_shouldNotDeleteRecentDeletedUsers` | 보관 기간 미초과 DELETED 사용자 유지 |
| 3 | `hardDeleteJob_shouldNotDeleteActiveUsers` | ACTIVE 사용자 유지 |
| 4 | `hardDeleteJob_shouldCompleteSuccessfully` | 작업 완료 검증 |

---

### 6. Redis 어댑터 (4개 파일)

#### 6.1 LoginAttemptRedisAdapterTest.java
**경로**: `threadly-adapters/adapter-redis/src/test/java/com/threadly/adapter/redis/auth/LoginAttemptRedisAdapterTest.java`
**타입**: Integration Test (Redis)
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `increaseLoginAttempt_shouldIncrementCount` | 로그인 실패 시 시도 횟수 증가 |
| 2 | `getLoginAttemptCount_shouldReturnCorrectCount` | 현재 시도 횟수 조회 |
| 3 | `checkLoginAttempt_shouldBlockWhenMaxAttempts` | 5회 실패 시 차단 |
| 4 | `resetLoginAttempt_shouldClearCount` | 성공 시 시도 횟수 초기화 |
| 5 | `loginAttempt_shouldExpireAfterTtl` | TTL 후 자동 만료 (5분) |
| 6 | `loginAttempt_shouldSetCorrectTtl` | TTL 설정 검증 |

---

#### 6.2 PostViewCountRedisAdapterTest.java
**경로**: `threadly-adapters/adapter-redis/src/test/java/com/threadly/adapter/redis/post/PostViewCountRedisAdapterTest.java`
**타입**: Integration Test (Redis)
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `recordPostView_shouldStoreUserView` | 사용자 조회 기록 저장 |
| 2 | `existsPostView_shouldReturnTrue_whenViewExists` | 조회 이력 존재 확인 |
| 3 | `existsPostView_shouldReturnFalse_whenViewNotExists` | 조회 이력 없음 확인 |
| 4 | `recordPostView_shouldSetTtl24Hours` | 24시간 TTL 설정 |
| 5 | `recordPostView_shouldPreventDuplicateCount` | 중복 카운트 방지 |

---

#### 6.3 TokenRepositoryTest.java
**경로**: `threadly-adapters/adapter-redis/src/test/java/com/threadly/adapter/redis/token/TokenRepositoryTest.java`
**타입**: Integration Test (Redis)
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `upsertRefreshToken_shouldStoreNewToken` | Refresh Token 저장 |
| 2 | `upsertRefreshToken_shouldReplaceOldToken` | 기존 Refresh Token 교체 |
| 3 | `blacklistAccessToken_shouldAddToBlacklist` | Access Token 블랙리스트 등록 |
| 4 | `existsBlacklistToken_shouldReturnTrue_whenBlacklisted` | 블랙리스트 토큰 존재 확인 |
| 5 | `existsBlacklistToken_shouldReturnFalse_whenNotBlacklisted` | 블랙리스트 아님 확인 |
| 6 | `deleteRefreshToken_shouldRemoveToken` | Refresh Token 삭제 |
| 7 | `refreshToken_shouldSetCorrectTtl` | Refresh Token TTL (7일) |
| 8 | `blacklistToken_shouldSetCorrectTtl` | 블랙리스트 TTL (토큰 만료 시간) |

---

#### 6.4 TokenRepositoryUnitTest.java
**경로**: `threadly-adapters/adapter-redis/src/test/java/com/threadly/adapter/redis/token/TokenRepositoryUnitTest.java`
**타입**: Unit Test (Mockito)
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `upsertRefreshToken_shouldCallRedisSet` | Redis SET 메서드 호출 검증 |
| 2 | `blacklistAccessToken_shouldCallRedisSet` | Redis SET 메서드 호출 검증 |
| 3 | `existsBlacklistToken_shouldCallRedisExists` | Redis EXISTS 메서드 호출 검증 |
| 4 | `deleteRefreshToken_shouldCallRedisDelete` | Redis DELETE 메서드 호출 검증 |
| 5 | `tokenOperations_shouldUseCorrectKeyFormat` | Redis 키 형식 검증 |

---

### 7. 도메인 (2개 파일)

#### 7.1 PostTest.java
**경로**: `threadly-core/core-domain/src/test/java/com/threadly/posts/PostTest.java`
**타입**: Unit Test (Domain)
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createPost_shouldInitializeWithDefaultValues` | 게시글 생성 시 기본값 설정 |
| 2 | `increaseViewCount_shouldAccumulateViewCount` | 조회수 증가 누적 |
| 3 | `addComment_shouldIncrementCommentCount` | 댓글 추가 시 개수 증가 |
| 4 | `updateContent_shouldChangeContent` | 콘텐츠 수정 |
| 5 | `delete_shouldChangeStatusToDeleted` | 삭제 시 상태 변경 |
| 6 | `archive_shouldChangeStatusToArchived` | 아카이브 시 상태 변경 |

---

#### 7.2 PostCommentTest.java
**경로**: `threadly-core/core-domain/src/test/java/com/threadly/posts/comment/PostCommentTest.java`
**타입**: Unit Test (Domain)
**테스트 수**: 4개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `createComment_shouldInitializeWithDefaultValues` | 댓글 생성 시 기본값 |
| 2 | `updateContent_shouldChangeContent` | 댓글 내용 수정 |
| 3 | `delete_shouldChangeStatusToDeleted` | 댓글 삭제 시 상태 변경 |
| 4 | `like_shouldIncrementLikeCount` | 좋아요 시 개수 증가 |

---

### 8. 서비스 (3개 파일)

#### 8.1 PostCommandServiceTest.java
**경로**: `threadly-core/core-service/src/test/java/com/threadly/adapter/persistence/core/post/PostCommandServiceTest.java`
**타입**: Unit Test (Mockito)
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `increaseViewCount_shouldIncrement_whenUserFirstView` | 첫 조회 시 조회수 증가 |
| 2 | `increaseViewCount_shouldNotIncrement_whenUserAlreadyViewed` | 재조회 시 증가 안 함 (Redis 중복 체크) |
| 3 | `increaseViewCount_shouldRecordView_inRedis` | Redis에 조회 이력 저장 |

---

#### 8.2 ImageUploadValidatorTest.java
**경로**: `threadly-core/core-service/src/test/java/com/threadly/adapter/persistence/core/post/image/validator/ImageUploadValidatorTest.java`
**타입**: Integration Test
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `validate_shouldPass_whenImageValid` | 유효한 이미지 검증 통과 |
| 2 | `validate_shouldFail_whenImageTooLarge` | 5MB 초과 검증 실패 |
| 3 | `validate_shouldFail_whenInvalidExtension` | 잘못된 확장자 검증 실패 |
| 4 | `validate_shouldFail_whenInvalidMimeType` | 잘못된 MIME 타입 검증 실패 |
| 5 | `validate_shouldFail_whenExtensionMismatch` | 확장자와 MIME 타입 불일치 |
| 6 | `validate_shouldPass_forAllAllowedExtensions` | 모든 허용 확장자 검증 |
| 7 | `validate_shouldCheckImageIntegrity` | 이미지 무결성 검증 |
| 8 | `validate_shouldDetectCorruptedImage` | 손상된 이미지 감지 |

---

#### 8.3 ImageAspectRatioPropertiesValidatorTest.java
**경로**: `threadly-core/core-service/src/test/java/com/threadly/adapter/persistence/core/post/image/validator/ImageAspectRatioPropertiesValidatorTest.java`
**타입**: Integration Test
**테스트 수**: 5개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `validate_shouldPass_when1to1Ratio` | 1:1 비율 검증 통과 |
| 2 | `validate_shouldPass_when4to5Ratio` | 4:5 비율 검증 통과 |
| 3 | `validate_shouldFail_when16to9Ratio` | 16:9 비율 검증 실패 |
| 4 | `validate_shouldFail_whenRatioOutOfRange` | 허용 범위 벗어난 비율 실패 |
| 5 | `validate_shouldAllowTolerance_inRatioCalculation` | 비율 계산 시 허용 오차 (5%) |

---

### 9. 공통 유틸리티 (1개 파일)

#### 9.1 RandomUtilsTest.java
**경로**: `threadly-commons/src/test/java/com/threadly/commons/utils/RandomUtilsTest.java`
**타입**: Unit Test
**테스트 수**: 3개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `generateUUID_shouldReturnValidUUID` | UUID 형식 검증 |
| 2 | `generateNanoId_shouldReturnValidNanoId` | NanoId 생성 검증 |
| 3 | `generateNanoId_shouldReturnUniqueIds` | NanoId 고유성 검증 |

---

## Notification-Service 테스트

**총 13개 테스트 파일, 95개 테스트 메서드**

---

### 1. Redis 어댑터 (1개 파일)

#### 1.1 TokenPortRepositoryTest.java
**경로**: `notification-adapters/adapter-redis/src/test/java/com/threadly/notification/adapter/redis/repository/token/TokenPortRepositoryTest.java`
**타입**: Integration Test (Redis)
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `existsBlackListTokenByAccessToken_WhenTokenExists_ShouldReturnTrue` | 블랙리스트 토큰 존재 확인 |
| 2 | `existsBlackListTokenByAccessToken_WhenTokenNotExists_ShouldReturnFalse` | 블랙리스트 토큰 없음 확인 |
| 3 | `existsBlackListTokenByAccessToken_ShouldUseCorrectKeyFormat` | Redis 키 형식 검증 |
| 4 | `existsBlackListTokenByAccessToken_WithEmptyToken_ShouldReturnFalse` | 빈 토큰 처리 |
| 5 | `existsBlackListTokenByAccessToken_WithNullToken_ShouldHandleGracefully` | Null 토큰 처리 |
| 6 | `existsBlackListTokenByAccessToken_MultipleTokens_ShouldWorkCorrectly` | 여러 토큰 처리 |

---

### 2. API 테스트 (10개 파일)

#### 2.1 BaseApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/BaseApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

**주요 메서드**:
- `sendGetRequest()` - GET 요청
- `sendPostRequest()` - POST 요청
- `sendPatchRequest()` - PATCH 요청
- `sendDeleteRequest()` - DELETE 요청
- `sendKafkaTest()` - Kafka 이벤트 발행
- `validateFailResponse()` - 실패 응답 검증

---

#### 2.2 BaseNotificationApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/BaseNotificationApiTest.java`
**타입**: Base Class
**테스트 수**: 0개

**주요 메서드**:
- `getNotificationDetailsRequest()` - 알림 단건 조회
- `getNotificationsByCursorRequest()` - 커서 페이지네이션
- `getUnreadNotificationsByCursorRequest()` - 미읽음 알림 조회
- `deleteNotificationRequest()` - 알림 삭제
- `deleteAllNotificationsRequest()` - 전체 삭제
- `markAsReadNotificationRequest()` - 읽음 처리
- `markAllAsReadNotificationsRequest()` - 전체 읽음 처리
- `createTestNotification()` - 테스트 데이터 생성

---

#### 2.3 DeleteAllNotificationsApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/DeleteAllNotificationsApiTest.java`
**타입**: API Integration Test
**테스트 수**: 10개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `deleteAllNotifications_WithMultipleNotifications_ShouldReturnSuccess` | 여러 알림 전체 삭제 |
| 2 | `deleteAllNotifications_WithNoNotifications_ShouldReturnSuccess` | 알림 없을 때 멱등성 |
| 3 | `deleteAllNotifications_ShouldNotDeleteOtherUsersNotifications` | 다른 사용자 알림은 삭제 안 함 |
| 4 | `deleteAllNotifications_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 시 400 |
| 5 | `deleteAllNotifications_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 6 | `deleteAllNotifications_WithPartialNotifications_ShouldDeleteAll` | 일부 알림만 있어도 전체 삭제 |
| 7 | `deleteAllNotifications_AfterAlreadyDeleted_ShouldReturnSuccess` | 이미 삭제 후 재삭제 멱등성 |
| 8 | `deleteAllNotifications_WithLargeAmountOfNotifications_ShouldReturnSuccess` | 대량 알림 삭제 (50개) |
| 9 | `deleteAllNotifications_WithMixedNotificationTypes_ShouldDeleteAll` | 다양한 타입 알림 삭제 |
| 10 | `deleteAllNotifications_PerformanceAndStabilityTest` | 성능 테스트 (<1초) |

---

#### 2.4 DeleteNotificationApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/DeleteNotificationApiTest.java`
**타입**: API Integration Test
**테스트 수**: 9개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `deleteNotification_ExistingNotification_ShouldReturnSuccess` | 알림 단건 삭제 |
| 2 | `deleteNotification_NonExistentNotification_ShouldReturnNotFound` | 존재하지 않는 알림 404 |
| 3 | `deleteNotification_OtherUserNotification_ShouldReturnNotFound` | 다른 사용자 알림 404 |
| 4 | `deleteNotification_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 5 | `deleteNotification_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 6 | `deleteNotification_WithSpecialCharacterEventId_ShouldReturnNotFound` | 특수 문자 eventId 처리 |
| 7 | `deleteNotification_MultipleNotificationsExist_ShouldDeleteOnlyTargetOne` | 특정 알림만 삭제 |
| 8 | `deleteNotification_AlreadyDeletedNotification_ShouldReturnNotFound` | 이미 삭제된 알림 404 |
| 9 | `deleteNotification_AuthorizedUser_ShouldCompletelyRemoveData` | 데이터 완전 삭제 검증 |

---

#### 2.5 GetNotificationApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/GetNotificationApiTest.java`
**타입**: API Integration Test
**테스트 수**: 11개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getNotificationDetail_ExistingNotification_ShouldReturnSuccess` | 알림 단건 조회 |
| 2 | `getNotificationDetail_NonExistentNotification_ShouldReturnNotFound` | 존재하지 않는 알림 404 |
| 3 | `getNotificationDetail_OtherUserNotification_ShouldReturnForbidden` | 다른 사용자 알림 403 |
| 4 | `getNotificationDetail_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 5 | `getNotificationDetail_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 6 | `getNotificationDetail_WithSpecialCharacterEventId_ShouldReturnNotFound` | 특수 문자 처리 |
| 7 | `getNotificationDetail_MultipleNotificationsExist_ShouldReturnCorrectOne` | 여러 알림 중 정확한 조회 |
| 8 | `getNotificationDetail_DifferentNotificationTypes_ShouldReturnSuccess` | 다양한 타입 조회 |
| 9 | `getNotificationDetail_WithMetadata_ShouldReturnCorrectMetadata` | Metadata 직렬화 검증 |
| 10 | `getNotificationDetail_WithDifferentActorProfile_ShouldReturnCorrectProfile` | ActorProfile 검증 |
| 11 | `getNotificationDetail_WithNullActorProfile_ShouldHandleGracefully` | Null ActorProfile 처리 |

---

#### 2.6 GetNotificationsByCursorApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/GetNotificationsByCursorApiTest.java`
**타입**: API Integration Test
**테스트 수**: 10개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getNotifications_WithoutParams_ShouldReturnSuccess` | 기본 파라미터로 조회 |
| 2 | `getNotifications_WithLimit_ShouldReturnLimitedResults` | Limit 파라미터 |
| 3 | `getNotifications_WithCursor_ShouldReturnNextPage` | 커서 페이지네이션 (30개, 10개씩) |
| 4 | `getNotifications_ShouldNotReturnOtherUsersNotifications` | 다른 사용자 알림 제외 |
| 5 | `getNotifications_WithNoNotifications_ShouldReturnEmptyList` | 빈 목록 반환 |
| 6 | `getNotifications_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 7 | `getNotifications_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 8 | `getNotifications_WithLargeLimit_ShouldReturnSuccess` | 큰 Limit 처리 (100) |
| 9 | `getNotifications_WithActorProfile_ShouldReturnCorrectProfile` | ActorProfile 포함 |
| 10 | `getNotifications_ShouldReturnInTimeOrder` | 시간 내림차순 정렬 |

---

#### 2.7 GetUnreadNotificationsByCursorApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/GetUnreadNotificationsByCursorApiTest.java`
**타입**: API Integration Test
**테스트 수**: 11개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `getUnreadNotifications_WithoutParams_ShouldReturnSuccess` | 미읽음만 조회 |
| 2 | `getUnreadNotifications_WithLimit_ShouldReturnLimitedResults` | Limit 적용 |
| 3 | `getUnreadNotifications_WithCursor_ShouldReturnNextPage` | 커서 페이지네이션 (15개 미읽음) |
| 4 | `getUnreadNotifications_ShouldNotReturnOtherUsersNotifications` | 다른 사용자 제외 |
| 5 | `getUnreadNotifications_WithNoUnreadNotifications_ShouldReturnEmptyList` | 미읽음 없을 때 빈 목록 |
| 6 | `getUnreadNotifications_WithNoNotifications_ShouldReturnEmptyList` | 알림 없을 때 빈 목록 |
| 7 | `getUnreadNotifications_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 8 | `getUnreadNotifications_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 9 | `getUnreadNotifications_WithMixedReadStatus_ShouldReturnOnlyUnread` | 읽음/미읽음 혼합 시 필터링 (3 미읽음, 7 읽음) |
| 10 | `getUnreadNotifications_ShouldReturnInTimeOrder` | 시간 정렬 |
| 11 | `getUnreadNotifications_WithActorProfile_ShouldReturnCorrectProfile` | ActorProfile 포함 |

---

#### 2.8 MarkAllAsReadNotificationsApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/MarkAllAsReadNotificationsApiTest.java`
**타입**: API Integration Test
**테스트 수**: 10개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `markAllAsReadNotifications_WithUnreadNotifications_ShouldReturnSuccess` | 미읽음 알림 전체 읽음 처리 (3개) |
| 2 | `markAllAsReadNotifications_WithNoNotifications_ShouldReturnSuccess` | 알림 없을 때 멱등성 |
| 3 | `markAllAsReadNotifications_WithAllReadNotifications_ShouldReturnSuccess` | 이미 읽음 상태일 때 멱등성 |
| 4 | `markAllAsReadNotifications_ShouldNotMarkOtherUsersNotifications` | 다른 사용자 알림은 처리 안 함 |
| 5 | `markAllAsReadNotifications_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 6 | `markAllAsReadNotifications_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 7 | `markAllAsReadNotifications_WithMixedReadStatus_ShouldMarkAllAsRead` | 혼합 상태 전체 읽음 처리 |
| 8 | `markAllAsReadNotifications_WithLargeAmountOfNotifications_ShouldReturnSuccess` | 대량 처리 (30개) |
| 9 | `markAllAsReadNotifications_AfterMarkingAllAsRead_ShouldShowAllReadInList` | 읽음 처리 후 목록 검증 |
| 10 | `markAllAsReadNotifications_PerformanceAndStabilityTest` | 성능 테스트 (25개, <1초) |

---

#### 2.9 MarkAsReadNotificationApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/MarkAsReadNotificationApiTest.java`
**타입**: API Integration Test
**테스트 수**: 8개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `markAsReadNotification_UnreadNotification_ShouldReturnSuccess` | 단건 읽음 처리 |
| 2 | `markAsReadNotification_AlreadyReadNotification_ShouldReturnSuccess` | 이미 읽음 상태 멱등성 |
| 3 | `markAsReadNotification_NonExistentNotification_ShouldReturnNotFound` | 존재하지 않는 알림 404 |
| 4 | `markAsReadNotification_OtherUserNotification_ShouldReturnNotFound` | 다른 사용자 알림 404 |
| 5 | `markAsReadNotification_WithoutAuthentication_ShouldReturnBadRequest` | 미인증 400 |
| 6 | `markAsReadNotification_WithExpiredToken_ShouldReturnUnauthorized` | 만료 토큰 401 |
| 7 | `markAsReadNotification_MultipleNotificationsExist_ShouldMarkOnlyTargetOne` | 특정 알림만 읽음 처리 (3개 중 1개) |
| 8 | `markAsReadNotification_AfterMarkingAsRead_ShouldPersistReadStatus` | 읽음 상태 영속화 검증 |

---

#### 2.10 NotificationKafkaIntegrationTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/NotificationKafkaIntegrationTest.java`
**타입**: Integration Test (Kafka + MongoDB)
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `kafkaIntegration_PostLikeEvent_ShouldSaveToDatabase` | Kafka 이벤트 → MongoDB 저장 |
| 2 | `kafkaIntegration_SavedNotificationApiVerification_ShouldReturnCorrectData` | Kafka → DB → API 조회 체인 |
| 3 | `kafkaIntegration_MultipleEvents_ShouldSaveAllAndRetrieveIndividually` | 여러 이벤트 처리 (3개) |
| 4 | `kafkaIntegration_InvalidEventData_ShouldHandleGracefully` | 잘못된 이벤트 처리 (null receiverId) |
| 5 | `kafkaIntegration_DuplicateEventId_ShouldHandleIdempotently` | 중복 이벤트 멱등성 |
| 6 | `kafkaIntegration_BulkEvents_ShouldProcessAllSuccessfully` | 대량 이벤트 처리 (10개) |

**검증 항목**:
- Awaitility로 비동기 처리 대기 (10-30초)
- Kafka Producer → Consumer → MongoDB 전체 플로우
- 이벤트 기반 아키텍처 검증

---

#### 2.11 NotificationMetadataSerializationTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/controller/NotificationMetadataSerializationTest.java`
**타입**: Integration Test (Serialization)
**테스트 수**: 6개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `testPostLikeMetadata` | POST_LIKE 메타데이터 직렬화 |
| 2 | `testCommentAddedMetadata` | COMMENT_ADDED 메타데이터 (postId, commentId, excerpt) |
| 3 | `testCommentLikeMetadata` | COMMENT_LIKE 메타데이터 |
| 4 | `testFollowRequestMetadata` | FOLLOW_REQUEST 메타데이터 (빈 객체) |
| 5 | `testFollowMetadata` | FOLLOW 메타데이터 (빈 객체) |
| 6 | `testFollowAcceptMetadata` | FOLLOW_ACCEPT 메타데이터 (빈 객체) |

**검증 항목**:
- Jackson @JsonSubTypes Polymorphic 역직렬화
- Kafka → MongoDB → API 조회 시 타입 캐스팅
- 6가지 알림 타입 모두 테스트

---

### 3. 보안 (1개 파일)

#### 3.1 SecurityApiTest.java
**경로**: `notification-apps/app-api/src/test/java/com/threadly/notification/security/SecurityApiTest.java`
**타입**: Security/Authentication Test
**테스트 수**: 9개

| # | 메서드명 | 테스트 내용 |
|---|---------|-----------|
| 1 | `testValidAccessToken` | 유효한 JWT 인증 - 200 OK |
| 2 | `testNoAuthorizationHeader` | 토큰 없음 - 400 Bad Request |
| 3 | `testInvalidAccessTokenFormat` | 잘못된 토큰 형식 - 400 |
| 4 | `testTokenWithoutBearer` | Bearer 없는 토큰 - 400 |
| 5 | `testExpiredAccessToken` | 만료된 JWT - 401 Unauthorized |
| 6 | `testBlacklistedAccessToken` | 블랙리스트 토큰 - 400 |
| 7 | `testInvalidSignatureAccessToken` | 서명 변조 토큰 - 400 |
| 8 | `testEmptyAccessToken` | 빈 토큰 - 400 |
| 9 | `testMultipleValidRequests` | 여러 사용자 동시 요청 (3명) |

---

## 요약

### Threadly-Service 요약

| 카테고리 | 파일 수 | 테스트 수 | 주요 검증 항목 |
|---------|--------|----------|--------------|
| **인증/인가** | 11 | 40+ | JWT, 토큰 갱신, 로그인 제한 |
| **팔로우** | 9 | 60+ | 공개/비공개 계정, 요청 승인/거절 |
| **게시글** | 25 | 200+ | CRUD, 좋아요, 댓글, 조회수, 이미지 |
| **사용자 프로필** | 10 | 50+ | 프로필 생성/수정, 이미지, 계정 관리 |
| **배치 작업** | 7 | 25+ | Hard Delete, 보관 기간 검증 |
| **Redis 어댑터** | 4 | 24 | 로그인 제한, 조회수, 토큰 관리 |
| **도메인** | 2 | 10 | 게시글/댓글 도메인 로직 |
| **서비스** | 3 | 16 | 조회수 서비스, 이미지 검증 |
| **공통 유틸리티** | 1 | 3 | UUID, NanoId 생성 |
| **총계** | **70** | **500+** | - |

### Notification-Service 요약

| 카테고리 | 파일 수 | 테스트 수 | 주요 검증 항목 |
|---------|--------|----------|--------------|
| **Redis 어댑터** | 1 | 6 | 토큰 블랙리스트 |
| **알림 API** | 10 | 79 | CRUD, 커서 페이지네이션, 읽음 처리 |
| **Kafka 통합** | 2 | 12 | 이벤트 기반 알림 생성, Metadata 직렬화 |
| **보안** | 1 | 9 | JWT 검증, 블랙리스트 |
| **총계** | **13** | **95** | - |

### 전체 통계

- **총 테스트 파일**: 83개
- **총 테스트 메서드**: 595+개
- **테스트 프레임워크**: JUnit 5, Spring Boot Test, Mockito, AssertJ
- **통합 테스트 기술**: Redis, PostgreSQL, MongoDB, Kafka, Spring Batch

---

**문서 작성 날짜**: 2025-01-10
**작성자**: Threadly 프로젝트 팀
