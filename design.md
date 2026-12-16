# design.md · clinic-crm-sample 디자인 시스템 (직원용 CRM)

> 출처: 개인 Figma 사본 「TNH - AI 실습 자료」의 「디자인」 섹션과 「화면 설계서」 영역을 읽기만 해서 정리했다. Figma 파일은 수정하지 않았고, 링크와 파일 키, 화면 속 글은 이 파일에 남기지 않았다.
> 값은 Figma 변수 이름 그대로 옮겼다. 확인되지 않은 것은 「근거 없음」, 팀이 정하지 않은 것은 「결정 필요」로 둔다.
> 이 저장소의 `docs/design-rules.md`(D-01~06)를 대체하지 않는다. 그 규칙 아래에서 쓸 **토큰과 컴포넌트의 근거 표**다.

## 1. 이 저장소와 Figma의 관계
- 이 Figma는 병원 직원이 쓰는 예약 · 상담 화면(예약 생성 · AI 예약 감지 · 예약 변경 · 예약 취소)이다. 직원용 CRM인 이 저장소와 같은 쪽의 화면이다.
- 코드 쪽에는 색 · 간격 · 글꼴 값이 아직 없다. 화면 코드는 문구 키(`ko.json`)와 정책 값(`policy.js`)만 갖고 있다. 아래 토큰을 코드에 옮기는 일은 이 파일의 범위 밖이다.
## 2. 색 토큰 (Figma 변수 이름 그대로)

### 2-1. 브랜드 · 동작
| 토큰 | 값 | 쓰임 |
|---|---|---|
| `Blue/200` · `Button/Primary_Solid Default Bg` · `Background/Nav` · `Line/Primary` · `Icon/Primary_Ic` · `Font/text-primary` | `#0084ff` | 기본 강조 색 (주요 버튼, 내비게이션, 활성 선·아이콘·글자) |
| `Button/Primary_Solid Hover Bg` | `#0077e6` | 주요 버튼 호버 |
| `Button/Primary_Solid Default Text` · `Font/text-on-primary` | `#ffffff` | 파란 바탕 위 글자 |
| `Background/Surface3` | `#e6f3ff` | 연한 파랑 바탕 |
| `Icon/Primary_Ic_2` | `#b0d9ff` | 연한 파랑 아이콘 |
| `Hover/Nav Select Active` | `#c4e3ff80` | 내비게이션 선택 상태 |

### 2-2. 글자
| 토큰 | 값 |
|---|---|
| `Font/text-title` | `#202326` |
| `Font/text-default` · `Font/text-active` | `#41454b` |
| `Font/text-standard 07` | `#545960` |
| `Font/text-standard 06` · `Font/text-on-secondary` | `#707780` |
| `Font/text-standard 05` | `#8c95a1` |
| `Font/text-standard 04` | `#969eab` |
| `Font/text-muted` | `#a8b2c1` |
| `Font/text-negative` | `#ff5353` |
| `Font/text-additional-02` | `#ff7700` |

### 2-3. 선 · 바탕 · 호버
| 토큰 | 값 |
|---|---|
| `Line/Default` | `#eaedf2` |
| `Line/Secondary` · `Line/Default_4` | `#d9e0e9` |
| `Line/Tertiary` | `#a8b2c1` |
| `Background/Surface` · `Surface2` · `Card` · `Normal2` · `Text editor` | `#ffffff` |
| `Background/Normal4` | `#f8f9fb` |
| `Background/Sheet` | `#eaedf2` |
| `Background/Dim` | `#41454bb2` (모달 뒤 어둡게) |
| `Hover/Tertiary Hover` | `#f5f6f9` |
| `Hover/Primary Hover` · `Menu/Hover Default` | `#eaedf2` |

### 2-4. 상태 · 배지
| 토큰 | 값 | 비고 |
|---|---|---|
| `Background/Etc/Online` / `Offline` | `#12d700` / `#969eab` | 온라인 표시 점 |
| `Background/Badge/Red_Ic` · `Icon/Negative_Ic` | `#ff5353` | 빨강 계열 |
| `Background/Etc/Badge_5` | `#ffe3e9` | 빨강 배지 바탕 |
| `Background/Badge/Gold_Ic` | `#ff7700` | 주황 계열 |
| `Background/Etc/Badge_1` | `#fff0db` | 주황 배지 바탕 |
| `Background/Badge/Default_Ic` | `#a8b2c1` | 기본 배지 |
| `Background/Etc/Badge_4` | `#eaedf2` | 기본 배지 바탕 |
| `Background/Badge/Gray_Ic` | `#41454b` | 회색 배지 |
| `System/Green/700` · `System/Green/500` | `#2ed085` · `#16a34a` | 성공 계열 |
| `System/Yellow/700` | `#ffd373` | 노랑 계열 |

