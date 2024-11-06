# @Transaction(readOnly = true) 이슈

## @Transaction

`@Transaction`을 사용하면 Dirty Checking으로 영속성 컨텍스트에 영속화된 Entity는 데이터가 변경됨에 따라 자동으로 DB에 동기화가 시작된다.  
비영속 상태의 Entity는 `save()`를 통해 영속화 시켜야만 영속성 컨텍스트에 관리된다.

따라서 `new`로 생성한 객체는 비영속 상태이며, `save()`를 하고 메서드가 끝날 때마다 DB에서 관리되니 이를 유의해야 한다.  
(`findById` 같이 DB에서 조회해오는 JPA 메서드로 영속 상태가 된다.)

또한 `@Transactional`에는 `(readOnly = true or false)`가 있는데,  
`readOnly = true`의 경우, Dirty Checking을 생략하고 읽기 전용으로 사용하는 뜻이다.  
읽기 전용 조회 작업의 경우 Dirty Checking을 생략하여 성능을 크게 개선할 수 있다.

반면, 데이터를 변경하는 메서드에서는 `readOnly = true`를 사용하면 Dirty Checking이 되지 않아 DB에 반영되지 않으므로,  
`readOnly = false`를 사용해야 한다.  
(`@Transactional`의 default 값은 `readOnly = false`이다.)

---

### 정리

1. **새로 생성한 객체(`new`) + `save()`하면 영속화된다.**
2. `findById`로 DB에서 조회한 결과는? -> Dirty Checking에 관리된다.
3. `readOnly = true -> ?` -> 읽기 전용, Dirty Checking 하지 않는다.
