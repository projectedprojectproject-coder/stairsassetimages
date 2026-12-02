# 승급의 계단 — 게임 그림 · 소리 · 영상 · 소스

게임 [승급의 계단](https://github.com/projectedprojectproject-coder/StairsOfSysipianTormentAndPromotion)에서 쓰는 것만 모아 정리한 저장소입니다.

| 폴더 | 내용 |
|---|---|
| `play/web/` | 바로 하는 웹 판: `index.html`을 브라우저로 엽니다 (그림 · 소리 포함) |
| `assets/` | 게임 속 그림 · 소리 (게임 판, 4배 밀도). `sprite_definition.json`이 시트의 프레임 크기 · 동작을 적습니다 |
| `assets/characters` | 플레이어(직급 5줄) · 경쟁 사원 · 통근자 · 직원 |
| `assets/obstacles` | 날아오는 장애물 · 장애물 · 포스트잇(색 = 남은 횟수) · 경고 |
| `assets/stairs` · `assets/props` · `assets/ui` | 계단 타일(구역 5) · 소품 · HUD 아이콘과 로고 |
| `assets/backgrounds` | 타이틀 · 로비 · 연습 · 결과 · 구역 1~5 배경 |
| `assets/cutscenes` | 컷신 그림 (인트로 · 판 시작 · 엔딩) |
| `assets/sounds/sfx` · `music` · `cutscene` | 효과음 · 음악과 환경음 · 컷신 효과음 (mp3 · ogg) |
| `assets/source_art/` | 원본 그림 (2배 밀도, 사람이 승인해 얼린 파일) |
| `source/web/` | 웹 판 소스: `game.js`, `index.html`, `sprite_definition.json` |
| `source/unity/` | Unity 판 소스: `Scripts/Core`(규칙), `Scripts/Game`(화면 · 입력 · 소리), `Editor`(에셋 가져오기 · 빌드), `Tests` |
| `video/` | `intro_video.mp4`(기획서 인트로 영상), 게임 컷신을 그대로 녹화한 `intro_cutscene.mp4` · `runstart_cutscene.mp4` · `ending_cutscene.mp4` (효과음 포함, 1280x720 30fps) |

조작: ← → 오르기 · Q E 왼쪽·오른쪽 막기 · Esc 일시정지 · Enter 결정.
