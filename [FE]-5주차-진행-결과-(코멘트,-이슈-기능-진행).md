## 5주차 진행 상황

1. 코멘트 수정 기능 [Pull #138](https://github.com/codesquad-member-2020/issue-tracker-08/pull/138)
2. 이슈 Open/Close 기능 [Pull #139](https://github.com/codesquad-member-2020/issue-tracker-08/pull/139)
3. 이슈 제목 수정 기능 [Pull #140](https://github.com/codesquad-member-2020/issue-tracker-08/pull/140)
4. 리팩토링(컴포넌트 나누기 + PR 리뷰 반영) [Pull #143](https://github.com/codesquad-member-2020/issue-tracker-08/pull/143)
5. 이슈 생성/수정 시에 Vertical Filter 체크 요소 변경시키는 기능 [Pull #147](https://github.com/codesquad-member-2020/issue-tracker-08/pull/147)
6. 로컬스토리지 미사용 [Issue #141](https://github.com/codesquad-member-2020/issue-tracker-08/issues/141#issuecomment-658708720)

### 1. 코멘트 수정 기능 

#### 담당자: Hoo

* PUT Comment 액션 생성해 connect로 연결
* 코멘트 수정 성공하면 해당 id의 코멘트만 변경되어 재로딩하지 않도록 처리

<img src="https://user-images.githubusercontent.com/30427711/87401912-c3bfae80-c5f5-11ea-988f-52de89a44a9f.gif" width="700px" />

### 2. 이슈 Open/Close 기능

#### 담당자: Hoo

- Issue 개폐 액션 connect로 추가
- 이슈 개폐 상태에 따라 버튼 다르게 보이도록 랜더 분기처리
- 처음 open/close 상태는 서버에서 받아온 데이터로 보여지도록 처리

<img src="https://user-images.githubusercontent.com/30427711/87426504-3773b280-c61a-11ea-9ea5-2c50ad57b70b.gif" width="700px" />  

<img src="https://user-images.githubusercontent.com/30427711/87426660-81f52f00-c61a-11ea-9b89-d54e4019f59c.gif" width="700px" />

### 3. 이슈 제목 수정 기능

#### 담당자: Sally

- 이슈 제목 스타일링
- 이슈 제목 수정 기능 (new issue 버튼도 추가)

> closed 상태일 때
  <img width="871" alt="스크린샷 2020-07-15 오전 1 02 52" src="https://user-images.githubusercontent.com/45891045/87464825-b97dce80-c64e-11ea-9107-052c480e7051.png">

> edit 버튼 누를 시
  <img width="855" alt="스크린샷 2020-07-15 오전 3 53 09" src="https://user-images.githubusercontent.com/45891045/87464839-bda9ec00-c64e-11ea-8b67-e0993615c5ec.png">

### 4. 리팩토링(컴포넌트 나누기 + PR 리뷰 반영)

#### 담당자: Hoo

#### 하위 컴포넌트로 나눈 컴포넌트
- IssueDetailPage
- CommentInputBox
- CreateMilestonePage

#### 리팩토링 부분
- PersonalInputBox: 안 써도 되는 삼항연산자 삭제
- CommentInputBox: 구현하지 않은 Cancel 버튼에 상태관리 추가
- 기타: 중복되는 부분 함수화, 중복 삭제 등

### 5. 이슈 생성/수정 시에 Vertical Filter 체크 요소 변경시키는 기능

#### 공통 작업

- 이슈 생성 화면에서 assignees, labels, milestone 선택시 store에 저장후 submit params 로 만들어 전달

아래는 redux state 구조도의 일부이다.  
이슈 생성/상세 및 이슈리스트 필터에 필요한 옵션에 대한 상태를 저장하여 쓸 수 있도록 하였다.  
<img width="800" alt="Screen Shot 2020-07-19 at 22 12 19" src="https://user-images.githubusercontent.com/30427711/87875580-29080b00-ca0d-11ea-8daa-47b8bf7c595e.png">

- 이슈 상세 화면에서 assignees, labels, milestone 데이터 연결 (get, put)

<img width="369" alt="Screen Shot 2020-07-19 at 22 06 09" src="https://user-images.githubusercontent.com/30427711/87875436-1d681480-ca0c-11ea-81b5-d9148843288e.png"><br />  
<img width="503" alt="Screen Shot 2020-07-19 at 22 07 44" src="https://user-images.githubusercontent.com/30427711/87875485-72a42600-ca0c-11ea-9576-9780986a4688.png">  <br />  
이슈 상세 화면에서 마일스톤을 선택했을 때 요청 응답 결과  
<img width="697" alt="Screen Shot 2020-07-19 at 22 08 43" src="https://user-images.githubusercontent.com/30427711/87875518-a1ba9780-ca0c-11ea-9e75-9ecf68dbdbdd.png">


- 마일스톤은 한 가지 선택시 팝업 바로 꺼지도록 함
- 마일스톤 한 가지 선택시 나머지 마일스톤 누를 수 없도록 비활성화 
<img src="https://user-images.githubusercontent.com/45891045/87782532-a563e800-c86d-11ea-8f11-ec460eb7a245.png" width="500px" />

### 6. 로컬스토리지 미사용

[[링크] **When to Use LocalStorage**](https://stackabuse.com/storing-data-in-the-browser-with-localstorage/): 브라우저를 새로 고친 경우에도 사용자가 쉽게 볼 수있는 데이터를 유지하고 싶을 때 사용
- **주로 사용하는 경우**: UI 테마와 같은 사용자 기본 설정
- **권하지 않는 경우**: 많은 양의 데이터(큰 JSON 객체를 저장할 때 성능 비용이 증가하기 때문에), 민감한 정보 

### 
받아온 데이터를 로컬스토리지에 저장한 결과, 새로고침을 해도 데이터 추가 이전 상태로 유지되었음.  
따라서 로컬스토리지는 현재 프로젝트에 알맞지 않다고 생각됨.(로그인 유저 정보를 저장하기도 하지만 현재 프로젝트는 유저 정보를 쿠키로 관리하고 있음)  
데이터가 바뀌지 않을 때 재랜더시키지 않는 react hook 환경에서의 최적화 환경을 생각해 봐야 한다고 여겨짐.  
- 아래는 페이스북의 로컬스토리지 내역

<img width="949" alt="Screen Shot 2020-07-15 at 20 47 58" src="https://user-images.githubusercontent.com/30427711/87541607-79652d00-c6dc-11ea-84d6-7eea33e2332b.png">

- 아래는 해커랭크의 로컬스토리지 내역  

![image](https://user-images.githubusercontent.com/30427711/87876039-2e1a8980-ca10-11ea-900c-1bcbeef7a351.png)
