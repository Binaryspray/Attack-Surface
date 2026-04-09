# 웹 Bug Bounty 실전 압축 체크리스트

## 1. 사용 방식

- 이 문서는 블랙박스 웹 버그 바운티에서 바로 손대는 순서에 맞춘 압축판이다.
- 큰 분류는 9개만 유지한다.
- 더 자세한 분류가 필요할 때는 [web_bug_bounty_attack_surface.md](C:/Users/User/Desktop/test/web_bug_bounty_attack_surface.md)의 마스터 분류를 본다.

## 2. 시작 전

- 범위, 제외 대상, 중복 보고 정책을 먼저 확인한다.
- 계정은 가능하면 최소 3개 준비한다.
- 같은 tenant 사용자 2개
- 다른 tenant 사용자 1개
- 가능하면 role이 다른 계정 1개
- 메모는 `asset`, `actor`, `tenant`, `endpoint`, `state`, `impact` 기준으로 남긴다.

## 3. Asset / Ownership

### 먼저 볼 것

- 메인 웹, API, 모바일 API
- `admin`, `internal`, `support`, `partner`
- `dev`, `staging`, `test`, `beta`, `preview`
- `docs`, `swagger`, `openapi`, `status`
- `cdn`, `storage`, public bucket, static asset 도메인
- 오래된 브랜드, 인수 서비스, 레거시 도메인

### 바로 체크할 것

- 서브도메인마다 로그인 흐름이 같은가
- prod와 staging가 섞여 보이지 않는가
- orphaned domain, dangling CNAME 흔적이 있는가
- 문서, 디버그, 헬스체크 페이지가 열려 있는가

## 4. Interface / Entry Point

### 먼저 볼 것

- `/admin`, `/internal`, `/debug`
- `/api/v1`, `/api/v2`, `/graphql`
- `/me`, `/users/{id}`, `/orgs/{id}`
- `/export`, `/import`, `/upload`
- `/settings`, `/invite`, `/approve`
- bulk, search, filter, report, job 관련 경로
- WebSocket, SSE, polling endpoint
- export job, import job, notification job

### 바로 체크할 것

- `GET/POST/PUT/PATCH/DELETE` 간 동작 차이
- `401/403/404/405` 응답 차이
- 문서에는 없는데 JS나 모바일 앱에만 보이는 경로
- GraphQL schema, introspection, explorer 노출
- job id, result URL 패턴이 예측 가능한가

## 5. Identity / Session / Recovery

### 먼저 볼 것

- login, logout, signup
- reset-password, verify-email, change-email
- MFA setup/reset, backup code
- magic link, passwordless login
- token refresh, session revoke, re-auth
- OAuth, OIDC, SSO 진입점

### 바로 체크할 것

- 로그아웃 후 토큰이 계속 살아 있는가
- 비밀번호 변경, 이메일 변경 후 세션이 회전하는가
- reset token, invite token이 재사용 가능한가
- 재인증이 필요한 동작이 그냥 되는가
- 쿠키에 `HttpOnly`, `Secure`, `SameSite`가 적절한가

## 6. Authorization / Role / Tenant Boundary

### 먼저 볼 것

- 같은 org 다른 사용자
- 다른 org 사용자
- role이 다른 사용자
- UI에는 안 보여도 API는 살아 있는 기능
- 읽기 권한과 쓰기 권한 차이
- admin 기능과 support 기능 차이

### 바로 체크할 것

- 다른 `user_id`, `org_id`, `project_id`로 바꾸면 어떻게 되는가
- `403` 대신 일부 데이터만 바뀌는가
- member가 owner/admin 동작을 할 수 있는가
- org switch 후 이전 tenant 자원에 계속 접근 가능한가

## 7. Input / State Mutation

### 먼저 볼 것

- `id`, `user_id`, `account_id`, `org_id`
- `role`, `isAdmin`, `permissions`
- `status`, `state`, `amount`, `price`
- `redirect`, `returnUrl`, `callback`
- `filename`, `path`, `url`
- hidden field, optional param, deprecated param