### 2-5. 버튼 · 입력
| 토큰 | 값 |
|---|---|
| `Button/Neutral_Solid Default Bg` / `Text` | `#eaedf2` / `#41454b` |
| `Button/Neutral_Solid Disabled Bg` / `Text` | `#eaedf2` / `#ffffff` |
| `Button/Neutral_Line Default Bg` / `Border` / `Text` | `#ffffff` / `#d9e0e9` / `#41454b` |
| `Button/Neutral_Line Hover Bg` · `Press Bg` | `#eaedf2` · `#d9e0e9` |
| `Button/Secondary_Solid Default Text` | `#0084ff` |
| `Input box/Line/BorderDefault` · `BorderFocused` | `#d9e0e9` · `#0084ff` |
| `Input box/Line/BgDefault` · `BgHover` | `#ffffff` · `#f5f6f9` |
| `Input box/Line/ErrorMessage` · `LabelEssential` | `#ff5353` |
| `Input box/Line/HelperMessage` · `Bg/Placeholder` · `TextDisabled` | `#a8b2c1` |
| `Input box/Line/Label` · `TextActive` | `#41454b` |
| `Input box/Line/TextDefault` | `#707780` |

### 2-6. AI 표시 (AI 예약 감지 화면)
| 토큰 | 값 |
|---|---|
| `AI/FG` · `AI/FG 2` · `System/Violet/400` | `#9333ea` |
| `AI/BG` | `#bd2fff0f` |
| `AI/Border` | `#9333ea29` |
| `System/Violet/600` | `#bd89ea` |

AI가 작성한 항목은 보라 계열로 구분한다. (화면 설계서의 「AI 작성 항목 강조 표시 가이드」 프레임 이름으로 확인)

## 3. 글자 스타일

기본 글꼴은 **Pretendard**, 자간은 모든 스타일에서 `-2`로 정의되어 있다. (단위는 Figma 변수 출력에 표시되지 않아 근거 없음)

| 스타일 | 굵기 | 크기 / 줄 높이 |
|---|---|---|
| `Title 2` | Bold | 20 / 30 |
| `Title 3` | Bold | 18 / 24 |
| `Title 4` | Bold | 16 / 24 |
| `Subtitle 1` | Bold | 14 / 20 |
| `Body 1` | Medium | 16 / 20 |
| `Body 2` | Medium | 14 / 18 |
| `Body 3` | Regular | 14 / 18 |
| `Body 4` | Bold | 13 / 14 |
| `Body 5` | Medium | 13 / 16 |
| `Body 6` | Regular | 13 / 16 |
| `Body 7` | Bold | 12 / 18 |
| `Body 8` | Medium | 12 / 16 |
| `Caption 1` | Medium | 12 / 20 |
| `Btn 1` | Bold | 16 / 20 |
| `Btn 2` | Bold | 14 / 20 |
| `Input 1` | Regular | 16 / 20 |
| `Input 2` | Medium | 16 / 20 |
| `Input 3` | Medium | 14 / 16 |
| `Input 4` | Regular | 14 / 16 |

## 4. 간격 · 모서리 · 그림자

| 종류 | 값 |
|---|---|
| 간격 `Spacing/` | 2 · 4 · 6 · 8 · 12 · 16 · 24 · 32 · `max` 80 |
| 모서리 `Corner/radius-` | 2 · 4 · 8 |
| `Shadow/200` | 그림자 2겹: (0, 8) 번짐 8 퍼짐 -4 `#18274B14` + (0, 4) 번짐 6 퍼짐 -4 `#18274B1F` |
| `Shadow/300` | 그림자 2겹: (0, 8) 번짐 16 퍼짐 -6 `#18274B14` + (0, 6) 번짐 8 퍼짐 -6 `#18274B1F` |

