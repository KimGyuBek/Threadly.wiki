# Security Policy Guide

이 문서는 Threadly 서비스들(threadly-service, notification-service)에서 구현된 보안 정책과 메커니즘을 설명합니다.

## 목차

1. [개요](#개요)
2. [JWT 기반 인증 시스템](#jwt-기반-인증-시스템)
3. [Spring Security 설정](#spring-security-설정)
4. [인증/인가 필터 체인](#인증인가-필터-체인)
5. [로그인 보안 정책](#로그인-보안-정책)
6. [토큰 관리 및 보안](#토큰-관리-및-보안)
7. [WebSocket 보안 (notification-service)](#websocket-보안-notification-service)
8. [보안 예외 처리](#보안-예외-처리)
9. [API 엔드포인트 보안](#api-엔드포인트-보안)
10. [보안 권장사항](#보안-권장사항)

## 개요

Threadly 프로젝트는 마이크로서비스 아키텍처에서 JWT 기반 인증을 통한 무상태(Stateless) 보안 모델을 채택하고 있습니다.

### 주요 보안 특징
- **JWT 기반 인증**: 토큰 기반 무상태 인증 시스템
- **역할 기반 접근 제어**: RBAC(Role-Based Access Control)
- **로그인 시도 제한**: Brute Force 공격 방지
- **토큰 블랙리스트**: 로그아웃된 토큰 무효화
- **WebSocket 보안**: 실시간 통신 보안
- **필터 체인 보안**: 다층 보안 검증

## JWT 기반 인증 시스템

### JWT 토큰 구조

#### Access Token
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/security/JwtTokenProvider.java:177

Claims:
- userId: 사용자 식별자
- userType: 사용자 타입 (권한 구분)
- userStatusType: 사용자 상태 (ACTIVE, INACTIVE, DELETED 등)
- jti: 토큰 고유 ID (UUID 8자리)
- iat: 발급 시간
- exp: 만료 시간

알고리즘: HS256 (HMAC-SHA256)
```

#### Refresh Token
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/security/JwtTokenProvider.java:200

Claims:
- userId: 사용자 식별자
- jti: 토큰 고유 ID
- iat: 발급 시간
- exp: 만료 시간

알고리즘: HS256 (HMAC-SHA256)
```

#### Purpose Token
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/security/JwtTokenProvider.java:221

Claims:
- userId: 사용자 식별자
- purpose: 토큰 목적 (PASSWORD_REVERIFY 등)
- jti: 토큰 고유 ID
- iat: 발급 시간
- exp: 만료 시간 (가변)

용도: 비밀번호 재확인, 이메일 인증 등 특수 목적
```

### JWT 토큰 보안 설정

#### 서명 키 관리
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/security/JwtTokenProvider.java:164

private SecretKey generateSigningKey() {
    byte[] keyBytes = Decoders.BASE64.decode(secretKey);
    return Keys.hmacShaKeyFor(keyBytes);
}

보안 특징:
- Base64 인코딩된 시크릿 키 사용
- HMAC-SHA256 알고리즘 적용
- 환경변수 또는 설정 파일에서 키 관리
```

#### 토큰 검증
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/security/JwtTokenProvider.java:95

검증 항목:
1. 서명 유효성 검증
2. 토큰 만료 시간 검증
3. 토큰 형식 검증
4. 블랙리스트 검증 (로그아웃된 토큰)

예외 처리:
- ExpiredJwtException: TOKEN_EXPIRED
- 기타 예외: TOKEN_INVALID
```

## Spring Security 설정

### threadly-service 보안 설정

#### SecurityConfig 구성
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/config/SecurityConfig.java

@Configuration
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    주요 설정:
    - Method Level Security 활성화
    - 커스텀 인증 필터 체인
    - 예외 처리 진입점 설정
    - 패스워드 인코딩 (BCrypt)
}
```

#### 비활성화된 기본 보안 기능
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/config/SecurityConfig.java:100

private static void disableDefaultSecurity(HttpSecurity http) throws Exception {
    http.httpBasic(AbstractHttpConfigurer::disable);     // HTTP Basic 인증 비활성화
    http.csrf(AbstractHttpConfigurer::disable);          // CSRF 보호 비활성화 (JWT 사용)
    http.cors(AbstractHttpConfigurer::disable);          // CORS 기본 설정 비활성화
    http.formLogin(AbstractHttpConfigurer::disable);     // 폼 로그인 비활성화
}
```

#### 공개 엔드포인트 설정
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/config/SecurityConfig.java:80

허용된 경로:
- /actuator/**        : 모니터링 엔드포인트
- /api/users          : 사용자 등록
- /api/auth/verify-email : 이메일 인증
- /api/auth/login     : 로그인
- /api/auth/reissue   : 토큰 재발급
- /images/**          : 이미지 리소스
- /test/**            : 테스트 엔드포인트

기타 모든 요청: 인증 필요
```

### notification-service 보안 설정

#### SecurityConfig 구성
```java
// 위치: notification-apps/app-api/src/main/java/com/threadly/notification/config/SecurityConfig.java

@Configuration
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {

    주요 차이점:
    - 더 단순한 필터 체인 (JWT 인증만)
    - WebSocket 엔드포인트 허용
    - Swagger UI 허용
}
```

#### 공개 엔드포인트 설정
```java
// 위치: notification-apps/app-api/src/main/java/com/threadly/notification/config/SecurityConfig.java:63

허용된 경로:
- /actuator/**        : 모니터링 엔드포인트
- /api/test/kafka     : Kafka 테스트
- /swagger-ui.html    : Swagger UI 메인
- /swagger-ui/**      : Swagger UI 리소스
- /v3/api-docs/**     : OpenAPI 문서
- /ws/**              : WebSocket 엔드포인트

기타 모든 요청: 인증 필요
```

## 인증/인가 필터 체인

### threadly-service 필터 체인

#### 필터 순서 및 역할
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/config/SecurityConfig.java:62

필터 체인 순서:
1. JwtAuthenticationFilter → UserStatusTypeValidationFilter
2. UserStatusTypeValidationFilter → VerificationFilter
3. VerificationFilter → UsernamePasswordAuthenticationFilter

실행 순서: JwtAuthenticationFilter → UserStatusTypeValidationFilter → VerificationFilter
```

#### 1. JwtAuthenticationFilter
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/global/filter/JwtAuthenticationFilter.java

역할:
- JWT 토큰 추출 및 검증
- 블랙리스트 토큰 검증
- SecurityContext에 인증 정보 설정
- 인증 실패 시 AuthenticationEntryPoint로 처리

보안 검증:
1. Authorization 헤더에서 Bearer 토큰 추출
2. 블랙리스트 토큰 여부 확인
3. JWT 토큰 서명 및 만료 시간 검증
4. 사용자 정보 조회 및 권한 설정
```

#### 2. UserStatusTypeValidationFilter
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/global/filter/UserStatusTypeValidationFilter.java

역할:
- 사용자 상태 검증 (INCOMPLETE_PROFILE, INACTIVE)
- 프로필 미완성 사용자 접근 제한
- 비활성 사용자 접근 차단

화이트리스트:
- POST /api/me/profile : 프로필 설정 허용

검증 로직:
1. SecurityContext에서 사용자 상태 추출
2. INCOMPLETE_PROFILE 상태 시 화이트리스트 경로 외 차단
3. INACTIVE 상태 시 모든 접근 차단
```

#### 3. VerificationFilter
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/global/filter/VerificationFilter.java

역할:
- 이메일 인증 상태 검증
- 미인증 사용자 접근 제한

검증 로직:
- 사용자의 이메일 인증 상태 확인
- 미인증 시 특정 엔드포인트 외 접근 차단
```

### notification-service 필터 체인

#### 단순화된 필터 구성
```java
// 위치: notification-apps/app-api/src/main/java/com/threadly/notification/config/SecurityConfig.java:51

필터 체인:
JwtAuthenticationFilter → UsernamePasswordAuthenticationFilter

특징:
- JWT 인증만 수행
- 사용자 상태 검증 없음 (알림 서비스 특성상)
- 단순하고 효율적인 구조
```

## 로그인 보안 정책

### 로그인 시도 제한

#### LoginAttemptLimiter 구현
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/LoginAttemptLimiter.java

보안 정책:
- 최대 로그인 시도 횟수: 5회
- 제한 시간: TTL 설정값에 따름
- 저장소: Redis 기반

동작 방식:
1. 로그인 시도 전 횟수 확인
2. 실패 시 시도 횟수 증가
3. 5회 초과 시 추가 로그인 차단
4. 성공 시 시도 횟수 초기화
```

#### 로그인 프로세스 보안
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/AuthManager.java:104

로그인 검증 단계:
1. 사용자 존재 여부 확인
2. 계정 삭제 상태 확인
3. 로그인 시도 횟수 제한 확인
4. 이메일 인증 상태 확인
5. 패스워드 검증
6. JWT 토큰 생성 및 응답

보안 예외 처리:
- USER_ALREADY_DELETED: 탈퇴한 사용자
- LOGIN_ATTEMPT_EXCEEDED: 로그인 시도 초과
- EMAIL_NOT_VERIFIED: 이메일 미인증
- BadCredentialsException: 패스워드 불일치
```

### 패스워드 보안

#### BCrypt 암호화
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/config/SecurityConfig.java:40

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

특징:
- Salt 자동 생성
- 단방향 암호화
- 브루트 포스 공격 방지
```

## 토큰 관리 및 보안

### 토큰 생명주기 관리

#### Access Token
```java
// TTL 설정: ttlProperties.getAccessToken()
// 용도: API 요청 인증
// 특징: 짧은 만료 시간, 자주 갱신
```

#### Refresh Token
```java
// TTL 설정: ttlProperties.getRefreshToken()
// 용도: Access Token 재발급
// 특징: 긴 만료 시간, Redis 저장
// 저장소: Redis (userId를 키로 관리)
```

### 토큰 블랙리스트

#### 로그아웃 시 토큰 무효화
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/AuthManager.java:218

public void logout(String bearerToken) {
    보안 처리:
    1. Access Token 추출 및 검증
    2. 블랙리스트에 토큰 추가 (Redis)
    3. Refresh Token 삭제
    4. TTL은 Access Token 잔여 시간으로 설정
}
```

#### 블랙리스트 검증
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/AuthManager.java:249

public boolean isBlacklisted(String token) {
    return tokenQueryPort.existsBlackListTokenByAccessToken(token);
}

적용 지점:
- JwtAuthenticationFilter에서 모든 요청마다 검증
- 로그아웃된 토큰의 재사용 방지
```

### 토큰 재발급

#### Refresh Token 기반 재발급
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/AuthManager.java:173

보안 검증 단계:
1. Refresh Token 형식 및 서명 검증
2. DB에서 Refresh Token 존재 여부 확인
3. 사용자 정보 최신화 확인
4. 새로운 Access Token 및 Refresh Token 생성
5. 기존 Refresh Token 교체

보안 특징:
- Refresh Token Rotation: 재발급 시 새로운 Refresh Token 생성
- 이중 검증: JWT 검증 + DB 존재 여부 확인
```

## WebSocket 보안 (notification-service)

### WebSocket 연결 보안

#### JwtHandshakeInterceptor
```java
// 위치: notification-adapters/adapter-websocket/src/main/java/com/threadly/notification/adapter/websocket/interceptor/JwtHandshakeInterceptor.java

인증 방식:
- Query Parameter를 통한 JWT 토큰 전달
- URL: /ws/notifications?token=<JWT_TOKEN>

보안 검증:
1. Query Parameter에서 토큰 추출
2. JWT 토큰 유효성 검증
3. 검증 성공 시 userId를 WebSocket Session Attribute에 저장
4. 검증 실패 시 연결 거부

특징:
- Header 기반 인증이 어려운 WebSocket 특성 고려
- Query Parameter 방식으로 토큰 전달
```

#### WebSocket 설정
```java
// 위치: notification-adapters/adapter-websocket/src/main/java/com/threadly/notification/adapter/websocket/config/WebSocketConfig.java

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    보안 설정:
    - JwtHandshakeInterceptor 적용
    - 모든 Origin 허용 (.setAllowedOriginPatterns("*"))
    - 엔드포인트: /ws/notifications
}
```

### WebSocket 연결 관리

#### NotificationWebSocketHandler
```java
// 위치: notification-adapters/adapter-websocket/src/main/java/com/threadly/notification/adapter/websocket/notification/NotificationWebSocketHandler.java

보안 기능:
1. 연결 시 userId 기반 세션 등록
2. Ping/Pong 메커니즘으로 연결 상태 확인
3. 타임아웃 시 자동 연결 종료
4. 전송 오류 시 안전한 연결 종료

연결 관리:
- PING 간격: 15초
- PONG 타임아웃: 45초
- 타임아웃 시 자동 연결 해제
```

#### 세션 레지스트리 보안
```java
// userId 기반 세션 관리
// 인증된 사용자만 세션 등록
// 연결 종료 시 자동 세션 정리
```

### Origin 보안 고려사항

```java
현재 설정: .setAllowedOriginPatterns("*")

보안 권장사항:
- 운영 환경에서는 특정 도메인만 허용
- 예시: .setAllowedOrigins("https://threadly.com", "https://app.threadly.com")
- CORS 정책과 일치하도록 설정
```

## 보안 예외 처리

### Filter Level 예외 처리

#### CustomAuthenticationEntryPoint
```java
// threadly-service: threadly-apps/app-api/src/main/java/com/threadly/global/filter/CustomAuthenticationEntryPoint.java
// notification-service: notification-apps/app-api/src/main/java/com/threadly/notification/global/filter/CustomAuthenticationEntryPoint.java

처리하는 예외:
- TokenAuthenticationException: JWT 토큰 관련 오류
- UserAuthenticationException: 사용자 인증 관련 오류
- 기타 AuthenticationException: 일반 인증 오류

응답 형태:
- HTTP Status Code: ErrorCode에 정의된 상태 코드
- Content-Type: application/json; charset=utf-8
- Body: ApiResponse.fail(errorCode) 형태
```

#### 인증 예외 변환 패턴
```java
Filter에서 예외 변환:
TokenException → TokenAuthenticationException
UserException → UserAuthenticationException

변환 이유:
- Filter에서는 @RestControllerAdvice가 동작하지 않음
- AuthenticationEntryPoint에서만 처리 가능
- Spring Security 표준 예외 처리 메커니즘 활용
```

### 보안 관련 에러 코드

#### 인증/보안 에러 코드
```java
// 위치: threadly-commons/src/main/java/com/threadly/commons/exception/ErrorCode.java

토큰 관련:
- TOKEN_EXPIRED (TLY1000): 토큰 만료
- TOKEN_INVALID (TLY1001): 유효하지 않은 토큰
- TOKEN_MISSING (TLY1002): 토큰 누락

사용자 인증 관련:
- USER_AUTHENTICATION_FAILED (TLY2007): 로그인 실패
- LOGIN_ATTEMPT_EXCEEDED (TLY2016): 로그인 시도 초과
- EMAIL_NOT_VERIFIED (TLY2013): 이메일 미인증
- USER_ALREADY_DELETED (TLY2012): 탈퇴한 사용자
- USER_BANNED (TLY2017): 차단된 계정

상태 관련:
- USER_PROFILE_NOT_SET (TLY2101): 프로필 미설정
- USER_INACTIVE (TLY2002): 비활성 사용자
```

## API 엔드포인트 보안

### 인증이 필요한 엔드포인트

#### threadly-service
```java
인증 필요:
- /api/me/**          : 내 정보 관련
- /api/posts/**       : 게시글 관리
- /api/follow/**      : 팔로우 관리
- /api/notifications/** : 알림 관리
- 기타 모든 비공개 API

인증 불필요:
- /api/users (POST)   : 회원가입
- /api/auth/login     : 로그인
- /api/auth/verify-email : 이메일 인증
- /api/auth/reissue   : 토큰 재발급
- /images/**          : 이미지 리소스
- /actuator/**        : 모니터링
```

#### notification-service
```java
인증 필요:
- /api/notifications/** : 알림 관리
- 기타 모든 API

인증 불필요:
- /ws/**              : WebSocket (자체 인증)
- /swagger-ui/**      : API 문서
- /v3/api-docs/**     : OpenAPI 스펙
- /api/test/kafka     : 테스트
- /actuator/**        : 모니터링
```

### 권한 기반 접근 제어

#### 역할 기반 권한 설정
```java
// 위치: threadly-apps/app-api/src/main/java/com/threadly/auth/AuthManager.java:59

List<SimpleGrantedAuthority> authorities = List.of(
    new SimpleGrantedAuthority("ROLE_" + user.getUserType().name())
);

권한 체계:
- ROLE_USER: 일반 사용자
- ROLE_ADMIN: 관리자 (필요 시 추가 가능)

적용 방법:
- @PreAuthorize 어노테이션 활용
- Method Level Security 사용
```

#### Method Level Security 예시
```java
@EnableMethodSecurity(prePostEnabled = true)

사용 예시:
@PreAuthorize("hasRole('USER')")
public ResponseEntity<?> getUserProfile() { ... }

@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<?> adminFunction() { ... }
```

## 보안 권장사항

### 1. 토큰 보안
```java
권장사항:
✅ JWT Secret Key는 충분히 복잡하고 길게 설정 (최소 256비트)
✅ Access Token 만료 시간을 짧게 설정 (15분-1시간)
✅ Refresh Token 만료 시간을 적절히 설정 (7-30일)
✅ 로그아웃 시 반드시 토큰 블랙리스트 처리
✅ 토큰 재발급 시 Refresh Token Rotation 적용

주의사항:
⚠️ JWT Secret Key를 코드에 하드코딩하지 말 것
⚠️ 토큰을 Local Storage 대신 HTTP-Only Cookie 사용 고려
⚠️ XSS 공격 방지를 위한 토큰 저장소 보안
```

### 2. 패스워드 보안
```java
권장사항:
✅ BCrypt 사용 (현재 적용됨)
✅ 패스워드 복잡도 정책 적용
✅ 패스워드 재사용 방지
✅ 2FA(Two-Factor Authentication) 도입 검토

현재 구현:
✅ BCryptPasswordEncoder 사용
✅ 로그인 시도 횟수 제한 (5회)
✅ 이메일 인증 의무화
```

### 3. 네트워크 보안
```java
권장사항:
✅ HTTPS 강제 사용
✅ CORS 정책 엄격히 설정
✅ API Rate Limiting 적용
✅ 민감한 정보 로그 출력 금지

현재 설정:
⚠️ CORS 설정이 비활성화됨 (http.cors(AbstractHttpConfigurer::disable))
⚠️ WebSocket Origin이 모든 도메인 허용

개선 필요:
- CORS 정책 적용
- WebSocket Origin 제한
- Rate Limiting 구현
```

### 4. 세션 및 상태 관리
```java
권장사항:
✅ Stateless 아키텍처 유지 (현재 적용됨)
✅ Redis를 통한 토큰 관리 (현재 적용됨)
✅ 세션 고정 공격 방지
✅ 동시 로그인 세션 수 제한 고려

현재 구현:
✅ JWT 기반 Stateless 인증
✅ Redis 기반 토큰 관리
✅ 블랙리스트 토큰 관리
```

### 5. 로깅 및 모니터링
```java
권장사항:
✅ 보안 이벤트 로깅
✅ 실패한 로그인 시도 모니터링
✅ 비정상적인 접근 패턴 탐지
✅ 보안 관련 알림 시스템

현재 구현:
✅ 로그인 시도 제한 (LoginAttemptLimiter)
✅ JWT 검증 로그 (성공/실패)
✅ WebSocket 연결 로그

개선 가능:
- 보안 이벤트 중앙 집중 로깅
- 이상 행위 탐지 시스템
- 실시간 보안 알림
```

### 6. 정기 보안 점검
```java
점검 항목:
□ JWT Secret Key 정기 변경
□ 의존성 라이브러리 보안 업데이트
□ 보안 취약점 스캔
□ 접근 로그 분석
□ 비정상 트래픽 패턴 분석

자동화 도구:
- OWASP Dependency Check
- Spring Security 보안 설정 검토
- 코드 정적 분석 도구 활용
```

## 결론

Threadly 서비스의 보안 정책은 JWT 기반의 현대적인 인증 시스템을 중심으로 다층 보안 모델을 구현하고 있습니다.

**주요 보안 강점:**
- JWT 기반 무상태 인증 시스템
- 필터 체인을 통한 다층 보안 검증
- 로그인 시도 제한 및 토큰 블랙리스트
- WebSocket 보안 인증 메커니즘
- 체계적인 예외 처리 및 에러 응답

**지속적인 보안 개선을 위해 정기적인 보안 점검과 모니터링이 필요하며, 새로운 보안 위협에 대응하기 위한 보안 정책의 지속적인 업데이트가 권장됩니다.**