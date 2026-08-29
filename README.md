# Urban Dreamer Hub

블로그 · 유튜브 · 스레드 · 인스타 자동화 도구를 한 곳에 모아 둔 링크 허브입니다.

빌드 과정 없는 **단일 `index.html`** — 파일을 더블클릭하거나 GitHub Pages에 올리면 바로 열립니다.

## 기능

- 카테고리 · 카드 직접 추가 / 수정 / 삭제 (편집 모드)
- 변경 내용은 브라우저 `localStorage`에 저장 (키: `ud-hub-v1`)
- JSON 내보내기 / 불러오기 / 기본값 초기화
- 다크 모드 on/off (기본값은 시스템 설정 따름, 키: `ud-hub-theme`)
- 카드마다 다른 픽토그램 + 고유 그라데이션 톤
- 데스크톱 4열 → 태블릿 3열 → 모바일 2열 반응형

## 기술

프레임워크 · 외부 라이브러리 없음. 아이콘은 인라인 SVG, 폰트만 Google Fonts(`IBM Plex Sans KR`, `Archivo`)를 씁니다.

## 데이터 구조

```json
{
  "cats":  [{ "id": "blog", "name": "블로그", "icon": "pen" }],
  "cards": [{ "id": "c1", "cat": "blog", "icon": "home", "title": "...", "desc": "...", "url": "https://...", "img": "" }]
}
```

카드 데이터는 브라우저에만 저장되므로, 다른 기기로 옮길 때는 `⋯` 메뉴의 **JSON 내보내기 / 불러오기**를 쓰세요.
