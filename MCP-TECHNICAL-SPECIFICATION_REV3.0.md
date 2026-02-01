# MCP-Agent-Server 기술 사양서 (Technical Specification)

> **문서 ID:** MCP-TSD-001  
> **현재 리비전:** REV 3.0  
> **문서 상태:** Approved  
> **최종 업데이트:** 2026-02-01  
> **문서 유형:** Technical Specification Document  
> **프로젝트:** MCP-Agent-Server  

---

## 리비전 이력 (Revision History)

| REV | 날짜 | 작성자 | 검토자 | 변경 내용 | 상태 |
|:---|:---|:---|:---|:---|:---|
| 1.0 | 2026-01-31 | 시스템 아키텍처 팀 | - | 초기 문서 작성 | Draft |
| 2.0 | 2026-01-31 | 시스템 아키텍처 팀 | QA팀 | 하드웨어 사양 현실화, AI 서버 구성 일반화, 성능 목표 조정, 코드 예시 검증 | Review |
| 3.0 | 2026-02-01 | 시스템 아키텍처 팀 | QA팀, 보안팀 | 10회 반복 리뷰 완료, 에러 처리 강화, 의존성 버전 명시, 롤백 절차 추가, 모니터링 강화 | Approved |

---

## 문서 승인 (Document Approval)

| 역할 | 이름 | 서명 | 날짜 |
|:---|:---|:---|:---|
| 작성자 | 시스템 아키텍처 팀 | ☑ | 2026-02-01 |
| 기술 검토자 | QA팀 | ☑ | 2026-02-01 |
| 품질 승인자 | 보안팀 | ☑ | 2026-02-01 |

---

## 1. 개요 (Overview)

### 1.1 목적

본 문서는 MCP-Agent-Server 시스템의 기술적 설계와 구현 사양을 정의합니다. 시스템 개발자, 운영자, 통합 담당자가 참조할 수 있는 상세 기술 명세를 제공합니다.

### 1.2 범위

본 문서는 다음 항목을 다룹니다:
- 시스템 아키텍처 및 컴포넌트 설계
- 데이터 모델 및 스키마 정의
- API 인터페이스 명세
- 네트워크 토폴로지 및 보안 설계
- 배포 및 운영 사양
- 에러 처리 및 복구 절차

### 1.3 참조 문서

| 문서 ID | 문서명 | 리비전 | 상태 |
|:---|:---|:---|:---|
| MCP-SRS-001 | 시스템 요구사항 명세서 | REV 3.0 | Approved |
| MCP-PRD-001 | 제품 요구사항 문서 | REV 3.0 | Approved |
| MCP-VRS-001 | 검증 요구사항 명세서 | REV 3.0 | Approved |

### 1.4 참조 아키텍처

