---
name: motion-library
description: 앱·웹 UI 모션 45가지(M01–M45) 번호 사전과 적용 기준. 화면·페이지·대시보드·컴포넌트를 만들거나 고칠 때, 사용자가 모션·애니메이션·인터랙션을 말하거나 "M22"처럼 번호로 부를 때 사용한다.
---

# 모션 사전 (M01–M45)

사용자가 정한 공용 모션 목록이다. 사용자는 번호(예: "M22 넣어 줘")나 이름으로 부른다.
대시보드: https://claude.ai/artifact/5Ha5dnGNmYzM8XSRUHA66w (카드마다 데모·요청 문장).

## 적용 방법

1. 사용자가 번호나 이름으로 부르면 그 모션을 아래 사양대로 만든다.
2. 사용자가 모션을 말하지 않았어도 UI를 만들 때는 상황에 맞는 모션을 이 표에서 골라 조화롭게 넣는다. 고른 모션은 결과 보고에 번호로 한 줄 적는다(예: "적용: M02 스켈레톤, M22 토스트, M37 페이드 업").
3. 화면 하나에 반복 모션(스피너·펄스·띠 흐름 등)은 꼭 필요한 곳에만 둔다. 숫자를 읽는 보고서·대시보드는 M02·M13·M17·M29·M35·M37 정도로 절제한다.
4. 하루 수백 번 쓰는 동작(단축키·명령창)에는 모션을 넣지 않는다. M21 컨페티 같은 축하는 첫 구매·완료처럼 드문 순간에만 쓴다.

## 공통 기준

- 곡선: 들어올 때 `cubic-bezier(0.23,1,0.32,1)`, 화면 안 이동 `cubic-bezier(0.77,0,0.175,1)`. UI에 ease-in 금지.
- 시간: 버튼 눌림 100–160ms, 툴팁 125–200ms, 드롭다운 150–250ms, 모달·시트·토스트 200–500ms. 그 외 UI는 300ms 이하.
- 함께 들어오는 요소는 30–80ms 스태거. `scale(0)`이 아니라 0.9 안팎에서 시작.
- transform·opacity만 움직인다. `prefers-reduced-motion: reduce`면 끄거나 페이드로 바꾼다.
- 눌리는 요소는 44px 이상, 포커스 링 유지, 상태는 aria-pressed / aria-checked / aria-selected로 알린다.
- 더 깊은 판단(곡선·스프링·제스처)은 emil-design-eng 플러그인의 animate, review-animations 스킬을 따른다.

## 목록

### 로딩·대기

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M01 | 스피너 (Spinner) | 저장·결제 직후처럼 짧게 기다릴 때 | 회전 0.8s linear 반복 |
| M02 | 스켈레톤 (Skeleton) | 화면 틀이 정해진 목록을 불러올 때 | opacity 1→0.5 1.4s 반복 |
| M03 | 시머 (Shimmer) | 스켈레톤이 멈춘 화면처럼 보이지 않게 | 그라데이션 위치 이동 1.2s linear |
| M05 | 당겨서 새로고침 (Pull to refresh) | 피드·목록을 최신으로 다시 받을 때 | 끌기 거리에 비례, 놓으면 300ms 복귀 |
| M06 | 무한 스크롤 (Infinite scroll) | 끝없는 피드·검색 결과 | 끝 300px 전에 미리 요청 |
| M08 | 점 로딩 (Dot loader) | 버튼 안처럼 좁은 곳에서 기다릴 때 | scale .6→1, 점마다 150ms 지연 |

### 상태·진행

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M04 | 펄스 (Pulse) | 내 위치·녹음 중처럼 지금 살아 있음을 알릴 때 | scale 1→4, opacity .5→0, 1.6s ease-out |
| M07 | 타이핑 인디케이터 (Typing indicator) | 채팅에서 상대가 답장을 쓰는 중일 때 | 점마다 150ms 지연, 1.2s 반복 |
| M09 | 페이지 인디케이터 (Page indicator) | 넘기는 배너·온보딩 화면 | width 8→24px 250ms ease-out |
| M10 | 알림 배지 (Notification badge) | 안 읽은 알림·장바구니 개수 | scale .6→1.15→1 300ms |
| M11 | 닷 (Dot) | 숫자 없이 새 소식만 알릴 때 | 지름 8–10px, 흰 테두리 2px |
| M12 | 라이브 배지 (Live badge) | 생방송·실시간 이벤트 표시 | 점 opacity 1→.2 1.4s 반복 |
| M13 | 진행 바 (Progress bar) | 올리기·내려받기처럼 진행률을 알 때 | 실제 진행률에 맞춰 width, 숫자 tabular |
| M14 | 무한 진행 (Indeterminate progress) | 얼마나 걸릴지 모르는 작업 | 1.4s ease-in-out 반복 |
| M15 | 단계 표시 (Step indicator) | 주문·예약처럼 여러 단계로 나뉜 흐름 | scaleX 0→1 300ms ease-out |
| M16 | 원형 진행 (Circular progress) | 좁은 자리에 진행률을 보여 줄 때 | stroke-dashoffset, 숫자 tabular |
| M17 | 스크롤 진행 바 (Scroll progress bar) | 긴 글·상세 페이지를 읽을 때 | scaleX = 스크롤 비율 |

