# 웹 Bug Bounty Attack Surface 템플릿

## 1. 목적

- 이 문서는 웹 서비스 버그 바운티에서 공격 surface를 정리할 때 쓰는 실전형 템플릿이다.
- 취약점 이름을 나열하기보다 "어디에 경계가 있는지", "무엇이 상태를 바꾸는지", "어떤 신뢰를 가정하는지"를 기준으로 본다.
- 자동화는 후보를 모으는 데 쓰고, 실제 취약성 판단은 항상 수동 분석으로 마무리한다.

## 2. 기본 원칙

- surface는 서로 겹쳐도 괜찮다. 한 이슈가 여러 surface에 동시에 걸리는 것이 자연스럽다.
- "입력"만 보지 말고 "출력", "권한", "상태 변화", "외부 연동"까지 같이 본다.
- 경로 이름보다 기능 의미가 더 중요하다. `/admin`보다 "권한이 달라지는 기능"이 더 중요한 단서다.
- 계정, 역할, tenant, 상태, 비동기 작업, 외부 시스템을 항상 같이 정리한다.
- 자동화 결과만으로 결론내리지 않는다. 응답 차이와 실제 영향은 직접 확인한다.

## 3. 분류 레이어

### 3.1 마스터 분류

- 이 레이어는 "놓치지 않기 위한 전체 지도"다.
- 보고서, 리서치 메모, 서비스 분석 문서처럼 넓게 정리할 때 쓴다.
- 분류가 다소 세분화되어 있어도 괜찮다. 목적은 누락 방지다.

| 마스터 분류 | 설명 |
| --- | --- |
| Asset / Ownership | 어떤 자산이 실제 운영 범위에 속하는지 본다. |
| Endpoint / Routing | 어떤 기능이 어떤 경로와 메서드로 노출되는지 본다. |
| Identity / Session / Recovery | 로그인, 세션, 복구, MFA 흐름을 본다. |
| Authorization / Role / Tenant Boundary | actor, role, tenant 경계를 본다. |
| Input / Parameter / State Mutation | 어떤 입력이 상태와 권한을 바꾸는지 본다. |
| File / Document / Export | 업로드, 미리보기, 변환, export를 본다. |
| Client / Rendering / Browser | JS, 브라우저, 렌더링 sink를 본다. |
| Integration / Federation / Webhook | 외부 로그인, 계정 연결, webhook를 본다. |
| Realtime / Async / Background Job | 비동기 작업, 구독, 결과 제공 흐름을 본다. |
| Business Workflow / State Transition | 순서, 전제, 경쟁 상태, 금액/보상 흐름을 본다. |
| HTTP / Edge / Delivery | proxy, cache, CDN, edge 해석 차이를 본다. |
| Configuration / Information Disclosure | 디버그, 문서, 보안 헤더, 정보 노출을 본다. |

### 3.2 실전 압축 분류

- 이 레이어는 "실제로 손을 대면서 테스트할 때" 쓰는 기본 분류다.
- 비슷한 성격의 surface를 묶어서 집중력을 유지한다.
- 일반적인 블랙박스 웹 버그 바운티에서는 이 9개면 충분한 경우가 많다.

| 실전 압축 분류 | 포함되는 마스터 분류 | 사용할 때 |
| --- | --- | --- |
| Asset / Ownership | 6.1 | 범위 파악, 자산 지도 작성 |
| Interface / Entry Point | 6.2, 6.9 | endpoint, route, async job 진입점 탐색 |
| Identity / Session / Recovery | 6.3 | 로그인, 세션, 복구 흐름 검증 |
| Authorization / Role / Tenant Boundary | 6.4 | 권한, actor, tenant 경계 검증 |
| Input / State Mutation | 6.5 | 파라미터, 상태 변경, 데이터 조작 검증 |
| Rendering / File / Browser | 6.6, 6.7 | 파일 처리, 렌더링, 브라우저 동작 검증 |
| Integration / External Trust | 6.8 | OAuth, SSO, webhook, 외부 신뢰 경계 검증 |
| Business Workflow / State Transition | 6.10 | 정상 흐름 악용, race, 승인/결제 흐름 검증 |
| Edge / Config / Delivery | 6.11, 6.12 | cache, proxy, CORS, debug, 문서 노출 검증 |

