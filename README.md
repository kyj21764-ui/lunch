# 취향의 초판

『취향의 초판』 회식 올인원(설문 · 마니또 · 별명 · 블라인드 테스트 · 한 줄 평)을 한 파일로 담은 정적 HTML 앱입니다.

- 실행: `index.html`을 브라우저에서 열면 됩니다. 서버나 빌드 과정이 필요 없습니다.
- GitHub Pages 주소: https://kyj21764-ui.github.io/lunch/
- 구글 시트 자동 저장(선택): Google Apps Script 백엔드(`gas-backend/Code.gs`)를 배포한 뒤 `index.html` 상단의 `const API_URL = "";` 한 줄에 웹앱 URL(`https://script.google.com/macros/s/.../exec`)을 붙여넣으면 켜집니다. 비워 두면 예전처럼 이 기기 안에서만 동작하는 로컬 모드입니다.