## 5. 컴포넌트

「디자인」 섹션에서 확인한 컴포넌트 이름과 크기다. 크기는 화면에 놓인 인스턴스의 값이고, 여러 값이 있으면 많은 순으로 적는다.

| 컴포넌트 | 확인된 크기 | 비고 |
|---|---|---|
| `Button` | 높이 **40**(다수), 높이 **32**(일부) | 두 높이가 섞여 있다 |
| `UtilityButton` | 24 · 32 · 20 · 26 (정사각) | 아이콘 버튼 |
| `Badge` | 높이 20(다수), 32 | |
| `TextInputBox` | 높이 40(다수), 32. 여러 줄 `TextInputArea`는 높이 104 | |
| `SelectMenu` | 높이 32 | |
| `Counter` | 32×24, 32×16 | |
| `Modal` | 폭 430 | 높이 576 · 685 |
| `Popover` | 폭 366 | |
| `Header` | 높이 90 · 84 | |
| `Toast` · `Message` · `Profile` · `Search` · `HelperMessage` · `ListItem` · `Scroll` · `Chevron_Down` · `Bookmark` | 크기 근거 없음 | 이름만 확인 |

각 컴포넌트의 상태(호버 · 눌림 · 비활성)는 버튼과 입력 칸의 색 토큰에서만 확인했다. 그 외는 근거 없음.

## 6. 화면 설계서에서 확인한 흐름

Figma 「화면 설계서」 영역의 구역 이름이다. 화면 속 글은 가상 데이터라 옮기지 않았다.

- 예약하기 / 예약하기_FLOW
- 신규 예약 생성하기 (차트 연동 · 차트 미연동), 예약 생성 상태, 예약 생성 완료
- AI 예약 감지, AI 예약 감지 세부 항목
- 예약 변경 (차트 연동 완료), 예약 취소 (차트 연동 완료)
- 차트 미연동 케이스 (참고용)
- 디자인 영역의 별도 프레임: 예약 일시 선택 메뉴, AI 작성 항목 강조 표시 가이드

## 7. Figma 안에서 서로 어긋나 보이는 곳

| 번호 | 내용 |
|---|---|
| X1 | 같은 이름의 글자 스타일이 영역에 따라 다른 글꼴이다. `Title 2` · `Title 4` · `Body 2`는 「디자인」에서 Pretendard(20/30, 16/24, 14/18)이고, 화면 설계서 안에서는 Noto Sans KR(13, 15, 13)이다. 화면 설계서 쪽에는 `Subtitle 2`, `Desctipion/Title`(원문 철자)도 있다 |
| X2 | 색 체계가 두 가지다. 위의 `Blue/200` 계열과 별도로 `Primary(blue)/B40`~`B100`, `Secondary(navy)/N10`~`N100`, `Gray/Gray5`~`Gray100`, `Additional Colors/Mint · Coral · Teal · Violet`, `Sub Colors/Accent10`(`#EA0000`)이 화면 설계서 영역에서 쓰인다 |
| X3 | `System/Violet/200`은 `#ff168e`(분홍)로 정의되어 있어 이름과 색이 어울리지 않는다 |
| X4 | 버튼 높이가 32와 40으로 섞여 있다 |

## 8. 이 저장소 규칙(design-rules.md)과 Figma 대조

| 규칙 | Figma에서 확인한 것 |
|---|---|
| D-01 이름은 쓰임으로 부른다 | Figma 변수는 `Button/Primary_Solid Default Bg`처럼 분류/종류/상태 순서로 지어져 있다. 규칙의 `기능 / 화면 / 요소` 형식과 같은지는 근거 없음 |
| D-02 「Danger」 색 `color.action.danger`는 거절에만 | 이름이 `color.action.danger`인 변수는 없다. 가장 가까운 것은 `Font/text-negative` · `Icon/Negative_Ic`(`#ff5353`). **결정 필요**: 이 토큰을 danger로 부를지, 이름을 바꿀지 |
| D-03 색은 토큰 이름으로 | Figma 변수 이름이 곧 토큰이다. 위 2절 참고 |
| D-04 모서리 8px, 간격 단위 8px | 일치한다. `Corner/radius-8`, `Spacing/8` 있음. 단 2 · 4 · 6 · 12 · 16 · 24 · 32 · 80도 정의되어 있다 |
| D-05 엣지 케이스 다섯 상태, 거절 앞 확인 팝업 | `Modal`(폭 430), `Toast`, `HelperMessage`, `Popover`가 있다. 「예약 취소」 화면에 모달이 있는 것은 설계서 썸네일로만 확인. 로딩 · 오류 화면은 근거 없음 |
| D-06 미정 문구는 `[문구 필요]` | 이 파일에서도 같은 원칙을 쓴다 |