### 3.3 타깃별 선택 분류

- 아래 분류는 모든 서비스에 항상 필요한 것은 아니다.
- 다만 특정 제품군에서는 별도 surface로 분리하는 편이 훨씬 잘 보인다.
- B2B SaaS, 커머스, 커뮤니티/UGC 파생 템플릿은 [web_bug_bounty_target_templates.md](C:/Users/User/Desktop/test/web_bug_bounty_target_templates.md)에서 바로 쓸 수 있다.

| 선택 분류 | 따로 분리하면 좋은 경우 |
| --- | --- |
| Admin / Support / Impersonation | 운영자 기능, 고객 지원 도구, 대리 로그인 기능이 있을 때 |
| Sharing / Collaboration / Public Link | 공유 링크, 초대, 권한 상속, 협업 기능이 핵심일 때 |
| Search / Filter / Report / Analytics | 검색, 필터, 보고서, 대량 export가 강한 제품일 때 |
| Notification / Out-of-Band | 이메일 링크, SMS, 푸시, 알림센터가 핵심 흐름일 때 |
| Billing / Credit / Subscription | 결제, 크레딧, 정산, 구독 상태가 핵심일 때 |
| Marketplace / Partner / Vendor | 파트너 포털, 벤더 계정, 외부 공급자 연동이 있을 때 |
| AI / LLM / Prompt / Retrieval | 프롬프트, 파일 업로드, tool use, retrieval이 있을 때 |
| Mobile / Desktop / Thick Client | 웹 외에 앱 전용 API나 데스크톱 클라이언트가 있을 때 |
| Content / UGC / Moderation | 공개 콘텐츠, 업로드, 신고, 모더레이션이 핵심일 때 |

## 4. 작업 순서

1. 자산 지도를 만든다.
2. 기능과 엔드포인트 지도를 만든다.
3. 계정, 역할, tenant 매트릭스를 만든다.
4. 주요 입력, 출력, 상태 전이를 정리한다.
5. 외부 연동과 비동기 흐름을 확인한다.
6. exploitability와 impact를 마지막에 정리한다.

## 5. 공통 기록 템플릿

```md
### [Surface 이름]
- 관련 자산:
- 관련 기능:
- 관련 계정/역할:
- 관련 tenant/org:
- 핵심 resource:
- 주요 입력:
- 주요 출력/렌더링:
- 상태 변화:
- 신뢰 경계:
- 눈에 띄는 단서:
- 자동화로 수집할 것:
- 수동으로 검증할 것:
- 이어질 수 있는 취약점:
- 확인된 영향:
- 메모:
```

## 6. 마스터 분류 상세

### 6.1 Asset / Ownership Surface

#### 핵심 질문

- 어떤 자산이 실제 운영 범위에 포함되는가?
- 어떤 자산이 같은 조직 소유지만 인증, 권한, 운영 방식이 다른가?
- 테스트, 스테이징, 레거시, 서드파티 호스팅 자산이 남아 있는가?

#### 우선 확인

- 메인 서비스, API, 모바일 API
- admin, internal, partner, vendor 포털
- dev, staging, test, beta, preview 환경
- docs, status, help, support 도메인
- storage, CDN, public bucket, static asset 도메인
- 오래된 브랜드, 인수된 서비스, 이전 도메인

#### 많이 보는 단서

- 서브도메인별 로그인 흐름 차이
- 응답 헤더, 인증 방식, UI 톤의 차이
- `robots.txt`, `security.txt`, `sitemap.xml`
- swagger, openapi, status 페이지
- orphaned domain, dangling CNAME, 만료된 호스팅 흔적
- prod와 staging를 암시하는 인증서 이름, 페이지 문구, 배너

#### 자동화

- 서브도메인 수집
- alive host 확인
- DNS 레코드, CNAME, takeover 후보 수집
- 응답 헤더와 제목 기반 fingerprint 정리

#### 수동 분석

- 자산의 실제 용도와 소유 팀을 추정한다.
- 이 자산이 bounty 범위인지, 동일한 계정 체계를 쓰는지 확인한다.
- 운영 중인 서비스인지, 잊힌 자산인지 판단한다.

