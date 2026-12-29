<!-- repo-navigation:begin -->
# space-gpu-runner 작업 지침

1. **🌐 멀티 사이트 통합 관제 (`SPACE N9 H100` + `SPACE N6 A100` + 커스텀 사이트)** - 상단 사이트 탭 바를 통해 N9(H100)와 N6(A100)를 원클릭 전환하며, 사이트별 토큰·자동화 규칙·런타임 통계·누적 GPU-Hours 텔레메트리를 `AsyncLocalStorage` 기반으로 완전 격리 관리합니다. - 토큰 붙여넣기 시 JWT `iss` 클레임으로 대상 사이트와 그룹 ID를 자동 식별하고, N9에서는 `H100` …

먼저 `README.md`를 읽는다. 더 필요하면 `docs/ARCHITECTURE.md`(설계와 모듈 연결), `docs/code-atlas.md`(데이터 흐름과 바꿀 때 영향받는 곳)를 본다. 고칠 파일이 있는 폴더에 `AGENTS.md`가 따로 있으면 그 규칙을 먼저 따른다.

## 명령

저장소 맨 위 폴더에서 실행한다.

```bash
npm test                 # node --test tests/run-tests.mjs
npm run check            # node --check server.mjs && node --check public/app.js && node --check bin/gpu-ctl.mjs
npm run cli              # node bin/gpu-ctl.mjs
npm run service:install  # bash scripts/manage-service.sh install
npm run service:status   # bash scripts/manage-service.sh status
npm run service:restart  # bash scripts/manage-service.sh restart
npm run service:logs     # bash scripts/manage-service.sh logs
```

서버를 띄우는 명령(`npm run start`)은 사용자가 시켰을 때만 쓴다.

## 고치는 곳

- `server.mjs`: 요청 처리
- `public/app.js`: 시작 파일
- `public/index.html`: 화면과 스타일
- `public/style.css`: 화면과 스타일
- `scripts/manage-service.sh`
- `bin/gpu-ctl.mjs`: 주요 함수 `main`, `parseArgs`, `printHelp`
- `tests/`: 검사. 동작을 바꾸면 그 동작을 확인하는 검사도 함께 고친다.

## 일하는 규칙

- 질문에는 답만 한다. 고치라는 말이 있을 때 고치고, 시킨 범위만 바꾼다.
- 시작할 때 `git status --short`를 본다. 내가 바꾸지 않은 변경은 그대로 두고, 내 파일만 골라 커밋한다.
- 파일 이름, 명령, 숫자는 기억이 아니라 파일을 열어 확인하고 쓴다. 확인하지 못한 것은 확인하지 못했다고 적는다.
- 비밀번호, 토큰, 개인 자료는 커밋과 출력에 넣지 않는다. 커밋 문구와 파일에 AI 도구 이름이나 서명을 넣지 않는다.

## 끝내는 기준

1. 바꾼 뒤 `npm test`, `npm run check` 중 바꾼 부분에 해당하는 것을 실행했고 모두 통과했다. 실패하면 출력 그대로 보고하고 원인을 고친다.
2. 화면을 바꿨으면 폭 390px과 1280px에서 글자 넘침, 가로 스크롤, 콘솔 오류가 없는지 봤다.
3. 커밋하고 push한 뒤 `git ls-remote origin HEAD`가 내 커밋과 같은지 확인했다.
4. 보고에 바뀐 점, 실행한 명령과 결과, 하지 못한 확인을 적었다.
<!-- repo-navigation:end -->
