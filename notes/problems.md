# 문제 기록 — bakerydemo를 Wagtail 8.1 · Django 6 · Python 3.12로 올리기 (초안)

- 작성: 2026-12-10 · 상태: **초안** — 무엇을 올릴지는 사람이 고른다
- 기준: `notes/request.md`(목표와 유지할 기능 여덟 줄)
- 주의: 이 초안을 쓸 때 `notes/gap.md`와 `notes/keep.md`가 없었다. 그래서 대화에서 정리한 **차이 분석표(P·C·T·F·D 줄)**를 gap.md로, **유지 기능 체크리스트(A~J와 보강분)**를 keep.md로 보고 썼다. 두 파일이 생기면 줄 번호를 맞춰 다시 본다.
- 올린 기준: ① 올리기를 막는 줄(설치·시작·migrate가 멈춤) ② 체크리스트의 기능을 깨뜨릴 수 있는 줄. 운영 배포만 막는 줄과 위험이 없다고 확인한 줄은 맨 아래 「올리지 않은 줄」에 모았다.
- 표기: 「추측」은 직접 확인하지 못한 판단이다. 확인 명령은 `bakerydemo` 폴더의 명령 창(cmd)에서 치는 것을 기준으로 썼다.

---

## 얽힘 — 함께 풀어야 하는 묶음

| 묶음 | 문제 | 왜 함께인가 |
|---|---|---|
| **A. 판 올리기 한 덩어리** | PRB-01 ~ PRB-09 | 판 번호가 서로 묶여 하나만 올릴 수 없다. Python 3.12는 Django 6이, Django 6은 Wagtail 8.1이, Wagtail 8.1은 새 import 경로·패널·StreamField migration을 요구한다. wagtailfontawesome·modeladmin·debug-toolbar는 옛 판이 남아 있으면 서버가 뜨지 않는다. |
| **B. 데이터 이전** | PRB-09 → PRB-10 → PRB-14 · PRB-15 · PRB-18 | StreamField migration(09)이 있어야 한 번에 migrate(10)를 시도할 수 있고, migrate가 끝나야 본문·검색어 기록·저장된 문의가 그대로인지 볼 수 있다. |
| **C. 검색** | PRB-08 · PRB-13 · PRB-15 | 검색어 기록 모델이 옮겨지고(08), 검색 엔진이 바뀌어 색인을 다시 만들어야 하며(13), 옛 기록을 옮겨야 한다(15). |
| **D. 아이콘** | PRB-03 ↔ PRB-12 | wagtailfontawesome을 빼거나 바꾸는 방식(03)이 푸터·브레드크럼 아이콘(12)을 결정한다. |
| **E. 초기 데이터** | PRB-11 ← PRB-06 · PRB-08 | 초기 데이터 명령은 import 경로(06)와 검색어 기록 모델 이동(08)이 풀려야 고칠 수 있다. |

---

## 확인 전 준비 — 원본 결과를 먼저 저장한다

PRB-12 ~ PRB-21은 "원본과 같다"를 확인하므로, **올리기 전에** 원본 서버(8040)에서 결과를 남겨 둬야 비교할 수 있다(4번 캡쳐 ① 기능을 먼저 고정).
- 화면 HTML·캡쳐: `/` · `/breads/` · `/locations/london/` · `/blog/` · `/blog/wild-yeast/` · `/blog/tags/baking/` · `/gallery/` · `/about/` · `/contact-us/` · `/search/?q=bread`
- API JSON: `/api/v2/pages/?limit=20` · `?limit=20&offset=20` · `/api/v2/pages/60/` · `/api/v2/images/` · `/api/v2/documents/` · `/api/v2/pages/find/?html_path=/blog/`
- 문의를 한 번 보내고 서버 창에 찍힌 메일
- DB 복사본(`bakerydemodb`)과 수: 페이지 31(API 30) · 이미지 37 · 렌디션 39 · 문의 1 · 검색어 4

---

## A. 올리기를 막는 문제

### PRB-01 Python이 3.10이다
- 종류: 막음 · 묶음 A
- 근거: 지금 `.venv`는 Python 3.10.22다. Django 6.0은 "supports Python 3.12, 3.13, and 3.14"다 [D6.0]. Wagtail 8.1은 Python 3.11~3.15를 지원한다 [UP].
- 완료 상태: 새 가상환경이 Python 3.12다.
- 확인: `.venv\Scripts\python.exe --version` → `Python 3.12.x`

