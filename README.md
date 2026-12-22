# snakegame

> Java로 만든 턴제 콘솔 뱀 게임

방향을 입력할 때마다 뱀이 한 칸 움직인다. 사과를 먹으면 몸이 길어지고 10점을 얻는다. 벽이나 몸에 부딪히면 끝난다.

## 실행

```bash
javac -encoding UTF-8 -d out src/snakegame/*.java
java -cp out snakegame.Manager
```

## 조작

입력한 뒤 Enter를 누른다.

| 키 | 방향 |
|---|---|
| `u` | 위 |
| `d` | 아래 |
| `l` | 왼쪽 |
| `r` | 오른쪽 |

## 구조

`src/snakegame/`에 있다.

| 파일 | 역할 |
|---|---|
| `Manager.java` | 게임 진행, 충돌 판정 |
| `Board.java` | 게임판 상태와 출력 |
| `SnakeElement.java` | 뱀의 이동과 성장 |
| `AppleElement.java` | 사과 배치 |
| `RoomWall.java` | 벽 |
| `BoardComponent.java` | 게임판 요소의 공통 부모 |
