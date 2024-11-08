# 젠킨스 Docker in Docker 적용 후 ECR 푸쉬 문제

## 🔫해결 방법

- Jenkins 안에 도커 데몬에 접근할려고 하니 접근이 불가하다는 로그가 뜸

`docker exec -u jenkins -it jenkins-docker bash` <- 루트 권한 없이 접속
<br>

## 💭 문제 원인

- 접근 권한 문제로 인해 도커 데몬에 접근 불가 

`docker exec -u root -it <젠킨스 컨테이너 ID> bash ← 해당 명령어로 접근 가능` <- 루트 권한으로 접속
<br>

## 🔫해결 방법

- 루트 권한 부여로 접근 권한 해결 → 푸쉬 결과 ECR로 이미지 저장된 결과 확인

![image](https://github.com/user-attachments/assets/18dffdff-46c6-4135-bc3c-071cb8d571a7)

![image](https://github.com/user-attachments/assets/216d12a0-3477-4ef2-9ab1-9b1afea193c0)

https://minjooig.tistory.com/153
자세한 내용은 해당 블로그에 있습니다.

<br>
