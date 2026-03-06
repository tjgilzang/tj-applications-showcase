# TJ’s Mini Tetris

- **카테고리:** Games → Arcade
- **컨셉:** 네온 불빛이 번쩍이는 미니 테트리스로, 빠른 낙하와 수준별 속도 증가로 언제든 리듬 잡을 수 있어.
- **주요 특징:**
  - 10x20 컬럼/행, 블록 단위 드로잉과 가벼운 테두리
  - 스코어·레벨 HUD, 40점 단위마다 레벨업+낙하 속도 상승
  - arrow + WASD 키 지원, 아래 키/ S 로 빠르게 떨어트리기
  - 자동 리셋 (충돌 시 라인 삭제 또는 보드 초기화)
- **실행 방법:**
  1. `cd applications/games/tetris`
  2. `python3 -m http.server 8001`
  3. 브라우저에서 `http://localhost:8001`
  4. 키 조작: 좌/우/아래/위 (WASD로 보조)
- **기술:** Canvas × 2D context, drawMatrix 함수로 블록 그리기, dropInterval 조정으로 게임 속도 조절
- **확장 아이디어:**
  - 다음 블록 표시 및 고스트 블록
  - 모바일 터치 드래그/버튼
  - 배경 음악, 효과음
  - GitHub Pages 배포 + score 공유