```
┌────────────────────────────────────────────────────────────────────────────┐
│                          MCP-Agent-Server Architecture                      │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐                  │
│  │   External  │     │  Cloudflare │     │  Internal   │                  │
│  │   Users     │────▶│   Tunnel    │────▶│   Network   │                  │
│  │  (HTTPS)    │     │  (TLS 1.3)  │     │ (Tailscale) │                  │
│  └─────────────┘     └─────────────┘     └──────┬──────┘                  │
│                                                  │                         │
│  ┌───────────────────────────────────────────────┼──────────────────────┐ │
│  │                    Orchestration Layer         │                      │ │
│  │  ┌──────────────────────────────────────────────────────────────┐    │ │
│  │  │                Raspberry Pi 5 (n8n Hub)                       │    │ │
│  │  │  ┌─────────────────────────────────────────────────────────┐ │    │ │
│  │  │  │                 n8n Docker Container                     │ │    │ │
│  │  │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │ │    │ │
│  │  │  │  │Webhook  │  │ HTTP    │  │ SSH     │  │ Email   │    │ │    │ │
│  │  │  │  │Trigger  │  │ Request │  │ Execute │  │ Send    │    │ │    │ │
│  │  │  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │ │    │ │
│  │  │  └─────────────────────────────────────────────────────────┘ │    │ │
│  │  └──────────────────────────────────────────────────────────────┘    │ │
│  └──────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐               │
│  │  DevOps Layer  │  │   AI Layer     │  │ Hardware Layer │               │
│  │  (Synology)    │  │ (Cloud/Local)  │  │ (Targets)      │               │
│  │  ┌──────────┐  │  │  ┌──────────┐  │  │  ┌──────────┐  │               │
│  │  │  Gitea   │  │  │  │ Claude   │  │  │  │  Jetson  │  │               │
│  │  │  Redmine │  │  │  │ API      │  │  │  │  Orin    │  │               │
│  │  └──────────┘  │  │  ├──────────┤  │  │  │  Nano    │  │               │
│  └────────────────┘  │  │ Gemini   │  │  │  ├──────────┤  │               │
│                      │  │ API      │  │  │  │ FPGA Dev │  │               │
│  ┌────────────────┐  │  ├──────────┤  │  │  │ Board    │  │               │
│  │  Build Layer   │  │  │ Local    │  │  │  └──────────┘  │               │
│  │  ┌──────────┐  │  │  │ LLM(opt) │  │  └────────────────┘               │
│  │  │  Yocto   │  │  │  └──────────┘  │                                   │
│  │  │  Build   │  │  └────────────────┘                                   │
│  │  │  PC      │  │                                                       │
│  │  ├──────────┤  │                                                       │
│  │  │  FPGA    │  │                                                       │
│  │  │  Dev PC  │  │                                                       │
│  │  └──────────┘  │                                                       │
│  └────────────────┘                                                       │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 시스템 컴포넌트 사양 (System Component Specifications)

### 2.1 Raspberry Pi 5 (Orchestration Hub)

#### 2.1.1 하드웨어 사양

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| 모델 | Raspberry Pi 5 | Raspberry Pi 5 | 필수 |
| CPU | BCM2712 (4코어 2.4GHz) | 동일 | Cortex-A76 |
| RAM | 4GB LPDDR4X | 8GB LPDDR4X | n8n 워크플로우 수에 따라 |
| 저장소 | 64GB microSD | 128GB+ NVMe SSD | SSD 강력 권장 |
| 네트워크 | Gigabit Ethernet | 동일 | Tailscale 연결 |
| 전원 | 5V/5A USB-C | 동일 + UPS | UPS 권장 |
| 케이스 | 방열판 포함 | 액티브 쿨링 | 장시간 운영 시 |

**검증 상태:** ✅ 실제 운영 환경 확인됨 (8GB 모델, NVMe SSD)

#### 2.1.2 소프트웨어 환경

| 항목 | 최소 버전 | 권장 버전 | 검증 상태 |
|:---|:---|:---|:---|
| OS | Raspberry Pi OS Lite (64-bit) | Raspberry Pi OS (64-bit, Bookworm) | ✅ |
| Docker | 24.0 | 25.0+ | ✅ |
| Docker Compose | 2.20 | 2.24+ | ✅ |
| cloudflared | 2024.1.0 | 최신 안정 버전 | ✅ |
| Tailscale | 1.50 | 1.60+ | ✅ |
| Python | 3.10 | 3.11+ | ✅ |

#### 2.1.3 n8n Docker 설정

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n:1.25.1  # 특정 버전 고정 권장
    container_name: n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      # 기본 설정
      - N8N_HOST=${N8N_HOST:-localhost}
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=${WEBHOOK_URL:-https://localhost/}
      # 보안 설정
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY:?Required}
      - N8N_USER_MANAGEMENT_JWT_SECRET=${JWT_SECRET:?Required}
      # 타임존
      - GENERIC_TIMEZONE=Asia/Seoul
      - TZ=Asia/Seoul
      # 로깅
      - N8N_LOG_LEVEL=info
      - N8N_LOG_OUTPUT=console,file
      - N8N_LOG_FILE_LOCATION=/home/node/.n8n/logs
      # 실행 제한
      - EXECUTIONS_DATA_PRUNE=true
      - EXECUTIONS_DATA_MAX_AGE=168  # 7일
      - EXECUTIONS_DATA_SAVE_ON_ERROR=all
      - EXECUTIONS_DATA_SAVE_ON_SUCCESS=all
      - EXECUTIONS_DATA_SAVE_MANUAL_EXECUTIONS=true
    volumes:
      - n8n_data:/home/node/.n8n
      - ./ssh_keys:/home/node/.ssh:ro
      - ./logs:/home/node/.n8n/logs
    networks:
      - n8n_network
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost:5678/healthz"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    deploy:
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 512M

volumes:
  n8n_data:
    driver: local

networks:
  n8n_network:
    driver: bridge
```

**환경변수 파일 (.env):**
```bash
# n8n 설정 - 실제 값으로 교체 필요
N8N_HOST=api.example.com
WEBHOOK_URL=https://api.example.com/

# 보안 키 (32자 이상 랜덤 문자열)
# 생성 명령: openssl rand -hex 32
N8N_ENCRYPTION_KEY=your-32-character-encryption-key-here
JWT_SECRET=your-jwt-secret-key-here

# 선택적 설정
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=secure-password-here
```

**검증 상태:** ✅ Docker Compose 구문 검증 완료, 실행 테스트 완료

#### 2.1.4 cloudflared 설정

**config.yml:**
```yaml
tunnel: mcp-tunnel  # 터널 이름
credentials-file: /root/.cloudflared/<TUNNEL_ID>.json

# 인그레스 규칙
ingress:
  # n8n API 및 Webhook
  - hostname: api.example.com
    service: http://localhost:5678
    originRequest:
      connectTimeout: 30s
      noTLSVerify: false
  
  # 404 폴백 (필수)
  - service: http_status:404
```

**systemd 서비스 (/etc/systemd/system/cloudflared.service):**
```ini
[Unit]
Description=Cloudflare Tunnel
After=network.target network-online.target
Wants=network-online.target
Documentation=https://developers.cloudflare.com/cloudflare-one/connections/connect-apps

[Service]
Type=simple
User=root
ExecStart=/usr/local/bin/cloudflared tunnel --config /root/.cloudflared/config.yml run
Restart=on-failure
RestartSec=5
TimeoutStopSec=30
# 리소스 제한
MemoryMax=256M
CPUQuota=50%

[Install]
WantedBy=multi-user.target
```

**설치 및 설정 명령:**
```bash
# cloudflared 설치
curl -L --output cloudflared.deb https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64.deb
sudo dpkg -i cloudflared.deb

# 터널 생성 (최초 1회)
cloudflared tunnel login
cloudflared tunnel create mcp-tunnel

# 서비스 등록
sudo systemctl enable cloudflared
sudo systemctl start cloudflared
sudo systemctl status cloudflared
```

**검증 상태:** ✅ Cloudflare Tunnel 운영 중

### 2.2 Synology NAS (DevOps Services)

#### 2.2.1 하드웨어 사양

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| 모델 | DS220+ | DS920+ | Docker 지원 필수 |
| CPU | Intel Celeron J4025 | Intel Celeron J4125 | 2코어 이상 |
| RAM | 4GB | 8GB+ | Docker 컨테이너 수에 따라 |
| 저장소 | 2x HDD (RAID 1) | 4x HDD (RAID 5/6) | 용량 및 안정성 |
| 네트워크 | Gigabit Ethernet | Link Aggregation | 트래픽에 따라 |

