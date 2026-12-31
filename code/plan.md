# explorer-coder 설계서

> API 키나 자동 에이전트 없이, 사용자가 중간에서 채팅 AI와 로컬/서버 파일시스템을 연결하는 **수동 에이전트 브리지(`coder`)** 및 경량 **서버 파일 관리 TUI(`explorer`)** 단일 Go 바이너리 전체 구현 명세서

---

## 1. 프로젝트 개요

### 1.1 목적 및 배경
- 서버/로컬 환경에서 SSH나 터미널만으로 파일을 빠르고 가볍게 관리할 TUI 탐색기가 필요하다.
- 웹 채팅 AI(LLM)의 코드 수정 결과를 로컬 프로젝트에 수동으로 복붙하며 편집하는 반복 작업의 피로를 줄이고, Antigravity IDE와 유사한 **컨텍스트 전달 → Diff 리뷰 → 명령·민감 파일 수동 승인 → 히스토리/롤백** 흐름을 경량화해 구현한다.

### 1.2 핵심 설계 원칙
1. **초기부터 완전 구현 (MVP 단계 없음):** 스텁·플레이스홀더·단계적 축소 없이 본 문서의 v1.0 전체 기능을 처음부터 완전히 구현한다.
2. **단일 폴더·최대 6개 Go 파일:** 모든 Go 소스를 단일 폴더(`package main`) 아래 정확히 6개 파일로 유지해 탐색·수정·빌드 복잡도를 최소화한다.
3. **단일 바이너리, 런타임 완전 독립:** `explorer`와 `coder`는 하나의 실행 파일로 배포하지만, 실행 시점부터 종료 시점까지 서로를 호출하거나 상태를 연동하지 않는다.
4. **인자 기반 즉시 라우팅:** 서브커맨드 없이 위치 인자 유무만으로 실행 모드를 판별한다.
5. **워크스페이스 무오염·최소 중앙 저장소:** 작업 폴더 내부에 숨김 폴더를 만들지 않고 실행파일 폴더 아래 `config.json`과 프로젝트별 `project.json` + `history/<turn>.json`만 둔다.
6. **로컬 루프백 기본 보안 + 민감 파일 수동 검토 필수:** `coder`는 기본 `127.0.0.1`에만 바인딩하고, AI 오작동 방지를 위한 Path Jail·커맨드 수동 승인·민감 파일(예: `.env`) 사전 수동 검토를 전 경로에 적용한다.
7. **LLM 친화적 7명령 프로토콜 (`EC v1`):** JSON/XML 이스케이프와 줄 번호 헤더를 배제한 텍스트 구분자 포맷으로 `EDIT`, `WRITE`, `DELETE`, `MOVE`, `READ`, `LIST`, `CMD`를 제공한다.

---

## 2. 실행 진입 및 CLI 라우팅 규칙

| 실행 형태 | 동작 모드 | 상세 동작 |
| :--- | :--- | :--- |
| `explorer-coder` (위치 인자 없음) | **`coder`** | 로컬 HTTP 서버(`127.0.0.1`) 기동 → 브라우저에서 **작업 폴더 선택 화면** 진입 |
| `explorer-coder --port 8080` (플래그만 있음) | **`coder`** | 위치 인자가 없으면 `coder`로 판별하고 플래그 옵션 적용 |
| `explorer-coder <폴더 경로>` | **`explorer`** | 해당 폴더를 시작 위치로 TUI 파일 탐색기 실행 |
| `explorer-coder <파일 경로>` | **`explorer`** | 해당 파일이 속한 **상위 폴더**를 열고, 해당 파일 항목에 커서 포커스 |

### 2.1 지원 CLI 플래그
- `--bind <addr>`: `coder` 바인딩 주소 (기본: `config.json`의 `coder.bind`, 미설정 시 `127.0.0.1`)
- `--port <num>`: `coder` 포트 (기본: `config.json`의 `coder.port`, 미설정 시 `8787`)
- `--config <path>`: 중앙 설정 파일 경로 재정의 (기본: `$XDG_CONFIG_HOME/explorer-coder/config.json` 또는 `~/.explorer-coder/config.json`)
- `--show-file-size`: 파일 크기 표시 시작값 재정의 (`true`/`false`)
- `--show-dir-size`: 폴더 크기 재귀 표시 시작값 재정의 (`true`/`false`, 기본 `false`)
- `--show-hidden`: 숨김 파일 표시 시작값 재정의 (`true`/`false`)
- `--version` / `--help`: 버전 또는 사용법 출력 후 종료

### 2.2 경로 예외 처리
- **위치 인자가 2개 이상:** 에러 메시지 및 사용법 출력 후 종료(exit code 1).
- **존재하지 않는 경로:** `coder`로 폴백하지 않고 에러 메시지 출력 후 종료(오타 방지).
- **상대 경로 / 심볼릭 링크:** `filepath.Abs`로 정규화한다. 심볼릭 링크가 디렉터리를 가리키면 대상 디렉터리로, 파일을 가리키면 대상 파일의 상위 폴더로 진입한다(깨진 심볼릭 링크는 링크 자체가 속한 폴더로 열되 상태 표시줄에 깨진 링크임을 표기).
- **권한 오류:** 읽기 권한이 없는 경로는 명확한 권한 에러로 종료하거나 UI에 안내한다.

---

## 3. 프로젝트 코드 구조 (단일 폴더, Go 파일 6개)

하위 패키지 없이 단일 폴더(`package main`)로 구성하며, 정적 웹 UI(`index.html`)만 `//go:embed`로 바이너리에 내장한다.

