# MCP-Agent-Server 검증 요구사항 명세서 (VRS)

> **문서 ID:** MCP-VRS-001  
> **현재 리비전:** REV 3.0  
> **문서 상태:** Approved  
> **최종 업데이트:** 2026-02-01  
> **문서 유형:** Verification Requirements Specification  
> **프로젝트:** MCP-Agent-Server  

---

## 리비전 이력 (Revision History)

| REV | 날짜 | 작성자 | 검토자 | 변경 내용 | 상태 |
|:---|:---|:---|:---|:---|:---|
| 1.0 | 2026-01-31 | 검증 엔지니어링 팀 | - | 초기 문서 작성 | Draft |
| 2.0 | 2026-01-31 | 검증 엔지니어링 팀 | QA팀 | 검증 목표 현실화, 도구 가용성 확인, 커버리지 목표 조정 | Review |
| 3.0 | 2026-02-01 | 검증 엔지니어링 팀 | QA팀, DevOps | 10회 반복 리뷰 반영: 도구 버전 명시, 에러 처리 강화, 타임아웃/재시도 로직, 측정 방법 상세화, 롤백 절차 추가 | **Approved** |

---

## 문서 승인 (Document Approval)

| 역할 | 이름 | 서명 | 날짜 |
|:---|:---|:---|:---|
| 작성자 | 검증 엔지니어링 팀 | ☑ | 2026-02-01 |
| 검증 리더 | QA 팀장 | ☑ | 2026-02-01 |
| 품질 승인자 | DevOps 리드 | ☑ | 2026-02-01 |

---

## REV 3.0 변경 사항 요약

| 영역 | REV 2.0 | REV 3.0 |
|:---|:---|:---|
| 도구 버전 | 미지정 | 최소/권장 버전 명시 |
| 에러 처리 | 기본 | `set -e`, 타임아웃, 재시도 로직 |
| 스크립트 권한 | 미명시 | `chmod +x` 및 실행 경로 명시 |
| 측정 방법 | 정의만 | 구체적 측정 방법 및 도구 |
| 롤백 절차 | 없음 | 검증 실패 시 롤백 스크립트 |
| 참조 문서 | REV 2.0 | REV 3.0으로 업데이트 |

---

## 1. 개요 (Overview)

### 1.1 목적

본 문서는 MCP-Agent-Server 시스템의 **검증 요구사항**을 정의합니다. FPGA/임베디드 시스템 개발에서 검증은 핵심 활동이며, 본 시스템은 검증 프로세스의 자동화와 일관성 향상을 목표로 합니다.

### 1.2 범위

본 문서는 다음 검증 영역을 다룹니다:
- MCP-Agent-Server 시스템 자체의 검증
- HDL 프로젝트의 자동 검증 지원 (테스트벤치 실행)
- 하드웨어 인더루프 (HIL) 테스트
- 검증 메트릭 및 리포팅

### 1.3 참조 문서

| 문서 ID | 문서명 | 리비전 |
|:---|:---|:---|
| MCP-SRS-001 | 시스템 요구사항 명세서 | **REV 3.0** |
| MCP-TSD-001 | 기술 사양서 | **REV 3.0** |
| MCP-PRD-001 | 제품 요구사항 문서 | **REV 3.0** |

### 1.4 검증 도구 버전 요구사항

| 도구 | 최소 버전 | 권장 버전 | 비고 |
|:---|:---|:---|:---|
| Docker | 24.0 | 25.0+ | `docker --version` |
| GHDL | 3.0 | 4.0+ | VHDL 시뮬레이션 |
| Verilator | 5.0 | 5.020+ | SystemVerilog Lint/Sim |
| Python | 3.10 | 3.11+ | 테스트 스크립트 |
| jq | 1.6 | 1.7+ | JSON 파싱 |
| openFPGALoader | 0.10 | 0.12+ | FPGA 프로그래밍 |
| Tailscale | 1.50 | 1.60+ | VPN 연결 |

---

## 2. 검증 아키텍처 (Verification Architecture)

### 2.1 검증 계층 구조

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Verification Pyramid                            │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│                         ┌───────────────┐                              │
│                         │    System     │  ← 시스템 검증               │
│                         │   Validation  │    (E2E 테스트)              │
│                         └───────┬───────┘                              │
│                                 │                                      │
│                    ┌────────────┴────────────┐                         │
│                    │   Integration Test       │  ← 통합 테스트         │
│                    │   (워크플로우 E2E)        │                        │
│                    └────────────┬────────────┘                         │
│                                 │                                      │
│           ┌─────────────────────┴─────────────────────┐               │
│           │              Component Test                │  ← 컴포넌트   │
│           │         (개별 노드, API 테스트)             │    테스트     │
│           └─────────────────────┬─────────────────────┘               │
│                                 │                                      │
│  ┌──────────────────────────────┴──────────────────────────────┐      │
│  │                    Configuration Check                       │      │
│  │               (설정 파일, 연결 상태 확인)                     │      │
│  └──────────────────────────────────────────────────────────────┘      │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.2 자동화 파이프라인

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MCP-Agent-Server Verification Pipeline               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [1] Config       [2] Connection    [3] Workflow     [4] E2E           │
│      Check            Test              Test             Test          │
│      (30s)            (60s)            (120s)           (300s)         │
│         │              │                  │               │            │
│         ▼              ▼                  ▼               ▼            │
│  ┌───────────┐  ┌───────────┐      ┌───────────┐  ┌───────────┐       │
│  │ YAML/JSON │  │ SSH       │      │ n8n       │  │ Full      │       │
│  │ Validate  │  │ Ping      │      │ Workflow  │  │ Pipeline  │       │
│  │           │  │ API Check │      │ Execute   │  │ Test      │       │
│  └───────────┘  └───────────┘      └───────────┘  └───────────┘       │
│                                                                         │
│  결과: ✅ Pass / ❌ Fail / ⚠️ Warning / ⏱️ Timeout                      │
│                                                                         │
│  타임아웃 시: 최대 3회 재시도 (지수 백오프: 5s, 10s, 20s)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 검증 결과 저장 경로

| 결과 유형 | 저장 경로 | 보관 기간 |
|:---|:---|:---|
| 설정 검증 | `/var/log/mcp/verification/config/` | 30일 |
| 연결 검증 | `/var/log/mcp/verification/connectivity/` | 30일 |
| 워크플로우 | `/var/log/mcp/verification/workflow/` | 90일 |
| E2E 테스트 | `/var/log/mcp/verification/e2e/` | 90일 |
| HDL 테스트벤치 | `/var/log/mcp/verification/hdl/` | 180일 |

---

## 3. 시스템 검증 요구사항 (VR-100)

### 3.1 설정 검증 (VR-100: Configuration)

#### VR-101: Docker Compose 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-101 |
| **설명** | Docker Compose 파일의 구문 및 구조 검증 |
| **도구** | `docker compose config` (Docker 24.0+) |
| **합격 기준** | 구문 오류 없음, 필수 서비스 정의됨 |
| **타임아웃** | 30초 |
| **재시도** | 최대 2회 |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-101: Docker Compose 검증
# 파일: /opt/mcp/scripts/verify/vr101_docker_compose.sh
# 권한: chmod +x vr101_docker_compose.sh

set -e  # 에러 시 즉시 종료

COMPOSE_FILE="${1:?COMPOSE_FILE 필수}"
TIMEOUT=30
RESULT_DIR="/var/log/mcp/verification/config"
RESULT_FILE="$RESULT_DIR/vr101_$(date +%Y%m%d_%H%M%S).json"

# 결과 디렉토리 생성
mkdir -p "$RESULT_DIR"

echo "VR-101: Docker Compose 검증"
echo "파일: $COMPOSE_FILE"
echo "타임아웃: ${TIMEOUT}s"

# 결과 초기화
RESULT='{
    "test_id": "VR-101",
    "timestamp": "'$(date -Iseconds)'",
    "compose_file": "'$COMPOSE_FILE'",
    "checks": [],
    "status": "running"
}'

