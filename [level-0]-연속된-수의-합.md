* **문제 설명** 

연속된 세 개의 정수를 더해 12가 되는 경우는 3, 4, 5 입니다.  
두 정수 ```num``` 과 ```total``` 이 주어집니다.  
연속된 수 ```num``` 개를 더한 값이 ```total``` 이 될 때,   
정수 배열을 오름차순으로 담아 return 하도록 solution 함수를 완성해보세요.


* **제한 사항**  

![image](https://github.com/sihyun10/Programmers/assets/92582664/6c6770c5-cfc2-4a78-a721-add334dcb140)


![image](https://github.com/sihyun10/Programmers/assets/92582664/1a8db8fb-d6e9-4e74-935d-ef86bdcf8d09)

![image](https://github.com/sihyun10/Programmers/assets/92582664/e88ab454-ca72-4544-8b21-99ac34a26563)

-------------------------------------------
<내 풀이>

```js
function solution(num, total) {
    const first = Math.ceil(total / num) - Math.floor(num / 2);
    const end = Math.floor(total / num) + Math.floor(num / 2);

    let result = [];
    for(let i = first; i <= end; i++) {
        result.push(i);
    }

    return result;
}
```

<br>

[설명]  
연속된 수 ```num``` 개를 더한 값이 ```total```   
ex) num = 4, total = 14 => result = [2,3,4,5]  

1) 초기값을 구해야한다. ```Math.ceil(total / num)``` 즉  연속되는 숫자의 중간 값을 구해,  
```Math.floor(num / 2)``` 이 값을 빼면 초기값을 구할 수 있다.  
(근데 연속되는 숫자가 짝수개라면(num=4) 중간값이 딱 정해지진않는다.)  
ex) Math.ceil(total / num) = 4, Math.floor(num / 2) = 2    
**4-2= 2**  따라서 초기값이 2가 된다.  


2) 연속된 수의 끝값도 구할 수 있다. ```Math.floor(total / num)``` 위의 초기값과 다르게 소수점 버림으로 구하고,  
```Math.floor(num / 2)``` 이 값을 더해주면 끝값을 구할 수 있다.  
ex) Math.floor(total / num) = 3, Math.floor(num / 2) = 2  
**3 + 2 = 5**  따라서 끝값은 5가 된다.

3) 이제 연속된 수 중에 초기값과 끝값을 구했으니, 초기값부터 끝값까지 (2,3,4,5) 를 배열안에 넣어주고 return 하면 된다.  
for문을 이용해 초기값부터 끝값까지 반복하며 result=[] 배열에 push해준다.  

<br>

[공식 정리]  

- **Math.ceil()** : 소수점 올림
- **Math.floor()** : 소수점 버림  
- **Math.round()** : 소수점 반올림  

-----------------------------------------------------------
<다른분들의 풀이>
```js
function solution(num, total) {
    var min = Math.ceil(total/num - Math.floor(num/2));
    var max = Math.floor(total/num + Math.floor(num/2));

    return new Array(max-min+1).fill(0).map((el,i)=>{return i+min;});
}
```

<br>

```js
function solution(num, total) {
    const a = (2 * total / num + 1 - num) / 2
    return Array(num).fill().map((_, i) => i + a)
}
```