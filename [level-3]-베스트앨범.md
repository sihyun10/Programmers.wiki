### 문제 설명  

스트리밍 사이트에서 **장르 별로 가장 많이 재생된 노래를 두 개씩** 모아 베스트 앨범을 출시하려 합니다.   
노래는 ```고유 번호```로 구분하며, 노래를 수록하는 기준은 다음과 같습니다.

1. 속한 노래가 많이 재생된 장르를 먼저 수록합니다.  
2. 장르 내에서 많이 재생된 노래를 먼저 수록합니다.  
3. 장르 내에서 재생 횟수가 같은 노래 중에서는 고유 번호가 낮은 노래를 먼저 수록합니다.  

노래의 장르를 나타내는 문자열 배열 genres와 노래별 재생 횟수를 나타내는 정수 배열 plays가 주어질 때, 베스트 앨범에 들어갈 노래의 고유 번호를 순서대로 return 하도록 solution 함수를 완성하세요.  

### 제한사항
- genres[i]는 고유번호가 i인 노래의 장르입니다.
- plays[i]는 고유번호가 i인 노래가 재생된 횟수입니다.
- genres와 plays의 길이는 같으며, 이는 1 이상 10,000 이하입니다.
- 장르 종류는 100개 미만입니다.
- 장르에 속한 곡이 하나라면, 하나의 곡만 선택합니다.
- 모든 장르는 재생된 횟수가 다릅니다.

### 입출력 예
|genres|plays|return|
|------|---|---|
|["classic", "pop", "classic", "classic", "pop"]|[500, 600, 150, 800, 2500]|[4, 1, 3, 0]|

### 입출력 예 설명

classic 장르는 1,450회 재생되었으며, classic 노래는 다음과 같습니다.    

- 고유 번호 3: 800회 재생
- 고유 번호 0: 500회 재생
- 고유 번호 2: 150회 재생

pop 장르는 3,100회 재생되었으며, pop 노래는 다음과 같습니다.  

- 고유 번호 4: 2,500회 재생
- 고유 번호 1: 600회 재생

따라서 pop 장르의 [4, 1]번 노래를 먼저, classic 장르의 [3, 0]번 노래를 그다음에 수록합니다.  

장르 별로 가장 많이 재생된 노래를 최대 두 개까지 모아 베스트 앨범을 출시하므로 2번 노래는 수록되지 않습니다.  

--------------------

**<내 풀이>**

1. classic, pop 등 장르별로 재생된 총 횟수를 구한 다음 제일 많이 재생된 장르의 곡들을 먼저 선택해야한다.   
또한 '고유번호, 장르, 재생횟수'를 담고있는 곡 정보도 저장해야한다.  

```js
const genrePlayCounts = {}; // 장르별로 재생 횟수를 누적
const songInfoList = []; // 곡 정보 저장 (고유 번호, 장르, 재생횟수)

for (let i = 0; i < genres.length; i++) {
  const genre = genres[i];
  const playCount = plays[i];
  genrePlayCounts[genre] = (genrePlayCounts[genre] || 0) + playCount;
  songInfoList.push({ index: i, genre, playCount });
}

console.log(genrePlayCounts); // {"classic":1450,"pop":3100}
console.log(songInfoList);
// [{"index":0,"genre":"classic","playCount":500},{"index":1,"genre":"pop","playCount":600},{"index":2,"genre":"classic","playCount":150},{"index":3,"genre":"classic","playCount":800},{"index":4,"genre":"pop","playCount":2500}]
```

2. 장르별로 누적 재생 횟수 => 내림차순으로 정렬해야한다.   
ex) {"classic":1450,"pop":3100} 이니까 pop -> classic 순이다.

```js
const sortedGenre = Object.keys(genrePlayCounts).sort((a, b) => genrePlayCounts[b] - genrePlayCounts[a]);

console.log(sortedGenre); // ["pop","classic"]
```

3. 이제 장르 내에 노래에서 많이 재생된 횟수 기준으로 내림차순 정렬하고, 최대 2곡 선택한다.  
선택한 곡들을 고유번호 순서대로 정렬하고 결과 배열에 추가해주어야한다. ```return 결과배열;``` 해주면 됨.  

```js
const answer = []; // 결과 배열

for (const genre of sortedGenre) {
  const genreSongs = songInfoList.filter(song => song.genre === genre);
  genreSongs.sort((a, b) => b.playCount - a.playCount);
  for (let i = 0; i < Math.min(2, genreSongs.length); i++) {
    answer.push(genreSongs[i].index);
  }
}

return answer;
```

