

## 🚨 문제 발생
로그인 및 회원가입을 하였지만 만료된 JWT TOKEN이라는 403에러가 뜬다.

<br>

## 💭 문제 원인
이유 → postman에 cookie가 남아 새로운 쿠키를 받아오지 못한다.

<br>

## 🔫해결 방법
postman → cookies → Authorization에 들어있는 쿠키값 삭제
