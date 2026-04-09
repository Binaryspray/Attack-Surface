# Web Bug Bounty Attack Surface Notes

이 저장소는 블랙박스 기준의 웹 버그 바운티에서 공격 surface를 어떻게 나누고, 어떤 순서로 보고, 어떻게 기록할지 정리한 문서 모음이다.

목표는 취약점 이름만 나열하는 것이 아니라 아래 질문에 답할 수 있게 만드는 것이다.

- 누가 이 기능을 써야 하는가
- 어떤 자원에 어떤 동작이 가능한가
- 상태는 어디서 어떻게 바뀌는가
- 서버는 무엇을 신뢰하는가
- 같은 요청을 다른 계정, role, tenant, 상태에서 보내면 무엇이 달라지는가

## 문서 구성

- `web_bug_bounty_attack_surface.md`
  메인 문서다. 마스터 분류, 실전 압축 분류, 타깃별 선택 분류를 함께 정리했다.
- `web_bug_bounty_recon_checklist.md`
  실제 블랙박스 리컨이나 초기 테스트에서 빠르게 훑는 압축 체크리스트다.
- `web_bug_bounty_target_templates.md`
  B2B SaaS, 커머스, 커뮤니티/UGC처럼 제품군별로 우선순위를 다르게 적용한 파생 템플릿이다.
- `web_bug_bounty_figma_blueprint.md`
  Figma 보드로 옮길 때 사용할 페이지 구조, 프레임 구조, 카드 구성 가이드다.
- `web_bug_bounty_core_surface_map.svg`
  코어 9분류를 한눈에 보는 Figma import용 SVG다.
- `web_bug_bounty_target_variants_board.svg`
  B2B SaaS, 커머스, 커뮤니티/UGC 보드를 한 번에 보는 Figma import용 SVG다.
- `web_bug_bounty_component_cards.svg`
  Figma에서 복제해서 쓸 카드 컴포넌트 샘플이다.

## 핵심 분류 구조

이 저장소는 분류를 3단으로 본다.

### 1. 마스터 분류

누락 없이 넓게 보기 위한 전체 지도다.

- Asset / Ownership
- Endpoint / Routing
- Identity / Session / Recovery
- Authorization / Role / Tenant Boundary
- Input / Parameter / State Mutation
- File / Document / Export
- Client / Rendering / Browser
- Integration / Federation / Webhook
- Realtime / Async / Background Job
- Business Workflow / State Transition
- HTTP / Edge / Delivery
- Configuration / Information Disclosure

### 2. 실전 압축 분류

실제로 테스트할 때는 아래 9개로 압축해서 본다.

- Asset / Ownership
- Interface / Entry Point
- Identity / Session / Recovery
- Authorization / Role / Tenant Boundary
- Input / State Mutation
- Rendering / File / Browser
- Integration / External Trust
- Business Workflow / State Transition
- Edge / Config / Delivery

### 3. 타깃별 선택 분류

제품 특성에 따라 별도로 떼어 보는 분류다.

- Admin / Support / Impersonation
- Sharing / Collaboration / Public Link
- Search / Filter / Report / Analytics
- Notification / Out-of-Band
- Billing / Credit / Subscription
- Marketplace / Partner / Vendor
- AI / LLM / Prompt / Retrieval
- Mobile / Desktop / Thick Client
- Content / UGC / Moderation

## 어떻게 쓰면 좋은가

추천 흐름은 아래와 같다.

1. `web_bug_bounty_recon_checklist.md`로 초기 리컨과 자산 지도를 만든다.
2. `web_bug_bounty_attack_surface.md`에서 메인 분류를 보고 빠진 경계가 없는지 확인한다.
3. 타깃 성격이 보이면 `web_bug_bounty_target_templates.md`에서 해당 제품군 템플릿으로 좁힌다.
4. 보드나 발표 자료가 필요하면 `web_bug_bounty_figma_blueprint.md`와 SVG 파일을 Figma에 import해서 사용한다.

## 타깃별 관점 차이

### B2B SaaS

가장 먼저 보는 축:

- Authorization / Role / Tenant Boundary
- Integration / External Trust
- Business Workflow / State Transition

강하게 보는 기능:

- org, workspace, project 경계
- role change, invite, share link
- SSO, SCIM, account linking
- export, report, audit log
- support tool, impersonation

### 커머스

가장 먼저 보는 축:

- Business Workflow / State Transition
- Input / State Mutation
- Integration / External Trust

강하게 보는 기능:

- checkout, payment, refund
- coupon, point, credit
- order ownership, guest order
- seller portal, operator 기능
- payment callback, webhook

### 커뮤니티 / UGC

가장 먼저 보는 축:

- Rendering / File / Browser
- Authorization / Role / Tenant Boundary
- Business Workflow / State Transition

강하게 보는 기능:

- post, comment, media upload
- private, draft, deleted visibility
- moderation, report, share link
- preview, embed, notification

## Figma 사용

SVG 파일은 그대로 Figma에 드래그해서 import할 수 있다.

- `web_bug_bounty_core_surface_map.svg`
- `web_bug_bounty_target_variants_board.svg`
- `web_bug_bounty_component_cards.svg`

권장 방식:

1. SVG를 드래그해서 넣는다.
2. 필요하면 ungroup 한다.
3. 카드 위치, 색, 텍스트만 수정해서 자신의 보드 스타일에 맞춘다.

## 이 저장소가 지향하는 방식

- 취약점 이름보다 경계와 상태 변화를 먼저 본다.
- 자동화는 후보를 모으는 데 쓰고, 판단은 수동 분석으로 마무리한다.
- 계정, role, tenant, 상태, 외부 연동을 항상 같이 본다.
- 단일 이슈보다 체인 가능성까지 고려한다.

## 메모

- 이 저장소는 “버그 목록”보다 “탐색용 프레임워크”에 가깝다.
- 문서는 계속 다듬을 수 있게 템플릿 중심으로 작성되어 있다.
