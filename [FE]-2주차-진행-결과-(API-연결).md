## 2주차 진행 상황

### redux-thunk, redux-actions 도입

- redux-thunk 사용해 duck 구조로 Reducer 모듈 생성
- redux-actions의 handleActions 메소드 사용해 switch문 없이 액션 편리하게 생성 

아래는 적용 코드  
```js
const GET_ISSUE = "issue/GET_ISSUE";
const GET_ISSUE_SUCCESS = "issue/GET_ISSUE_SUCCESS";

export const getIssue = createRequestThunk(GET_ISSUE, api.getIssue);

const initialState = {
  issues: null,
};

const issue = handleActions(
  {
    [GET_ISSUE_SUCCESS]: (state, action) => ({
      ...state,
      issues: action.payload.issues,
    }),
  },
  initialState
);
```

### react-redux의 connect로 state와 dispatch를 props로 전달

```js
connect(mapStateToProps, mapDispatchToProps)(Component)
```

- mapStateToProps: state 중 필요한 것만 props로 연결할 수 있다.
- mapDispatchToProps: action의 생성부터 dispatch의 실행까지 한번에 이뤄질 수 있도록 함수를 정의하여 props에 연결한다.

아래는 적용 코드  
```js
export default connect(
  ({ label }) => ({
    labels: label.labels,
  }),
  {
    getLabel,
    createLabel,
    editLabel,
    deleteLabel,
  }
)(LabelListPage);
```

### 작성한 Reducer 바탕으로 CRUD 적용하기 

- `클릭 이벤트` 또는 `useEffect`를 사용해 경우에 맞는 요청을 실행한다.

아래는 라벨 리스트를 `GET`하는 코드  
```js
  useEffect(() => {
    const fn = async () => {
      try {
        await getLabel();
      } catch (e) {
        console.log(e);
      }
    };
    fn();
  }, [getLabel]);
```
