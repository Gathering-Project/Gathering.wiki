# 1대1 채팅 QOS 적용하여 메세지 수를 제한하여 시스템 안정성 향상

## 문제 발생

**메시지 처리량의 불안정성**

<p>RabbitMQ에서 QoS 설정 이전에 메시지가 한꺼번에 소비되며, 과도한 메시지 처리가 시스템에 부하를 초래.</p>
<p>소비자가 한 번에 너무 많은 메시지를 가져오면서 메모리 사용량 증가와 CPU 부하가 발생.</p>

**GC 과부하**

<p>메시지 처리 시, 메모리를 빠르게 소비하여 GC가 자주 발생하고 Pause Duration이 증가.</p>
<p>결과적으로 애플리케이션의 응답 시간에 영향을 미침.</p>

**메시지 손실 가능성**

<p>RabbitMQ의 기본 메시지 처리 방식에서는 메시지 손실 위험이 증가. ACK 메커니즘이 제대로 동작하지 않아 메시지가 유실될 가능성이 높았음.</p>

## 문제 원인


**과도한 메시지 처리**

<p>소비자가 한 번에 처리해야 할 메시지 수가 제한되지 않아 CPU와 메모리에 과도한 부하가 발생.</p>

**메모리 관리 부족**

<p>메시지 소비 시, 메모리 점유 시간이 길어지고 GC 작업이 더 자주 발생하면서 성능 저하를 초래.</p>

**메시지 중복 및 손실 위험**

<p>ACK/NACK 메커니즘이 적절히 설정되지 않아 메시지 중복 및 손실 가능성이 있었음.</p>

## 문제 해결 (수치 , 개선방법, 의사결정 과정 )

**QoS 설정 적용**
<p>RabbitMQ에서 QoS (Quality of Service) 설정을 적용하여 메시지 처리 안정성을 확보.</p>
<p>(유저 100명이 10초간 점진적으로 부하를 일으키는 작업을 10번 반복함)</p>
<p><strong>QoS 설정 후 결과</strong></p>

항목 | QOS 설정 전 | QOS 설정 후 | 변화율
-- | -- | -- | --
Collections (ops/s) | 0.0957 | 0.0733 | 30.6% 감소
Pause Duration | 5ms | 8.75ms | 75% 증가
CPU Usage(%) | 45.2 | 39 | 15.9% 감소

### QoS 적용 효과

**CPU 사용량 감소**

![스크린샷 2024-11-19 오전 10 58 48](https://github.com/user-attachments/assets/b4d2c7d2-1346-40fc-bd12-9e92bdbabbfd)

QoS 설정 적용 이후, 3시 10분에 발생한 CPU 사용량(45.2%)이 3시 42분(39%)에 비해 더 높은 수준으로 나타났습니다. 이는 QoS 설정으로 인해 메시지 처리량이 제어되면서 시스템 자원 사용이 효율적으로 관리되었기 때문입니다.

3시 42분의 CPU 사용량이 감소한 이유는 QoS 설정이 메시지 소비를 제한하여 과도한 메시지 처리를 방지하고, CPU가 처리해야 할 작업량을 줄였기 때문입니다. 또한, GC 빈도 감소와 메모리 사용 안정화로 인해 CPU 부하가 완화되었음을 보여줍니다.

이 데이터는 QoS 설정이 CPU 활용도를 최적화하고 시스템 안정성을 향상시키는 데 효과적임을 나타내며, 대규모 트래픽 상황에서도 안정적인 서비스 제공이 가능하다는 점을 시사합니다.

![스크린샷 2024-11-19 오전 11 02 28](https://github.com/user-attachments/assets/7eac0b90-a04a-4e93-a9ed-aec9d472ec4d)

![스크린샷 2024-11-19 오전 11 02 36](https://github.com/user-attachments/assets/cd4b2797-b0ab-4c9b-9044-e0e0e0823a42)

QoS 적용으로인해 45.2% -> 39% 로 15.9% 성능 개선을 함.

**GC 최적화**

<p>Collections ops/s가 <strong>30.6% 감소</strong>하여 GC 발생 빈도가 줄어듦.</p>
<p>이는 메시지 처리량이 과도하지 않아 메모리 사용이 안정화되었음을 의미.</p>

![image (19)](https://github.com/user-attachments/assets/6e480f32-eed9-4357-bcfa-cdc14e83fedb)

![image (20)](https://github.com/user-attachments/assets/0ff7818c-9dde-46f7-a0dc-6fae5b5cff83)

![image (21)](https://github.com/user-attachments/assets/8cf8b03f-3875-4aa0-ad0a-beda208d2919)


**Pause Duration의 안정화**

<p>Pause Duration이 QoS 설정으로 인해 증가했으나, GC 작업이 더 효과적으로 관리됨.</p>
<p>QoS 설정으로 메모리 점유가 안정화되어 시스템의 과부하가 방지됨.</p>

![image (25)](https://github.com/user-attachments/assets/b7fb7c5f-711b-445f-af50-5d1bd34799e6)

![image (23)](https://github.com/user-attachments/assets/dc2648d9-5ba6-4cef-bac8-54c65508c6a7)
![image (24)](https://github.com/user-attachments/assets/8a21be29-c7fb-47af-81a7-e36f65ea3398)

Pause Duration이 높아진 이유는 QoS로 인해 메시지를 처리하는 동안 메모리를 더 오래 점유하게 되면서 Garbage Collection(GC) 작업의 빈도가 감소하고, GC가 더 효과적으로 실행되기 때문입니다. 메시지가 과도하게 큐에 쌓이는 것을 방지하면서도 메시지 처리 속도를 제어하기 때문에, 시스템이 안정적인 상태를 유지할 수 있습니다. 이는 메시지 손실이나 중복 처리 가능성을 줄이는 데 기여하며, 메시지가 안전하게 처리되도록 돕습니다.

QoS 설정의 또 다른 이점은 GC의 효율성을 향상시킨다는 점입니다. QoS 적용 후 Garbage Collection 작업의 빈도가 감소하였으며, 이는 Collections(ops/s)가 약 30.6% 감소한 수치로 나타났습니다. GC가 예측 가능한 패턴으로 작동하면서 메모리 관리가 효과적으로 이루어진 것입니다. 이러한 변화는 메시지 처리와 GC 작업 간의 균형을 맞추어 시스템 자원의 최적화를 가능하게 합니다.
<!-- notionvc: 58e13a14-2f8d-4d12-bc8a-7ed458492e83 -->