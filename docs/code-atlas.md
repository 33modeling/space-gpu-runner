# space-gpu-runner · 코드와 운영 흐름

[README](../README.md) · [SVG](./code-atlas.svg) · [Git `2bf1b9bfeb`](https://github.com/33modeling/space-gpu-runner/tree/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7)

대상 파일 7개 중 7개를 선택했습니다. 실행 기록은 수집하지 않습니다. 경로와 줄 번호를 누르면 분석한 버전으로 이동합니다.

![space-gpu-runner · 소스에서 확인한 구조](./code-atlas.svg)

## 01 · 데이터가 드나드는 지점

각 단계에서 찾은 독립적인 코드 위치입니다. 같은 데이터가 모든 지점을 통과하는지는 호출부에서 확인하세요.

- **입력** · `input` [`public/app.js:1297`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L1297) · `form` [`public/index.html:25`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L25)
- **처리** · `JSON.stringify` [`public/app.js:71`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L71) · `normalizeEditorScriptLineEndings` [`public/index.html:665`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L665)
- **저장** · `localStorage` [`public/app.js:21`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L21) · `localStorage` [`public/index.html:10`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L10)
- **출력** · `textContent` [`public/app.js:35`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L35) · `stdout` [`public/index.html:230`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L230)

## 02 · 주요 호출 순서

[`public/app.js:59`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L59) · `submitPassword` · 함수 호출식

1. [`preventDefault:60`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L60)
2. [`fetch:68`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L68)
3. [`stringify:71`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L71)
4. [`json:73`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L73)
5. [`select:76`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L76)
6. [`showToast:86`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L86)

소스에 나타난 순서입니다. 분기, 중첩 호출, 비동기 처리에 따라 실행 순서는 달라집니다.

## 03 · 변경 영향

파일을 바꾸기 전에 직접 참조하는 코드와 역방향으로 연결된 테스트를 확인하세요. 합계에는 간접 참조도 들어갑니다.

- **[`public/app.js`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js)** · 영향 후보 1 · [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json)
- **[`server.mjs`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs)** · 영향 후보 1 · [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json)
- **[`bin/gpu-ctl.mjs`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs)** · 영향 후보 1 · [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json)
- **[`scripts/manage-service.sh`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/scripts/manage-service.sh)** · 영향 후보 1 · [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json)

## 04 · 구성 요소와 경계

[구조도](./code-structure.svg)에서 모듈과 선언 위치를 확인할 수 있습니다.

- **화면** · `document.getElementById` [`public/app.js:33`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L33) · `body` [`public/index.html:19`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L19)
- **서버** · `createServer` [`server.mjs:8428`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L8428)
- **통신** · `fetch` [`public/app.js:68`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L68) · `fetch` [`server.mjs:1133`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L1133)
- **데이터 저장** · `localStorage` [`public/app.js:21`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L21) · `localStorage` [`public/index.html:10`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L10)

- [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json) → 실행 [`server.mjs`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs) · 실행 [`public/app.js`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js) · 실행 [`bin/gpu-ctl.mjs`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs)
- [`saveConfig:2506`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L2506) → 호출식 [`api:370`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L370) · 호출식 [`applyUiRefreshInterval:123`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L123) · 호출식 [`getActiveSiteProfile:159`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L159)
- [`buildRunPayload:5710`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L5710) → 호출식 [`ensureGroupIdConfigured:2954`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L2954) · 호출식 [`normalizeExecutionCommand:2979`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L2979) · 호출식 [`extractItemsArray:979`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L979)
- [`main:93`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs#L93) → 호출식 [`parseArgs:10`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs#L10) · 호출식 [`printHelp:75`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs#L75) · 호출식 [`apiCall:31`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/bin/gpu-ctl.mjs#L31)

## 05 · 다른 저장소와의 연결

검사한 코드·설정과 README에서 표시할 직접 참조를 찾지 못했습니다.

## 06 · 저장 구조와 관계

분석 범위에서 CREATE TABLE 선언을 찾지 못했습니다. 외부 DB나 ORM이 있을 수 있습니다.

- **데이터 저장** · `localStorage` [`public/app.js:21`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L21) · `localStorage` [`public/index.html:10`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L10)
- **저장** · `localStorage` [`public/app.js:21`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L21) · `localStorage` [`public/index.html:10`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/index.html#L10)

## 07 · 빌드와 배포

파일별 선언 순서입니다. 배포 성공 여부는 원격 실행 기록으로 확인하세요.

- [`package.json`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json) · [`npm run start:11`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json#L11) → [`npm run test:12`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json#L12) → [`npm run check:13`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/package.json#L13)

## 08 · 문서 갱신

소유자 PC의 갱신기가 기본 브랜치의 새 커밋을 확인하고 입력이 달라졌을 때 이 문서와 그림을 다시 만듭니다. 관리 영역을 직접 고치거나 브랜치가 바뀌면 자동 반영을 중단합니다.

## 09 · 테스트 근거

테스트 파일 후보 1개 · 테스트에서 직접 참조한 파일 0개. 이 수치는 실행 통과율이나 코드 커버리지를 나타내지 않습니다.

루트 또는 coverage 폴더에 사용할 수 있는 coverage-summary.json이 없어 줄 커버리지는 미확인입니다.

[`tests/run-tests.mjs`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/tests/run-tests.mjs)

## 10 · 유지보수 점검

순환 참조 그룹 0개 · 1 KiB 이상 동일 파일 그룹 0개. 정적 참조와 Git 파일 내용을 기준으로 확인했습니다.

Python과 JS·TS의 이름 있는 함수 366개 중 80줄 초과 34개, 분기 지표 15 초과 87개입니다. 지표는 1에 조건식, 반복, 예외 분기와 논리식 등을 더한 검토용 수치입니다.

- 길이 · [`renderWorkerFleetBoard:1085`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L1085) (805) · [`evaluateJobRule:7058`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L7058) (698) · [`computeWorkerFleetStats:6396`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L6396) (596)
- 분기 지표 · [`renderWorkerFleetBoard:1085`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L1085) (283) · [`evaluateJobRule:7058`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/server.mjs#L7058) (202) · [`renderConfig:2299`](https://github.com/33modeling/space-gpu-runner/blob/2bf1b9bfeb5e63ebb2a44d7d5d31c3968ec016f7/public/app.js#L2299) (135)
