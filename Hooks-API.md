이 프로젝트의 주된 목적은 다양한 Hooks API를 사용해 보는 것이었다.<br>

굳이 따지자면 렌더링 최적화를 위한 Hooks API이다.<br>

Tetris가 이러한 목적에 부합한 프로젝트라고 판단한 이유는 <br>

사용자의 key 조작과, 일정한 시간주기로 drop되는 tetromino의 특성이 <br>

수많은 Re-Rendering을 일으킬 것이라고 생각했기 때문이다.<br>

예상대로 어느정도 구현이 된 테트리스 게임에서는 불필요한 Re-Rendering이 많이 일어났고, 이를 해결해보았다.<br>

이에대한 정리와 함께 이 프로젝트에서 사용된 Hooks API들에 대해 정리하게 되었다.<br>

#### 1️⃣ useState

#### 2️⃣ useEffect

#### 3️⃣ useRef

#### 4️⃣ useCallback

#### 5️⃣ useMemo

#### +) React.memo