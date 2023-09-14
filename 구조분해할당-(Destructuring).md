배열 또는 객체의 속성을 해체(Destructuring)하여 그 값을 개별 변수에 담을 수 있게 해줍니다.  
따라서 필요한 값만을 추출해 변수에 할당하거나 반환할때 유용합니다.

### Array 안에 있는 데이터를 변수에 담는 방법

```js
// ES5
var arr = [1, 2, 3];

var one   = arr[0];
var two   = arr[1];
var three = arr[2];

console.log(one, two, three); // 1 2 3
```

```js
// ES6 Destructuring
var [one,two,three] = [1,2,3];

// 또는 아래와 같이 작성할 수 있다
var [one,two,three] = arr;
```

cf) 배열에서 필요한 요소만 추출하여 변수에 할당하고 싶은 경우에 유용 
```js
// Date 객체에서 년도, 월, 일을 추출하는 예제
const today = new Date(); // Tue May 21 2019 22:19:42 GMT+0900 (한국 표준시)
const formattedDate = today.toISOString().substring(0, 10); // "2019-05-21"
const [year, month, day] = formattedDate.split('-');
console.log([year, month, day]); // [ '2019', '05', '21' ]
```

#### Q. Array Destructuring 할 때 몇 개를 빼먹는다면? 
#### A. 등호로 기본값 지정하면 된다.
```js
// c는 아무값도 안들어오는 경우 5라는 기본값을 할당해주게 된다.
var [a,b,c=5] = [2,3];
```

<br/>

### Object 안에 있는 데이터를 변수에 담는 방법

```js
// ES5
var obj = { firstName: 'Ungmo', lastName: 'Lee' };

var firstName = obj.firstName;
var lastName  = obj.lastName;

console.log(firstName, lastName); // Ungmo Lee
```

```js
// ES6 Destructuring
var { firstName : a, lastName : b } = { firstName: 'Ungmo', lastName: 'Lee' };
```

변수 이름을 Object 안의 key 이름과 똑같이 맞춰줄땐 아래와 같이 써도 된다.
```js
var { firstName, lastName } = { firstName: 'Ungmo', lastName: 'Lee' };
```

+) 위의 Array 예시와 똑같이 등호로 default 값을 적용할수있다.
```js
var { firstName, lastName = 'Si' } = {firstName : 'Ungmo'};
```

-----------------------------------------------------------
[예제]
- Object에서 데이터를 뽑아 변수를 만들고 싶을때

```js
let 신체정보 = {
  body: {
    height: 190,
    weight: 70
  },
  size: ['상의 Large', '바지 30인치'],
};
```

여기서 키, 몸무게, 상의사이즈, 하의사이즈 정보를 각각 뽑아 4개의 변수를 생성하고자한다.  
어떻게 만들까?

정답)
```js
let {
  body: {
    height,
    weight
  },
  size: [상의, 하의]
} = 신체정보;
```
![image](https://github.com/sihyun10/Programmers/assets/92582664/aa2b00a1-d8ee-4a9e-8b14-df983cb26ec6)

----------
[참고 사이트] : https://poiemaweb.com/es6-destructuring