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

<!-- guide-maintenance:begin -->
## 작업 지침을 갱신할 때

- 화면과 동작을 연결하는 지점을 확인한다. 대표 항목을 열고 원래 목록으로 돌아왔을 때 선택 상태와 뒤로 가기가 의도한 대로 동작하는지 검사한다. (`public/index.html`, `public/app.js`, `public/style.css`)
- `package.json`을 바꾸면 `npm test`의 실행 조건과 통과 기준을 확인한다. 원본과 생성물의 위치, 검증 명령, 배포 절차가 달라지면 이 문서도 고친다.
- 디자인 시안을 적용할 때는 해당 `DESIGN.md`를 참고하고 시안 이름, 적용 화면, 휴대폰과 태블릿에서 확인할 동작을 여기에 적는다.
- 새 저장소를 만들면 그 코드와 설정을 조사해 첫 커밋에 루트 `AGENTS.md`를 포함한다. 목적, 편집 원본과 생성물, 검증한 명령과 통과 기준, 해당하는 배포 절차를 적고 첫 푸시 후 원격 파일을 확인한다.
<!-- guide-maintenance:end -->

<!-- local-model:begin -->
## 로컬 모델에 맡겨 볼 일

새 PC에서 Muse Glimmer 30B나 Qwen4-35B-A3B 같은 로컬 모델로 작업할 때 이 목록에서 고른다. 두 모델은 글과 이미지를 읽고 글만 쓴다. 이 저장소에서 돌려 본 기록은 아직 없으니(2026-12-29) 한 번에 한 가지만 맡기고, 위 규칙과 검사로 결과를 확인한다.

- `bin/gpu-ctl.mjs`의 `parseArgs`에 값이 빠진 선택 항목을 넣는 시험을 `tests/run-tests.mjs`에 추가
- `server.mjs`의 사이트별 자동화 규칙과 통계가 서로 섞이는 경우 점검
- `docs/SOFTWARE_ARCHITECTURE_AND_DESIGN.md`의 API 목록과 `server.mjs`의 실제 주소 대조
- `public/app.js`에서 서버가 오류를 돌려줄 때 화면에 이전 상태가 남는지 점검
- `docs/TESTING_STRATEGY_AND_REPORT.md`의 시험 수와 이름을 `tests/run-tests.mjs`와 대조
- 관제 화면 캡처에서 겹친 상태 표시와 잘린 작업 이름을 찾아 `public/style.css` 수정

로컬 모델만으로 안 되는 일:

- 실제 클러스터에서 작업 할당·승인·종료 확인
- 토큰을 쓰는 요청과 작업 삭제의 사람 승인
<!-- local-model:end -->
