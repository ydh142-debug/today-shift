# 오늘근무 · 4조 3교대

4조 3교대 근무 달력을 홈 화면 앱(PWA)으로 쓰는 GitHub Pages 배포본입니다.

- 앱: https://ydh142-debug.github.io/today-shipt/
- 순수 HTML/CSS/JS 한 파일 + 서비스 워커(오프라인 캐시)
- 안드로이드 크롬에서 주소를 열고 "홈 화면에 추가"를 누르면 앱처럼 설치됩니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 근무 달력 앱 본체 |
| `manifest.webmanifest` | 앱 이름·아이콘·시작 주소 설정 |
| `sw.js` | 오프라인 캐시 서비스 워커 |
| `icons/icon-192.png`, `icons/icon-512.png` | 홈 화면 아이콘 |

근무표 수정은 `index.html`을 고쳐 `main` 브랜치에 올리면 몇 분 뒤 사이트에 반영됩니다.
