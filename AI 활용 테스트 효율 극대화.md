# AI 활용 테스트 효율 극대화

## 개요

Threadly에서는 테스트 생산성을 끌어올리기 위해 AI를 테스트 파이프라인의 조수로 적극 활용했다.

하지만 테스트의 신뢰성과 구조적 판단은 사람이 직접 검증했고,

AI는 반복적이고 시간이 많이 드는 작업을 담당하는 방식으로 사용했다.

---

## 1. 테스트 코드 작성

브랜치 단위로 기능을 추가하거나 수정할 때마다 테스트를 통해 정상 동작을 검증하는 구조다.

이 테스트 코드 작성 과정 또한 반복 작업이 많고 시간이 걸리기 때문에  AI를 적극 활용했다.

<br>

다음과 같은 흐름으로 AI를 활용했다.

1. "이 브랜치에서 이 기능이 변경됐다. 이 영역의 테스트 코드를 작성하라."고 AI에게 지시
2. `Claude`가 CLI를 통해 직접 `git` 명령어를 실행하며 변경 사항을 분석
3. 변경되거나 추가된 도메인/서비스 로직을 기준으로 테스트 케이스를 설계

<details>
<summary>AI 설계 계획 예시</summary>

```text
╭─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ Ready to code?                                                                                                              │
│                                                                                                                             │
│ Here is Claude's plan:                                                                                                      │
│ ╭─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮ │
│ │ Follow 요청 기능 테스트 코드 작성 계획                                                                                  │ │
│ │                                                                                                                         │ │
│ │ 📋 상황 가정                                                                                                            │ │
│ │                                                                                                                         │ │
│ │ 새로 구현한 기능: FollowCommandService.followUser() - 사용자 팔로우 요청 기능                                           │ │
│ │                                                                                                                         │ │
│ │ @Transactional                                                                                                          │ │
│ │ @Override                                                                                                               │ │
│ │ public FollowUserApiResponse followUser(FollowUserCommand command) {                                                    │ │
│ │     // 1. 자기 자신 팔로우 검증                                                                                         │ │
│ │     // 2. 대상 사용자 존재 여부 확인                                                                                    │ │
│ │     // 3. 대상 사용자 상태 검증                                                                                         │ │
│ │     // 4. Follow 도메인 생성                                                                                            │ │
│ │     // 5. 공개/비공개 계정 처리 (APPROVED or PENDING)                                                                   │ │
│ │     // 6. Follow 저장                                                                                                   │ │
│ │     // 7. 알림 이벤트 발행                                                                                              │ │
│ │     // 8. 응답 반환                                                                                                     │ │
│ │ }                                                                                                                       │ │
│ │                                                                                                                         │ │
│ │ 테스트가 필요한 이유:                                                                                                   │ │
│ │ - 공개/비공개 계정에 따른 분기 처리 검증 필요                                                                           │ │
│ │ - 예외 상황 처리 검증 필요                                                                                              │ │
│ │ - 알림 이벤트 발행 검증 필요                                                                                            │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 🎯 테스트 작성 계획                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ 작성할 파일                                                                                                             │ │
│ │                                                                                                                         │ │
│ │ - threadly-service/threadly-core/core-service/src/test/java/com/threadly/core/service/follow/FollowCommandServiceTest.j │ │
│ │ ava                                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ 테스트 케이스 (총 6개)                                                                                                  │ │
│ │                                                                                                                         │ │
│ │ 1. ✅ 공개 계정 팔로우 성공 테스트                                                                                       │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 공개 계정 사용자를 팔로우하면 즉시 APPROVED 상태로 팔로우됨                                                   │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 팔로우 요청자: user1                                                                                                  │ │
│ │ - 대상 사용자: user2 (공개 계정, isPrivate = false)                                                                     │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser(userId: "user1", targetUserId: "user2") 호출                                                               │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - Follow 엔티티가 APPROVED 상태로 생성됨                                                                                │ │
│ │ - followCommandPort.createFollow() 호출됨                                                                               │ │
│ │ - FOLLOW 타입 알림 이벤트 발행됨                                                                                        │ │
│ │ - 응답의 followStatus가 APPROVED임                                                                                      │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 2. ✅ 비공개 계정 팔로우 요청 성공 테스트                                                                                │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 비공개 계정 사용자를 팔로우하면 PENDING 상태로 요청 생성됨                                                    │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 팔로우 요청자: user1                                                                                                  │ │
│ │ - 대상 사용자: user2 (비공개 계정, isPrivate = true)                                                                    │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser(userId: "user1", targetUserId: "user2") 호출                                                               │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - Follow 엔티티가 PENDING 상태로 생성됨                                                                                 │ │
│ │ - followCommandPort.createFollow() 호출됨                                                                               │ │
│ │ - FOLLOW_REQUEST 타입 알림 이벤트 발행됨                                                                                │ │
│ │ - 응답의 followStatus가 PENDING임                                                                                       │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 3. ❌ 자기 자신 팔로우 실패 테스트                                                                                       │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 자기 자신을 팔로우하면 예외 발생                                                                              │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 팔로우 요청자: user1                                                                                                  │ │
│ │ - 대상 사용자: user1 (자기 자신)                                                                                        │ │
│ │ - followValidator.validateNotSelfFollow() → FollowException 발생                                                        │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser(userId: "user1", targetUserId: "user1") 호출                                                               │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - FollowException 발생                                                                                                  │ │
│ │ - ErrorCode: SELF_FOLLOW_NOT_ALLOWED                                                                                    │ │
│ │ - followCommandPort.createFollow() 호출되지 않음                                                                        │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 4. ❌ 존재하지 않는 사용자 팔로우 실패 테스트                                                                            │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 존재하지 않는 사용자를 팔로우하면 예외 발생                                                                   │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 팔로우 요청자: user1                                                                                                  │ │
│ │ - 대상 사용자: "nonexistent" (존재하지 않음)                                                                            │ │
│ │ - userValidator.getUserByIdOrElseThrow() → UserException 발생                                                           │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser(userId: "user1", targetUserId: "nonexistent") 호출                                                         │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - UserException 발생                                                                                                    │ │
│ │ - ErrorCode: USER_NOT_FOUND                                                                                             │ │
│ │ - followCommandPort.createFollow() 호출되지 않음                                                                        │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 5. ❌ 비활성 사용자 팔로우 실패 테스트                                                                                   │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 비활성(탈퇴/정지) 사용자를 팔로우하면 예외 발생                                                               │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 팔로우 요청자: user1                                                                                                  │ │
│ │ - 대상 사용자: user2 (상태: INACTIVE)                                                                                   │ │
│ │ - userValidator.validateUserStatusWithException() → UserException 발생                                                  │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser(userId: "user1", targetUserId: "user2") 호출                                                               │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - UserException 발생                                                                                                    │ │
│ │ - ErrorCode: USER_INACTIVE 또는 USER_DELETED                                                                            │ │
│ │ - followCommandPort.createFollow() 호출되지 않음                                                                        │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 6. ✅ 알림 이벤트 발행 검증 테스트                                                                                       │ │
│ │                                                                                                                         │ │
│ │ 시나리오: 팔로우 성공 시 올바른 알림 이벤트가 발행됨                                                                    │ │
│ │                                                                                                                         │ │
│ │ Given:                                                                                                                  │ │
│ │ - 공개 계정 케이스와 비공개 계정 케이스 각각 테스트                                                                     │ │
│ │                                                                                                                         │ │
│ │ When:                                                                                                                   │ │
│ │ - followUser() 호출                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ Then:                                                                                                                   │ │
│ │ - 공개 계정: NotificationType.FOLLOW 이벤트 발행                                                                        │ │
│ │ - 비공개 계정: NotificationType.FOLLOW_REQUEST 이벤트 발행                                                              │ │
│ │ - applicationEventPublisher.publishEvent() 정확히 1번 호출                                                              │ │
│ │ - 이벤트의 receiverId가 targetUserId와 일치                                                                             │ │
│ │ - 이벤트의 senderId가 userId와 일치                                                                                     │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 🛠 테스트 코드 구조                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ 클래스 구조                                                                                                             │ │
│ │                                                                                                                         │ │
│ │ @ExtendWith(MockitoExtension.class)                                                                                     │ │
│ │ class FollowCommandServiceTest {                                                                                        │ │
│ │                                                                                                                         │ │
│ │     @Mock                                                                                                               │ │
│ │     private UserValidator userValidator;                                                                                │ │
│ │                                                                                                                         │ │
│ │     @Mock                                                                                                               │ │
│ │     private FollowValidator followValidator;                                                                            │ │
│ │                                                                                                                         │ │
│ │     @Mock                                                                                                               │ │
│ │     private FollowCommandPort followCommandPort;                                                                        │ │
│ │                                                                                                                         │ │
│ │     @Mock                                                                                                               │ │
│ │     private ApplicationEventPublisher applicationEventPublisher;                                                        │ │
│ │                                                                                                                         │ │
│ │     @InjectMocks                                                                                                        │ │
│ │     private FollowCommandService followCommandService;                                                                  │ │
│ │                                                                                                                         │ │
│ │     // 테스트 메서드들...                                                                                               │ │
│ │ }                                                                                                                       │ │
│ │                                                                                                                         │ │
│ │ Given-When-Then 패턴 적용                                                                                               │ │
│ │                                                                                                                         │ │
│ │ @Test                                                                                                                   │ │
│ │ @DisplayName("공개 계정 팔로우 성공 - APPROVED 상태로 즉시 팔로우")                                                     │ │
│ │ void followUser_PublicAccount_Success() {                                                                               │ │
│ │     // Given                                                                                                            │ │
│ │     String userId = "user1";                                                                                            │ │
│ │     String targetUserId = "user2";                                                                                      │ │
│ │                                                                                                                         │ │
│ │     User targetUser = User.builder()                                                                                    │ │
│ │         .userId(targetUserId)                                                                                           │ │
│ │         .isPrivate(false)  // 공개 계정                                                                                 │ │
│ │         .build();                                                                                                       │ │
│ │                                                                                                                         │ │
│ │     when(userValidator.getUserByIdOrElseThrow(targetUserId))                                                            │ │
│ │         .thenReturn(targetUser);                                                                                        │ │
│ │                                                                                                                         │ │
│ │     // When                                                                                                             │ │
│ │     FollowUserApiResponse response = followCommandService.followUser(                                                   │ │
│ │         new FollowUserCommand(userId, targetUserId)                                                                     │ │
│ │     );                                                                                                                  │ │
│ │                                                                                                                         │ │
│ │     // Then                                                                                                             │ │
│ │     assertThat(response.followStatus()).isEqualTo(FollowStatus.APPROVED);                                               │ │
│ │                                                                                                                         │ │
│ │     // Follow 생성 검증                                                                                                 │ │
│ │     verify(followCommandPort).createFollow(argThat(follow ->                                                            │ │
│ │         follow.getFollowerId().equals(userId) &&                                                                        │ │
│ │         follow.getFollowingId().equals(targetUserId) &&                                                                 │ │
│ │         follow.getStatusType() == FollowStatus.APPROVED                                                                 │ │
│ │     ));                                                                                                                 │ │
│ │                                                                                                                         │ │
│ │     // 알림 이벤트 발행 검증                                                                                            │ │
│ │     verify(applicationEventPublisher).publishEvent(argThat(event -> {                                                   │ │
│ │         NotificationPublishCommand cmd = (NotificationPublishCommand) event;                                            │ │
│ │         return cmd.getReceiverId().equals(targetUserId) &&                                                              │ │
│ │                cmd.getSenderId().equals(userId) &&                                                                      │ │
│ │                cmd.getNotificationType() == NotificationType.FOLLOW;                                                    │ │
│ │     }));                                                                                                                │ │
│ │ }                                                                                                                       │ │
│ │                                                                                                                         │ │
│ │ 예외 테스트                                                                                                             │ │
│ │                                                                                                                         │ │
│ │ @Test                                                                                                                   │ │
│ │ @DisplayName("자기 자신 팔로우 실패 - FollowException 발생")                                                            │ │
│ │ void followUser_SelfFollow_ThrowsException() {                                                                          │ │
│ │     // Given                                                                                                            │ │
│ │     String userId = "user1";                                                                                            │ │
│ │                                                                                                                         │ │
│ │     doThrow(new FollowException(ErrorCode.SELF_FOLLOW_NOT_ALLOWED))                                                     │ │
│ │         .when(followValidator)                                                                                          │ │
│ │         .validateNotSelfFollow(userId, userId);                                                                         │ │
│ │                                                                                                                         │ │
│ │     // When & Then                                                                                                      │ │
│ │     assertThatThrownBy(() ->                                                                                            │ │
│ │         followCommandService.followUser(new FollowUserCommand(userId, userId))                                          │ │
│ │     )                                                                                                                   │ │
│ │     .isInstanceOf(FollowException.class)                                                                                │ │
│ │     .hasFieldOrPropertyWithValue("errorCode", ErrorCode.SELF_FOLLOW_NOT_ALLOWED);                                       │ │
│ │                                                                                                                         │ │
│ │     // 저장 메서드가 호출되지 않았는지 검증                                                                             │ │
│ │     verify(followCommandPort, never()).createFollow(any());                                                             │ │
│ │     verify(applicationEventPublisher, never()).publishEvent(any());                                                     │ │
│ │ }                                                                                                                       │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 📦 필요한 의존성                                                                                                        │ │
│ │                                                                                                                         │ │
│ │ Mockito 검증 메서드                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ - verify() - 메서드 호출 검증                                                                                           │ │
│ │ - argThat() - 인자 조건 검증                                                                                            │ │
│ │ - never() - 호출되지 않음 검증                                                                                          │ │
│ │ - times(1) - 정확히 1번 호출 검증                                                                                       │ │
│ │                                                                                                                         │ │
│ │ AssertJ 검증 메서드                                                                                                     │ │
│ │                                                                                                                         │ │
│ │ - assertThat().isEqualTo() - 값 일치 검증                                                                               │ │
│ │ - assertThatThrownBy() - 예외 발생 검증                                                                                 │ │
│ │ - hasFieldOrPropertyWithValue() - 필드 값 검증                                                                          │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ ✅ 테스트 실행 순서                                                                                                      │ │
│ │                                                                                                                         │ │
│ │ 1. 공개 계정 팔로우 성공 (기본 Happy Path)                                                                              │ │
│ │ 2. 비공개 계정 팔로우 요청 성공 (분기 처리)                                                                             │ │
│ │ 3. 자기 자신 팔로우 실패 (비즈니스 규칙 검증)                                                                           │ │
│ │ 4. 존재하지 않는 사용자 팔로우 실패 (데이터 검증)                                                                       │ │
│ │ 5. 비활성 사용자 팔로우 실패 (상태 검증)                                                                                │ │
│ │ 6. 알림 이벤트 발행 검증 (부수 효과 검증)                                                                               │ │
│ │                                                                                                                         │ │
│ │ ---                                                                                                                     │ │
│ │ 🎯 목표                                                                                                                 │ │
│ │                                                                                                                         │ │
│ │ - 테스트 개수: 6개                                                                                                      │ │
│ │ - 커버리지 목표: followUser() 메서드 90% 이상                                                                           │ │
│ │ - 검증 항목:                                                                                                            │ │
│ │   - ✅ 정상 흐름 (공개/비공개 분기)                                                                                      │ │
│ │   - ✅ 예외 처리 (3가지 케이스)                                                                                          │ │
│ │   - ✅ 부수 효과 (알림 이벤트 발행)                                                                                      │ │
│ │   - ✅ Port 메서드 호출 (createFollow)                                                                                   │ │
│ ╰─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │
```
</details>

