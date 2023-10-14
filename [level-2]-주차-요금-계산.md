### 문제 설명    

주차장의 요금표와 차량이 들어오고(입차) 나간(출차) 기록이 주어졌을 때, 차량별로 주차 요금을 계산하려고 합니다.  
아래는 하나의 예시를 나타냅니다.

- 요금표  

|기본 시간(분)|기본 요금(원)|단위 시간(분)|단위 요금(원)|
|------|---|---|----|
|180|5000|10|600|  

- 입/출차 기록   

|시각(시:분)|차량 번호|내역|
|------|---|---|
|05:34|5961|입차|
|06:00|0000|입차|
|06:34|0000|출차|
|07:59|5961|출차|
|07:59|0148|입차|
|18:59|0000|입차|  
|19:09|0148|출차|
|22:59|5961|입차|
|23:00|5961|출차|  

- 자동차별 주차 요금  

|차량 번호|누적 주차 시간(분)|주차 요금(원)|
|------|---|---|
|0000|34 + 300 = 334|5000 + ⌈(334 - 180) / 10⌉ x 600 = 14600|
|0148|670|5000 +⌈(670 - 180) / 10⌉x 600 = 34400|
|5961|145 + 1 = 146|5000|

- 어떤 차량이 입차된 후에 출차된 내역이 없다면, 23:59에 출차된 것으로 간주합니다.    
    - ```0000```번 차량은 18:59에 입차된 이후, 출차된 내역이 없습니다. 따라서, 23:59에 출차된 것으로 간주합니다.  

- 00:00부터 23:59까지의 입/출차 내역을 바탕으로 차량별 누적 주차 시간을 계산하여 요금을 일괄로 정산합니다.   
- 누적 주차 시간이 ```기본 시간```이하라면, ```기본 요금```을 청구합니다.   
- 누적 주차 시간이 ```기본 시간```을 초과하면, ```기본 요금```에 더해서, 초과한 시간에 대해서 ```단위 시간``` 마다 ```단위 요금```을 청구합니다.  
    - 초과한 시간이 ```단위 시간```으로 나누어 떨어지지 않으면, ```올림```합니다.
    - ```⌈```a```⌉``` : a보다 작지 않은 최소의 정수를 의미합니다. 즉, ```올림```을 의미합니다.    

주차 요금을 나타내는 정수 배열 ```fees```, 자동차의 입/출차 내역을 나타내는 문자열 배열 ```records```가 매개변수로 주어집니다.   
**차량 번호가 작은 자동차부터** 청구할 주차 요금을 차례대로 정수 배열에 담아서 return 하도록 solution 함수를 완성해주세요.   

### 제한 사항    

- ```fees```의 길이 = 4   

    - fees[0] = ```기본 시간(분)```
    - 1 ≤ fees[0] ≤ 1,439
    - fees[1] = ```기본 요금(원)```
    - 0 ≤ fees[1] ≤ 100,000
    - fees[2] = ```단위 시간(분)```
    - 1 ≤ fees[2] ≤ 1,439
    - fees[3] = ```단위 요금(원)```
    - 1 ≤ fees[3] ≤ 10,000   

