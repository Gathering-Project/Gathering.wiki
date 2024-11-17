# 1대1 채팅 QOS 적용하여 메세지 수를 제한하여 시스템 안정성 향상

## 문제 발생
<ol>
<li><strong>메시지 처리량의 불안정성</strong></li>
</ol>
<p>RabbitMQ에서 QoS 설정 이전에 메시지가 한꺼번에 소비되며, 과도한 메시지 처리가 시스템에 부하를 초래.</p>
<p>소비자가 한 번에 너무 많은 메시지를 가져오면서 메모리 사용량 증가와 CPU 부하가 발생.</p>
<ol start="2">
<li><strong>GC 과부하</strong></li>
</ol>
<p>메시지 처리 시, 메모리를 빠르게 소비하여 GC가 자주 발생하고 Pause Duration이 증가.</p>
<p>결과적으로 애플리케이션의 응답 시간에 영향을 미침.</p>
<ol start="3">
<li><strong>메시지 손실 가능성</strong></li>
</ol>
<p>RabbitMQ의 기본 메시지 처리 방식에서는 메시지 손실 위험이 증가. ACK 메커니즘이 제대로 동작하지 않아 메시지가 유실될 가능성이 높았음.</p>

## 문제 원인

<ol>
<li><strong>** 과도한 메시지 처리 **</strong></li>
</ol>
<p>소비자가 한 번에 처리해야 할 메시지 수가 제한되지 않아 CPU와 메모리에 과도한 부하가 발생.</p>
<ol start="2">
<li><strong>**메모리 관리 부족**</strong></li>
</ol>
<p>메시지 소비 시, 메모리 점유 시간이 길어지고 GC 작업이 더 자주 발생하면서 성능 저하를 초래.</p>
<ol start="3">
<li><strong>**메시지 중복 및 손실 위험**</strong></li>
</ol>
<p>ACK/NACK 메커니즘이 적절히 설정되지 않아 메시지 중복 및 손실 가능성이 있었음.</p>

## 문제 해결 (수치 , 개선방법, 의사결정 과정 )

<p><strong>**QoS 설정 적용**</strong></p>
<p>RabbitMQ에서 QoS (Quality of Service) 설정을 적용하여 메시지 처리 안정성을 확보.</p>
<p>(유저 100명이 10초간 점진적으로 부하를 일으키는 작업을 10번 반복함)</p>
<p><strong>QoS 설정 후 결과</strong></p>

항목 | QOS 설정 전 | QOS 설정 후 | 변화율
-- | -- | -- | --
Collections (ops/s) | 0.0957 | 0.0733 | 30.6% 감소
Pause Duration | 5ms | 8.75ms | 75% 증가


<p><strong>QoS 적용 효과</strong></p>
<ol>
<li><strong>GC 최적화</strong></li>
</ol>
<p>Collections ops/s가 <strong>30.6% 감소</strong>하여 GC 발생 빈도가 줄어듦.</p>
<p>이는 메시지 처리량이 과도하지 않아 메모리 사용이 안정화되었음을 의미.</p>

![image (19)](https://github.com/user-attachments/assets/6e480f32-eed9-4357-bcfa-cdc14e83fedb)

![image (20)](https://github.com/user-attachments/assets/0ff7818c-9dde-46f7-a0dc-6fae5b5cff83)

![image (21)](https://github.com/user-attachments/assets/8cf8b03f-3875-4aa0-ad0a-beda208d2919)

<ol start="2">
<li><strong>Pause Duration의 안정화</strong></li>
</ol>
<p>Pause Duration이 QoS 설정으로 인해 증가했으나, GC 작업이 더 효과적으로 관리됨.</p>
<p>QoS 설정으로 메모리 점유가 안정화되어 시스템의 과부하가 방지됨.</p>

![image (25)](https://github.com/user-attachments/assets/b7fb7c5f-711b-445f-af50-5d1bd34799e6)

![image (23)](https://github.com/user-attachments/assets/dc2648d9-5ba6-4cef-bac8-54c65508c6a7)

![image (24)](https://github.com/user-attachments/assets/8a21be29-c7fb-47af-81a7-e36f65ea3398)

Pause Duration이 높아진 이유는 QoS로 인해 메시지를 처리하는 동안 메모리를 더 오래 점유하게 되면서 Garbage Collection(GC) 작업의 빈도가 감소하고, GC가 더 효과적으로 실행되기 때문입니다. 메시지가 과도하게 큐에 쌓이는 것을 방지하면서도 메시지 처리 속도를 제어하기 때문에, 시스템이 안정적인 상태를 유지할 수 있습니다. 이는 메시지 손실이나 중복 처리 가능성을 줄이는 데 기여하며, 메시지가 안전하게 처리되도록 돕습니다.

QoS 설정의 또 다른 이점은 GC의 효율성을 향상시킨다는 점입니다. QoS 적용 후 Garbage Collection 작업의 빈도가 감소하였으며, 이는 Collections(ops/s)가 약 30.6% 감소한 수치로 나타났습니다. GC가 예측 가능한 패턴으로 작동하면서 메모리 관리가 효과적으로 이루어진 것입니다. 이러한 변화는 메시지 처리와 GC 작업 간의 균형을 맞추어 시스템 자원의 최적화를 가능하게 합니다.
<!-- notionvc: 58e13a14-2f8d-4d12-bc8a-7ed458492e83 -->