#### 자주 이어지는 취약점

- Subdomain Takeover
- Exposed Admin Panel
- Exposed Staging
- Sensitive Document Exposure
- Weak Legacy Service
- Misconfiguration

### 6.2 Endpoint / Routing Surface

#### 핵심 질문

- 어떤 기능이 어떤 경로와 메서드로 노출되는가?
- 문서화되지 않았지만 실제로 호출 가능한 엔드포인트가 있는가?
- REST, GraphQL, WebSocket, SSE, gRPC-web 등 다른 인터페이스가 공존하는가?

#### 우선 확인

- `/admin`, `/internal`, `/debug`
- `/api/v1`, `/api/v2`, `/graphql`
- `/me`, `/users/{id}`, `/orgs/{id}`
- `/export`, `/import`, `/upload`
- `/settings`, `/invite`, `/approve`
- 배치 처리, bulk 처리, search, filter, report 경로

#### 많이 보는 단서

- `GET/POST/PUT/PATCH/DELETE` 간 동작 차이
- `401/403/404/405` 응답 차이
- deprecated API, mobile-only API, admin-only route
- JS 번들에서만 보이는 hidden route
- GraphQL schema, introspection, explorer 노출
- allow header, CORS preflight, OPTIONS 응답 차이

#### 자동화

- 크롤링 기반 endpoint 수집
- 과거 URL, archived URL 수집
- alive URL 분류
- 상태코드, content-type, 응답 길이 기준 클러스터링

#### 수동 분석

- 각 endpoint의 기능 의미와 권한 모델을 해석한다.
- 엔드포인트가 누구를 위한 것인지 actor 기준으로 분류한다.
- "보이는 버튼"이 아니라 "실제 호출 가능한 기능" 기준으로 정리한다.

#### 자주 이어지는 취약점

- Broken Access Control
- Hidden Admin Function Exposure
- GraphQL Exposure
- Legacy API Abuse
- Sensitive Function Exposure

### 6.3 Identity / Session / Recovery Surface

#### 핵심 질문

- 사용자의 신원은 무엇으로 확정되는가?
- 로그인 후 어떤 세션 아티팩트를 신뢰하는가?
- 복구, 재인증, MFA, 패스워드리스 흐름은 어디서 약해지는가?

#### 우선 확인

- login, logout, signup
- reset-password, verify-email, change-email
- MFA setup, MFA reset, backup code
- remember me, device trust
- magic link, passwordless login
- token refresh, session revoke, re-auth
- OAuth login, SSO entrypoint

#### 많이 보는 단서

- 세션 회전 미흡
- 로그아웃 후 토큰 재사용 가능
- reset token이 짧거나 재사용 가능
- 쿠키 속성 불완전
- `SameSite`, `HttpOnly`, `Secure`, domain/path 범위 문제
- 재인증이 필요한 동작인데 바로 수행 가능
- MFA가 특정 흐름에서만 적용됨

#### 자동화

- 인증 전후 응답 차이 기록
- 쿠키, 토큰, 저장소 값 변화 수집
- 로그인 관련 endpoint와 상태 전이 정리

#### 수동 분석

- 세션이 어떤 이벤트에서 새로 발급되거나 무효화되는지 확인한다.
- 계정 복구, 이메일 변경, MFA 재설정 흐름을 끝까지 따라간다.
- 브라우저, 디바이스, 세션 간 binding이 있는지 확인한다.

#### 자주 이어지는 취약점

- Account Takeover
- Session Fixation
- CSRF
- Reset Flow Abuse
- MFA Bypass
- Weak Logout / Session Revocation

### 6.4 Authorization / Role / Tenant Boundary Surface

#### 핵심 질문

- 어떤 actor가 어떤 resource에 어떤 action을 할 수 있는가?
- 역할 차이와 tenant 경계가 실제 서버 검증으로 강제되는가?
- 기능 권한과 데이터 권한이 모두 분리되어 있는가?

#### 우선 확인

- `/me`, `/profile`, `/users/{id}`
- org switch, team switch, project switch
- role change, member invite, member remove
- admin action, approval action, impersonation 기능
- owner, admin, member, guest 간 차이
- single-tenant와 multi-tenant 전환 포인트

