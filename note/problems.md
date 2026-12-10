# 문제 기록 (초안) — bakerydemo를 Wagtail 8.1 · Django 6 · Python 3.12로 올리기

초안이다. 무엇을 올릴지는 사람이 고른다. 코드는 고치지 않았다.

## 읽기 전에

- **입력 파일.** `notes/gap.md`와 `notes/keep.md`는 저장소에 없다. 폴더 이름도 `note/`(단수)이고 `note/request.md`만 있다.
  - gap 자리에는 이 대화에서 만든 차이 분석 표를 썼다.
  - keep 자리에는 같은 대화의 지킬 기능 체크리스트와 `note/request.md`의 「유지할 기능」을 썼다.
  - 이 파일도 요청하신 `notes/` 대신 `note/`에 두었다.
- **근거 표기.** 코드 줄은 이 저장소(`bakerydemo/`)를 직접 읽은 것이다. 판 요구와 릴리스 노트 내용은 하위 에이전트가 공식 문서를 읽고 요약해 온 것이다. 직접 열어 본 것은 아니다. 문서에서 못 찾은 것은 **추측**이라고 적었다.
- **설치된 판 확인.** `py -3.12 ..\setup\kituv.py pip list -p .venv`는 이 PC에서 실행되지 않았다(`py`가 3.14만 찾음). 대신 `.venv\Lib\site-packages\*.dist-info`를 읽었다.
- **확인 방법의 기준 디렉터리.** 아래 명령은 PowerShell이고, 별말이 없으면 `modernize\bakerydemo`(`manage.py`가 있는 곳)에서 실행한다.

## 공통 준비: 올리기 전에 기준값을 저장해 둔다

