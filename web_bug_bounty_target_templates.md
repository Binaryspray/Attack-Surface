# 웹 Bug Bounty 타깃별 파생 템플릿

## 1. 사용 방식

- 이 문서는 [web_bug_bounty_attack_surface.md](C:/Users/User/Desktop/test/web_bug_bounty_attack_surface.md)의 `마스터 분류`와 [web_bug_bounty_recon_checklist.md](C:/Users/User/Desktop/test/web_bug_bounty_recon_checklist.md)의 `실전 압축 분류`를 타깃별로 변형한 파생 템플릿이다.
- 공통 9분류는 유지하되, 제품군에 따라 `선택 분류`를 따로 떼어 우선순위를 바꾼다.
- 아래 템플릿은 블랙박스 기준으로 "어디부터 파면 효율이 좋은지"에 초점을 둔다.
- Figma에 바로 옮길 보드 구조와 카드 문구는 [web_bug_bounty_figma_blueprint.md](C:/Users/User/Desktop/test/web_bug_bounty_figma_blueprint.md)에 따로 정리했다.

## 2. B2B SaaS용 템플릿

### 2.1 추천 기본 분류

- Asset / Ownership
- Interface / Entry Point
- Identity / Session / Recovery
- Authorization / Role / Tenant Boundary
- Input / State Mutation
- Rendering / File / Browser
- Integration / External Trust
- Business Workflow / State Transition
- Edge / Config / Delivery

### 2.2 따로 빼면 좋은 선택 분류

- Admin / Support / Impersonation
- Sharing / Collaboration / Public Link
- Search / Filter / Report / Analytics
- Notification / Out-of-Band
- Billing / Credit / Subscription
- Marketplace / Partner / Vendor

### 2.3 먼저 떠올릴 actor

- org owner
- org admin
- normal member
- guest / invited user
- support agent
- partner / vendor user
- SSO / SCIM으로 생성된 계정

### 2.4 먼저 볼 기능

- org 생성, org 전환, project 전환
- member invite, member remove, role change
- SSO, SCIM, domain claim, account linking
- audit log, report, export, analytics
- API token, personal token, service account
- share link, public doc, external collaborator
- support tool, impersonation, admin override
- billing admin, seat management, subscription change

### 2.5 바로 던질 질문

- 다른 tenant 자원에 읽기나 쓰기가 가능한가
- owner/admin/member/guest 차이가 서버에서 강제되는가
- support 또는 internal 기능이 UI만 숨겨져 있지 않은가
- share link가 tenant 경계를 우회하게 만들지 않는가
- SCIM, SSO, domain claim이 잘못된 권한 부여로 이어지지 않는가
- report, export, audit log가 다른 조직 데이터까지 포함하지 않는가
- API token과 세션 권한이 불일치하지 않는가

### 2.6 신호가 강한 포인트

- `org_id`, `workspace_id`, `project_id`, `team_id`
- invite token, share token, export job id
- support, admin, internal, analytics 관련 경로
- `X-Org-Id`, `tenant`, `workspace` 같은 헤더나 필드
- source map에 보이는 admin route, billing route, support route
- audit log, CSV export, background report generation

### 2.7 자주 이어지는 이슈

- Cross-tenant IDOR
- Privilege Escalation
- Support Impersonation Abuse
- Broken Account Linking
- SSO / SCIM Misconfiguration
- Public Link Exposure
- Excessive Data Export
- API Token Scope Confusion

### 2.8 빠른 메모 템플릿

```md
### B2B SaaS 기능:
- tenant 경계:
- actor:
- role:
- admin/support 관여:
- 공유 또는 외부 collaborator:
- export/report 여부:
- 연동 또는 SSO 관여:
- 바로 볼 권한 우회:
- 영향:
```

## 3. 커머스용 템플릿

### 3.1 추천 기본 분류

- Asset / Ownership
- Interface / Entry Point
- Identity / Session / Recovery
- Authorization / Role / Tenant Boundary
- Input / State Mutation
- Rendering / File / Browser
- Integration / External Trust
- Business Workflow / State Transition
- Edge / Config / Delivery

### 3.2 따로 빼면 좋은 선택 분류

- Billing / Credit / Subscription
- Notification / Out-of-Band
- Marketplace / Partner / Vendor
- Search / Filter / Report / Analytics
- Fulfillment / Inventory / Order Lifecycle

### 3.3 먼저 떠올릴 actor

- anonymous user
- guest checkout user
- registered customer
- seller / merchant
- affiliate / coupon issuer
- support / CS agent
- fulfillment / operator admin

### 3.4 먼저 볼 기능

- cart, checkout, payment, order creation
- coupon, reward point, credit, gift card
- shipping address, billing address, tax/invoice
- order detail, order cancel, refund, exchange, return
- stock reservation, quantity update, price calculation
- seller portal, merchant portal, order management
- payment callback, webhook, status sync
- guest order lookup, email link access, tracking page

### 3.5 바로 던질 질문

- 가격, 수량, 배송비, 할인값을 클라이언트가 바꿔도 반영되는가
- coupon, point, credit가 중복 사용되거나 순서 우회가 가능한가
- 다른 사용자의 주문, 영수증, 배송 정보에 접근 가능한가
- 주문 상태가 바뀐 뒤에도 refund, cancel, exchange가 잘못 허용되는가
- guest order와 registered order 전환에서 소유권이 흔들리지 않는가
- seller, support, operator 권한이 서로 섞이지 않는가
- 결제 callback과 webhook를 위조하거나 replay할 수 없는가