- 1 ≤ ```records```의 길이 ≤ 1,000  

    - records의 각 원소는 "시각 차량번호 내역" 형식의 문자열입니다.
    - 시각, 차량번호, 내역은 하나의 공백으로 구분되어 있습니다.
    - 시각은 차량이 입차되거나 출차된 시각을 나타내며, HH:MM 형식의 길이 5인 문자열입니다.
        - HH:MM은 00:00부터 23:59까지 주어집니다.
        - 잘못된 시각("25:22", "09:65" 등)은 입력으로 주어지지 않습니다.
    - 차량번호는 자동차를 구분하기 위한, `0'~'9'로 구성된 길이 4인 문자열입니다.
    - 내역은 길이 2 또는 3인 문자열로, IN 또는 OUT입니다. IN은 입차를, OUT은 출차를 의미합니다.
    - records의 원소들은 시각을 기준으로 오름차순으로 정렬되어 주어집니다.
    - records는 하루 동안의 입/출차된 기록만 담고 있으며, 입차된 차량이 다음날 출차되는 경우는 입력으로 주어지지 않습니다.
    - 같은 시각에, 같은 차량번호의 내역이 2번 이상 나타내지 않습니다.
    - 마지막 시각(23:59)에 입차되는 경우는 입력으로 주어지지 않습니다.
    - 아래의 예를 포함하여, 잘못된 입력은 주어지지 않습니다.
        - 주차장에 없는 차량이 출차되는 경우
        - 주차장에 이미 있는 차량(차량번호가 같은 차량)이 다시 입차되는 경우  

### 입출력 예    

|fees|records|result|
|------|---|---|
|[180, 5000, 10, 600]|["05:34 5961 IN", "06:00 0000 IN", "06:34 0000 OUT", "07:59 5961 OUT", "07:59 0148 IN", "18:59 0000 IN", "19:09 0148 OUT", "22:59 5961 IN", "23:00 5961 OUT"]|[14600, 34400, 5000]|
|[120, 0, 60, 591]|["16:00 3961 IN","16:00 0202 IN","18:00 3961 OUT","18:00 0202 OUT","23:58 3961 IN"]|[0, 591]|
|[1, 461, 1, 10]|["00:00 1234 IN"]|[14841]|  

### 입출력 예 설명   

<입출력 예 #2>   
- 자동차별 주차 요금  

|차량 번호|누적 주차 시간(분)|주차 요금(원)|
|------|---|---|
|0202|120|0|
|3961|120 + 1 = 121|0 +⌈(121 - 120) / 60⌉x 591 = 591|  

```3961```번 차량은 2번째 입차된 후에는 출차된 내역이 없으므로, 23:59에 출차되었다고 간주합니다.   

<입출력 예 #3>   
- 자동차별 주차 요금  

|차량 번호|누적 주차 시간(분)|주차 요금(원)|
|------|---|---|
|1234|1439|461 +⌈(1439 - 1) / 1⌉x 10 = 14841|  

```1234```번 차량은 출차 내역이 없으므로, 23:59에 출차되었다고 간주합니다.

--------------------------------

<전체 코드>
```js
function solution(fees, records) {
    const parkedCars = new Map(); // 주차중인 차량
    const totalParkingTime = new Map(); // 차량별 주차시간

    for (const record of records) {
        const [time, number, status] = record.split(' ');
        const [hour, minute] = time.split(':');
        const currentTime = (Number(hour) * 60) + Number(minute);

        if (status === 'IN') {
            parkedCars.set(number, currentTime); // 차량번호와 현재시간 저장
        } else if (status === 'OUT') {
            if (!totalParkingTime.has(number)) {
                totalParkingTime.set(number, 0);
            }

            const parkedIn = parkedCars.get(number);
            const parkedTime = currentTime - parkedIn; // 주차해둔 시간 (입차 ~ 출차)
            parkedCars.delete(number);
            totalParkingTime.set(number, totalParkingTime.get(number) + parkedTime);
        }
    }
    
    // 차량이 입차된 후에 출차된 내역이 없을때 (=> 23:59에 출차된것으로 간주함)
    for (const [number, parkedIn] of parkedCars) {
        if (!totalParkingTime.has(number)) {
            totalParkingTime.set(number, 0);
        }
        // 23:59를 분으로 바꾸면 1439분
        const parkedTime = 1439 - parkedIn;
        totalParkingTime.set(number, totalParkingTime.get(number) + parkedTime);
    }
    
    // 차량 번호가 작은 자동차부터 정렬
    const sortedSmallCarNumbers = [...totalParkingTime.keys()].sort((a, b) => a - b);
    
    // 주차요금 계산하는 함수
    // fees[0] : 기본시간(분), fees[1] : 기본요금(원), fees[2] : 단위시간(분), fees[3] : 단위요금(원)
    const calculateParkingFee = (totaltime) => {
        if (totaltime <= fees[0]) {
            return fees[1];
        } else {
            return fees[1] + (Math.ceil((totaltime - fees[0]) / fees[2]) * fees[3]);
        }
    }

    // 각 차량 번호에 따라 최종 주차 요금 계산
    return sortedSmallCarNumbers.map(number => calculateParkingFee(totalParkingTime.get(number)));
}
```

<br>

<내 풀이>  

1) '주차중인 차량 정보'를 담을 수 있는 parkedCars 와 '차량별 주차시간'을 담을 수 있는 totalParkingTime 맵을 생성
```js
    const parkedCars = new Map(); // 주차중인 차량
    const totalParkingTime = new Map(); // 차량별 주차시간
