## 문제
현재 `DeliveryService`는 배송 데이터를 생성한 뒤 `InfraService`를 동기 호출한다.<br/>
`InfraService`는 Ai Api를 통하여 메시지를 생성하고, Slack Api를 통해 사용자에게 메시지를 전송한다.<br/>

`InfraService`는 외부 Api를 호출하기 위해 외부망을 사용하므로 내부망의 호출보다 높은 latency가 발생한다.<br/>
이를 동기호출하는 `DeliveryService`에도 동일하게 latency가 전파되는 상황이므로 이를 해결하려 한다.
<br/><br/>

## 해결 방법

`DeliveryService`와 `InfraService` 사이에 `Queue`를 두어 물리적인 의존성을 끊어낸다. <br/>
`DeliveryService`는 `Queue`를 통해 `InfraService`를 비동기 방식으로 호출하므로 latency 전파를 끊어낼 수 있다.

Slack 메시지 전송에 대한 데이터는 유실되어도 크리티컬한 문제가 발생하지 않기에 Queue를 사용했다.

![image](https://github.com/user-attachments/assets/4bee889d-a0fd-40e5-9800-f53d11e26096)


<br/><br/>

## 결과 (82.9% 성능 개선)

동일한 데이터 수, 하드웨어 환경에서 서로 다른 코드를 통해 테스트했다. <br/>
기존 방식은 평균 `2.8초` 변경된 코드는 평균 `0.4초`로 약 `83%`의 유의미한 성능개선이 이루어졌다.

### 동기 호출 (평균: 2.828초)
![image](https://github.com/user-attachments/assets/68d0f527-36eb-45c3-8d86-2b00d685d83b)
- 1차 : 2.883s
- 2차: 2.565s
- 3차: 4.294s
- 4차: 2.296s
- 5차: 2.100s


### RabbitMQ (평균: 0.484초)
![image](https://github.com/user-attachments/assets/4db0b6d9-5e1b-4685-8c80-32e82100528c)
- 1차: 1.146s
- 2차: 0.331s
- 3차: 0.390s
- 4차: 0.261s
- 5차: 0.290s