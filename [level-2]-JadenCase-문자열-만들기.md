* **문제 설명**  
JadenCase란 모든 단어의 첫 문자가 대문자이고, 그 외의 알파벳은 소문자인 문자열입니다.  
단, 첫 문자가 알파벳이 아닐 때에는 이어지는 알파벳은 소문자로 쓰면 됩니다. (첫 번째 입출력 예 참고)  
문자열 s가 주어졌을 때, s를 JadenCase로 바꾼 문자열을 리턴하는 함수, solution을 완성해주세요.

* **제한 조건**  
s는 길이 1 이상 200 이하인 문자열입니다.  
s는 알파벳과 숫자, 공백문자(" ")로 이루어져 있습니다.    
숫자는 단어의 첫 문자로만 나옵니다.  
숫자로만 이루어진 단어는 없습니다.  
공백문자가 연속해서 나올 수 있습니다.  

![image](https://github.com/sihyun10/Programmers/assets/92582664/e06c5ef1-ec42-4d5a-a704-30a31a4ff316)


***

<내 풀이>
```js
function solution(s) {
    const split = s.toLowerCase().split(' ');
    return split.map((a) => a.charAt(0).toUpperCase() + a.slice(1)).join(' ');
}
```
 
[설명]  
ex) s = "3people unFollowed me" -> s= "**3**people **U**nfollowed **M**e"    
첫 문자들만 대문자이고 나머지는 소문자여야한다.  

1) 모든 문자를 toLowerCase()를 사용해, 소문자로 변환.  
2) 첫문자들을 구분하려면 띄어쓰기(' ')를 구분해야한다. 따라서 split(' ')으로 띄어쓰기를 기준으로 배열 반환.  
3) map()함수를 이용해, 콜백함수에 적힌 것에 따라 새로운 배열을 반환하도록 한다.  
4) 배열을 순회하며, charAt(0) 문자열의 0번째를 선택해, toUpperCase()를 통해 대문자로 바꿔준다.  
5) 뒤이어나오는 slice(1)을 해줌으로써 인덱스 1부터 뒤에 문자열을 붙여준다.  
6) split(' ') 즉 분할해두었던 배열들을 join(' ')을 활용해 문자열로 결합시킨다.  

[공식 정리]
- **toLowerCase()** : 소문자로 변환, **toUpperCase()** : 대문자로 변환.  
- **split()** : 여러개의 문자열로 이루어진 배열로 분할  
- **join()** : 배열 -> 문자열로 결합  
- **map()** : callback 함수를 각각의 요소에 대해 한번씩 순서대로 불러 그 함수의 반환값으로 새로운 배열을 반환 ([참고](https://github.com/sihyun10/Programmers/wiki/Map()-%EB%A9%94%EC%84%9C%EB%93%9C-(%EC%83%88%EB%A1%9C%EC%9A%B4-%EB%B0%B0%EC%97%B4-%EB%B0%98%ED%99%98)))
- **charAt()** : 문자열에서 특정 인덱스에 위치하는 유니코드 단일문자를 반환 ([참고](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/charAt))  
- **slice()** : 어떤 배열의 begin 부터 end 까지(end 미포함)에 대한 얕은 복사본을 새로운 배열 객체로 반환 ([참고](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array/slice))
```js
const animals = ['ant', 'bison', 'camel', 'duck', 'elephant'];

console.log(animals.slice(2));
// Expected output: Array ["camel", "duck", "elephant"]
```

***

<다른분들의 풀이>

```js
function solution(s) {
    return s.split(" ").map(v => v.charAt(0).toUpperCase() + v.substring(1).toLowerCase()).join(" ");
}
```

<br>

```js
function solution(s) {
    var answer = s.split(" ");

    for(var i=0; i<answer.length; i++){
        answer[i] = answer[i].substring(0,1).toUpperCase() + answer[i].substring(1).toLowerCase();
    }

    return answer.join(" ");
}
```