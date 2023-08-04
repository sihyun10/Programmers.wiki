## for...in문
참고 : https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/for...in

```for...in문```은 **객체**에서 문자열로 키가 지정된 모든 열거 가능한 속성에 대해 반복한다.  
키-값 쌍이 선호되는 데이터의 경우 (속성이 "key"의 역할을 함) 특정 값을 가진 키가 있는지 확인하려는 경우에 for...in을 사용할 수 있다.

<br>

```js
const object = { a: 1, b: 2, c: 3 };

for (const property in object) {
  console.log(`${property}: ${object[property]}`);
}

// "a: 1"
// "b: 2"
// "c: 3"
```

<br>

```js
for (const variable in object) {
  statement
}
```

<br>

- **배열의 반복과 for...in**  
인덱스의 순서가 중요한 Array에서 반복을 위해 사용 X.  
방문의 순서가 중요한 배열의 반복시에는 숫자 인덱스를 사용할 수 있는 for 반복문을 사용하는 것이 좋다.  
(또는 forEach(), for...of 를 권장한다)  

<br>

## for...of문  
참고 : https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/for...of  

```for...of 명령문```은 반복가능한 객체 (**Array, Map, Set, String, TypedArray, arguments 객체** 등을 포함)에 대해서  
반복하고 각 개별 속성값에 대해 실행되는 문이 있는 사용자 정의 반복 후크를 호출하는 루프를 생성한다.  

<br>

```js
const array1 = ['a', 'b', 'c'];

for (const element of array1) {
  console.log(element);
}

// "a"
// "b"
// "c"
```

<br>

```js
for (variable of iterable) {
  statement
}
```
---------------------------
<관련한 문제>
- [수열과 구간 쿼리4](https://github.com/sihyun10/Programmers/commit/a3174bc2d344bb0a54f503468fd344e397c1b22d)