#### 많이 보는 단서

- 다른 계정 ID, org ID, project ID로 바꿨을 때의 차이
- UI에서만 숨겨진 기능
- 특정 role에서만 보이던 필드가 요청에는 그대로 포함됨
- `403` 대신 데이터만 일부 바뀌는 응답
- 같은 기능인데 tenant 경계 검증 위치가 일관되지 않음

#### 자동화

- 계정별 endpoint 비교
- role별 응답 diff
- ID 패턴, object reference 패턴 정리

#### 수동 분석

- actor, role, tenant 조합별로 실제 허용 범위를 표로 만든다.
- 읽기 권한과 쓰기 권한을 별도로 본다.
- object-level, field-level, function-level 권한을 따로 확인한다.

#### 자주 이어지는 취약점

- IDOR
- BOLA
- BFLA
- Privilege Escalation
- Multi-tenant Bypass
- Cross-tenant Data Exposure

### 6.5 Input / Parameter / State Mutation Surface

#### 핵심 질문

- 어떤 입력이 서버 상태나 권한, 금액, 대상 자원을 바꾸는가?
- 서버가 신뢰하는 필드와 무시하는 필드는 무엇인가?
- 같은 요청을 다른 형태로 보내면 해석이 달라지는가?

#### 우선 확인

- `id`, `user_id`, `account_id`, `org_id`, `team_id`
- `role`, `isAdmin`, `permissions`
- `status`, `state`, `amount`, `price`, `currency`
- `redirect`, `returnUrl`, `callback`
- `filename`, `path`, `url`
- hidden field, optional param, deprecated param

#### 많이 보는 단서

- 파라미터 추가, 삭제, 중복
- 배열과 객체로의 타입 변형
- 숫자, 음수, 큰 값, `null`, 빈 문자열 처리 차이
- 서버가 반영한 값과 무시한 값의 차이
- JSON merge, mass assignment, 느슨한 validation
- field-level authorization 부재

#### 자동화

- 파라미터 후보 수집
- hidden parameter 탐색
- 요청 구조와 응답 반영값 정리

#### 수동 분석

- 입력이 실제로 어떤 상태를 바꾸는지 확인한다.
- 요청 필드 하나씩 제거, 추가, 변형하면서 서버 해석을 본다.
- "검증이 있다"보다 "어떤 상황에서 빠지는지"를 확인한다.

#### 자주 이어지는 취약점

- Mass Assignment
- Parameter Pollution
- Data Tampering
- Privilege Bypass
- XSS
- SSRF
- Open Redirect

### 6.6 File / Document / Export Surface

#### 핵심 질문

- 파일을 업로드, 변환, 미리보기, 다운로드, 내보내기하는 모든 흐름은 무엇인가?
- 파일 자체와 파일 메타데이터 중 무엇을 신뢰하는가?
- 결과 파일과 원본 파일의 접근 통제가 같은가?

#### 우선 확인

- upload, download, import, export
- preview, thumbnail, image resize
- document convert, OCR, PDF 처리
- archive extract, template import
- presigned URL, public URL, temporary URL
- 대량 export, report generation

#### 많이 보는 단서

- extension만 보는 필터링
- content-type 신뢰
- SVG, HTML, PDF, Office 문서 미리보기
- 파일명, 경로, object key 처리
- 썸네일과 원본의 권한 차이
- 결과물 URL 예측 가능성
- export 범위와 필터의 느슨함

#### 자동화

- 파일 관련 endpoint 수집
- 응답 content-type, disposition 분류
- 업로드부터 미리보기, 다운로드까지 흐름 매핑

#### 수동 분석

- 업로드 후 어디에 저장되고 어떻게 다시 제공되는지 확인한다.
- 렌더링 결과가 브라우저에서 어떻게 해석되는지 본다.
- 미리보기, 변환, 압축 해제 같은 2차 처리 로직을 따로 본다.

#### 자주 이어지는 취약점

- Arbitrary File Upload
- Stored XSS
- Path Traversal
- Sensitive File Exposure
- Content-Type Confusion
- SSRF via Parser
- XXE
- ZIP Slip
- Excessive Data Export

