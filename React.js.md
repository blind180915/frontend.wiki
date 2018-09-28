## 개요

* [React.js 소개](https://github.com/blind180915/frontend/wiki/React.js#reactjs-%EC%86%8C%EA%B0%9C)
* [React.js 환경설정](https://github.com/blind180915/frontend/wiki/React.js#reactjs-%ED%99%98%EA%B2%BD%EC%84%A4%EC%A0%95)
* [React.js 컴포넌트](https://github.com/blind180915/frontend/wiki/React.js#reactjs-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)
* [JSX](https://github.com/blind180915/frontend/wiki/React.js#jsx)

## React.js 소개

* Facebook에서 React.js 발표
* UI상태 자동 관리
* 가상 DOM을 이용한 빠른 DOM 조작 가능
* 자바스크립트로 정의하는 화면
* MVC의 ‘V’ 담당
  * 비주얼한 요소와 그 상태를 최신으로 유지하는데 중점을 둔 뷰 레이어에서 동작.

## React.js 환경설정

```
npx create-react-app my-app
cd my-app
npm start
```

## React.js 컴포넌트

* extends Component 
* render() 메서드 구현 
* return ( html 코드 );

App.js
```javascript
import React, { Component } from 'react';
import Person from './component/Contact';

class App extends Component {
  render() {
    return (
      <Contact />      
    );
  }
}

export default App;
```

Contact.js
```javascript
import React, { Component } from 'react';

class Contact extends Component {
  render() {
    return (
      <h1>Contacts 홈페이지 </h1>
    );
  }
}

export default Contact;
```

## JSX

### JSX 소개

* 일반 자바스크립트 문법이 아닌 JSX 문법을 사용하여 UI를 구현한다. ( JSX를 자바스크립트로 변환해주는 트랜스파일 동작: babel )
* JSX는 컴파일링 되면서 최적화되기 때문에 빠르다. 
* 컴파일 단계에서 에러를 확인할 수 있다.
* HTML 문법과 비슷하여 더 쉽고 빠르게 UI 템플릿 작성 가능하다.
* “ ”로 감싸지 않는다. 
* 반드시 root태그 존재

### JSX에서 변수값 사용시 {} 사용
```javascript
class JSX extends Component {
  render() {
    let username = '홍길동';
    return (
      <h1>이름은 {username} 나이는 {20}</h1>
    );
  }
}
```

### JSX에서 자바스크립트 사용시 {} 사용
```javascript
class JSX extends Component {
  render() {
    var arr = [10,20,30];
    return (
      <ul>
      {
        arr.map(function(ele,idx){
           return <li key={idx}>{ele}</li>;
        })
      }
      </ul>
    );
  }
}
```

### JSX에서 camel 표기법 필수
```javascript
class JSX extends Component {
  
  //이벤트 처리 + camel 표기법 사용
  handleEvent(){
    console.log("handleEvent");
  }
  
  render() {
    
    return (
      <button onClick={this.handleEvent}>click</button>
    );
  }
}
```

### JSX에서 className, htmlFor 형식으로 사용
```css
.xyz{
  color:red
}
```

```javascript
class JSX extends Component {
  render() {
    
    return (
      <p className="xyz">Hello</p>
    );
  }
}
```

### JSX에서 style은 객체로 사용(인라인스타일권장)
```javascript
class JSX extends Component {
  render() {
    var myStyle={
       color:'red',
       fontSize:20,
    };
  return (
      <div>
        <p style={myStyle}>Hello</p>
        <br />
      </div>
    );
  }
}
```

### JSX에서 주석은 {/* */} 형식, 반드시 root태그 내에서 사용

```javascript
{/* 주석 */}
```