```

2) records 배열을 split 해서 '시각', '차량번호', '내역'을 구한다.  
시각을 분으로 바꿔야하는데, 예를들어 12:29 시간을 분으로 바꾸면 12*60 + 29 를 해주면 된다.  
따라서 현재 시간 currentTime 변수를 생성해 분으로 계산해준다.
```js
    for (const record of records) {
        const [time, number, status] = record.split(' ');
        const [hour, minute] = time.split(':');
        const currentTime = (Number(hour) * 60) + Number(minute);
```

3) 위에서 split한 '내역' 부분에서 입차, 출차경우를 따져봐야한다.   
차량이 입차한 경우(IN)에는 parkedCars 맵에 차량번호와 현재시간(입차)을 저장한다.  
차량이 출차한 경우(OUT)에는 parkedCars 맵에서 입차한 시간을 가져온다. 그 다음 주차해둔 시간(입차~출차)을 계산해준다.  
그 다음 이제 이 차량번호는 출차되었기에 parkedCars맵에서 삭제시킨다.  
totalParkingTime 맵에 출차한 차량에 대한 주차시간을 저장시킨다.  

```js
        if (status === 'IN') {
            parkedCars.set(number, currentTime); // 차량번호와 현재시간 저장
        } else if (status === 'OUT') {
            if (!totalParkingTime.has(number)) {
                totalParkingTime.set(number, 0);
            }

            const parkedIn = parkedCars.get(number);
            const parkedTime = currentTime - parkedIn; // 주차해둔 시간 (입차 ~ 출차)
            parkedCars.delete(number);
            totalParkingTime.set(number, totalParkingTime.get(number) + parkedTime);
        }
```

4) 차량이 입차가 되었는데, 출차된 내역이 없을때는 23:59에 출차된것으로 간주한다고 하였습니다.  
이 경우에 대비하여, 계산해주는 과정입니다.  
출차된 내역이 없다는건 아직 parkedCars맵에 존재한다는 것! 따라서 parkedCars 맵에서 입차시간을 가져와 누적 주차시간을 계산해주어야한다.  
누적 주차시간은 23:59 시간을 분으로 바꾼 1439분에서 입차시간을 빼주어 totalParkingTime 맵에 차량번호와 주차시간을 저장해준다.

```js
    // 차량이 입차된 후에 출차된 내역이 없을때 (=> 23:59에 출차된것으로 간주함)
    for (const [number, parkedIn] of parkedCars) {
        if (!totalParkingTime.has(number)) {
            totalParkingTime.set(number, 0);
        }
        // 23:59를 분으로 바꾸면 1439분
        const parkedTime = 1439 - parkedIn;
        totalParkingTime.set(number, totalParkingTime.get(number) + parkedTime);
    }
```

5) 차량번호가 작은 자동차 순서대로 결과를 반환하기 위해 오름차순정렬하는 함수를 정의해주고,  
최종 누적 주차시간을 통해 주차요금을 계산해주는 함수를 정의해주었습니다.  

```js
    // 차량 번호가 작은 자동차부터 정렬
    const sortedSmallCarNumbers = [...totalParkingTime.keys()].sort((a, b) => a - b);

    // 주차요금 계산하는 함수
    // fees[0] : 기본시간(분), fees[1] : 기본요금(원), fees[2] : 단위시간(분), fees[3] : 단위요금(원)
    const calculateParkingFee = (totaltime) => {
        if (totaltime <= fees[0]) {
            return fees[1];
        } else {
            return fees[1] + (Math.ceil((totaltime - fees[0]) / fees[2]) * fees[3]);
        }
    }
```
<문제 요구사항>  
누적 주차 시간이 기본 시간이하라면, 기본 요금을 청구합니다.   
누적 주차 시간이 기본 시간을 초과하면, 기본 요금에 더해서, 초과한 시간에 대해서 단위 시간 마다 단위 요금을 청구합니다.  

초과한 시간이 단위 시간으로 나누어 떨어지지 않으면, ```올림(Math.ceil)```합니다.   
⌈a⌉ : a보다 작지 않은 최소의 정수를 의미합니다. 즉, 올림을 의미합니다.  

<br>

6) 최종적으로 각 차량 번호에 따라 정렬함수와 주차요금 계산함수를 이용해, 주차 요금을 계산해 주면 된다.
```js
    // 각 차량 번호에 따라 최종 주차 요금 계산
    return sortedSmallCarNumbers.map(number => calculateParkingFee(totalParkingTime.get(number)));
```

<br>

[사용된 문법]  
- [Map() 메서드](https://github.com/sihyun10/Programmers/wiki/Map()-%EB%A9%94%EC%84%9C%EB%93%9C-(%EC%83%88%EB%A1%9C%EC%9A%B4-%EB%B0%B0%EC%97%B4-%EB%B0%98%ED%99%98))
-----------------------

<다른분들의 풀이>  
```js
function solution(fees, records) {
    const parkingTime = {};
    records.forEach(r => {
        let [time, id, type] = r.split(' ');
        let [h, m] = time.split(':');
        time = (h * 1) * 60 + (m * 1);
        if (!parkingTime[id]) parkingTime[id] = 0;
        if (type === 'IN') parkingTime[id] += (1439 - time);
        if (type === 'OUT') parkingTime[id] -= (1439 - time);
    });
    const answer = [];
    for (let [car, time] of Object.entries(parkingTime)) {
        if (time <= fees[0]) time = fees[1];
        else time = Math.ceil((time - fees[0]) / fees[2]) * fees[3] + fees[1]
        answer.push([car, time]);
    }
    return answer.sort((a, b) => a[0] - b[0]).map(v => v[1]);
}
// 차량번호 오름차순으로 청구요금 담아 배열로 리턴

// 청구요금 구하기
// 기본요금 fee[1] + ( 주차시간 - 기본시간fee[0] ) / fee[2] * fee[3] 

// 기본시간이내 : 기본요금 
// 출차 시간 max = 23:59
// 분 단위는 올림

// 주차시간 구하기 
// records.forEach(r => r.split(' ')

// log 객체에 {차번호: 시간} 저장
// IN 이면 + (24시간(분) - 입차시간)
// OUT이면 -(1430 - 출차시간)
// 24시간 = 1440분

// ex) 05:34 (05 * 60) + 34 = 334
```

<br>

```js
function solution(fees, records) {
    const cars = {};
    records.forEach(r => {
        const [time, carNum, action] = r.split(' ');
        if(!(carNum in cars)){
            cars[carNum] = {time: 0, in: []}
        }
        if(action === 'IN'){
            const [m, s] = time.split(':');
            cars[carNum].in = [+m * 60 + +s];
        }
        else {
            const [m, s] = time.split(':');
            const spendTime = (+m * 60 + +s) - cars[carNum].in.shift();
            cars[carNum].time += spendTime;
        }
    });
    // 출차안한차량 체크
    Object.entries(cars).forEach(([carNum, record]) => {
        if(!record.in.length) return;
        record.time += 1439 - record.in.shift();
    });
    return Object.keys(cars).sort().map(carNum => {
        //요금계산
        if(cars[carNum].time <= fees[0]) return fees[1];
        const time = cars[carNum].time - fees[0];
        return fees[1] + (Math.ceil(time / fees[2]) * fees[3]);

    });
}
```

<br>

```js
function solution(fees, records) {
    const cars = [...new Set(records.map((record) => record.split(' ')[1]))].sort((a, b) => a - b);
    const getFee = (time) => time <= fees[0] ? fees[1] : fees[1] + Math.ceil((time - fees[0]) / fees[2]) * fees[3];
    const getTime = (timeIn, timeOut) => {
        const [timeInHour, timeInMinute] = timeIn.split(':');
        const [timeOutHour, timeOutMinute] = timeOut.split(':');
        return (timeOutHour - timeInHour) * 60 + (timeOutMinute - timeInMinute)
    }
    return cars.map((car) => {
        let timelines = records.filter((record) => record.split(' ')[1] === car).map((record) => record.split(' ')[0])
        if (timelines.length % 2 === 1) timelines.push('23:59')
        const time = [...Array(timelines.length / 2).keys()]
            .map((i) => getTime(timelines[2 * i], timelines[2 * i + 1]))
            .reduce((acc, curr) => acc + curr, 0)
        return getFee(time)
    })
}
```