### 6.7 Client / Rendering / Browser Surface

#### 핵심 질문

- 클라이언트 코드가 어떤 기능, 경로, 설정, 보안 가정을 드러내는가?
- 입력이 브라우저에서 어디에 렌더링되는가?
- 서버 검증 없이 프론트엔드에만 맡긴 규칙이 있는가?

#### 우선 확인

- JS bundle, source map, route config
- localStorage, sessionStorage, IndexedDB
- `postMessage`, message listener
- service worker, manifest
- DOM sink, template rendering, HTML preview
- feature flag, hidden button, disabled UI
- apiBaseUrl, internal path, hardcoded env

#### 많이 보는 단서

- `/admin`, `/internal`, `/graphql`, `/export` 문자열
- source map에서 보이는 내부 함수명과 경로
- UI에서 숨겼지만 API는 살아 있는 기능
- token, key, env, tenant id가 클라이언트에 하드코딩됨
- DOM에 직접 들어가는 값
- origin 검증 없는 `postMessage` 처리

#### 자동화

- JS 문자열 추출
- endpoint 후보 추출
- secret 패턴, route 패턴, sink 패턴 탐색

#### 수동 분석

- 문자열 발견으로 끝내지 말고 실제 호출 가능성을 확인한다.
- 렌더링 sink까지 따라가서 실제 실행 가능성을 본다.
- client-only validation이 서버에서도 강제되는지 확인한다.

#### 자주 이어지는 취약점

- Hidden Endpoint Discovery
- DOM XSS
- Token Exposure
- Sensitive Config Exposure
- Client-side Validation Bypass
- postMessage Abuse

### 6.8 Integration / Federation / Webhook Surface

#### 핵심 질문

- 어떤 외부 시스템을 신뢰하고 어떤 데이터를 받아들이는가?
- 로그인, 계정 연결, webhook, callback이 어떤 검증에 의존하는가?
- 외부 연동이 tenant, role, 계정 경계를 흐리게 만드는가?

#### 우선 확인

- OAuth, OIDC, SAML, SSO
- account linking, social login
- webhook receiver, webhook replay 처리
- payment callback, email link callback
- Slack, GitHub, Google Drive, storage 연동
- import from URL, sync job, connector 기능
- SCIM, provisioning, invitation acceptance

#### 많이 보는 단서

- 약한 `state` 검증
- 느슨한 `redirect_uri`, `return_to`, `callback_url`
- 서명 없는 webhook
- webhook 재전송과 replay 차단 미흡
- 이메일 도메인, 조직 도메인만으로 권한을 부여함
- 동일 이메일 계정 연결 로직이 느슨함

#### 자동화

- 연동 관련 endpoint와 파라미터 정리
- callback URL, redirect URL, provider별 흐름 수집
- webhook 헤더, 서명, 재시도 정책 정리

#### 수동 분석

- 누가 누구를 대신해 로그인되거나 연결되는지 흐름으로 본다.
- 외부 시스템이 주는 값을 서버가 어디까지 신뢰하는지 확인한다.
- 계정 연결, 초대 수락, 프로비저닝이 권한 상승으로 이어지는지 본다.

#### 자주 이어지는 취약점

- OAuth Misconfiguration
- Broken Account Linking
- Account Takeover
- Webhook Forgery
- SSRF via Integration
- Tenant Confusion

### 6.9 Realtime / Async / Background Job Surface

#### 핵심 질문

- 즉시 응답하지 않는 작업은 어디서 생성되고 어디서 결과를 제공하는가?
- 비동기 채널 구독, job 상태 조회, 결과 다운로드에 권한 검증이 있는가?
- 비동기 처리와 동기 처리 사이에 상태 불일치가 생기는가?

#### 우선 확인

- WebSocket, SSE, polling endpoint
- export job, import job, report generation
- email send, notification send, invite send
- background approval, batch operation, retry queue
- job result download, job log, task detail

#### 많이 보는 단서

- 예측 가능한 job id
- 구독 채널 이름에 tenant 정보가 그대로 들어감
- 비동기 완료 후 생기는 결과 URL이 직접 접근 가능
- 작업 생성 시점과 완료 시점의 권한 검증이 다름
- 실패 후 retry 로직에서 상태가 꼬임

