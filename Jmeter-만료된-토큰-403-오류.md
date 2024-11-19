

## 🚨 문제 발생
JMeter 테스트 실행 중 403 오류 발생.

![image](https://github.com/user-attachments/assets/385d26b0-4d13-4a03-a963-143a38ad2481)
<br>

## 💭 문제 원인
- Spring Security에서 인증 정보를 처리하는 방식에 따라 **쿠키에 저장된 인증 정보**가 JMeter 요청에 포함되지 않아 발생한 문제.
- Spring Security가 기본적으로 **쿠키에 인증 정보를 저장**하면서, JMeter에서 이를 가져오지 못해 권한 문제가 발생함.

<br>

## 🔫해결 방법
1. **헤더에 Authorization 정보 추가**
    - JMeter의 `HTTP Header Manager`에 `Authorization` 헤더를 추가하여, 쿠키 대신 인증 토큰을 직접 전달하도록 설정.
2. **세션 저장 방식 변경**
    - Spring Security 설정을 수정하여 세션이나 토큰 방식을 쿠키가 아닌 다른 방식으로 변경하여 JMeter에서도 정상적으로 요청을 처리할 수 있도록 조정.
3. **쿠키 매니저 설정**
    - JMeter의 `HTTP Cookie Manager`를 추가하여 쿠키를 수집하고 관리하게 설정함으로써 JMeter가 Spring Security에서 생성한 쿠키를 참조할 수 있도록 함.

위의 방법들을 통해 Spring Security와 JMeter 간 인증 문제를 해결할 수 있음.
