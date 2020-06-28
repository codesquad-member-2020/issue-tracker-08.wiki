## 3주차 진행 상황

### 마일스톤 API 연결 (POST, PUT, PATCH, DELETE)

- 담당자: Sally

### 라벨 API 연결 (POST, PUT, DELETE)

- 담당자: Hoo

### 페어 진행 방식

- **개발 방식**: 각자 맡은 부분에 대해 Pull Request를 보내고 코드리뷰 진행 (참고: [#95](https://github.com/codesquad-member-2020/issue-tracker-08/pull/95), [#96](https://github.com/codesquad-member-2020/issue-tracker-08/pull/96)).  
  다른 화면이어도 통일성을 주기 위해 리뷰를 통해 의견을 나눔.

- **문제 해결**: GET 요청 이외에 수정/변경을 위핸 API 요청에 대한 액션 연결에 대한 문제였음.  
  Redux devtool을 이용해 액션의 흐름을 보고 dispatch될 수 있는 상황을 만들어 줌.  
  해결 방법은 API 요청 함수를 관련된 가장 상위 컴포넌트에서 작성해 props로 넘겨 실행하도록 함.  


- => **추가적으로 생각해 볼 해결방법**: 클래스형 컴포넌트의 사용법인 connect에서 함수형 컵포넌트의 사용법인 useSelector로 리팩토링하기.  
  (props 넘기기 싫어서 쓴 라이브러리가 정작 props로 전달해 준다는 것이 아이러니하긴 하다고 생각함)

### 회원가입/로그인 기능 (useDebounce, validation)

- **useDebounce**: 입력이 끝난 뒤 마지막 이벤트만 값으로 가지고 있기 위해 만든 간단한 custom hook.
- **validation**: 정규식을 사용해 기본적인 회원가입 규칙에 맞도록 유효성 검사를 함.  
  유효성 검사는 useDebounce로 저장된 값을 통해 진행됨.  
- 회원가입, 로그인 모두 보안적으로 데이터가 이동해야 하기 때문에 POST 요청을 통해 이루어지도록 진행함. 
- 회원가입, 로그인에 대한 예외처리는 시간 부족의 문제로 완벽하게 처리하지 못함. 