### 바로 체크할 것

- 파라미터 추가, 삭제, 중복
- 타입 변형, 배열/객체 변형
- 음수, 0, 큰 값, `null`, 빈 문자열
- 서버가 반영하는 값과 무시하는 값
- field-level authorization 부재

## 8. Rendering / File / Browser

### 먼저 볼 것

- upload, download, import, export
- preview, thumbnail, resize
- document convert, OCR, PDF 처리
- archive extract, template import
- presigned URL, public URL, temporary URL
- JS bundle, source map, route config
- localStorage, sessionStorage, IndexedDB
- `postMessage`, service worker, hidden UI

### 바로 체크할 것

- extension만 필터링하는가
- content-type을 그대로 믿는가
- SVG, HTML, PDF, Office 문서가 브라우저에서 어떻게 렌더링되는가
- 썸네일과 원본 파일의 권한이 같은가
- `/admin`, `/internal`, `/graphql`, `/export` 문자열이 드러나는가
- source map에서 내부 경로와 함수가 보이는가
- origin 검증 없는 `postMessage`가 있는가

## 9. Integration / External Trust

### 먼저 볼 것

- OAuth, OIDC, SAML, SSO
- social login, account linking
- webhook receiver, payment callback
- email verification callback, reset callback
- Slack, GitHub, Google Drive 등 외부 연동
- connector, sync job, provisioning

### 바로 체크할 것

- `state`, `redirect_uri`, `callback_url` 검증
- webhook 서명과 replay 방지
- 외부 계정 연결이 권한 상승으로 이어지는가
- 이메일 도메인 신뢰만으로 권한이 부여되는가

## 10. Business Workflow / State Transition

### 먼저 볼 것

- invite, share, member invite/remove
- payment, refund, reward, coupon
- approval, publish, review, transfer
- subscription, credit, trial, downgrade
- retry, rollback, cancel, state change

### 바로 체크할 것

- step skipping
- repeated request
- concurrent request
- negative amount, zero amount, 큰 값
- pre-condition 우회
- limit bypass
- inconsistent state

## 11. Edge / Config / Delivery

### 먼저 볼 것

- `Host`, `X-Forwarded-Host`, `X-Forwarded-Proto`
- `Origin`, `Referer`
- cache 관련 헤더
- absolute URL 생성 기능
- CORS, CSP, HSTS
- debug page, stack trace, swagger, health endpoint

### 바로 체크할 것

- 요청 host가 응답이나 링크 생성에 반영되는가
- edge와 origin의 응답이 다른가
- 사용자별 응답이 캐시될 수 있는가
- 프록시용 헤더를 클라이언트가 보내도 신뢰하는가
- 문서와 에러 메시지가 내부 구조를 노출하는가

## 12. 계속 던질 질문

- 누가 이 기능을 쓸 수 있어야 하는가
- 어떤 자원에 대해 어떤 동작이 가능한가
- 상태는 어디서 어떻게 바뀌는가
- 외부에서 받은 값 중 서버가 신뢰하는 것은 무엇인가
- 같은 요청을 다른 계정, 다른 tenant, 다른 상태에서 보내면 어떻게 달라지는가
- 반복, 병렬, 순서 변경 시 결과가 달라지는가

## 13. 빠른 메모 템플릿

```md
### 기능:
- actor:
- role:
- tenant:
- endpoint:
- 주요 입력:
- 주요 출력:
- 상태 변화:
- 신뢰 경계:
- 의심 포인트:
- 바로 재현할 실험:
- 영향:
```

## 14. 최소 도구 묶음

- 자산 발견: `subfinder`, `amass`, `assetfinder`, `dnsx`, `httpx`
- URL 수집: `Burp Suite`, `Caido`, `katana`, `gau`, `waybackurls`
- 요청 분석: `Burp Repeater`, `Caido`, `jq`, `Postman`
- 클라이언트 분석: `DevTools`, `LinkFinder`, `SecretFinder`, `ripgrep`
- 경쟁 상태 확인: `Turbo Intruder`, 간단한 스크립트
