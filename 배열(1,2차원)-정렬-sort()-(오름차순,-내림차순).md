## [sort()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
```sort() 메서드```는 배열의 요소를 적절한 위치에 정렬한 후 그 배열을 반환합니다. 정렬은 [stable sort](https://en.wikipedia.org/wiki/Sorting_algorithm#Stability)가 아닐 수 있습니다. 기본 정렬 순서는 **문자열의 유니코드 코드 포인트**를 따릅니다.

```js
const months = ['March', 'Jan', 'Feb', 'Dec'];
months.sort();
console.log(months);
// Expected output: Array ["Dec", "Feb", "Jan", "March"]

const array1 = [1, 30, 4, 21, 100000];
array1.sort();
console.log(array1);
// Expected output: Array [1, 100000, 21, 30, 4]
```

위의 예시와 같이 sort()를 해도 정확히 정렬이 되지 않고 있다.  

- **문자열 대신 숫자를 정렬할때**  
두 수의 차가 양수, 음수를 판단하여 정렬한다.
1) 오름차순
```js
.sort((a,b) => a-b);
```

2) 내림차순
```js
.sort((a,b) => b-a);
```
--------------
## 2차원 배열 정렬

```js
const arr = [[6, 6], [2, 2], [4, 3], [4, 5], [10, 3]];
 
// 오름차순
arr.sort((a, b) => a[0] + a[1] - (b[0] + b[1]));
 console.log(arr);
// [[ 2, 2 ], [ 4, 3 ], [ 4, 5 ], [ 6, 6 ], [ 10, 3 ]]
 
 
// 내림차순
arr.sort((a, b) => b[0] + b[1] - (a[0] + a[1]));
 console.log(arr);
// [[ 10, 3 ], [ 6, 6 ], [ 4, 5 ], [ 4, 3 ], [ 2, 2 ]]
 
 
// arr[0]이 같을 경우 arr[1] 기준으로 오름차순 정렬
arr.sort((a, b) => {
  if (a[0] === b[0]) {
    return a[1] - b[1];
  } else {
    return a[0] - b[0];
  };
});
 
console.log(arr)
// [[ 2, 2 ], [ 4, 3 ], [ 4, 5 ], [ 6, 6 ], [ 10, 3 ]]
```

- 2차원 배열 문자 정렬
```js
let str = [["ICN", "SFO"], ["ICN", "ATL"], ["SFO", "ATL"], ["ATL", "ICN"], ["ATL","SFO"]];

let strSort = str.sort((a, b) => {
    if (a[0] === b[0]) {
        return a[1] < b[1] ? -1 : a[1] > b[1] ? 1 : 0; 
    } else {
        return -1;
    };
});
```

<br>

> 2차원 배열 안 배열의 원하는 위치 값으로 정렬
- Map으로 필요한 데이터를 key, value 형태로 만들고 배열로 변환 후 key 또는 value값을 기준으로 정렬

```js
const myMap = new Map();

// myMap에 값을 set하는 부분 생략

const arrayFromMap = [...myMap].sort((a, b) => a[1] - b[1]);
```

<br>

- 배열 안에 객체가 있다면 객체의 value를 비교하여 정렬

```js
const animalArray = [
  { type: cat, count: 5 },
  { type: dog, count: 2 },
  { type: cow, count: 1 },
  { type: goat, count: 3 }
]

// 동물 종류의 이름 순으로 정렬
const sortedTypeArray = animalArray.sort((a,b) => a.type - b.type);

// 동물 마리 수로 정렬
const sortedCountArray = animalArray.sort((a,b) => a.count - b.count);
```