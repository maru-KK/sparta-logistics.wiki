## 문제

`OrderService`와 `DeliveryService` 사이의 통신에 `Event`기반 통신을 적용하려 한다. <br/>
둘 사이에 메시지브로커를 두어 기존의 동기적인 호출을 통한 물리적인 의존성을 끊기 위함이다. <br/>

주문 생성은 사용자가 호출하는 api이다. 즉, 응답 시간이 길어지면 사용자 편의성이 떨어진다. <br/>
`DeliveryService`는 주문 생성 기능에 의해 호출되어 여러 서비스와 동기적인 통신을 하며 배송 데이터를 생성한다.

현재 주문 생성은 `DeliveryService`를 동기방식으로 호출하여 배송 생성에 대한 지연시간이 전파된다. <br/>
이를 이벤트 기반 통신을 통해 해결하려 한다.
<br/><br/>

## 구현 방법

아래와 같은 이벤트를 발행한다.

```java
public class DoaminEvent { }

public class OrderCreateEvent extends DomainEvent {

    private final Long orderId;
    private final Long productId;
    private final Integer quantity;
    private final Long orderedBy;
    // ...
}

public class DomainEventEnvelop<T extends DomainEvent> {
	
    private final T event;
		
    // metadata
    private final UUID eventId;               // 이벤트 식별자
    private final LocalDateTime createdAt;    // 이벤트 생성 시간: 순서가 강제되는 이벤트를 위함
    private final String eventType;           // event 필드를 역직렬화 시 매핑해줄 클래스명
    private final source;                     // 이벤트 발행 서비스, 포트 등
}
```
![image](https://github.com/user-attachments/assets/854e5393-2a7c-4900-bf1b-12b3d532a8f3)
> 현재 outbox pattern은 구현하지 않았고 도메인 데이터 영속화와 이벤트 발행을 하나의 트랜잭션으로 관리한다.

<br/><br/>

## 메세지 브로커 선택
### RabbitMQ를 선택하지 않은 이유

<details>
<summary>Queue의 특성으로 인한 데이터 손실</summary>

- RabbitMQ는 **Queue** 기반 메시징 시스템으로, 메시지가 한 번 소비(consume)되면 기본적으로 Queue에서 삭제된다.
- 따라서, 하나의 이벤트가 여러 서비스에서 독립적으로 처리되어야 하는 경우(예: `OrderCreated` 이벤트를 **Product-service**와 **Delivery-service**가 모두 처리해야 하는 경우), 한 서비스가 이벤트를 소비하면 다른 서비스는 이를 처리할 수 없다.

</details>

<details>
<summary>여러 Queue 생성 및 관리의 복잡성</summary>

- 위의 문제를 해결하기 위해 RabbitMQ는 **Exchange**와 **Binding** 설정을 통해 **Fanout** 방식으로 각 서비스에 개별 Queue를 생성해줄 수 있다.
- 하지만 이는 `OrderCreated` 이벤트를 처리해야 하는 새로운 서비스가 추가될 때마다 **order-service가 Exchange나 Queue를 관리하도록 수정**해야 하는 문제를 초래하게 된다.
- 새로운 서비스 추가 시 메시지 발행자(`order-service`)를 수정해야 하므로 **서비스 간 의존성 분리**라는 EDD의 핵심 이점이 훼손된다.

</details>

<details>
<summary>구독 서비스 추가의 어려움</summary>

- RabbitMQ에서는 이벤트를 구독하는 서비스가 늘어나면, 메시지를 발행하는 서비스가 이를 알고 있어야 하고, 새로운 Queue를 추가로 생성해 바인딩해야 한다.
- 이는 **서비스 간 결합도(coupling)**를 증가시키고, 새로운 소비자가 추가될 때마다 발행자의 설정을 변경해야 하는 문제를 만든다.

</details>

<details>
<summary>이벤트 재처리 및 복구의 제한</summary>

- RabbitMQ는 기본적으로 메시지를 삭제하므로, 이전 이벤트를 재처리하거나 특정 시점부터 다시 이벤트를 읽어야 하는 경우에 적합하지 않다.
- 반면 Kafka 같은 로그 기반 메시징 시스템은 메시지를 삭제하지 않고 로그에 저장하여 소비자가 필요한 시점에 다시 읽을 수 있다.

</details>


<details>
<summary>문제가 발생할 수 있는 시나리오</summary>
abbitMQ는 우리가 익히 알고 있는 Queue의 역할을 한다. <br/>
즉 데이터를 pop하면 Queue의 데이터가 사라진다. 

만약 OrderCreated 이벤트가 Queue에 발행되었고, <br/>
Product, Delivery serivce가 이를 구독하여 이벤트에 따른 액션을 취해야 한다고 가정해보자. <br/>
Product-service가 먼저 OrderCreated 이벤트를 pop해버리면 더 이상 Queue에 이벤트가 남아있지 않게 된다. <br/>
따라서 Delivery-serivce는 아무런 액션도 취할 수 없을 것이다.

이를 해결하기 위해선 OrderCreated 이벤트를 구독하는 각 서비스가 동일하게 데이터를 받을 수 있게 <br/>
각각의 Queue를 생성해야 하고, 전송해줘야 할 것이다. <br/>
이는 결국 OrderCreated 이벤트를 구독하는 새로운 서비스가 생성되면, <br/>
order-service를 수정해야 하는 상황을 초래한다. <br/>
이렇게 되면 EDD의 핵심 장점 중 하나인 **서비스 간 의존성 분리**가 제대로 이루어지지 않게 된다.
</details>

<br/>

## 결론
RabbitMQ를 사용한 EDD 구현은 이벤트 구독 서비스를 추가할 때마다 메시지 발행자를 수정해야 하므로, <br/>
의존성 분리라는 EDD의 이점을 제대로 살리지 못한다. <br/>
따라서 로그 기반 메시징 시스템인 `Kafka`을 사용하여 `EDD`를 구현했다.