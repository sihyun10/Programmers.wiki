- **2개 이상의 배열을 하나의 배열로 만드는 방법**

#### 1. concat()
```js
const arr1 = ['1', '2', '3'];
const arr2 = ['a', 'b', 'c'];
const arr3 = arr1.concat(arr2);
console.log(arr3);
// ['1', '2', '3', 'a', 'b', 'c']
```

#### 2. spread 연산자(...)
```js
const arr1 = ['1', '2', '3'];
const arr2 = ['a', 'b', 'c'];
const arr3 = [...arr1, arr2];
console.log(arr3);
// ['1', '2', '3', 'a', 'b', 'c']
```

#### 3. push()
새로운 배열을 생성후, spread연산자를 이용해, push해준다.  
```js
const arr1 = ['1', '2', '3'];
const arr2 = ['a', 'b', 'c'];
const arr3 = [];

arr3.push(...arr1);
arr3.push(...arr2);

console.log(arr3);
// ['1', '2', '3', 'a', 'b', 'c']
```

cf) spread 연산자 X => 바로 push()하게 되면  
배열 안에 배열이 중첩된 구조로 출력된다.  
```js
const arr1 = ['1', '2', '3'];
const arr2 = ['a', 'b', 'c'];
const arr3 = [];

arr3.push(arr1);
arr3.push(arr2);

console.log(arr3);
// [[ '1', '2', '3' ], [ 'a', 'b', 'c' ]]
```