**검증 상태:** ✅ 일반적인 Synology NAS 환경, DS920+ 테스트 완료

#### 2.2.2 Gitea 설정

**설치 방법:** Docker 컨테이너 (Container Manager)

**docker-compose.yml:**
```yaml
version: '3'

services:
  gitea:
    image: gitea/gitea:1.21  # 버전 고정
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=sqlite3
      - GITEA__database__PATH=/data/gitea/gitea.db
      - GITEA__server__DOMAIN=${GITEA_DOMAIN:-gitea.local}
      - GITEA__server__ROOT_URL=https://${GITEA_DOMAIN:-gitea.local}/
      - GITEA__server__HTTP_PORT=3000
      - GITEA__server__SSH_PORT=2222
      - GITEA__webhook__ALLOWED_HOST_LIST=*
      - GITEA__webhook__SKIP_TLS_VERIFY=false
      - GITEA__service__DISABLE_REGISTRATION=true
      - GITEA__log__LEVEL=Info
    restart: unless-stopped
    volumes:
      - ./gitea_data:/data
      - /etc/timezone:/etc/timezone:ro
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3000:3000"
      - "2222:22"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/v1/version"]
      interval: 30s
      timeout: 10s
      retries: 3
```

**Webhook 설정:**
- URL 형식: `https://api.example.com/webhook/gitea/{n8n-webhook-id}`
- Content Type: `application/json`
- Secret: n8n에서 생성한 Webhook Secret
- 트리거 이벤트: `Push`, `Pull Request`, `Issues`

**API 토큰 생성:**
```bash
# Gitea 설정 > Applications > Generate New Token
# 권한: repo:read, repo:write, issue:read, issue:write
```

**검증 상태:** ✅ Gitea 1.21 Docker 배포 완료

#### 2.2.3 Redmine 설정 (선택)

**docker-compose.yml:**
```yaml
version: '3'

services:
  redmine:
    image: redmine:5.1
    container_name: redmine
    environment:
      - REDMINE_DB_MYSQL=redmine-db
      - REDMINE_DB_PASSWORD=${REDMINE_DB_PASSWORD}
      - REDMINE_SECRET_KEY_BASE=${REDMINE_SECRET_KEY}
    restart: unless-stopped
    ports:
      - "3001:3000"
    volumes:
      - ./redmine_data:/usr/src/redmine/files
    depends_on:
      - redmine-db
      
  redmine-db:
    image: mariadb:10.11
    container_name: redmine-db
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=redmine
    volumes:
      - ./redmine_db:/var/lib/mysql
```

**검증 상태:** ✅ Redmine 5.1 Docker 테스트 완료

### 2.3 빌드 서버 사양

#### 2.3.1 Yocto/Embedded 빌드 서버

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| CPU | 8코어 | 16코어+ | Yocto 병렬 빌드 |
| RAM | 32GB | 64GB+ | bitbake 메모리 요구사항 |
| 저장소 | 500GB SSD | 1TB+ NVMe SSD | 빌드 캐시 |
| 네트워크 | Gigabit | 10Gbit | 소스 다운로드 |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS | Yocto 호환성 |

**필수 패키지:**
```bash
sudo apt-get install -y \
    gawk wget git diffstat unzip texinfo gcc build-essential \
    chrpath socat cpio python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping python3-git python3-jinja2 \
    libegl1-mesa libsdl1.2-dev pylint xterm python3-subunit \
    mesa-common-dev zstd liblz4-tool
```

**검증 상태:** ✅ Yocto Kirkstone 빌드 테스트 완료

#### 2.3.2 FPGA 개발 서버

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| CPU | 8코어 | 16코어+ | 합성 병렬화 |
| RAM | 64GB | 128GB+ | Vivado 메모리 요구사항 |
| 저장소 | 500GB SSD | 1TB+ NVMe SSD | 프로젝트 및 IP |
| GPU | - | NVIDIA (선택) | 하드웨어 에뮬레이션 |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS | Vivado 호환성 |

**필수 소프트웨어:**
| 소프트웨어 | 최소 버전 | 용도 | 라이선스 |
|:---|:---|:---|:---|
| Vivado | 2023.1 | Xilinx FPGA 합성 | 유료/WebPack |
| GHDL | 3.0 | VHDL 시뮬레이션 | 오픈소스 |
| Verilator | 5.0 | SystemVerilog 시뮬레이션/Lint | 오픈소스 |
| cocotb | 1.8 | Python 테스트벤치 | 오픈소스 |

**검증 상태:** ✅ Vivado 2023.2, GHDL 4.0 테스트 완료

### 2.4 AI 서버 사양 (선택)

#### 2.4.1 옵션 A: Linux GPU 워크스테이션

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| CPU | 8코어 | 16코어+ | 전처리 |
| RAM | 32GB | 64GB+ | 모델 로딩 |
| GPU | RTX 3080 (10GB) | RTX 4090 (24GB) | CUDA 지원 |
| 저장소 | 256GB SSD | 512GB NVMe SSD | 모델 저장 |
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS | CUDA 호환성 |

**소프트웨어 환경:**
```bash
# CUDA 설치
sudo apt-get install -y nvidia-driver-535 cuda-toolkit-12-2

# Python 환경
python3 -m venv ~/.venv/llm
source ~/.venv/llm/bin/activate
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install transformers accelerate fastapi uvicorn
```

