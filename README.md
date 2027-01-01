# Listening Log (`lastfm-scrobbles`)

API 키나 로그인 없이 **ListenBrainz 공개 청취 기록**을 보여주는 단일 HTML 정적 웹사이트입니다.
Last.fm 계정의 과거 스크로블 기록 및 실시간 재생 내역은 [ListenBrainz 설정](https://listenbrainz.org/settings/music-services/details/)에서 무료로 자동 동기화할 수 있습니다.

## 주요 기능
- **현재 재생 중(Now Playing)** 스포트라이트 및 최근 스크로블 목록 (검색, 좋아요 필터, 더 불러오기)
- **기간별 Top 아티스트 / Top 트랙 / Top 앨범** (`7일`, `1개월`, `3개월`, `6개월`, `1년`, `전체`)
- **총 재생 수 요약**, **앨범 커버 자동 로드** (Cover Art Archive)
- **실시간 자동 새로고침**, **다크/라이트 테마 전환**

## 설정 방법
1. `index.html` 상단의 `CONFIG`에 본인 ListenBrainz 아이디를 입력합니다.
   ```js
   const CONFIG = {
     USERNAME: '내_listenbrainz_아이디',
     AUTO_REFRESH_SEC: 30,
     RECENT_LIMIT: 50,
     TOP_LIMIT: 10,
   };
   ```
2. 또는 페이지 접속 후 우측 상단 **설정** 버튼에서 아이디를 입력하거나 `?user=아이디` 쿼리를 붙여 테스트할 수 있습니다.

## GitHub Pages로 배포하기
1. 저장소 **Settings → Pages**로 이동합니다.
2. **Source**: `Deploy from a branch`, **Branch**: `main` / `/ (root)` 선택 후 **Save**를 누릅니다.
3. 배포가 완료되면 `https://jimangseng.github.io/lastfm-scrobbles/`에서 접속할 수 있습니다.
