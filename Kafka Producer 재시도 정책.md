## 개요

Threadly 메인 서비스는 사용자 활동에 대한 알림 처리를 별도 알림 서비스로 위임하기 위해 `Kafka` 이벤트를 발행(`Producer`)한다.

이 과정에서 발행이 실패하는 경우를 대비해 `Resilience4j`를 이용한 재시도 정책을 적용해, 일정 횟수까지 자동으로 재전송하도록 구성했다.

재시도 시도·성공·최종 실패 정보는 `Micrometer` 메트릭으로 남기고, `Prometheus` · `Grafana`에서 모니터링할 수 있도록 했다.

---

## 구성 및 동작 과정

기존에는 `KafkaTemplate.send()` 호출 후 `SuccessCallback` / `FailureCallback`을 등록해 **완전히 비동기 방식**으로 발행 결과를
처리하고 있었다.

하지만 이 방식에서는 **콜백이 별도 스레드에서 실행되고, 프로듀서 메서드는 이미 호출을 반환한 뒤이기 때문에, 상위 호출자가 예외를 직접 감지할 수 없다**.
`try-catch`를 메서드 바깥에 두어도 콜백 내부에서 발생한 예외는 잡히지 않고, `Resilience4j Retry`도 이 예외를 감지하지 못 한다.

<br>

이를 해결하기 위해, **발행 방식을 비동기 콜백에서 동기 처리로 변경**했다.

- `kafkaTemplate.send().get()을 적용해 전송 결과를 동기적으로 대기한다.`
- 전송 과정에서 예외가 발생하면 커스텀 예외인 `KafkaPublishException`을 그대로 던진다.
- 이 예외는 프로듀서 메서드의 리턴 이전에 발생하므로, **`Resilience4j Retry`가 정상적으로 예외를 감지해서 재시도를 수행**할 수 있다.
- 기존에 사용하던 `SuccessCallback` / `FailureCallback` 기반 콜백 패턴은 동기 구조에서는 더 이상 필요하지 않아 제거하고, 로깅은 `void`
  타입으로 변경 후 `utils`로 분리해서 재사용성을 높였다.

결과적으로, **실패가 콜백 내부에서만 처리되고 상위 호출자가 모르는 상태**에서,  
→ **실패가 메서드 예외로 직접 전파되어 재시도·모니터링 대상이 되는 구조**로 변경했다.

---

## 재시도 예외 범위

`Producer` 재시도는 모든 예외를 무조건 반복 시도하는 것이 아니라, **재시도 대상 예외와 무시할 예외를 명시적으로 구분**한다.

- `retry-exceptions`
    - 시간 경과로 회복될 수 있는 일시적 예외를 등록한다.
    - 예: `TimeoutException`, `KafkaException`, `KafkaPublishException` 등
- `ignore-exceptions`
    - 재시도로는 해결할 수 없는 예외를 등록해 즉시 실패로 처리한다.
    - 예: `IllegalArgumentException` 등

이렇게 예외 범위를 나눔으로써, **일시적인 환경 문제만 재시도하고, 재시도로 해결될 수 없는 문제에 대해서는 불필요한 재시도와 부하를 피하는 것**을 목표로 했다.

---

## `@Retry()` 적용

재시도 정책을 적용할 메서드에 `@Retry(name = "", fallbackMethod="")`을 붙여서, 해당 메서드가 설정한 횟수만큼 재시도한 뒤에도 실패하면 등록한
`fallback` 메서드가 실행되도록 구성한다.

```java
public class NotificationProducer {

  /*재시도 대상 메서드 (Kafka 발행 메서드)*/
  @Retry(name = "kafka-notification", fallbackMethod = "publishFallback")
  public void publish(Notification notification) {...}

  /*fallback 메서드*/
  public void publishFallback(Notification notification, Exception ex) {...}
}
```

- `fallback` 메서드인 `publishFallback(...)`은 원래 `@Retry()`가 붙은 메서드와 동일한 파라미터를 그대로 받고, 마지막에 `Exception`을
  추가하는 방식으로 구현해야 한다.
