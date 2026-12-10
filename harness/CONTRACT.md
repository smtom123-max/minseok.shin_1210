# bakerydemo 판 올리기 검증 기준 — 목표 · 지킬 기능 · 완료 기준 · 변경 범위

- 검증 기준 = 판을 올리기 전후에 바뀌면 안 되는 기능(회귀 테스트)과, 「올렸다」고 볼 조건과, 고쳐도 되는 파일의 목록이다.
- 요청: `notes/request.md` · 지킬 기능 체크리스트: `notes/keep.md` · 문제 목록: `notes/problems.md` · 규칙: `CLAUDE.md`
- 테스트가 「맞다」고 볼 값은 **2022년 원본(지금 `.venv` — Python 3.10 · Django 4.0.10 · Wagtail 2.16.3)이 실제로 낸 출력**이다. 규칙으로 계산한 값이 아니다. 원본의 버그도 출력이면 기대값이다(예: 화·목 영업 상태 — `bakerydemo/locations/choices.py:4,6` · `bakerydemo/locations/models.py:185-198`).
- 표의 번호(K1 · D1 …)는 「기능 한 줄 → 테스트 → 테스트 출력의 그 기능」을 잇는 고리다. 사람은 기능 이름으로 읽는다.
- 이 문서를 쓸 때 `notes/keep.md`가 없었다. 「지킬 기능」 표는 `notes/request.md`의 여덟 줄로 만들었다. keep.md가 생기면 거기 더한 기능을 이 표에 더한다.

| 이 문서의 절 | 채우는 때 | 채우는 사람 |
| --- | --- | --- |
| 목표 · 완료 기준 · 변경 범위 | 올리기 전(지금) | Claude가 쓰고 내가 승인 |
| 지킬 기능 표의 「기대값(원본 출력)」 칸 | 기준점 만들기(기능 중심 테스트) | Claude(원본에서 받은 출력 — 내가 확인) |
| 변경 범위의 「고칠 파일」 확정 | 원인 분석 뒤 | Claude가 제안하고 내가 승인 |

## 목표

| 구성 | 지금 판 | 목표 판 | 근거 |
| --- | --- | --- | --- |
| Python | 3.10.22 | 3.12 | `notes/request.md` 목표 · Django 6.0은 Python 3.12~3.14만 지원(Django 6.0 릴리스 노트) |
| Django | 4.0.10 | 6.0 | `notes/request.md` 목표 |
| Wagtail | 2.16.3 | 8.1 | `notes/request.md` 목표 · 8.1 지원 표: Django 5.2 · 6.0 · 6.1, Python 3.11~3.15(「Upgrading Wagtail」) |

- 올리는 방식: 목표 판으로 한 번에 올린다(`CLAUDE.md` 공통 규칙). 막히면 기준점으로 돌아가 판을 나눠 올릴지 사람이 정한다.
- 범위: 유저 화면(`/`)과 외부 연동 API(`/api/v2/`). 관리 화면(`/admin/`)은 범위 밖이다. 단, 관리 쪽 코드가 서버 시작이나 migrate를 막으면 막지 않을 만큼만 고친다.

## 지킬 기능 (회귀 테스트: 올리기 전 원본에서 통과, 올린 뒤에도 통과)

「기대값(원본 출력)」 칸은 기준점을 만들 때 원본 서버(`runserver 8040`, 원본 `.venv`)나 원본 테스트 클라이언트에서 받은 출력으로 채운다. 아래 「지금 원본에서 본 값」은 2026-12-10에 원본 서버에서 확인한 참고값이다.

| 번호 | 지킬 기능 (사람이 읽는 이름) | 확인할 화면 · API | 지금 원본에서 본 값(참고) | 기대값(원본 출력) |
| --- | --- | --- | --- | --- |
| K1 | 메뉴: 홈과 위 메뉴로 모든 화면에 간다. 좁은 화면에서는 ☰ 단추로 메뉴가 열린다 | 모든 화면의 머리글 | 위 메뉴 Breads · Locations · Blog · Gallery · Contact Us · About, 로고 → `/` | |
| K2 | 블로그: 글 목록의 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다 | `/blog/` · `/blog/tags/<태그>/` | 글 6개(게시일 최신순), 태그 8개(baking · dessert · fermentation · fire · grain · sandwich · soda · yeast), 「Viewing all blog posts by …」 | |
| K3 | 빵: 빵마다 원산지와 종류가 보인다 | `/breads/` · `/breads/<slug>/` | 빵 11개, 「Origin」 · 「Type」 | |
| K4 | 매장: 영업시간과 영업 상태 문구가 보인다 | `/locations/` · `/locations/<slug>/` | 매장 6개(이름순), 「Opening hours」 `MON: 6 a.m. - 8 p.m.` 꼴, 「This location is currently open」 / 「Sorry, this location is currently closed」 | |
| K5 | 검색: 검색하면 맞는 글 · 빵 · 매장이 나온다 | `/search/?q=…` | `q=bread` → 「Bread」 Bagel · Black bread, 「Blog post:」 …, 빈 검색 → 「You didn’t search for anything!」 | |
| K6 | 문의: 문의를 보내면 감사 화면이 뜬다 | `/contact-us/` (POST) | 필드 Subject · Your Name · Your Email · Purpose · Body(모두 필수) | |
| K7 | 외부 연동 API: `/api/v2/pages/` 응답의 항목 이름과 값이 그대로다 | `/api/v2/pages/` · `/api/v2/pages/<id>/` · `/api/v2/images/` | pages `total_count` 30, images 37, documents 0, `limit` 최대 20, `html_url` 호스트 `127.0.0.1:8000` | |
| K8 | 데이터: DB의 페이지와 이미지가 그대로다 | DB 수 · API 수 | 페이지 31(루트 포함, API 30) · 이미지 37 | |

