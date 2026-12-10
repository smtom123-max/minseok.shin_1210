# 지킬 기능 체크리스트 — bakerydemo (초안)

- 상태: **초안** — Claude가 쓰고 사람이 확인한다. 확인받은 뒤 이 한 줄 = 기능 중심 테스트 하나다.
- 지키는 것은 「옳은 동작」이 아니라 **2022년 원본의 지금 동작**이다. 원본의 버그도 지키고 줄에 「원본 버그」라고 표시한다.
- 줄 끝의 「— 입력: …」은 테스트 데이터에 빠짐없이 넣는 값이다. 기대값(그때 보여야 하는 글 · 순서 · 링크)은 여기 적지 않는다 — 원본(태그 `legacy-start`와 `.venv`)이 실제로 낸 출력을 `tests/expected/`에 받아 쓴다.
- 데이터는 원본 서버와 같은 예제 데이터(`bakerydemo/base/fixtures/bakerydemo.json`)다. 시각은 서버 시각을 고정한다(2026-12-07 월 · 12-08 화 · 12-10 목 · 12-11 금).
- 바탕: `notes/request.md`의 여덟 줄(「메뉴」~「데이터」)과, 코드와 원본 화면을 견줘 보강한 기능.

## 메뉴 · 공통
- 위 메뉴: 모든 화면에서 위 메뉴가 같은 항목을 같은 순서로 보이고, 항목을 누르면 그 화면으로 간다 — 입력: 화면 `/` · `/breads/` · `/locations/` · `/blog/` · `/gallery/` · `/contact-us/` · `/about/`
- 로고: 「The Wagtail Bakery」를 누르면 홈으로 간다 — 입력: 화면 `/locations/` · `/blog/wild-yeast/`
- 좁은 화면 메뉴: ☰ 단추(「Toggle navigation」)가 있고 위 메뉴를 연다 — 입력: 화면 `/` (단추를 눌러 열리는 동작은 JS라 브라우저로 따로 본다)
- 브레드크럼: 하위 화면에 홈부터 지금 화면까지의 경로가 보이고, 홈에는 없다 — 입력: 화면 `/breads/anpan/` · `/blog/wild-yeast/` · `/`
- 탭 제목: 브라우저 탭 제목이 「Wagtail demo bakery」 뒤에 화면 제목을 붙여 보인다 — 입력: 화면 `/` · `/breads/` · `/search/?q=bread`
- 푸터: 모든 화면 아래에 푸터 글과 링크 세 개(GitHub · Twitter · wagtail.org)가 보인다 — 입력: 화면 `/` · `/about/`
- 없는 주소: 없는 주소를 열면 사이트 모양의 「찾을 수 없음」 화면이 뜬다 — 입력: 주소 `/no-such-page/`

## 홈
- 홈 첫 화면: 제목 「Welcome to the Wagtail Bakery!」와 소개 글, 버튼과 그 링크가 보인다 — 입력: 화면 `/`
- 홈 추천 섹션: 섹션 제목마다 하위 화면의 제목과 링크가 정해진 수만큼 보인다 — 입력: 화면 `/`

## 블로그
- 블로그 목록: 글이 게시일 최신순으로 보이고, 글마다 제목 · 게시일 · 작성자와 링크가 보인다 — 입력: 화면 `/blog/`
- 블로그 태그: 태그 단추를 누르면 그 태그의 글만 남고 「Viewing all blog posts by <태그>」가 보인다 — 입력: 태그 `baking` · `yeast` · `dessert` · `pie`(글이 없는 태그)
- 없는 태그: 없는 태그로 가면 「There are no blog posts tagged with …」 안내와 함께 블로그 목록으로 돌아간다 — 입력: 태그 `nope`
- 블로그 글: 글 화면에 제목 · 소개 · 작성자 · 게시일 · 태그 단추가 보인다 — 입력: 글 `wild-yeast` · `desserts-benefits`

