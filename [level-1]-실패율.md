* **문제 설명**  

![image](https://github.com/sihyun10/Programmers/assets/92582664/3041b386-3f07-4478-b0e4-7dedb269a55c)  

슈퍼 게임 개발자 오렐리는 큰 고민에 빠졌다. 그녀가 만든 프랜즈 오천성이 대성공을 거뒀지만, 요즘 신규 사용자의 수가 급감한 것이다. 원인은 신규 사용자와 기존 사용자 사이에 스테이지 차이가 너무 큰 것이 문제였다.

이 문제를 어떻게 할까 고민 한 그녀는 동적으로 게임 시간을 늘려서 난이도를 조절하기로 했다. 역시 슈퍼 개발자라 대부분의 로직은 쉽게 구현했지만, 실패율을 구하는 부분에서 위기에 빠지고 말았다. 오렐리를 위해 실패율을 구하는 코드를 완성하라.

실패율은 다음과 같이 정의한다.  
**스테이지에 도달했으나 아직 클리어하지 못한 플레이어의 수 / 스테이지에 도달한 플레이어 수**  
전체 스테이지의 개수 N, 게임을 이용하는 사용자가 현재 멈춰있는 스테이지의 번호가 담긴 배열 stages가 매개변수로 주어질 때, 실패율이 높은 스테이지부터 내림차순으로 스테이지의 번호가 담겨있는 배열을 return 하도록 solution 함수를 완성하라.

<br>

* **제한 조건**  

![image](https://github.com/sihyun10/Programmers/assets/92582664/3ffe3449-c278-4c8d-8ca2-32d9ff0acba5)  

<br>

![image](https://github.com/sihyun10/Programmers/assets/92582664/8ae4ad1e-9842-437f-8144-2321ec66fbdd)

<br>

![image](https://github.com/sihyun10/Programmers/assets/92582664/df7bc668-556d-42c7-8e32-9cd65e6b67e2)

***

<내 풀이>
```js
function solution(N, stages) {
    let result = [];

    for(let i = 1; i <= N; i++){
        let unreach = stages.filter((x) => x === i).length;
        let reach = stages.filter((x) => x >= i).length;
        result.push([i, unreach / reach]);
    }

    result.sort((a,b) => b[1] - a[1]);
    return result.map((idx) => idx[0]);
}
``` 


[설명]   
실패율 = 스테이지에 도달했으나 아직 클리어하지 못한 플레이어의 수 / 스테이지에 도달한 플레이어 수  

1) 실패율을 구하기 위해 'unreach(스테이지에 도달했으나 아직 클리어하지 못한 플레이어의 수)', 'reach(스테이지에 도달한 플레이어 수)' 변수 생성.  
2) unreach값은 filter()를 이용해, 만약 1번 스테이지에서 아직 클리어하지 못한 플레이어의 수는 1 자기자신에 해당하기때문에, stages.filter((x) => x === i).length;를 지정.  
3) reach값은 도달한 플레이어 수이기때문에 stages.filter((x) => x >= i).length;를 지정.
4) result 빈배열을 생성 후, [[1, 1번 스테이지의 실패율], [2, ..], [3, ..] ...] 이와같은 형식으로 1번 스테이지의 실패율, 2번 스테이지의 실패율 등을 result 빈배열에 push.  
5) 2차원배열 정렬 방식을 활용해, 'unreach/reach' = '실패율'을 기준으로 내림차순.  
6) 내림차순 정렬된 상태에서 map()메서드를 사용해 [0]번째 인덱스값을 반환하면 실패율이 높은 순서대로 각 스테이지 번호를 반환.   

<br>

[공식 정리]
- **filter()** : 주어진 함수의 테스트를 통과하는 모든 요소를 모아 새로운 배열로 반환 ([참고](https://github.com/sihyun10/Programmers/wiki/%EB%B0%B0%EC%97%B4%EC%97%90%EC%84%9C-%EC%A1%B0%EA%B1%B4%EC%97%90-%EB%A7%9E%EB%8A%94-%ED%8A%B9%EC%A0%95%EA%B0%92-%EC%B0%BE%EA%B8%B0-(find(),-filter())))
- **2차원배열 정렬** : ([참고](https://github.com/sihyun10/Programmers/wiki/%EB%B0%B0%EC%97%B4(1,2%EC%B0%A8%EC%9B%90)-%EC%A0%95%EB%A0%AC-sort()-(%EC%98%A4%EB%A6%84%EC%B0%A8%EC%88%9C,-%EB%82%B4%EB%A6%BC%EC%B0%A8%EC%88%9C)))  
- **map()** : callback 함수를 각각의 요소에 대해 한번씩 순서대로 불러 그 함수의 반환값으로 새로운 배열을 반환 ([참고](https://github.com/sihyun10/Programmers/wiki/Map()-%EB%A9%94%EC%84%9C%EB%93%9C-(%EC%83%88%EB%A1%9C%EC%9A%B4-%EB%B0%B0%EC%97%B4-%EB%B0%98%ED%99%98)))