4. 요구하는 테스트 시나리오 및 테스트 코드 스타일에 맞춰 테스트 코드 자동 작성

### 중요한 점
Threadly 전체 테스트 코드 중 특히 **`app-api` 모듈의 API 통합 테스트 코드는 대부분 직접 작성한 코드다.**

AI가 작성한 테스트를 정확히 검토하려면 **우선 내가 테스트 코드에 능숙해야 했다.**

초기에 직접 테스트 코드를 작성하며
- 테스트 스타일
- 검증 패턴
- 예외 처리 기준
- 시나리오 구성 방식
 
등을 명확히 구조화했기 때문에 AI가 동일한 패턴으로 테스트를 생성할 수 있었다.

<br>

테스트는 코드보다 **신뢰성이 중요하다.**

결국 "테스트가 제대로된 시나리오를 검증하는가"는 결국 사람의 판단해야했다.

이러한 기반이 잡힌 후에는 내 테스트 스타일에 맞춰 자동 작성하게 시킬 수 있었고,

특히 `core-service` 모듈의 상당수 테스트는 `Claude`가 작성, 나는 최종 검토하는 구조가 되어 생산성이 크게 향상되었다.

또한 `core-service` 모듈은 도메인 서비스가 위치해있어 핵심 로직이 많기 때문에,

