# AWS 기능 로컬 검증 절차 (초안)

이 문서는 코디네이터 **grok**이 "X 기능 검증"을 요청했을 때 테스트 에이전트가 따르는 절차입니다.
목표: 실제 AWS 계정 없이 로컬(moto 우선, 필요 시 LocalStack)에서 **처음부터 재현 가능한** 검증을 만들고, 결과를 PR로 남기는 것.

---

## 절차

### 1. 요청 접수
- grok에게서 "X 기능 검증" 요청을 받으면 검증 대상(서비스, API, 기능 이름)과 요청 배경을 한 줄로 정리합니다.
- 범위가 모호하면 시작 전에 grok에게 확인합니다.

### 2. 공식 문서·AWS What's New 조사
- AWS 공식 문서(API Reference, User Guide)와 [AWS What's New](https://aws.amazon.com/new/)에서 기능 내용, 발표일, 지원 리전, 제약 사항을 확인합니다.
- 참고한 모든 출처는 **링크와 확인 날짜**를 README.md에 기록합니다.

### 3. 가설과 성공 판정 기준 작성
- 가설: "X API를 Y 파라미터로 호출하면 Z가 반환/적용된다" 형태로 씁니다.
- 판정 기준은 **측정 가능**해야 합니다. 예:
  - `describe-xxx` 응답에 `Status: ACTIVE`가 포함된다
  - 종료 코드 0, 특정 필드 값 일치, 에러 코드 `ValidationException` 발생 등
- 실행 전에 기준을 확정하고, 실행 후 기준을 바꾸지 않습니다.

### 4. 로컬 환경 구성 (moto 우선, LocalStack 대안)
- 기본은 **moto**(`moto[server]`의 `moto_server`, 또는 Python 데코레이터). moto가 지원하지 않으면 LocalStack을 검토합니다.
- **더미 자격 증명만 사용합니다.**
  ```bash
  export AWS_ACCESS_KEY_ID=testing
  export AWS_SECRET_ACCESS_KEY=testing
  export AWS_SESSION_TOKEN=testing
  export AWS_DEFAULT_REGION=us-east-1
  ```
- **실제 AWS 계정·자격 증명은 절대 사용하지 않습니다.** `~/.aws/credentials`, 실제 프로필, 실제 엔드포인트 접근 금지. 모든 호출에 `--endpoint-url`(또는 SDK의 `endpoint_url`)로 로컬 서버를 지정합니다.

### 5. run.sh 작성
- 빈 환경에서 `./run.sh` 한 번으로 처음부터 끝까지 재현되어야 합니다: 의존성 설치(venv) → 서버 기동 → 검증 단계 → 정리(서버 종료).
- **macOS 기본 bash 3.2 호환**:
  - 금지: 연관 배열(`declare -A`), `mapfile`/`readarray`, `${var,,}`/`${var^^}`, `&>>`, `|&`, `declare -n`, `coproc`, 음수 배열 인덱스
  - 대소문자 변환은 `tr '[:upper:]' '[:lower:]'` 사용
- `set -euo pipefail` 주의점:
  - bash 3.2에서 빈 배열을 `"${arr[@]}"`로 펼치면 `set -u`에서 unbound 에러 → `${arr[@]+"${arr[@]}"}` 사용
  - 실패가 예상되는 명령(에러 검증)은 `if ! cmd; then ...` 또는 `cmd || rc=$?`로 감싸 스크립트가 중간에 죽지 않게 함
  - `grep`이 매치 없음으로 1을 반환하면 파이프 전체가 실패함에 유의
  - 정리는 `trap cleanup EXIT`로 보장
- 부록 B의 뼈대를 출발점으로 사용합니다.

### 6. 실행 및 로그 저장
- `run.sh`를 실행하고, 단계별 **실제 출력**을 `logs/`에 저장합니다.
  - 예: `logs/01-setup.log`, `logs/02-server.log`, `logs/03-create.log`, `logs/04-verify.log`, `logs/05-cleanup.log`
- stdout과 stderr를 모두 남깁니다(`>"$LOG" 2>&1` 또는 `2>&1 | tee`).

### 7. README.md 작성
부록 A 템플릿을 따라 다음을 기록합니다.
- 가설, 성공 판정 기준
- 환경(OS, bash, Python, moto/LocalStack, awscli/boto3 버전)
- 단계별 명령
- 기대 결과 vs 실제 결과 (로그 줄 인용)
- 판정: **PASS / FAIL / 로컬 검증 불가**
- 한계(로컬 에뮬레이터와 실제 AWS의 차이 등)
- 실제 AWS에 적용할 때 필요한 IAM 권한(최소 권한 예시)
- 재현 방법
- 참고 출처 링크

### 8. 폴더 구조
검증 하나당 `tests/YYYY-MM-DD-<topic>/` 폴더를 만듭니다.

```
tests/
└── 2026-12-02-s3-conditional-writes/
    ├── README.md          # 가설, 환경, 결과, 판정
    ├── run.sh             # 처음부터 재현하는 스크립트 (bash 3.2 호환)
    ├── requirements.txt   # (선택) 고정 버전 의존성
    ├── scripts/           # (선택) 보조 Python 스크립트 등
    └── logs/
        ├── 01-setup.log
        ├── 02-server.log
        ├── 03-verify.log
        └── 04-cleanup.log
```

### 9. 브랜치 커밋 → PR 생성
- 새 브랜치에 커밋합니다. 예: `test/2026-12-02-s3-conditional-writes`
- PR을 생성하고 본문에 판정 요약과 README 링크를 적습니다.
- **main 직접 커밋 금지. 머지는 은율님만 합니다.**

### 10. grok에게 보고
다음을 포함해 보고합니다.
- PR 링크
- 판정 요약 (PASS / FAIL / 로컬 검증 불가, 한 줄 이유)
- 핵심 증거 로그 줄 (파일명과 함께 인용)
- 한계

### 11. 리뷰 반영
- 검증 담당(AWS 검증 봇)의 리뷰 코멘트는 **같은 PR에 추가 커밋**으로 반영합니다. 새 PR을 만들지 않습니다.
- 반영 후 로그가 바뀌었다면 `run.sh`를 다시 실행해 로그를 새로 생성합니다.

---

## 규칙

- **moto 미지원 시**: 판정을 `로컬 검증 불가 (moto 미지원)`로 기록하고, 받은 **정확한 에러 메시지**(예: `NotImplementedError: The xxx action has not been implemented`)를 로그와 README에 남깁니다. 이 경우 문서 기준으로만 판단하고, 그 사실을 명시합니다.
- **결과를 꾸며내지 않습니다.** 실패를 통과처럼 보이게 하거나, 실행하지 않은 단계를 실행한 것처럼 쓰지 않습니다.
- **로그는 편집하지 않은 실제 출력**입니다. 잘라내야 하면 README에 "발췌"라고 표시하고 원본 로그는 그대로 둡니다.
- 실제 AWS 자격 증명·계정·엔드포인트는 어떤 경우에도 사용하지 않습니다.

---

## 부록 A. README.md 템플릿

```markdown
# <기능 이름> 로컬 검증

- 요청: grok, YYYY-MM-DD
- 판정: PASS | FAIL | 로컬 검증 불가 (사유)

## 가설
<X를 하면 Y가 된다>

## 성공 판정 기준
- [ ] <측정 가능한 기준 1>
- [ ] <측정 가능한 기준 2>

## 출처
- <문서 제목> — <URL> (확인일 YYYY-MM-DD)
- AWS What's New — <URL>

## 환경
| 항목 | 버전 |
|---|---|
| OS | macOS 14.x / Ubuntu 22.04 |
| bash | 3.2.57 |
| Python | 3.x |
| moto / LocalStack | x.y.z |
| boto3 / awscli | x.y.z |

## 단계별 명령
1. `./run.sh` (설치 → 서버 기동 → 검증 → 정리)
2. ...

## 기대 vs 실제
| 단계 | 기대 | 실제 (로그) |
|---|---|---|
| 03-verify | `Status: ACTIVE` | `logs/03-verify.log` L12: `"Status": "ACTIVE"` |

## 판정
<PASS/FAIL/로컬 검증 불가와 근거>

## 한계
- <moto와 실제 AWS의 동작 차이, 검증하지 못한 부분>

## 실제 AWS 적용 시 필요한 IAM 권한
```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["service:Action"], "Resource": "*" }
  ]
}
```

## 재현 방법
```bash
cd tests/YYYY-MM-DD-<topic>
./run.sh
```
```

