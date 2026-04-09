# Web Bug Bounty Attack Surface Notes

웹 버그 바운티를 블랙박스 기준으로 진행할 때, 공격 surface를 어떻게 나누고 어떤 순서로 보고 무엇을 메모해야 하는지 정리한 저장소입니다.

이 저장소는 취약점 이름 목록보다 아래 질문에 답할 수 있게 만드는 데 초점을 둡니다.

- 누가 이 기능을 써야 하는가
- 어떤 자원에 어떤 동작이 가능한가
- 상태는 어디서 어떻게 바뀌는가
- 서버는 무엇을 신뢰하는가
- 같은 요청을 다른 계정, role, tenant, 상태, 채널에서 보내면 무엇이 달라지는가

## 저장소 구조

```text
.
├─ README.md
├─ docs/
│  ├─ web_bug_bounty_attack_surface.md
│  ├─ web_bug_bounty_recon_checklist.md
│  ├─ web_bug_bounty_target_templates.md
│  └─ web_bug_bounty_figma_blueprint.md
├─ web_bug_bounty_core_surface_map.svg
├─ web_bug_bounty_target_variants_board.svg
└─ web_bug_bounty_component_cards.svg
```

## 문서 맵

| 문서 | 역할 | 언제 보면 좋은가 |
| --- | --- | --- |
| [Attack Surface 마스터 문서](docs/web_bug_bounty_attack_surface.md) | 전체 분류 체계와 기록 템플릿 | 빠진 surface 없이 넓게 보고 싶을 때 |
| [실전 압축 체크리스트](docs/web_bug_bounty_recon_checklist.md) | 블랙박스 초기 리컨용 9분류 체크리스트 | 테스트 시작 직전에 빠르게 훑고 싶을 때 |
| [타깃별 파생 템플릿](docs/web_bug_bounty_target_templates.md) | B2B SaaS, 커머스, 커뮤니티/UGC용 우선순위 템플릿 | 타깃 성격에 맞춰 초점을 좁히고 싶을 때 |
| [Figma 보드 템플릿](docs/web_bug_bounty_figma_blueprint.md) | Figma 페이지, 프레임, 카드 구성 가이드 | 시각화, 발표, 개념 맵 정리가 필요할 때 |

## 핵심 개념

이 저장소는 attack surface를 3단 구조로 봅니다.

### 1. 마스터 분류

누락을 줄이기 위한 전체 지도입니다.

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

실제 테스트 중에는 아래 9개로 압축해서 보는 편이 효율적입니다.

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

제품 특성에 따라 따로 떼어 보면 더 잘 보이는 축입니다.

- Admin / Support / Impersonation
- Sharing / Collaboration / Public Link
- Search / Filter / Report / Analytics
- Notification / Out-of-Band
- Billing / Credit / Subscription
- Marketplace / Partner / Vendor
- AI / LLM / Prompt / Retrieval
- Mobile / Desktop / Thick Client
- Content / UGC / Moderation

## 추천 사용 흐름

### 1. 처음 시작할 때

1. [실전 압축 체크리스트](docs/web_bug_bounty_recon_checklist.md)로 자산, 계정, 엔드포인트, 고가치 기능을 빠르게 훑습니다.
2. 계정, role, tenant를 나눠 비교할 준비를 합니다.
3. invite, export, upload, payment, reset flow, share link 같은 고가치 기능을 먼저 표시합니다.

### 2. 넓게 정리할 때

1. [Attack Surface 마스터 문서](docs/web_bug_bounty_attack_surface.md)로 전체 surface를 빠짐없이 봅니다.
2. `핵심 질문`, `우선 확인`, `자동화`, `수동 분석`, `자주 이어지는 취약점` 기준으로 메모를 남깁니다.
3. actor, role, tenant, state, trust boundary를 항상 같이 적습니다.

### 3. 타깃이 보일 때

1. B2B SaaS처럼 보이면 [타깃별 파생 템플릿](docs/web_bug_bounty_target_templates.md)에서 해당 제품군 섹션으로 이동합니다.
2. 제품군별로 가장 impact가 큰 경계에 먼저 시간을 씁니다.
3. 필요하면 선택 분류를 별도 카드나 섹션으로 떼서 봅니다.

### 4. 시각화가 필요할 때

1. [Figma 보드 템플릿](docs/web_bug_bounty_figma_blueprint.md)을 봅니다.
2. 아래 SVG 파일을 Figma에 드래그해서 import합니다.
3. 카드 위치와 텍스트만 수정해 자신의 보드 스타일에 맞춥니다.

## 타깃별 우선순위 요약

### B2B SaaS

먼저 깊게 볼 축:

- Authorization / Role / Tenant Boundary
- Integration / External Trust
- Business Workflow / State Transition

먼저 볼 기능:

- org, workspace, project 경계
- role change, invite, share link
- SSO, SCIM, account linking
- export, report, audit log
- support tool, impersonation

### 커머스

먼저 깊게 볼 축:

- Business Workflow / State Transition
- Input / State Mutation
- Integration / External Trust

먼저 볼 기능:

- checkout, payment, refund
- coupon, point, credit
- order ownership, guest order
- seller portal, operator 기능
- payment callback, webhook

### 커뮤니티 / UGC

먼저 깊게 볼 축:

- Rendering / File / Browser
- Authorization / Role / Tenant Boundary
- Business Workflow / State Transition

먼저 볼 기능:

- post, comment, media upload
- private, draft, deleted visibility
- moderation, report, share link
- preview, embed, notification

## Figma 자료

드래그해서 바로 넣을 수 있는 SVG 파일입니다.

- [Core Surface Map SVG](web_bug_bounty_core_surface_map.svg)
- [Target Variants Board SVG](web_bug_bounty_target_variants_board.svg)
- [Component Cards SVG](web_bug_bounty_component_cards.svg)

관련 문서:

- [Figma 보드 템플릿 문서](docs/web_bug_bounty_figma_blueprint.md)

## 이 저장소가 지향하는 방식

- 취약점 이름보다 경계와 상태 변화를 먼저 봅니다.
- 자동화는 후보를 모으는 데 쓰고, 판단은 수동 분석으로 마무리합니다.
- 계정, role, tenant, 상태, 외부 연동을 항상 함께 봅니다.
- 단일 이슈보다 체인 가능성까지 고려합니다.
- 문서는 체크리스트이면서 동시에 메모 템플릿 역할을 하도록 구성합니다.

## 앞으로 확장하기 좋은 방향

- 제품군별 파생 템플릿 추가
- 메모 예시와 샘플 시나리오 추가
- 실제 리컨 사례를 붙인 예제 카드 추가
- 더 다듬은 Figma / FigJam 보드 버전 추가
