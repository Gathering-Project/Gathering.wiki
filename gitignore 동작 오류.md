
# Github에 class파일, build파일이 올라가는 이상 현상(gitignore 동작 X)

## 📢 문제 발생
![image](https://github.com/user-attachments/assets/dbb4547a-4e27-45b3-b42c-62610d96baea)
상위 Git 레포지토리에 중첩된 Git 레포지토리(Gathering 폴더)가 추가되어 경고 메시지가 나타남.

<br>

## 💭 문제 원인
중첩된 Git 레포지토리는 상위 레포지토리와 독립적으로 존재하여 불필요한 충돌과 관리 문제를 일으킬 수 있음.

<br>

## 🔫해결 방법
1. `git rm -r --cached . `
   현재 디렉토리와 하위의 모든 파일을 Git의 인덱스에서 제거함으로써 기존의 캐시된 상태를

2.  `git add .`
    이후 다시 파일을 추가함으로써 .gitignore 규칙을 포함하여 다시 인덱싱 레포지토리 추가 문제를 해결하고, 불필요한 하위 레포지토리도 캐시에서 제거