### 완료·피드백

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M18 | 버튼 로딩 (Button loading) | 버튼을 누르고 결과를 기다릴 때 | 폭 고정, disabled, 눌림 scale .97 |
| M19 | 체크 그리기 (Check draw) | 주문 완료처럼 일이 끝났음을 확인시킬 때 | 원 300ms + 선 400ms(200ms 뒤) |
| M21 | 컨페티 (Confetti) | 첫 구매처럼 축하할 순간(드물게) | 조각 30–40개, 1s 안에 종료 |
| M22 | 토스트 (Toast) | 저장·찜처럼 가볍게 알리고 사라질 때 | 아래에서 20px 올라옴 300ms, 2s 유지 |
| M23 | 스낵바 (Snackbar) | 삭제처럼 되돌릴 수 있어야 할 때 | 4s 유지, 되돌리기 누르면 즉시 닫힘 |
| M24 | 흔들기 (Shake) | 잘못 입력했음을 바로 알릴 때 | ±6px 3회 360ms |

### 반응·좋아요

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M25 | 좋아요 버튼 (Like button) | 게시물·리뷰에 공감 표시 | scale .6→1.15→1 320ms |
| M26 | 더블 탭 좋아요 (Double-tap like) | 사진 위에서 바로 좋아요 | 큰 하트 800ms 후 사라짐 |
| M27 | 북마크 (Bookmark) | 나중에 다시 볼 것을 저장할 때 | translateY 3px 250ms |
| M28 | 별점 (Star rating) | 리뷰 점수를 매길 때 | 별마다 40ms 지연 |
| M29 | 숫자 롤링 (Number rolling) | 좋아요 수·가격처럼 숫자가 바뀔 때 | 자릿수별 translateY 450ms |
| M30 | 찜 버튼 (Wishlist button) | 숙소·상품을 담아 둘 때 | 하트 pop 300ms + 글자 교체 |

### 선택 컨트롤

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M20 | 체크박스 (Checkbox) | 여러 항목을 고를 때 | 배경 150ms + 체크 선 220ms |
| M31 | 스위치 (Switch) | 알림처럼 바로 적용되는 설정 | 손잡이 250ms ease-out |
| M32 | 세그먼트 (Segmented control) | 일·주·월처럼 보기 방식을 바꿀 때 | translateX 250ms ease-out |
| M33 | 라디오 (Radio button) | 배송 방법처럼 하나만 고를 때 | 점 scale 0→1 200ms |
| M34 | 칩 (Chip) | 필터 여러 개를 고를 때 | 색 전환 150ms |
| M35 | 탭 인디케이터 (Tab indicator) | 홈·저장·프로필처럼 탭을 오갈 때 | translateX 250ms ease-out |
| M36 | 스테퍼 (Stepper) | 인원·수량을 하나씩 늘리고 줄일 때 | 최소·최대에서 disabled |

### 웹 스크롤

| 번호 | 이름 | 언제 쓰나 | 사양 |
|---|---|---|---|
| M37 | 페이드 업 (Fade up) | 섹션 내용이 화면에 들어올 때(W01) | opacity 0→1, y 16→0, 500ms ease-out |
| M38 | 패럴랙스 (Parallax) | 히어로·사진 섹션에 깊이감(W02) | 배경 이동 = 스크롤 × 0.3 |
| M39 | 스티키 헤더 (Sticky header) | 스크롤해도 메뉴를 계속 써야 할 때(W03) | padding·그림자 200ms |
| M40 | 가로 스크롤 (Horizontal scroll) | 사례·제품을 옆으로 넘겨 보여 줄 때(W04) | sticky + translateX = 진행률 |
| M41 | 스케일 인 (Scale in) | 이미지·카드를 강조하며 등장시킬 때(W05) | scale .92→1 + opacity, 500ms |
| M42 | 텍스트 리빌 (Text reveal) | 큰 제목을 인상적으로 보여 줄 때(W06) | 단어별 y 105%→0, 80ms 간격 |
| M43 | 스태거 (Stagger) | 카드 여러 장이 함께 등장할 때(W07) | 카드마다 60ms 지연 |
| M44 | 진행 바(읽기) (Reading progress) | 긴 페이지에서 남은 분량을 알릴 때(W08) | scaleX = 스크롤 비율 |
| M45 | 무한 흐름 띠 (Infinite marquee) | 고객사 로고·키워드를 끝없이 흘릴 때(W09) | 10s linear 반복, hover 시 정지 |

출처: M01–M36은 우디디자인랩 「앱 속 모션 36가지」 분류, M37–M45는 사용자가 준 웹 스크롤 모션 9개(W01–W09). 설명과 사양은 다시 썼다.
