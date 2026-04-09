# 웹 Bug Bounty Figma 보드 템플릿

## 1. 파일 구조

- Ready SVG: [web_bug_bounty_core_surface_map.svg](C:/Users/User/Desktop/test/web_bug_bounty_core_surface_map.svg)
- Ready SVG: [web_bug_bounty_target_variants_board.svg](C:/Users/User/Desktop/test/web_bug_bounty_target_variants_board.svg)
- Ready SVG: [web_bug_bounty_component_cards.svg](C:/Users/User/Desktop/test/web_bug_bounty_component_cards.svg)

### Page 01. Core Map

- Frame `01-01. Core Surface Map`
- Frame `01-02. Surface Connections`

### Page 02. Target Variants

- Frame `02-01. B2B SaaS`
- Frame `02-02. Commerce`
- Frame `02-03. Community / UGC`

### Page 03. Components

- Frame `03-01. Surface Card`
- Frame `03-02. Target Summary Card`
- Frame `03-03. Question Card`
- Frame `03-04. Signal Card`
- Frame `03-05. Memo Card`

## 2. 권장 보드 구조

- `Page 01`은 전체 개념 지도 용도다.
- `Page 02`는 제품군별 우선순위 비교 용도다.
- `Page 03`은 카드 컴포넌트 복제용이다.
- Figma에서는 Auto Layout을 켠 카드 컴포넌트를 먼저 만들고 복제하는 방식이 가장 편하다.

## 3. Page 01. Core Surface Map

### 3.1 프레임 구조

- 중앙에 `서비스를 볼 때 먼저 묻는 질문` 카드 1개
- 주변에 `실전 압축 9분류` 카드 9개
- 연결선은 `경계`, `상태 변화`, `외부 신뢰`, `렌더링`, `권한`, `비동기` 같은 짧은 라벨만 붙인다.

### 3.2 중앙 카드 복붙용 텍스트

```text
서비스를 볼 때 먼저 묻는 질문

- 누가 이 기능을 써야 하는가
- 어떤 자원에 어떤 동작이 가능한가
- 상태는 어디서 어떻게 바뀌는가
- 서버는 무엇을 신뢰하는가
- 같은 요청을 다른 계정/tenant/상태에서 보내면 어떻게 달라지는가
```

### 3.3 실전 압축 9분류 카드 복붙용 텍스트

```text
Asset / Ownership

Focus
- 실제 운영 자산 찾기
- prod / staging / legacy 분리

Look For
- admin / internal / docs / status
- storage / cdn / old domain

Typical
- takeover
- exposed staging
- weak legacy
```

```text
Interface / Entry Point

Focus
- 실제 호출 가능한 진입점 찾기
- route / method / async entry 정리

Look For
- /api /graphql /job /websocket
- hidden route / mobile api

Typical
- hidden admin function
- legacy api abuse
- graph exposure
```

```text
Identity / Session / Recovery

Focus
- 로그인과 세션 경계 확인
- 복구와 재인증 흐름 확인

Look For
- login / reset / mfa / refresh
- cookie / session / magic link

Typical
- account takeover
- reset abuse
- weak logout
```

```text
Authorization / Role / Tenant Boundary

Focus
- actor / role / tenant 경계 확인
- 읽기와 쓰기 권한 분리 확인

Look For
- other user id / org id
- admin / member / guest diff

Typical
- idor
- bola
- privilege escalation
```

```text
Input / State Mutation

Focus
- 상태를 바꾸는 입력 찾기
- 서버가 신뢰하는 필드 찾기

Look For
- id / role / status / amount
- hidden field / optional param

Typical
- mass assignment
- data tampering
- open redirect
```

```text
Rendering / File / Browser

Focus
- 브라우저 렌더링과 파일 흐름 확인
- preview / source map / sink 추적

Look For
- upload / preview / export
- postMessage / localStorage

Typical
- stored xss
- file exposure
- client-side leak
```

```text
Integration / External Trust

Focus
- 외부 시스템 신뢰 경계 확인
- callback / webhook / oauth 흐름 확인

Look For
- oauth / sso / account linking
- webhook / sync / connector

Typical
- broken account linking
- webhook forgery
- tenant confusion
```

```text
Business Workflow / State Transition

Focus
- 정상 흐름 악용 여부 확인
- 순서 / 전제 / race 확인

Look For
- payment / refund / invite
- approval / coupon / retry

Typical
- workflow bypass
- race condition
- duplicate redemption
```

```text
Edge / Config / Delivery

Focus
- proxy / cache / config 차이 확인
- 정보 노출과 전달 경계 확인

Look For
- host / forwarded / cors
- debug / swagger / stack trace

Typical
- host header injection
- cache issue
- misconfiguration
```