### PRB-02 Django·Wagtail과 딸린 패키지 판이 2022년 범위에 묶여 있다
- 종류: 막음 · 묶음 A (PRB-01과 반드시 같이)
- 근거:
  - `requirements/base.txt:1` `Django>=4.0,<4.1` · `:3` `wagtail>=2.16,<2.17`
  - wagtail 2.16.3이 요구하는 범위(`.venv` METADATA): `Django<4.1` · `Pillow<10.0.0` · `django-taggit<3.0` · `Willow<1.5` · `django-filter<22` · `beautifulsoup4<4.10` · `telepath<1` · `django-treebeard<5.0` · `django-modelcluster<6.0`
  - wagtail 8.1.1이 요구하는 범위: `Django>=5.2` · `django-taggit>=5.0,<7` · `djangorestframework>=3.18.0,<4.0` · `Willow[heif]>=1.11.0,<2` · `Pillow>=9.1.0` [PyPI-W]. 8.1이 지원하는 Django는 5.2·6.0·6.1이다 [UP].
  - Pillow 9.3~9.5는 Python 3.12를 지원하지 않는다. 10.1부터 지원한다 [Pillow].
- 완료 상태: django 6.0.x · wagtail 8.1.x · pillow ≥10.1 · django-taggit 5~6 · djangorestframework ≥3.18 · willow ≥1.11이 설치되어 있고, 충돌이 없다.
- 확인: `py -3.12 ..\setup\kituv.py pip list -p .venv`로 판을 본다. `py -3.12 ..\setup\kituv.py pip check -p .venv`가 "All installed packages are compatible"이다.

### PRB-03 wagtailfontawesome가 새 판에서 동작하지 않는다 (setuptools 81 고정의 원인)
- 종류: 막음 · 묶음 A · 묶음 D
- 근거:
  - `requirements/base.txt:4` · `bakerydemo/settings/base.py:65` · `bakerydemo/templates/includes/head.html:30-31`(`{% load wagtailfontawesome %}` `{% fontawesome_css %}`). 모든 화면이 이 파일을 포함한다.
  - 패키지 코드 `.venv/Lib/site-packages/wagtailfontawesome/wagtail_hooks.py:2`가 `from pkg_resources import parse_version`을, `:10-11`이 `from wagtail.core import hooks`를 import한다. `wagtail.core`는 5.0에서 제거됐다 [W5.0].
  - `setup/lock-2022.txt` 주석: "setuptools==81.0.0: 이 버전이 있어야 2022 원본 서버가 뜬다". `.venv`에서 `pkg_resources`를 쓰는 패키지는 이것뿐이다.
  - 「추측」 새 판이나 대체 판이 있는지는 확인하지 못했다(PyPI 접근 차단). 새 setuptools와 Python 3.12 가상환경에 `pkg_resources`가 없다는 것도 확인하지 못했다.
- 완료 상태: 프로젝트가 wagtailfontawesome와 setuptools 고정 없이 뜨고, 아이콘은 다른 방식으로 나온다(PRB-12).
- 확인: `git grep -n fontawesome -- bakerydemo`가 0줄이거나 대체 방식만 나온다. 서버를 켜고 `/`가 200이다(템플릿 오류 없음).

### PRB-04 django-debug-toolbar 3.8.1이 Django 6을 지원하지 않는다
- 종류: 막음 · 묶음 A
- 근거: `requirements/base.txt:5` `<4` · `bakerydemo/settings/base.py:66,78` · `bakerydemo/urls.py:5,24`(조건 없이 import하고 URL에 연결). 3.8.1의 분류자는 Django 3.2·4.0·4.1이고, 9.0.0은 Django 5.2·6.0·6.1이다 [PyPI-DDT]. 「추측」 Django 6을 처음 지원한 판은 확인하지 못했다.
- 완료 상태: Django 6을 지원하는 판이거나 빠져 있고, 검사를 통과한다.
- 확인: `.venv\Scripts\python.exe manage.py check` → "System check identified no issues"

### PRB-05 modeladmin이 Wagtail 본체에서 빠졌다
- 종류: 막음 · 묶음 A (관리 화면은 범위 밖이지만, hook import가 실패하면 서버 시작이 막힌다)
- 근거: `bakerydemo/settings/base.py:57` · `bakerydemo/base/wagtail_hooks.py:1-2`. "The `wagtail.contrib.modeladmin` app has been removed", 외부 패키지 `wagtail-modeladmin`으로 이동했다 [W6.0]. 「추측」 그 패키지가 8.1을 지원하는지는 확인하지 못했다.
- 완료 상태: modeladmin 없이(또는 지원 패키지로) 서버가 뜬다.
- 확인: `git grep -n "contrib.modeladmin" -- bakerydemo`가 0줄이고, `manage.py check`를 통과한다.

