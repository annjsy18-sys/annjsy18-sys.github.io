# 하이루 볼케이노 · 소재 지도

터진 유튜브 소재를 한눈에 보고, 프롬프트까지 바로 복사하는 정적 웹사이트입니다.
서버 없이 GitHub Pages에서 그대로 동작합니다(외부 CDN·라이브러리 0개).

## 화면

- **🔥 소재 지도** — 한국·해외 / 풍요영상·아이템24 추천 소재 8편, 찜(localStorage), 상세 모달
- **🔍 실시간 검색** — 유튜브 검색 새 탭(기본·조회수순·최신순·이번 주), 선택적으로 YouTube Data API v3 키를 넣으면 화면 안 결과 12개
- **🔪 프롬프트 복사기** — 칼카피 0~23 역설계 / 풍요영상 8분 롱폼 대본 / 쇼츠 대본 프롬프트 원클릭 복사
- **⚙️ 설정·안내** — API 키 저장(브라우저에만), 사용법

## 저장되는 값

찜한 소재, 화면 모드, API 키는 사용자의 브라우저 localStorage에만 저장되며 서버로 보내지 않습니다.

## 배포 위치

- 주소: https://annjsy18-sys.github.io/hairu-volcano/
- 호스팅: `annjsy18-sys/annjsy18-sys.github.io` 저장소의 `hairu-volcano/` 폴더 (GitHub Pages `main` / 루트)
  - Pickle의 GitHub 연결은 새 저장소 생성 권한이 없어, 이미 Pages가 켜져 있는 개인 페이지 저장소의 하위 폴더로 올렸습니다. 주소는 새 저장소를 만들었을 때와 같습니다.
- 이 폴더가 원본입니다. 수정 후 배포: 저장소를 clone해 `hairu-volcano/index.html`을 이 파일로 바꿔 `main`에 push.

## 갱신

`index.html`의 `DATA` 객체(소재·트렌드 키워드)를 고치면 됩니다. GitHub Pages 캐시 때문에 반영까지 수십 초~10분 걸릴 수 있습니다.
