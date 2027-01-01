# 예일교회 홈페이지

**운영 주소:** https://yeil-church.pages.dev/
**저장소:** https://github.com/soan1631/yeil-church (Cloudflare Pages · `main` 브랜치 자동 배포)

정적 홈페이지입니다. `index.html` 하나와 `assets/` 폴더만 있으면 GitHub Pages·Cloudflare Pages 어디에나 그대로 올릴 수 있습니다.

## 업데이트 방법 (main 푸시 → Cloudflare Pages 자동 배포)

1. 이 저장소의 `index.html`(또는 `assets/`의 사진)을 엽니다. GitHub 웹에서 파일을 눌러 연필(Edit) 버튼으로 바로 고칠 수 있습니다.
2. 아래 해당 절의 위치를 찾아 내용을 바꿉니다.
3. `main` 브랜치에 커밋하면 1~2분 안에 https://yeil-church.pages.dev/ 에 반영됩니다.
   PC에서 바꿀 때는 저장소 폴더에서 `git add . && git commit -m "주보 업데이트" && git push` 를 실행합니다.
4. 반영이 늦어 보이면 브라우저 새로고침(모바일은 캐시 비우기)을 한 번 해 보세요.

## 페이지 구성

- 상단 메뉴: **교회소개**(하위 메뉴: 교회비전 `#vision` · 교회 연혁 `#history` · 섬기는 분들 `#people` · 예배안내 `#worship` · 오시는 길 `#location`) · **주보** · **예일 스토리**
  - PC에서는 `교회소개`에 마우스를 올리거나 클릭하면 하위 메뉴가 펼쳐지고, `Esc`·바깥 클릭으로 닫힙니다.
  - 모바일(960px 이하)은 `메뉴` 버튼 → `교회소개`를 누르면 하위 메뉴 5개가 펼쳐집니다. (모바일 메뉴 맨 위 `홈`으로 첫 화면으로 돌아갑니다.)
  - 로고(`예일교회`)를 누르면 처음 화면(`#home`)으로 돌아갑니다.
- 화면 구성(탭 전환): 첫 화면(`#home`, 주소에 해시가 없을 때 포함)에는 **히어로 · 빠른 안내(3칸) · 교회비전(`#vision`) · 교회 연혁(`#history`) · 푸터**만 보입니다. **섬기는 분들(`#people`) · 예배안내(`#worship`) · 오시는 길(`#location`) · 주보(`#bulletin`) · 예일 스토리(`#story`)**는 상단 메뉴나 버튼을 눌러야 나오는 별도 보기이며, 각 보기 맨 위에 `← 홈으로`가 있습니다. 해시 주소로 바로 열거나 브라우저 뒤로/앞으로 가기도 그대로 동작합니다. 모든 섹션은 HTML에 남아 있어 검색엔진은 전체 내용을 읽습니다.
- 설교말씀(영상) 구역은 사용하지 않습니다. (담임목사 인사는 사진 없이 글로만 들어갑니다.)
- 섬기는 분들(`#people`): 큰 제목 `섬기는 분들`. 위쪽 가운데 1칸은 담임목사, 아래 줄은 함께 섬기는 분들의 세로 4:5 사진 틀 4칸(직분 라벨 없이 성함·한 줄 소개)입니다. 사진을 넣기 전에는 빈 사진 틀에 `담`/`섬`과 고신 마크가 보입니다.
- 교회 연혁(`#history`): 교회소개 아래 가로 타임라인(모바일에서는 세로 목록)입니다.
- 예일 스토리: 교회 사진·가족행사·교제 나눔을 모은 사진 탭입니다. 분류 탭(전체 · 절기예배 · 가족행사 · 교제·나눔)과 사진 크게 보기(좌우 이동)가 있습니다.

## 교회 연혁 업데이트