### PRB-06 `wagtail.core` 경로를 쓴다 (코드 10곳 + migration 8개)
- 종류: 막음 · 묶음 A · 묶음 E
- 근거:
  - 코드: `bakerydemo/urls.py:9` · `base/models.py:16-17` · `base/blocks.py:3` · `blog/models.py:14-15` · `breads/models.py:10-11` · `locations/models.py:9,11` · `search/views.py:5` · `base/templatetags/navigation_tags.py:3` · `base/management/commands/load_initial_data.py:8` · `settings/base.py:60`
  - migration: `base`, `blog`, `breads`, `locations`의 `migrations/0001_initial.py`와 `0002`·`0003_auto_20170329_0055.py`(`import wagtail.core.blocks` · `wagtail.core.fields`). 이 import 때문에 `migrate`도 멈춘다.
  - 3.0에서 `wagtail`로 옮겨졌고 [W3.0], 5.0에서 "The modules `wagtail.core` … are removed" [W5.0].
- 완료 상태: `wagtail.core`를 참조하는 곳이 없다.
- 확인: `git grep -n "wagtail\.core" -- bakerydemo`가 0줄이다.

### PRB-07 `edit_handlers`와 옛 패널을 쓴다
- 종류: 막음 · 묶음 A
- 근거:
  - import: `base/models.py:8,19` · `blog/models.py:13,16,18` · `breads/models.py:7,14` · `locations/models.py:10,13`
  - 사용처: `base/models.py:60,129-130,253,261,265,320-321,356-357` · `blog/models.py:38,82-83,156` · `breads/models.py:127-128,174` · `locations/models.py:123,169-170`
  - 3.0에서 `FieldPanel`로 대체하라고 했고 [W3.0], 5.0에서 제거됐다 [W5.0].
  - `blog/models.py:38`(SnippetChooserPanel)은 블로그 작성자 연결 자리다.
- 완료 상태: 옛 패널이 없고, 모델 import가 성공한다.
- 확인: `git grep -nE "edit_handlers|StreamFieldPanel|ImageChooserPanel|SnippetChooserPanel" -- bakerydemo`가 0줄이고, `manage.py check`를 통과한다.

### PRB-08 검색어 기록 모델 `Query`의 import 경로가 옮겨졌다
- 종류: 막음 · 묶음 A · 묶음 C · 묶음 E
- 근거: `bakerydemo/search/views.py:6,39-42`. 5.0에서 `wagtail.contrib.search_promotions`로 이동했고 [W5.0], 6.0부터는 그쪽에만 있다 [W6.0]. 앱은 이미 설치되어 있다(`settings/base.py:44`).
- 완료 상태: 검색 화면이 새 경로로 기록하고 오류가 없다.
- 확인: `git grep -n "wagtail.search.models" -- bakerydemo`가 0줄이고, `/search/?q=bread`가 200이다.

### PRB-09 StreamField 7곳에 migration이 필요하다
- 종류: 막음 · 묶음 A · 묶음 B
- 근거: `base/models.py:124,174,306,350` · `blog/models.py:70` · `breads/models.py:101` · `locations/models.py:142`. 3.0은 "`use_json_field=True` … generate and run migrations"라고 했고 [W3.0], 5.0에서 필수가 됐으며 [W5.0], 6.0부터는 이 인자가 효과가 없다 [W6.0]. 「추측」 앱마다 AlterField migration이 생긴다.
- 완료 상태: 모델과 migration이 일치한다.
- 확인: `manage.py makemigrations --check --dry-run` → "No changes detected"

### PRB-10 2.16에서 8.1로 한 번에 migrate가 되는지 모른다
- 종류: 막음 가능성 높음 · 묶음 B
- 근거: 공식 문서는 "We recommend upgrading one feature release at a time"라고 권하고, `makemigrations`는 "liable to fail if too many schema changes happen in one go"라고 한다 [UP]. 중간에 데이터 migration이 줄줄이 실행된다: PageRevision→Revision [W4.0], form_data→JSON [W3.0], StreamField→JSON(PRB-09). 「추측」 한 번에 되는지는 확인하지 못했다.
- 완료 상태: 기존 DB 복사본이 오류 없이 최신 스키마가 되고, 페이지·이미지 수가 같다. 막히면 기준점으로 돌아가 판을 나눠 올린다(4번 캡쳐 ③).
- 확인: **DB 복사본에서** `manage.py migrate`가 오류 없이 끝나고, `manage.py showmigrations`가 전부 `[X]`다. `/api/v2/pages/`의 `total_count`가 30, `/api/v2/images/`가 37이다.

