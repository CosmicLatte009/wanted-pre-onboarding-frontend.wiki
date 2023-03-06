## **1. tsconfig.json 자동 설치되지 않은 오류**

`tsconfig.json` 설치를 별도로 하는 명령어를 입력한다. package.json과 같은 폴더 위치에 설치.

```
npx tsc --init
```

### **tsconfig.json 예시**

```
{
	"compilerOptions": {
		"target": "es6",
		"module": "commonjs",
		"jsx": "react",
		"strict": true,
		"esModuleInterop": true
	},
	"include": ["src/**/*.ts", "src/**/*.tsx", "src/**/*.d.ts"],
	"exclude": ["node_modules"]
}

```

</br>

## **2. import 에러**

### **문제 원인**

기존 JavaScript 모듈의 타입 정보가 빠져있기 때문에 생기는 에러다.

### **해결 방법**

- 기존 JavaScript 모듈을 타입스크립트에서 사용하기 용이하도록 기존 JS 모듈의 타입정보를 선언한 별도의 `.d.ts 파일`을 생성한다.

- global.d.ts 파일 src 폴더에 생성

### **global.d.ts 예시**

- module.css 파일 import 에러 해결

```
declare module "*.module.css" {
	const classes: { [key: string]: string };
	export default classes;
}
```

- tsx 파일 import 에러 해결

```
declare module "*.tsx" {
	import React from "react";
	const Component: React.FC<any>;
	export default Component;
}
```

- ts 파일 import 에러 해결

```
declare module '*.ts' {
  const content: any;
  export default content;
}
```

</br>

## **3. "'Router'는 값을 참조하지만, 여기서는 형식으로 사용되고 있습니다. 'typeof Router'를 사용하시겠습니까?"**

### **문제 원인**

`<Router>`가 타입이 아닌 값으로 인식되기 때문에 발생하는 에러다.

### **해결 방법**

1. `<Router>` 컴포넌트의 type이 React.FC (Function Component)이기 때문에, `<Router>` 컴포넌트를 사용할 때는 컴포넌트 객체 `<typeof Router>`를 전달해야 한다.

2. ts 확장자명 `tsx` 로 변경.

</br>

## **4. "'React'는 UMD 전역을 참조하지만 현재 파일은 모듈입니다. 대신 가져오기를 추가해보세요"**

### **문제 원인**

최상위에 React를 import해오지 않아서 생기는 에러.

### **해결 방법1**

```
import React from 'react'
```

- React 관련 속성을 사용하지 않는 경우에도 매번 작성하는 것은 비효율적이므로 아래 해결 방법2를 권장.

### **해결 방법2**

```
{
	"compilerOptions": {
		"jsx": "react",
	},
}
```

- tsconfig.json 파일의 compilerOptions에서 jsx 속성 `"react-jsx"` 로 설정한다.

</br>

## **5. children props의 type이 컴포넌트인 경우**

### **`"(props:  {}) => {} 형식은 'FC<{}>' 형식에 할당할 수 없습니다."`**

### **문제 원인**

React.FC는 컴포넌트가 유효한 Rect 엘리먼트를 반환하도록 하는 타입이기 때문에 생기는 에러다. 즉, 반환 값이 유효한 React 요소가 아니라서 나타나는 에러다.

### **해결 방법**

1. 아래 두가지 방법 중 하나를 택하여 children props 타입을 표기한다.

```
const TodoDataContextProvider: React.FC<React.PropsWithChildren<{}>> = ({ children }) => {
	// ...
};
```

```
const TodoDataContextProvider: React.FC<{ children?: React.ReactNode }> = (props) => {
  // ...
};
```

2. ts 확장자명 `tsx` 로 변경.

</br>

## **6. 넘겨받는 props가 많은 경우 type 표기 방법**

```
interface MyProps {
	children: string;
	textareaName: string;
	textareaID: string;
	minLength?: any;
	maxLength: any;
	placeholder: string;
	height: string;
	useRef: any;
}

const TodoDetails: React.FC<MyProps> = (props) => {
	const {
		children,
		textareaName,
		textareaID,
		minLength,
		maxLength,
		placeholder,
		useRef,
	} = props;
	const h = props.height;
	return (
      JSX코드
    );
};

export default TodoDetails;

```

</br>

## **7. onClick 이벤트를 props로 넘겨주는 경우**

onClick 이벤트를 props로 넘겨받을 때 type은 `React.MouseEventHandler`로 올바르게 설정해준다.

```
const TodoDetailsWrap: React.FC<{
	onClick: React.MouseEventHandler;
}> = ({ onClick }) => { JSX코드 }
```

## **8. "x는 'undefined'(혹은 'null')일 수 있습니다."**

### **문제 원인**

tsconfig.json에서 아래와 같이 "strict"가 true로 설정되어 있는 경우, null과 undefined를 엄격하게 관리하기 때문에 잘 발생하는 에러다.

```
{
  "compilerOptions": {
  	"stric": true
  }
}
```

### **해결 방법1**

`?` 옵셔널 체인 연산자 사용.

```
emailRef.current?.value === ""
```

### **해결 방법2**

`&&` AND 논리 연산자 사용.

```
if ("data" in result && titleRef.current && contentRef.current) {
  titleRef.current.value = result.data.title;
  contentRef.current.value = result.data.content;
			}
```

- titleRef.current 값이 'undefined'일 수 있으므로 사용하기 전에 가드를 사용한다.

### **해결 방법3**

`||` OR 논리 연산자 사용.

```
Authorization: localStorage.getItem("userInfo") || ""
```

- localStorage.getItem("userInfo")가 null을 반환하는 경우를 OR 논리 연산를 사용하여 처리한다.

### **해결 방법4**

tsconfing.json에서 `"strictNullChecks"`를 false로 설정.

```
{
  "compilerOptions": {
    "strict": true,
    "strictNullChecks": false
  }
}
```

</br>

## **CSS** ✅

## **1. 글자가 일정 width 넘으면 말줄임표 사용하도록 하기**

</br>

## **2. flex의 justify-content 적용 안되는 경우**

</br>

## **3. hover 시 바뀌는 이미지**

</br>

## **4. 스크롤바 생성 및 꾸미기**

</br>

## **5. import해온 컴포넌트에 CSS 적용하기**

</br>

## **6. classnames 라이브러리 조건부 스타일링**

</br>
