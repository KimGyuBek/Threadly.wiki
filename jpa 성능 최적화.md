
## 성능 최적화 고려사항

### **부분 업데이트 쿼리**

```java
// 전체 엔티티를 로드하지 않고 특정 필드만 업데이트
@Modifying
@Query("update UserEntity u set u.isEmailVerified = :isEmailVerified where u.userId = :userId")
void updateEmailVerification(@Param("userId") String userId,
    @Param("isEmailVerified") boolean isEmailVerified);
```

### **특정 필드만 조회**

```java
// 전체 엔티티가 아닌 필요한 필드만 조회
@Query("select u.isPrivate from UserEntity u where u.userId = :userId")
boolean isUserPrivate(@Param("userId") String userId);
```

### **프록시 객체 활용**

```java
// 연관관계 설정시 불필요한 조회 방지
public static UserEntity fromId(String userId) {
  UserEntity userEntity = new UserEntity();
  userEntity.userId = userId;
  return userEntity;  // 프록시 객체 반환
}
```

이러한 분리 원칙을 통해 Threadly는 **도메인의 순수성을 보장**하면서도 **영속성 계층의 최적화**를 동시에 달성했습니다. 도메인 로직은 기술에 구애받지 않고 진화할 수
있으며, 인프라스트럭처 계층은 성능과 확장성에 집중할 수 있는 구조를 구축했습니다.