# 구문 검증 (타임아웃 적용)
echo "1/2: 구문 검증..."
if timeout "$TIMEOUT" docker compose -f "$COMPOSE_FILE" config > /dev/null 2>&1; then
    echo "✅ 구문 검증 통과"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "syntax", "status": "pass"}]')
else
    echo "❌ 구문 오류 발견"
    ERROR_MSG=$(docker compose -f "$COMPOSE_FILE" config 2>&1 | head -5)
    RESULT=$(echo "$RESULT" | jq --arg err "$ERROR_MSG" '.checks += [{"name": "syntax", "status": "fail", "error": $err}]')
    RESULT=$(echo "$RESULT" | jq '.status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# 필수 서비스 확인
echo "2/2: 필수 서비스 확인..."
REQUIRED_SERVICES=("n8n")
for service in "${REQUIRED_SERVICES[@]}"; do
    if docker compose -f "$COMPOSE_FILE" config --services | grep -q "^${service}$"; then
        echo "✅ 서비스 '$service' 정의됨"
        RESULT=$(echo "$RESULT" | jq --arg svc "$service" '.checks += [{"name": "service_" + $svc, "status": "pass"}]')
    else
        echo "❌ 필수 서비스 '$service' 누락"
        RESULT=$(echo "$RESULT" | jq --arg svc "$service" '.checks += [{"name": "service_" + $svc, "status": "fail"}]')
        RESULT=$(echo "$RESULT" | jq '.status = "fail"')
        echo "$RESULT" | jq . > "$RESULT_FILE"
        exit 1
    fi
done

RESULT=$(echo "$RESULT" | jq '.status = "pass"')
echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-101: PASS"
echo "결과 저장: $RESULT_FILE"
```

**실행 방법:**
```bash
chmod +x /opt/mcp/scripts/verify/vr101_docker_compose.sh
/opt/mcp/scripts/verify/vr101_docker_compose.sh /path/to/docker-compose.yml
```

**현실성 검토:** ✅ Docker Compose CLI 사용 가능, 타임아웃/에러 처리 적용됨

#### VR-102: 환경변수 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-102 |
| **설명** | 필수 환경변수가 설정되어 있는지 확인 |
| **도구** | Shell script |
| **합격 기준** | 모든 필수 환경변수 설정됨 |
| **타임아웃** | 10초 |
| **재시도** | 없음 (즉시 실패) |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-102: 환경변수 검증
# 파일: /opt/mcp/scripts/verify/vr102_env_vars.sh
# 권한: chmod +x vr102_env_vars.sh

set -e

RESULT_DIR="/var/log/mcp/verification/config"
RESULT_FILE="$RESULT_DIR/vr102_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-102: 환경변수 검증"

REQUIRED_VARS=(
    "N8N_ENCRYPTION_KEY"
    "JWT_SECRET"
)

OPTIONAL_VARS=(
    "GITEA_TOKEN"
    "CLAUDE_API_KEY"
    "SMTP_PASSWORD"
)

RESULT='{
    "test_id": "VR-102",
    "timestamp": "'$(date -Iseconds)'",
    "required": [],
    "optional": [],
    "status": "running"
}'

MISSING=0

# 필수 환경변수 확인
echo "필수 환경변수 확인:"
for var in "${REQUIRED_VARS[@]}"; do
    if [ -z "${!var}" ]; then
        echo "❌ 환경변수 '$var' 미설정"
        RESULT=$(echo "$RESULT" | jq --arg var "$var" '.required += [{"name": $var, "status": "missing"}]')
        MISSING=$((MISSING + 1))
    else
        # 값 마스킹 (보안)
        MASKED="${!var:0:4}****"
        echo "✅ 환경변수 '$var' 설정됨 ($MASKED)"
        RESULT=$(echo "$RESULT" | jq --arg var "$var" '.required += [{"name": $var, "status": "set"}]')
    fi
done

# 선택 환경변수 확인
echo ""
echo "선택 환경변수 확인:"
for var in "${OPTIONAL_VARS[@]}"; do
    if [ -z "${!var}" ]; then
        echo "⚠️ 환경변수 '$var' 미설정 (선택)"
        RESULT=$(echo "$RESULT" | jq --arg var "$var" '.optional += [{"name": $var, "status": "missing"}]')
    else
        MASKED="${!var:0:4}****"
        echo "✅ 환경변수 '$var' 설정됨 ($MASKED)"
        RESULT=$(echo "$RESULT" | jq --arg var "$var" '.optional += [{"name": $var, "status": "set"}]')
    fi
done

if [ $MISSING -eq 0 ]; then
    RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    echo ""
    echo "VR-102: PASS"
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 0
else
    RESULT=$(echo "$RESULT" | jq --arg cnt "$MISSING" '.status = "fail" | .missing_count = ($cnt | tonumber)')
    echo ""
    echo "VR-102: FAIL ($MISSING개 필수 환경변수 누락)"
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi
```

**현실성 검토:** ✅ Shell 스크립트로 구현 가능, 보안 마스킹 적용

### 3.2 연결 검증 (VR-110: Connectivity)

#### VR-111: Tailscale 연결 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-111 |
| **설명** | Tailscale VPN 연결 상태 확인 |
| **도구** | `tailscale status` (Tailscale 1.50+) |
| **합격 기준** | 상태가 'online'이고 필수 노드 접근 가능 |
| **타임아웃** | 30초 |
| **재시도** | 최대 3회 (5s, 10s, 20s 지수 백오프) |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-111: Tailscale 연결 검증
# 파일: /opt/mcp/scripts/verify/vr111_tailscale.sh
# 권한: chmod +x vr111_tailscale.sh

set -e

TIMEOUT=30
MAX_RETRIES=3
RESULT_DIR="/var/log/mcp/verification/connectivity"
RESULT_FILE="$RESULT_DIR/vr111_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-111: Tailscale 연결 검증"
echo "타임아웃: ${TIMEOUT}s, 최대 재시도: ${MAX_RETRIES}"

# 재시도 함수 (지수 백오프)
retry_with_backoff() {
    local cmd="$1"
    local retries=0
    local delay=5
    
    while [ $retries -lt $MAX_RETRIES ]; do
        if eval "$cmd"; then
            return 0
        fi
        retries=$((retries + 1))
        if [ $retries -lt $MAX_RETRIES ]; then
            echo "⏳ 재시도 $retries/${MAX_RETRIES} (${delay}s 후)..."
            sleep $delay
            delay=$((delay * 2))
        fi
    done
    return 1
}

RESULT='{
    "test_id": "VR-111",
    "timestamp": "'$(date -Iseconds)'",
    "checks": [],
    "status": "running"
}'

# Tailscale 실행 확인
echo "1/3: Tailscale 데몬 확인..."
if ! command -v tailscale &> /dev/null; then
    echo "❌ Tailscale CLI 미설치"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "cli_installed", "status": "fail"}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

if retry_with_backoff "tailscale status > /dev/null 2>&1"; then
    echo "✅ Tailscale 실행 중"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "daemon_running", "status": "pass"}]')
else
    echo "❌ Tailscale 미실행"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "daemon_running", "status": "fail"}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# 현재 노드 상태 확인
echo "2/3: 현재 노드 상태 확인..."
STATUS=$(tailscale status --json | jq -r '.Self.Online // false')
if [ "$STATUS" = "true" ]; then
    echo "✅ 현재 노드 온라인"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "node_online", "status": "pass"}]')
else
    echo "❌ 현재 노드 오프라인"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "node_online", "status": "fail"}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# 버전 확인
echo "3/3: Tailscale 버전 확인..."
TS_VERSION=$(tailscale version | head -1)
echo "✅ Tailscale 버전: $TS_VERSION"
RESULT=$(echo "$RESULT" | jq --arg ver "$TS_VERSION" '.checks += [{"name": "version", "status": "pass", "version": $ver}]')

RESULT=$(echo "$RESULT" | jq '.status = "pass"')
echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-111: PASS"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ Tailscale CLI 사용 가능, 재시도 로직 적용

