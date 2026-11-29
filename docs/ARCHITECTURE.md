# space-gpu-runner 소프트웨어 설계

🚀 SPACE Multi-Site GPU Auto-Allocator & Admin Run-Approval Server (`space-gpu-runner`)

브라우저 진입 파일은 `public/index.html`입니다.

### 실행과 구성

`server.mjs`, `public/app.js`, `public/index.html`, `package.json`, `bin/gpu-ctl.mjs`, `scripts/manage-service.sh`

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `public/app.js` | `getCurrentUiTheme`, `applyUiTheme`, `toggleUiTheme`, `showToast`, `submitPassword` |
| `bin/gpu-ctl.mjs` | `parseArgs`, `apiCall`, `findJobByNameOrId`, `fmtDur`, `printHelp` |

### 브라우저 상태

- `public/app.js`에서 `getItem`, `setItem` 연산을 사용합니다.
- `public/index.html`에서 `getItem` 연산을 사용합니다.

### 변경 검증

프로젝트가 제공하는 명령은 `npm test`입니다.

### 관련 프로젝트 문서

`docs/SOFTWARE_ARCHITECTURE_AND_DESIGN.md`

### 요청과 상태 변경

- `public/app.js` — 처리하는 이벤트는 `input`, `change`, `mouseenter`, `mouseleave`, `keydown`, `state_changed`, `visibilitychange`입니다. 상태 접근에는 `localStorage.getItem`, `localStorage.setItem`, `sessionStorage.getItem`을 사용합니다.

### 구성요소 간 처리 흐름

- `server.mjs:1065` · `spaceRequest` → {`decodeJwtPayload`, `refreshAccessToken`, `resolveGroupId`, `recordApiTelemetry`} / 호출 경계 `fetch`, `res.json` / 함수 안에 예외를 받는 처리 경로가 있습니다.
- `server.mjs:1480` · `refreshAccessToken` → {`getCurrentSiteId`, `getSiteRuntime`, `getSiteProfile`, `decodeJwtPayload`} / 호출 경계 `fetch`, `res.json` / 함수 안에 예외를 받는 처리 경로가 있습니다.
- `public/app.js:59` · `submitPassword` → {`showToast`, `connectSseEventStream`, `loadServerState`, `discoverSpaceResources`} / 호출 경계 `fetch`, `res.json` / 함수 안에 예외를 받는 처리 경로가 있습니다.
- `public/app.js:191` · `selectSpaceSite` → {`closeMonitorQuickLog`, `connectSseEventStream`, `api`, `getActiveSiteProfile`} / 호출 경계 `localStorage.setItem` / 함수 안에 예외를 받는 처리 경로가 있습니다.

검토 기준 커밋은 `9c4b50702b69ef1f1785b6db8638ce2eba877504`입니다.