## 빵
- 빵 목록: 빵마다 이름 · 원산지(Origin) · 종류(Type)가 목록 순서대로 보이고 빵 화면으로 간다 — 입력: 화면 `/breads/`
- 빵 화면: 빵 화면에 원산지 · 종류 · 재료가 보인다 — 입력: 빵 `anpan` · `bagel` · `anadama-bread`

## 매장
- 매장 목록: 매장이 이름순으로 보이고, 매장마다 주소와 지도(Map) 링크가 보인다 — 입력: 화면 `/locations/`
- 매장 영업시간: 매장 화면에 요일별 영업시간(「Opening hours」)과 쉬는 날 「Closed」가 보인다 — 입력: 매장 `london` · `reykjavik`
- 매장 영업 상태: 영업시간 안이면 「This location is currently open」, 밖이면 「Sorry, this location is currently closed」가 보인다. **원본 버그: 화 · 목요일은 영업시간 안이어도 「closed」다**(요일 코드 `TUES` · `THUR`와 판정의 `TUE` · `THU`가 다르다 — `locations/choices.py:4,6` · `locations/models.py:185-198`) — 입력: 매장 `london`, 서버 시각 월 10:00 · 월 23:00 · 화 10:00 · 목 10:00 · 금 10:00

## 검색
- 검색 결과: 검색하면 맞는 글 · 빵 · 매장이 「Blog post:」 · 「Bread」 · 「Location:」 글자와 함께 링크로 나오고, 「You searched for “<검색어>”」가 보인다 — 입력: 검색어 `bread` · `london` · `chocolate`
- 검색 결과 없음: 맞는 것이 없으면 「No results found」, 검색어 없이 열면 「You didn’t search for anything!」가 보인다 — 입력: 검색어 `zzzz` · (없음)

## 문의
- 문의 화면: 문의 칸 다섯 개(Subject · Your Name · Your Email · Purpose · Body)가 필수 표시와 함께 보이고, Purpose는 Comment · Question · Feedback 중에서 고른다 — 입력: 화면 `/contact-us/`
- 문의 보내기: 문의를 보내면 감사 화면이 뜨고, 보낸 내용이 저장되고, 메일(받는 사람 · 보내는 사람 · 제목)이 간다 — 입력: Subject `Hello` · Your Name `Kim` · Your Email `kim@example.com` · Purpose `Question` · Body `Do you sell rye bread?`
- 문의 오류: 빈 칸으로 보내면 오류가 보이고 저장되지 않는다 — 입력: 다섯 칸 모두 빈칸

## 갤러리 · 소개
- 갤러리: 갤러리 화면에 그림마다 이름이 보인다 — 입력: 화면 `/gallery/`
- 소개: 소개 화면에 제목과 본문 글이 보인다 — 입력: 화면 `/about/`

## 외부 연동 API
- 페이지 목록 API: `/api/v2/pages/` 응답의 항목 이름과 값이 그대로다 — 입력: 요청 `?limit=20` · `?limit=20&offset=20`
- 페이지 상세 API: 페이지 상세 응답의 항목 이름과 값이 그대로다 — 입력: id `60`(홈) · `61`(블로그) · `64`(매장 New York) · `69`(문의)
- 그림 · 문서 API: 그림 목록과 문서 목록 응답이 그대로다 — 입력: 요청 `/api/v2/images/` · `/api/v2/images/?limit=20&offset=20` · `/api/v2/documents/`
- 주소로 찾기 API: 화면 주소로 찾으면 그 페이지 상세로 보낸다 — 입력: `html_path` `/blog/` · `/breads/anpan/`
- API 한도: 한 번에 20개보다 많이 달라고 하면 「limit cannot be higher than 20」 오류다 — 입력: `?limit=21`

## 데이터
- 데이터 수: DB의 페이지 수와 그림 수, 페이지마다 종류 · 제목 · 주소가 그대로다 — 입력: (예제 데이터 전체)
