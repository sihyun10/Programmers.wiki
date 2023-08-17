### **문제 설명** 

"명예의 전당"이라는 TV 프로그램에서는 매일 1명의 가수가 노래를 부르고, 시청자들의 문자 투표수로 가수에게 점수를 부여합니다. 매일 출연한 가수의 점수가 지금까지 출연 가수들의 점수 중 상위 k번째 이내이면 해당 가수의 점수를 명예의 전당이라는 목록에 올려 기념합니다. 즉 프로그램 시작 이후 초기에 k일까지는 모든 출연 가수의 점수가 명예의 전당에 오르게 됩니다. k일 다음부터는 출연 가수의 점수가 기존의 명예의 전당 목록의 k번째 순위의 가수 점수보다 더 높으면, 출연 가수의 점수가 명예의 전당에 오르게 되고 기존의 k번째 순위의 점수는 명예의 전당에서 내려오게 됩니다.

이 프로그램에서는 매일 "명예의 전당"의 최하위 점수를 발표합니다. 예를 들어, k = 3이고, 7일 동안 진행된 가수의 점수가 [10, 100, 20, 150, 1, 100, 200]이라면, 명예의 전당에서 발표된 점수는 아래의 그림과 같이 [10, 10, 10, 20, 20, 100, 100]입니다.

<br>

![image](https://github.com/sihyun10/Programmers/assets/92582664/a67a73c9-2bbf-4417-ba4a-f494abfd1c46)

명예의 전당 목록의 점수의 개수 ```k```, 1일부터 마지막 날까지 출연한 가수들의 점수인 ```score```가 주어졌을 때,  
매일 발표된 명예의 전당의 최하위 점수를 return하는 solution 함수를 완성해주세요.


### **제한사항**
- 3 ≤ k ≤ 100
- 7 ≤ score의 길이 ≤ 1,000
- 0 ≤ score[i] ≤ 2,000

<br>

![image](https://github.com/sihyun10/Programmers/assets/92582664/9ee32f3e-6c2b-46f2-81d2-56e92537ea11)

***
**<내 풀이>**
```js
function solution(k, score) {
    let target = []; // 비교할 대상을 넣는 배열
    let result = []; // 결과발표 점수 담는 배열
    
    for(let i = 0; i < score.length; i++) {
        target.push(score[i]);
        
        if(target.length <= k) {
            result.push(Math.min(...target));
        } else if(target.length > k) {
            if(Math.min(...target) < score[i]) {
                target.sort((a,b) => a-b);
                target.shift(); // 가장작은값 삭제
            } else {
                target.pop(); // target에 넣은 score[i]값 삭제
            }
            result.push(Math.min(...target));
        }
    }
    return result;
}
```

<br>

**[설명]**   

k개수만큼 명예의 전당 목록이 생성되고,  
k일 다음부터는 전당 목록에 있는 가장 낮은 점수보다 크면 그 점수는 탈락하고, 전당에 점수가 올라가게 된다.  

1) 일단 빈 배열을 2개를 생성해주어야한다. ```let target = []``` 전당 목록에서 가장 낮은 점수를 출력할 수 있도록 비교할 대상을 넣는 배열과 ```let result = []``` 비교한 다음 결과발표 점수를 담는 배열을 생성해준다.  
2) 주어진 ```score```데이터의 길이만큼 반복하며, 순차적으로 target 배열에 score 점수를 push해준다.  
3) target에 들어간 길이가 k일 보다 작거나 같으면 result 배열에 가장 최소값을 push해준다. 하지만 target에 들어간 길이가 k일 보다 크면 조건이 또 붙게 된다.  

3-1) ```target.length > k```일때, 명예의 전당 목록에 있는 최소값과 현재 score[i] 값을 비교해야한다.  
 
3-2) ```명예의 전당 목록에 있는 최소값 < 현재 score[i]``` 라면  
target에 있는 값 중 최소값을 삭제해야한다.  
(그럼 현재 scroe[i]값은 target 배열에 잘 들어가져있다)  
```js
if(Math.min(...target) < score[i]) {
  target.sort((a,b) => a-b);
  target.shift();
}
```
3-3) ```명예의 전당 목록에 있는 최소값 > 현재 score[i]``` 라면  
target에 push했던 현재 score[i]값을 삭제해야한다.   
(현재 score[i]값이 target 배열 마지막에 추가되었으므로 배열의 맨 끝에 값을 제거해주는 .pop()을 사용하였다)
```js
else {
  target.pop();
}
```

따라서 마지막으로 위와같이 target 배열 중 최소값을 result 배열에 push 해준다.  

4) result 배열을 반환한다.

<br>

**[공식 정리]**  

- Math.min() 함수 : 주어진 숫자들 중 가장 작은 값을 반환
- 배열의 정렬 (오름차순, 내림차순)
```js
.sort((a,b) => a - b); // 오름차순
.sort((a,b) => b - a); // 내림차순
```
- .shift() : 배열의 맨 앞에 값을 제거
- .pop() : 배열의 맨 끝에 값을 제거

***
**<다른분들의 풀이>**  
```js
function solution(k, score) {
    const stack = []
    return score.reduce((a,c) => {
        if(stack.length < k) {
            stack.push(c)
            stack.sort((a,b) => a - b)
        }
        else {
            stack.push(c)
            stack.sort((a,b) => a - b)
            stack.shift()
        }
        a.push(stack[0])
        return a
    },[])
}
```

<br>

```js
// 1. score를 돌면서 length(k)가 이하인 녀석들의 최하위 점수를 만들어 배열에 리턴하면 된다.
// 2. 단, score는 이전에 돌면서 만들었던 배열 k 갯수에 새로들어오는 score를 추가해서 k개로 다시 만들어야 한다.

function solution(k, score) {
    var answer = [];

    return score.reduce((acc, cur) => {
        answer.push(cur);
        answer = answer.sort((a, b) => b - a).slice(0, k);
        return [...acc, Math.min(...answer)];
    }, []);
}
```

<br>

```js
function solution(k, score) {
    var answer = [];
    let temp = [];
    for(let i = 0; i < score.length; i++) {
        temp.push(score[i]);
        temp.sort((a,b) => b-a)

        if(temp.length < k) {
            answer.push(temp[temp.length-1])
        } else {
            answer.push(temp[k-1])
        }
    }
    return answer;
}
```

<br>

- forEach 사용
```js
function solution(k, score) {
    var temp = [];
    let answer = [];

    score.forEach(el => {
        temp.push(el);
        temp.sort((a, b) => b - a);
        if(k < temp.length)
            answer.push(temp[k - 1]);
        else
            answer.push(temp[temp.length - 1]);
    })
    return answer;
}
```