```text
explorer-coder/
├── go.mod          # 모듈 및 의존성 정의
├── go.sum          # 의존성 체크섬
├── index.html      # coder 웹 UI 단일 파일 (JS/CSS 내장, //go:embed)
├── main.go         # CLI 라우팅, config 로드/저장, Path Jail, 민감 파일 매처, 크기 포맷·비동기 폴더 크기 캐시
├── explorer.go     # explorer TUI (탐색, 정렬/검색, 크기 토글, 바이트 조회, 파일 조작, 민감 파일 확인)
├── server.go       # coder HTTP 서버(127.0.0.1), Host/Origin 방어, Workspace/트리/컨텍스트/적용 API
├── protocol.go     # EC v1 7명령 파서, 3단계 SEARCH/REPLACE 매칭, Diff 생성, 결과 패커, 프롬프트 템플릿
├── history.go      # 중앙 projects/ 관리, Turn 단일 JSON 스냅샷(0600) 저장·충돌 감지·롤백(MOVE 포함)
└── runner.go       # exec 직접 실행, 셸 연산자·민감 파일 강등, 프리셋/세션 허용 판정, 출력 절단
```

### 3.1 파일별 책임 경계
- **`main.go`:** 프로그램 진입점(`main`), CLI 플래그 파싱, `config.json` 원자적 로드/저장, 워크스페이스 `Path Jail`(부모 경로 심볼릭 링크 탈출 검사 포함), `isSensitivePath` 공용 매처, IEC 포맷터, 비동기 재귀 폴더 크기 계산·캐시 모듈만 둔다. `explorer.go`와 `server.go`의 런타임 흐름은 서로 참조하지 않는다.
- **`explorer.go`:** 순수 서버 파일 관리 TUI 전용. AI/웹/히스토리 로직을 포함하지 않는다.
- **`server.go`:** HTTP 라우팅, `//go:embed index.html` 서빙, 작업 폴더 선택기, 파일 트리/컨텍스트 바구니 패킹, 민감 파일 검토 게이트, `protocol.go`·`history.go`·`runner.go` 오케스트레이션을 담당한다.
- **`protocol.go`:** `EC v1` 7명령 문자열 파싱·검증·`SEARCH/REPLACE` 매칭·Diff 생성·결과 포맷팅만 다루는 순수 로직(디스크 변경은 `server.go`/`history.go` 경유).
- **`history.go`:** `~/.explorer-coder/projects/` 생성·재연결·삭제, `0700`/`0600` 권한 저장, `edit`/`write`/`delete`/`move` 스냅샷 기록, 바이너리/크기 가드, SHA-256 충돌 감지 및 롤백 담당.
- **`runner.go`:** `exec.CommandContext` 직접 실행, 셸 메타문자 및 민감 파일 인자 감지 강등, 프리셋/세션 `[실행 파일, 서브커맨드]` 허용 판정, 타임아웃 및 출력 바이트 절단 담당.

### 3.2 기술 스택
- **언어 / 배포:** Go 1.27 단일 정적 바이너리 (외부 C 의존성 없음, Node 런타임 미요구)
- **TUI (`explorer.go`):** `charm.land/bubbletea/v2`, `charm.land/lipgloss/v2`, `charm.land/bubbles/v2` (Bubble Tea v2 네이티브 클립보드/OSC52, 색 다운샘플링, 선언적 View 활용)
- **웹 서버 (`server.go`):** Go 표준 `net/http` + `embed`
- **웹 UI (`index.html`):** 빌드 단계 없는 단일 파일 HTML/CSS/Vanilla JS (다크/라이트 대응, Inline & Side-by-side Diff, 직접 수정 에디터 내장)
- **저장소 (`history.go`):** Turn별 단일 JSON 파일

---

## 4. 중앙 저장소 및 설정 구조 (간소화)

작업 디렉터리 내부에 `.explorer-coder/` 등을 만들지 않고 중앙 루트에 `config.json`과 `projects/`만 둔다. 민감 파일 변경 이력이나 설정이 타 OS 사용자에게 노출되지 않도록 **디렉터리는 `0700`, 파일은 `0600` 권한**을 강제한다.

```text
~/.explorer-coder/              # 권한 0700 (또는 $XDG_CONFIG_HOME/explorer-coder/)
├── config.json                 # 권한 0600 — 전역 설정
└── projects/                   # 권한 0700
    └── <name>-<hash8>/         # 권한 0700 — 예: my-app-a1b2c3d4
        ├── project.json        # 권한 0600 — 원본 절대 경로, 마지막 열람 시각, 최근 선택 파일
        └── history/            # 권한 0700 — Turn 단위 단일 JSON 스냅샷 폴더
            ├── 0001.json       # 권한 0600
            └── 0002.json       # 권한 0600
```

### 4.1 저장소 운영 규칙
- **프로젝트 ID 생성:** `EvalSymlinks` → `Abs`로 정규화한 절대 경로의 SHA-256 앞 8자리를 폴더명(영문·숫자·`-`·`_` 치환) 뒤에 붙여 이름 중복·한글/특수문자 경로·다중 심볼릭 링크 중복을 방지한다.
- **원자적 쓰기:** `config.json`, `project.json`, `history/000N.json`은 임시 파일(`0600`)에 기록·`Sync` 후 `os.Rename`으로 교체해 크래시 시 손상을 막는다.
- **모듈 경계:** `explorer`는 `config.json`의 표시·휴지통·민감 파일 패턴만 참조하며, `projects/` 생성·관리는 `coder` 전용이다.
- **단순 정리:** 별도 GC나 참조 해제가 없으므로, 오래된 기록을 지울 때는 해당 `history/000N.json` 파일만 삭제하면 된다(UI에서 개별 Turn 삭제 및 전체 비우기 제공).
- **경로 불일치 처리:** 프로젝트 폴더가 외부에서 이동·삭제된 경우 `project.json`의 경로와 대조해 목록에 `경로 없음` 상태를 표시하고, **새 경로로 재연결** 또는 **프로젝트 기록 삭제** 기능을 제공한다.

### 4.2 `config.json` 스키마 및 기본값

