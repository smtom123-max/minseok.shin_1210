# bakerydemo — 현행 판으로 올리기

Wagtail 공식 예제 빵집 사이트를 2022년 판(Wagtail 2.16 · Django 4.0 · Python 3.10)에서 **Wagtail 8.1 · Django 6 · Python 3.12**로 올린다. 올린 뒤에도 지킬 기능은 `notes/request.md`대로다. 문제 목록은 `notes/problems.md`다.

- 범위는 유저 화면(`/`)과 외부 연동 API(`/api/v2/`)다. 관리 화면(`/admin/`)은 범위에 넣지 않는다.

## 폴더

| 폴더 | 역할 | Claude 권한 |
|---|---|---|
| `notes/` | 메모: 요청 · 지킬 기능 체크리스트 · 차이 분석 · 문제 기록 | 묻지 않고 쓴다 |
| `tests/expected/` | 기대값: 원본 사이트가 실제로 낸 결과 | 고치지 않는다 |
| `requirements/` | 설치할 패키지와 판 범위 | 고치기 전에 묻는다 |
| `.claude/` | 스킬 · 권한 설정 | 고치기 전에 묻는다 |
| 그 밖(`bakerydemo/` 앱 코드 등) | 앱 코드 · 설정 | 규칙을 두지 않는다 |

## 실행 환경

가상환경을 활성화하지 않고 가상환경의 Python을 직접 부른다. 명령은 이 저장소 폴더(`bakerydemo`)에서 실행한다.

| OS · 셸 | 앱 Python |
|---|---|
| Windows PowerShell · cmd | `.\.venv\Scripts\python.exe` |
| Windows Git Bash | `.venv/Scripts/python.exe` |

| 하는 일 | 명령 (Windows) |
|---|---|
| 서버 | `.\.venv\Scripts\python.exe manage.py runserver 8040` |
| 테스트 | `.\.venv\Scripts\python.exe manage.py test` |

- 답과 보고는 한국어로 쓴다.

## 보고 형식

1. 결론 한 줄
2. 근거가 있는 표: 항목 | 결과 | 근거(파일:줄 · 명령 출력 · 공식 문서)
3. 사람이 판단할 것

- 직접 확인하지 못한 것은 「추측」이라고 쓴다.

## 공통 규칙

- 목표 판으로 한 번에 올린다.
- 테스트가 실패하면 테스트와 기대값(`tests/expected/`)은 그대로 두고 멈춘 뒤 보고한다.
- 커밋과 태그는 사람이 한다. 요청받지 않으면 `git commit` · `git tag`를 하지 않는다.