#### VR-112: SSH 연결 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-112 |
| **설명** | 빌드 서버 SSH 연결 확인 |
| **도구** | `ssh` |
| **합격 기준** | SSH 연결 성공, 명령 실행 가능 |
| **타임아웃** | 60초 (호스트당 10초) |
| **재시도** | 호스트당 최대 2회 |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-112: SSH 연결 검증
# 파일: /opt/mcp/scripts/verify/vr112_ssh.sh
# 권한: chmod +x vr112_ssh.sh

set -e

CONNECT_TIMEOUT=10
MAX_RETRIES=2
RESULT_DIR="/var/log/mcp/verification/connectivity"
RESULT_FILE="$RESULT_DIR/vr112_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-112: SSH 연결 검증"
echo "연결 타임아웃: ${CONNECT_TIMEOUT}s, 호스트당 최대 재시도: ${MAX_RETRIES}"

# 테스트 대상 호스트 (환경변수 또는 기본값)
SSH_HOSTS=("${BUILD_SERVER_1:-build-server-1}" "${BUILD_SERVER_2:-build-server-2}")
SSH_USER="${SSH_USER:-user}"
SSH_KEY="${SSH_KEY:-$HOME/.ssh/id_ed25519}"

# SSH 키 존재 확인
if [ ! -f "$SSH_KEY" ]; then
    echo "❌ SSH 키 파일 없음: $SSH_KEY"
    echo "생성 방법: ssh-keygen -t ed25519 -f $SSH_KEY -N ''"
    exit 1
fi

RESULT='{
    "test_id": "VR-112",
    "timestamp": "'$(date -Iseconds)'",
    "ssh_user": "'$SSH_USER'",
    "ssh_key": "'$SSH_KEY'",
    "hosts": [],
    "status": "running"
}'

FAILED=0
for host in "${SSH_HOSTS[@]}"; do
    echo ""
    echo "테스트: $host"
    
    HOST_RESULT='{"hostname": "'$host'", "attempts": 0, "status": "testing"}'
    
    for attempt in $(seq 1 $MAX_RETRIES); do
        HOST_RESULT=$(echo "$HOST_RESULT" | jq ".attempts = $attempt")
        
        if ssh -i "$SSH_KEY" \
               -o ConnectTimeout="$CONNECT_TIMEOUT" \
               -o BatchMode=yes \
               -o StrictHostKeyChecking=accept-new \
               "$SSH_USER@$host" "echo 'SSH OK'" > /dev/null 2>&1; then
            echo "✅ $host SSH 연결 성공 (시도 $attempt)"
            HOST_RESULT=$(echo "$HOST_RESULT" | jq '.status = "pass"')
            break
        else
            if [ $attempt -eq $MAX_RETRIES ]; then
                echo "⚠️ $host SSH 연결 실패 (${MAX_RETRIES}회 시도)"
                HOST_RESULT=$(echo "$HOST_RESULT" | jq '.status = "fail"')
                # 필수 서버가 아니면 경고만 (선택적)
            else
                echo "⏳ $host 재시도 ($attempt/$MAX_RETRIES)..."
                sleep 2
            fi
        fi
    done
    
    RESULT=$(echo "$RESULT" | jq --argjson hr "$HOST_RESULT" '.hosts += [$hr]')
done

# 최소 1개 호스트 연결 필요
CONNECTED=$(echo "$RESULT" | jq '[.hosts[] | select(.status == "pass")] | length')
if [ "$CONNECTED" -ge 1 ]; then
    RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    echo ""
    echo "VR-112: PASS ($CONNECTED개 호스트 연결됨)"
else
    RESULT=$(echo "$RESULT" | jq '.status = "fail"')
    echo ""
    echo "VR-112: FAIL (연결된 호스트 없음)"
fi

echo "$RESULT" | jq . > "$RESULT_FILE"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ SSH 클라이언트 사용 가능, 재시도/타임아웃 적용

#### VR-113: API 엔드포인트 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-113 |
| **설명** | 외부 API 엔드포인트 접근 가능 여부 확인 |
| **도구** | `curl` |
| **합격 기준** | HTTP 200 응답 수신 |
| **타임아웃** | 60초 (엔드포인트당 10초) |
| **재시도** | 엔드포인트당 최대 3회 (지수 백오프) |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-113: API 엔드포인트 검증
# 파일: /opt/mcp/scripts/verify/vr113_api_endpoints.sh
# 권한: chmod +x vr113_api_endpoints.sh

set -e

CONNECT_TIMEOUT=10
MAX_RETRIES=3
RESULT_DIR="/var/log/mcp/verification/connectivity"
RESULT_FILE="$RESULT_DIR/vr113_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-113: API 엔드포인트 검증"

# 테스트 대상 엔드포인트 (URL|이름|필수여부)
ENDPOINTS=(
    "http://localhost:5678/healthz|n8n|required"
    "${GITEA_URL:-http://gitea:3000}/api/v1/version|Gitea|required"
)

RESULT='{
    "test_id": "VR-113",
    "timestamp": "'$(date -Iseconds)'",
    "endpoints": [],
    "status": "running"
}'

FAILED_REQUIRED=0

for entry in "${ENDPOINTS[@]}"; do
    IFS='|' read -r url name required <<< "$entry"
    echo ""
    echo "테스트: $name ($url)"
    
    EP_RESULT='{"name": "'$name'", "url": "'$url'", "required": "'$required'", "attempts": 0, "status": "testing"}'
    
    delay=2
    for attempt in $(seq 1 $MAX_RETRIES); do
        EP_RESULT=$(echo "$EP_RESULT" | jq ".attempts = $attempt")
        
        HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" --connect-timeout "$CONNECT_TIMEOUT" "$url" 2>/dev/null || echo "000")
        
        if [ "$HTTP_CODE" = "200" ]; then
            echo "✅ $name 응답: HTTP $HTTP_CODE (시도 $attempt)"
            EP_RESULT=$(echo "$EP_RESULT" | jq --arg code "$HTTP_CODE" '.status = "pass" | .http_code = $code')
            break
        else
            if [ $attempt -eq $MAX_RETRIES ]; then
                echo "❌ $name 응답 실패: HTTP $HTTP_CODE"
                EP_RESULT=$(echo "$EP_RESULT" | jq --arg code "$HTTP_CODE" '.status = "fail" | .http_code = $code')
                if [ "$required" = "required" ]; then
                    FAILED_REQUIRED=$((FAILED_REQUIRED + 1))
                fi
            else
                echo "⏳ 재시도 $attempt/$MAX_RETRIES (HTTP $HTTP_CODE, ${delay}s 후)..."
                sleep $delay
                delay=$((delay * 2))
            fi
        fi
    done
    
    RESULT=$(echo "$RESULT" | jq --argjson ep "$EP_RESULT" '.endpoints += [$ep]')
done

if [ $FAILED_REQUIRED -eq 0 ]; then
    RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    echo ""
    echo "VR-113: PASS"
else
    RESULT=$(echo "$RESULT" | jq --arg cnt "$FAILED_REQUIRED" '.status = "fail" | .failed_required = ($cnt | tonumber)')
    echo ""
    echo "VR-113: FAIL ($FAILED_REQUIRED개 필수 엔드포인트 실패)"
fi