### PRB-11 초기 데이터 명령이 새 DB를 만들지 못한다
- 종류: 막음(새 DB를 만들 때만 · 기존 DB migrate 경로에는 영향 없음) · 묶음 E
- 근거: `base/management/commands/load_initial_data.py:8`(`wagtail.core`). `base/fixtures/bakerydemo.json`에 `wagtailsearch.query` 3건과 `wagtailsearch.querydailyhits` 3건이 있다. 이 모델들은 옮겨졌다 [W5.0].
- 완료 상태: 빈 DB에서 초기 데이터를 다시 깔 수 있다.
- 확인: 빈 DB 복사본에서 `manage.py migrate` 후 `manage.py load_initial_data`가 "Awesome. Your data is loaded!"로 끝난다.

---

## B. 체크리스트의 기능을 깨뜨릴 수 있는 문제

### PRB-12 공통 아이콘(푸터 3개 · 브레드크럼 홈)이 사라지거나 바뀔 수 있다
- 종류: 위험 높음 · 묶음 D
- 걸리는 기능: 공통(푸터 · 브레드크럼) · "화면이 원본과 같다"
- 근거: `bakerydemo/templates/includes/footer.html:10-27`(`fa fa-github` · `fa-twitter` · `fa-link`) · `bakerydemo/templates/tags/breadcrumbs.html:11`(`fa fa-home`). PRB-03을 푸는 방식에 따라 결과가 갈린다.
- 완료 상태: 아이콘 네 개가 원본과 같은 자리·모양으로 보인다.
- 확인: 브라우저에서 `/`와 `/breads/`를 열어 원본 캡쳐와 비교한다.

### PRB-13 검색 결과가 달라질 수 있다
- 종류: 위험 중간 · 묶음 C
- 걸리는 기능: 검색 — 맞는 글 · 빵 · 매장이 나온다
- 근거: `bakerydemo/search/views.py:24-35` · `settings/base.py:179-181`. 7.2부터 "search mechanism is now handled by the external Django Modelsearch library"다 [W7.2]. 색인은 `update_index`로 만든다(`load_initial_data.py:42`). 「추측」 매칭 결과가 달라질 수 있다. 순서는 `filter(id__in=…)` 기준 트리 순서라, 매칭이 같으면 유지된다.
- 완료 상태: 같은 검색어에 원본과 같은 결과(유형 · 제목 · 순서)가 나온다.
- 확인: `manage.py update_index`를 실행한 뒤 `/search/?q=bread`, `?q=london`, `?q=chocolate`를 원본과 비교한다. 원본 `q=bread`는 Bread: Bagel, Black bread가 먼저 나오고 Blog post가 이어진다.

### PRB-14 본문(StreamField)이 변환 중에 바뀌거나 사라질 수 있다
- 종류: 위험 중간 · 묶음 B
- 걸리는 기능: 블로그 · 빵 · 매장 · 홈 · 문의 · 소개의 본문 · 데이터
- 근거: PRB-09 migration이 text를 JSON으로 바꾼다. 실제 블록은 37개다(paragraph 24 · image 9 · heading 3 · quote 1, DB에서 셈).
- 완료 상태: 본문 블록 수와 내용이 원본과 같다.
- 확인: `/blog/wild-yeast/`, `/locations/london/`, `/about/`, `/`의 본문 HTML을 원본과 비교한다.

### PRB-15 검색어 기록이 옮겨지지 않을 수 있다 (화면에 안 보이는 결과)
- 종류: 위험 중간 · 묶음 B · 묶음 C
- 걸리는 기능: 검색 — 검색할 때마다 검색어가 기록된다
- 근거: `bakerydemo/search/views.py:39-42`. 5.0 노트는 "run the management command to move these records"라고 하고, 그 명령은 `copy_daily_hits_from_wagtailsearch`다 [W5.0]. 지금 DB의 검색어는 4건이다(chocolate · london · circus는 2019년, bread는 2026-12-10 확인 중 생김).
- 완료 상태: 옛 기록이 새 모델에 있고, 새 검색이 기록된다.
- 확인: 위 명령을 실행한 뒤 `manage.py shell -c "from wagtail.contrib.search_promotions.models import Query; print(Query.objects.count())"`가 원본 수와 같다. 검색을 한 번 더 하면 hits가 늘어난다.

