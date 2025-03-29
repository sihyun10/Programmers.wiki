### 문제 설명 - [2178번](https://www.acmicpc.net/problem/2178)  

N x M크기의 배열로 표현되는 미로가 있다.  
미로에서 1은 이동할 수 있는 칸을 나타내고, 0은 이동할 수 없는 칸을 나타낸다.  
이러한 미로가 주어졌을때, (1,1)에서 출발하여 (N,M)의 위치로 이동할 때 지나야 하는 최소의 칸 수를 구하는 프로그램을 작성하시오.  
한 칸에서 다른 칸으로 이동할 때, 서로 인접한 칸으로만 이동할 수 있다.  

### 입출력 예제  

```
# 예제 입력
4 6
110110
110110
111111
111101
```

```
# 예제 출력
9
```

```
# 예제 입력
7 7
1011111
1110001
1000001
1000001
1000001
1000001
1111111
```

```
# 예제 출력
13
```

---

### 내 풀이  

이 문제는 미로 도착 위치까지 이동하는데 필요한 최소 이동 횟수를 구하는 문제입니다.  

1. 먼저 미로 정보를 2차원 리스트(`maze`)로 저장   
 1-1. 입력받은 미로 크기(N)만큼 순회하며 M개의 정수를 미로 리스트에 저장
  - 1 : 이동할 수 있는 길
  - 0 : 이동할 수 없음

```python
N, M = map(int, input().split())
maze = []
for _ in range(N):
  maze.append(list(map(int, input().strip())))
```

아래와 같이 미로 정보가 저장되게 됩니다.  
```
maze = [[1, 0, 1, 1, 1, 1], [1, 0, 1, 0, 1, 0], [1, 0, 1, 0, 1, 1], [1, 1, 1, 0, 1, 1]]
```  

2. 이동 방향 설정하기  

BFS 탐색 시 네 방향(상,하,좌,우)으로 이동하기 위해 dx, dy 배열을 정의함  
dx[i], dy[i]를 더하면 상,하,좌,우로 이동 가능

```python
# 이동 방향 (상,하,좌,우)
dx = [-1, 1, 0, 0] # 상, 하 (x좌표 변화량)
dy = [0, 0, -1, 1] # 좌, 우 (y좌표 변화량)
```

3. BFS 탐색 함수  

- (0,0)을 시작점으로 queue에 넣고, 방문 처리는 maze[0][0] = 2로 설정
- 이제 queue에서 좌표 (x,y)를 popleft()로 꺼낸 후, 네 방향으로 이동 가능한지 확인함
  - 미로 범위 벗어나면 무시  
  - 1(이동 가능)이면 이전 위치값 + 1로 저장하며 방문 처리 후 큐에 추가 ➔ 이후 탐색 진행  
  - 이 과정을 계속 진행
- 도착 지점(N-1, M-1)에 도달하면 저장된 값 반환
  - 이전에 2로 시작했으므로 그 값에서 -1 해줘야함  

```python
def bfs():
  queue = deque([(0,0)]) # 시작 위치 큐에 삽입
  maze[0][0] = 2 # 시작점을 방문 표시 (값 2로 세팅)

  while queue:
    x, y = queue.popleft()

    #네 방향 탐색
    for i in range(4):
      nx = x + dx[i]
      ny = y + dy[i]

      # 미로 범위 벗어나면 무시
      if nx < 0 or ny < 0 or nx >= N or ny >= M:
        continue

      if maze[nx][ny] == 1:
        maze[nx][ny] = maze[x][y] + 1
        queue.append((nx, ny))

  return maze[N-1][M-1] - 1
```

### 문제 풀이의 핵심  

`queue.popleft()`를 하면 현재까지 가장 가까운 위치를 꺼낸거기때문에 그 지점에서 네 방향(상,하,좌,우)으로 탐색하며 최단 거리 구해나가는 문제였다.  

Q. BFS가 최단 거리를 보장하는 이유?   
큐를 사용해, 가장 먼저 들어온 좌표부터 탐색 (`x, y = queue.popleft()`)  
즉 더 적은 이동 횟수로 도착한 좌표부터 탐색되므로 최단 거리 위치가 보장이 되게 된다  

<img src="https://github.com/user-attachments/assets/3c5aa0bc-dfdd-42ca-82a5-1fc9a5c9bba4" width="700" height="600"/>  

---

**<전체 코드>**  
```python
from collections import deque
import sys
input = sys.stdin.readline

N, M = map(int, input().split())
maze = []
for _ in range(N):
  maze.append(list(map(int, input().strip())))

# 이동 방향 (상,하,좌,우)
dx = [-1,1,0,0]
dy = [0,0,-1,1]

def bfs():
  queue = deque([(0,0)])
  maze[0][0] = 2 # 값 2로 셋팅

  while queue:
    x, y = queue.popleft()

    #네 방향 탐색
    for i in range(4):
      nx = x + dx[i]
      ny = y + dy[i]

      # 미로 범위 벗어나면 무시
      if nx < 0 or ny < 0 or nx >= N or ny >= M:
        continue

      if maze[nx][ny] == 1:
        maze[nx][ny] = maze[x][y] + 1 #현재 값 +1
        queue.append((nx, ny)) #다음 탐색을 위해 큐에 저장

  return maze[N-1][M-1] - 1

print(bfs())
```