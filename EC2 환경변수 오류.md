# EC2 환경변수 설정

## 🚨 문제 발생

- EC2 환경에서 Docker 컨테이너 실행 시 `.env` 파일을 통해 환경 변수를 주입하려 했으나, 설정이 제대로 적용되지 않는 문제가 발생함.

<br>

## 💭 문제 원인
- `.env` 파일이 정확히 작성되지 않았거나, Docker 실행 시 `.env` 파일을 제대로 참조하지 않는 상황이 발생함.
- 또한, Amazon ECR에서 이미지를 가져올 때, 올바른 IAM 권한 설정 및 이미지 경로 설정이 되어 있지 않을 가능성도 있음.


<br>

## 🔫해결 방법

1. **.env 파일 생성**
   - Shell script를 통해 `.env` 파일을 직접 생성하여 필요한 환경 변수를 추가함.
     ![image](https://github.com/user-attachments/assets/d1ed31e3-276e-4f4c-aa39-78d7b82a8af0) 
<br>
   
2. **Docker 실행 시 .env 파일 참조**  
   Docker 실행 명령어에서 `--env-file .env` 옵션을 사용하여 `.env` 파일을 컨테이너에 주입함.
   ```
   bash
   docker run -d -p 80:80 --env-file .env <IAM ID>.dkr.ecr.ap-northeast-2.amazonaws.com/<ECR 이름>:latest
   ```
   ![img](https://github.com/user-attachments/assets/9ef1de96-180b-4734-a332-6f0de44f4400)
