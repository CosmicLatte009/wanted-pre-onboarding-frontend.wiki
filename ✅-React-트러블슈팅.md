## **1. 개별 페이지들이 제대로 라우팅되지 않고 한 페이지 내에서 보일 때**

### **`useRoutes() may be used only in the context of a <Router> component.`**

</br>

### **문제 원인**

`<Router>` 컴포넌트가 `<Routest>` 컴포넌트를 감싸지 않았거나 제 역할을 못하고 있을 때 뜨는 에러.
React 라우터 v6 에러 (react-router-dom@6.4.3)에 해당한다.

### **해결 방법**

1. `<Router>`를 import해온다

```javascript
import {BrowserRouter as Router, Route, Routes} from "react-router-dom"
```

2. App.tsx 컴포넌트에서 `<Routes>`를 `<Router>`로 감싸주면 해결.

```javascript
function App() {
	return (
      <Router>
          <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/login" element={<LoginPage />} />
          <Route path="/join" element={<JoinPage />} />
          </Routes>
      </Router>
	);
}
```

</br>

## **2. 이전 state값에 의지하여 state를 업데이트할 때**

```javascript
setTodos((prevTodos) => {
    return prevTodos.concat(newTodo);
});
```

- `prevState`를 먼저 받아오고 `concat 메서드`를 적용하여 return한 **새 배열**을 setState에 담는다.

</br>

## **3. todoList 업데이트 후 HomePage에서 UI에 반영되지 않는 문제(useEffect 의존성 배열 무한루프)**

### **문제 원인**

TodoDetailsWrap.tsx 컴포넌트에서 todo 추가, 수정, 삭제 등 api 요청을 보낸 후 todoList를 불러오는 함수를 호출하지 않았다.

### **해결 방법**

1. `handleGetTodoList (todoList를 불러오는 함수)`를 TodoDataContext.tsx 컴포넌트로 옮겨서 data가 성공적으로 불러와졌을 시 action을 dispatch하도록 한다.

```javascript
if ("data" in result) {
				const todoList: TodoData[] = result.data;
				dispatch({ type: "SET_TODODATAS", payload: todoList });
				return;
			}
```

2.  TodoDetailsWrap.tsx 컴포넌트 내에서 `handleCreateTodo, handleUpdateTodo, handleDeletedTodo` 등 todo를 업데이트하는 api 요청을 보낸 후 data가 성공적으로 불러와졌을 시 `ctx.getTodoList()`를 한번 더 실행하여 todoList를 다시 불러온다.

3.  handleDeletedTodo 함수의 경우 data가 성공적으로 불러와졌을 시 `ctx.getPath(undefined)`를 실행하여 새로운 todo를 바로 추가할 수 있도록 입력창을 비운다.

4.  handleCreateTodo의 경우 data가 성공적으로 불러와졌을 시 `ctx.getPath(undefined)`를 실행하여 새로운 todo를 바로 추가할 수 있도록 입력창을 비운다.

    4-1. `ctx.getPath(undefined)` 실행을 finally 안에서 해준다.

    4-2. useEffect의 의존성 배열에 handleCreateTodo를 넣어서 handleCreateTodo가 실행될 때마다 path가 undefined로 바뀌는 것을 감지하여 입력창을 비우는 코드를 실행할 수 있도록 한다. `titleRef.current.value = ""`

     ```javascript
        useEffect(() => {
        	if (path === undefined && titleRef.current && contentRef.current) {
        		titleRef.current.value = "";
        		contentRef.current.value = "";
        	}
        	if (path !== undefined) {
        		handleGetTodoByID();
        	}
        }, [path, handleCraeteTodo]);

     ```