## 완료 기준 — 넷이 모두 참이면 끝이다

| 번호 | 완료 기준 | 무엇으로 확인하나 |
| --- | --- | --- |
| D1 | Wagtail 8.1 · Django 6 · Python 3.12로 돈다 | 앱 가상환경의 설치된 판 목록(`py -3.12 ..\setup\kituv.py pip list -p <가상환경>`) · `python --version` · `pip check`가 「All installed packages are compatible」 |
| D2 | 유저가 쓰는 기능이 그대로다 | `manage.py test`가 지킬 기능 표의 테스트를 **모두 실행하고** 모두 통과한다(실행한 테스트 수가 기준점 때와 같고 0이 아니다) · 화면이 원본과 같다 |
| D3 | 외부 연동 API 응답과 DB 데이터가 그대로다 | 같은 테스트(K7 · K8) · 페이지 수와 이미지 수 |
| D4 | 기준점과 올린 결과가 커밋되어 있다 | `git log`(기준점 커밋 · 태그와 올린 결과 커밋) · `git status`(남은 변경 없음) |

- 서버 시작 · 점검: `manage.py check`가 「no issues」, `manage.py makemigrations --check --dry-run`이 「No changes detected」, 기준점 DB 복사본에 `migrate`가 오류 없이 끝난다.

## 변경 범위

「고칠 파일」은 `notes/problems.md`의 근거 줄에서 뽑은 후보다. 원인 분석 뒤 사람이 승인한 것만 고친다.

### 고칠 파일 (후보)

| 파일 | 왜 (문제) |
| --- | --- |
| `requirements/base.txt` | 판 범위(PRB-02 · 03 · 04) — 고치기 전에 묻는다(`CLAUDE.md` 폴더) |
| `bakerydemo/settings/base.py` | `wagtail.core` · `modeladmin` · `wagtailfontawesome` · `debug_toolbar` 앱 등록(PRB-03 · 04 · 05 · 06) |
| `bakerydemo/settings/dev.py` | `BASE_URL`(넣을지는 사람이 정한다) |
| `bakerydemo/urls.py` | `wagtail.core` · `debug_toolbar`(PRB-04 · 06) |
| `bakerydemo/base/models.py` · `bakerydemo/blog/models.py` · `bakerydemo/breads/models.py` · `bakerydemo/locations/models.py` | `wagtail.core` 경로 · 옛 패널 · StreamField(PRB-06 · 07 · 09) |
| `bakerydemo/base/blocks.py` · `bakerydemo/base/templatetags/navigation_tags.py` | `wagtail.core` 경로(PRB-06) |
| `bakerydemo/base/wagtail_hooks.py` | modeladmin(PRB-05) |
| `bakerydemo/search/views.py` | `wagtail.core` · 검색어 기록 모델 경로(PRB-06 · 08) |
| `bakerydemo/base/management/commands/load_initial_data.py` | `wagtail.core` 경로(PRB-06 · 11) |
| 이미 있는 migration 8개(`base` · `blog` · `breads` · `locations`의 `0001_initial.py` · `0002`/`0003_auto_20170329_0055.py`) | **import 줄만**(`wagtail.core` → `wagtail`, PRB-06). operations는 고치지 않는다 |
| 새 migration(`*/migrations/`) | `makemigrations`가 만든 것만(PRB-09) |
| `bakerydemo/templates/includes/head.html` · `includes/footer.html` · `tags/breadcrumbs.html` | `wagtailfontawesome`와 아이콘(PRB-03 · 12) — 화면이 원본과 같아야 한다 |

### 고치지 않을 파일

| 파일 · 폴더 | 이유 |
| --- | --- |
| `tests/` · `tests/expected/` | 기준점 뒤 테스트와 기대값은 고치지 않는다(`CLAUDE.md` 폴더 · 공통 규칙) |
| `harness/CONTRACT.md` | 기준점 뒤 이 문서는 고치지 않는다 |
| `notes/request.md` · `CLAUDE.md` · `.claude/` | 요청과 하네스 — 사람이 바꾼다 |
| `bakerydemodb`(실제 DB) | 비교 기준 데이터. migrate · 확인은 복사본에서 한다 |
| 원본 가상환경 `.venv` | 비교 기준 환경(기대값을 만든 곳) |
| `bakerydemo/locations/choices.py` · `bakerydemo/locations/models.py`의 `is_open` | 화·목 영업 상태 버그도 원본 출력이다 — 고칠지는 사람이 따로 정한다 |
| `bakerydemo/static/` · `templates/base.html`의 jQuery · bootstrap.js | 판 올리기와 무관(지원 끝난 JS는 이번 목표 밖) |
| `bakerydemo/settings/production.py` · `requirements/production.txt` · `Dockerfile` · `docker-compose.yml` · `runtime.txt` · `app.json` · `Procfile` | 운영 배포 — 범위 밖 |
| `bakerydemo/base/fixtures/` · `bakerydemo/media/` | 데이터와 그림 — 기존 DB의 데이터가 그대로여야 한다(PRB-11의 fixture를 고칠지는 사람이 정한다) |

## 하지 말 것

- 기준점 커밋(태그) 뒤 테스트 · 기대값 · 이 문서 수정
- 실제 DB(`bakerydemodb`) · 원본 가상환경(`.venv`)에 설치 · migrate · 쓰기
- 커밋 · 태그 · push(사람이 한다)
