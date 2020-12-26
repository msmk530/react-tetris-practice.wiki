Tetris 컴포넌트에 모든 로직을 넣기엔 너무 많은 상태와 그 상태에 대한 로직이 들어가게 되므로,<br>

몇가지 Custom Hook으로 로직을 분리한다.<br>

각 Hook파일의 역할과 특징에 대해 정리하고, 개선해나갈 때마다 업데이트 시키려고 한다.<br>

### 1️⃣ usePlayer

usePlayer는 사용자가 현재 조종하는 Tetromino에 대한 hook이다.<br>

state로는 Tetromino의 위치, 모양, 충돌여부에 대한 정보를 가지고 있다.<br>

대표적인 로직은 세가지가 존재하는데, 

현재 조종하는 테트로미노를 새로운 테트로미노로 변경하는 reset기능 <br>
 
시간에 따라 또는 사용자의 키 조작에 따라 위치를 업데이트 하는 update기능 <br>

테트로미노를 90도씩 회전하는 rotate기능이다.<br>

### 2️⃣ useStage

useStage는 게임판을 조작하는 hook이다.<br>

처음에 createStage함수를 통해 빈 Cell들로 가득찬 게임판을 만들고 <br>

이후에는 테트로미노의 위치가 고정되는 순간마다, 해당 테트로미노가 고정된 Stage로 update하는 역할을 한다.<br>

주요한 기능으로는 Stage의 가로가 테트로미노로 전부 채워졌을때, 해당 row를 제거하고 나머지 Cell들을 아래로 땡기는 기능이다.<br>

### 3️⃣ useGameStatus

useGameStatus는 게임이 진행됨에 따라 달라지는 content값들을 update해주는 hook이다.<br>

상태값으로 score, rows, level을 가지며 플레이어가 게임을 진행함에 따라 계속해서 update 한다.<br>

### 4️⃣ useInterval

useInterval은 리액트의 대가라고 불리는 Dan abramov가 제작한 hook이다.<br>

리액트 훅을 이용할때 setInterval을 그냥 사용할 경우 문제가 발생하는데,<br>

해당내용은 상당히 이해하기가 어렵다고 Dan abramov도 언급하고 있다.<br>

완벽히 이해하지는 못했지만, 리액트의 내부동작 과정과 setInteval의 동작과정이 맞물릴 때 예상하지 못한 결과로 흘러갈 확률이 높다는 것이다.<br>

테트리스 게임의 특성상 시간마다 테트로미노가 아래로 흘러야 하므로 setInterval의 기능이 필수불가결했는데,<br>

해당 hook을 가져다 사용하여 해결이 되었다.<br>

시간이 될 때 번역본을 읽어보며 좀 더 깊은 이해를 해야겠다.<br>

참고글<br>
[Making setInterval Declarative with React Hooks](https://overreacted.io/making-setinterval-declarative-with-react-hooks/)