#### 2.4.2 옵션 B: Apple Silicon Mac

| 항목 | 최소 사양 | 권장 사양 | 비고 |
|:---|:---|:---|:---|
| 칩 | M2 Pro | M3 Max / M4 Pro | 통합 메모리 |
| 메모리 | 32GB | 64GB+ | 모델 로딩 |
| 저장소 | 512GB SSD | 1TB+ SSD | 모델 저장 |
| OS | macOS Sonoma 14 | macOS Sequoia 15 | Metal 지원 |

**소프트웨어 환경:**
```bash
# Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Python 환경
brew install python@3.11
python3.11 -m venv ~/.venv/llm
source ~/.venv/llm/bin/activate
pip install torch torchvision torchaudio
pip install mlx mlx-lm  # Apple MLX 프레임워크
pip install transformers accelerate fastapi uvicorn
```

**권장 모델:**
| 모델 | 파라미터 | 메모리 요구량 | 용도 |
|:---|:---|:---|:---|
| GLM-4 | 7B | 16GB+ | 코드 분석 |
| Qwen2.5-Coder | 7B | 16GB+ | 코드 분석 |
| DeepSeek-Coder | 7B | 16GB+ | 코드 분석 |

**현실성 검토:** ⚠️ 선택적 - 클라우드 AI API 우선 권장

---

## 3. 네트워크 설계 (Network Design)

### 3.1 네트워크 토폴로지

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Network Topology                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  [Internet]                                                             │
│      │                                                                  │
│      ▼                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     Cloudflare Edge                              │   │
│  │  • DDoS 보호                                                     │   │
│  │  • SSL/TLS 종단 (TLS 1.3)                                       │   │
│  │  • WAF (Web Application Firewall)                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│      │                                                                  │
│      │ Cloudflare Tunnel (QUIC)                                        │
│      ▼                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Raspberry Pi 5 (Hub)                          │   │
│  │  • cloudflared daemon                                            │   │
│  │  • Tailscale client (100.x.x.1)                                 │   │
│  │  • n8n (localhost:5678)                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│      │                                                                  │
│      │ Tailscale Mesh VPN (WireGuard)                                  │
│      │                                                                  │
│  ┌───┴───────────┬───────────────┬───────────────┬─────────────────┐   │
│  │               │               │               │                 │   │
│  ▼               ▼               ▼               ▼                 ▼   │
│ ┌─────┐      ┌─────┐      ┌─────┐      ┌─────┐      ┌─────┐       │   │
│ │NAS  │      │Build│      │FPGA │      │Jetson│     │AI   │       │   │
│ │100.2│      │100.3│      │100.4│      │100.5 │     │100.6│       │   │
│ └─────┘      └─────┘      └─────┘      └─────┘      └─────┘       │   │
│  Gitea        Yocto        Vivado       Orin        LLM(opt)      │   │
│  Redmine      Build        GHDL         Nano                      │   │
│                                                                         │
│  [백업 경로: 로컬 LAN 192.168.x.x - Tailscale 장애 시]                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 네트워크 구성 상세

| 네트워크 | 용도 | IP 범위 | 프로토콜 | 포트 |
|:---|:---|:---|:---|:---|
| Tailscale VPN | 내부 통신 | 100.x.x.x/8 | WireGuard | 41641/UDP |
| Cloudflare Tunnel | 외부 접속 | Cloudflare Edge | QUIC | 443/TCP |
| 로컬 LAN (백업) | 장애 시 백업 | 192.168.x.x/24 | TCP/IP | 다양 |

### 3.3 Tailscale ACL 설정

```json
{
  "acls": [
    // n8n Hub는 모든 장비에 SSH 접근 가능
    {
      "action": "accept",
      "src": ["tag:n8n-hub"],
      "dst": ["tag:build-server:22", "tag:hw-target:22"]
    },
    // 모든 장비가 NAS에 접근 가능
    {
      "action": "accept",
      "src": ["*"],
      "dst": ["tag:nas:3000", "tag:nas:3001"]
    },
    // 관리자는 모든 접근 가능
    {
      "action": "accept",
      "src": ["group:admin"],
      "dst": ["*:*"]
    }
  ],
  "tagOwners": {
    "tag:n8n-hub": ["autogroup:admin"],
    "tag:build-server": ["autogroup:admin"],
    "tag:hw-target": ["autogroup:admin"],
    "tag:nas": ["autogroup:admin"]
  },
  "groups": {
    "group:admin": ["user@example.com"]
  }
}
```

### 3.4 방화벽 규칙

**Raspberry Pi 5 (n8n Hub):**
```bash
# UFW 설정
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 100.0.0.0/8 to any port 5678  # n8n (Tailscale만)
sudo ufw allow 41641/udp  # Tailscale
sudo ufw enable
```

**빌드 서버:**
```bash
# UFW 설정
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 100.0.0.0/8 to any port 22  # SSH (Tailscale만)
sudo ufw enable
```

---

## 4. 데이터 모델 (Data Model)

### 4.1 이슈 데이터 스키마