`Jacoco` 커버리지가 눈에 띄게 상승했다.

> - [테스트 구조 및 전략](테스트-구조-및-전략)
> - [Jacoco를 이용한 테스트 커버리지 측정](Jacoco-커버리지-측정)
> - [테스트 케이스 목록](테스트-목록)

---

## 2. Fixture 기반 테스트 데이터 생성 
AI 활용 중 가장 큰 효과를 본 부분이다.

Threadly는 다음 특성이 있다.
- 도메인 많음
- 엔티티 많음
- 연관관계 복잡
- API 통합 테스트에서 다양한 시나리오 필요

초기에는 직접 테스트 데이터를 만들려 했지만
- 필드 누락, 연관 관계 누락, 오타 등 실수가 자주 발생
- 시나리오가 많아 테스트 데이터의 규모가 커지고 복잡해짐
- 특히 API 통합테스트에서는 테스트 데이터가 방대해 사람이 직접 구성하는거는 상당이 비효율적

<br>

그래서 다음 전략으로 해결했다.
### 테스트 데이터 생성 전략
- 초반에는 내가 직접 테스트 코드와 시나리오를 설계
- 이후 이 테스트 시나리오, 요구사항을 `Claude`에게 분석시키고 해당 시나리오에 맞는 `Fixture Json` 데이터를 생성하도록 지시
- `Fixture JSON`이 완성되면 이 데이터를 테스트에서 어떻게 사용할지 안내하는 `README`까지 AI에게 작성시켜 문서화([README 예시](https://github.com/KimGyuBek/threadly-service/tree/master/threadly-apps/app-api/src/test/resources/fixtures/users/follow/cancel-follow-request))

일부 잘못된 테스트 데이터로 인해 실패하는 테스트도 있었으나

사람이 직접 만드는 방식과 비교하면 **생산성과 일관성이 압도적으로 우수하다.**

<br> 

덕분에 복잡한 도메인과 다양한 시나리오에서도 테스트 데이터를 빠르고 정확하게 준비할 수 있었으며,

테스트 개발 시간이 큰 폭으로 단축되었다.

>  - [Fixture 기반 테스트 데이터 전략](Fixture-기반-테스트-데이터-전략)
>  - [Fixture 테스트 데이터 예시](https://github.com/KimGyuBek/threadly-service/tree/master/threadly-apps/app-api/src/test/resources/fixtures/users/follow/cancel-follow-request)

---

## 3. Mock 기반 테스트 리팩터링 자동화
Threadly는 핵심 기능 대부분이 `core-port.out` 인터페이스로 분리되어 있기 때문에

core-service` 모듈에서는 `Mock` 기반의 단위 테스트가 중심이다.

<br>

그런데 이 구조는 **리팩터링이 발생할 때마다 테스트 코드가 쉽게 깨지는 구조적 특성을 갖는다.**

### 리팩터링 후 발생하는 문제
- `Service` 또는 `Port`의 메서드 시그니처 변경
- 호출되는 `Port`의 구조 변경
- 기존 테스트의 `when(...)`, `verify(...)`, `doAnswer(...)` 등이 모두 무효화됨

리팩터링 후 더 이상 호출되지 않는 `Mock` 설정은 테스트 실행 시 다음과 같은 예외를 일으킨다.

- `UnnecessaryStubbingExcetption`
- `WantedButNotInvoked`
- `ArgumentMismatch`

특히 `core-service` 모듈은 분기 로직이 많아 테스트 시나리오가 다양하다.

이런 `Mock` 기반 테스트를 사람이 직접 전부 수정하는 것은 **작업 시간 대비 효율이 매우 낮다.**

### AI를 활용한 리팩터링
리팩터링 된 실제 서비스 코드를 `Claude`에게 분석시킨 뒤,

1. 기존 테스트 파일 전체를 읽고
2. `Mock` 설정 중 변경된 부분을 찾아내며
3. 새로운 구조에 맞게 `when`, `verify`, `doAnswer`를 자동으로 수정하도록 지시했다.

이 과정은 사람이 하면 상당한 시간이 걸리는 작업이지만,

AI는 몇 분 안에 해결할 수 있었다.

Threadly 개발 과정에서 AI의 기여도가 가장 컸던 영역 중 하나가 바로 이 Mock 기반 테스트 리팩터링 자동화였다.

---

## 결론
반복적이고 시간이 많이 드는 테스트 코드 작성, 테스트 데이터 생성, 리팩터링으로 인한 테스트 코드 수정을 AI에게 맡기면서

**전체 개발 속도와 효율성이 크게 높아졌다.**

<br>

그 결과 Threadly는 개인 프로젝트임에도 다음과 같은 테스트 체계를 갖출 수 있었다.
- 통합 테스트/단위 테스트를 포함해 **광범위한 테스트 케이스 작성** 완료
- 도메인 서비스가 집중된 `core-service` 모듈 기준 **높은 `jacoco` 커버리지** 확보
- `Mock` 기반 테스트 코드의 리팩터링 자동화 덕분에 구조가 바뀌어도 빠르게 테스트 유지 가능

> - [Jacoco를 이용한 테스트 커버리지 측정](Jacoco-커버리지-측정)
>  
> - [테스트 케이스 목록](테스트-목록)