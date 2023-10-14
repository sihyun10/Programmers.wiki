### [Map() 메서드](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

```map()``` 메서드는 callback 함수를 각각의 요소에 대해 한번씩 순서대로 불러 그 함수의 반환값으로 새로운 배열을 반환합니다.  

<특징>  
- 키가 있는 데이터를 저장한다는 점에서 객체와 유사함
- 맵은 키에 다양한 자료형을 허용함
- key-value 쌍을 저장하며, 각 쌍의 삽입 순서도 기억함
- 맵은 객체와 달리 키를 문자형으로 변환하지 않음
- 키에 자료형 제약 없음

ex)
```js
const array1 = [1,4,9];
const map1 = array1.map(x => x * 2);
// [2,8,18]
```

```js
// 만약 arr = ["1", "2", "3", "4"]를 arr = [1,2,3,4]로 변환하고 싶을때
arr.map(Number);
```
map 메서드로 Number 함수를 각 원소마다 실행시켜준다.

<br>

### 맵 주요 메서드와 프로퍼티  

- **new Map()** : 맵을 생성
- **map.set(key,value)**
    - key를 이용해 value를 저장함
- **map.get(key)**
    - key에 해당하는 값을 반환
    - key가 존재하지 않으면 undefined를 반환
- **map.has(key)**
    - key가 존재하면 true, 존재하지 않으면 false를 반환
- **map.delete(key)**  
    - key에 해당하는 값을 삭제
- **map.clear()**
    - 맵 안의 모든 요소를 제거
- **map.size**
    - 요소의 개수를 반환


```js
let map = new Map();
 
map.set('1', 'str1');   // 문자형 키
map.set(1, 'num1');     // 숫자형 키
map.set(true, 'bool1'); // 불린형 키

map.get(1); // 'num1'
map.get('1'); // 'str1'
 
map.size; // 3
```

<br>

### 맵 요소에 반복 작업하기

- map.keys()
    - 각 요소의 키를 모은 반복 가능한(이터러블) 객체 반환
- map.values()
    - 각 요소의 값을 모은 이터러블 객체 반환
- map.entries()
    - 요소의 [키,값] 을 한쌍으로 하는 이터러블 객체 반환
    - 이 이터러블 객체는 for...of 반복문의 기초로 쓰임  

```js
let recipeMap = new Map([
  ['cucumber', 500],
  ['tomatoes', 350],
  ['onion',    50]
]);
 
for (let vegetable of recipeMap.keys()) {
  alert(vegetable); // cucumber, tomatoes, onion
}
 
for (let amount of recipeMap.values()) {
  alert(amount); // 500, 350, 50
}
 
for (let entry of recipeMap) { // recipeMap.entries()와 동일
  alert(entry); // cucumber,500 ...
}
```

**맵은 삽입 순서를 기억!**
- 값이 삽입된 순서대로 순회를 실시함
- 객체가 프로퍼티 순서를 기억하지 못하는 것과는 다름

```js
// 맵은 배열과 유사하게 forEach도 지원함
let recipeMap = new Map([
  ['cucumber', 500],
  ['tomatoes', 350],
  ['onion',    50]
]);

recipeMap.forEach( (value, key, map) => {
  alert(`${key}: ${value}`); // cucumber: 500 ...
});
```