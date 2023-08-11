### [Map() 메서드](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/map)

```map()``` 메서드는 callback 함수를 각각의 요소에 대해 한번씩 순서대로 불러 그 함수의 반환값으로 새로운 배열을 반환합니다.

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