### 3.4 연결 라벨 추천

- `Asset -> Interface`: 노출된 진입점
- `Interface -> Identity`: 인증 요구
- `Identity -> Authorization`: 누구인지 확인
- `Authorization -> Input`: 무엇을 바꿀 수 있는가
- `Input -> Business`: 상태 변화
- `Rendering -> Edge`: 브라우저/캐시 해석
- `Integration -> Identity`: 외부 신뢰
- `Integration -> Business`: callback 상태 반영
- `Interface -> Rendering`: 응답과 렌더링

## 4. Page 02. Target Variants 공통 레이아웃

### 4.1 프레임 내부 배치

- 상단: `타깃 요약 카드` 1개
- 좌측 열: `Actor`, `먼저 볼 기능`
- 중앙 열: `우선 Surface`, `바로 던질 질문`
- 우측 열: `강한 신호`, `자주 이어지는 이슈`
- 하단: `빠른 메모 템플릿`

### 4.2 타깃 요약 카드 템플릿

```text
[타깃명]

Priority
- 가장 먼저 깊게 볼 축 3개

Watch First
- 기능 4~6개

Why
- 이 타깃에서 가장 자주 터지는 경계
```

## 5. Frame 02-01. B2B SaaS

### 5.1 타깃 요약 카드

```text
B2B SaaS

Priority
- Authorization / Role / Tenant Boundary
- Integration / External Trust
- Business Workflow / State Transition

Watch First
- org / workspace / project 경계
- role change / invite / share
- sso / scim / account linking
- export / report / audit log

Why
- tenant 경계와 운영자 기능이 가장 큰 impact로 이어지기 쉽다
```

### 5.2 Actor 카드

```text
Actors

- org owner
- org admin
- member
- guest / invited user
- support agent
- partner / vendor
- sso / scim user
```

### 5.3 먼저 볼 기능 카드

```text
Watch First

- org switch / project switch
- member invite / remove / role change
- share link / public doc / external collaborator
- api token / service account
- support tool / impersonation
- export / report / analytics
- billing admin / seat change
```

### 5.4 우선 Surface 카드

```text
Priority Surfaces

- Authorization / Role / Tenant Boundary
- Integration / External Trust
- Business Workflow / State Transition
- Edge / Config / Delivery
```

### 5.5 질문 카드

```text
Key Questions

- 다른 tenant 자원에 접근 가능한가
- owner / admin / member 차이가 서버에서 강제되는가
- support 기능이 ui만 숨겨져 있지 않은가
- share link가 tenant 경계를 우회하지 않는가
- sso / scim이 잘못된 권한 부여로 이어지지 않는가
- export / audit log가 다른 조직 데이터를 포함하지 않는가
```

### 5.6 신호 카드

```text
Strong Signals

- org_id / workspace_id / team_id
- invite token / share token / export job id
- support / admin / internal / analytics 경로
- x-org-id / tenant / workspace 헤더
- source map의 admin / billing / support route
```

### 5.7 이슈 카드

```text
Common Findings

- cross-tenant idor
- privilege escalation
- support impersonation abuse
- broken account linking
- sso / scim misconfiguration
- public link exposure
- excessive data export
```

### 5.8 메모 카드

```text
B2B SaaS 메모

- tenant 경계:
- actor:
- role:
- admin / support 관여:
- share / external collaborator:
- export / report:
- integration / sso:
- 바로 볼 권한 우회:
- impact:
```

## 6. Frame 02-02. Commerce

### 6.1 타깃 요약 카드

```text
Commerce

Priority
- Business Workflow / State Transition
- Input / State Mutation
- Integration / External Trust

Watch First
- checkout / payment / refund
- coupon / point / credit
- order ownership / guest order
- seller / operator portal

Why
- 금액, 주문 소유권, 상태 전이가 가장 높은 impact를 만든다
```

### 6.2 Actor 카드

```text
Actors

- anonymous user
- guest checkout user
- customer
- seller / merchant
- affiliate
- support / cs agent
- operator admin
```

### 6.3 먼저 볼 기능 카드

```text
Watch First

- cart / checkout / payment
- order detail / cancel / refund / return
- coupon / reward / credit / gift card
- stock reservation / quantity update
- guest order lookup
- seller portal / order management
- payment callback / webhook
```

### 6.4 우선 Surface 카드

```text
Priority Surfaces

- Business Workflow / State Transition
- Input / State Mutation
- Authorization / Role / Tenant Boundary
- Integration / External Trust
```

### 6.5 질문 카드

