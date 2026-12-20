> **작업 순서** · 이 문서와 [프로젝트 안내](./README.md)를 먼저 읽는다. 수정할 파일까지 경로를 따라 하위 지침을 확인하고, 기존 변경 사항과 이번 작업의 검증 범위를 구분한다.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · space-gpu-runner

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`, `docs/TESTING_STRATEGY_AND_REPORT.md`, `docs/SOFTWARE_ARCHITECTURE_AND_DESIGN.md`.

## 변경 지점 찾기

- 환경·빌드 설정 · `package.json`. 버전과 작업 디렉터리를 확인하고 기존 잠금 파일을 유지한다.
- 요청 처리 — `server.mjs` · `parseFiniteNumber`, `safeDecodeURIComponent`, `saveState`, `decodeJwtPayload` · `fetch`, `setInterval`
- 진입 후보 — `public/app.js` · `loadServerState`, `switchMainView`, `updateHtmlIfSigChanged`, `renderTopAutoStatusBanner` · `localStorage`, `sessionStorage`, `fetch`
- 화면 구성 — `public/index.html` · `tabBtnWorkloads`, `navWorkloadsBadge`, `navSetupBadge`, `viewWorkloadsSection` · `localStorage`, `sessionStorage`
- `scripts/manage-service.sh`
- `bin/gpu-ctl.mjs` · `parseArgs`, `apiCall`, `findJobByNameOrId`, `fmtDur` · `fetch`
- 화면 구성 — `public/style.css` · `progress-fill-run`, `slot-check`, `checkbox-row`, `header-left`

## 함께 추적할 참조

- `tests/run-tests.mjs`에서 참조하는 경로 · `server.mjs`.
- 이름이나 형식을 바꾸기 전에 참조 측의 기본값과 경로 해석을 확인한다. 직접 적힌 참조만으로 동적 로딩이나 모든 호출 관계가 드러나지는 않는다.
- 작성 당시 변경 이력에서 함께 살펴볼 파일 · `bin/gpu-ctl.mjs`, `package.json`, `public/app.js`. 작업 시점에는 `git log -5 --oneline -- .`에서 범위를 다시 확인한다.

## 작업 순서와 회귀 기준

- `server.mjs` · `evaluateJobRule` 정의 부근의 `getJobContainerPrefix`, `doesRunMatchJob`, `classifyRunStatus`, `processPendingApprovals` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `public/app.js` · `renderWorkerFleetBoard` 정의 부근의 `openNewJobRuleInSetup`, `getFocusedJobFleet`, `viewRunLog`, `escapeJsStr` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `bin/gpu-ctl.mjs` · `main` 정의 부근의 `parseArgs`, `printHelp`, `apiCall`, `fmtDur` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `public/app.js` · `input`, `change`, `mouseenter`, `mouseleave`, `keydown`, `visibilitychange` 이벤트 등록 지점을 찾는다. 동일 동작에서 핸들러가 두 번 불리거나 화면 전환 후 남는지 확인한다.
- 대표 입력 한 건으로 변경 전 결과를 남긴다. 정상 입력과 빈 값, 경계값을 비교한다. 성공 후 같은 동작을 다시 수행했을 때 이전 결과와 상태가 섞이지 않는지 확인한다.
- 모바일 세로 화면과 넓은 화면에서 긴 제목, 키보드 포커스, 뒤로 이동과 다시 열기를 확인한다. 표시만 바꾼 경우 저장 형식과 원본 값이 유지되는지 대조한다.
- `public/app.js` · 빈 저장소와 이전 버전 데이터로 각각 시작한다. 읽기 실패가 정상 데이터 덮어쓰기로 이어지지 않는지 확인한다.
- `server.mjs` · 중지와 재진입에서 예약된 콜백이 누적되지 않는지 확인한다. 탭 복귀 직후의 시간 차도 검사한다.
- `server.mjs` · 느린 응답, 실패 응답, 이전 요청이 나중에 도착한 경우를 대역으로 확인한다. 외부 연결 없이 재현 가능하게 한다.

## 검증과 인계

- `tests/run-tests.mjs`에서 `server.mjs` 참조를 확인한다.
- 기존 의존성 환경에서 `package.json`의 실행 내용을 확인한다. 변경 범위에 맞춰 `npm test` 순으로 선택한다.
- 검사 후보 · `tests/run-tests.mjs` — `createServerLogicSandbox`, `createFrontendLogicSandbox`.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
