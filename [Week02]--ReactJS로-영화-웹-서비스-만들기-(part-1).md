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
:star:컴포넌트는 한 번 생성하면 반복 사용이 가능하기때문에 매우 유용하다.  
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
#### (1) 사용 방법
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
```
#### (2) map 함수
map 함수를 이용하면 웹사이트에 동적으로 데이터를 추가할 수 있다.  
map 함수는 배열의 모든 값에 function을 실행한 다음, 그 반환값으로 새로운 배열을 만들어주는 함수이다.
배열.map(function(객체이름){return 실행내용})
```javascript
const user= [{name: "A"},{name: "B"},{name: "C"}]

user.map(function(user) {
  return "Hi " + user.name ;
})

// 결과 : ['Hi A', 'Hi B', 'Hi C']
```
배열에 담겨있는 아이템 수 만큼 map함수가 실행된다. 컴포넌트가 아이템 수 만큼 만들어진다. 
```javascript
.
.
.

{foodILike.map(dish => ( //각 아이템의 이름을 dish라고 정함 
        <Food name={dish.name} picture={dish.image} />))   //props로 각 아이템의 값을 전달 
}
.
.
.
```
#### (3) prop types
- 설치법  
    npm i prop-types
- 하는 일  
    내가 전달 받은 props가 내가 원하는 props인지 확인해주는 역할을 한다. 
- 사용법  
    (ㄱ) 사용하려면 당연히 임포트 필요. import PropTypes from "prop-types"  
    (ㄴ) 컴포넌트명.PropTyes={ 확인하고자 하는 props들 }
```javascript
import React from "react";
import PropTypes from "prop-types"

function Food({ name, picture, rating }) {
  return (
    <div>
      <h2>I like {name}</h2>
      <h4>{rating}/5.0</h4>
      <img src={picture} alt={name}/>
    </div>
  );
}

Food.propTypes = { 
  name: PropTypes.string.isRequired,
  picture: PropTypes.string.isRequired,
  rating: PropTypes.number
};

.
.
.
```

### 4. state 
컴포넌트는 동적 데이터를 state안에 보관한다.  
#### (1) render 메소드
    컴포넌트는 React.Component를 상속 받는데 이 클래스 안에 **render 메서드**가 존재한다.   
    render 메서드의 return 안에 화면에 띄워줄 html을 작성한다.  
#### (2) setState
    state값이 바뀔 때마다 render 메서드를 실행 시켜주기 위해 **setState**를 이용한다.  
    :star:setState를 호출하면 react는 새로운 state와 함께 render 메서드를 호출한다. 
```javascript
import React from "react";
import PropTypes from "prop-types";
class App extends React.Component {
  state = {
    count: 0
  };
  add = () => {
    this.setState(current => ({ count: current.count + 1 })); 
  };
  minus = () => {
    this.setState(current => ({ count: current.count - 1 }));
  };
  render() {
    return (
      <div>
        <h1>The number is: {this.state.count}</h1>
        <button onClick={this.add}>Add</button>
        <button onClick={this.minus}>Minus</button>
      </div>
    );
  }
}
```
### 5. Component Life Cycle
모든 컴포넌트는 여러 종류의 생명주기 메서드를 가진다. 자주 사용하는 메서드들만 정리
#### (1) Mount (생성)
    - constructor()
    - render()
    - componentDidMount()
#### (2) Update
    - render()
    - componentDidUpdate()
#### (3) Unmount (소멸)
    - componentWillUnmount()
![컴포넌트 생명주기](https://miro.medium.com/max/1400/1*hSO--5BPT1K_YK6VqRy4vg.png)

```javascript
import React from "react";

class App extends React.Component{
  state = {
    isLoading: true,
    movies:[]
  };
  componentDidMount(){
    setTimeout(()=>{
      this.setState({isLoading:false})
    },6000);
  }
  render(){
    const {isLoading} = this.state;
    return (
      <div>
        {isLoading ? "Loading..." : "We are ready"}
      </div>
    )
  }
}

export default App;