---
## 목차
  * [예정 사항](#예정-사항)
  * [실행 화면](#실행-화면)
  * [진행 사항](#진행-사항)
---
# [예정 사항](#예정-사항)
1. 여러가지 보이는 오류 수정 - 진행 중
2. 회원가입 및 로그인 기능(백엔드와 협력) - 진행중

---
# [실행 화면](#실행-화면)

- **전체**
![image](https://github.com/user-attachments/assets/a9fc112b-1b70-4bcc-af39-f3fa027e3868)

---

- 회원가입 및 로그인 페이지 구현

1. 로그인

![image](https://github.com/user-attachments/assets/5ca73ced-50ce-414b-96c7-202ae9a25021)

localStorage속 user에 저장되어있는 username(ID), password(password)와 입력한 것과 비교하여 true인 경우 캘린더로 넘어가게 함

2. 회원가입

![image](https://github.com/user-attachments/assets/caf15019-fdfb-41c6-9c83-6b92771fc9d7)

기본적인 회원가입 화면

![image](https://github.com/user-attachments/assets/81fa3b5b-0fa3-46bc-8b62-d5020a8c305a)

아이디, 비밀번호, 이름, 학번을 입력 받아 localStorage에 저장된 user라는 key에 vaule값으로 저장

![image](https://github.com/user-attachments/assets/7e1bbdc9-ee80-4b11-b611-bd93ed257497)



---

- 사용자 표시 기능 및 로그아웃 기능 추가

1. 사용자 표시 기능
 
![image](https://github.com/user-attachments/assets/8bec3b94-6f96-4d4d-95a7-0ab9f5d4fd97)

기존의 캘린더 화면에서 회원가입을 통해 입력된 이름과 학번을 캘린더의 좌측 상단에 출력하여 로그인한 사용자를 구별할 수 있게 함

2. 로그아웃 기능

![image](https://github.com/user-attachments/assets/040020ce-6d9b-4a73-b93c-000281e7cf70)

로그아웃 버튼을 누름으로 맨 처음 로그인 화면으로 돌아옴

![image](https://github.com/user-attachments/assets/00257fc3-d6e2-4e3b-88e9-4b1968c5e18a)


로그인 화면으로 돌아와도 기존의 저장된 user의 정보는 삭제되지 않아 한번의 회원가입으로 계속 로그인 할 수 있다.

https://github.com/user-attachments/assets/81f657d1-8857-44ba-a4b7-01ba12881d06



---

# [진행 사항](#진행-사항)
1. 전체적인 틀(레이아웃) 완성 및 수정.
2. 월을 바꾸는 기능 추가
3. 여러 일정을 추가할 수 있게 수정
4. 사진 추가, 시간 추가, 체크박스 추가, 수정 기능 추가, 일정 내용 추가, 날짜 추가, 썸네일 추가
5. 로그인 기능 추가

. 기능 구현 진행중(95%).

---