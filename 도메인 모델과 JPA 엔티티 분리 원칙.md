# 도메인 모델과 JPA 엔티티 분리 원칙

--- 

## 개요

### **계층별 책임 분리**

```
┌─────────────────────────────────────┐
│        Domain Layer                 │  ← 순수한 비즈니스 로직
│        (core-domain)                │
└─────────────────────────────────────┘
              ↕ (Port Interface)
┌─────────────────────────────────────┐
│    Infrastructure Layer             │  ← 기술적 구현
│    (adapter-persistence)            │
└─────────────────────────────────────┘
```

> - DDD의 핵심 원칙은 **도메인 모델의 순수성 보장**이다.
> - 이를 위해 비즈니스 로직을 담당하는 도메인 모델과 영속성을 담당하는 엔티티를 명확히 분리하였다.

---
## 목차

2. [원칙](#원칙)
3. [아키텍쳐 흐름](#아키텍쳐-흐름)
4. [예시](#예시)
5. [분리 원칙의 핵심 이점](#분리-원칙의-핵심-이점)

---


## 원칙

### 1. 도메인과 영속성은 독립적이어야 한다
- 도메인 모델: 비즈니스 규칙만 담당
- JPA 엔티티: 데이터베이스 매핑만 담당
- 한쪽 변경이 다른 쪽에 파급되지 않도록 분리

### 2. 엔티티는 `adapter-persistence` 모듈 내부에만 존재한다.
- 엔티티는 절대로 외부에 직접 반환하지 않는다.
- 외부 반환 시 반드시 도메인 모델이나 `Projection`/`Result` 객체로 변환

### 3. 도메인 모델은 순수해야 한다
- JPA, Hibernate, Lombok 등 기술 의존성 어노테이션을 붙이지 않는다.
- 다른 모듈이나 외부 인프라 의존성을 가지지 않는다.
- 순수 Java 객체로 작성해서 테스트, 재사용, 확장성을 보장한다.

### 4. 변환은 `adapter-persistence` 모듈 책임이다
- `Service` → `Persistence` 호출 시 도메인 → 엔티티 변환을 `adapter-persistence` 모듈의 `mapper`가 수행한다.
- `Persistence` → `Service` 반환 시 엔티티 → 도메인/결과 객체 변환도 동일하게 수행
- 복잡한 로직 없이 순수 변환만 담당한다.

---

## 아키텍쳐 흐름

```
[Service Layer] 
    └─ 도메인 객체 생성/조회 요청
        ↓
[Domain Model] 
    └─ 순수 비즈니스 로직 수행
        ↓ (저장/조회 필요 시)
[Port.Out Interface]
        ↓
[Persistence Adapter] 
    └─ Port.Out 구현체 (Domain ↔ Entity 변환)
        ↓
[JPA Entity]
        ↓
[Database] 
```

---

## 코드 예시 
> 사용자 비활성화 처리(`User.markAsInActive`)
 
### Service(`core-service`)

```java

@Service
public class UserCommandService {

  //  ...
  @Transactional
  @Override
  public void deactivateMyAccount(String userId, String bearerToken) {
    /*1. userId에 해당하는 사용자 조회*/
    User user = userQueryPort.findByUserId(userId)
        .orElseThrow(() -> new UserException(ErrorCode.USER_NOT_FOUND));

    /* 2. 비활성화 처리 (도메인 규칙 적용)
     * - 이미 삭제된 계정이라면 CannotInactiveException 발생
     * - 서비스 레이어에서 UserException으로 변환하여 API 응답 코드와 연결
     */
    try {
      user.markAsInactive();
    } catch (CannotInactiveException e) {
      throw new UserException(ErrorCode.USER_ALREADY_DELETED);
    }

    /* 3. 상태 변경 반영(DB 업데이트)*/
    userCommandPort.updateUserStatus(userId, user.getUserStatusType());

    /* 4. 토큰 무효화 처리
     * - AccessToken 블랙리스트 등록
     * - RefreshToken 삭제
     */
    addBlackListTokenAndDeleteRefreshToken(userId, bearerToken);

    log.info("계정 비활성화 성공");
  }
//  ...
}

```
- 도메인 예외는 도메인 전용 예외(`CannotInactiveException`)로 던지고, 서비스 레이어에서 커스텀 예외(`UserException`)로 변환한다.
- 도메인은 다른 모듈의 예외를 모른다. (**도메인 순수성 보장**)

### Domain(`core-domain`)

```java
/**
 * User 도메인
 */
public class User {

  //  ...
  /*UserStatusType -> INACTIVE로 변경하는 도메인 로직*/
  public void markAsInactive() {

    /*DELETED 상태인 경우 CannotInactivateException 예외 발생*/
    if (userStatusType.equals(UserStatusType.DELETED)) {
      throw new CannotInactiveException();
    }
    this.userStatusType = UserStatusType.INACTIVE;
  }
//  ...
}
```

### Adapter(`adapter-persistence`)

`adapter-port.out.UserCommandPort`의 구현체
```java
@Repository
public class UserCommandQueryPersistenceAdapter implements UserQueryPort,
    UserCommandPort {

//    ...
  @Override
  public void updateUserStatus(String userId, UserStatusType status) {
    userJpaRepository.updateStatus(userId, status);
  }
//  ...
}
```

### Entity(`adapter-persistence`)

```java
@Entity
@Table(name = "users")
public class UserEntity extends BaseEntity {
  
  @Id
  @Column(name = "user_id")
  private String userId;
//  ...
}
```

### Mapper(`adapter-persistence`)

```java
public class UserMapper {

  /*entity -> domain*/
  public static User toDomain(UserEntity entity) {...}

  /*domain -> entity*/
  public static UserEntity toEntity(User domain) {...}
}
```

---

## 분리 원칙의 핵심 이점

## **1. 기술 독립성**

### 도메인 모델(`core-domain`)

```java
public class User {

  private String userId;
  private String userName;
//  ...

  /*도메인 로직*/
  public void markAsBanned() {...}
//  ...
  }
```

- JPA 어노테이션 없음 
- 순수 도메인 로직만 포함

### 엔티티 (`adapter-persistence`)

```java
@Entity
@Table(name = "users")
public class UserEntity extends BaseEntity {

  @Id
  @Column(name = "user_id")
  private String userId;

//  ...
}
```
- JPA 전용 어노테이션
- DB 매핑 및 영속성 최적화 전용

## **2. 테스트 용이성**

```java
@Test
void 사용자_삭제후_차단_불가() {
  // given
  User user = User.newUser("test", "password", "test@email.com", "010-1234-5678");
  user.markAsDeleted();

  // when & then
  assertThatThrownBy(() -> user.markAsBanned())
      .isInstanceOf(CannotBannedException.class);
}
```
- 도메인 모델은 순수 Java 객체이므로 JPA 없이도 단위 테스트가 간단하다.

### **3. 변경 내성(확장성)**
- 도메인 로직 변경 시 엔티티에 영향 없음
- 반대로 DB, 스키마/ORM 기술 변경도 도메인에 영향 없음
- 각 계층이 서로 독립적으로 변경/확장될 수 있음


---

## 도메인 모델 / 엔티티 모델 분리

- 비즈니스 행위가 중심인 도메인 모델과 데이터 저장 중심의 JpaEntity를 분리한다.
- 도메인 로직을 순수하게 유지
- JPA 제약사항(기본 생성자 등)으로 부터 격리
- 테스트 용이성 확보
- 비즈니스에서 필요한 필드와 데이터 저장에서 필요한 필드는 다름
- Persistence entity와 Domain Model을 분리해서 사용한다.
- 도메인 모델이 비즈니스 의미를 표현하기 위해 필요한 상태를 가지도록 하기 위함이며, 저장 구조는 별도의 entity에 위임하는 방식으로 책임을 분리한 것이댜.
- 도메인 모델은 비즈니스 규칙과 표현에 집중, 영속성 모델은 DB 구조와 성능에 최적화
- 두 모델의 변환은 MApper에서, 도메인의 외부 기술 X 원칙에 따라 Jpa 알지 않도록 분리

> [도메인 모델 / 엔티티 모델 분리 전략]()