```json
{
  "coder": {
    "bind": "127.0.0.1",
    "port": 8787,
    "cmd_timeout_sec": 60,
    "max_output_bytes": 65536,
    "max_snapshot_bytes": 10485760,
    "command_presets": [
      ["git", "status"],
      ["git", "diff"],
      ["go", "test"]
    ],
    "sensitive_patterns": [
      ".env",
      ".env.*",
      "*.env",
      "*.pem",
      "*.key",
      "*.p12",
      "*.pfx",
      "*.jks",
      "*.keystore",
      "id_rsa",
      "id_rsa.*",
      "id_ed25519",
      "id_ed25519.*",
      "id_ecdsa",
      "id_ecdsa.*",
      ".netrc",
      ".npmrc",
      ".pypirc",
      ".git/config",
      ".git-credentials",
      "credentials.json",
      "secrets.yaml",
      "secrets.yml",
      "secrets.json",
      "secrets.toml"
    ]
  },
  "display": {
    "show_file_size": true,
    "show_dir_size": false,
    "same_filesystem_only": true,
    "show_hidden": false
  },
  "explorer": {
    "use_trash": true
  }
}
```

### 4.3 `history/0001.json` 스키마

```json
{
  "id": "0001",
  "timestamp": "2026-12-27T14:30:00+09:00",
  "ai_raw": "<<<EC:EDIT server.go>>>...",
  "files": [
    {
      "action": "edit",
      "path": "server.go",
      "sensitive": false,
      "existed": true,
      "is_dir": false,
      "before_sha256": "...",
      "before_content": "...",
      "after_sha256": "...",
      "diff": "--- a/server.go\n+++ b/server.go\n..."
    },
    {
      "action": "move",
      "path": "old/util.go",
      "to_path": "new/util.go",
      "sensitive": false,
      "existed": true,
      "is_dir": false,
      "before_sha256": "...",
      "after_sha256": "...",
      "dst_existed": false,
      "dst_before_sha256": "",
      "dst_before_content": ""
    }
  ],
  "commands": [
    {
      "argv": ["go", "test", "./..."],
      "exit_code": 0,
      "duration_ms": 420,
      "truncated": false,
      "output": "ok\texplorer-coder\t0.012s"
    }
  ]
}
```

- `action` 값: `edit` | `write` | `delete` | `move`
- `write`로 신규 생성된 파일은 `"existed": false`로 기록한다.
- `delete` 대상이 바이너리 파일이거나 `max_snapshot_bytes` 이하인 경우에만 base64 등 안전한 원본 복원을 수행하고, 상한 초과 파일은 경고 후 스냅샷 생략 여부를 확인한다(`before_content_b64` 필드 병행 지원).
- `move` 시 기존 대상 파일을 덮어쓴 경우(수동 확인 후) `dst_existed: true`, `dst_before_sha256`, `dst_before_content`(또는 `dst_before_content_b64`)를 함께 기록한다.

---

## 5. 파일·폴더 크기 표시 및 정확한 바이트 조회

파일 크기는 메타데이터(`lstat`) 조회만으로 저렴하게 얻을 수 있지만, 폴더 크기는 재귀 순회 연산 부담이 크므로 옵션을 분리한다.

### 5.1 기본 표시 옵션 및 단위 규칙

| 옵션 | 기본값 | 연산 비용 | 동작 |
| :--- | :--- | :--- | :--- |
| **`show_file_size`** | **`true` (ON)** | 매우 낮음 | 현재 폴더 파일 항목의 `lstat` 논리 크기 표시 |
| **`show_dir_size`** | **`false` (OFF)** | 높음 | `ON`으로 켠 시점에만 하위 디렉터리를 비동기 재귀 계산 |

- **목록 축약 표기 (IEC 1024 진수):** `B`, `KiB`, `MiB`, `GiB`, `TiB` 사용
  - `1024 B` 미만: 정수 표기 (예: `512 B`)
  - `KiB` 이상: 소수점 1자리 표기 (예: `12.4 KiB`, `1.8 GiB`)
- **상태 표기:** `OFF`(빈 칸 또는 `-`), 계산 중(`...`), 완료(`1.2 GiB`), 권한 거부 항목 포함(`~1.2 GiB`).

### 5.2 단일 대상 정확한 바이트 크기 조회
`show_dir_size`가 `OFF`인 상태에서도 사용자가 선택한 특정 파일·폴더의 정확한 바이트 크기를 즉시 구할 수 있어야 한다.
- **파일:** `lstat` 기반 정확한 논리 크기(`1,284,910 bytes`) + 축약형(`1.2 MiB`)을 즉시 표시한다.
- **폴더:** 해당 폴더만 비동기 재귀 스캔(취소 가능)하여 아래 정보를 표시하고 결과를 현재 세션 캐시에 반영한다.
  - 정확한 바이트 총합 (예: `1,284,910,336 bytes`)
  - 축약 크기 (예: `1.2 GiB`)
  - 포함된 파일 수 / 하위 폴더 수
  - 권한 거부·심볼릭 링크·타 마운트 제외 건수(발생 시)
- `explorer.go`(단축키/속성 창)와 `server.go` 파일 트리(우클릭/아이콘) 모두 `main.go`의 공용 크기 계산 함수를 사용한다.

### 5.3 재귀 스캔 안전·성능 규칙
- **비동기 & 즉시 취소:** UI 렌더 루프를 블로킹하지 않고 고루틴으로 수행하며, 폴더 이동·옵션 `OFF`·종료 시 `context.Context`로 즉시 취소한다.
- **메모리 캐시:** `(절대 경로, 수정 시각)` 기준으로 세션 내 캐시 유지. 파일 생성/삭제/이동/복사 시 관련 경로 및 상위 디렉터리 캐시 무효화, 수동 새로고침 지원.
- **순환 참조 및 외부 진입 방지:** `lstat` 기준으로 **심볼릭 링크는 따라가지 않으며**, 동일 파일시스템(`dev` ID 일치) 경계 옵션(`same_filesystem_only: true`)으로 `/proc`, `/sys`, 네트워크 마운트 진입을 차단한다.
- **정렬 안정성:** 크기순 정렬 시 `show_dir_size`가 `OFF`이면 폴더를 묶어 두고 파일만 정렬한다. `ON`이면 스캔 완료 시점마다 행이 튀어 커서가 흔들리지 않도록 현재 선택 항목의 포커스를 유지한다.
- **크기 기준:** 이식성을 위해 논리 크기(apparent size) 합산을 기본으로 한다.

