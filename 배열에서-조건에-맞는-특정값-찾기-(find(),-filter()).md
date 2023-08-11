### 1. find() 메서드
[공식문서 참고](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/find)

```find() 메서드```는 주어진 판별 함수를 만족하는 **첫 번째 요소의 값을 반환**합니다. 그런 요소가 없다면 [undefined](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/undefined)를 반환합니다.

```js
// find() 메서드 예시
const array1 = [5, 12, 8, 130, 44];

const found = array1.find((element) => element > 10);

console.log(found);
// Expected output: 12
```

<br>

### 2. filter() 메서드
[공식문서 참고](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)  

```filter() 메서드```는 주어진 함수의 테스트를 통과하는 모든 요소를 모아 새로운 배열로 반환합니다.  
따라서 find() 메서드와 다른점은 filter()는 조건을 만족하는 원래 배열의 모든 요소를 포함해 새 배열로 반환하는 반면에 find()는 조건을 만족하는 원래 배열의 첫번째 요소의 값 하나만 반환한다.

```js
// filter() 메서드 예시
const words = ['spray', 'limit', 'elite', 'exuberant', 'destruction', 'present'];

const result = words.filter((word) => word.length > 6);

console.log(result);
// Expected output: Array ["exuberant", "destruction", "present"]
```