## 요구 사항
Kafka는 파티션 수가 너무 적으면 성능이 저하되고 개수가 너무 많으면 오버헤드가 발생하기 때문에 브로커당 적정 파티션 수를 결정해야했습니다.

## 선택 기술 및 근거

Kafka 브로커의 파티션의 개수에는 일반적인 공식이 존재합니다.

```
최소 파티션 개수 공식: 프로듀서 전송 데이터량 < 컨슈머 데이터 처리량 x 파티션 개수 
```

해당 공식을 이용하여 파티션의 개수를 구하기 위해서는 우선 프로듀서의 전송 데이터량과 컨슈머의 데이터 처리량을 구해야할 필요가 있었습니다.

```# Kafka 컨테이너의 내부에 접속
docker exec -it [Kakfa 컨테이너 ID or 이름]] sh

# Kafka Producer 성능 테스트

# Producer에 100byte 메세지 100만 건 전송(throughput: -1은 최대 속도로 메세지 처리)
kafka-producer-perf-test \
    --topic [만든 토픽 이름] \
    --num-records 1000000 \
    --throughput -1 \
    --record-size 100 \
    --producer-props \
      bootstrap.servers=kafka1:9092
```

<br>

```
# Producer 성능 테스트 결과(파티션 1개 - 카프카 Consumer 멀티 쓰레드 1개, 데이터 100만 건)
1000000 records sent, 205465.379084 records/sec (19.59 MB/sec), 1050.89 ms avg latency, 1550.00 ms max latency, 1085 ms 50th, 1494 ms 95th, 1537 ms 99th, 1548 ms 99.9th.
```
해당 결과로 프로듀서의 전송 데이터량은 `초당 약 205465개의 레코드` 라는 사실을 파악할 수 있었습니다.

<br>

그 후 프로듀서에 보낸 해당 데이터를 기반으로 컨슈머의 성능을 초당 처리량을 확인해보았습니다.

```
# Consumer 성능 테스트

# Consumer에서 100byte 메세지 100만 건 소비
sh-4.4$ kafka-consumer-perf-test \
 --topic test \
 --messages 1000000 \
 --bootstrap-server kafka1:9092
```

<br>

```
# Consumer 성능 테스트 결과(파티션 1개 - 카프카 멀티 쓰레드 1개, 데이터 100만 건)
start.time, end.time, data.consumed.in.MB, MB.sec, data.consumed.in.nMsg, nMsg.sec, rebalance.time.ms, fetch.time.ms, fetch.MB.sec, fetch.nMsg.sec
2024-11-18 01:53:28:688, 2024-11-18 01:53:32:379, 95.4122, 25.8499, 1000469, 271056.3533, 3269, 422, 226.0952, 2370779.6209
```

해당 결과로 컨슈머의 데이터 처리량은 `초당 약 271056개의 레코드` 라는 사실을 파악할 수 있었습니다.


당연히 토픽의 파티션이 1개여서 병렬 처리가 이루어지지 않기 때문에 프로듀서의 데이터 전송량이 더 많을 것이라고 예상했지만 오히려 컨슈머의 데이터 처리량이 더 많아 많이 당황스러웠습니다.

하지만 어쨌든 결과 자체는 데이터 소비량이 오히려 더 많은 것으로 나왔고 파티션의 개수는 한 번 늘리면 줄이는 것이 불가능하기 때문에 `파티션의 개수는 1개`로 확정하고 추후 경과를 더 지켜보다가 파티션 개수를 필요에 따라 점차 늘리는 것으로 결정하였습니다.