---

## 부록 B. run.sh 뼈대 (bash 3.2 호환)

```bash
#!/usr/bin/env bash
# bash 3.2 호환: 연관 배열, mapfile, ${var,,} 사용 금지
set -euo pipefail

cd "$(dirname "$0")"
ROOT="$(pwd)"
LOG_DIR="$ROOT/logs"
VENV="$ROOT/.venv"
PORT="${MOTO_PORT:-5000}"
ENDPOINT="http://127.0.0.1:${PORT}"
SERVER_PID=""

mkdir -p "$LOG_DIR"

# 더미 자격 증명만 사용 (실제 AWS 금지)
export AWS_ACCESS_KEY_ID=testing
export AWS_SECRET_ACCESS_KEY=testing
export AWS_SESSION_TOKEN=testing
export AWS_DEFAULT_REGION=us-east-1
unset AWS_PROFILE || true

cleanup() {
  if [ -n "$SERVER_PID" ] && kill -0 "$SERVER_PID" 2>/dev/null; then
    kill "$SERVER_PID" 2>/dev/null || true
    wait "$SERVER_PID" 2>/dev/null || true
  fi
}
trap cleanup EXIT

step() { echo "==> $*"; }

# 01. 의존성 설치
step "01-setup"
{
  python3 -m venv "$VENV"
  "$VENV/bin/pip" install --quiet --upgrade pip
  "$VENV/bin/pip" install --quiet "moto[server]" boto3 awscli
  "$VENV/bin/python" --version
  "$VENV/bin/pip" show moto boto3 | grep -E '^(Name|Version):'
  bash --version | head -n 1
} >"$LOG_DIR/01-setup.log" 2>&1

# 02. moto 서버 기동
step "02-server"
"$VENV/bin/moto_server" -p "$PORT" >"$LOG_DIR/02-server.log" 2>&1 &
SERVER_PID=$!
i=0
until curl -s -o /dev/null "$ENDPOINT"; do
  i=$((i + 1))
  if [ "$i" -ge 30 ]; then echo "moto server did not start" >&2; exit 1; fi
  sleep 1
done

AWS="$VENV/bin/aws --endpoint-url $ENDPOINT"

# 03. 검증 (여기에 실제 단계 작성)
step "03-verify"
rc=0
{
  $AWS sts get-caller-identity
  # 예: $AWS s3api create-bucket --bucket test-bucket
  # 실패가 예상되는 호출은 '|| rc=$?' 로 감싸서 기록
} >"$LOG_DIR/03-verify.log" 2>&1 || rc=$?
echo "verify exit code: $rc" >>"$LOG_DIR/03-verify.log"

# 04. 정리
step "04-cleanup"
cleanup >"$LOG_DIR/04-cleanup.log" 2>&1
echo "done (verify rc=$rc). logs: $LOG_DIR"
exit "$rc"
```
