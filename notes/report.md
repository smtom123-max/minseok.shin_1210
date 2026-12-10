# 전후 비교 보고 — 완료 조건 확인 (2026-12-10)

**결론: 완료 조건에 오지 않았다. 다섯 가지 모두 「지금」이 「원본」과 같은 2022년 판이다. 판 올리기는 시작되지 않았다.**

- 이 보고는 확인만 했다. 파일 · 가상환경 · DB · git을 바꾸지 않았다(이 파일을 쓴 것만 빼고).
- 참고하라고 한 파일 가운데 없는 것: `tests/expected/`(원본 기록) · `notes/decisions.md`(사람의 판단) · `notes/request.md`(저장소 안에는 없고 `modernize\notes\request.md`에 있다). `notes/keep.md`는 **초안**(승인 전)이다.
- 「원본」 = 태그 `legacy-start`(커밋 `e6ce35a`)와 원본 가상환경 `.venv`. 「지금」 = 이 저장소의 작업 트리와 `.venv312`(목표 판 가상환경).

## 완료 기준 요약 (`harness/CONTRACT.md` D1~D4)

| 기준 | 원본 | 지금 | 됐나 | 유저가 보는 결과가 달라졌나 |
| --- | --- | --- | --- | --- |
| D1 판 — Wagtail 8.1 · Django 6 · Python 3.12 | Wagtail 2.16.3 · Django 4.0.10 · Python 3.10.22 | 같다(`.venv312` 없음, 코드 변경 없음) | 아니다 | 아니다(바뀐 것이 없다) |
| D2 기능 중심 테스트 모두 통과 | 테스트 없음 | 테스트 0개 실행 | 아니다 | — |
| 화면 (keep.md 줄마다) | — | 비교할 새 판 화면이 없다 | 확인 못 함 | — |
| D3 데이터 | 페이지 31 · 이미지 37 | 같다(2.16 스키마 그대로) | 올리지 않았다 | 아니다 |
| D4 커밋 | `legacy-start` = `e6ce35a` | `HEAD` = `e6ce35a` (커밋 1개) | 아니다 | — |

## 1. 판

| 항목 | 원본 | 지금 | 근거(명령 → 출력) |
| --- | --- | --- | --- |
| Python | 3.10.22 | `.venv312` 없음 | `.\.venv\Scripts\python.exe --version` → `Python 3.10.22` · `Test-Path .\.venv312\Scripts\python.exe` → `False` · `ls .venv312` → `No such file or directory` |
| Django | 4.0.10 | 같다 | `py(3.12 키트) ..\setup\kituv.py pip list -p .venv` → `django 4.0.10` |
| Wagtail | 2.16.3 | 같다 | 같은 명령 → `wagtail 2.16.3` |
| Pillow · debug-toolbar · wagtailfontawesome | 9.5.0 · 3.8.1 · 1.1.4 | 같다 | 같은 명령 → `pillow 9.5.0` · `django-debug-toolbar 3.8.1` · `wagtailfontawesome 1.1.4` |
| 옛 코드 경로 | `wagtail.core`를 쓰는 파일 18개 | 같다 | `git grep -l "wagtail\.core" -- bakerydemo \| wc -l` → `18` |

## 2. 기능 중심 테스트

| 항목 | 기준점(고정할 때) | 지금 | 근거(명령 → 출력) |
| --- | --- | --- | --- |
| 테스트 파일 | 없음(기준점을 만들지 않았다) | 없음 | `ls tests` → `No such file or directory` |
| 기대값 `tests/expected/` | 없음 | 없음 | `ls tests/expected` → `No such file or directory` |
| 실행한 테스트 수 | — | 0 | `.\.venv\Scripts\python.exe manage.py test -v 2` → `Ran 0 tests in 0.000s` · `OK` |
| 건너뛴 테스트 | — | 0(실행한 것이 없다) | 같은 출력 |
| 고정할 때보다 줄어든 것 | 고정한 수가 없어 비교할 수 없다 | — | — |
| `.venv312`로 돌린 결과 | — | 돌릴 수 없다 | `.venv312` 없음 |

- 주의: `OK`는 통과가 아니다. 테스트 0개여도 `OK`가 나온다.

## 3. 화면 — keep.md 줄마다

