---
## 목차
  * [예정 사항](#예정-사항)
  * [실행 화면](#실행-화면)
  * [진행 사항](#진행-사항)
---
# [예정 사항](#예정-사항)
1. ~전체 css 수정하기~ - 완료
2. ~날짜에 띄울 썸네일의 디자인(갤럭시 캘린더의 디자인을 목표) 추가~ - 완료
3. ~일정목록 순서 시간에 따른 자동화 설정 구현~ - 완료
4. ~모달에서 초기화가 종종 안되는 오류 수정~ - 완료
6. ~시작 날짜 선택된 날짜로 고정하기~ - 완료
7. 여러가지 보이는 오류 수정 - 진행 중

---
# [실행 화면](#실행-화면)

- **전체**
![image](https://github.com/user-attachments/assets/538c94fb-11f9-4449-9db3-157c8435b6df)

---

- 시간 순으로 정렬 기능

![image](https://github.com/user-attachments/assets/59bc8ad1-2bcd-42a3-9042-42fa0a503b77)

![image](https://github.com/user-attachments/assets/76c588e3-bd06-4091-9e36-214fa3f43649)


일정 추가 할 때 startTime을 비교하여 정렬하는 기능 추가

---

 - 썸네일 기능 및 랜덤한 색상 부여

![image](https://github.com/user-attachments/assets/c13dda33-25f7-4385-80a7-df9b3ac46257)

일정 제목을 달력 화면에서 확인 가능, 하루에 다수의 일정 추가를 대비하여 스크롤 추가

- 다수의 일정 썸네일

![image](https://github.com/user-attachments/assets/e0345684-a6ef-406b-b0b3-3a9d12c65102)

다수의 일정에 같은 색을 부여함으로 당일 일정과 차이점을 줌

2차 개발에는
-> 로그인 후 사용자의 정보에 따라 색을 부여하도록 수정 예정 (예시 : 사용자 이름)

---

- 오류 및 수정
1. endDate를 지정하지 않으면 일정이 추가가 안되는 것 수정
 -> endDate의 기초값을 startDate로 수정함

![image](https://github.com/user-attachments/assets/2339f0ed-3e9a-46e4-a9b2-569dc99f3129)



2. 정렬 기능 만들 때 사라진 체크 박스 기능 고침
  -> 실수로 지워버려 다시 추가

3. 수정모달을 키고 난 후 저장하지 않고 그냥 X를 눌러 닫았을 때 정상적으로 일정이 추가가 안되는 오류 수정
  -> 수정 모달이 꺼지면 초기화하는 함수 추가

![image](https://github.com/user-attachments/assets/0358d719-3e70-418c-af1f-6fb062931af9)


4. 일정 추가 및 일정 수정 모달에서 시작 날짜 고른 날짜로 고정 완료
  -> seletedDate을 startDate에 넣음

![image](https://github.com/user-attachments/assets/8a1bd0bc-e5b9-4495-94d8-ee149b57371e)


5. 일정 수정 모달에서는 다수의 일정을 못 만드는 오류 수정 
  -> startDate와 endDate를 saveEditedSchedule에 속성 업데이트

![image](https://github.com/user-attachments/assets/4e14ed79-7f62-417f-a334-8226ce4da1a7)


6. 일정 수정 시 일정이 사라지는 오류 수정
 ->  schedule.endTime에서 endTime -> endDate로 오타 수정

![image](https://github.com/user-attachments/assets/0b833d2e-8394-43d4-801d-f8a4ad202321)

7. 랜더링 관련 오류 수정 

   7-1. 월을 넘기면 모달이 안켜짐 -> 월을 넘길 때 마다 랜더링하게 수정

   7-2. 월을 넘겨 일정을 추가할 경우 자동으로 11월로 넘어감 -> 월을 넘길 때 마다 랜더링하게 수정

   7-3. 일정 추가, 삭제, 수정 시 썸네일이 사라짐 - > 추가, 삭제, 수정 시 랜더링하게 수정

 8. 캘린더를 킬 때 헤더에서 자동적으로 업데이트 할 수 있게 수정
-> 헤더를 업데이트하는 코드 추가

![image](https://github.com/user-attachments/assets/9bdf17ec-388d-4981-9bd6-5c86ba8b6fb8)


---

# [진행 사항](#진행-사항)
1. 전체적인 틀(레이아웃) 완성 및 수정.
2. 월을 바꾸는 기능 추가
3. 여러 일정을 추가할 수 있게 수정
4. 사진 추가, 시간 추가, 체크박스 추가, 수정 기능 추가, 일정 내용 추가, 날짜 추가, 썸네일 추가

. 기능 구현 진행중(95%).

---