1. `index.html`에서 `<!-- 연혁 수정 시작 -->` ~ `<!-- 연혁 수정 끝 -->` 사이를 찾습니다.
2. 지금 들어 있는 항목은 2019년 9월 첫 주 창립, 2026년 9월 첫 주 창립 7주년, 현재(새 예배처로 이전) 3개입니다. 각 `<li class="tl-row">` 안의 연도(`tl-year`)·제목(`strong`)·설명(`p`)로 내용을 바꿉니다.
3. 항목을 늘리거나 줄이면 타임라인 열 수가 자동으로 맞춰집니다(`auto-fit`, PC에서 항목 수만큼 가로로 나란히, 모바일에서는 세로 목록).

## 섬기는 분들 사진·성함 업데이트

1. `assets/people/` 폴더에 사진을 넣습니다. (세로 4:5 비율 권장 — 4:5에 맞춰 위쪽 기준으로 자동으로 잘려 보입니다. 예: `pastor.jpg`)
2. `index.html`의 `<!-- 섬기는 사람들 수정 시작 -->` ~ `<!-- 섬기는 사람들 수정 끝 -->` 사이에서 해당 카드를 찾습니다.
3. 카드 안 `<span class="person-glyph">…</span>`을 `<img src="assets/people/pastor.jpg" alt="성함 사진">`로 바꾸고, 성함(`person-name`)·한 줄 소개(`person-desc`)를 바꿉니다. 담임목사 카드(`person-pastor`)에만 `person-role`(담임목사) 라벨이 있고, 아래 4칸에는 직분 라벨이 없습니다.
4. 첫 카드(`person-pastor`)는 위쪽 가운데 단독 강조, 나머지는 아래 줄 4열 격자(모바일 2열)입니다. 카드를 늘리거나 줄이려면 `<li class="person-card">…</li>` 한 덩어리를 복사·삭제하면 격자에 맞춰 자동으로 배치됩니다.

## 주보 업데이트 (5줄)

1. `index.html`에서 `<!-- 주보 수정 시작 -->` ~ `<!-- 주보 수정 끝 -->` 사이를 찾습니다.
2. 이번 주 카드에서 **주일 날짜 · 주일명(`data-bf="week"`) · 설교 제목(`data-bf="title"`) · 성경본문(`data-bf="scripture"`) · 교회 소식 3줄**을 바꿉니다. (오른쪽 위 `sec-head`의 날짜와 표지 `12.27`도 함께 바꿔 주세요.)
3. '주보 펼쳐 보기' 화면은 카드에 적힌 글을 그대로 읽어 보여 주므로 따로 고칠 곳이 없습니다.
4. 지난 주보는 `archive-list` 맨 위에 한 줄을 복사해 추가하고, 그 줄의 `data-date`·`data-week`·`data-title`·`data-scripture`도 함께 바꿉니다.
5. 주보 이미지(PDF·사진)를 연결할 때는 `assets/bulletin/` 폴더에 파일을 넣고, `주보 펼쳐 보기` 버튼 옆에 `<a href="assets/bulletin/파일명">` 링크를 답니다.

## 예일 스토리 사진 업데이트

1. 사진 파일을 `assets/` 폴더에 넣습니다. (가로 1200px 안팎, 4:3 비율 권장 — 4:3에 맞춰 자동으로 잘려 보입니다.)
2. `index.html`의 `<!-- ================= 예일 스토리 ================= -->` 안 `fam-grid` 목록에서 기존 사진 한 줄을 복사해 추가합니다.
3. 그 줄에서 아래 값을 바꿉니다.
   - 사진 경로와 설명: `<img src="assets/사진파일.jpg" alt="사진 설명">`
   - 분류: `<li class="fam-item" data-cat="...">` 와 버튼의 `data-cat` — `season` 절기예배 · `event` 가족행사 · `share` 교제·나눔
   - 제목·설명: `data-title` / `data-desc` 와 안쪽 `<em>`(분류 이름) · `<strong>`(제목) · `<span>`(설명)
