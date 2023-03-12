## **1. 글자가 일정 width 넘으면 말줄임표 사용하도록 하기**
- 반드시 witdh(가로 값)가 설정되어있어야 말줄임표도 구현 가능하다.
- flexbox 사용한 경우에는 부모 플렉스 박스에서 flex-basis 대신 `min-witdh`에 가로 값을 설정해줘야 한다. 

```css
부모 플렉스 박스 {
  display: flex;
  flex-direction: row;
  justify-content: flex-start;
  align-items: center;
  min-width: 200px;
}

자식 플렉스 박스 {
  flex-basis: 1;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

</br>

## **2. flex의 justify-content 적용 안되는 경우**

### **문제 원인**
flex 내부 아이템들이 고정되고 나서도 밖의 컨테이너와는 여백이 있어야 justify-content가 작동한다.
 1. max-width 혹은 max-height가 설정된 경우
 2. flex 아이템들이 flexible하지 않고 (flex: none 혹은 flex: 0 0 auto) 컨테이너보다 작은 경우

 ### **해결 방법**
 전체 페이지에 width 혹은 height에 100vh를 적용한다.
```css
/*페이지의 부모 컨테이너에 적용*/

.wrap {
	height: 100vh;
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}
```

</br>

## **3. hover 시 바뀌는 이미지 설정 방법**
```css
.icon-checkbox:hover {
	background-image: url("../../svg/square-check.svg");
	background-repeat: no-repeat;
	background-size: 12.25px;
	background-position: 50%;
}
```

</br>

## **4. 부모 컴포넌트에서 자식 컴포넌트에 CSS 적용하기**

### **문제 원인**
부모 컴포넌트에서 자식 컴포넌트에 className을 새로 부여해도 덮어씌워지지 않는다. 

### **해결법**
`부모 요소 > 자식 요소` 선택자로 자식 컴포넌트 내의 요소를 지정해서 CSS를 적용한다. 

</br>

## **5. classnames 라이브러리 조건부 스타일링**
- 프로젝트에서 쓰인 classnames 라이브러리 조건부 스타일링
```javascript
<div className={cx("todo-container", { closed: !openTodoDetails })}>

// css
.todo-container {
  true일 경우의 css
  }
.todo-container.closed{
  false일 경우의 css
}

```

- 기타 classnmes 라이브러리 조건부 스타일링법
```css
className={classnames('box-info', 'mg-10')} // 'box-info mg-10'

className={classnames(['box-info', 'mg-10'])} // 'box-info mg-10'

className={classnames('box-info', {mg-10 : false})} // 'box-info'

className={classnames('box-info', {mg-10 : null})} // 'box-info'

className={classnames('box-info', {mg-10 : undefined})} // 'box-info'

className={classnames('box-info', {mg-10 : true})} // 'box-info mg-10'

className={classnames('box-info', {mg-10 : 'abc'})} // 'box-info mg-10'
```