새 판 코드와 `.venv312`가 없어 「지금」 화면이 원본 화면과 같은 코드에서 나온다. 원본끼리 견주는 것은 비교가 아니라서 줄마다 「확인 못 함」이다. 기대값(`tests/expected/`)도 없다.

직접 볼 방법(공통): 판을 올린 뒤 원본 서버(`.\.venv\Scripts\python.exe manage.py runserver 8040`)와 새 판 서버(`.\.venv312\Scripts\python.exe manage.py runserver 8041`, DB 복사본)를 함께 띄우고, 아래 주소를 두 탭에 나란히 열어 「볼 것」을 견준다. 검색 · 문의는 DB에 기록을 남기므로 DB 복사본으로 띄운 서버에서만 한다.

| keep.md 줄 | 결과 | 직접 볼 방법 — 주소와 볼 것 |
| --- | --- | --- |
| 위 메뉴 | 확인 못 함 | `/` · `/breads/` · `/locations/` · `/blog/` · `/gallery/` · `/contact-us/` · `/about/` — 메뉴 글자 · 순서 · 누르면 가는 화면 |
| 로고 | 확인 못 함 | `/locations/` · `/blog/wild-yeast/` — 「The Wagtail Bakery」를 누르면 `/` |
| 좁은 화면 메뉴 | 확인 못 함 | `/`를 창 폭 700px 아래로 줄이고 ☰를 누른다 — 메뉴가 열린다 |
| 브레드크럼 | 확인 못 함 | `/breads/anpan/` · `/blog/wild-yeast/` · `/` — 경로 글자와 링크, 홈 아이콘, 홈에는 없음 |
| 탭 제목 | 확인 못 함 | `/` · `/breads/` · `/search/?q=bread` — 브라우저 탭 글자 |
| 푸터 | 확인 못 함 | `/` · `/about/` — 푸터 글, 동그란 아이콘 세 개와 링크 |
| 없는 주소 | 확인 못 함 | `/no-such-page/` — 사이트 모양의 찾을 수 없음 화면 |
| 홈 첫 화면 | 확인 못 함 | `/` — 「Welcome to the Wagtail Bakery!」 · 소개 글 · 버튼과 링크 |
| 홈 추천 섹션 | 확인 못 함 | `/` — 섹션 제목 · 하위 제목 · 링크 · 개수 |
| 블로그 목록 | 확인 못 함 | `/blog/` — 글 순서 · 게시일 · 작성자 |
| 블로그 태그 | 확인 못 함 | `/blog/tags/baking/` · `yeast` · `dessert` · `pie` — 남는 글과 「Viewing all blog posts by …」 |
| 없는 태그 | 확인 못 함 | `/blog/tags/nope/` — 안내 글과 블로그 목록 |
| 블로그 글 | 확인 못 함 | `/blog/wild-yeast/` · `/blog/desserts-benefits/` — 제목 · 소개 · 작성자 · 게시일 · 태그 · 본문 |
| 빵 목록 | 확인 못 함 | `/breads/` — 이름 · Origin · Type · 순서 |
| 빵 화면 | 확인 못 함 | `/breads/anpan/` · `/breads/bagel/` · `/breads/anadama-bread/` — 원산지 · 종류 · 재료 |
| 매장 목록 | 확인 못 함 | `/locations/` — 이름순 · 주소 · Map 링크 |
| 매장 영업시간 | 확인 못 함 | `/locations/london/` · `/locations/reykjavik/` — 「Opening hours」 줄과 「Closed」 |
| 매장 영업 상태(원본 버그) | 확인 못 함 | 시각을 고정해야 해서 화면으로는 볼 수 없다 — 테스트로만 본다. 화 · 목에 원본은 영업시간 안이어도 「closed」 |
| 검색 결과 | 확인 못 함 | `/search/?q=bread` · `london` · `chocolate` — 결과 글자 · 순서 · 링크 |
| 검색 결과 없음 | 확인 못 함 | `/search/?q=zzzz` · `/search/` — 「No results found」 · 「You didn’t search for anything!」 |
| 문의 화면 | 확인 못 함 | `/contact-us/` — 칸 다섯 개 · 필수 표시 · Purpose 선택지 |
| 문의 보내기 | 확인 못 함 | `/contact-us/`에 keep.md 값으로 보낸다 — 감사 화면, 서버 콘솔에 찍힌 메일(받는 사람 · 보내는 사람 · 제목) |
| 문의 오류 | 확인 못 함 | 빈칸으로 보낸다 — 오류 글 |
| 갤러리 | 확인 못 함 | `/gallery/` — 그림 이름 · 순서 · 그림이 보이는지 |
| 소개 | 확인 못 함 | `/about/` — 제목과 본문 |
| 페이지 목록 API | 확인 못 함 | `/api/v2/pages/?limit=20` · `&offset=20` — 두 서버의 JSON을 저장해 견준다 |
| 페이지 상세 API | 확인 못 함 | `/api/v2/pages/60/` · `61` · `64` · `69` |
| 그림 · 문서 API | 확인 못 함 | `/api/v2/images/` · `?limit=20&offset=20` · `/api/v2/documents/` |
| 주소로 찾기 API | 확인 못 함 | `/api/v2/pages/find/?html_path=/blog/` · `/breads/anpan/` — 이동하는 주소 |
| API 한도 | 확인 못 함 | `/api/v2/pages/?limit=21` — 400과 「limit cannot be higher than 20」 |
| 데이터 수 | 아래 4절 | — |