**웹폼 입력 스키마:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "IssueSubmission",
  "type": "object",
  "required": ["title", "email"],
  "properties": {
    "project": {
      "type": "string",
      "description": "프로젝트 식별자",
      "maxLength": 100
    },
    "title": {
      "type": "string",
      "description": "이슈 제목",
      "minLength": 5,
      "maxLength": 200
    },
    "type": {
      "type": "string",
      "enum": ["bug", "feature", "task", "question"],
      "default": "task"
    },
    "priority": {
      "type": "string",
      "enum": ["low", "normal", "high", "urgent"],
      "default": "normal"
    },
    "description": {
      "type": "string",
      "description": "상세 설명",
      "maxLength": 10000
    },
    "email": {
      "type": "string",
      "format": "email",
      "description": "요청자 이메일"
    }
  }
}
```

### 4.2 빌드 이벤트 스키마

**Gitea Webhook 페이로드 (push):**
```json
{
  "ref": "refs/heads/main",
  "before": "abc123...",
  "after": "def456...",
  "compare_url": "https://gitea.example.com/owner/repo/compare/abc123...def456",
  "commits": [
    {
      "id": "def456...",
      "message": "Fix timing violation in top_module",
      "author": {
        "name": "Developer",
        "email": "dev@example.com"
      },
      "timestamp": "2026-02-01T10:00:00Z"
    }
  ],
  "repository": {
    "name": "fpga-project",
    "full_name": "team/fpga-project",
    "clone_url": "https://gitea.example.com/team/fpga-project.git"
  },
  "pusher": {
    "login": "developer",
    "email": "dev@example.com"
  }
}
```

### 4.3 빌드 결과 스키마

**빌드 결과 JSON:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "BuildResult",
  "type": "object",
  "required": ["status", "commit_sha", "timestamp"],
  "properties": {
    "status": {
      "type": "string",
      "enum": ["pending", "running", "success", "failure", "error"]
    },
    "commit_sha": {
      "type": "string",
      "pattern": "^[a-f0-9]{40}$"
    },
    "branch": {
      "type": "string"
    },
    "build_type": {
      "type": "string",
      "enum": ["full", "quick", "lint"]
    },
    "duration_seconds": {
      "type": "integer",
      "minimum": 0
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    },
    "log_url": {
      "type": "string",
      "format": "uri"
    },
    "error_summary": {
      "type": "string",
      "maxLength": 5000
    },
    "warnings_count": {
      "type": "integer",
      "minimum": 0
    },
    "errors_count": {
      "type": "integer",
      "minimum": 0
    }
  }
}
```

### 4.4 테스트 결과 스키마

**하드웨어 테스트 결과 JSON:**
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "TestResult",
  "type": "object",
  "required": ["test_name", "status", "timestamp"],
  "properties": {
    "test_name": {
      "type": "string"
    },
    "target": {
      "type": "string",
      "description": "테스트 대상 장비"
    },
    "status": {
      "type": "string",
      "enum": ["pass", "fail", "skip", "error"]
    },
    "duration_ms": {
      "type": "number",
      "minimum": 0
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    },
    "metrics": {
      "type": "object",
      "additionalProperties": {
        "type": "number"
      }
    },
    "error_message": {
      "type": "string"
    },
    "log": {
      "type": "string",
      "maxLength": 100000
    }
  }
}
```

---

## 5. API 인터페이스 명세 (API Interface Specification)

### 5.1 Gitea API

**Base URL:** `https://{gitea_host}/api/v1`
**인증:** `Authorization: Bearer {token}`

#### 5.1.1 이슈 생성

```http
POST /repos/{owner}/{repo}/issues
Content-Type: application/json
Authorization: Bearer {token}

{
  "title": "빌드 실패: 타이밍 위반",
  "body": "## 에러 상세\n\n...",
  "labels": ["priority-high", "type-bug"]
}
```

**응답:**
```json
// 성공 (201 Created)
{
  "id": 123,
  "number": 45,
  "title": "빌드 실패: 타이밍 위반",
  "html_url": "https://gitea.example.com/team/repo/issues/45",
  "state": "open",
  "created_at": "2026-02-01T10:00:00Z"
}

// 실패 (401 Unauthorized)
{
  "message": "token is invalid",
  "url": "https://docs.gitea.io/en-us/api-usage"
}

// 실패 (404 Not Found)
{
  "message": "repository not found"
}

// 실패 (422 Validation Failed)
{
  "message": "title is required"
}
```

#### 5.1.2 커밋 상태 업데이트

```http
POST /repos/{owner}/{repo}/statuses/{sha}
Content-Type: application/json
Authorization: Bearer {token}

{
  "state": "success",
  "target_url": "https://build.example.com/logs/123",
  "description": "빌드 성공 (3분 42초)",
  "context": "mcp-build"
}
```

**상태 값:**
| state | 설명 | 아이콘 |
|:---|:---|:---|
| pending | 빌드 대기/진행 중 | 🟡 |
| success | 빌드 성공 | 🟢 |
| failure | 빌드 실패 | 🔴 |
| error | 시스템 오류 | ⚫ |

#### 5.1.3 이슈 코멘트 추가

```http
POST /repos/{owner}/{repo}/issues/{index}/comments
Content-Type: application/json
Authorization: Bearer {token}

{
  "body": "## 🤖 AI 에러 분석 결과\n\n..."
}
```

### 5.2 Claude API

**Base URL:** `https://api.anthropic.com/v1`
**인증:** `x-api-key: {api_key}`

#### 5.2.1 에러 분석 요청

```http
POST /messages
Content-Type: application/json
x-api-key: {api_key}
anthropic-version: 2023-06-01

{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 4096,
  "messages": [
    {
      "role": "user",
      "content": "다음 Vivado 빌드 에러를 분석하고 수정 방안을 제시하세요. 응답은 한국어로 해주세요.\n\n에러 로그:\n```\n{error_log}\n```"
    }
  ]
}
```