#### 자동화

- job 생성 endpoint와 상태 조회 endpoint 매핑
- WebSocket/SSE 채널명과 메시지 포맷 정리
- job id 패턴, 결과 URL 패턴 수집

#### 수동 분석

- 누가 어떤 작업 결과를 볼 수 있는지 끝까지 따라간다.
- 작업 생성 직후, 진행 중, 완료 후를 나눠서 검증한다.
- 재시도와 취소, 중복 실행 시 상태가 어떻게 변하는지 본다.

#### 자주 이어지는 취약점

- Unauthorized Subscription
- Job Result IDOR
- Async State Confusion
- Workflow Bypass
- Sensitive Report Exposure

### 6.10 Business Workflow / State Transition Surface

#### 핵심 질문

- 정상 흐름의 어떤 순서와 전제가 실제로 강제되는가?
- 같은 요청을 반복하거나 병렬로 보냈을 때 어떤 일이 생기는가?
- 금액, 보상, 승인, 한도, 소유권 같은 핵심 상태가 어떻게 변하는가?

#### 우선 확인

- payment, refund, cancel
- coupon, reward, point, credit
- invite, claim, transfer
- approval, review, publish
- subscription, trial, upgrade, downgrade
- state change, retry, rollback

#### 많이 보는 단서

- step skipping
- repeated request
- concurrent request
- negative amount, zero amount, very large amount
- pre-condition 우회
- limit bypass
- double spend 성격
- inconsistent state

#### 자동화

- 반복 요청
- 동시 요청
- 상태 변화 기록
- 전후 응답 diff 저장

#### 수동 분석

- 정상 시나리오와 비정상 시나리오를 표로 비교한다.
- 서버가 전제를 어디서 검증하는지 확인한다.
- 경쟁 상태가 실제 금액, 권한, 데이터에 영향을 주는지 끝까지 본다.

#### 자주 이어지는 취약점

- Race Condition
- Duplicate Redemption
- Refund Abuse
- Coupon Abuse
- Workflow Bypass
- Privilege Workflow Abuse

### 6.11 HTTP / Edge / Delivery Surface

#### 핵심 질문

- 프록시, CDN, 캐시, 로드밸런서가 요청을 어떻게 해석하는가?
- 서버가 어떤 헤더를 신뢰하는가?
- origin과 edge 사이의 동작 차이로 보안 경계가 흔들리는가?

#### 우선 확인

- `Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`
- `Origin`, `Referer`
- cache 관련 헤더와 CDN 동작
- absolute URL 생성 기능
- reset link, invite link, verification link 생성
- CDN 뒤 origin 직접 접근 가능 여부

#### 많이 보는 단서

- 응답에 요청 host가 반영됨
- edge와 origin의 응답 차이
- 인증 응답이 캐시될 여지
- 프록시가 붙여야 할 헤더를 클라이언트가 보내도 신뢰됨
- 포트, 프로토콜, scheme 처리 불일치
- 특정 형태의 비정상 요청에서 해석 차이 발생

#### 자동화

- 헤더별 응답 차이 정리
- cache hit/miss 패턴 수집
- CDN과 origin fingerprint 비교

#### 수동 분석

- 링크 생성, 리디렉션, 절대 경로 생성에 어떤 헤더가 쓰이는지 본다.
- 캐시 키와 사용자별 응답이 섞일 수 있는지 확인한다.
- 프록시 신뢰 모델이 인증이나 권한에 연결되는지 본다.

#### 자주 이어지는 취약점

- Host Header Injection
- Cache Poisoning / Cache Deception
- Proxy Trust Abuse
- Origin Exposure
- Request Desync / Smuggling 성격 이슈

### 6.12 Configuration / Information Disclosure Surface

#### 핵심 질문

- 설정 실수, 디버그 잔존, 문서 노출이 공격 surface를 넓히는가?
- 직접 exploit이 아니더라도 다른 취약점으로 이어질 단서가 있는가?
- 정보 노출이 실제 경로, 버전, 내부 구조, 민감 기능을 드러내는가?

#### 우선 확인

