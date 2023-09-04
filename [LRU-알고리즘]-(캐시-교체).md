> ### 들어가기에 앞서..

LRU 알고리즘은 Least Recently Used의 약자로 가장 최근에 사용하지 않은 것.  
캐시에서 작업을 제거할때, 가장 오랫동안 사용하지 않은 것을 제거하는 알고리즘이다.


ex) 캐시의 사이즈가 5이고, 작업이 **2 3 1 6 7** 순으로 저장되어있다면,  
(맨 앞이 가장 최근에 쓰인 작업, 맨 뒤는 가장 오랫동안 쓰이지 않은 작업)

#### 1) Cache Miss : 해야할 작업이 캐시에 없는 상태.   
새로운 작업인 **5**번 작업을 CPU가 사용한다면 Cache Miss가 되고, 모든 작업이 뒤로 밀리고 5번 작업이 캐시의 맨앞에 위치함.  
즉 2 3 1 6 7 -> **5 2 3 1 6** 으로 된다. (맨 뒤의 7번 작업은 캐시에서 삭제된다)  

따라서 Cache Miss 구현?  
- 마지막 요소 삭제 (pop)
- Cache Arr의 첫 번째 요소에 값 추가 (unshift)

#### 2) Cache Hit : 해야할 작업이 캐시에 있는 상태.  
3번 작업을 CPU가 사용한다면 Cache Hit가 되고, 3번이 맨 앞으로 위치하게 된다.  
즉 5 2 3 1 6 -> **3 5 2 1 6** 으로 된다.

Cache Hit 구현?
- 해당 작업과 일치하는 캐시 위치를 찾음 (indexOf)
- 그 위치의 값 제거 (slice)
- Cache Arr의 첫 번째 요소에 값 추가 (unshift)
------------------------------------------------------

### LRU 알고리즘을 활용한 문제
- [[level 2] 캐시](https://github.com/sihyun10/Programmers/commit/5e70b5bf30e6f8c475c475832a1857cd3a8927ca)  

![image](https://github.com/sihyun10/Programmers/assets/92582664/a3577601-86c9-4686-af58-5536cae7ea75)
![image](https://github.com/sihyun10/Programmers/assets/92582664/f24dfb91-b061-43a6-981f-f0301fc36be0)

<내 풀이>
```js
function solution(cacheSize, cities) {
    cities = cities.map(city => city.toLowerCase()); // 모두 소문자로 변환
    
    let time = 0;
    const cache = [];
    
    if (cacheSize === 0) {
        return 5 * cities.length;
    } else {
        for (let i = 0; i < cities.length; i++) {
            const city = cities[i];

            if (cache.includes(city) === true) {
                const index = cache.indexOf(city);
                cache.splice(index, 1);
                time += 1;
            } else {
                if (cache.length >= cacheSize) {
                    cache.shift();
                }
                time += 5;
            }
            cache.push(city);
        }
    }
    return time;
}
```

[설명]
1) 도시이름(cities) 대소문자 구분없이 작성되어있어서 소문자로 다 통일
2) 캐시크기(cacheSize)가 0인 경우, ```cache miss```이기에 5 * cities.length; 를 해준다.
3) 다음으로 캐시크기가 0이상인 경우를 따져보자.

그전에 cache hit와 cache miss의 구현방법에 대해 정의하자.  
```cache hit```는 캐시에 있는 위치를 찾아야하므로 indexOf를 활용해, 해당하는 위치를 찾고 그 값을 제거 후, 값을 push해준다.  
```cache miss```는 맨 마지막값이 삭제되고, push되어야하므로 맨 마지막값을 삭제해준다.  
(현재 내가 구현한 방법으로는 const cache = [];라는 배열에 순차적으로 집어넣었으므로, 맨 앞에 값이 마지막값이 된다.   
따라서 shift()를 이용해, 배열의 맨 앞의 값을 제거해준다)

4) 미리 선언해둔 cache = [] 배열에 cities[i]가 포함되면 ```cache hit```에 해당됨으로, cache hit 구현방법을 활용한다. 또한 실행시간을 마지막에 반환해야하므로 실행할때마다 time에 1을 더해준다.
5) cache 배열에 cities[i]가 포함되지 않으면, ```cache miss```에 해당됨으로, cache miss 구현방법을 활용한다. 실행할때마다 time에 5를 더해준다.
6) 마지막으로 총 구한 time을 반환한다.

<br>

[공식정리]
- .toLowerCase() : 소문자 변환
- .indexOf() : 호출한 [String](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String) 객체에서 주어진 값과 일치하는 첫 번째 인덱스를 반환합니다.
- .splice() : 배열의 기존 요소를 삭제 또는 교체하거나 새 요소를 추가하여 배열의 내용을 변경
```js
// 예제
const months = ['Jan', 'March', 'April', 'June'];
months.splice(1,1);
console.log(months); // ['Jan', 'April', 'June']
```
- .shift() : 배열의 맨 앞에 값을 제거 [(참고)](https://github.com/sihyun10/Programmers/wiki/%EB%B0%B0%EC%97%B4-%EA%B0%92-%EC%B6%94%EA%B0%80,-%EC%A0%9C%EA%B1%B0-(push(),-pop(),-unshift(),-shift()))
-------------------------

<다른 분들의 풀이>
- 큐를 활용한 방법
```js
function solution(cacheSize, cities) {
    const MISS = 5, HIT = 1;

    if (cacheSize === 0) return MISS * cities.length;

    let answer = 0,
        cache = [];

    cities.forEach(city => {
        city = city.toUpperCase();

        let idx = cache.indexOf(city);

        if (idx > -1) {
            cache.splice(idx, 1);
            answer += HIT;
        } else {
            if (cache.length >= cacheSize) cache.shift();
            answer += MISS;
        }

        cache.push(city);
    });

    return answer;
}
```