문제마다 「전과 같다」를 확인하려면 올리기 전 값이 필요하다. 현재 판으로 서버를 띄운 상태(`.\.venv\Scripts\python.exe manage.py runserver 8040`)에서 아래를 저장해 둔다. 저장 위치는 자유이고, 예시는 `before\` 폴더다.

```powershell
mkdir before
Invoke-WebRequest http://127.0.0.1:8040/api/v2/pages/ -OutFile before\pages.json
Invoke-WebRequest http://127.0.0.1:8040/sitemap.xml -OutFile before\sitemap.xml
Invoke-WebRequest http://127.0.0.1:8040/ -OutFile before\home.html
Invoke-WebRequest "http://127.0.0.1:8040/search/?q=bread" -OutFile before\search-bread.html
```

메뉴에서 블로그 목록, 블로그 글 하나, 빵 목록, 빵 하나, 매장 하나의 주소를 같은 방식으로 저장해 둔다. 이 저장소의 실제 슬러그는 확인하지 못했으므로 메뉴에서 직접 복사한다. 검색어 `bread`는 예시이며, 실제 데이터에 있는 단어로 바꾼다.
관리자 쪽 값도 적어 둔다.
- 페이지 수와 이미지 수.
- `/admin/`의 폼 제출 목록 건수.
- 검색 조회 기록 건수.

DB 파일(`bakerydemodb`)은 **복사해서 백업**해 둔다.

---

# 문제 (15건)

범례: **막음** = 기동·마이그레이션 자체가 안 됨 / **깨짐 위험** = 기동은 돼도 지킬 기능이 달라질 수 있음.

## 막는 문제

### P1. Python이 3.12보다 낮다 — 막음
- **근거**
  - 로컬 `.venv`는 Python 3.10.22다. 근거는 `setup/lock-2022.txt` 머리말이다.
  - `runtime.txt:1`은 `python-3.10.2`다.
  - `Dockerfile:1`은 `python:3.9-slim`, `Dockerfile:33`은 `python3.9 -m venv`다.
  - Django 6.0은 Python 3.12~3.14를 요구하고, Wagtail 8.1은 `>=3.11`을 요구한다(PyPI wagtail 8.1 `requires_python`, Django 6.0 릴리스 노트).
- **완료 상태.** `.venv`, 런타임 지정, 컨테이너 이미지가 모두 3.12 계열이다.
- **확인 방법**
  - `.\.venv\Scripts\python.exe --version`이 `Python 3.12.x`를 출력한다.
  - `Select-String -Path runtime.txt,Dockerfile -Pattern 'python'`으로 3.9/3.10 문구가 남지 않았는지 본다.
- **얽힘.** P2와 같이 풀어야 한다. Django와 Wagtail 단계는 Python 단계와 분리하는 것이 권장된다(Wagtail 「Upgrading Wagtail」).

### P2. 한 번에 점프할 수 없고, 단계별 마이그레이션이 필요하다 — 막음 (데이터 보존 포함)
- **근거**
  - 설치 판은 Wagtail 2.16.3, Django 4.0.10이다(`.venv` dist-info).
  - 「Upgrading Wagtail」은 한 번에 한 기능 릴리스씩 올리라고 한다. 단계마다 `makemigrations`가 실패하기 쉽다고도 한다.
  - Wagtail 6.0이 Django 4.2 미만 지원을 끝냈다(6.0 릴리스 노트).
  - Wagtail 8.1은 `Django>=5.2`를 요구한다(PyPI wagtail 8.1 `requires_dist`).
  - 옛 마이그레이션 사슬은 `base/migrations/0001~0006`, `blog/0001~0003`, `breads/0001~0003`, `locations/0001~0004`다.
  - Django 5.0은 SQLite 3.27 이상, 5.1은 3.31 이상을 요구한다(릴리스 노트). Python 3.12에 포함된 SQLite 판은 **확인하지 못했다(추측)**.
- **완료 상태.** 각 단계에서 `migrate`가 오류 없이 끝나고, 최종 판에서 DB의 페이지와 이미지가 전과 같다(요청서 「데이터」).
- **확인 방법**
  - `.\.venv\Scripts\python.exe manage.py migrate --plan`에서 적용 대기 항목이 없다.
  - `.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run`이 `No changes detected`를 낸다.
  - 올리기 전에 적어 둔 페이지 수·이미지 수와 같다. 관리자에서 보거나 `manage.py shell`에서 `Page.objects.count()`, `Image.objects.count()`를 본다.
  - 사이트 `/`와 저장해 둔 주소들이 전과 같이 열린다.
- **얽힘.** P1, P3, P5, P6과 한 묶음이다. 순서를 어기면 서로 막는다.

### P3. 의존 패키지 판이 8.1 요구에 못 미친다 — 막음
- **근거**
  - `requirements/base.txt:1-5`는 `Django>=4.0,<4.1`, `wagtail>=2.16,<2.17`, `wagtailfontawesome<1.2`, `django-debug-toolbar<4`로 고정한다.
  - 설치 판과 Wagtail 8.1 요구는 아래와 같다(PyPI wagtail 8.1).

    | 패키지 | 설치 판 | 8.1 요구 |
    |---|---|---|
    | djangorestframework | 3.15.1 | `>=3.18.0,<4` |
    | django-modelcluster | 5.3 | `>=6.5,<7` |
    | django-taggit | 2.1.0 | `>=5.0,<7` |
    | django-treebeard | 4.7.1 | `>=4.8,<6` |
    | django-filter | 21.1 | `>=23.3` |
    | draftjs_exporter | 2.1.7 | `>=7.3,<8` |
    | beautifulsoup4 | 4.9.3 | `>=4.13.3` |
    | Willow | 1.4.1 | `Willow[heif]>=1.11` |

  - 중간 Wagtail 판의 범위는 **조사하지 않았다(추측)**.
  - `requirements/production.txt`의 고정 판(elasticsearch 5.5.3, whitenoise `<5.1`, django-storages `<1.9`, boto3 1.9.189, dj-database-url 0.4.1 등)이 3.12와 Django 6에서 되는지는 **확인하지 못했다(추측)**.
- **완료 상태.** 목표 판에서 `pip check`가 충돌을 내지 않는다.
- **확인 방법**
  - `py -3.12 ..\setup\kituv.py pip check -p .venv`가 `No broken requirements found`를 낸다.
  - `py` 런처가 안 되면 `.\.venv\Scripts\python.exe -m pip check`와 `-m pip list`를 쓴다.
- **얽힘.** P2, P4. 단계마다 허용 범위가 다르다.

### P4. 호환이 불확실한 패키지 3종 — 막음 (일부는 추측)
- **근거**
  - **wagtailfontawesome**
    - 설치 판은 1.1.4이고, PyPI 최신 1.2.1은 2020-01 릴리스다. `wagtail>=1.4.0`, `Django>=1.7.1`만 선언하고 Python 요구는 없다.
    - 서버 로그에 `pkg_resources` 경고가 이미 나왔다.
    - 쓰이는 곳은 `settings/base.py:65`와 `bakerydemo/templates/includes/head.html:30-31`(`{% fontawesome_css %}`)이다. **모든 페이지의 `<head>`**다.
    - 8.1에서 동작하는지는 **추측**이다.
  - **django-debug-toolbar**
    - 설치 판은 3.8.1이다. 최신 9.0.0은 `django>=5.2`를 요구한다(PyPI).
    - `settings/base.py:66`, `:78`에서 무조건 켜지고, `bakerydemo/urls.py:5`, `:24`에서 무조건 import한다. 패키지가 없으면 모든 환경에서 기동이 실패한다.
    - 3.x가 Django 6에서 안 된다는 것은 **추측**이다.
  - **django-dotenv**
    - 1.4.1이고, 마지막 릴리스는 2017년이다. 판 요구 메타데이터가 없다.
    - Python 3.12에서 되는지는 **추측**이다.
- **완료 상태.** 서버가 오류 없이 뜨고, 모든 화면에서 아이콘(푸터 소셜, 홈 아이콘)이 나온다. debug-toolbar 유무와 관계없이 기동한다.
- **확인 방법**
  - `.\.venv\Scripts\python.exe manage.py check`가 `System check identified no issues`를 낸다.
  - 서버를 띄운 터미널에 `pkg_resources` 경고나 ImportError가 없다.
  - 홈 화면 푸터의 GitHub·Twitter·링크 아이콘과 브레드크럼의 홈 아이콘이 보인다.
- **얽힘.** P3. 이 패키지들의 상한이 Django·Wagtail 판을 제한할 수 있다.

### P5. 옛 import 경로와 패널 클래스가 사라졌다 — 막음
- **근거**
  - `wagtail.core`는 Wagtail 5.0에서 제거됐다(3.0에서 `wagtail`로 이동, 5.0 노트).
  - 사용처 (코드):
    - `base/blocks.py:3`
    - `base/models.py:16-17`
    - `blog/models.py:14-15`
    - `breads/models.py:10-11`
    - `locations/models.py:9`, `:11`
    - `base/templatetags/navigation_tags.py:3`
    - `base/management/commands/load_initial_data.py:8`
    - `search/views.py:5`
    - `urls.py:9`
    - `settings/base.py:60` (`'wagtail.core'`)
  - **옛 마이그레이션 파일도 `wagtail.core`를 import한다.** 새로 확인했다.
    - `base/migrations/0001_initial.py:8-9`, `0002_auto_20170329_0055.py`
    - `blog/migrations/0001_initial.py`, `0003_auto_20170329_0055.py`
    - `breads/migrations/0001_initial.py`, `0003_auto_20170329_0055.py`
    - `locations/migrations/0001_initial.py`, `0003_auto_20170329_0055.py`
  - `wagtail.admin.edit_handlers`는 5.0에서 제거됐다. `StreamFieldPanel`, `ImageChooserPanel`, `SnippetChooserPanel`도 5.0에서 제거됐다. `PageChooserPanel`은 5.0 제거 목록에 없다.
  - 사용처 (패널):
    - `base/models.py:8`, `:19`, `:60`, `:129-130`, `:253`, `:261`, `:265`, `:320-321`, `:356-357`
    - `blog/models.py:13`, `:16`, `:18`, `:38`, `:82-83`, `:156`
    - `breads/models.py:7`, `:14`, `:127-128`, `:174`
    - `locations/models.py:10`, `:13`, `:123`, `:169-170`
  - `wagtail.images.edit_handlers`와 `wagtail.snippets.edit_handlers` **모듈 자체**의 제거는 문서에서 못 찾았다(**추측**).
- **완료 상태.** 저장소에 옛 경로와 옛 패널이 남지 않고, 신 판에서 모델 모듈이 import된다. 마이그레이션 파일 처리 방침은 **사람이 정한다**(옛 파일에 남은 `wagtail.core`를 어떻게 다룰지).
- **확인 방법**
  - 아래 검색 결과가 0건이다.
    ```powershell
    Get-ChildItem bakerydemo -Recurse -Filter *.py | Select-String -Pattern 'wagtail\.core|edit_handlers|StreamFieldPanel|ImageChooserPanel|SnippetChooserPanel'
    ```
  - `.\.venv\Scripts\python.exe manage.py check`가 통과한다.
  - `.\.venv\Scripts\python.exe manage.py migrate`가 처음부터 끝까지 오류 없이 돈다(빈 DB로 시험).
- **얽힘.** P6, P7. 이 문제가 풀려야 나머지를 신 판에서 돌려 볼 수 있다.

### P6. StreamField 저장 형식 변환 — 막음 (본문 데이터)
- **근거**
  - `StreamField(` 선언은 `base/models.py:124`, `:174`, `:306`, `:350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142`다.
  - 모두 `use_json_field`가 없다. 마이그레이션에도 `use_json_field`가 없다(검색 결과 0건).
  - 3.0에서 `use_json_field=True`를 붙이고 `makemigrations`·`migrate`로 TextField를 JSONField로 바꾸라고 한다. 5.0에서 필수가 됐고, 6.0에서는 효과가 없다.
  - 3.0 노트에 "TextField 기반 StreamField 지원은 앞으로 끝난다"는 말이 있다.
  - 이 변환을 어느 단계에서 해야 하는지는 노트 요약만으로 **확정하지 못했다(추측: 3.x~5.x 사이)**.
- **완료 상태.** 최종 판에서 홈, 블로그, 빵, 매장, 일반 페이지의 본문(제목, 문단, 이미지, 인용, 임베드 블록)이 전과 같이 렌더링된다.
- **확인 방법**
  - 올리기 전에 저장해 둔 HTML과 올린 뒤 HTML에서 `<main>` 안의 본문을 비교한다.
    ```powershell
    Compare-Object (Get-Content before\home.html) (Get-Content after\home.html)
    ```
  - 블록 종류별로 샘플 페이지를 눈으로 본다. 이미지 블록 캡션, 인용, 제목 크기, 임베드가 확인 대상이다.
  - DB에서 본문 컬럼이 JSON으로 바뀌었는지는 `.\.venv\Scripts\python.exe manage.py dbshell`로 열어 본다.
- **얽힘.** P2, P5와 한 묶음이다. 순서가 어긋나면 본문이 읽히지 않을 수 있다.

### P7. modeladmin 제거 — 막음
- **근거**
  - `settings/base.py:57`(`wagtail.contrib.modeladmin`), `base/wagtail_hooks.py:1-2`, `:71-72`.
  - Wagtail 6.0에서 코어에서 제거됐다. 대체는 별도 패키지 `wagtail-modeladmin`이다(6.0 노트).
  - 관리자의 빵 카테고리(재료, 종류, 원산지)와 People 메뉴가 여기에 걸려 있다.
- **완료 상태.** 설치 앱에서 문제없이 로드되고, 관리자의 빵 카테고리와 People 편집이 된다.
- **확인 방법**
  - `.\.venv\Scripts\python.exe manage.py check`가 통과한다.
  - `/admin/` 왼쪽 메뉴에 「Bread Categories」, 「Bakery Misc」가 있고, 항목을 열어 목록과 편집이 된다.
- **얽힘.** P3(별도 패키지 설치), P5.

### P8. 운영 설정이 제거된 설정과 백엔드를 쓴다 — 막음 (운영만)
- **근거**
  - `settings/production.py:92`(`STATICFILES_STORAGE`), `:101`, `:110`(`DEFAULT_FILE_STORAGE`)는 Django 5.1에서 제거됐다. `STORAGES`로 대체한다(5.1 노트).
  - `settings/production.py:54`는 `wagtail.search.backends.elasticsearch5`를 쓴다. Wagtail 6.0이 ES 5·6 백엔드를 제거했다(6.0 노트).
  - `requirements/production.txt`의 `elasticsearch==5.5.3`도 같은 문제다.
- **완료 상태.** 운영 설정으로 `check`가 통과하고, 정적·미디어 파일과 검색이 운영 구성에서 동작한다.
- **확인 방법**
  - `.\.venv\Scripts\python.exe manage.py check --settings=bakerydemo.settings.production`을 실행한다. 필요한 환경변수는 `settings/production.py`를 보고 채운다(어떤 값이 필요한지는 **확인하지 못함**).
  - `Select-String -Path bakerydemo\settings\*.py -Pattern 'STATICFILES_STORAGE|DEFAULT_FILE_STORAGE|elasticsearch5'`가 0건이다.
- **얽힘.** P3, P9.

## 깨짐 위험 (지킬 기능)

### P9. 검색 — 깨짐 위험
- **근거**
  - `search/views.py:6`은 `wagtail.search.models.Query`를 import한다. `:38`의 `Query.get`과 `add_hit`도 쓴다.
  - Query는 5.0에서 `wagtail.contrib.search_promotions.models`로 옮겨졌다. 옛 import는 "경고와 함께 당분간 동작"이다(5.0 노트). 8.1에서도 되는지는 **추측**이다.
  - `settings/base.py:182`의 `'INDEX': 'bakerydemo'`는 8.0에서 `INDEX_PREFIX`로 바뀌었다(8.0 노트).
  - `settings/base.py:181`의 백엔드 경로 `wagtail.search.backends.database`가 8.1에서 유지되는지는 **추측**이다. 8.1이 `modelsearch`를 의존성으로 요구하기 때문이다.
  - `search_promotions`는 이미 `settings/base.py:44`에 있다.
  - 검색 조회 기록 데이터가 그대로 이어지는지는 **추측**이다.
- **완료 상태.** 검색하면 맞는 글·빵·매장이 나오고, 결과 줄(라벨과 링크)이 전과 같고, 조회 기록이 쌓인다.
- **확인 방법**
  - 올리기 전에 저장한 `before\search-bread.html`과 같은 주소의 결과를 비교한다(제목 목록과 순서).
  - 검색어 없음, 결과 없음, 두 경우의 안내 문구가 전과 같다.
  - 관리자의 검색 조회 기록 건수가 올리기 전 값 이상이다.
  - 헤더의 검색 상자에서 입력해도 같다. 폼이 `/search`(`templates/includes/header.html:15`)로 가므로 `?q=`가 유지되는지 주소창으로 본다.
- **얽힘.** P3, P5, P8.

### P10. 외부 연동 API — 깨짐 위험
- **근거**
  - `bakerydemo/api.py:10-14`는 pages, images, documents를 등록한다. `api_fields` 정의는 코드 어디에도 없다. 그래서 기본 필드만 응답한다.
  - 8.1에서 v2 API는 변경 없음이다. 8.2부터 경고를 내고, 9.0에서 제거되어 별도 패키지가 된다(8.1 노트).
  - 8.1은 `djangorestframework>=3.18.0`을 요구한다(설치 판 3.15.1).
  - 기본 응답 필드 구성이 판 사이에 같은지는 문서에 없다(**추측**).
- **완료 상태.** `/api/v2/pages/`의 항목 이름과 값이 전과 같다(요청서 「외부 연동 API」).
- **확인 방법**
  - 올리기 후 같은 주소를 받아 비교한다.
    ```powershell
    Invoke-WebRequest http://127.0.0.1:8040/api/v2/pages/ -OutFile after\pages.json
    Compare-Object (Get-Content before\pages.json) (Get-Content after\pages.json)
    ```
    차이가 있으면 어떤 키가 바뀌었는지 본다. `meta.html_url`이나 `meta.detail_url`의 호스트처럼 환경에 따른 차이는 제외하고 판단한다.
  - `/api/v2/images/`와 `/api/v2/documents/`도 같은 방법으로 비교한다.
  - `?type=...&fields=...&limit=...&offset=...`처럼 외부 소비자가 실제로 쓰는 질의가 있으면 그 질의로도 비교한다. 소비자가 쓰는 질의는 **확인하지 못했다**.
- **얽힘.** P3(DRF), P6.

### P11. 템플릿의 `self` 변수 — 깨짐 위험 (조용히 깨짐)
- **근거**
  - 사용처: `templates/base.html:7`, `:12`, `templates/includes/head.html:16-23`, `templates/includes/header.html:27`, `base/templatetags/navigation_tags.py:81`(`context.get('self')`)
  - 3.0, 4.0, 5.0, 6.x, 7.0, 8.x 노트에서 제거 언급을 못 찾았다. 그래서 제거되지 않았다는 것은 **추측**이다.
  - 만약 사라지면 오류 없이 브레드크럼이 사라지고, `<title>`이 비고, 메뉴의 활성 표시가 사라진다.
- **완료 상태.** 메뉴 활성 표시, 브레드크럼, 페이지 제목이 전과 같다. 좁은 화면의 ☰ 단추로 메뉴가 열린다.
- **확인 방법**
  - 하위 페이지(블로그 글, 빵 하나)에서 브레드크럼 줄이 나온다.
  - 탭 제목이 페이지 제목(없으면 `seo_title`)을 쓴다.
  - 메뉴에서 현재 위치가 강조된다.
  - 브라우저 창을 좁혀 ☰ 단추를 눌러 메뉴가 열리고, 드롭다운 항목이 있는 메뉴가 열린다.
  - `before\home.html`과 올린 뒤의 `<title>`과 `<nav>` 부분을 비교한다.
- **얽힘.** P4(아이콘), P2.

### P12. 블로그 글 목록과 태그 — 깨짐 위험
- **근거**
  - `blog/models.py:133`, `:181-182`는 `RoutablePageMixin`과 `@route`다. 같은 이름 `tag_archive` 두 개를 쓴다.
  - `blog/models.py:118`에서 `tag.url`을 문자열로 직접 조립한다.
  - `blog/models.py:74`는 `ClusterTaggableManager`다. 글 목록은 `-date_published` 정렬이다.
  - modelcluster, taggit 판 요구가 오르므로(P3) 태그 동작이 달라질 수 있다.
  - RoutablePageMixin의 변경은 6.0, 6.1, 7.0 노트에서 못 찾았다(**추측**: 변경 없음).
- **완료 상태.** 글 목록 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다. 없는 태그는 안내와 함께 목록으로 돌아간다(요청서 「블로그」).
- **확인 방법**
  - 올리기 전과 후의 글 제목 순서를 같은 목록으로 비교한다.
  - 태그 하나를 눌러 그 글만 나오는지, 주소가 `.../tags/<slug>/` 형태인지 본다.
  - 주소창에 존재하지 않는 태그를 직접 넣으면 안내 메시지와 함께 목록으로 돌아온다.
- **얽힘.** P3, P5, P11.

### P13. 문의 — 깨짐 위험
- **근거**
  - `base/models.py:342-359`는 `FormPage(AbstractEmailForm)`이다. `templates/base/form_page.html:37-48`이 필드를 직접 렌더링한다.
  - Django 6.0에서 `forms.URLField`의 기본 스킴이 http에서 https로 바뀌었다(6.0 노트). 이 사이트의 폼에 URL 필드가 있는지는 **확인하지 못했다(추측)**.
  - Django 5.0 이후 기본 폼 렌더링이 바뀌었다. 이것이 수동 렌더링 모양에 영향을 주는지는 **추측**이다.
  - 메일은 콘솔 백엔드다(`settings/dev.py:5`, `settings/production.py:31`). 실제 발송은 시험되지 않는다.
  - AbstractEmailForm 자체의 변경은 노트에서 못 찾았다(**추측**: 변경 없음).
- **완료 상태.** 문의를 보내면 감사 화면이 뜨고, 제출 내용이 관리자에서 보이고, 메일 내용이 전과 같이 출력된다(요청서 「문의」).
- **확인 방법**
  - 문의 페이지에서 필수 항목을 비워 보내 오류가 나고, 모두 채워 보내면 감사 화면(`thank_you_text`)이 뜬다.
  - `/admin/`의 폼 제출 목록에 방금 제출한 내용이 보인다.
  - 서버를 띄운 터미널에 메일 본문이 출력된다.
- **얽힘.** P5(모델 import), P2.

### P14. 매장 영업 상태 문구 — 깨짐 위험 (추측)
- **근거**
  - `locations/models.py`의 `is_open`은 `datetime.now()`(시간대 없음)로 영업시간과 비교한다.
  - `settings/base.py:154`는 `USE_TZ = True`, `:148`은 `TIME_ZONE = 'UTC'`다. Django 5.0에서 pytz 지원이 제거됐다(5.0 노트).
  - 값이 실제로 달라지는지는 **추측**이다. 코드는 그대로여도 `TimeField` 처리나 시간대 환경에 따라 달라질 수 있는지 확인하지 못했다.
- **완료 상태.** 같은 시각에 같은 매장의 「영업 중/종료」 문구가 전과 같고, 영업시간 표시가 그대로다(요청서 「매장」).
- **확인 방법**
  - 올리기 전과 후에 같은 매장 페이지를 같은 시각에 열어 문구를 비교한다.
  - 관리자에서 한 요일의 영업시간을 현재 시각이 들어가게 바꿔 (복원할 값을 적어 두고) 「영업 중」으로 바뀌는지, 지나가게 바꾸면 「종료」로 바뀌는지 본다.
  - 영업시간 목록과 지도 표시(`Map` 버튼, 상세의 구글 지도)가 나온다.
- **얽힘.** 독립에 가깝다. P2(DB 마이그레이션)와 P6의 후속 확인에 묶어 볼 수 있다.

### P15. `/sitemap.xml` 항목 변화 — 깨짐 위험
- **근거**
  - `urls.py:21`의 sitemap, `settings/base.py:189`의 `WAGTAIL_I18N_ENABLED = True`.
  - 8.1에서 I18N이 켜져 있으면 모든 로케일의 페이지 트리를 사이트맵에 넣는다(8.1 노트).
- **완료 상태.** 사이트맵에 어떤 주소가 늘고 줄었는지 이해하고, 의도한 변화인지 정해져 있다.
- **확인 방법**
  - `Invoke-WebRequest http://127.0.0.1:8040/sitemap.xml -OutFile after\sitemap.xml` 후 `before\sitemap.xml`과 `Compare-Object`로 비교한다.
  - 늘어난 주소가 다른 언어(de, ar)의 페이지인지 본다.
- **얽힘.** 독립. 사용자 화면 기능이 아니라 외부에 노출되는 목록이라 올렸다. 필요 없으면 빼도 된다.

---

# 올리지 않은 줄

| 줄 | 올리지 않은 이유 |
|---|---|
| ☰ 메뉴·드롭다운의 JS와 CSS (`header.html:8`, `base.html:42-43`) | 저장소 안의 jQuery 1.12.4와 Bootstrap 3 정적 파일에 의존하고, Wagtail·Django 판과 연결이 없다. 문서상 사이트 템플릿 영향도 없다. P11의 확인 때 함께 본다. |
| `DEFAULT_AUTO_FIELD` (`settings/base.py:91`) | 지금 `AutoField`로 고정되어 있어 그대로 두면 문제가 없다. Django 6.0의 기본값이 `BigAutoField`로 바뀌므로 이 줄을 지우지만 않으면 된다. |
| `USE_L10N` (`settings/base.py:152`) | Django 5.0에서 설정 자체가 제거되어 무시될 뿐이다. 동작에 영향이 낮다. |
| 이미지 AVIF·WebP 변환 변경(8.0) | 저장소의 미디어가 jpg·jpeg·png뿐이라 영향이 없다. |
| 이미지 필터 `{% image ... fill-WxH %}` 구문 | 문서에서 변경을 못 찾았다. 근거가 없는 추측뿐이라 올리지 않았다. 이미지 표시는 P6의 HTML 비교에서 같이 본다. |
| 구글 지도 키 (`settings/base.py:176`) | 업그레이드와 무관하다. 키가 지금 유효한지는 확인하지 못했다. |
| userbar·훅 변경(8.0) | 이 저장소의 훅은 `base/wagtail_hooks.py`의 modeladmin 등록뿐이라 영향이 없다. |
| 리디렉션 자동 생성 변경(8.1) | 관리자에서 페이지를 옮길 때의 동작이다. 사용자 화면 기능이 아니다. |
| 새로 필수가 되는 의존성(django-ninja, pydantic, modelsearch 등) | pip가 자동으로 설치한다. P3의 `pip check`에서 걸러진다. |
| 라우팅·i18n·simple_translation 변경 | 노트에서 변경을 못 찾았다. 근거 없는 추측뿐이다. 블로그 태그는 P12, 사이트맵은 P15에서 본다. |
| `from __future__ import unicode_literals` (`base/models.py:1`, `blog/models.py:1`) | Python 3.12에서 해롭지 않다. |
| `settings/dev.py`·`production.py`의 `BASE_URL`, 메일 백엔드 | 올리는 것과 무관한 기존 상태다. 문의 확인(P13)에서 상태만 본다. |
| 죽은 템플릿(`search_box.html`, `sidebar_menu.html`, `table_of_contents_menu.html`)과 `form_page.html:10`의 `page.intro` | 사용자 화면에서 쓰이지 않거나 항상 비어 있다. 지킬 기능이 아니다. |
| `/django-admin/`, `/__debug__/` | 일반 사용자 화면이 아니다. (debug-toolbar의 기동 영향은 P4에서 다룬다.) |

---

# 얽힘 요약

- **한 묶음(순서가 중요):** P1 → P2(단계 경로) ↔ P3(의존 판) ↔ P5(옛 import) ↔ P6(StreamField) ↔ P7(modeladmin). 이 묶음이 풀려야 나머지를 신 판에서 돌려 볼 수 있다.
- **P4**는 P3과 판 상한이 겹친다.
- **P8**은 운영만이라 따로 풀 수 있으나 P3·P9와 맞물린다.
- **P9·P10·P12**는 P3의 패키지 판에 영향받고, P5가 끝나야 확인할 수 있다.
- **P11·P13·P14·P15**는 서로 독립이지만 모두 P5 뒤에야 확인된다.