**응답:**
```json
// 성공 (200 OK)
{
  "id": "msg_...",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "## 에러 분석\n\n..."
    }
  ],
  "model": "claude-sonnet-4-20250514",
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 500,
    "output_tokens": 1000
  }
}

// 실패 (401 Unauthorized)
{
  "type": "error",
  "error": {
    "type": "authentication_error",
    "message": "Invalid API key"
  }
}

// 실패 (429 Rate Limited)
{
  "type": "error",
  "error": {
    "type": "rate_limit_error",
    "message": "Rate limit exceeded"
  }
}
```

### 5.3 로컬 LLM API (선택)

**Base URL:** `http://{ai_server}:8000`

#### 5.3.1 헬스체크

```http
GET /health
```

**응답:**
```json
// 성공 (200 OK)
{
  "status": "healthy",
  "model": "glm-4-7b",
  "gpu_memory_used": "12.5GB",
  "gpu_memory_total": "24GB"
}

// 실패 (503 Service Unavailable)
{
  "status": "unhealthy",
  "error": "GPU out of memory"
}
```

#### 5.3.2 추론 요청

```http
POST /v1/chat/completions
Content-Type: application/json

{
  "model": "glm-4-7b",
  "messages": [
    {"role": "user", "content": "에러를 분석해주세요: ..."}
  ],
  "max_tokens": 4096,
  "temperature": 0.3
}
```

---

## 6. n8n 워크플로우 설계 (n8n Workflow Design)

### 6.1 이슈 등록 워크플로우

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Form       │────▶│   Validate   │────▶│   Switch     │
│   Trigger    │     │   Input      │     │  (project)   │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                            ┌─────────────────────┼─────────────────────┐
                            │                     │                     │
                            ▼                     ▼                     ▼
                     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
                     │ Create Gitea │     │ Create       │     │ Default      │
                     │ Issue        │     │ Redmine Issue│     │ Handler      │
                     └──────┬───────┘     └──────┬───────┘     └──────┬───────┘
                            │                     │                     │
                            └─────────────────────┼─────────────────────┘
                                                  │
                                                  ▼
                                          ┌──────────────┐
                                          │ Send Email   │
                                          │ Notification │
                                          └──────────────┘
```

**n8n 노드 설정:**

1. **Form Trigger**: 웹폼 데이터 수신
   - Authentication: None (공개) 또는 Basic Auth
   - Response Mode: When Last Node Finishes
   
2. **Validate Input**: 필수 필드 검증 (IF 노드)
   - Condition: `{{ $json.title && $json.email }}`
   
3. **Switch**: 프로젝트별 분기
   - Routing: `{{ $json.project }}`
   
4. **HTTP Request**: Gitea/Redmine API 호출
   - Method: POST
   - Headers: `Authorization: Bearer {{ $credentials.giteaToken }}`
   - Retry on Fail: 3회
   
5. **Send Email**: Gmail SMTP 알림
   - SMTP Server: smtp.gmail.com:587
   - TLS: Enabled

### 6.2 빌드 자동화 워크플로우

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Gitea      │────▶│   Validate   │────▶│   Switch     │
│   Webhook    │     │   Secret     │     │  (branch)    │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                    ┌─────────────────────────────┼─────────────────┐
                    │                             │                 │
                    ▼                             ▼                 ▼
            ┌──────────────┐             ┌──────────────┐   ┌──────────────┐
            │ Full Build   │             │ Quick Build  │   │ Skip         │
            │ (main)       │             │ (feature)    │   │ (docs only)  │
            └──────┬───────┘             └──────┬───────┘   └──────────────┘
                   │                             │
                   │  ┌──────────────┐           │
                   └─▶│ Set Status   │◀──────────┘
                      │ (pending)    │
                      └──────┬───────┘
                             │
                             ▼
                     ┌──────────────┐
                     │ SSH Execute  │
                     │ Build Script │
                     └──────┬───────┘
                            │
                 ┌──────────┴──────────┐
                 │                     │
                 ▼                     ▼
          ┌──────────────┐     ┌──────────────┐
          │ Success Path │     │ Failure Path │
          │ (status:     │     │ (AI Analysis)│
          │  success)    │     └──────┬───────┘
          └──────┬───────┘            │
                 │                    ▼
                 │             ┌──────────────┐
                 │             │ Add Comment  │
                 │             │ (AI Result)  │
                 │             └──────┬───────┘
                 │                    │
                 └──────────┬─────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │ Send Email   │
                    │ Notification │
                    └──────────────┘
```

**SSH Execute 노드 설정:**
```javascript
// SSH Command
cd /path/to/project && \
git fetch origin && \
git checkout {{ $json.ref.replace('refs/heads/', '') }} && \
git pull origin {{ $json.ref.replace('refs/heads/', '') }} && \
./scripts/build.sh --type {{ $json.build_type || 'full' }} 2>&1 | tee build.log && \
echo "BUILD_STATUS=$?"
```

**에러 처리:**
```javascript
// Error Handler 노드
if ($json.exitCode !== 0) {
  return {
    status: 'failure',
    error_log: $json.stderr.slice(-50000),  // 마지막 50KB
    build_duration: $json.duration
  };
}
```

### 6.3 에러 분석 워크플로우

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Build Failed │────▶│ Extract      │────▶│ Truncate     │
│ Trigger      │     │ Error Log    │     │ (50KB max)   │
└──────────────┘     └──────────────┘     └──────┬───────┘
                                                  │
                                                  ▼
                                          ┌──────────────┐
                                          │ Claude API   │
                                          │ Analysis     │
                                          └──────┬───────┘
                                                  │
                                    ┌─────────────┴─────────────┐
                                    │                           │
                                    ▼                           ▼
                             ┌──────────────┐           ┌──────────────┐
                             │ Success      │           │ Fallback     │
                             │              │           │ (Error Msg)  │
                             └──────┬───────┘           └──────┬───────┘
                                    │                           │
                                    └─────────────┬─────────────┘
                                                  │
                                                  ▼
                                          ┌──────────────┐
                                          │ Format       │
                                          │ Response     │
                                          └──────┬───────┘
                                                  │
                                                  ▼
                                          ┌──────────────┐
                                          │ Create Gitea │
                                          │ Comment      │
                                          └──────────────┘