- CORS, CSP, HSTS
- `X-Frame-Options`, `X-Content-Type-Options`
- verbose error, stack trace, debug page
- swagger, openapi, graphiql
- directory listing, version banner
- test flag, debug flag, health endpoint

#### 많이 보는 단서

- 과도한 CORS 허용
- 상세한 에러 메시지와 내부 경로 노출
- framework/version 노출
- 문서에만 있고 UI에는 없는 민감 endpoint
- 디버그 토글, 테스트용 헤더, 숨은 파라미터 힌트

#### 자동화

- 보안 헤더 수집
- 문서, 디버그, 헬스체크 경로 수집
- fingerprint와 에러 패턴 정리

#### 수동 분석

- 정보 노출이 실제 exploit path로 이어지는지 연결한다.
- "설정이 약하다"보다 "무엇을 가능하게 하는지"를 본다.
- 단독 보고 가치와 체인 보고 가치를 구분한다.

#### 자주 이어지는 취약점

- Misconfiguration
- Information Disclosure
- Debug Exposure
- Overly Permissive CORS
- Stack Trace Leakage
- API Documentation Exposure

## 7. 보조 템플릿

### 7.1 계정 / 역할 / Tenant 매트릭스

```md
| Actor | Role | Tenant/Org | 로그인 방식 | 가능한 기능 | 눈에 띄는 차이 | 메모 |
| --- | --- | --- | --- | --- | --- | --- |
| user-a | member | org-a | password |  |  |  |
| user-b | admin | org-a | password + MFA |  |  |  |
| user-c | member | org-b | SSO |  |  |  |
```

### 7.2 엔드포인트 메모 템플릿

```md
| Method | Path | Auth | Role | Tenant Scope | Input | Output | State Change | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GET | /api/... | required | member | own org |  |  | no |  |
```

### 7.3 상태 전이 메모 템플릿

```md
| 기능 | 시작 상태 | 요청 | 종료 상태 | 필요한 전제 | 우회 포인트 | 영향 |
| --- | --- | --- | --- | --- | --- | --- |
| refund | paid | POST /refund | refunded | owner only |  |  |
```

### 7.4 외부 연동 메모 템플릿

```md
| 연동 종류 | 방향 | 신뢰하는 값 | 검증 방식 | callback/redirect | tenant 영향 | 메모 |
| --- | --- | --- | --- | --- | --- | --- |
| OAuth | inbound | email, sub | state + issuer | /oauth/callback | high |  |
```

### 7.5 파일 흐름 메모 템플릿

```md
| 기능 | 업로드 위치 | 저장 위치 | 처리 로직 | 접근 경로 | 권한 검증 | 렌더링 방식 | 메모 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| avatar upload | /upload | s3://... | resize + thumbnail | cdn/... | owner only | img tag |  |
```

## 8. 빠른 우선순위 체크리스트

- admin, support, internal 기능이 있는가
- 다른 계정, 다른 tenant 자원에 접근 가능한가
- invite, share, export, import, preview, webhook가 있는가
- payment, refund, reward, approval 흐름이 있는가
- OAuth, SSO, magic link, reset flow가 있는가
- source map, swagger, debug page가 있는가
- background job, report generation, async notification이 있는가
- CDN, absolute URL, cache, forwarded header가 보이는가

## 9. 도구 묶음

- 자산 발견: `subfinder`, `amass`, `assetfinder`, `dnsx`, `httpx`
- 크롤링과 URL 수집: `Burp Suite`, `Caido`, `katana`, `gau`, `waybackurls`
- API와 요청 분석: `Burp Repeater`, `Caido`, `jq`, `Postman`
- 파일과 클라이언트 분석: `DevTools`, `LinkFinder`, `SecretFinder`, `ripgrep`, `exiftool`
- 반복/경쟁 상태 확인: `Turbo Intruder`, 간단한 스크립트

## 10. 정리 메모

- 이 문서는 "취약점 백과사전"이 아니라 "탐색과 기록 템플릿"으로 쓰는 것이 좋다.
- 한 surface에서 찾은 단서는 다른 surface의 검증 질문으로 이어 붙인다.
- 최종 보고 전에는 항상 재현성, 권한 조건, 영향 범위, 완화 가능성을 따로 정리한다.
