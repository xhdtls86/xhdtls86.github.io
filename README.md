# xhdtls86.github.io

잘어울리개 (인천 서해구 가정동 · 루원시티 애견유치원·호텔·데이케어) 소개 페이지입니다.

- 공개 주소: https://xhdtls86.github.io/
- 파일: `index.html` (단일 파일, 외부 리소스 없음)
- GitHub Pages: `main` 브랜치 `/` 루트에서 배포

원본 페이지는 Pickle 앱의 미니앱(`잘어울리개`)이며, 이 저장소의 `index.html`은 공개 배포용 사본입니다.
원본과 다른 부분은 두 가지입니다.

1. `<head>`의 검색·공유용 태그 추가
   - `<link rel="canonical" href="https://xhdtls86.github.io/">`
   - `og:type`, `og:site_name`, `og:locale`, `og:title`, `og:description`, `og:url`
   - JSON-LD `LocalBusiness`에 `@id`, `url` 추가
2. 앱 안에서만 동작하는 하단 `prompt:` 링크(`피클에게 이 페이지 수정 요청하기`)와 그 스타일 삭제
   — 공개 사이트에서는 동작하지 않는 링크라 손님에게 보이지 않도록 제거했습니다.
