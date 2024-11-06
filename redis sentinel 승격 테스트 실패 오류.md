
# redis sentinel 승격테스트 실패

## 🚨 문제 발생

![image](https://github.com/user-attachments/assets/290f061f-4a2e-4e75-b24a-8fb80978689a)

```
$ docker logs redis-sentinel-1
9:X 29 Oct 2024 06:00:17.932 # oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
9:X 29 Oct 2024 06:00:17.932 # Redis version=6.0.20, bits=64, commit=00000000, modified=0, pid=9, just started
9:X 29 Oct 2024 06:00:17.932 # Configuration loaded
9:X 29 Oct 2024 06:00:17.933 * Running mode=sentinel, port=26379.
9:X 29 Oct 2024 06:00:17.950 # Sentinel ID is df60c0db3c50cc8cb2df55800e4d68b3f4a3d1be
9:X 29 Oct 2024 06:00:17.951 # +monitor master mymaster 172.18.0.2 6379 quorum 2
9:X 29 Oct 2024 06:00:22.970 # +sdown master mymaster 172.18.0.2 6379
```
- 모든 이미지가 활성화 상태임에도 승격테스트가 10분 이상 지연됨.

<br>

## 💭 문제 원인
- 초기 설정된 센티넬의 타임아웃 값이 너무 짧아, 마스터 노드 승격 테스트가 원활히 진행되지 않음.

<br>

## 🔫해결 방법
- 승격에 일정 시간이 소요되기 때문에 시간을 타이트하지 않게 변경함
    - **SENTINEL_DOWN_AFTER 1초 → 10초**
        - 센티넬이 마스터 노드를 다운으로 간주하기까지의 시간
    - **SENTINEL_FAILOVER 5초 → 15초**
        - 티넬이 마스터 노드 실패 후 새 마스터로 전환하는 데 걸리는 최대 시간