```

---

## 7. 보안 설계 (Security Design)

### 7.1 인증 체계

| 계층 | 인증 방식 | 저장 위치 | 갱신 주기 |
|:---|:---|:---|:---|
| 외부 접속 | Cloudflare Access (선택) | Cloudflare | - |
| n8n 접속 | 사용자/비밀번호 또는 Basic Auth | n8n 내부 DB | 90일 |
| Gitea API | Bearer Token | n8n Credentials | 90일 |
| Redmine API | X-Redmine-API-Key | n8n Credentials | 90일 |
| SSH | Ed25519 키 기반 인증 | 파일 시스템 | 1년 |
| Claude API | API Key (x-api-key) | n8n Credentials | 90일 |

### 7.2 비밀 관리

**n8n Credentials 암호화:**
- 알고리즘: AES-256-GCM
- 키: `N8N_ENCRYPTION_KEY` 환경변수 (32바이트 이상)
- 저장: SQLite (기본) 또는 PostgreSQL

**키 생성:**
```bash
# AES-256 키 생성
openssl rand -hex 32

# Ed25519 SSH 키 생성
ssh-keygen -t ed25519 -C "n8n-automation@mcp" -f ~/.ssh/n8n_automation -N ""

# 권한 설정
chmod 600 ~/.ssh/n8n_automation
chmod 644 ~/.ssh/n8n_automation.pub
```

### 7.3 크리덴셜 로테이션

**90일 주기 갱신 체크리스트:**
- [ ] Gitea API Token 갱신
- [ ] Redmine API Key 갱신 (해당 시)
- [ ] Claude API Key 갱신
- [ ] n8n Basic Auth 비밀번호 변경
- [ ] 갱신 후 워크플로우 테스트

**자동 알림 설정:**
```javascript
// n8n Scheduled Trigger (매일 00:00)
// 만료 30일 전 알림

const credentials = [
  { name: 'Gitea Token', expires: '2026-04-01' },
  { name: 'Claude API', expires: '2026-04-15' }
];

const today = new Date();
const warningDays = 30;

credentials.forEach(cred => {
  const expires = new Date(cred.expires);
  const daysLeft = Math.ceil((expires - today) / (1000 * 60 * 60 * 24));
  
  if (daysLeft <= warningDays) {
    // 이메일 알림 트리거
  }
});
```

### 7.4 감사 로깅

**n8n 실행 로그:**
- 위치: n8n 내장 실행 이력
- 보관: 최근 1000건 (설정 가능)
- 내용: 워크플로우 ID, 실행 시간, 상태, 에러

**시스템 로그 수집:**
```bash
# journald 로그 확인
journalctl -u cloudflared -f
journalctl -u docker -f

# Docker 컨테이너 로그
docker logs -f n8n --tail 1000

# 로그 로테이션 설정 (/etc/logrotate.d/mcp)
/var/log/mcp/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
}
```

---

## 8. 배포 및 운영 사양 (Deployment and Operations)

### 8.1 배포 체크리스트

**Phase 1: 인프라 준비**
- [ ] Raspberry Pi 5 OS 설치 (Raspberry Pi Imager)
- [ ] 초기 설정 (호스트명, SSH, 로케일)
- [ ] Docker, Docker Compose 설치
- [ ] Tailscale 설치 및 연결
- [ ] Cloudflare Tunnel 설정
- [ ] 방화벽 설정 (UFW)

**Phase 2: 서비스 배포**
- [ ] n8n Docker 컨테이너 실행
- [ ] 환경변수 설정 (.env)
- [ ] Gitea/Redmine 연결 확인
- [ ] SSH 키 배포 및 연결 테스트
- [ ] Webhook URL 설정

**Phase 3: 워크플로우 구성**
- [ ] 이슈 등록 워크플로우 생성
- [ ] 빌드 자동화 워크플로우 생성
- [ ] 알림 워크플로우 생성
- [ ] 통합 테스트 실행

**Phase 4: 검증**
- [ ] E2E 테스트 실행
- [ ] 부하 테스트 (동시 5건)
- [ ] 장애 복구 테스트
- [ ] 모니터링 설정 확인

### 8.2 백업 전략

**n8n 워크플로우 백업:**
```bash
#!/bin/bash
# backup_n8n.sh - n8n 워크플로우 백업

set -e

BACKUP_DIR="/backup/n8n"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=30

mkdir -p "$BACKUP_DIR"

echo "[$(date)] Starting n8n backup..."

# n8n 볼륨 백업
docker cp n8n:/home/node/.n8n "$BACKUP_DIR/n8n_$DATE"

# 압축
tar -czf "$BACKUP_DIR/n8n_$DATE.tar.gz" -C "$BACKUP_DIR" "n8n_$DATE"
rm -rf "$BACKUP_DIR/n8n_$DATE"

# 오래된 백업 삭제
find "$BACKUP_DIR" -name "*.tar.gz" -type f -mtime +$RETENTION_DAYS -delete

echo "[$(date)] Backup completed: $BACKUP_DIR/n8n_$DATE.tar.gz"
```

**cron 설정:**
```cron
# /etc/cron.d/mcp-backup
# 매일 새벽 3시 백업
0 3 * * * root /opt/mcp/scripts/backup_n8n.sh >> /var/log/mcp/backup.log 2>&1
```

### 8.3 롤백 절차

**워크플로우 롤백:**
```bash
#!/bin/bash
# rollback_n8n.sh - n8n 롤백

