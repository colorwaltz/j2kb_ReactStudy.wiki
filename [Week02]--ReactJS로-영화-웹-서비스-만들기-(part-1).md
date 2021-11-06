### 1. 리액트 Set Up
#### (1) 리액트 프로젝트 생성
    npx create-react-app 프로젝트명
    npm start  // 리액트 앱 실행시켜주는 명령어
#### (2) 깃과 프로젝트 연동   
    git remote add origin 깃레퍼지토리주소
    git add.
    git commit -m "메세지"
    git push origin master 

### 2. Component
Component는 HTML을 반환하는 함수로 jsx(js와 html의 조합)를 통해 만들 수 있다.  
**:star:컴포넌트는 한 번 생성하면 반복 사용이 가능하기때문에 매우 유용하다. **
#### Component 생성 방법
    (1) 컴포넌트를 생성할 새로운 js 파일을 만든다. 
    (2) 파일의 상단에 다음 코드를 임포트 해준다. import React from 'react'; 
    (3) 컴포넌트 함수 작성해준다. 컴포넌트명은 항상 대문자로 시작해야한다. 리턴 값에 화면에 띄우고 싶은 html을 담아준다.
    (4) 컴포넌트를 export 해준다. export default 컴포넌트명;
    (5) 만든 컴포넌트를 사용할 파일에 임포트 해준다. import 컴포넌트명 from "파일경로";
    (6) 사용할때는 태그처럼 사용한다. <컴포넌트명/> 
```javascript
import React from "react";    

function Cat() {
  return <h3>I love Cat</h3>;
}

export default Cat;
```
리액트는 한번에 하나의 컴포넌트만 렌더링 가능하기 때문에 병렬적으로 나열 불가. 
  하나의 컴포넌트 안에 다른 컴포넌트들을 삽입시키는 방식으로 사용 

### 3. props
부모 컴포넌트가 자식 컴포넌트로 전달해주는 데이터가 object 형태로 담겨있다.
  
```javascript
import React from 'react';

function Cat({name}) {         // 2. props를 전달 받아서 
  return (<h1>My love {name}</h1>)    // 3. 사용
}

function App() {
  return (
    <div>
	<Cat name="Navi"/>    // 1. 자식 컴포넌트로 전달할 데이터를 컴포넌트 안에 작성 
    </div>
  )
}