## 9. 결정 필요 안건(design-rules.md 2절)과 Figma 근거

| 안건 | Figma에서 알 수 있는 것 |
|---|---|
| A1 배지 이름 · 색 | 배지 색 토큰은 빨강(`Badge_5` 바탕 `#ffe3e9` / 글자 `#ff5353`), 주황(`Badge_1` 바탕 `#fff0db` / `#ff7700`), 기본 회색이 있다. 「예약 주의」 · 「노쇼 주의」 · 「예약 제한」 중 어느 이름에 어느 색인지는 근거 없음. **결정 필요** |
| A2 날짜 · 시간 표기 | 날짜 표기 규칙은 읽은 범위에서 근거 없음. 「예약 일시 선택 메뉴」 프레임이 별도로 있으나 형식은 확인하지 않았다 |
| A3 확정 · 거절 버튼 높이 | `Button`은 40(다수)과 32(일부)가 섞여 있다. 어느 버튼이 어느 높이인지는 확인하지 않았다. **결정 필요** |
| A4 네이밍 규칙 적용 범위 | Figma 쪽 X1 · X2 불일치(7절)를 함께 보고 결정 |

## 10. 아직 모르는 것
- 버튼 · 입력 칸의 비활성 · 오류 상태 화면 전체
- 고객 카드, 노쇼 배지, 병원 설정 입력 칸(「노쇼 제한 기준」)에 해당하는 Figma 프레임의 위치 (`docs/screen-map.md`의 F01~F06 중 F03 · F04 절은 비어 있음)
- 반응형 · 최소 화면 폭
- 접근성(색 대비) 검사 결과
## 11. 제안값 (확정 아님)

> 요청에 따라 **일반적으로 많이 쓰는 값**으로 채운 제안이다. 어떤 값이 가장 많이 쓰이는지 확인한 통계는 없어 그 점은 근거 없음이다. 팀이 정하기 전에는 확정이 아니며, 확정되면 위 절들에 반영하고 이 절을 지운다.

| 번호 | 항목 | 제안값 | 이유 |
|---|---|---|---|
| 1 | 버튼 높이 (A3) | 기본 **40**, 선택 메뉴 · 작은 줄 안에 들어가는 요소는 **32** | Figma에서 Button은 40이 다수이고, 높이 32는 SelectMenu와 같은 줄 요소에서 확인됨 |
| 2 | danger 토큰 (D-02) | color.action.danger = #ff5353 (Figma Font/text-negative · Icon/Negative_Ic의 별칭) | 규칙 이름을 유지하고 Figma에 있는 색에 연결 |
| 3 | 배지 (A1) | 제한 상태 이름 **「예약 제한」**, 빨강(바탕 #ffe3e9, 글자 #ff5353). 「예약 주의」 · 「노쇼 주의」는 쓰지 않음 | 코드는 제한 상태에서만 배지를 붙이므로 상태 이름과 일치시킴. 빨강 배지 토큰이 Figma에 있음 |
| 4 | 날짜 · 시간 (A2) | 12월 7일(월) 14:00 (24시간제) | 화면 대응표 F01의 12월 7일(월) 표기를 따르고, 알림 발송 시각도 24시간제임 |
| 5 | 네이밍 적용 범위 (A4) | 새 화면부터 적용, 기존 이름은 수정할 때 바꿈 | 한 번에 바꾸는 부담을 피하는 일반적인 방식 |
| 6 | 글꼴 | **Pretendard**로 통일. Noto Sans KR 스타일은 Pretendard로 대체 | 「디자인」 섹션의 기본 글꼴 |
| 7 | 색 체계 | Blue/200 계열 하나만 제품 화면에 사용. Primary(blue) · Secondary(navy) · Gray 계열은 화면 설계서 주석용 | 제품 화면 토큰이 Blue/200 계열 |