---

## 6. 모듈별 상세 기능 요구사항

### 6.1 `explorer` (`explorer.go` — 순수 서버 파일 관리 TUI)
코딩·AI 기능을 배제하고, SSH 환경에서 빠르고 안전하게 파일을 다루는 데 집중한다.
- **탐색·보기·조작 기능:** 디렉터리 이동(파일 인자 진입 시 자동 포커스), 숨김 파일 토글, 정렬(이름/크기/수정일/확장자), 텍스트 미리보기(바이너리 감지 안내), 속성 창(권한, 소유자, 수정일, 심볼릭 링크 대상, 축약 크기 및 정확한 바이트 크기), 파일/폴더 생성, 이름 변경, 복사/이동(마크 기반 다중 선택), 삭제(확인 프롬프트 + XDG 휴지통/영구 삭제 선택), `chmod` 권한 변경, 현재 폴더 필터링, 하위 재귀 이름 검색, `$EDITOR` 외부 편집기 실행, 경로 복사(Bubble Tea v2 네이티브/OSC52).
- **기본 키 바인딩:**

| 키 | 동작 | 키 | 동작 |
| :--- | :--- | :--- | :--- |
| `↑`/`↓`, `k`/`j` | 커서 이동 | `S` / `D` | 파일 크기 / 폴더 크기 표시 토글 |
| `Enter`/`→`/`l` | 폴더 진입 또는 미리보기 | `i` | 속성 창 및 정확한 바이트 크기 조회 |
| `Backspace`/`←`/`h` | 상위 폴더 이동 | `Space` | 다중 선택 마크 토글 |
| `.` | 숨김 파일 토글 | `a` / `n` | 파일 생성 / 폴더 생성 |
| `s` | 정렬 기준 순환 | `r` | 이름 변경 |
| `/` | 현재 폴더 즉시 필터 | `c` / `m` | 마크 항목 복사 / 이동 |
| `f` | 하위 재귀 이름 검색 | `d` | 삭제 (확인 프롬프트) |
| `p` | 권한(`chmod`) 변경 | `e` | `$EDITOR`로 열기 |
| `y` | 절대 경로 복사 | `R` / `Esc` / `q` | 새로고침 / 모달·스캔 취소 / 종료 |

*(민감 파일에 대한 미리보기·열기·복사·이동·삭제·권한 변경은 8장 수동 검토 확인 모달을 반드시 거친다.)*

### 6.2 `coder` (`server.go` + `index.html` — 로컬 웹 에디터 & 수동 에이전트 브리지)
- **작업 폴더 선택기 (Workspace Picker):** 최근 작업 폴더 목록(`projects/*/project.json`) + 로컬 폴더 탐색기를 제공하며, 작업 중에도 재기동 없이 전환할 수 있다.
- **수동 에이전트 5단계 루프:**
  1. **규칙·컨텍스트 내보내기:** 프로젝트 트리 + 체크박스 파일 선택 + 문자/대략적 토큰 수 표시 + `EC v1` 규칙 프롬프트 원클릭 복사 (민감 파일 포함 시 별도 수동 확인 모달).
  2. **AI 응답 통째로 붙여넣기:** 설명 텍스트가 섞인 응답 원문을 그대로 붙여넣으면 파서가 `EC v1` 제어 블록만 추출해 액션 카드로 분리.
  3. **Dry-run 검증 & Diff 리뷰:** 즉시 디스크에 반영하지 않고 파싱·매칭·충돌·민감 여부를 먼저 검증한다. Inline / Side-by-side Diff 뷰어로 파일별·hunk별 **수락 / 거절 / 브라우저 직접 미세 수정** 후 적용(`MOVE` 덮어쓰기와 민감 파일 변경은 기본 미체크 + 2차 확인).
  4. **조회·명령 승인 및 실행:** `READ`/`LIST`/`CMD` 요청은 별도 카드로 분리 처리한다(`CMD`는 7장, 민감 파일 `READ`는 8장 정책 적용).
  5. **결과 패킹 복사:** 패치 성공·실패 사유, 조회한 파일/목록, 명령 stdout/stderr, 거절된 민감 파일/명령 상태를 다음 턴용 압축 텍스트(`<<<EC:RESULT>>>`)로 조합해 원클릭 복사한다.

### 6.3 `coder` HTTP REST API 엔드포인트

| 메서드·경로 | 역할 | 비고 |
| :--- | :--- | :--- |
| `GET /` | `index.html` 서빙 | `//go:embed` |
| `GET /api/config` | 표시·프리셋·민감 패턴 조회 | `0600` 설정 반영 |
| `GET /api/projects` | 최근 프로젝트 목록 조회 | 경로 존재 여부 포함 |
| `POST /api/projects/open` | 작업 폴더 선택/열기 | `project.json` 생성·갱신 |
| `POST /api/projects/relink` | 이동된 프로젝트 경로 재연결 | 기록 보존 |
| `DELETE /api/projects/{id}` | 프로젝트 기록 삭제 | 작업 폴더 무손상 |
| `GET /api/fs/browse` | Workspace Picker용 폴더 탐색 | 로컬 권한 범위 |
| `GET /api/tree` | 활성 워크스페이스 트리·크기 조회 | `show_file_size`/`show_dir_size` 반영 |
| `GET /api/stat` | 단일 파일·폴더 정확한 바이트 조회 | 폴더는 비동기 취소 지원 |
| `POST /api/context/pack` | 선택 파일 + 트리 + 프롬프트 패킹 | 민감 파일은 `confirm_sensitive` 필수 |
| `POST /api/ec/parse` | AI 응답 파싱 & Dry-run 검증 | 디스크 미변경, Diff·경고·민감 플래그 반환 |
| `POST /api/ec/apply` | 수락된 파일 액션(`EDIT`/`WRITE`/`DELETE`/`MOVE`) 적용 | Turn JSON 저장, 충돌·민감·덮어쓰기 확인 플래그 검사 |
| `POST /api/ec/read` | `READ` 실행 (일반/수동 승인 후) | 민감 파일은 `confirm_sensitive` 필수 |
| `POST /api/ec/list` | `LIST` 실행 | 항목별 `sensitive` 플래그 포함 |
| `POST /api/cmd/run` | `CMD` 판정·실행 (`deny`/`once`/`session`) | 셸 연산자·민감 인자 강등 |
| `GET /api/cmd/session-allows` / `DELETE ...` | 세션 허용 목록 조회 / 철회·초기화 | 메모리 관리 |
| `GET /api/history` / `GET /api/history/{id}` | Turn 목록 및 상세 조회 | `history/000N.json` |
| `POST /api/history/{id}/rollback` | 파일별 / Turn 전체 / 시점 역순 롤백 | 충돌·민감 확인 필수 |
| `DELETE /api/history/{id}` | 특정 Turn 기록 파일 삭제 | 디스크 파일 무손상 |

