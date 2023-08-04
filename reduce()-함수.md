참고 : https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce

```reduce() 메서드```는 배열의 각 요소에 대해 주어진 리듀서 (reducer) 함수를 실행하고, 하나의 결과값을 반환합니다.

4개의 인자를 갖는다.
1. 누산기 (acc)
2. 현재 값 (cur)
3. 현재 인덱스 (idx)
4. 원본 배열 (src)

<br>

```js
arr.reduce(callback[, initialValue])
```

initialValue를 제공하지 않는 경우,  
reduce()는 인덱스 1부터 시작해 콜백 함수를 실행한다.  
initialValue를 제공하면 인덱스 0에서 시작한다.  

ex)  
```js
var sum = [0, 1, 2, 3].reduce(function (accumulator, currentValue) {
  return accumulator + currentValue;
}, 0);
// 6
```

```js
// 화살표 함수로 작성한 경우
var total = [ 0, 1, 2, 3 ].reduce(
  ( accumulator, currentValue ) => accumulator + currentValue,
  0
);
```
----------
<관련한 문제>  
- [최소직사각형](https://github.com/sihyun10/Programmers/commit/6cdbf32eae592937e41c4f9706011bc65fcb6fde?short_path=d589d7e#diff-d589d7e2dd80e00cdc86691e9e4727e13ebb08ea2638571c7d2cdd2a0520d552)