**<추가설명>**   
genreSongs 배열에는 console.log(sortedGenre); // ["pop","classic"]  
위에서 sortedGenre에 있는 장르 부분에 속한 모든 곡 정보가 genreSongs 배열에 저장된다.  
따라서 pop에 해당하는 건 아래와 같이 저장된다.  
 ```[{"index":1,"genre":"pop","playCount":600},{"index":4,"genre":"pop","playCount":2500}]```  

그 다음 ```genreSongs.sort((a, b) => b.playCount - a.playCount);``` playCount에 따라 내림차순을 해줌으로써 장르내에서 많이 재생된 노래를 알 수 있다.    

하지만 장르 내에 모든 곡이 수록될 수 있는게 아니라 최대 2곡만 들어갈 수 있기 때문에 Math.min (최솟값 구하기)를 사용해 수록시킨다.  

<br>
이때! 주의점!!!    

곡의 고유번호를 순서대로 return 해야하므로, index값을 answer 배열에 push해준다.

------------

**<전체 코드>**
```js
function solution(genres, plays) {
    const genrePlayCounts = {}; // 장르별로 재생 횟수를 누적
    const songInfoList = []; // 곡 정보 저장 (고유 번호, 장르, 재생횟수)

    for (let i = 0; i < genres.length; i++) {
        const genre = genres[i];
        const playCount = plays[i];
        genrePlayCounts[genre] = (genrePlayCounts[genre] || 0) + playCount;
        songInfoList.push({ index: i, genre, playCount });
    }

    const sortedGenre = Object.keys(genrePlayCounts).sort((a, b) => genrePlayCounts[b] - genrePlayCounts[a]);

    const answer = [];

    for (const genre of sortedGenre) {
        const genreSongs = songInfoList.filter(song => song.genre === genre);
        genreSongs.sort((a, b) => b.playCount - a.playCount);
        for (let i = 0; i < Math.min(2, genreSongs.length); i++) {
            answer.push(genreSongs[i].index);
        }
    }

    return answer;
}
```

-----------------------------

**<다른분들의 풀이>**
```js
function solution(genres, plays) {
    var dic = {};
    genres.forEach((t,i)=> {
        dic[t] = dic[t] ?  dic[t] + plays[i] :plays[i];        
    });

    var dupDic = {};
    return genres          
          .map((t,i)=> ({genre : t, count:plays[i] , index:i}))
          .sort((a,b)=>{               
               if(a.genre !== b.genre) return dic[b.genre] - dic[a.genre];
               if(a.count !== b.count) return b.count - a.count;
               return a.index - b.index;
           })
           .filter(t=>  {
               if(dupDic[t.genre] >= 2) return false;
               dupDic[t.genre] = dupDic[t.genre] ? dupDic[t.genre]+ 1 : 1;
               return true;
            })
           .map(t=> t.index);    
}
```

```js
function solution(genres, plays) {
    var songs = 
        genres.map((genre, index) => {
            return {
                no: index,
                genre: genre,
                playCount: plays[index]    
            };
        });

    var genrePlayCount = [];
    songs.forEach(song => {
        var thisGenre = genrePlayCount.find(genrePlay => genrePlay.genre === song.genre);
        if (!thisGenre) {
            genrePlayCount.push({
                genre: song.genre, totalPlayCount: song.playCount
            });
        } else {
            thisGenre.totalPlayCount += song.playCount;
        }
    });

    genrePlayCount.sort((a, b) => b.totalPlayCount - a.totalPlayCount);

    var answer = [];
    genrePlayCount.forEach(genrePlay => {
        var thisGenreSongs = songs.filter(song => genrePlay.genre === song.genre);
        thisGenreSongs.sort((a, b) => b.playCount - a.playCount);
        answer.push(thisGenreSongs[0].no);
        if (thisGenreSongs.length > 1) {
            answer.push(thisGenreSongs[1].no);
        }
    });

    return answer;
}
```

```js
function solution(genres, plays) {
    var answer = [];

    // 장르 별 총 수
    let genrMap = genres.reduce((a, v, i) => {
        if(!a[v]) a[v] = {cnt:0, list:[]};
        a[v].list.push(i);
        a[v].cnt += plays[i];
        return a;
    }, {})

    // 장르 당 2순위
    let genrSort = Object.keys(genrMap).sort((a, b) => genrMap[b].cnt - genrMap[a].cnt);
    genrSort.forEach((v) => {
        let list = genrMap[v].list.sort((a, b) => {
            return plays[b] - plays[a];
        })
        list.some((v, i) => {
            if(i > 1) return true;
            answer.push(v);
        })
    })


    return answer;
}
```