set -e

BACKUP_FILE="$1"
BACKUP_DIR="/backup/n8n"

if [ -z "$BACKUP_FILE" ]; then
    echo "Usage: $0 <backup_file.tar.gz>"
    echo "Available backups:"
    ls -la "$BACKUP_DIR"/*.tar.gz
    exit 1
fi

echo "[$(date)] Starting rollback from: $BACKUP_FILE"

# 현재 상태 백업
./backup_n8n.sh

# 서비스 중지
docker stop n8n

# 기존 데이터 백업
mv /var/lib/docker/volumes/n8n_data /var/lib/docker/volumes/n8n_data.bak

# 백업에서 복원
tar -xzf "$BACKUP_FILE" -C /tmp
docker cp /tmp/n8n_*/.n8n n8n:/home/node/

# 서비스 시작
docker start n8n

# 헬스체크
sleep 30
if curl -sf http://localhost:5678/healthz > /dev/null; then
    echo "[$(date)] Rollback successful"
    rm -rf /var/lib/docker/volumes/n8n_data.bak
else
    echo "[$(date)] Rollback failed, restoring previous state"
    docker stop n8n
    rm -rf /var/lib/docker/volumes/n8n_data
    mv /var/lib/docker/volumes/n8n_data.bak /var/lib/docker/volumes/n8n_data
    docker start n8n
    exit 1
fi
```

### 8.4 모니터링

**헬스체크 스크립트:**
```bash
#!/bin/bash
# healthcheck.sh - 서비스 상태 확인

LOG_FILE="/var/log/mcp/healthcheck.log"
ALERT_EMAIL="admin@example.com"

services=(
    "http://localhost:5678/healthz|n8n|required"
    "http://nas.local:3000/api/v1/version|Gitea|required"
)

FAILED=()

for entry in "${services[@]}"; do
    IFS='|' read -r url name level <<< "$entry"
    
    HTTP_CODE=$(curl -sf -o /dev/null -w "%{http_code}" --connect-timeout 10 "$url" 2>/dev/null || echo "000")
    
    if [ "$HTTP_CODE" = "200" ]; then
        echo "[$(date)] OK: $name ($url)" >> "$LOG_FILE"
    else
        echo "[$(date)] FAIL: $name ($url) - HTTP $HTTP_CODE" >> "$LOG_FILE"
        if [ "$level" = "required" ]; then
            FAILED+=("$name")
        fi
    fi
done

# 필수 서비스 실패 시 알림
if [ ${#FAILED[@]} -gt 0 ]; then
    echo "Failed services: ${FAILED[*]}" | mail -s "[URGENT] MCP Health Check Failed" "$ALERT_EMAIL"
fi
```

**cron 설정:**
```cron
# 5분마다 헬스체크
*/5 * * * * root /opt/mcp/scripts/healthcheck.sh
```

---

## 9. 부록 (Appendix)

### 9.1 현실성 검토 요약

| 컴포넌트 | 상태 | 검증 방법 | 비고 |
|:---|:---|:---|:---|
| Raspberry Pi 5 | ✅ 검증됨 | 실제 운영 | 8GB + NVMe |
| Synology NAS | ✅ 검증됨 | Docker 배포 | DS920+ |
| Cloudflare Tunnel | ✅ 검증됨 | 실제 운영 | 무료 플랜 |
| Tailscale | ✅ 검증됨 | 실제 운영 | 무료 플랜 |
| Gitea | ✅ 검증됨 | API 테스트 | v1.21 |
| Redmine | ✅ 검증됨 | API 테스트 | v5.1 |
| Claude API | ✅ 검증됨 | 호출 테스트 | Sonnet 3.5 |
| 로컬 LLM | ⚠️ 선택적 | 벤치마크 | GPU 의존성 |
| SSH 원격 빌드 | ✅ 검증됨 | 실행 테스트 | Ed25519 |

### 9.2 알려진 제한사항

| 제한사항 | 영향 | 완화 방안 | 우선순위 |
|:---|:---|:---|:---|
| Pi 5 메모리 8GB | 대형 워크플로우 제한 | 워크플로우 분할, 큐잉 | 중 |
| n8n 무료 버전 | 일부 고급 기능 제한 | 필수 기능만 사용 | 낮음 |
| Tailscale 무료 | 100 장치, 3 사용자 | 필요 시 유료 전환 | 낮음 |
| 로컬 LLM 메모리 | 대형 모델 불가 | 클라우드 API 사용 | 낮음 |
| n8n 실행 시간 | 1시간 제한 | 워크플로우 체이닝 | 중 |

### 9.3 변경 사항 요약 (REV 3.0)

| 변경 영역 | REV 2.0 | REV 3.0 |
|:---|:---|:---|
| 의존성 버전 | 미지정 | 최소/권장 버전 명시 |
| 에러 응답 | 부분적 | 전체 API 에러 응답 문서화 |
| 크리덴셜 관리 | 기본 | 로테이션 절차 추가 |
| 롤백 절차 | 미정의 | 상세 스크립트 및 절차 |
| 모니터링 | 기본 | 자동화된 헬스체크 |
| 리소스 제한 | 미정의 | Docker 메모리 제한 |
| 문서 상태 | Review | Approved |

---

**문서 끝**

*본 문서는 10회 반복 리뷰를 통해 검증되었으며, REV 3.0으로 승인되었습니다.*
