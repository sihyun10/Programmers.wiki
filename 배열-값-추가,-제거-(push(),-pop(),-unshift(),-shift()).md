### 배열에 값 추가
- [.push()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/push) : **배열의 맨 끝에 값을 추가**하고, 배열의 새로운 길이를 반환
- [.unshift()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) : **배열의 맨 앞에 값을 추가**하고, 배열의 새로운 길이를 반환

```js
// .push() 예제
const animals = ['pigs', 'goats', 'sheep'];

const count = animals.push('cows');
console.log(count);
// Expected output: 4
console.log(animals);
// Expected output: Array ["pigs", "goats", "sheep", "cows"]

animals.push('chickens', 'cats', 'dogs');
console.log(animals);
// Expected output: Array ["pigs", "goats", "sheep", "cows", "chickens", "cats", "dogs"]
```

```js
// .unshift() 예제
const array1 = [1, 2, 3];

console.log(array1.unshift(4, 5));
// Expected output: 5

console.log(array1);
// Expected output: Array [4, 5, 1, 2, 3]
```

<br>

### 배열에 값 제거
- [.pop()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) : 배열의 맨 끝에 값을 제거
- [.shift()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) : 배열의 맨 앞에 값을 제거

```js
// .pop() 예제
const plants = ['broccoli', 'cauliflower', 'cabbage', 'kale', 'tomato'];

console.log(plants.pop());
// Expected output: "tomato"

console.log(plants);
// Expected output: Array ["broccoli", "cauliflower", "cabbage", "kale"]

plants.pop();

console.log(plants);
// Expected output: Array ["broccoli", "cauliflower", "cabbage"]
```

```js
// .shift() 예제
const array1 = [1, 2, 3];

const firstElement = array1.shift();

console.log(array1);
// Expected output: Array [2, 3]

console.log(firstElement);
// Expected output: 1
```

--------------------------
<관련한 문제>
- [카드 뭉치](https://github.com/sihyun10/Programmers/commit/895abbdf18d08acc99f6b19aef67da4ec325883b)
- [명예의 전당 (1)](https://github.com/sihyun10/Programmers/commit/82b324d8ed94ccd89979a706ec57f6df4cd526b5)