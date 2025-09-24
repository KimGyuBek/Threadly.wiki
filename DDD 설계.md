# DDD 설계

---

## 개요
> - Threadly는 DDD(도메인 주도 설계) 원칙을 바탕으로 핵심 비즈니스 규칙을 도메인 모델(`core-domain`)애서 표현하고 외부 기술을 포트(`port-adapter`)/어댑터(`adapter`)로 격리했다.
> - 경계 명확화(모듈성), 변경 내성(확장성), 테스트 용이성(순수 도메인 테스트).

---

## 1. Bounded Context 설계
> 도메인을 다음과 같이 경계지었다. 동일 용어라도 Context가 다르면 분리하였음.

### User Context
> 계정/인증, 프로필 등 관리

### Post Context
> 게시글, 댓글, 좋아요 등 관리

### Follow Context
> 팔로우 관리

### Notification Context
> 알림 관리

---

## 2. 애그리거트

---

## 3. 도메인 이벤트

---

