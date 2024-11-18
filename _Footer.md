1. **캐시 저장 및 조회 로직 구현**
    - **Redis 캐시**를 사용하여 API 호출 결과를 저장.
    - API를 호출하기 전에 Redis에서 해당 데이터를 먼저 조회 (`redisTemplate.opsForValue().get(cacheKey)`).
    - 캐시된 데이터가 있으면 **API 호출을 생략**하고 캐시된 데이터를 반환.
    - 캐시된 데이터가 없다면 **API를 호출**하여 데이터를 가져오고,
    가져온 결과는 Redis에 저장하여 이후 요청에서 재사용하도록 설정.

**불필요한 API 호출 감소** : 동일한 요청에 대해 API 호출을 한 번만 하고, 
이후에는 캐시된 데이터를 사용하여 불필요한 API 호출을 줄임.

**성능 개선** : Redis 캐시를 사용함으로써 API 호출 시간을 단축시키고,
서버 부하를 줄여 응답 속도 및 성능을 개선.

**트래픽 및 비용 절감** : 외부 API 호출을 줄여 트래픽을 절감하고,
비용을 절감하는 효과를 얻음.

- API 호출 후 응답을 캐싱
(`redisTemplate.opsForValue().set(cacheKey, responseData, 365, TimeUnit.DAYS)`).
- 이렇게 저장된 데이터는 1년 동안 유효하여, 동일한 요청이 반복될 때마다 캐시된 결과를 빠르게 반환. (주소를 이용한 좌표를 구하는 Api의 경우, 변경될 일이 없기에, 데이터 저장 기간을 길게 셋팅하고, 추천 장소는 비교적 자주 변할 가능성이 있으므로 1주일로 셋팅)

- **성능 개선**: Redis 캐시를 사용함으로써 API 호출 시간을 단축시키고, 서버 부하를 줄여 응답 속도 및 성능을 개선.
- **트래픽 절감**: 외부 API 호출을 줄여 트래픽을 절감하고, 비용을 절감하는 효과를 얻음.

---

- **Before & After**
    
    조건
    
    - 10초동안 100건의 데이터 요청 (초당 10건의 요청)
    
    ![04_캐싱o 동시성x 10초동안 100건.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/33b5fb1a-21a7-47bc-af5d-41367e0791fe/09aac528-6ca8-4fbe-96c0-5cd470d4e223.png)
    
    **Before** 
    
    - 캐싱하지 않은 초기 코드 상태에서 테스트 (캐싱x 동시성x)
    
    ![01_데이터 없음.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/f22fd151-2795-4d11-98d5-7e20fdec75bf/01_%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%97%86%EC%9D%8C.png)
    
    → 100건 요청 모두 Api 100회씩 호출하는 결과 발생
    
    ![03_캐싱x 동시성x 10초동안 100건(결과).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/6a239316-1146-4575-9be0-8dd75683e27f/0ca1804e-3652-4069-b13c-14d06c79e3a5.png)
    
    ---
    
    **After**
    
    - Redis를 이용한 상태에서 테스트 (캐싱o 동시성x)
    
    ![06_캐싱o 동시성x 10초동안 100건(결과).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/b6cc6e41-e3c8-4217-9f8b-d9e39c5fc4aa/06_%EC%BA%90%EC%8B%B1o_%EB%8F%99%EC%8B%9C%EC%84%B1x_10%EC%B4%88%EB%8F%99%EC%95%88_100%EA%B1%B4(%EA%B2%B0%EA%B3%BC).png)
    
    → 첫 동시접속한 10건의 요청만 Api 호출하는 현상 발생. 이후 동시성 제어의 필요성을 느낌
    

---

1. **Redis 분산 락 사용**
- 각 요청에 대해 Redis에 락을 설정 (`setIfAbsent` 명령어 사용).
- 요청이 들어오면 해당 요청에 대한 락을 먼저 설정하고, 
락을 설정한 요청만 API를 호출하도록 함.
- 다른 요청들은 락이 설정되어 있으면 캐시된 데이터를 사용하여 API 호출을 피하도록 설정.
`setIfAbsent(lockKey, "LOCKED", 5, TimeUnit.SECONDS)`

**→ 결과**

**성능 최적화** : 캐시된 데이터를 사용하여 불 필요한 API 호출을 방지, 성능 개선.

**동시성 문제 해결** : Redis 분산 락을 통해 여러 요청이 동시에 처리되는 경우에도
API가 중복 호출되지 않도록 제어.

---

- **Before & After**
    
    조건
    
    - 10초동안 100건의 데이터 요청 (초당 10건의 요청)
    
    ![04_캐싱o 동시성x 10초동안 100건.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/33b5fb1a-21a7-47bc-af5d-41367e0791fe/09aac528-6ca8-4fbe-96c0-5cd470d4e223.png)
    
    **Before** 
    
    - Redis만 이용한 상태에서 테스트 (캐싱o 동시성x)
    
    ![01_데이터 없음.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/f22fd151-2795-4d11-98d5-7e20fdec75bf/01_%EB%8D%B0%EC%9D%B4%ED%84%B0_%EC%97%86%EC%9D%8C.png)
    
    → 첫 동시접속한 10건의 요청만 Api 호출하는 현상 발생.
    
    ![06_캐싱o 동시성x 10초동안 100건(결과).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/37b10481-d6a6-4e68-a1c1-79f7788aa27c/06_%EC%BA%90%EC%8B%B1o_%EB%8F%99%EC%8B%9C%EC%84%B1x_10%EC%B4%88%EB%8F%99%EC%95%88_100%EA%B1%B4(%EA%B2%B0%EA%B3%BC).png)
    
    ---
    
    **After**
    
    - 분산 락을 이용한 동시성 제어 후 테스트 (캐싱o 동시성o)
    
    ![07_캐싱o 동시성o 10초동안 100건(결과).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/36536c55-3fa9-4d87-8c42-ce17ac2e7371/d2d00637-206c-496f-a45d-8f8eab810737.png)
    
    → 100회의 요청에도 1건의 Api 호출만 일어나는 것을 확인
    
    - 캐싱하지 않은 초기 코드 상태에서 테스트 (캐싱x 동시성x)