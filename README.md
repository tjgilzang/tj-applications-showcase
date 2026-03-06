# TJ Applications Showcase

## Concept
앱스토어처럼 구성된 `applications` 카테고리 아래, 다양한 장르의 마이크로 애플리케이션을 모아놓은 레퍼지토리야. `games`, `utility`, `creativity` 같은 서브 카테고리에 따라 각 앱을 분류하고, 각 폴더가 독립적인 실행/설치 방법을 포함해.

현재 포함된 애플리케이션:

| App | 카테고리 | 설명 | 로컬 실행 |
| --- | --- | --- | --- |
| 정돈스돈스의 슈퍼마리오스 | Games / Platformer | 연속된 점프 + 별 수집 중심의 캔버스 플랫폼 게임 | `python3 -m http.server 8000` 이후 `http://localhost:8000` |
| TJ’s Mini Tetris | Games / Arcade | 빠른 속도와 HUD로 구성한 클래식 테트리스 | `python3 -m http.server 8001` 이후 `http://localhost:8001` |

## 구조
```
applications/
├─ games/
│  ├─ super-marios/
│  │  ├─ index.html
│  │  └─ README.md
│  └─ tetris/
│     ├─ index.html
│     └─ README.md
└─ docs/ (추가 문서/리소스)  
```

## 다음 단계
1. `gh repo create tj-applications-showcase --public`로 GitHub 저장소 생성
2. `git add .` → `git commit -m "Initialize tj applications showcase"` → `git push`
3. GitHub Pages를 `main` 브랜치 + `/applications/games/<app>` 경로로 구성하여 외부에서 접속 가능하게 설정
4. 각 앱 README에 데모 URL/스크린샷 추가, `PROJECTS.md`에 진행 상태 기록
