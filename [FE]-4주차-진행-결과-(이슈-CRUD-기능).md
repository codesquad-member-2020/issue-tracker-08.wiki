## 4주차 진행 상황

### Sally

- 이슈 목록 UI(프로필사진, 댓글수)
- 코멘트 생성
- 코멘트 삭제
- 이슈 수정(Title/Content)

### Hoo

- 이슈 목록 UI(Checkbox)
- 이슈 생성
- ~~코멘트 수정~~(미구현)
- ~~이슈 Close~~(미구현)

### 페어 진행 방식

- **개발 방식**: 기존과 동일하게 각자 맡은 부분에 대해 Pull Request를 보내고 코드리뷰 진행 

### 이슈 목록 UI(프로필사진, 댓글수)

[#124](https://github.com/codesquad-member-2020/issue-tracker-08/pull/124)  
- 프로필사진 - hover: 이미지 펼치기, assignee 노출
- 댓글수 - hover: color change(blue)

![image](https://user-images.githubusercontent.com/45891045/86783589-7abea600-c09b-11ea-9ae2-f0a44eaec7e6.png)

### 이슈 상세 페이지 GET 연결 

[#127](https://github.com/codesquad-member-2020/issue-tracker-08/pull/127)
- 하드코딩되어 있던 상세 페이지에 실 데이터를 연결함.

<img width="698" alt="Screen Shot 2020-07-13 at 12 39 42" src="https://user-images.githubusercontent.com/30427711/87268674-f9856a00-c505-11ea-8f0c-3bcfab9180f2.png">

### Checkbox UI 상태관리

[#129](https://github.com/codesquad-member-2020/issue-tracker-08/pull/129)
- 체크박스 선택하는 요소의 id값을 묶어 만들기 
- 전체선택하면 전체 id 묶기
- 체크박스 선택 상태관리는 Set으로 해서 여러번 같은 체크를 눌렀을 때에 중복으로 추가되지 않도록 설정
- 체크박스 전체선택이 되면 Author -> Mark as로 변경되도록 설정 
![2020-07-09 14 06 36](https://user-images.githubusercontent.com/30427711/86999487-aa7dc300-c1ed-11ea-88bf-6731619a4a21.gif)
![2020-07-09 14 07 43](https://user-images.githubusercontent.com/30427711/86999496-b10c3a80-c1ed-11ea-90d7-7bce4f5b3234.gif)

### 이슈 생성 기능

[#133](https://github.com/codesquad-member-2020/issue-tracker-08/pull/133)
- POST Issue 액션 생성해 connect로 연결
- 이슈 생성 성공하면 Issue Detail page로 이동하도록 라우터 처리

### 회고

#### Hoo

- 정식 프로젝트 기간이 지나고 프로젝트를 이어서 하는 것이다 보니 긴장감이 떨어졌다. 긴장감이 떨어지니 집중이 적게 되서 하루에 하나의 기능도 완성시키지 못한 날이 많았다. 다음주는 매일 나오고, 계획적인 삶을 살아 긴장감을 높이도록 해야겠다.
- 추가적으로 하고 싶은 것을 나열해 보니 할 것이 많다. 차근차근 해서 완성도 높은 웹을 만들 수 있도록 해야겠다. 