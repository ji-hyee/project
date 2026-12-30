# 초록이음 디자인 시스템 · S01–S10

**S01 확정안은 03 오늘의 정원형이다.** 현재 화면은 [전체 화면 보드](screens.html#S01)에서 확인한다. [시안 비교](index.html)의 세 번째 화면도 같은 S01 마크업을 사용한다. 실제 화면 제목은 ‘🪴 식물 찾기’다.

| 구분 | 기준 | 적용 범위 |
|---|---|---|
| **[확정]** | [style.css](style.css) | S01의 `.concept.forest.feature > .phone`. 공통 규칙 위에 `.forest` 테마와 `.feature` 변형을 적용한다. |
| **[구현]** | [screens.html](screens.html)과 [screens.css](screens.css) | S02–S10의 43개 상태. 공통 CSS 다음에 보드 CSS를 읽는다. 별도 최종 확정 여부와 구현 사실을 구분한다. |
| **[원본]** | [S01 구조](wireframe.html)와 [상태별 원본](mvp-wireframes.html) | 콘텐츠, 사용자 흐름과 기존 치수 비교용 |
| **[문서용 별칭]** | 이 문서의 `--s01-*` | 구현에 직접 적힌 값을 재사용하기 위한 이름. 실제 스타일시트에는 선언되지 않았다. |

### 직전 명세와 달라진 점

| 항목 | 직전 design.md | 현재 구현 |
|---|---|---|
| 목록 제목 | 제목과 총 개수 | 첫 줄 왼쪽에 제목과 개수, 다음 줄 왼쪽에 적합도 태그 3개와 개별 수량 |
| 카드 적합도 | 색상 배경 위에 상태명 | 배경 없이 ‘양육환경 적합:’과 🟢·🟠·🟡 중 하나. 상태명은 범례와 접근성 이름으로 제공 |
| 분양 배지 | 12px/18px, 패딩 2px 6px | 11px/14px, 패딩 5px 7px. 좁은 폭에서도 패딩 유지 |
| 가로 카드 건강 행 | 지역 아래 구분선 | 구분선 제거, 기존 여백 유지 |
| 가로 카드 상세 보기 | 연녹색 면, 양끝 정렬 | 투명 배경, 글자와 화살표를 오른쪽에 모아 정렬 |
| 기타 화면 | 와이어프레임 기반 제안 | 실제 보드의 패널, 입력, 상태, 대화, 버튼 규칙과 적용 범위 기록 |

첫 카드의 녹색 상세 보기, 사진 위 그라데이션, 가로 카드 사진 비율, 환경 안내 위치와 하단 메뉴는 유지한다.

## 1. Design Principles · 디자인 원칙

1. 첫 번째 식물은 사진을 넓게 보여준다. 위치에 따른 강조만 적용하며 추천, 순위, 적합성 점수의 의미는 부여하지 않는다.
2. 첫 카드에서 양육 적합성을 보여준 직후에 판단 기준을 안내한다. 안내는 식물 수에 포함하지 않는다.
3. 이후 식물은 사진과 정보를 좌우로 나눈다. 식물명, 지역, 건강 상태, 양육 환경, 상세 보기의 읽기 순서를 유지한다.
4. 건강과 분양 상태는 문구로, 양육 적합성은 범례와 일치하는 아이콘으로 전달한다. 건강과 적합성을 각각 기록한다.
5. 정적 화면의 표현을 기준으로 한다. 검색, 저장, 상세 진입 등의 동작은 별도 구현 범위다.

## 2. Color · 색상

**재사용 순서** · 각 절의 `:root` 블록을 함께 두고, 공통 색상은 `.forest`, 03의 배치는 `.forest.feature`에서 가져온다. 컨테이너 쿼리에는 `.concept`의 `container-type: inline-size`가 필요하다. 공통 기본값과 최종 적용값을 분리해 다른 시안에 영향을 주지 않는다. CSS 변수 별칭은 선언된 요소에서 계산되므로 안내 배경과 버튼 전경·배경도 테마 안에서 다시 선언한다.

```css
.forest {
  --color-primary: #89CE65;
  --color-canvas: #FFFFFF;
  --color-accent: #E6F58C;
  --color-text: #151515;
  --color-primary-dark: var(--color-text);
  --color-on-primary: var(--color-text);
  --color-notice-bg: var(--color-accent);
  --button-bg: var(--color-primary);
  --button-fg: var(--color-on-primary);
  color:var(--color-text);
}
```

| 역할 | 최종값 | 적용 |
|---|---|---|
| `--color-primary` | `#89CE65` | 첫 카드 상세 보기, 활성 탐색 아이콘 |
| `--color-canvas`, `--color-surface` | `#FFFFFF` | 화면, 헤더, 카드, 메뉴, 사진 위 글자 |
| `--color-accent`, `--color-notice-bg` | `#E6F58C` | 환경 안내, 목록 개수 배지 |
| `--color-text`, `--color-primary-dark`, `--color-on-primary` | `#151515` | 제목, 기본 글자, 녹색 면 위 글자, 활성 메뉴 글자 |
| `--color-text-secondary` | `#58665E` | 보조 정보, 검색 안내 문구, 비활성 메뉴 |
| `--color-border` / `--color-control-border` | `#DFE5DE` / `#78877E` | 카드·필터 선과 구분선 / 공통 입력 선(03 검색창은 투명) |
| `--color-focus` | `#14543D` | 공통 루트에서 계산한 포커스 색 유지 |

- 검색 배경은 `--unknown-bg` (`#EEF0EE`)를 사용한다. 이 위치에서는 표면색으로만 쓰인다.
- 가로 카드 상세 보기의 글자와 화살표는 모든 상태에서 `--positive-fg` (`#216343`)다. 배경은 투명하다.
- `--paper`는 `--color-surface`, `--ink`는 `--color-primary-dark`를 가리킨다. 첫 카드의 제목·지역·건강 정보는 흰색이다.

### 공통 기반 토큰

다음은 [style.css](style.css)의 루트 기본값이다. S01에는 위 표의 테마 값이 우선한다. S02–S10에서 종료·오류·비활성 사례를 확인할 수 있다. 누름 동작은 정적 시안에 포함되지 않는다.

```css
:root {
  /* [공통] 기본 팔레트 */
  --color-primary: #14543D;
  --color-primary-dark: #103D2E;
  --color-primary-light: #E4F0E7;
  --color-canvas: #F8F8F3;
  --color-surface: #FFFFFF;
  --color-text: #202D26;
  --color-text-secondary: #58665E;
  --color-border: #DFE5DE;
  --color-accent: #F8D5B6;

  /* [공통] 의미별 전경과 배경 */
  --positive-fg: #216343;
  --positive-bg: #E4F3E8;
  --caution-fg: #93521F;
  --caution-bg: #FFF0DB;
  --unknown-fg: #59635E;
  --unknown-bg: #EEF0EE;
  --progress-fg: #405F80;
  --progress-bg: #E8F0F8;
  --closed-fg: #646B67;
  --closed-bg: #EDEEEB;
  --error-fg: #A33737;
  --error-bg: #FCEAEA;

  /* [공통] 상호작용과 표면 */
  --color-on-primary: var(--color-surface);
  --color-pressed: var(--color-primary-dark);
  --color-selected: var(--color-primary);
  --color-focus: var(--color-primary);
  --color-control-border: #78877E;
  --color-disabled-bg: var(--unknown-bg);
  --color-disabled-fg: var(--color-text-secondary);
  --color-placeholder: var(--color-text-secondary);
  --color-photo-base: var(--unknown-bg);
  --color-notice-bg: var(--color-primary-light);
}
```

| 의미 | 토큰 쌍 | 적용 예 |
|---|---|---|
| 긍정 | `--positive-fg` / `--positive-bg` | 양호, 적합, 분양 가능 |
| 보완 | `--caution-fg` / `--caution-bg` | 관리 필요, 보완 필요 |
| 판단 유보 | `--unknown-fg` / `--unknown-bg` | 미확인, 정보 부족 |
| 진행 | `--progress-fg` / `--progress-bg` | 입양 조율 중, 검토 중 |
| 종료 | `--closed-fg` / `--closed-bg` | 분양 완료, 마감 |
| 오류 | `--error-fg` / `--error-bg` | 입력 오류, 저장 실패 |

가로 카드의 건강과 양육환경 문구에는 전경색만 적용한다. 분양 배지는 별도 전경·배경 쌍을 사용한다. 적합도 이모지는 기기별 글꼴로 렌더링하므로 이모지 자체에는 고정 HEX를 지정하지 않는다.

## 3. Typography · 타이포그래피

```css
:root {
  /* [공통] 크기와 행간 */
  --font-size-h1: 24px; --line-h1: 32px;
  --font-size-h2: 20px; --line-h2: 28px;
  --font-size-h3: 18px; --line-h3: 26px;
  --font-size-card: 16px; --line-card: 22px;
  --font-size-body: 16px; --line-body: 24px;
  --font-size-small: 14px; --line-small: 21px;
  --font-size-label: 14px; --line-label: 20px;
  --font-size-caption: 12px; --line-caption: 18px;
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-semibold: 600;
  --weight-bold: 700;

  /* [공통] Pretendard, 대체 서체와 자간 */
  --font-family: Pretendard, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
  --tracking-default: 0px;
}
```

| 역할 | 크기 / 행간 | 굵기 | 적용 |
|---|---|---:|---|
| H1 | 24px / 32px | 700 | 화면 제목. 원본의 heading h2에 대응 |
| H2 | 20px / 28px | 700 | 목록·주요 섹션 제목 |
| H3 | 18px / 26px | 600 | 하위 섹션, 상세 패널 제목 |
| 첫 카드 제목 | 24px / 32px | 600 | 사진 위 식물명. H1과 크기는 같고 굵기는 Card를 상속 |
| Card | 16px / 22px | 600 | 가로 카드 식물명, 반복 패널 제목 |
| Body | 16px / 24px | 400 | 신청 사유, 상세 설명, 입력값 |
| Small | 14px / 21px | 400 | 정보 행, 안내 본문, 대화 |
| Label | 14px / 20px | 600 | 버튼, 입력 라벨, 안내 제목 |
| Caption | 12px / 18px | 500 | 지역, 총 개수, 필터, 보조 문구 |
| 분양 배지 | 11px / 14px | 500 | S01 사진 위 분양 상태 |
| 적합도 태그 | 10px / 14px | 500 | S01 범례의 이모지와 상태명. 숫자는 600 |
| 카드 적합도 | 12px / 18px | 600 | 첫 카드와 가로 카드의 상태 표기 |

### 공통 조합 토큰

```css
:root {
  --caption: var(--weight-medium) var(--font-size-caption)/var(--line-caption) var(--font-family);
  --label: var(--weight-semibold) var(--font-size-label)/var(--line-label) var(--font-family);
  --small: var(--weight-regular) var(--font-size-small)/var(--line-small) var(--font-family);
  --row-gap: var(--space-1);
}
```

기본 글꼴은 Caption이며 `word-break: keep-all`을 상속한다. Pretendard는 설치된 경우에 사용하며 별도 웹폰트 로드는 없다. H1은 `.heading h2`, H2는 `.section h3`, Card는 가로 카드의 `.info h4`에 대응한다. H3는 보드의 소제목에 사용한다.

## 4. Layout & Grid · 레이아웃과 그리드

```css
:root {
  /* [원본] */
  --frame-width: 390px;
  --frame-min-height: 844px;
  --frame-border: 1px;
  --page-inset: 19px;
  --grid-columns: 2;
  --grid-column-gap: 10px;
  --grid-row-gap: 12px;
  --grid-end: 16px;
  --photo-card-height: 98px;
  --photo-detail-height: 140px;
  --filter-gap: 5px;
  --nav-count: 5;
}
```

- **[원본]** 기준 프레임 390px에서 양쪽 외곽선 1px과 여백 19px을 제외한 콘텐츠 폭은 **350px**이다. 최소 높이 844px을 넘는 콘텐츠는 세로로 이어진다.
- **[확정]** 상태 표시 → 제목·내 양육 환경 → 검색 → 필터 5개 → 분양 식물·총 4개 → 적합도 범례 → 첫 카드 → 환경 안내 → 가로 카드 3개 → 하단 메뉴 순이다. 하단 메뉴는 일반 문서 흐름에 둔다.
- `.feature .grid`는 `minmax(0,1fr)` 한 열이다. 행 간격 12px, 끝 여백 16px이다. 공통 `--grid-columns: 2`와 10px 열 간격은 03의 열 너비를 결정하지 않는다.
- 가로 카드에서 양쪽 1px 선을 제외한 348px 중 사진은 39%인 약 136px, 정보 열은 약 212px이다. 열 간격은 0px이다. 화면이 좁아져도 이 비율은 유지한다.

### 03 전용 토큰과 재사용 범위

아래는 실제 CSS에서 03에 유효한 변수만 추린 예시다. `--thumb`의 공통 초기값 112px은 가로 카드에서 39%로 바뀐다. `--picture-height`는 이미지 크롭 계산에 쓰이며 가로 카드의 최소 높이에도 사용된다.

```css
.forest {
  --ink: var(--color-primary-dark);
  --paper: var(--color-surface);
  --scrim: linear-gradient(transparent, #0C2117A8 44%, #0C2117EB);
}
.feature .card:first-child .photo { --picture-height: 282px; }
.feature .card:not(:first-child) { --thumb: 39%; }
.feature .card:not(:first-child) .photo { --picture-height: 162px; }
@container (max-width: 345px) {
  .feature .card:not(:first-child) .photo { --picture-height: 190px; }
}
```

**[문서용 별칭]** 다음은 현재 CSS에 직접 적힌 수치를 재사용할 때 쓸 수 있도록 이름을 붙인 것이다. 화면 파일에는 추가하지 않았다. 기존 공통 토큰은 그대로 참조한다.

```css
.feature {
  --s01-cover-min-height: 282px;
  --s01-cover-gap: 6px;
  --s01-cover-inset: var(--space-4);
  --s01-cover-fade-top: 54px;
  --s01-row-pad-y: 10px;
  --s01-row-pad-x: var(--space-3);
  --s01-search-bg: var(--unknown-bg);
  --s01-count-bg: var(--color-accent);
  --s01-row-action-bg: transparent;
  --s01-row-action-gap: var(--gap-related);
  --s01-legend-font: var(--weight-medium) 10px/14px var(--font-family);
  --s01-legend-padding: 2px 4px 2px 6px;
  --s01-legend-gap: var(--gap-related);
  --s01-counter-size: var(--space-4);
  --s01-counter-bg: var(--unknown-bg);
  --s01-badge-font: var(--weight-medium) 11px/14px var(--font-family);
  --s01-match-padding: var(--space-1) 0px;
  --s01-row-action-fg: var(--positive-fg);
}
@container (max-width: 345px) {
  .feature .card:first-child { --s01-cover-inset: 10px; }
}
```

`--s01-cover-inset`은 좌우 여백용이다. 하단 패딩은 모든 폭에서 16px이다.

## 5. Spacing · 간격

```css
:root {
  /* [공통] 4px 단위, 단계 구성 */
  --space-0: 0px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;

  /* [원본] 그리드와 별개로 유지하는 예외 */
  --header-gap: 14px;
  --filter-margin: 13px;
  --section-before: 17px;
  --card-inset-x: 9px;
  --empty-margin: 70px;

  /* [공통] 반복 간격의 역할 */
  --gap-related: var(--space-1);
  --gap-control: var(--space-2);
  --gap-panel: var(--space-3);
  --panel-padding: var(--space-3);
  --control-padding-x: var(--space-3);
  --card-inset-y: var(--space-2);
}
```

제목과 설명, 위치 핀과 지역, 필터 글자와 화살표는 4px 간격이다. 검색 및 환경 안내 아이콘과 본문 사이는 8px이다. 헤더 하단 마진은 0px이며 필터에 상하 13px 패딩을 둔다. 목록 제목 위는 4px로 공통 17px을 대체한다. 공통 토큰과 03의 값이 다르면 03의 컴포넌트 규칙을 우선한다.

## 6. Border & Radius · 선과 모서리

```css
:root {
  /* [공통] */
  --border-width: 1px;
  --radius-xs: 4px;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --radius-full: 999px;

  /* [공통] */
  --border-divider: var(--border-width) solid var(--color-border);
  --border-control: var(--border-width) solid var(--color-control-border);
  --radius-card: var(--radius-lg);
  --radius-control: var(--radius-md);
  --radius-chip: var(--radius-full);
  --focus-width: 2px;
  --focus-offset: 2px;
  --note-rule: 2px;
}
```

헤더와 활성 메뉴는 반경 0px이다. 카드 16px, 안내 12px, 검색·필터·범례 버튼·배지·첫 카드 버튼·원형 요소 999px을 쓴다. 가로 카드 버튼과 카드 적합도는 각각 12px·8px을 상속하지만 배경과 선이 없어 모서리가 드러나지 않는다. 검색창은 1px 투명 선, 필터는 1px border 색을 사용한다. 목업 외곽은 24px이며 뷰포트 440px 이하에서 0px이다.

## 7. Shadow · 깊이

```css
:root {
  /* [공통] 기존 투명도를 8자리 HEX로 반올림 */
  --shadow-0: none;
  --shadow-1: 0px 2px 6px #1436260D;
  --shadow-2: 0px 4px 12px #14362614;
  --shadow-3: 0px 8px 24px #1436261F;
}
```

| 단계 | 적용 기준 |
|---|---|
| 0 | 기본값. 입력·필터·패널·안내·하단 메뉴는 선과 배경으로 구분 |
| 1 | S01 반복 카드 외곽에만 사용. 카드 내부 요소는 0 |
| 2 | 콘텐츠 위에 겹치는 영역용 예비값 |
| 3 | 모달용 예비값. 현재 정적 프레임에는 사용하지 않음 |

## 8. Components · 컴포넌트

```css
:root {
  /* [공통] 아래 높이는 사진·아이콘을 제외하고 최소 높이 */
  --height-action: 48px;
  --height-control: 44px;
  --height-compact: 36px;
  --height-filter: 32px;
  --filter-width: 62px;
  --filter-width-health: 82px;
  --height-tag: 24px;
  --height-textarea: 96px;
  --height-nav-item: 48px;
  --size-save: 32px;
  --size-check: 20px;
  --touch-min: 44px;
  --photo-overlay-inset: 8px;
  --badge-padding-y: 2px;
  --badge-padding-x: 6px;
  --bubble-max: 301px;
  --nav-padding-top: 12px;
  --nav-padding-bottom: 20px;
  --button-bg: var(--color-primary);
  --button-fg: var(--color-on-primary);
  --card-bg: var(--color-surface);
  --card-shadow: var(--shadow-1);
}
```

높이는 사진·아이콘처럼 고정 크기를 지정한 경우 외에는 최소 높이다. 모든 치수는 border-box 기준이며 안내 아이콘만 content-box다. 패딩 두 값은 상하·좌우 순이다.

### 8.1 탐색과 내비게이션

| 요소 | 확정 치수와 구성 | 표현 |
|---|---|---|
| `header` / `.status` | 좌우 19px, 헤더 마진 0px. 상태 표시 패딩 14px 4px 0px, 신호 66×14px | 흰 배경, text 글자. 시각 12px/18px, 700 |
| `.heading` / `.link` | 높이 44px, 상하 마진 14px. 우측 화살표 16px | 🪴 식물 찾기 H1, 내 양육 환경 Label, 이모지는 장식용 |
| `.searchbox` | 350×44px, 패딩 8px 12px, 돋보기 20px | 회색 캡슐. 입력 Body, 안내 문구 Small |
| `.content > .filters` | 상하 패딩 13px, 간격 5px. 높이 32px, 좌우 패딩 4px, 화살표 12px | 투명 면, 밝은 선, Caption. 지역·종류·채광·난이도·건강 상태 순 |
| `.section` | 위 4px, 아래 12px. 개수 패딩 2px 8px | H2 바로 옆에 라임색 총 개수 캡슐과 ink 색 Caption. 다음 줄에 왼쪽 정렬 범례. 행·열 간격 8px |
| `.grid > .notice` | 첫 식물 바로 아래. 패딩 12px, 아이콘 24px과 패딩 8px으로 구성한 40px 흰 원 | 라임 면, 집 아이콘과 제목은 text, Label 아래 4px, 본문 Small·secondary |
| `nav` | 388px 안에서 5등분, 각 높이 48px, 위 12px·아래 20px, 아이콘 24px과 글자 간격 4px | 흰 바탕, 상단 divider, 일반 메뉴 Caption·secondary |
| `nav button[aria-current="page"]` | 탐색 한 항목, 배경 없음, 반경 0px | 돋보기 primary 채움과 2px 선, 글자 text·600 |

**반응형** · 390px 프레임에서 필터 4개는 각 62px, 마지막은 82px이다. CSS는 62:62:62:62:82 비율로 분할한다. 아래 조건은 `.concept` 너비를 기준으로 누적 적용한다.

| 컨테이너 폭 | 조정값 |
|---|---|
| 375px 이하 | 필터 열 비율 1:1:1:1:1.45, 패딩 0px, 내부 간격 1px. 공통 적합성 좌우 패딩 2px보다 `.feature .match`가 우선하여 0px 유지 |
| 345px 이하 | 필터 글자·화살표 세로 정렬, 상하 패딩 4px. 분양 배지 왼쪽 3px, 상태 점 숨김. `.feature .badge`의 좌우 패딩 7px 유지. 저장 오른쪽 5px |
| 345px 이하 추가 | 첫 카드 정보 좌우 패딩 10px, 버튼 좌우 패딩 8px. 가로 사진 최소 높이 190px. 배지는 여전히 위쪽, 가로 저장 버튼은 아래쪽에 유지 |

#### 적합도 범례와 카드의 연결

`.match-legend`는 모든 너비에서 별도 행을 차지한다. `width:100%`, 왼쪽 정렬, 여백 0px, 태그 사이 4px을 사용한다. 공간이 부족하면 태그 단위로 줄바꿈한다.

| 구성 | 치수 | 색상·표현 |
|---|---|---|
| 범례 버튼 | 최소 높이 24px, 위·오른쪽·아래·왼쪽 패딩 2px 4px 2px 6px | 흰 면, divider 1px, 반경 999px, secondary 글자 |
| 숫자 `b` | 최소 폭 16px, 높이 16px, 상태명과 간격 4px | 배경 `#EEF0EE`, 글자 `#151515`, 중앙 정렬, 원형 |
| 카드 `.match` | 문구와 아이콘을 각각 `span`으로 분리 | 첫 카드는 흰 글자, 가로 카드는 상태별 전경색. 아이콘의 접근성 이름에 판정 포함 |

```html
<div class="section">
  <h3>분양 식물</h3><span>총 4개</span>
  <ul class="match-legend" aria-label="양육환경 적합도">
    <li><button type="button" aria-label="적합 게시물 2개">🟢 적합<b>2</b></button></li>
    <li><button type="button" aria-label="보완필요 게시물 1개">🟠 보완필요<b>1</b></button></li>
    <li><button type="button" aria-label="정보부족 게시물 1개">🟡 정보부족<b>1</b></button></li>
  </ul>
</div>
<!-- 카드 내부 예시 -->
<div class="match"><span>양육환경 적합:</span> <span role="img" aria-label="정보부족">🟡</span></div>
```

| 범례 | 카드에서 읽히는 판정 | 예시 식물 | 수량 |
|---|---|---|---:|
| 🟢 적합 | 적합 | 몬스테라, 스투키 | 2 |
| 🟠 보완필요 | 보완 필요 | 아레카야자 | 1 |
| 🟡 정보부족 | 정보부족 | 고무나무 | 1 |

숫자와 `aria-label`은 정적 HTML에 기록되어 있다. 식물 목록을 바꿀 때는 적합도별 수량과 접근성 이름을 함께 갱신하고 합계가 총 개수와 일치하는지 확인한다. 입양 조율 중인 고무나무도 포함한다. 태그 선택이나 자동 집계 기능은 없다.

### 8.2 식물 카드와 환경 안내

**구조 계약** · `.grid`의 첫 자식이 반드시 `article.card`여야 한다. 첫 자식 앞에 안내나 제목을 삽입하면 `:first-child`가 적용되지 않는다. 안내는 첫 번째와 두 번째 식물 사이에 한 번 넣는다. 두 카드 유형은 같은 마크업을 공유한다.

```text
.grid
  article.card.positive           첫 식물
    .photo.monstera
      [role="img"] + .badge + button.save
    .info
      h4 + .area + .health + .match + button.cta
  .notice                         양육 환경 안내
  article.card.positive           스투키
  article.card.caution            아레카야자
  article.card.unknown            고무나무
```

**공통** · 흰 카드, 1px divider, 16px 반경, shadow-1을 사용한다. 관심 저장은 흰 원 32px 안에 하트 20px을 넣고 식물명과 ‘관심 저장’을 접근성 이름으로 제공한다. 상세 보기는 Label과 16px 화살표, 최소 높이 36px을 공유한다.

**분양 배지** · 사진 좌상단 8px, 최소 높이 24px, 패딩 5px 7px, 11px/14px·500으로 중앙 정렬한다. 전경색 점은 지름 6px, 글자와 간격 4px이다. 다음은 루트의 기본 패딩을 덮어쓰는 실제 변수다.

```css
.feature .badge {
  --badge-padding-y: 5px;
  --badge-padding-x: 7px;
}
```

**적합도 문구** · 12px/18px·600, 배경 없음, 패딩 4px 0px. 문구와 아이콘은 4px 간격으로 왼쪽 정렬한다. 두 요소 사이에서만 줄바꿈하며 행 간격은 0px이다.

| 역할 | 첫 카드 `.card:first-child` | 가로 카드 `.card:not(:first-child)` |
|---|---|---|
| 사진 | 카드 최소 높이 282px. 사진은 내부 전체를 절대 배치로 채움 | 왼쪽 39%, 높이 100%, 최소 162px |
| 저장 | 오른쪽 위 8px | 오른쪽 아래 8px |
| 정보 | 하단에 `--scrim`을 깔고 2열 `1fr auto`, 간격 6px, 패딩 54px 16px 16px | 오른쪽 열에 세로 배치, 패딩 10px 12px |
| 이름·지역 | 첫 행 왼쪽 이름 24px/32px·600, 오른쪽 흰 지역명과 핀 | 이름 16px/22px·600, 아래 4px 간격으로 secondary 지역명과 핀 |
| 건강 | 왼쪽 둘째 행, 흰 글자, 선·마진·패딩 없음 | 위 4px, 구분선 없음, 위 패딩 4px·아래 8px, 상태 전경색. 값은 600 |
| 양육 환경 | 왼쪽 셋째 행, 내용 폭에 맞춤, 마진 0px | 정보 열 내부 폭 전체, 위 자동 여백·아래 8px |
| 상세 보기 | 오른쪽 둘째·셋째 행을 합쳐 중앙 정렬. primary 면과 text 글자, 캡슐, 아이콘 간격 8px | 정보 열 내부 폭 전체, 투명 배경과 positive-fg 전경. 글자·화살표 간격 4px, 오른쪽 정렬 |

첫 카드는 `isolation:isolate`로 사진과 본문을 한 그룹으로 묶고 사진을 `z-index:-1`로 둔다. 어두운 그라데이션은 정보 영역에만 적용한다. 상세 보기 패딩은 첫 카드 8px 12px, 가로 카드 8px 0px이다.

**상태 재사용** · `.card`가 `--fg`와 `--bg`를 positive 쌍으로 초기화한다. `.caution`과 `.unknown`은 두 변수를 함께 바꾼다. 가로 카드의 건강·적합도 문구는 `--fg`를 공유한다. 적합도 아이콘은 HTML에 별도로 지정한다. `--bg`는 03의 적합도 배경에 사용하지 않는다. 첫 카드의 건강 글자는 흰색을 상속한다. 배지는 기본 positive이며 `.progress`만 별도로 바뀐다.

| 예시 | 카드 / 배지 클래스 | 분양 · 건강 · 양육 환경 |
|---|---|---|
| 몬스테라, 스투키 | `.card.positive` / `.badge` | 분양 가능 · 양호 · 적합 |
| 아레카야자 | `.card.caution` / `.badge` | 분양 가능 · 관리 필요 · 보완 필요 |
| 고무나무 | `.card.unknown` / `.badge.progress` | 입양 조율 중 · 미확인 · 정보 부족 |

### 8.3 [구현] S02–S10 상세·신청·선정·인계·관리

전체 보드는 `.journey` 내부에 사용자 흐름별 `.stage`와 프레임 모음 `.frames`를 둔다. 각 `article.concept.forest.flow` 상단의 `.frame-title`과 `.frame-meta`에 화면 ID·화면명·상태를 표시한다. 전환 메모는 `.phone` 바깥에 둔다. S01은 `.flow` 대신 `.feature`를 적용한다.

| 흐름 | 화면과 상태 수 |
|---|---|
| 탐색·환경 | S01 식물 찾기 1개, S02 내 양육 환경 4개 |
| 상세·신청·결과 | S03 식물 상세 7개, S04 입양 신청 5개, S05 신청 내역 6개 |
| 등록·선정 | S06 식물 등록·수정 4개, S07 신청자 관리 5개 |
| 인계·사후 관리 | S08 채팅·인계 조율 4개, S09 나의 식물 3개, S10 식물 관리 상세 5개 |

보드의 최대 열 수는 1266px 이상에서 3열, 852~1265px에서 2열, 851px 이하에서 1열이다. 437px 이하에서는 보드 좌우 패딩을 없앤다. 프레임 자체는 최대 390px이다. 프레임 그림자와 외부 설명은 제품 내부 요소와 분리한다.

**실제 보드 토큰** · 다음 변수는 `screens.css`의 보드와 입력·패널에 쓰인다. `--tone`과 `--tint`는 `data-tone`을 지정한 요소 및 자손에서만 유효하다.

```css
.journey {
  --board-gap:var(--space-6);
  --board-ink:var(--color-primary-dark);
  --body-font:var(--weight-regular) var(--font-size-body)/var(--line-body) var(--font-family);
  --card-font:var(--weight-semibold) var(--font-size-card)/var(--line-card) var(--font-family);
  --detail-font:var(--weight-semibold) var(--font-size-h3)/var(--line-h3) var(--font-family);
  --check-radius:var(--radius-xs);
  --panel-gap:var(--space-3);
  --form-gap:var(--space-4);
  --field-padding:var(--space-2) var(--control-padding-x);
  --row-padding:var(--space-2);
  --frame-shadow:0 8px 28px #1436260A;
}
[data-tone=positive] {--tone:var(--positive-fg);--tint:var(--positive-bg)}
[data-tone=progress] {--tone:var(--progress-fg);--tint:var(--progress-bg)}
[data-tone=unknown] {--tone:var(--unknown-fg);--tint:var(--unknown-bg)}
[data-tone=closed] {--tone:var(--closed-fg);--tint:var(--closed-bg)}
[data-tone=caution] {--tone:var(--caution-fg);--tint:var(--caution-bg)}
[data-tone=error] {--tone:var(--error-fg);--tint:var(--error-bg)}
```

| 요소 | [원본] | [구현] screens.css |
|---|---|---|
| 정보 패널 `.panel` | 패딩 11px, 상하 12px | 패딩 12px, 간격 12px, surface, divider, 반경 16px. Card 제목 아래 8px, Small 문단 사이 8px |
| 소제목·본문 `.small-title` / `.body-copy` | 16px / 12px | H3 위 16px·아래 8px. 상세 본문 Body, 보조 설명 Small, 문단 사이 8px |
| 비교 행 `.pair` | 열 간격 12px, 상하 7px | 열 간격 12px 유지, 상하 8px, Small. 왼쪽 항목명과 오른쪽 값 상단 정렬, 마지막 행 외 하단 divider |
| 입력 `.field` | 마진 13px, 입력 높이 38px, 여러 줄 64px | 필드 간격 16px. Label 아래 8px, 입력·선택 44px, 여러 줄 96px, 패딩 8px 12px. Body, surface, control 선, 반경 12px |
| 동의·선택 `.check` | 상하 10px, 입력 우측 7px | 행 높이 44px, 20px 체크박스 또는 라디오, 간격 8px, Small. 체크박스 반경 4px, 라디오 원형, 선택 시 primary와 흰 표시 |
| 안내·결과 `.feedback` | 패딩 10px, 점선 | 패딩 12px, 상하 12px, 반경 12px. 결과에 맞는 색 쌍, 같은 전경색 1px 실선, Label 아래 4px, 본문 Small |
| 주석 `.note` / `.muted` | 좌측 선 2px, 보조 글자 11px | 주석 위 12px, 좌측 primary 2px, 패딩 8px 10px, Small. 프레임 밖의 전환·설계 메모에 사용. 보조 문구는 Caption·text-secondary |
| 빈 상태 `.empty` | 상하 마진 70px, 패딩 25px 12px | 마진 유지, 패딩 24px 12px, 반경 16px, divider, 중앙 정렬. Card 제목과 Small 설명 사이 8px |
| 대화 `.bubble` | 최대 폭 86%, 패딩 10px | 350px 기준 최대 301px, 더 좁으면 가용 폭의 86% 이내. 패딩 12px, 간격 12px, 반경 16px, Small. 상대는 왼쪽 surface·divider, 본인은 오른쪽 primary-light |
| 하단 액션 `.actions` | 패딩 14px 19px, 간격 8px | 패딩·간격 유지, 상단 divider, surface. 기존 버튼 순서와 세로 배치 유지 |
| 주요 버튼 `.flow .cta` | 높이 36px 이상 | 폭 350px, 높이 48px, 패딩 12px 16px, Label, button-bg·button-fg, 반경 12px, 선 없음 |
| 보조 버튼 `.secondary` | 높이 32px 이상, 액션 안 36px 이상 | 부모 안쪽 폭 전체, 높이 44px, 패딩 8px 12px, Label·positive-fg, surface, control 선, 반경 12px |

**상태별 변형**

- `.panel:has(> .tag)`는 제목과 상태를 두 열에 배치하고 나머지 내용을 전체 폭에 둔다. `.tag`는 Caption, 패딩 2px 8px, 최소 높이 24px이다. S01의 사진 배지나 수량 태그와 구분한다.
- `.panel[data-tone]`은 배경에 `--tint`, 제목에 `--tone`을 사용한다. `.feedback`은 같은 색 조합에 전경색 테두리를 적용한다. 신청자 패널에서 라디오가 선택되면 positive 선과 배경을 쓴다.
- 비활성 액션은 disabled-bg와 disabled-fg, divider 선을 적용한다. S09의 본문에 들어가는 ‘관리 정보 확인’에도 `.flow .cta` 전체 폭 규칙을 적용한다.

### 8.4 상태와 터치 영역

- **[확정]** 버튼의 `:focus-visible`과 검색 영역의 `:focus-within`에 2px 실선과 2px 간격을 적용한다. 필터·저장·상세 보기의 가상 요소는 최소 44×44px이며 저장 버튼은 각 방향 6px 확장한다.
- **[구현]** 전체 보드에서 `.journey .phone`은 `pointer-events: none`이다. 선택, 저장 완료, 오류, 비활성 등은 독립 프레임으로 표현하며 화면 전환이나 필터 동작은 구현하지 않았다.

## 9. Image & Icon · 이미지와 아이콘

```css
:root {
  /* [공통] */
  --icon-default: 24px;
  --icon-small: 16px;
  --icon-stroke: 1.75px;
  /* [공통] */
  --icon-save: 20px;
  --icon-chevron: 12px;
  --icon-stroke-active: 2px;
  --icon-gap: var(--space-2);
}
```

- **사진** · `--photos`는 CSS에 내장한 2×2 예시 JPEG다. `.monstera`는 좌상단, `.stuckyi`는 우상단, `.palm`은 좌하단, `.rubber`는 우하단을 표시한다. `role="img"`와 품종별 설명을 유지한다. 실제 분양 사진에는 이 스프라이트 좌표를 적용하지 않는다.
- **크롭** · 사진 영역을 인라인 크기 컨테이너로 두고 3:2 이미지 폭을 `max(204cqw, calc(var(--picture-height, 98px) * 3.06))`로 계산한다. 중앙 기준 가로 이동은 왼쪽 사진 −25%, 오른쪽 −75%이며 세로 이동은 위 −25%, 아래 −75%다. 98px은 공통 대체값이다.
- **아이콘** · HTML의 SVG `symbol`을 `use`로 참조한다. 기본 선은 1.75px, 끝과 연결부는 round이며 색은 currentColor를 따른다. 제목은 장식용 이모지다. 외부 아이콘 패키지 의존성은 없다.
- **[구현]** S03·S06·S09의 `.tall-photo` 높이는 140px이다. 등록 사진이 비어 있는 S06 상태는 카메라 아이콘과 점선으로 표시한다.

### 확정안 검수 메모

- S01 두 파일의 카드 순서·범례 수·아이콘과 접근성 이름을 대조한다. 가로 카드에서 건강 행 구분선, 적합도 배경, 상세 보기 배경이 없어야 한다.
- 기본 검수 폭은 390px이다. 375px·345px 조건에서 필터, 분양 배지, 저장 버튼의 겹침과 한글 줄바꿈을 확인한다.
- 기존 대비 목표는 일반 글자 4.5:1, 주요 표시 3:1이다. 흰 바탕의 활성 돋보기는 약 1.9:1로 목표에 미달한다. 현재 확정색은 유지하고 후속 접근성 검토 대상으로 기록한다.