## 4. 데이터 (실제 DB `bakerydemodb` — 읽기 전용으로 열었다)

| 항목 | 원본(셋업 직후) | 지금 | 근거(명령 → 출력) |
| --- | --- | --- | --- |
| 페이지 | 31 | 31 | `sqlite3.connect('file:bakerydemodb?mode=ro')` → `wagtailcore_page 31` |
| 이미지 | 37 | 37 | 같은 명령 → `wagtailimages_image 37` |
| 렌디션 | 39 | 39 | `wagtailimages_rendition 39` |
| 문의 제출 | 1 | 1 | `wagtailforms_formsubmission 1` |
| 검색어 기록 | 3 (fixture) | **4** | `wagtailsearch_query 4` · `wagtailsearch_querydailyhits 4`. 늘어난 1건은 2026-12-10 Claude가 원본 서버에 `/search/?q=bread`를 요청해 생긴 「bread」 기록이다 — 유저가 보는 결과는 아니다(화면에 안 나온다) |
| 스키마 | 2.16 | 2.16 그대로 | 6.0에서 없어지는 `wagtailsearch_query` 테이블이 그대로 있다(위 출력). 실제 DB는 올리지 않았다 |

## 5. 커밋

| 항목 | 원본 | 지금 | 근거(명령 → 출력) |
| --- | --- | --- | --- |
| HEAD | `e6ce35a` | `e6ce35a` | `git rev-parse HEAD "legacy-start^{commit}"` → 둘 다 `e6ce35a651f0…` |
| 커밋 | 1개 | 1개 — 기준점 · 올린 결과 커밋 없음 | `git log --oneline --all` → `e6ce35a 레거시 시작: …` 한 줄 |
| 태그 | `legacy-start` | `legacy-start`만 — 기준점 태그 없음 | `git tag -l` → `legacy-start` |
| 추적 파일 변경 | — | 없음 | `git diff --stat legacy-start` → 빈 출력 |
| 추적 안 된 파일 | — | `.claude/` · `CLAUDE.md` · `harness/` · `notes/` | `git status --porcelain` → `?? .claude/` · `?? CLAUDE.md` · `?? harness/` · `?? notes/` |

## 그 밖에 본 것

| 항목 | 결과 | 근거 |
| --- | --- | --- |
| 원본 서버 8040 | 아직 켜져 있다 — 실제 DB를 잡고 있다 | `netstat -ano` → `127.0.0.1:8040 LISTENING 11312` |

## 사람이 판단할 것

1. 완료 조건까지 남은 순서: 기준점(테스트 · 기대값을 원본에서 만들고 사람이 커밋 · 태그) → `.venv312` · 코드 · migration(DB 복사본) → 테스트 통과 → 실제 DB 백업 후 올리기 → 이 보고를 다시 쓴다.
2. `notes/keep.md` 초안을 승인할지. 승인해야 테스트를 만들 수 있다.
3. `notes/decisions.md`가 없다. 지금까지 대화에서 정한 것(가상환경 `.venv312`, 테스트 데이터는 fixture, 실제 DB는 아직 올리지 않음)을 거기 적을지.
4. 실제 DB에 늘어난 검색어 기록 「bread」 1건을 기준 데이터에 그대로 둘지.
5. 켜져 있는 8040 서버(PID 11312)를 끌지.