### PRB-16 외부 연동 API 응답의 항목 이름·값이 달라질 수 있다
- 종류: 위험 중간 「추측」
- 걸리는 기능: 외부 연동 API — `/api/v2/pages/` 응답의 항목 이름과 값이 그대로다
- 근거: `bakerydemo/api.py:1-17`. 6.0~7.3 노트에는 응답 필드 변경이 없다. 8.0에 rich text 직렬화가 추가됐고 [W8.0], 8.1은 "From Wagtail 8.2 … deprecation warnings"라고 예고한다 [W8.1]. 3.0~5.x의 API 변경과 DRF 3.15→3.18 영향은 확인하지 못했다.
- 완료 상태: 원본과 같은 키와 값이 나온다. pages `total_count` 30 · images 37 · documents 0 · limit 21이면 400 · `find`는 302이고, `html_url` 호스트는 `127.0.0.1:8000`이다.
- 확인: 준비에서 저장한 JSON과 올린 뒤의 JSON을 비교한다.

### PRB-17 문의 이메일의 내용이 달라질 수 있다 (화면에 안 보이는 결과)
- 종류: 위험 중간 「추측」
- 걸리는 기능: 문의 — 보내면 메일이 간다
- 근거: `bakerydemo/base/models.py:342,360-366` · `settings/dev.py:5`(콘솔로 출력). Django 6.0에서 이메일 API가 바뀌었다(`EmailMessage.message()`의 반환 타입) [D6.0]. 8.1에 폼 메일 관련 수정이 있다 [W8.1]. 본문 형식이 바뀌는지는 확인하지 못했다.
- 완료 상태: To `us@example.com` · From `you@example.com` · Subject "Contact message from Wagtail Demo site" · 본문 항목이 원본과 같다.
- 확인: `/contact-us/`에서 문의를 보내고, 서버 창에 찍힌 메일을 원본과 비교한다.

### PRB-18 이미 저장된 문의 데이터가 변환 중에 깨질 수 있다
- 종류: 위험 중간 · 묶음 B
- 걸리는 기능: 문의 — 보낸 문의가 저장된다 · 데이터
- 근거: form_data가 TextField에서 JSONField로 바뀐다 [W3.0]. 지금 DB에 1건이 있고, 값은 문자열(`str`)이다.
- 완료 상태: 기존 1건을 그대로 읽을 수 있고, 새 문의가 저장된다.
- 확인: `manage.py shell -c "from wagtail.contrib.forms.models import FormSubmission; print([s.get_data() for s in FormSubmission.objects.all()])"`로 기존 내용이 같은지 보고, 하나를 보낸 뒤 개수가 늘었는지 본다.

### PRB-19 날짜·시각 표시 형식이 달라질 수 있다
- 종류: 위험 낮음 「추측」
- 걸리는 기능: 매장 영업시간 · 블로그 게시일
- 근거: `bakerydemo/settings/base.py:152` `USE_L10N = True`. "The `USE_L10N` setting is removed" [D5.0]. 지금도 True라 형식이 그대로일 거라 보지만 확인하지 못했다. 표시 위치는 `templates/locations/location_page.html:44-58`이다.
- 완료 상태: `/locations/london/`이 `MON: 6 a.m. - 8 p.m.` 꼴이고, 블로그 게시일 형식이 원본과 같다.
- 확인: 두 화면을 원본과 비교한다.

### PRB-20 이미지 렌디션이 새로 만들어지면 화질·파일 이름이 달라질 수 있다
- 종류: 위험 낮음~중간 「추측」
- 걸리는 기능: "화면이 원본과 같다" · 데이터(이미지)
- 근거: `templates/base/home_page.html:31,49,87,112` · `templates/tags/gallery.html:4`. 7.3에서 `WAGTAILIMAGES_JPEG_QUALITY`가 85에서 76으로 바뀌었고, "newly-generated images only"에 적용된다 [W7.3]. 이미지 37개는 모두 jpg·jpeg이고, 렌디션은 39개다. 렌디션을 다시 만드는지는 확인하지 못했다.
- 완료 상태: 이미지가 원본과 같게 보이고, 원본 이미지 수가 37이다.
- 확인: 홈과 `/gallery/`를 원본 캡쳐와 비교한다. 렌디션 수가 39에서 늘었는지 shell로 본다(`from wagtail.images.models import Rendition; print(Rendition.objects.count())`).

