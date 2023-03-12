## **1. TypeError: Cannot read property of undefined**

### **문제 원인**

데이터가 나오기 전에 컴포넌트가 렌더링되거나, value 자체가 없는 경우 에러가 발생한다.

### **해결 방법 1**

`&` 논리 연산자 사용.

```javascript
if ("data" in result && titleRef.current && contentRef.current) {
    titleRef.current.value = result.data.title;
    contentRef.current.value = result.data.content;
  }
```

- 접근해야 하는 단계가 여러개인 경우는 여전히 `undefined` 문제가 있을 수 있다.
 
</br>

### **해결 방법 2**

`?` 옵셔널 체인 연산자 사용.

```javascript
emailRef.current?.value === ""
```

- 옵셔널 체인 연산자는 일단 값에 접근해보고 접근이 가능하다면, 그 떄 입력된 값을 가져오라고 알리는 역할을 한다.
- 접근이 불가능하다면 ref에 아직 value가 연결되지 않을 상태고 `useRef`의 기본값이 저장되어있을 것.
- 해당 코드가 **폼이 제출될 때만 호출되는 함수 안에 있는 경우**에 필요. (레퍼런스가 연결된 이후에 폼이 제출되기 때문)
- 객체의 속성 접근할 떄 `?` 연산자를 사용하면, 해당 객체가 `nullish(null 혹은 undefined)`인 경우에는 TypeError 대신에 `null 또는 undefined`를 얻는다.

</br>

## **2. 정규 표현식 확인하는 메서드**

```javascript
정규표현식.test(문자열)
```

- `test` 메서드는 주어진 문자열이 정규 표현식을 만족하지 판별해서 `true 혹은 false`를 반환한다.

</br>

## **3. Failed to load resource: the server responded with a status of 400 (Bad Request)**

### **문제 원인**

`fetch` 할 때 `async와 await`을 같이 쓰는 경우 response를 역직렬화하는 단계에서도 `await`이 필요하다.
아래와 같이 `await`을 쓰지 않고 response에 접근하려고 하면 에러가 난다.

```javascript
const result = response.json();
```

### **해결 방법**

response의 데이터에 접근하려면 response를 역직렬화하는 단계에서도 `await`을 앞에 붙여준다.

```javascript
const result = await response.json();
```

</br>

## **4. post 전송 후 url에 쿼리스트링이 붙으면서 navigate가 안되는 문제**

### **문제 원인**

url에 쿼리스트링이 붙어서 별개 페이지로 인식되어 `token`이 있을 시 HomePage.tsx로 navigate하겠다는 `useEffect 사이드이펙트 함수`를 제대로 실행하지 못한다.

### **해결 방법**

1. handleSubmitForm (회원가입 폼 제출) 함수 실행할 때마다 회원가입에 실패하여 `token`을 얻지 못한 경우에는 url에 불필요하게 붙는 쿼리스트링을 제거한다.

```javascript
useEffect(() => {
		if (localStorage.getItem("userInfo")) {
			navigate("/");
		} else {
			navigate({ pathname: "/join", search: "" });
		}
	}, [handleSubmitForm]);
```

2. handleSubmitForm 함수를 useEffect 의존성 배열에 넣으면 무한 렌더링이 되므로 해당 함수를 useCallback()의 첫번째 인수에 전달한다.

```javascript
	const handleSubmitForm = useCallback(async () => {
		const url = "http://localhost:8080/users/create";
		const reqData = {
			email: emailRef.current?.value,
			password: passwordRef.current?.value,
		};
		try {
			const response = await fetch(url, {
				method: "POST",
				headers: {
					"Content-type": "application/json",
				},
				body: JSON.stringify(reqData),
			});

			const result = await response.json();
			console.log(result);
			if (result.message === "계정이 성공적으로 생성되었습니다") {
				alert(result.message);
				localStorage.setItem("userInfo", result.token);
				return;
			} else {
				alert(result.details);
			}
		} catch (error) {
			console.log("error", error);
		}
	}, []);

	useEffect(() => {
		if (localStorage.getItem("userInfo")) {
			navigate("/");
		} else {
			navigate({ pathname: "/join", search: "" });
		}
	}, [handleSubmitForm]);
```

- 해당 함수를 `캐싱(cache)`하여 컴포넌트 재렌더링 후에도 동일한 함수 객체가 메모리의 동일한 위치에 저장되도록 하는 `useCallback() 훅.`
- 컴포넌트 재평가, 재실행 시 useCallback으로 래핑한 함수를 찾아서 같은 함수 객체를 재사용한다.

</br>

## **5. alert 창이 두번 뜨는 문제**

### **문제 원인**

`Strict Mode`일 시 개발 단계에서 오류를 잘 잡기 위해 두번씩 렌더링되어서 두번 alert되는 현상이 나타난다.

### **해결 방법**

index.tsx에서 `<App/>` 컴포넌트를 감싼 `<React.StrictMode>` 태그를 지워주면 된다.

</br>

## **6. 다음 TODO 리스트 불러오기**

### **6-1. 객체 array 중 특정 id의 값과 일치하는 요소(객체)의 index 반환하기**

```javascript
let idx = todoDatas.findIndex((i) => i.id === path);
```

- todoDatas 중 현재 `path 변수(현재 선택된 todo의 id에 해당)`과 일치하는 id를 가진 요소의 인덱스를 찾아서 변수 `idx`에 저장한다.

### **6-2. 이전 혹은 다음 todo 불러오기**

```javascript
const handlePrevTodo = async () => {
		ctx.getPath(todoDatas[idx - 1].id);
	};

const handleNextTodo = async () => {
		ctx.getPath(todoDatas[idx + 1].id);
	};

useEffect(() => {
		if (path === undefined && titleRef.current && contentRef.current) {
			titleRef.current.value = "";
			contentRef.current.value = "";
		}
		if (path !== undefined) {
			handleGetTodoByID();
		}
}, [path]);
```

- `idx-1 (이전 todo)` 혹은 `idx+1 (다음 todo)`에 해당하는 todo의 id를 path 변수에 다시 저장하면 path의 상태가 바뀐 것을 감지하여 `useEffect 사이드이펙트 함수` 가 재실행된다.(handleGetTodoByID 함수 호출) 즉, 현재 path에 맞는 상세페이지를 불러와준다.