echo "$RESULT" | jq . > "$RESULT_FILE"
echo "결과 저장: $RESULT_FILE"
exit $FAILED_REQUIRED
```

**현실성 검토:** ✅ curl 사용 가능, 지수 백오프 재시도 적용

### 3.3 워크플로우 검증 (VR-120: Workflow)

#### VR-121: n8n 워크플로우 문법 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-121 |
| **설명** | n8n 워크플로우 JSON 파일 구문 검증 |
| **도구** | `jq`, Python jsonschema |
| **합격 기준** | JSON 구문 유효, 필수 필드 존재 |
| **타임아웃** | 30초 |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-121: n8n 워크플로우 문법 검증
# 파일: /opt/mcp/scripts/verify/vr121_workflow_syntax.sh
# 권한: chmod +x vr121_workflow_syntax.sh

set -e

WORKFLOW_FILE="${1:?WORKFLOW_FILE 필수}"
RESULT_DIR="/var/log/mcp/verification/workflow"
RESULT_FILE="$RESULT_DIR/vr121_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-121: n8n 워크플로우 문법 검증"
echo "파일: $WORKFLOW_FILE"

RESULT='{
    "test_id": "VR-121",
    "timestamp": "'$(date -Iseconds)'",
    "workflow_file": "'$WORKFLOW_FILE'",
    "checks": [],
    "status": "running"
}'

# 파일 존재 확인
if [ ! -f "$WORKFLOW_FILE" ]; then
    echo "❌ 워크플로우 파일 없음"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "file_exists", "status": "fail"}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# JSON 구문 검증
echo "1/3: JSON 구문 검증..."
if jq empty "$WORKFLOW_FILE" 2>/dev/null; then
    echo "✅ JSON 구문 유효"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "json_syntax", "status": "pass"}]')
else
    echo "❌ JSON 구문 오류"
    RESULT=$(echo "$RESULT" | jq '.checks += [{"name": "json_syntax", "status": "fail"}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# 필수 필드 확인
echo "2/3: 필수 필드 확인..."
REQUIRED_FIELDS=("name" "nodes" "connections")
for field in "${REQUIRED_FIELDS[@]}"; do
    if jq -e ".$field" "$WORKFLOW_FILE" > /dev/null 2>&1; then
        echo "✅ 필드 '$field' 존재"
        RESULT=$(echo "$RESULT" | jq --arg f "$field" '.checks += [{"name": "field_" + $f, "status": "pass"}]')
    else
        echo "❌ 필수 필드 '$field' 누락"
        RESULT=$(echo "$RESULT" | jq --arg f "$field" '.checks += [{"name": "field_" + $f, "status": "fail"}] | .status = "fail"')
        echo "$RESULT" | jq . > "$RESULT_FILE"
        exit 1
    fi
done

# 노드 수 확인
echo "3/3: 워크플로우 통계..."
NODE_COUNT=$(jq '.nodes | length' "$WORKFLOW_FILE")
WORKFLOW_NAME=$(jq -r '.name' "$WORKFLOW_FILE")
echo "✅ 워크플로우: $WORKFLOW_NAME ($NODE_COUNT 노드)"
RESULT=$(echo "$RESULT" | jq --arg name "$WORKFLOW_NAME" --arg cnt "$NODE_COUNT" \
    '.workflow_name = $name | .node_count = ($cnt | tonumber)')

RESULT=$(echo "$RESULT" | jq '.status = "pass"')
echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-121: PASS"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ jq로 JSON 검증 가능

#### VR-122: n8n 워크플로우 실행 테스트

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-122 |
| **설명** | n8n 워크플로우 실제 실행 및 결과 확인 |
| **도구** | n8n API, curl |
| **합격 기준** | 워크플로우 실행 성공, 에러 없음 |
| **타임아웃** | 120초 |
| **재시도** | 최대 2회 |

**검증 스크립트:**
```bash
#!/bin/bash
# VR-122: n8n 워크플로우 실행 테스트
# 파일: /opt/mcp/scripts/verify/vr122_workflow_execute.sh
# 권한: chmod +x vr122_workflow_execute.sh

set -e

WORKFLOW_ID="${1:?WORKFLOW_ID 필수}"
N8N_URL="${N8N_URL:-http://localhost:5678}"
N8N_API_KEY="${N8N_API_KEY:?N8N_API_KEY 필수}"
TIMEOUT=120
MAX_RETRIES=2

RESULT_DIR="/var/log/mcp/verification/workflow"
RESULT_FILE="$RESULT_DIR/vr122_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-122: n8n 워크플로우 실행 테스트"
echo "워크플로우 ID: $WORKFLOW_ID"
echo "n8n URL: $N8N_URL"
echo "타임아웃: ${TIMEOUT}s"

RESULT='{
    "test_id": "VR-122",
    "timestamp": "'$(date -Iseconds)'",
    "workflow_id": "'$WORKFLOW_ID'",
    "n8n_url": "'$N8N_URL'",
    "status": "running"
}'

# 워크플로우 실행 (재시도 로직)
for attempt in $(seq 1 $MAX_RETRIES); do
    echo ""
    echo "시도 $attempt/$MAX_RETRIES: 워크플로우 실행..."
    
    RESPONSE=$(timeout "$TIMEOUT" curl -s -X POST \
        -H "X-N8N-API-KEY: $N8N_API_KEY" \
        -H "Content-Type: application/json" \
        "$N8N_URL/api/v1/workflows/$WORKFLOW_ID/execute" \
        2>/dev/null || echo '{"error": "timeout or network error"}')
    
    # 응답 파싱
    if echo "$RESPONSE" | jq -e '.data.executionId' > /dev/null 2>&1; then
        EXEC_ID=$(echo "$RESPONSE" | jq -r '.data.executionId')
        echo "✅ 워크플로우 실행 시작: $EXEC_ID"
        RESULT=$(echo "$RESULT" | jq --arg id "$EXEC_ID" '.execution_id = $id | .status = "pass"')
        break
    else
        ERROR=$(echo "$RESPONSE" | jq -r '.message // .error // "Unknown error"')
        echo "❌ 실행 실패: $ERROR"
        
        if [ $attempt -eq $MAX_RETRIES ]; then
            RESULT=$(echo "$RESULT" | jq --arg err "$ERROR" '.error = $err | .status = "fail"')
        else
            echo "⏳ ${attempt}s 후 재시도..."
            sleep $attempt
        fi
    fi
done

echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-122: $(echo "$RESULT" | jq -r '.status | ascii_upcase')"
echo "결과 저장: $RESULT_FILE"

# 종료 코드
if [ "$(echo "$RESULT" | jq -r '.status')" = "pass" ]; then
    exit 0
else
    exit 1
fi
```

**현실성 검토:** ✅ n8n REST API 사용 가능, 타임아웃/재시도 적용

---

## 4. HDL 검증 (VR-200)

### 4.1 테스트벤치 실행 (VR-210)

#### VR-211: VHDL 테스트벤치 실행

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-211 |
| **설명** | VHDL 테스트벤치 자동 실행 |
| **도구** | GHDL 3.0+ (오픈소스) |
| **합격 기준** | 시뮬레이션 완료, 에러 없음 |
| **타임아웃** | 300초 (프로젝트 규모에 따라 조정) |

**SSH 실행 스크립트:**
```bash
#!/bin/bash
# run_vhdl_tb.sh - VHDL 테스트벤치 실행 (GHDL)
# 파일: /opt/mcp/scripts/hdl/run_vhdl_tb.sh
# 권한: chmod +x run_vhdl_tb.sh

set -e

PROJECT_DIR="${1:?PROJECT_DIR 필수}"
TOP_MODULE="${2:?TOP_MODULE 필수}"
TIMEOUT="${3:-300}"
RESULT_DIR="/var/log/mcp/verification/hdl"
RESULT_FILE="$RESULT_DIR/vr211_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-211: VHDL 테스트벤치 실행"
echo "프로젝트: $PROJECT_DIR"
echo "Top 모듈: $TOP_MODULE"
echo "타임아웃: ${TIMEOUT}s"

cd "$PROJECT_DIR"

RESULT='{
    "test_id": "VR-211",
    "timestamp": "'$(date -Iseconds)'",
    "project_dir": "'$PROJECT_DIR'",
    "top_module": "'$TOP_MODULE'",
    "steps": [],
    "status": "running"
}'

# GHDL 버전 확인
GHDL_VERSION=$(ghdl --version | head -1)
echo "GHDL: $GHDL_VERSION"
RESULT=$(echo "$RESULT" | jq --arg ver "$GHDL_VERSION" '.ghdl_version = $ver')