### PRB-21 문의 폼 HTML에 속성이 더해진다
- 종류: 위험 낮음
- 걸리는 기능: 문의 — 폼 필드 다섯 개와 오류 표시(화면은 같고, HTML을 그대로 비교하는 테스트만 걸림)
- 근거: `templates/base/form_page.html:37-48`. Django 5.0부터 위젯에 "`aria-describedby`"와 "`aria-invalid="true"`"가 붙는다 [D5.0].
- 완료 상태: 화면이 같고, 테스트가 이 속성 차이를 어떻게 다룰지 정해져 있다.
- 확인: `/contact-us/`를 원본과 비교한다. 잘못 입력해 오류 화면도 비교한다.

---

## 올리지 않은 줄

| 줄 | 내용 | 올리지 않은 이유 |
|---|---|---|
| P13 | django-dotenv 1.4.1 | 기능과 상관없고, 막는다는 근거가 없다(「추측」 위험 낮음). |
| P14 | 운영 배포 의존성(elasticsearch 5.5.3 · whitenoise 5.0 · psycopg2<3 · Docker python 3.9 · runtime 3.10.2) | 운영 배포만 막고, 로컬 올리기와 유지 기능에는 영향이 없다. |
| C11 | `BASE_URL`(`settings/dev.py:8`) | 관리자 알림 메일 설정이라 범위 밖이다. "no longer recognized"일 뿐 시작을 막지 않는다. |
| C12 | `STATICFILES_STORAGE` · `DEFAULT_FILE_STORAGE`(`settings/production.py:92,101,110`) | 운영 설정만 걸린다. |
| C13 | 검색 필드 선언 | 6.0에서 제거된 `partial_match`를 쓰지 않는다. 위험이 없다. |
| C14 | `DEFAULT_AUTO_FIELD`(`settings/base.py:91`) | `AutoField`로 명시돼 있어 Django 6의 기본값 변경과 상관없다. |
| C15 | 매장 영업 판정 · 블로그 태그 라우트 · 메뉴 태그 | 6.0~8.1 노트에 관련 변경이 없다. import 경로는 PRB-06·07에서 풀린다. ※ 화·목 영업 상태 버그(`locations/choices.py:4,6` vs `locations/models.py:185-198`)는 올리기와 무관한 원본 버그라 별도로 정한다. |
| T5 | `{% wagtailuserbar %}`(`templates/base.html:8`) | 로그인한 편집자에게만 보여 유저 기능 범위 밖이다. |
| F1 | jQuery 1.12.4 · bootstrap.js 3.3.7(☰ 메뉴) | 정적 파일이라 판 올리기로는 깨지지 않는다. 지원이 끝난 JS 문제는 이번 목표 밖이다. |
| F2 | Google Maps JS | 백엔드 판과 무관하다. |
| D6 | PageRevision → Revision [W4.0] | 화면과 API에 나오지 않는다(관리 기능). 변환 실패는 PRB-10에서 드러난다. |
| D7 | 로케일 · 비공개 컬렉션 · 임베드 | 로케일이 `en` 하나뿐이고, 컬렉션 제한 0건, EmbedBlock 사용 0건, 임베드 캐시 0건이라 8.0·8.1·oEmbed 변경이 걸리지 않는다. |
| D8 | API `html_url` 호스트 | DB Site 값(`127.0.0.1:8000`)을 따르며 판과 무관하다(「추측」). PRB-16 확인에 포함된다. |
| D9 | 기준값(페이지 30 · 이미지 37 · 문서 0 · 렌디션 39) | 문제가 아니라 비교 기준이다. 「확인 전 준비」로 옮겼다. |

---

## 문서 약칭
- [UP] https://docs.wagtail.org/en/stable/releases/upgrading.html
- [W3.0] [W4.0] [W5.0] [W6.0] [W7.2] [W7.3] [W8.0] [W8.1]: `https://docs.wagtail.org/en/stable/releases/<판>.html`
- [D5.0] [D6.0]: `https://docs.djangoproject.com/en/6.0/releases/<판>/`
- [PyPI-W] https://pypi.org/pypi/wagtail/json (8.1.1)
- [PyPI-DDT] https://pypi.org/project/django-debug-toolbar/ (9.0.0 · 3.8.1)
- [Pillow] https://pillow.readthedocs.io/en/stable/installation/python-support.html
