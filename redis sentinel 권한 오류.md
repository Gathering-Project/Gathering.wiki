# redis sentinel 권한 오류

## 🚨 문제 발생

![image](https://github.com/user-attachments/assets/86e1466f-ed12-4353-a415-a87b5ca8a75a)
- redis sentinel 환경 구축 후 승격 테스트 중 Permission denied 오류 발생

<br>

## 💭 문제 원인
- Sentinel이 설정을 변경한 후 파일을 저장할 수 없는 권한 문제와 관련있었다.

<br>

## 🔫해결 방법
- sentinel.conf 파일에 디렉터리를 명확히 지정 —> 실패
- sentinel.conf 파일에 추가로 `sentinel resolve-hostnames yes` 를 명시하고 해결함

````
port 26379

dir /tmp

sentinel resolve-hostnames yes
sentinel monitor redismaster 172.18.0.2 6379 $SENTINEL_QUORUM
sentinel down-after-milliseconds redismaster $SENTINEL_DOWN_AFTER
sentinel parallel-syncs redismaster 1
sentinel failover-timeout redismaster $SENTINEL_FAILOVER

```