```text
Key Questions

- 가격 / 수량 / 배송비 / 할인값을 바꿔도 반영되는가
- coupon / point / credit가 중복 사용 가능한가
- 다른 사용자의 주문과 영수증에 접근 가능한가
- 주문 상태가 바뀐 뒤에도 refund / cancel이 잘못 허용되는가
- guest order 소유권이 흔들리지 않는가
- seller / support / operator 권한이 섞이지 않는가
- payment callback을 위조하거나 replay할 수 없는가
```

### 6.6 신호 카드

```text
Strong Signals

- order_id / cart_id / payment_id
- coupon_code / point / credit / amount
- pending payment / refunded / canceled 상태
- invoice / receipt / tracking url
- guest lookup token
- seller / merchant / operator 경로
```

### 6.7 이슈 카드

```text
Common Findings

- order idor
- price tampering
- coupon abuse
- refund abuse
- race in checkout
- payment webhook forgery
- guest order takeover
```

### 6.8 메모 카드

```text
Commerce 메모

- 주문 주체:
- 금액 계산 포인트:
- 상태 전이:
- 결제 / 환불:
- 재고 / 수량:
- coupon / point / credit:
- guest / seller 관여:
- 바로 볼 순서 우회:
- impact:
```

## 7. Frame 02-03. Community / UGC

### 7.1 타깃 요약 카드

```text
Community / UGC

Priority
- Rendering / File / Browser
- Authorization / Role / Tenant Boundary
- Business Workflow / State Transition

Watch First
- post / comment / media upload
- visibility / draft / deleted 상태
- moderation / report / share link
- preview / embed / notification

Why
- 콘텐츠 경계와 렌더링 sink가 직접적인 노출과 실행으로 이어지기 쉽다
```

### 7.2 Actor 카드

```text
Actors

- anonymous viewer
- logged-in user
- creator / uploader
- moderator
- community admin
- blocked / suspended user
- verified account
```

### 7.3 먼저 볼 기능 카드

```text
Watch First

- post / comment / reply / edit / delete
- draft / scheduled / unpublished content
- media upload / preview / thumbnail / embed
- share link / public / private / unlisted
- dm / mention / follow / block / report
- moderation queue / restore / pin / feature
```

### 7.4 우선 Surface 카드

```text
Priority Surfaces

- Rendering / File / Browser
- Authorization / Role / Tenant Boundary
- Business Workflow / State Transition
- Edge / Config / Delivery
```

### 7.5 질문 카드

```text
Key Questions

- private / draft / deleted 콘텐츠에 직접 접근 가능한가
- media 원본과 썸네일 권한이 같은가
- moderation 기능을 일반 사용자가 호출 가능한가
- share link나 unlisted link가 과도하게 공개되는가
- comment / profile / preview / embed에서 xss가 가능한가
- block / report / 제한 상태가 다른 api에서 우회되지 않는가
- notification link가 비공개 콘텐츠를 새게 하지 않는가
```

### 7.6 신호 카드

```text
Strong Signals

- post_id / comment_id / media_id / thread_id
- visibility / status / draft / deleted / blocked
- share_token / invite_token / embed_url
- preview endpoint / thumbnail path / original path
- moderator / queue / review / shadowban 경로
- source map의 hidden admin / moderation route
```

### 7.7 이슈 카드

```text
Common Findings

- private content exposure
- draft / deleted content idor
- stored xss
- media access bypass
- moderation bypass
- share link overexposure
- notification-based disclosure
```

### 7.8 메모 카드

```text
Community / UGC 메모

- 콘텐츠 주체:
- visibility 상태:
- 업로드 / 렌더링 관여:
- moderation 관여:
- share / embed 관여:
- notification 관여:
- 바로 볼 콘텐츠 경계:
- 바로 볼 렌더링 sink:
- impact:
```

## 8. Page 03. Components

### 8.1 Surface Card 컴포넌트

```text
[Title]

Focus
- ...

Look For
- ...

Typical
- ...
```

### 8.2 Question Card 컴포넌트

```text
Key Questions

- ...
- ...
- ...
```

### 8.3 Signal Card 컴포넌트

```text
Strong Signals

- ...
- ...
- ...
```

### 8.4 Memo Card 컴포넌트

```text
[Target] 메모

- actor:
- resource:
- state:
- trust boundary:
- quick test:
- impact:
```

## 9. Figma에서 바로 그릴 때 팁

- `Page 01`은 원형 또는 방사형 배치가 보기 좋다.
- `Page 02`는 3열 카드 보드가 가장 읽기 쉽다.
- 카드 하나에는 6줄을 넘기지 않는 편이 좋다.
- 긴 문장은 버리고 `명사 + 짧은 질문` 형태로 유지한다.
- 색은 `공통 9분류`마다 고정하고, 타깃별 프레임은 같은 색 체계를 재사용한다.
- 연결선 라벨은 1~3단어로 짧게 둔다.
