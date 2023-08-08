**1. [Array.prototype.every](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/every)**   
every() 메서드는 배열 안의 모든 요소가 주어진 판별 함수를 통과하는지 테스트합니다.  
Boolean 값을 반환합니다.

배열의 every() 함수를 사용해, 배열의 모든 요소가 비교 대상의 배열에도 존재하는지 확인가능  
#### 1차원 배열에서만 비교가능하다.
```js
const arr1 = [1,2,3];
const arr2 = [1,2,3];

const sameArray = arr1.length === arr2.length && arr1.every((value,idx) => value === arr2[idx]);

console.log(sameArray); // true
```
일단 두 배열의 길이가 동일한지 체크 후, every() 함수의 callback 함수를 이용해, value와 arr2[idx]를 비교한다.

<br>

**2. [Lodash의 isEqual() 함수](https://www.geeksforgeeks.org/lodash-_-isequal-method/)**

Lodash의 isEqual()로 2개의 배열을 비교할 수 있다.
```js
const arr1 = [1,2,3];
const arr2 = [1,2,3];

const sameArray = _.isEqual(arr1,arr2);

console.log(sameArray); // true
```
비교하려는 두 배열을 인수로 전달. **중첩 배열**도 비교 가능.

<br>

**3. [JSON.stringify()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)**  

배열을 문자열로 변환하여, 문자열로 변환된 배열을 이용해 비교한다.

```js
const arr1 = [1, 2, 3];
const arr2 = [1, 2, 3];

const sameArray = JSON.stringify(arr1) === JSON.stringify(arr2); 

console.log(sameArray); // true
```

중첩배열 비교 가능.  
하지만, 큰 배열을 비교할때, 문자열로 변환하는 과정이 리소스를 많이 사용하여 느리다.

-----------------------------------
<관련한 문제>
- [조건에 맞게 수열 변환하기 2](https://github.com/sihyun10/Programmers/commit/5a4309c63a840f15edef79307144c61544f03694)