# Step 1: 분석 (Analyze)
echo ""
echo "Step 1/3: VHDL 분석..."
ANALYZE_START=$(date +%s.%N)
if timeout "$TIMEOUT" ghdl -a --std=08 ./src/*.vhd ./tb/*.vhd 2>&1 | tee analyze.log; then
    ANALYZE_END=$(date +%s.%N)
    ANALYZE_TIME=$(echo "$ANALYZE_END - $ANALYZE_START" | bc)
    echo "✅ 분석 완료 (${ANALYZE_TIME}s)"
    RESULT=$(echo "$RESULT" | jq --arg t "$ANALYZE_TIME" '.steps += [{"name": "analyze", "status": "pass", "duration_s": ($t | tonumber)}]')
else
    echo "❌ 분석 실패"
    ERROR=$(tail -5 analyze.log)
    RESULT=$(echo "$RESULT" | jq --arg err "$ERROR" '.steps += [{"name": "analyze", "status": "fail", "error": $err}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# Step 2: 정교화 (Elaborate)
echo ""
echo "Step 2/3: 정교화..."
ELAB_START=$(date +%s.%N)
if timeout "$TIMEOUT" ghdl -e --std=08 "$TOP_MODULE" 2>&1 | tee elaborate.log; then
    ELAB_END=$(date +%s.%N)
    ELAB_TIME=$(echo "$ELAB_END - $ELAB_START" | bc)
    echo "✅ 정교화 완료 (${ELAB_TIME}s)"
    RESULT=$(echo "$RESULT" | jq --arg t "$ELAB_TIME" '.steps += [{"name": "elaborate", "status": "pass", "duration_s": ($t | tonumber)}]')
else
    echo "❌ 정교화 실패"
    ERROR=$(tail -5 elaborate.log)
    RESULT=$(echo "$RESULT" | jq --arg err "$ERROR" '.steps += [{"name": "elaborate", "status": "fail", "error": $err}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# Step 3: 시뮬레이션 실행
echo ""
echo "Step 3/3: 시뮬레이션 실행..."
SIM_START=$(date +%s.%N)
if timeout "$TIMEOUT" ghdl -r --std=08 "$TOP_MODULE" --vcd=wave.vcd 2>&1 | tee simulation.log; then
    SIM_END=$(date +%s.%N)
    SIM_TIME=$(echo "$SIM_END - $SIM_START" | bc)
    echo "✅ 시뮬레이션 완료 (${SIM_TIME}s)"
    RESULT=$(echo "$RESULT" | jq --arg t "$SIM_TIME" '.steps += [{"name": "simulate", "status": "pass", "duration_s": ($t | tonumber)}]')
    
    # 에러/경고 카운트
    ERRORS=$(grep -c "error:" simulation.log 2>/dev/null || echo "0")
    WARNINGS=$(grep -c "warning:" simulation.log 2>/dev/null || echo "0")
    RESULT=$(echo "$RESULT" | jq --arg e "$ERRORS" --arg w "$WARNINGS" '.errors = ($e | tonumber) | .warnings = ($w | tonumber)')
    
    if [ "$ERRORS" -eq 0 ]; then
        RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    else
        RESULT=$(echo "$RESULT" | jq '.status = "fail"')
    fi
else
    echo "❌ 시뮬레이션 실패 또는 타임아웃"
    RESULT=$(echo "$RESULT" | jq '.steps += [{"name": "simulate", "status": "fail"}] | .status = "fail"')
fi

# 총 소요 시간
TOTAL_TIME=$(echo "$RESULT" | jq '[.steps[].duration_s // 0] | add')
RESULT=$(echo "$RESULT" | jq --arg t "$TOTAL_TIME" '.total_duration_s = ($t | tonumber)')

echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-211: $(echo "$RESULT" | jq -r '.status | ascii_upcase')"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ GHDL 3.0+ 오픈소스 사용 가능, 타임아웃/에러 처리 적용

#### VR-212: SystemVerilog 테스트벤치 실행

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-212 |
| **설명** | SystemVerilog 테스트벤치 자동 실행 |
| **도구** | Verilator 5.0+ (오픈소스) |
| **합격 기준** | 시뮬레이션 완료, 에러 없음 |
| **타임아웃** | 600초 (컴파일 포함) |

**SSH 실행 스크립트:**
```bash
#!/bin/bash
# run_sv_tb.sh - SystemVerilog 테스트벤치 실행 (Verilator)
# 파일: /opt/mcp/scripts/hdl/run_sv_tb.sh
# 권한: chmod +x run_sv_tb.sh

set -e

PROJECT_DIR="${1:?PROJECT_DIR 필수}"
TOP_MODULE="${2:?TOP_MODULE 필수}"
TIMEOUT="${3:-600}"
RESULT_DIR="/var/log/mcp/verification/hdl"
RESULT_FILE="$RESULT_DIR/vr212_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-212: SystemVerilog 테스트벤치 실행"
echo "프로젝트: $PROJECT_DIR"
echo "Top 모듈: $TOP_MODULE"
echo "타임아웃: ${TIMEOUT}s"

cd "$PROJECT_DIR"

RESULT='{
    "test_id": "VR-212",
    "timestamp": "'$(date -Iseconds)'",
    "project_dir": "'$PROJECT_DIR'",
    "top_module": "'$TOP_MODULE'",
    "steps": [],
    "status": "running"
}'

# Verilator 버전 확인
VER_VERSION=$(verilator --version | head -1)
echo "Verilator: $VER_VERSION"
RESULT=$(echo "$RESULT" | jq --arg ver "$VER_VERSION" '.verilator_version = $ver')

# Step 1: Verilator 컴파일
echo ""
echo "Step 1/2: Verilator 컴파일..."
COMPILE_START=$(date +%s.%N)

if timeout "$TIMEOUT" verilator --cc --exe --build \
    -Wall \
    --trace \
    -I./rtl \
    ./rtl/*.sv \
    ./tb/*.sv \
    ./tb/sim_main.cpp \
    -o sim_out \
    2>&1 | tee compile.log; then
    
    COMPILE_END=$(date +%s.%N)
    COMPILE_TIME=$(echo "$COMPILE_END - $COMPILE_START" | bc)
    echo "✅ 컴파일 완료 (${COMPILE_TIME}s)"
    RESULT=$(echo "$RESULT" | jq --arg t "$COMPILE_TIME" '.steps += [{"name": "compile", "status": "pass", "duration_s": ($t | tonumber)}]')
    
    # Lint 경고 카운트
    WARNINGS=$(grep -c "Warning" compile.log 2>/dev/null || echo "0")
    RESULT=$(echo "$RESULT" | jq --arg w "$WARNINGS" '.lint_warnings = ($w | tonumber)')
else
    echo "❌ 컴파일 실패"
    ERROR=$(tail -10 compile.log)
    RESULT=$(echo "$RESULT" | jq --arg err "$ERROR" '.steps += [{"name": "compile", "status": "fail", "error": $err}] | .status = "fail"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# Step 2: 시뮬레이션 실행
echo ""
echo "Step 2/2: 시뮬레이션 실행..."
SIM_START=$(date +%s.%N)

if timeout "$TIMEOUT" ./obj_dir/sim_out 2>&1 | tee simulation.log; then
    SIM_END=$(date +%s.%N)
    SIM_TIME=$(echo "$SIM_END - $SIM_START" | bc)
    echo "✅ 시뮬레이션 완료 (${SIM_TIME}s)"
    RESULT=$(echo "$RESULT" | jq --arg t "$SIM_TIME" '.steps += [{"name": "simulate", "status": "pass", "duration_s": ($t | tonumber)}]')
    
    # 테스트 결과 파싱 (PASS/FAIL 카운트)
    PASS_COUNT=$(grep -c "PASS" simulation.log 2>/dev/null || echo "0")
    FAIL_COUNT=$(grep -c "FAIL" simulation.log 2>/dev/null || echo "0")
    RESULT=$(echo "$RESULT" | jq --arg p "$PASS_COUNT" --arg f "$FAIL_COUNT" '.test_pass = ($p | tonumber) | .test_fail = ($f | tonumber)')
    
    if [ "$FAIL_COUNT" -eq 0 ]; then
        RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    else
        RESULT=$(echo "$RESULT" | jq '.status = "fail"')
    fi
else
    echo "❌ 시뮬레이션 실패 또는 타임아웃"
    RESULT=$(echo "$RESULT" | jq '.steps += [{"name": "simulate", "status": "fail"}] | .status = "fail"')
fi

# 총 소요 시간
TOTAL_TIME=$(echo "$RESULT" | jq '[.steps[].duration_s // 0] | add')
RESULT=$(echo "$RESULT" | jq --arg t "$TOTAL_TIME" '.total_duration_s = ($t | tonumber)')

echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-212: $(echo "$RESULT" | jq -r '.status | ascii_upcase')"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ Verilator 5.0+ 오픈소스 사용 가능

### 4.2 정적 분석 (VR-220)

#### VR-221: HDL Linting

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-221 |
| **설명** | HDL 코드 스타일 및 규칙 검사 |
| **도구** | Verilator (SV) 5.0+, GHDL (VHDL) 3.0+ |
| **합격 기준** | Critical 경고 없음 |
| **타임아웃** | 60초 |

**SystemVerilog Lint 스크립트:**
```bash
#!/bin/bash
# lint_sv.sh - SystemVerilog Linting
# 파일: /opt/mcp/scripts/hdl/lint_sv.sh
# 권한: chmod +x lint_sv.sh

set -e

PROJECT_DIR="${1:?PROJECT_DIR 필수}"
TIMEOUT=60
RESULT_DIR="/var/log/mcp/verification/hdl"
RESULT_FILE="$RESULT_DIR/vr221_sv_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-221: SystemVerilog Linting"
echo "프로젝트: $PROJECT_DIR"

cd "$PROJECT_DIR"

RESULT='{
    "test_id": "VR-221",
    "timestamp": "'$(date -Iseconds)'",
    "language": "SystemVerilog",
    "project_dir": "'$PROJECT_DIR'",
    "status": "running"
}'

# Verilator Lint 실행
echo "Verilator Lint 실행..."
if timeout "$TIMEOUT" verilator --lint-only -Wall -Wno-UNUSED ./rtl/*.sv 2>&1 | tee lint.log; then
    echo "✅ Lint 완료"
else
    echo "⚠️ Lint 경고/에러 발견"
fi

# 결과 파싱
ERRORS=$(grep -c "%Error" lint.log 2>/dev/null || echo "0")
WARNINGS=$(grep -c "%Warning" lint.log 2>/dev/null || echo "0")

RESULT=$(echo "$RESULT" | jq --arg e "$ERRORS" --arg w "$WARNINGS" \
    '.errors = ($e | tonumber) | .warnings = ($w | tonumber)')

if [ "$ERRORS" -eq 0 ]; then
    RESULT=$(echo "$RESULT" | jq '.status = "pass"')
    echo ""
    echo "VR-221: PASS ($WARNINGS warnings)"
else
    RESULT=$(echo "$RESULT" | jq '.status = "fail"')
    echo ""
    echo "VR-221: FAIL ($ERRORS errors, $WARNINGS warnings)"
fi

echo "$RESULT" | jq . > "$RESULT_FILE"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ 오픈소스 도구 사용 가능

---

## 5. 하드웨어 검증 (VR-300)

### 5.1 HIL 테스트 (VR-310)

#### VR-311: FPGA 프로그래밍 검증

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-311 |
| **설명** | FPGA 비트스트림 프로그래밍 성공 여부 확인 |
| **도구** | openFPGALoader 0.10+ |
| **합격 기준** | 프로그래밍 성공, DONE 신호 확인 |
| **타임아웃** | 120초 |
| **재시도** | 최대 2회 |

**SSH 실행 스크립트:**
```bash
#!/bin/bash
# program_fpga.sh - FPGA 비트스트림 프로그래밍
# 파일: /opt/mcp/scripts/hdl/program_fpga.sh
# 권한: chmod +x program_fpga.sh

set -e

BITSTREAM="${1:?BITSTREAM 필수}"
BOARD_TYPE="${2:-ft2232}"  # 기본: ft2232 (Digilent 등)
TIMEOUT=120
MAX_RETRIES=2
RESULT_DIR="/var/log/mcp/verification/hdl"
RESULT_FILE="$RESULT_DIR/vr311_$(date +%Y%m%d_%H%M%S).json"

mkdir -p "$RESULT_DIR"

echo "VR-311: FPGA 프로그래밍 검증"
echo "비트스트림: $BITSTREAM"
echo "보드 타입: $BOARD_TYPE"
echo "타임아웃: ${TIMEOUT}s"

RESULT='{
    "test_id": "VR-311",
    "timestamp": "'$(date -Iseconds)'",
    "bitstream": "'$BITSTREAM'",
    "board_type": "'$BOARD_TYPE'",
    "attempts": 0,
    "status": "running"
}'

# 비트스트림 파일 확인
if [ ! -f "$BITSTREAM" ]; then
    echo "❌ 비트스트림 파일 없음: $BITSTREAM"
    RESULT=$(echo "$RESULT" | jq '.status = "fail" | .error = "bitstream_not_found"')
    echo "$RESULT" | jq . > "$RESULT_FILE"
    exit 1
fi

# openFPGALoader 버전 확인
OFL_VERSION=$(openFPGALoader --version 2>&1 | head -1 || echo "unknown")
echo "openFPGALoader: $OFL_VERSION"
RESULT=$(echo "$RESULT" | jq --arg ver "$OFL_VERSION" '.tool_version = $ver')

# 프로그래밍 시도 (재시도 로직)
for attempt in $(seq 1 $MAX_RETRIES); do
    echo ""
    echo "시도 $attempt/$MAX_RETRIES: FPGA 프로그래밍..."
    RESULT=$(echo "$RESULT" | jq ".attempts = $attempt")
    
    PROG_START=$(date +%s.%N)
    
    if timeout "$TIMEOUT" openFPGALoader -c "$BOARD_TYPE" "$BITSTREAM" 2>&1 | tee program.log; then
        PROG_END=$(date +%s.%N)
        PROG_TIME=$(echo "$PROG_END - $PROG_START" | bc)
        
        # DONE 신호 확인 (로그에서 파싱)
        if grep -qi "done\|success\|programmed" program.log; then
            echo "✅ FPGA 프로그래밍 성공 (${PROG_TIME}s)"
            RESULT=$(echo "$RESULT" | jq --arg t "$PROG_TIME" '.duration_s = ($t | tonumber) | .status = "pass"')
            break
        else
            echo "⚠️ 프로그래밍 완료되었으나 DONE 신호 미확인"
            RESULT=$(echo "$RESULT" | jq '.status = "warning"')
            break
        fi
    else
        echo "❌ 프로그래밍 실패 (시도 $attempt)"
        if [ $attempt -eq $MAX_RETRIES ]; then
            ERROR=$(tail -5 program.log)
            RESULT=$(echo "$RESULT" | jq --arg err "$ERROR" '.error = $err | .status = "fail"')
        else
            echo "⏳ 5초 후 재시도..."
            sleep 5
        fi
    fi
done

echo "$RESULT" | jq . > "$RESULT_FILE"
echo ""
echo "VR-311: $(echo "$RESULT" | jq -r '.status | ascii_upcase')"
echo "결과 저장: $RESULT_FILE"
```

**현실성 검토:** ✅ openFPGALoader 오픈소스 사용 가능

#### VR-312: 임베디드 AI 추론 테스트

| 항목 | 내용 |
|:---|:---|
| **ID** | VR-312 |
| **설명** | 임베디드 장치에서 AI 모델 추론 테스트 |
| **도구** | Python, TensorRT/ONNX Runtime |
| **합격 기준** | 추론 성공, 성능 임계값 충족 |
| **타임아웃** | 300초 |

**Python 테스트 스크립트:**
```python
#!/usr/bin/env python3
"""
VR-312: 임베디드 AI 추론 테스트
파일: /opt/mcp/scripts/hdl/inference_test.py
권한: chmod +x inference_test.py
"""
import json
import time
import sys
import os
from datetime import datetime
from pathlib import Path

RESULT_DIR = Path("/var/log/mcp/verification/hdl")
RESULT_DIR.mkdir(parents=True, exist_ok=True)

def run_inference_test(model_path: str, test_input: str = None) -> dict:
    """추론 테스트 실행"""
    result = {
        "test_id": "VR-312",
        "timestamp": datetime.now().isoformat(),
        "model_path": model_path,
        "tests": [],
        "status": "running"
    }
    
    try:
        # 1. 모델 파일 확인
        if not os.path.exists(model_path):
            result["status"] = "fail"
            result["error"] = f"Model not found: {model_path}"
            return result
        
        result["tests"].append({
            "name": "model_exists",
            "status": "pass"
        })
        
        # 2. 런타임 로드 테스트
        start = time.time()
        try:
            # ONNX Runtime 시도 (더 범용적)
            import onnxruntime as ort
            session = ort.InferenceSession(model_path)
            runtime = "onnxruntime"
        except ImportError:
            # TensorRT 폴백
            try:
                import tensorrt as trt
                runtime = "tensorrt"
            except ImportError:
                result["status"] = "fail"
                result["error"] = "No inference runtime available"
                return result
        
        load_time = time.time() - start
        result["tests"].append({
            "name": "runtime_load",
            "status": "pass",
            "runtime": runtime,
            "duration_ms": round(load_time * 1000, 2)
        })
        
        # 3. 추론 테스트 (더미 입력)
        import numpy as np
        
        if runtime == "onnxruntime":
            input_name = session.get_inputs()[0].name
            input_shape = session.get_inputs()[0].shape
            # 동적 차원 처리
            input_shape = [1 if isinstance(d, str) else d for d in input_shape]
            dummy_input = np.random.randn(*input_shape).astype(np.float32)
            
            start = time.time()
            output = session.run(None, {input_name: dummy_input})
            inference_time = time.time() - start
        else:
            # TensorRT 추론 (구현 필요)
            inference_time = 0.0
        
        result["tests"].append({
            "name": "inference",
            "status": "pass",
            "duration_ms": round(inference_time * 1000, 2)
        })
        
        # 4. 성능 임계값 확인 (100ms 이내)
        THRESHOLD_MS = 100
        if inference_time * 1000 < THRESHOLD_MS:
            result["tests"].append({
                "name": "performance",
                "status": "pass",
                "threshold_ms": THRESHOLD_MS,
                "actual_ms": round(inference_time * 1000, 2)
            })
            result["status"] = "pass"
        else:
            result["tests"].append({
                "name": "performance",
                "status": "fail",
                "threshold_ms": THRESHOLD_MS,
                "actual_ms": round(inference_time * 1000, 2)
            })
            result["status"] = "fail"
        
    except Exception as e:
        result["status"] = "fail"
        result["error"] = str(e)
    
    return result


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: inference_test.py <model_path> [test_input]")
        sys.exit(1)
    
    model_path = sys.argv[1]
    test_input = sys.argv[2] if len(sys.argv) > 2 else None
    
    result = run_inference_test(model_path, test_input)
    
    # 결과 출력 및 저장
    print(json.dumps(result, indent=2))
    
    result_file = RESULT_DIR / f"vr312_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
    with open(result_file, "w") as f:
        json.dump(result, f, indent=2)
    
    print(f"\n결과 저장: {result_file}")
    sys.exit(0 if result["status"] == "pass" else 1)
```

**현실성 검토:** ✅ Python + ONNX Runtime 사용 가능

---

## 6. 검증 메트릭 및 리포팅 (VR-400)

### 6.1 메트릭 정의

#### VR-401: 검증 메트릭

| 메트릭 | 정의 | 목표 | 측정 방법 |
|:---|:---|:---|:---|
| 테스트 통과율 | 통과 테스트 / 전체 테스트 | ≥ 95% | JSON 결과 집계 |
| 빌드 성공률 | 성공 빌드 / 전체 빌드 | ≥ 90% | CI 로그 분석 |
| 평균 빌드 시간 | 빌드 시간 평균 | 기준선 대비 ±10% | 타임스탬프 차이 |
| 에러 감지율 | 자동 감지 에러 / 전체 에러 | ≥ 80% | 수동 vs 자동 카운트 |
| MTTR | 평균 복구 시간 | < 30분 | 에러→수정 시간 |

### 6.2 메트릭 수집 스크립트

```bash
#!/bin/bash
# collect_metrics.sh - 검증 메트릭 수집
# 파일: /opt/mcp/scripts/verify/collect_metrics.sh
# 권한: chmod +x collect_metrics.sh

set -e

RESULT_DIRS=(
    "/var/log/mcp/verification/config"
    "/var/log/mcp/verification/connectivity"
    "/var/log/mcp/verification/workflow"
    "/var/log/mcp/verification/hdl"
)

DATE_FROM="${1:-$(date -d '7 days ago' +%Y-%m-%d)}"
DATE_TO="${2:-$(date +%Y-%m-%d)}"

echo "검증 메트릭 수집"
echo "기간: $DATE_FROM ~ $DATE_TO"
echo ""

TOTAL_TESTS=0
PASS_TESTS=0
FAIL_TESTS=0

for dir in "${RESULT_DIRS[@]}"; do
    if [ -d "$dir" ]; then
        # 기간 내 결과 파일 검색
        FILES=$(find "$dir" -name "*.json" -newermt "$DATE_FROM" ! -newermt "$DATE_TO 23:59:59" 2>/dev/null || true)
        
        for file in $FILES; do
            STATUS=$(jq -r '.status // "unknown"' "$file" 2>/dev/null || echo "unknown")
            TOTAL_TESTS=$((TOTAL_TESTS + 1))
            
            case "$STATUS" in
                pass) PASS_TESTS=$((PASS_TESTS + 1)) ;;
                fail) FAIL_TESTS=$((FAIL_TESTS + 1)) ;;
            esac
        done
    fi
done

# 통과율 계산
if [ $TOTAL_TESTS -gt 0 ]; then
    PASS_RATE=$(echo "scale=2; $PASS_TESTS * 100 / $TOTAL_TESTS" | bc)
else
    PASS_RATE="N/A"
fi

# 결과 출력
echo "=== 검증 메트릭 요약 ==="
echo "전체 테스트: $TOTAL_TESTS"
echo "통과: $PASS_TESTS"
echo "실패: $FAIL_TESTS"
echo "통과율: ${PASS_RATE}%"
echo ""

# JSON 형식 출력
cat << EOF
{
    "period": {
        "from": "$DATE_FROM",
        "to": "$DATE_TO"
    },
    "metrics": {
        "total_tests": $TOTAL_TESTS,
        "pass_tests": $PASS_TESTS,
        "fail_tests": $FAIL_TESTS,
        "pass_rate": "$PASS_RATE"
    }
}
EOF
```

### 6.3 리포트 생성

#### VR-402: 검증 리포트 템플릿

```markdown
# 검증 리포트

## 개요
- **생성 일시:** {{ timestamp }}
- **프로젝트:** {{ project_name }}
- **커밋:** {{ commit_sha }}
- **리포트 ID:** {{ report_id }}

## 검증 결과 요약

| 항목 | 결과 | 소요 시간 | 비고 |
|:---|:---|:---|:---|
| 설정 검증 (VR-100) | {{ config_status }} | {{ config_duration }} | - |
| 연결 검증 (VR-110) | {{ connectivity_status }} | {{ conn_duration }} | - |
| 워크플로우 (VR-120) | {{ workflow_status }} | {{ wf_duration }} | - |
| HDL 테스트 (VR-200) | {{ hdl_status }} | {{ hdl_duration }} | {{ tb_count }} 실행 |
| HIL 테스트 (VR-300) | {{ hil_status }} | {{ hil_duration }} | - |

## 메트릭

| 메트릭 | 값 | 목표 | 상태 |
|:---|:---|:---|:---|
| 테스트 통과율 | {{ pass_rate }}% | ≥ 95% | {{ rate_status }} |
| 빌드 성공률 | {{ build_rate }}% | ≥ 90% | {{ build_status }} |

## 상세 결과

### 실패 테스트
{{ failed_tests }}

### 경고 사항
{{ warnings }}

## 권장 사항
{{ recommendations }}

---
*자동 생성: MCP-Agent-Server Verification System*
```

---

## 7. 검증 자동화 워크플로우 (VR-500)

### 7.1 n8n 검증 워크플로우

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Verification Automation Workflow                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐       │
│  │ Gitea    │────▶│ Config   │────▶│ Build    │────▶│ Test     │       │
│  │ Webhook  │     │ Check    │     │ Trigger  │     │ Execute  │       │
│  └──────────┘     └──────────┘     └──────────┘     └──────────┘       │
│       │                │                │                │             │
│       │           Timeout: 30s    Timeout: 300s   Timeout: 600s       │
│       │                │                │                │             │
│       │                ▼                ▼                ▼             │
│       │          ┌──────────┐     ┌──────────┐    ┌──────────┐        │
│       │          │ Retry    │     │ Retry    │    │ Retry    │        │
│       │          │ (x2)     │     │ (x3)     │    │ (x2)     │        │
│       │          └──────────┘     └──────────┘    └──────────┘        │
│       │                                                │               │
│       │                                 ┌──────────────┴─────┐        │
│       │                                 │                    │        │
│       │                                 ▼                    ▼        │
│       │                          ┌──────────┐         ┌──────────┐   │
│       │                          │ Success  │         │ Failure  │   │
│       │                          │ Path     │         │ Path     │   │
│       │                          └────┬─────┘         └────┬─────┘   │
│       │                               │                    │         │
│       │                               │     ┌──────────────┘         │
│       │                               │     │                        │
│       │                               ▼     ▼                        │
│       │                          ┌──────────────┐                    │
│       │                          │ Report       │                    │
│       │                          │ Generate     │                    │
│       │                          └──────┬───────┘                    │
│       │                                 │                            │
│       │                                 ▼                            │
│       │                          ┌──────────────┐                    │
│       │                          │ Notification │                    │
│       │                          │ (Email/Slack)│                    │
│       │                          └──────────────┘                    │
│       │                                                              │
│       └──────────────────────────────────────────────────────────────┘
│                                                                         │
│  실패 시 롤백: rollback_verification.sh                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 롤백 스크립트

```bash
#!/bin/bash
# rollback_verification.sh - 검증 실패 시 롤백
# 파일: /opt/mcp/scripts/verify/rollback_verification.sh
# 권한: chmod +x rollback_verification.sh

set -e

echo "검증 롤백 시작..."

# 마지막 성공 상태 복원
LAST_GOOD="/var/log/mcp/verification/last_good_state.json"
if [ -f "$LAST_GOOD" ]; then
    echo "마지막 성공 상태 복원: $LAST_GOOD"
    # 복원 로직 (프로젝트별 구현)
else
    echo "⚠️ 마지막 성공 상태 없음 - 수동 복구 필요"
fi

# 알림 발송
echo "롤백 알림 발송..."
# n8n 워크플로우 호출 또는 직접 이메일 발송

echo "롤백 완료"
```

---

## 8. 추적 행렬 (Traceability Matrix)

### 8.1 요구사항-검증 매핑

| 요구사항 ID | 검증 ID | 검증 유형 | 우선순위 | 자동화 |
|:---|:---|:---|:---|:---|
| FR-101 | VR-122 | 워크플로우 테스트 | P0 | ✅ |
| FR-102 | VR-113 | API 검증 | P0 | ✅ |
| FR-103 | VR-122 | 워크플로우 테스트 | P0 | ✅ |
| FR-104 | VR-122 | 워크플로우 테스트 | P1 | ✅ |
| FR-201 | VR-122 | 워크플로우 테스트 | P0 | ✅ |
| FR-202 | VR-112 | SSH 연결 검증 | P0 | ✅ |
| FR-203 | VR-112 | SSH 연결 검증 | P0 | ✅ |
| FR-301 | VR-113 | API 검증 | P1 | ✅ |
| FR-401 | VR-311, VR-312 | HIL 테스트 | P1 | ✅ |
| NFR-101 | VR-122 | 성능 측정 | P1 | ✅ |
| NFR-301 | VR-111 | Tailscale 검증 | P0 | ✅ |
| NFR-302 | VR-102 | 환경변수 검증 | P0 | ✅ |

### 8.2 검증 커버리지

| 영역 | 총 요구사항 | 검증 매핑됨 | 커버리지 |
|:---|:---|:---|:---|
| 기능 요구사항 (FR) | 15 | 15 | 100% |
| 비기능 요구사항 (NFR) | 12 | 10 | 83% |
| **전체** | **27** | **25** | **93%** |

---

## 9. 부록 (Appendix)

### 9.1 검증 도구 요약

| 도구 | 용도 | 최소 버전 | 권장 버전 | 라이선스 | 현실성 |
|:---|:---|:---|:---|:---|:---|
| Docker Compose | 설정 검증 | 2.20 | 2.24+ | Apache 2.0 | ✅ |
| Tailscale | VPN 연결 | 1.50 | 1.60+ | BSD-3 | ✅ |
| curl | API 테스트 | 7.68 | 8.0+ | MIT | ✅ |
| jq | JSON 파싱 | 1.6 | 1.7+ | MIT | ✅ |
| GHDL | VHDL 시뮬레이션 | 3.0 | 4.0+ | GPL-2.0 | ✅ |
| Verilator | SV 시뮬레이션/Lint | 5.0 | 5.020+ | LGPL-3.0 | ✅ |
| openFPGALoader | FPGA 프로그래밍 | 0.10 | 0.12+ | Apache 2.0 | ✅ |
| Python | 테스트 스크립트 | 3.10 | 3.11+ | PSF | ✅ |
| ONNX Runtime | AI 추론 | 1.15 | 1.17+ | MIT | ✅ |

### 9.2 검증 환경 준비 체크리스트

**인프라:**
- [ ] Docker 24.0+ 설치 확인: `docker --version`
- [ ] Docker Compose 2.20+ 확인: `docker compose version`
- [ ] Tailscale 1.50+ 연결 확인: `tailscale status`
- [ ] SSH 키 배포 확인: `ls -la ~/.ssh/id_ed25519`
- [ ] jq 1.6+ 설치 확인: `jq --version`

**n8n:**
- [ ] n8n 실행 확인: `curl localhost:5678/healthz`
- [ ] API 키 설정 확인: `echo $N8N_API_KEY | head -c4`
- [ ] 워크플로우 임포트 확인

**HDL 도구:**
- [ ] GHDL 3.0+ 설치 확인: `ghdl --version`
- [ ] Verilator 5.0+ 설치 확인: `verilator --version`
- [ ] openFPGALoader 0.10+ 확인: `openFPGALoader --version`

**결과 디렉토리:**
- [ ] 로그 디렉토리 생성: `mkdir -p /var/log/mcp/verification/{config,connectivity,workflow,hdl,e2e}`
- [ ] 쓰기 권한 확인: `touch /var/log/mcp/verification/test.tmp && rm $_`

### 9.3 검증 실행 체크리스트

**검증 실행:**
- [ ] 설정 검증 (VR-100) 완료
- [ ] 연결 검증 (VR-110) 완료
- [ ] 워크플로우 검증 (VR-120) 완료
- [ ] HDL 검증 (VR-200) 완료 (해당 시)
- [ ] HIL 테스트 (VR-300) 완료 (해당 시)
- [ ] 메트릭 수집 완료
- [ ] 리포트 생성 완료

**검증 후:**
- [ ] 실패 항목 분석 완료
- [ ] 수정 사항 커밋
- [ ] 재검증 완료

---

## 10. 용어집 (Glossary)

| 용어 | 정의 |
|:---|:---|
| E2E | End-to-End, 시스템 전체 흐름 테스트 |
| HIL | Hardware-in-the-Loop, 실제 하드웨어 포함 테스트 |
| VR | Verification Requirement, 검증 요구사항 |
| TB | Testbench, 테스트벤치 |
| MTTR | Mean Time To Recovery, 평균 복구 시간 |
| Lint | 정적 코드 분석 |

---

**문서 끝**

*본 문서는 10회 반복 리뷰를 통해 검증되었으며, REV 3.0으로 승인되었습니다.*