### 3.6 신호가 강한 포인트

- `order_id`, `cart_id`, `payment_id`, `coupon_code`
- `price`, `amount`, `discount`, `credit`, `point`
- draft order, pending payment, refunded 상태
- invoice, receipt, export, order tracking URL
- guest lookup token, email verification link, return label
- seller, merchant, vendor, partner 관련 경로

### 3.7 자주 이어지는 이슈

- Order IDOR
- Price Tampering
- Coupon Abuse
- Refund Abuse
- Race Condition in Checkout / Redemption
- Payment Webhook Forgery
- Guest Order Takeover
- Seller / Operator Privilege Confusion

### 3.8 빠른 메모 템플릿

```md
### 커머스 기능:
- 주문 주체:
- 금액 계산 포인트:
- 상태 전이:
- 결제/환불 관여:
- 재고 또는 수량 관여:
- 쿠폰/포인트/크레딧 관여:
- guest 또는 seller 관여:
- 바로 볼 순서 우회:
- 영향:
```

## 4. 커뮤니티 / UGC용 템플릿

### 4.1 추천 기본 분류

- Asset / Ownership
- Interface / Entry Point
- Identity / Session / Recovery
- Authorization / Role / Tenant Boundary
- Input / State Mutation
- Rendering / File / Browser
- Integration / External Trust
- Business Workflow / State Transition
- Edge / Config / Delivery

### 4.2 따로 빼면 좋은 선택 분류

- Content / UGC / Moderation
- Sharing / Collaboration / Public Link
- Notification / Out-of-Band
- Search / Filter / Report / Analytics
- AI / LLM / Prompt / Retrieval

### 4.3 먼저 떠올릴 actor

- anonymous viewer
- logged-in user
- creator / uploader
- moderator
- community admin
- blocked / suspended user
- brand / verified account

### 4.4 먼저 볼 기능

- post, comment, reply, edit, delete
- draft, scheduled post, unpublished content
- media upload, preview, thumbnail, embed
- share link, public/private/unlisted visibility
- DM, mention, follow, block, report
- moderation queue, takedown, restore, pin, feature
- invite to community, role change, ownership transfer
- feed, search, recommendation, saved content

### 4.5 바로 던질 질문

- private, draft, deleted, blocked 상태의 콘텐츠에 직접 접근 가능한가
- media 원본과 썸네일의 접근 통제가 같은가
- moderation 기능이나 hidden UI가 일반 사용자에게도 호출 가능한가
- share link나 unlisted link가 예상보다 넓게 공개되는가
- 댓글, 프로필, 미리보기, embed에서 Stored XSS가 가능한가
- 차단, 신고, 제한 상태가 다른 API에서는 우회되지 않는가
- notification link, mention link, digest mail이 비공개 콘텐츠를 새게 하지 않는가

### 4.6 신호가 강한 포인트

- `post_id`, `comment_id`, `media_id`, `thread_id`
- `visibility`, `status`, `draft`, `deleted`, `blocked`
- `share_token`, `invite_token`, `embed_url`
- preview endpoint, thumbnail path, original file path
- moderator, report, review, queue, shadowban 관련 경로
- source map에 보이는 hidden admin/moderation route

### 4.7 자주 이어지는 이슈

- Private Content Exposure
- Draft / Deleted Content IDOR
- Stored XSS
- Media Access Control Bypass
- Moderation Bypass
- Share Link Overexposure
- Notification-based Disclosure
- Role Abuse in Community Admin Features

### 4.8 빠른 메모 템플릿

```md
### 커뮤니티/UGC 기능:
- 콘텐츠 주체:
- visibility 상태:
- 업로드 또는 렌더링 관여:
- moderation 관여:
- 공개 링크 또는 embed 관여:
- notification 관여:
- 바로 볼 콘텐츠 경계:
- 바로 볼 렌더링 sink:
- 영향:
```

## 5. 타깃별 우선순위 비교

| 타깃 | 가장 먼저 깊게 볼 축 | 특히 잘 터지는 선택 분류 |
| --- | --- | --- |
| B2B SaaS | Authorization / Role / Tenant Boundary | Admin / Support / Impersonation, Sharing / Collaboration / Public Link |
| 커머스 | Business Workflow / State Transition | Billing / Credit / Subscription, Fulfillment / Inventory / Order Lifecycle |
| 커뮤니티 / UGC | Rendering / File / Browser | Content / UGC / Moderation, Sharing / Collaboration / Public Link |

## 6. 정리 메모

- B2B SaaS는 `tenant`, `role`, `support`, `share`, `export`를 우선 본다.
- 커머스는 `금액`, `상태 전이`, `주문 소유권`, `쿠폰`, `결제 callback`을 우선 본다.
- 커뮤니티 / UGC는 `visibility`, `콘텐츠 소유권`, `렌더링`, `업로드`, `moderation`을 우선 본다.
- 같은 9분류를 쓰더라도 타깃별로 "무엇을 고가치로 보는지"가 달라진다.