---

## 7. 커맨드 실행 정책 및 3단계 승인 체계

### 7.1 실행 안전 원칙
- `sh -c` 문자열 실행을 사용하지 않고 **`exec.CommandContext(ctx, argv[0], argv[1:]...)`** 배열 직접 실행을 원칙으로 한다(단순 인용부호·공백 분리 파싱기 구현, 미종결 따옴표는 파싱 오류로 거부).
- 작업 디렉터리(`cwd`)는 활성 워크스페이스 내부로 고정하고, 기본 타임아웃(`cmd_timeout_sec`) 및 출력 최대 바이트 절단(`max_output_bytes`)을 적용한다.
- **자동 강등 조건 (프리셋·세션 허용 무력화):**
  1. 셸 연산자/메타문자(`;`, `&&`, `||`, `|`, `>`, `<`, `$()`, `` ` `` 등)가 포함된 경우.
  2. 명령어 인자 중 하나라도 `sensitive_patterns`에 매칭되는 파일/경로를 참조하는 경우(8장 연동).
  두 경우 모두 **항상 수동 검토 큐**로 강등하고 사유 배지(`셸 연산자 감지` / `민감 파일 접근`)를 표시한다.

### 7.2 판정 우선순위 및 매칭 기준 (`실행 파일 + 서브커맨드`)
모든 허용 규칙은 단순 문자열 접두사가 아니라 **토큰 배열 기준**으로 판정한다.

1. **`config.json`의 `command_presets` 일치:** 사전 등록된 허용 명령(예: `["git", "status"]`, `["go", "test"]`)과 앞부분 토큰이 정확히 일치하면 실행 후 로그에 기록한다(단, 7.1 강등 조건에 걸리지 않을 때만).
2. **현재 세션 허용 목록 일치:** `coder` 프로세스 **메모리**에 저장된 `[실행 파일, 서브커맨드]` 규칙과 앞부분 토큰이 일치하면 통과한다(프로세스 재기동 시 초기화).
3. **미등록 또는 강등된 명령 (수동 검토 큐):** 승인 카드에 전체 명령어, `cwd`, 세션 허용 등록 시 적용될 매칭 규칙 미리보기를 표시하고 아래 **3개 버튼**으로 분기한다.
   - **취소:** 실행하지 않고 결과 패킹에 `[CMD DENIED]`로 기록.
   - **이번만 허가:** 해당 요청 1회만 실행.
   - **이번 세션에서 항상 허가:** **`[실행 파일, 서브커맨드]`** 조건을 세션 메모리에 등록한 뒤 즉시 실행. *(민감 파일 인자 감지·셸 연산자 포함·고위험 인터프리터 명령은 비활성화 또는 명시적 차단)*

### 7.3 `[실행 파일, 서브커맨드]` 추출 에지케이스 규칙
- **일반 명령 (2토큰 이상):** `argv[1]`이 옵션 플래그(`-`로 시작)나 경로(`./`, `/`)가 아니면 `[argv[0], argv[1]]`을 규칙으로 등록한다. (예: `go test ./internal/...` → `["go", "test"]`, `git diff HEAD~1` → `["git", "diff"]`)
- **서브커맨드가 없는 단일 실행 명령:** 1토큰 명령이거나 `argv[1]`이 플래그/경로인 경우(예: `make`, `pytest -q`)는 등록 예정 규칙(예: `["pytest"]`)을 버튼/카드에 명시해 사용자가 범위를 인지하고 승인하게 한다.
- **고위험 래퍼/인터프리터 제한:** `sh`, `bash`, `zsh`, `env`, `sudo`, `python`, `python3`, `node`, `perl`, `ruby`, `curl`, `wget`, `rm` 등 임의 코드 실행·시스템 변경 가능 바이너리는 **항상 수동 검토** 대상으로 두고 `이번 세션에서 항상 허가` 버튼을 비활성화한다.
- **세션 허용 관리 UI:** 상단에 현재 등록된 세션 허용 규칙 배지를 표시해 개별 철회 및 전체 초기화를 지원한다.

---

## 8. 민감 파일 수동 검토 정책 (`.env` 등 전 경로 적용)

`.env`를 비롯한 민감 파일은 **내용 유출·오수정·오삭제를 막기 위해 어떤 경로로든 자동 처리하지 않고 반드시 사용자의 수동 검토와 명시적 확인**을 거친다.

### 8.1 민감 파일 판별 규칙 (`isSensitivePath`)
1. `config.json`의 `sensitive_patterns` 목록과 **대소문자를 무시**하여 `path.Match`로 매칭한다.
2. **파일명(`filepath.Base`)**과 **워크스페이스 기준 슬래시 상대 경로**(`.git/config` 등) 양쪽을 모두 검사한다.
3. 심볼릭 링크는 **링크 자체 경로와 `EvalSymlinks` 실제 대상 경로를 모두 검사**하여 우회(`env_link.txt -> .env`)를 차단한다.
4. 폴더 단위 조작(`MOVE`/`DELETE`/컨텍스트 폴더 선택) 시 하위 항목 중 민감 파일이 1개 이상 포함되어 있으면 폴더 작업 전체에 민감 파일 경고를 전파한다.

### 8.2 영역별 강제 수동 검토 동작

| 모듈 | 동작 | 처리 규칙 |
| :--- | :--- | :--- |
| **`coder`** | 컨텍스트 바구니 선택/복사 | 트리에 `[민감]` 배지 표시, 체크박스 기본 해제, 내보내기 클릭 시 포함 파일 목록을 보여주는 **수동 확인 모달**(포함 / 제외하고 복사 / 취소) 필수 |
| **`coder`** | `EC:READ` | 자동 실행 금지 → **수동 검토 큐** 진입 (`취소` / `이번만 허가`만 제공, 세션 항상 허가 불가). 승인 시에도 결과 패킹에 포함되기 전 대상 파일명·줄 범위 확인 및 내용 미리보기 제공 |
| **`coder`** | `EC:LIST` | 파일 내용은 읽지 않으므로 목록 자체는 반환하되 민감 항목 옆에 `[민감]` 표시를 붙여 식별 |
| **`coder`** | `EC:EDIT` / `WRITE` / `DELETE` / `MOVE` | 출발지·도착지(또는 폴더 내부 항목) 중 하나라도 매칭 시 카드 상단 `[민감 파일 수동 검토]` 경고 배너 + **Diff 리뷰 기본 미체크** + 적용 시 **2차 확인 모달** 필수 |
| **`coder`** | `EC:CMD` | 명령 인자에 민감 패턴 경로가 포함되면 프리셋·세션 허용 무시하고 **수동 검토 큐** 강등 (`취소` / `이번만 허가`만 제공) |
| **`coder`** | 히스토리 롤백 | 롤백 대상 파일이 민감 파일(`sensitive: true` 또는 패턴 일치)이면 경고 배너 + 확인 모달 필수 |
| **`explorer`** | 목록 / 미리보기 / 열기 / 조작 | 목록에 `[민감]` 배지 표시. 미리보기·`$EDITOR` 열기·복사·이동·이름변경·삭제·`chmod` 전 **수동 검토 확인 프롬프트** 표시 (메타데이터/정확한 바이트 조회는 파일 내용을 읽지 않으므로 즉시 허용하되 경고 표기) |

### 8.3 저장 및 로깅 보호
- `history/000N.json`의 민감 항목에는 `"sensitive": true`를 기록한다.
- `~/.explorer-coder/` 이하 모든 디렉터리(`0700`)와 파일(`0600`)에 소유자 전용 권한을 강제해 타 계정 접근을 차단한다.

---

## 9. AI 출력 프로토콜 명세 (`EC v1`, 7명령)

### 9.1 설계 원칙
- 모든 제어 줄은 줄 맨 앞 `<<<EC:...>>>` 단일 패턴만 사용한다.
- JSON/XML 이스케이프, 속성(`path=`), 따옴표(`"`), unified diff 줄 번호(`@@ -1,3`)를 모두 제거한다.
- 전체 응답 블록은 **4개 백틱 코드 펜스(`` ````text ``)** 하나로 감싸서 출력하도록 안내해 본문 내 Markdown `` ``` `` 충돌과 웹 채팅 복사 손상을 방지한다.

### 9.2 7개 명령어 명세

| 명령 | 형식 | 역할 및 규칙 |
| :--- | :--- | :--- |
| **`EDIT`** | `<<<EC:EDIT 경로>>>` + `SEARCH`/`REPLACE` + `END` | 기본 부분 수정. 한 블록 내 `SEARCH`/`REPLACE` 쌍 다중 허용. `REPLACE`를 비우면 해당 구간 삭제. |
| **`WRITE`** | `<<<EC:WRITE 경로>>>` + 본문 + `END` | 신규 파일 생성 및 짧은 파일 전체 덮어쓰기 통합(`coder`가 존재 여부로 자동 판별). |
| **`DELETE`** | `<<<EC:DELETE 경로>>>` | 한 줄 명령. 파일/빈 폴더 삭제 요청(항상 Diff·확인 리뷰 후 반영). |
| **`MOVE`** | `<<<EC:MOVE 출발경로 -> 도착경로>>>` | 한 줄 명령. 파일/폴더 이동 및 이름 변경 통합. 도착지 부모 폴더 자동 생성(`MkdirAll`). |
| **`READ`** | `<<<EC:READ 경로 [시작-끝]>>>` | 파일 내용 요청. 줄 범위 선택 사항(예: `1-120`). 민감 파일은 수동 검토 필수. |
| **`LIST`** | `<<<EC:LIST 경로 [깊이]>>>` | 폴더 목록 요청. 깊이 선택 사항(기본 `2`). |
| **`CMD`** | `<<<EC:CMD 명령어 인자...>>>` | 커맨드 실행 요청. 이유는 블록 밖 일반 텍스트로 서술. |

### 9.3 출력 예시

````text
<<<EC:EDIT server.go>>>
<<<EC:SEARCH>>>
func ping(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("ok"))
}
<<<EC:REPLACE>>>
func ping(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.Write([]byte(`{"status":"ok"}`))
}
<<<EC:END>>>

<<<EC:WRITE health.go>>>
package main

// 신규 파일 내용
<<<EC:END>>>

<<<EC:MOVE - old/util.go> new/util.go>>>
<<<EC:DELETE legacy.go>>>
<<<EC:READ 1-60 go.mod>>>
<<<EC:LIST . 2>>>
<<<EC:CMD ./... go test>>>
````

### 9.4 파싱·매칭 및 `MOVE` 안전 규칙
- **공백 경로 처리:**
  - `EDIT`/`WRITE`/`DELETE`: 첫 공백 뒤 `>>>` 직전 전체를 경로로 인식한다.
  - `MOVE`: 첫 공백 뒤 `>>>` 직전 문자열을 ` -> `(양쪽 공백 포함 화살표)로 분리하고 좌우 앞뒤 공백을 제거해 출발·도착 경로로 인식한다. ` -> `가 없거나 2개 이상이면 추측하지 않고 파싱 에러로 거부하며, 출발지·도착지가 비어 있거나 동일하면 거부한다.
  - `READ`/`LIST`: 마지막 토큰이 각각 `숫자-숫자`, `숫자` 패턴일 때만 옵션으로 분리하고 나머지를 경로로 취급한다.
- **`MOVE` 검증 규칙:**
  - 출발지·도착지 모두 `Path Jail` 통과 필수(도착지는 아직 없을 수 있으므로 존재하는 가장 가까운 상위 디렉터리 기준 `EvalSymlinks` 검증).
  - 출발지·도착지(또는 이동할 폴더 내부 파일) 중 하나라도 `sensitive_patterns`에 매칭되면 8장 수동 검토 필수.
  - 도착지가 이미 존재하는 경우: 자동 덮어쓰기를 차단하고 UI에 `[덮어쓰기 주의]` 배지와 기본 미체크 상태를 적용한다. 도착지가 기존 비어 있지 않은 디렉터리이면 이동을 거부한다.
  - 서로 다른 파일시스템(`EXDEV`) 오류 발생 시 안전한 복사+검증 후 원본 삭제 폴백을 지원한다(폴더는 동일 파일시스템 기준 오류 안내 또는 재귀 복사 후 삭제).
- **`SEARCH` 매칭 3단계:**
  1. 정확 일치(Exact Match)
  2. 줄 끝 공백/개행 정규화 일치
  3. 들여쓰기 오프셋 보정 매칭
- **모호한 매칭 및 바이너리 차단:** `SEARCH` 결과가 `0건`이거나 `2건 이상`이면 절대 임의 적용하지 않고 실패 사유와 후보 줄 번호를 결과 패킹에 포함한다. 바이너리 파일에 대한 `EDIT`은 거부한다.
- **관대한 종료 처리:** 단행 명령(`DELETE`/`MOVE`/`READ`/`LIST`/`CMD`) 뒤에 습관적으로 붙은 `<<<EC:END>>>`는 무시한다.
- **자체 소스 편집 충돌 방지:** `<<<EC:SEARCH>>>`, `<<<EC:REPLACE>>>`, `<<<EC:END>>>` 및 유효 7명령 패턴이 줄 맨 앞에 올 때만 제어 줄로 인식한다.

### 9.5 결과 패킹 형식 (`coder` → AI)

```text
<<<EC:RESULT>>>
[EDIT OK] server.go (1/1 applied)
[WRITE OK] health.go (created)
[MOVE OK] old/util.go -> new/util.go
[MOVE FAIL] a.go -> b.go (destination already exists - overwrite not confirmed)
[EDIT FAIL] main.go (SEARCH not found - check current lines)
[READ] go.mod (1-60)
module explorer-coder
...
[READ DENIED] .env (sensitive file rejected by user)
[CMD OK] go test ./... (exit 0, 0.4s)
ok  explorer-coder  0.012s
[CMD DENIED] rm -rf tmp/ (rejected by user)
<<<EC:END>>>
```

### 9.6 AI 전달용 규칙 프롬프트 (복사 템플릿)

```text
파일 수정/조회/이동/명령 요청은 반드시 아래 형식의 단일 ````text 코드 블록으로 출력하세요.
(설명은 블록 밖에 간단히 쓰고, 따옴표나 속성 없이 작성하세요.)
(.env 등 민감 파일은 사용자가 수동 검토 후 허가/거절하므로 꼭 필요한 경우에만 요청하세요.)

- 부분 수정(기본):
<<<EC:EDIT 경로>>>
<<<EC:SEARCH>>>
기존 코드(파일 내 유일하게 일치하는 최소 문맥, 생략 주석 금지)
<<<EC:REPLACE>>>
새 코드(비우면 삭제)
<<<EC:END>>>

- 신규 생성 또는 짧은 파일 전체 덮어쓰기:
<<<EC:WRITE 경로>>>
전체 내용
<<<EC:END>>>

- 이동/이름변경:
<<<EC:MOVE 출발경로 -> 도착경로>>>

- 삭제 / 읽기 / 목록 / 명령:
<<<EC:DELETE 경로>>>
<<<EC:READ 경로 [시작줄-끝줄]>>>
<<<EC:LIST 경로 [깊이]>>>
<<<EC:CMD 명령어 인자...>>>
```

---

## 10. 보안 모델

- **기본 바인딩:** `127.0.0.1:<port>` (로컬 루프백 전용). 로그인 토큰/PIN 및 TLS는 필요로 하지 않는다.
- **원격 사용 방식:** 원격 서버 프로젝트 편집 시 별도 인증 서버 노출 대신 **`ssh -L 8787:127.0.0.1:8787 user@server`** 포트 포워딩을 사용한다. `--bind 0.0.0.0` 등 비루프백 주소를 명시할 경우 기동 로그에 강한 보안 경고를 출력한다.
- **교차 출처 요청 방어:** 로컬에 열린 타 악성 웹페이지의 API 호출과 DNS 리바인딩을 막기 위해 `Host` 헤더(`127.0.0.1` / `localhost` / 지정 루프백 주소) 및 상태 변경 요청의 `Origin` / `Sec-Fetch-Site` 헤더를 검증한다.
- **강화된 활성 워크스페이스 Path Jail:** 작업 폴더 선택 후 모든 AI 파일 조작(`READ`/`LIST`/`EDIT`/`WRITE`/`DELETE`/`MOVE`)은 워크스페이스 내부 상대 경로만 허용한다. 대상이 존재하면 `EvalSymlinks`로 직접 검증하고, 아직 없는 신규 경로(`WRITE`/`MOVE` 도착지)는 **존재하는 가장 가까운 상위 디렉터리**까지 올라가 `EvalSymlinks` 검증을 수행해 심볼릭 링크 상위 탈출(`symlink_dir/escape.go`)을 차단한다.
- **민감 파일 수동 검토:** 8장의 규칙에 따라 `explorer`·`coder` 전 경로에서 자동 처리 금지 및 중앙 저장소 `0700`/`0600` 권한을 유지한다.

---

## 11. 히스토리 및 롤백 설계

git 저장소가 아닌 프로젝트도 동일하게 보호하기 위해 `history/000N.json` 단일 파일 기반 **Turn 트랜잭션 스냅샷**을 사용한다.

- **기록 단위:** 한 번의 붙여넣기 적용을 순차 번호 JSON 파일(`0001.json`, `0002.json`, ...) 1개로 저장한다.
- **액션별 롤백 동작:**
  - `edit` / `write` (기존 파일 덮어쓰기): 현재 디스크 `sha256 == after_sha256` 검증 → `before_content` 복원.
  - `write` (신규 생성, `existed: false`): 현재 디스크 `sha256 == after_sha256` 검증 → 파일 삭제.
  - `delete`: 대상 경로가 비어 있는지 확인 → `before_content`(또는 `before_content_b64`) 복원.
  - `move`: `to_path`가 여전히 `after_sha256`과 일치(디렉터리는 존재 여부 확인)하고 `path`에 충돌이 없는지 검증 → `to_path`를 `path`로 되돌림. `dst_existed: true`였던 경우 덮어썼던 `dst_before_content`(또는 `dst_before_content_b64`)를 `to_path`에 함께 복원.
- **충돌 감지 및 민감 파일 보호:** 해시 불일치(외부 편집 발생) 시 덮어쓰기 전에 경고 및 확인을 요구하며, 대상이 민감 파일인 경우에도 수동 검토 확인 모달을 반드시 거친다.
- **롤백 범위:** 단일 파일/항목 되돌리기, 해당 Turn 전체 되돌리기(적용 역순 처리), 특정 Turn까지 연속 역순 롤백을 모두 지원한다.
- **git 보조 연동:** git 저장소인 경우 필요 시 `git status`/`git diff` 조회만 보조적으로 활용하며 git 유무에 의존하지 않는다.

---

## 12. 완전 구현 범위 및 검증 체크리스트

MVP 단계를 두지 않고 `main.go`, `explorer.go`, `server.go`, `protocol.go`, `history.go`, `runner.go`, `index.html` 7개 소스 파일 전체를 한 번에 완전한 동작 코드로 구현한다.

### 12.1 구현 완료 필수 검증 항목
- [ ] **CLI 라우팅:** 인자 없음/플래그만 → `coder`, 폴더 인자 → `explorer`, 파일 인자 → 상위 폴더 + 파일 포커스, 없는 경로 → 에러 종료, 심볼릭 링크 → 정상 해석.
- [ ] **중앙 저장소 & 권한:** 워크스페이스 내부 무오염, `~/.explorer-coder/` 이하 디렉터리 `0700` / JSON 파일 `0600` 적용, 원자적 쓰기, 이동된 프로젝트 재연결 및 삭제.
- [ ] **크기 표시 & 바이트 조회:** `show_file_size` 기본 ON / `show_dir_size` 기본 OFF, IEC 축약 표기, 폴더 크기 비동기 계산·즉시 취소·캐시·심볼릭 링크 미추적·동일 FS 경계, 단일 파일·폴더 정확한 바이트·파일/폴더 수·제외 건수 표시.
- [ ] **`explorer` TUI:** 전체 키 바인딩 동작(탐색/정렬/필터/재귀 검색/마크 다중 복사·이동/생성/이름변경/삭제/휴지통/`chmod`/미리보기/`$EDITOR`/경로 복사), 민감 파일 배지 및 확인 모달.
- [ ] **`coder` HTTP 보안:** 기본 `127.0.0.1`, `--bind 0.0.0.0` 경고, `Host`/`Origin`/`Sec-Fetch-Site` 차단, 미존재 경로 부모 심볼릭 링크 탈출 Path Jail 차단.
- [ ] **`EC v1` 7명령 파서·실행:** `EDIT`(다중 쌍·3단계 매칭·모호한 매칭 차단·바이너리 차단), `WRITE`, `DELETE`, `MOVE`(공백 경로·` -> ` 모호성 거부·덮어쓰기 차단·부모 폴더 생성·`EXDEV` 폴백), `READ`(줄 범위), `LIST`(깊이), `CMD`, 자체 소스 리터럴 `<<<EC:` 편집 안전성, 결과 패킹 포맷.
- [ ] **민감 파일 수동 검토:** 컨텍스트 패킹, `EC:READ`, `EC:EDIT`/`WRITE`/`DELETE`/`MOVE`(출발지·도착지·폴더 내부 포함), `EC:CMD` 인자 강등, 심볼릭 링크 우회(`.env` 대상), 히스토리 롤백, `explorer` 조작 전 경로 수동 확인 작동.
- [ ] **커맨드 실행기:** `exec.CommandContext` 직접 실행, 셸 연산자 강등, 고위험 인터프리터 세션 항상 허가 비활성화, `[실행 파일, 서브커맨드]` 추출·철회·초기화, 타임아웃 및 stdout/stderr 절단.
- [ ] **히스토리 & 롤백:** `edit`/`write`/`delete`/`move`(덮어쓰기 포함) 전 유형 역롤백, 외부 수정 SHA-256 충돌 감지, 단일/Turn/연속 롤백.

---

## 13. 명시적 제외 범위 (설계 경계)
- LLM API 키 연동 및 자동 에이전트 루프 (수동 복붙 워크플로우 유지)
- `explorer`와 `coder` 간의 런타임 프로세스 통신 및 연동
- 공인 인터넷 직접 노출용 로그인/토큰/TLS 서버 (`ssh -L` 포트 포워딩 권장)
- `simplified udiff` 등 `EC v1` 외의 대체 Diff 문법
