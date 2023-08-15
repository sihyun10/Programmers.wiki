### **문제 설명** 

1부터 6까지 숫자가 적힌 주사위가 네 개 있습니다. 네 주사위를 굴렸을 때 나온 숫자에 따라 다음과 같은 점수를 얻습니다.

- 네 주사위에서 나온 숫자가 모두 p로 같다면 1111 × p점을 얻습니다.
- 세 주사위에서 나온 숫자가 p로 같고 나머지 다른 주사위에서 나온 숫자가 q(p ≠ q)라면 (10 × p + q)2 점을 얻습니다.
- 주사위가 두 개씩 같은 값이 나오고, 나온 숫자를 각각 p, q(p ≠ q)라고 한다면 (p + q) × |p - q|점을 얻습니다.
- 어느 두 주사위에서 나온 숫자가 p로 같고 나머지 두 주사위에서 나온 숫자가 각각 p와 다른 q, r(q ≠ r)이라면 q × r점을 얻습니다.
- 네 주사위에 적힌 숫자가 모두 다르다면 나온 숫자 중 가장 작은 숫자 만큼의 점수를 얻습니다.  

네 주사위를 굴렸을 때 나온 숫자가 정수 매개변수 ```a```, ```b```, ```c```, ```d```로 주어질 때, 얻는 점수를 return 하는 solution 함수를 작성해 주세요.  

<br>

### **제한사항**   

- ```a```, ```b```, ```c```, ```d```는 1 이상 6 이하의 정수입니다.  

<br>

![image](https://github.com/sihyun10/Programmers/assets/92582664/016034b1-b275-42f9-bba1-ba3c838a7651)


![image](https://github.com/sihyun10/Programmers/assets/92582664/8109137d-bc71-4a9a-9ab4-f91b53946cc6)

***
<내 풀이>
```js
function solution(a, b, c, d) {
    const array = [a, b, c, d];
    const remove = Array.from(new Set(array));
    const duplication = [...new Set(array.filter((item, index) => array.indexOf(item) !== index))];

    if (remove.length === 1) {
        return 1111 * a;
    } else if (remove.length === 4) {
        return Math.min(a,b,c,d);
    } else if (remove.length === 2) {
        if(duplication.length === 2) {
            const p = duplication[0];
            const q = duplication[1];
            return ((p+q) * Math.abs(p-q));
        } else if (duplication.length === 1) {
            const p = duplication[0];
            const q = remove.filter((element) => element !== duplication[0]);
            return ((10 * p + q[0]) ** 2);
        }
    } else if (remove.length === 3) {
        const arr = array.filter((element) => element !== duplication[0]);
        return arr[0] * arr[1];
    }
}
```

<br>

[설명]  

4개의 주사위. a,b,c,d 값이 주어짐  
모두 p로 같다면 1111 X p 점   
3개 p, 나머지 q이면 (10 X p + q)^2 점  
2개 p, 2개 q이면 (p+q) X |p-q| 점  
2개 p, q, r 이면 q X r 점  
모두 다르다면 가장 작은 숫자 출력  

1) 일단 const array = [a,b,c,d]; 즉 a,b,c,d값을 배열 값으로 지정해둔다.  
2) set객체는 중복되지 않는 값을 가진다. 따라서 a,b,c,d의 중복값을 제거한 값을 담은 변수로 remove를 선언해준다.  
3) remove를 선언해줌으로써 5가지 경우를 따질 수 있게 되었다!  
 - remove.length === 1 (모두 p로 같은 경우) : 모두 같은 값이기 때문에 ```1111 * a;``` 로 return 해줌.  
 - remove.length === 4 (모두 다른 경우) : 가장 작은 값을 출력해야하므로 ```Math.min(a,b,c,d)```해줌.
4) 위의 두가지 경우는 구하기 쉽다. 이제 remove.length === 2일때와 3일때가 문제였다.  
5) 일단 remove.length === 2인 경우를 구하자. 2인 경우는 ```3개 p, 나머지 q```인 상황. ```2개 p, 2개 q```인 상황이 있다.   
위의 2가지 경우를 구분하기 위해서 ```duplication```이라는 변수를 선언해주었다.  
duplication 변수는 Set 객체를 사용해, 중복된 값만 찾아내었다.  
```js
const array = [4,1,4,4];
const duplication = [...new Set(array.filter((item, index) => array.indexOf(item) !== index))];  
 
console.log(duplication); // [4]
``` 

- **duplication.length === 2** (```2개 p, 2개 q```인 상황) : duplication의 값 각각을 p,q로 선언 후, ```(p+q) X |p-q|```를 구해준다. 절대값은 Math.abs()를 사용해, 절대값 처리를 해주었다.  
- **duplication.length === 1** (```3개 p, 나머지 q```인 상황) : p의 값은 duplication[0]으로 선언하고, q값은 이 p값을 remove원소에서 제거하면 된다.
```js
const q = remove.filter((element) => element !== duplication[0]);
```
이렇게 p,q값을 구한뒤, ```(10 X p + q)^2``` 값을 구해준다. 

6) 마지막으로 remove.length === 3인 경우를 구해보자. (```2개 p, 나머지 q, r``` 인 상황)
- 위에서 사용했던 duplication을 이용해, 현재 duplication값은 p값만 출력되어있을것이므로, 그 값만 array에서 제거해주면 q,r값이 출력된다. 따라서 q,r값이 출력되었으므로, 그 값을 서로 곱해주면 된다.

<br>

[공식 정리]  
- Array.from() : 유사배열객체나 반복가능한객체를 얕은 복사하여 새로운 배열 객체를 만들어준다.  
 +) 유사배열객체(array-like object) : length 속성과 index element를 가지는 객체  
  반복가능객체(iterable object) : 배열을 일반화한 객체 ex) Map, Set
- Math.abs() : 음수, 양수든 절대값으로 처리  
- ** : 거듭제곱 (또는 Math.pow()를 쓸 수 있다)
```js
console.log(3**4) = 3^4 = 81
Math.pow(3,4) = 81
```
- 배열에서 특정값 삭제하기  
```js
let arr = ['a', 'b', 'b', 'c'];

// 원소 'b' 삭제
let filtered = arr.filter((element) => element !== 'b');

document.writeln(filtered); // ['a', 'c']
```
filter()함수는 특정 조건에 부합하는 값만 모아 새로운 배열을 만들어 return 한다.   
따라서 배열에서 'b' 원소값을 모두 삭제하고 싶기에 'b'값이 아닌 경우에만 해당 원소들을 가지고 새로운 배열로 반환하였다.  

***
<다른분들의 풀이>
```js
function solution(a, b, c, d) {
    if (a === b && a === c && a === d) return 1111 * a

    if (a === b && a === c) return (10 * a + d) ** 2
    if (a === b && a === d) return (10 * a + c) ** 2
    if (a === c && a === d) return (10 * a + b) ** 2
    if (b === c && b === d) return (10 * b + a) ** 2

    if (a === b && c === d) return (a + c) * Math.abs(a - c)
    if (a === c && b === d) return (a + b) * Math.abs(a - b)
    if (a === d && b === c) return (a + b) * Math.abs(a - b)

    if (a === b) return c * d
    if (a === c) return b * d
    if (a === d) return b * c
    if (b === c) return a * d
    if (b === d) return a * c
    if (c === d) return a * b

    return Math.min(a, b, c, d)
}
```