- 모든 재시도 끝에 실패하면, 예외가 `publishFallback()`으로 전달되고 이 안에서 "최종 실패"에 대한 처리를 담당한다.
- Threadly에서는 별도의 추가 복구 로직(DLQ 등)은 두지 않고 최종 실패 지점을 로깅하는 방식으로 구현했다.

---

## 설정 (application.yml)

`Producer` 재시도 정책은 `application.yml`의 `resilience4j.retry` 설정으로 관리한다.

```yaml
resilience4j:
  retry:
    instances:
      kafka-notification:
        max-attempts: 3
        wait-duration: 500ms
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - org.apache.kafka.common.errors.TimeoutException
          - org.springframework.kafka.KafkaException
          - com.threadly.adapter.kafka.exception.KafkaPublishException
        ignore-exceptions:
          - java.lang.IllegalArgumentException
```

- **max-attempts: 3**
    - 최초 호출을 포함해 최대 3번까지 시도한다.
- **wait-duration: 500ms**
    - 재시도 간 기본 대기 시간이다.
- **exponential-backoff-multiplier: 2**
    - 재시도마다 대기 시간을 2배씩 늘린다.
    - 예: 0.5초 → 1초 → 2초 형태로 간격이 증가해, 장애 상황에서 시스템을 과도하게 압박하지 않도록 한다.
- **retry-exceptions**
    - 여기에 등록된 예외는 재시도 대상으로 처리한다.
- **ignore-exceptions**
    - 여기에 등록된 예외는 재시도하지 않고 바로 실패로 처리한다.

---

## 모니터링

`Producer` 재시도 결과는 모두 `Micrometer` 메트릭으로 수집해, `Prometheus` · `Grafana`에서 확인할 수 있도록 했다.  
Grafana 대시보드에서는 다음 세 가지 지표를 각 토픽(메일, 알림)별로 중심으로 모니터링한다.

- **Kafka 알림 발행 성공 수**
- **Kafka 알림 발행 재시도 수**
- **Kafka 알림 발행 최종 실패 수**

이를 통해 단순히 “예외를 잡았다” 수준을 넘어,  
**어느 정도 빈도로 재시도가 발생하고 있는지, 재시도로 충분히 복구되고 있는지, 특정 시점에 실패가 급증하고 있는지**를 지속적으로 모니터링할 수 있다.

---

## 동작 검증

**예외를 임의로 발생시키는 테스트를 실행하고, `k6`를 활용해 부하를 줘서 재시도/최종 실패/에러 핸들러 메트릭이 기대대로 증가하는지 검증했다.**

### 로그
```text
WARN  c.t.a.k.config.KafkaProducerLogger - Kafka 메시지 발행 실패(재시도 예정): topic=mail, eventId=5asXomMEHopPceEi, receiverId=test572454233734242323@threadly.com, ex=Failed to construct kafka producer
WARN  c.t.a.k.config.KafkaProducerLogger - Kafka 메시지 발행 실패(재시도 예정): topic=mail, eventId=5asXomMEHopPceEi, receiverId=test572454233734242323@threadly.com, ex=Failed to construct kafka producer
WARN  c.t.a.k.config.KafkaProducerLogger - Kafka 메시지 발행 실패(재시도 예정): topic=mail, eventId=5asXomMEHopPceEi, receiverId=test572454233734242323@threadly.com, ex=Failed to construct kafka producer
ERROR c.t.a.k.config.KafkaProducerLogger - Kafka 메시지 발행 실패: topic=mail, eventId=5asXomMEHopPceEi, receiverId=test572454233734242323@threadly.com, ex=Kafka 발행 실패
```

### 모니터링

<a href="images/grafana_producer.png" target="_blank">
<img src="images/grafana_producer.png" width="1000" />
</a>

---

## 관련 문서
- [MSA](MSA)
- [Kafka 장애 재시도 전략](Kafka-장애-재시도-전략)
- [Spring Cloud Stream 기반 Kafka Consumer 재시도 정책 구축](Kafka-Consumer-재시도-정책)