4. 필터 탭과 크게 보기(이전/다음, 좌우 키)는 목록을 그대로 읽으므로 따로 고칠 곳이 없습니다.
5. 지금 들어 있는 히어로 사진(`hero.jpg` — 햇살 드는 나무 식탁 위 펼쳐진 성경)과 예일 스토리 사진 3장(`gallery-1.jpg`~`gallery-3.jpg`)은 분위기 연출용 생성 이미지입니다. 실제 사진이 생기면 같은 파일명으로 바꿔 넣거나 목록에서 교체하면 됩니다. 히어로 사진을 바꿀 때는 `index.html`의 `assets/hero.jpg?v=2`처럼 `?v=` 번호를 올려 브라우저 캐시를 비껴가게 해 주세요.

## 고정 정보 반영 현황 (확정되면 한 번만 바꿀 것)

- 예배 시간(빠른 안내 3칸 · 예배안내 표 · 주보 순서 · 푸터 · JSON-LD의 `openingHoursSpecification`) — 현재 주일 오전예배 11:00 · 주일 오후예배 13:30 반영
- 담임목사 성함 `이응팔`, 연락처 `010-3535-3744`(`tel:01035353744` 링크 포함), 온라인헌금 계좌 `농협 351-1202-8994-73` 반영됨 (오시는 길 연락처 · 푸터 · JSON-LD `telephone`)
- 새 예배처 주소 `대구 북구 한강로8길 19 4층`과 지도 링크(네이버·카카오), JSON-LD `address`·`areaServed` 반영됨 (모바일 메뉴 · 오시는 길 · 푸터 · 주보 펼쳐 보기 하단 · JSON-LD)
- 교회 연혁 추가 연도와 문구(`#history` 타임라인)
- 섬기는 분들 실제 사진·성함(`#people` 카드, 사진은 `assets/people/`)
- 자체 도메인(예: `yeilchurch.kr`)을 연결하면 `index.html` 상단의 `canonical` · `og:url` · `og:image`, JSON-LD의 `url`, `robots.txt`와 `sitemap.xml`의 주소를 새 도메인으로 바꿉니다. 지금은 배포 주소 `https://yeil-church.pages.dev/`로 되어 있습니다.

## 고신 엠블럼에 관한 메모

- 헤더·푸터의 엠블럼(`assets/kosin-emblem.svg`, `assets/kosin-favicon.svg`)은 **고신총회 공식 홈페이지(kosin.org)의 공개 헤더 마크**에서 추출·벡터화한 것입니다. 원본 이미지는 `assets/kosin-logo-official-header.gif`에 함께 두었습니다.
- 총회 자료실의 공식 AI 파일 5종(`고신총회 엠블럼시그니춰.ai` 등)은 게시판 로그인이 필요해 내려받지 못했습니다. AI 파일을 받으시면 SVG/PNG로 내보내 이 파일들을 교체하면 됩니다.
- 엠블럼 색상은 공개 마크의 파랑(`#005FAF`)을 그대로 썼습니다.

## 파일

- `index.html` — 홈페이지 본문 (Google Fonts Hahmlet + jsDelivr Pretendard 불러옴, SEO 메타·JSON-LD 포함)
- `robots.txt` · `sitemap.xml` — 검색엔진용 (사이트맵: https://yeil-church.pages.dev/sitemap.xml)
- `.nojekyll` — GitHub Pages가 Jekyll 처리 없이 올린 파일을 그대로 서빙하도록 두는 빈 파일 (지우지 마세요)
- `assets/` — `hero.jpg`, `gallery-1.jpg`(절기예배), `gallery-2.jpg`(가족행사), `gallery-3.jpg`(교제·나눔), `people/`(섬기는 분들 사진), `kosin-emblem.svg`, `kosin-favicon.svg`, `kosin-logo-official-header.gif`, `bulletin/`
