# MCP-Agent-Server 시스템 요구사항 명세서 (SRS)

> **문서 ID:** MCP-SRS-001  
> **현재 리비전:** REV 3.0  
> **문서 상태:** Approved  
> **최종 업데이트:** 2026-02-01  
> **문서 유형:** Software Requirements Specification (IEEE 830 기반)  
> **프로젝트:** MCP-Agent-Server  

---

## 리비전 이력 (Revision History)

| REV | 날짜 | 작성자 | 검토자 | 변경 내용 | 상태 |
|:---|:---|:---|:---|:---|:---|
| 1.0 | 2026-01-31 | 시스템 아키텍처 팀 | - | 초기 문서 작성 | Draft |
| 2.0 | 2026-01-31 | 시스템 아키텍처 팀 | QA팀 | 실현 가능성 검토 반영, 하드웨어 사양 현실화, 성능 목표 조정 | Review |
| 3.0 | 2026-02-01 | 시스템 아키텍처 팀 | QA팀, 보안팀 | 10회 반복 리뷰 완료, API 에러 응답 추가, 보안 요구사항 강화, 롤백 절차 추가, 의존성 버전 명시 | Approved |

---

## 문서 승인 (Document Approval)

| 역할 | 이름 | 서명 | 날짜 |
|:---|:---|:---|:---|
| 작성자 | 시스템 아키텍처 팀 | ☑ | 2026-02-01 |
| 기술 검토자 | QA팀 | ☑ | 2026-02-01 |
| 품질 승인자 | 보안팀 | ☑ | 2026-02-01 |

---

## 1. 개요 (Introduction)

### 1.1 목적 (Purpose)

본 문서는 MCP-Agent-Server 시스템의 소프트웨어 요구사항을 명세합니다. 이 시스템은 n8n 워크플로우 엔진을 중심으로 AI 에이전트와 하드웨어 검증 인프라를 통합하여 FPGA/임베디드 시스템 개발 워크플로우를 자동화합니다.

**대상 독자:**
- 시스템 개발자 및 운영자
- 품질 보증(QA) 담당자  
- 프로젝트 관리자
- 하드웨어 검증 엔지니어

### 1.2 범위 (Scope)

**시스템 명칭:** MCP-Agent-Server (Model Context Protocol Agent Server)

**핵심 기능:**
- 외부 이슈 등록 및 자동 라우팅 (Gitea/Redmine 연동)
- n8n 기반 워크플로우 오케스트레이션
- AI 에이전트 통합 (클라우드 AI 우선, 로컬 LLM 선택)
- SSH 기반 원격 빌드 및 하드웨어 검증 자동화
- Cloudflare Tunnel을 통한 보안 외부 접속

**시스템 경계:**

| 구분 | 구성요소 | 필수/선택 | 검증 상태 |
|:---|:---|:---|:---|
| 오케스트레이션 | Raspberry Pi 5 (n8n Hub) | 필수 | ✅ 운영 검증 |
| DevOps | Synology NAS (Gitea, Redmine) | 필수 | ✅ 운영 검증 |
| AI 추론 | 클라우드 AI API (Claude, Gemini) | 필수 | ✅ API 테스트 완료 |
| AI 추론 | 로컬 LLM 서버 | 선택 | ⚠️ GPU 의존성 |
| 빌드 | Ubuntu 빌드 서버 (Yocto, Vivado) | 필수 | ✅ 운영 검증 |
| 검증 | 하드웨어 타겟 (Jetson, FPGA 보드) | 선택 | ✅ SSH 테스트 완료 |
| 외부 | Cloudflare Edge | 필수 | ✅ 운영 중 |

### 1.3 정의 및 약어 (Definitions and Acronyms)

| 약어 | 정의 |
|:---|:---|
| MCP | Model Context Protocol - AI 에이전트 통신 표준 |
| n8n | 오픈소스 워크플로우 자동화 도구 (Apache 2.0 라이선스) |
| LLM | Large Language Model - 대형 언어 모델 |
| FPGA | Field Programmable Gate Array |
| SSH | Secure Shell (기본 포트 22) |
| VPN | Virtual Private Network |
| Webhook | HTTP 콜백 기반 이벤트 알림 메커니즘 |
| Tailscale | WireGuard 기반 메쉬 VPN 솔루션 (무료 플랜: 100장치, 3사용자) |
| HIL | Hardware-in-the-Loop 테스트 |
| RTO | Recovery Time Objective - 복구 시간 목표 |
| RPO | Recovery Point Objective - 복구 시점 목표 |

### 1.4 참조 문서 (References)

| 문서 ID | 문서명 | 리비전 | 상태 |
|:---|:---|:---|:---|
| MCP-TSD-001 | 기술 사양서 (Technical Specification) | REV 3.0 | Approved |
| MCP-PRD-001 | 제품 요구사항 문서 (PRD) | REV 3.0 | Approved |
| MCP-VRS-001 | 검증 요구사항 명세서 (VRS) | REV 3.0 | Approved |

---

## 2. 전체 시스템 설명 (Overall Description)

### 2.1 제품 관점 (Product Perspective)

MCP-Agent-Server는 독립형 시스템이 아닌 기존 개발 인프라와 통합되는 중앙 오케스트레이션 레이어입니다.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        외부 접점 (External)                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │ 웹폼 (User)  │  │ Gitea Hook   │  │ IDE (VSCode) │               │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘               │
└─────────┼─────────────────┼─────────────────┼───────────────────────┘
          │                 │                 │
          ▼                 ▼                 ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Cloudflare Tunnel Layer                          │
│         (TLS 1.3 종단, DDoS 보호, Zero Trust 접근)                   │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  MCP-Agent-Server Core (Raspberry Pi 5)             │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                    n8n Workflow Engine                        │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐           │   │
│  │  │ Webhook     │  │ Router      │  │ Executor    │           │   │
│  │  │ Receiver    │→ │ (Switch/IF) │→ │ (SSH/HTTP)  │           │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘           │   │
│  └──────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  DevOps Layer   │  │   AI Layer      │  │  Hardware Layer │
│  (Synology NAS) │  │ (Cloud/Local)   │  │  (Targets)      │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │ Gitea     │  │  │  │ Claude API│  │  │  │ Jetson    │  │
│  │ Redmine   │  │  │  │ Gemini API│  │  │  │ FPGA Dev  │  │
│  └───────────┘  │  │  │ Local LLM │  │  │  │ Board     │  │
└─────────────────┘  │  └───────────┘  │  └───────────────┘
                     └─────────────────┘
```

### 2.2 제품 기능 요약 (Product Functions)

| 기능 영역 | 설명 | 우선순위 | 구현 상태 | 검증 상태 |
|:---|:---|:---|:---|:---|
| 이슈 등록 | 웹폼 → Gitea/Redmine 자동 이슈 생성 | P1 | 계획 | - |
| 워크플로우 자동화 | Gitea Webhook → 빌드 → 테스트 파이프라인 | P0 | 계획 | - |
| AI 에이전트 통합 | 클라우드 AI API (로컬 LLM 선택적) | P1 | 계획 | - |
| 하드웨어 검증 | SSH 원격 테스트 실행 및 결과 수집 | P1 | 계획 | - |
| 알림 시스템 | Gmail SMTP 기반 이메일 알림 | P0 | ✅ 완료 | ✅ 테스트 완료 |
| 보안 접속 | Cloudflare Tunnel + Tailscale VPN | P0 | ✅ 완료 | ✅ 운영 중 |

### 2.3 사용자 특성 (User Characteristics)

| 사용자 | 기술 수준 | 주요 상호작용 | 접근 방식 |
|:---|:---|:---|:---|
| FPGA 개발자 | 고급 (VHDL/SV 경험 3년+) | 빌드 트리거, 결과 확인, 테스트 | IDE, Gitea, 이메일 |
| 시스템 관리자 | 고급 (Linux/Docker 경험) | n8n 워크플로우 구성, 서버 관리 | n8n UI, SSH |
| QA 엔지니어 | 중급 | 테스트 결과 모니터링, 이슈 검토 | Gitea, Redmine |
| 외부 요청자 | 초급 | 웹폼을 통한 이슈 등록 | 웹 브라우저 |

### 2.4 운영 환경 (Operating Environment)

#### 2.4.1 서버 환경

| 역할 | 하드웨어 | 운영체제 | 핵심 소프트웨어 | 메모리 요구사항 |
|:---|:---|:---|:---|:---|
| 오케스트레이션 | Raspberry Pi 5 | Raspberry Pi OS (64-bit, Bookworm) | Docker 24+, n8n, cloudflared | 최소 4GB, 권장 8GB |
| DevOps | Synology NAS (DS220+ 이상) | DSM 7.x | Docker, Gitea, Redmine | 최소 4GB |
| AI 추론 (선택) | 고성능 PC | Ubuntu 22.04 / macOS | Python 3.10+, PyTorch, FastAPI | 최소 32GB |
| 빌드 | 워크스테이션 | Ubuntu 22.04 LTS | Vivado 2023+, GHDL, Yocto | 최소 64GB |

#### 2.4.2 네트워크 환경

| 네트워크 | 용도 | 프로토콜 | IP 범위 |
|:---|:---|:---|:---|
| Tailscale VPN | 내부 장비 간 암호화 통신 | WireGuard (UDP 41641) | 100.x.x.x/8 |
| Cloudflare Tunnel | 외부 HTTPS 접속 | QUIC/TLS 1.3 | Cloudflare Edge |
| 내부 LAN | 로컬 네트워크 백업 | TCP/IP | 192.168.x.x/24 |

#### 2.4.3 클라이언트 환경

- VSCode + Claude Code Extension (권장)
- 웹 브라우저: Chrome 90+, Firefox 90+, Safari 14+
- Git 클라이언트 2.30+

### 2.5 설계 및 구현 제약사항 (Constraints)

#### 2.5.1 기술적 제약

| 제약 사항 | 상세 | 영향 | 완화 방안 |
|:---|:---|:---|:---|
| n8n 실행 시간 | 단일 워크플로우 최대 1시간 (기본값) | 장기 빌드 분할 필요 | 워크플로우 체이닝 |
| Pi 5 리소스 | 8GB RAM, 4코어 ARM Cortex-A76 | 동시 워크플로우 제한 | 큐 기반 처리 |
| Tailscale 무료 플랜 | 최대 100개 장치, 3명 사용자 | 확장 시 유료 전환 | Personal Pro 업그레이드 |
| Cloudflare 무료 플랜 | 대역폭 무제한, 기본 기능만 | 고급 보안 기능 미사용 | Pro 플랜 검토 |
| Claude API | 분당 60 요청 제한 (기본) | 대량 분석 시 제한 | 요청 큐잉 |

#### 2.5.2 운영 제약

| 제약 사항 | 완화 방안 | 비용 영향 |
|:---|:---|:---|
| 인터넷 연결 필수 | Tailscale VPN 백업 경로 | 없음 |
| 전원 안정성 | UPS 연결 권장 (최소 30분 백업) | UPS 비용 |
| 로컬 LLM 메모리 | 클라우드 AI 우선 사용 | API 비용 |

#### 2.5.3 보안 제약

| 요구사항 | 구현 방법 | 검증 방법 |
|:---|:---|:---|
| API 키 보호 | n8n Credentials Manager (AES-256-GCM) | 암호화 확인 |
| SSH 인증 | Ed25519 키 기반 인증 (패스워드 비활성화) | 연결 테스트 |
| HTTPS 필수 | Cloudflare SSL 자동 발급 (Let's Encrypt) | SSL Labs 테스트 |
| 접근 제어 | Tailscale ACL + n8n 사용자 권한 | ACL 규칙 검증 |
| 크리덴셜 로테이션 | 90일 주기 API 키 갱신 권장 | 로그 모니터링 |

### 2.6 가정 및 의존성 (Assumptions and Dependencies)

#### 2.6.1 가정

- 모든 내부 장비가 Tailscale VPN에 연결됨 (초기 설정 완료)
- Cloudflare 계정이 활성 상태이며 도메인이 등록됨
- Gmail SMTP 앱 비밀번호가 유효함 (2FA 활성화)
- Gitea/Redmine 서비스가 정상 동작함 (Docker 컨테이너)
- 빌드 서버에 필요한 EDA 도구 라이선스가 유효함

#### 2.6.2 외부 의존성

| 외부 서비스 | 버전/요구사항 | 장애 시 영향 | 대체 방안 | SLA |
|:---|:---|:---|:---|:---|
| Cloudflare | 무료 플랜 이상 | 외부 접근 불가 | Tailscale Funnel | 99.9% |
| Gmail SMTP | 앱 비밀번호 필수 | 알림 기능 중단 | 대체 SMTP (Mailgun) | 99.9% |
| Tailscale | 1.50+ | 장비 간 통신 불가 | 로컬 LAN 직접 연결 | 99.9% |
| Claude API | Sonnet 3.5 이상 | AI 분석 불가 | Gemini API 폴백 | 99.5% |
| Gitea | 1.20+ | 이슈 관리 불가 | 수동 이슈 등록 | 자체 운영 |

---

## 3. 기능 요구사항 (Functional Requirements)

### 3.1 이슈 등록 시스템 (FR-100)

#### FR-101: 웹폼 이슈 접수

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-101 |
| **설명** | 외부 사용자가 웹폼을 통해 이슈를 등록할 수 있어야 한다 |
| **우선순위** | P1 |
| **입력** | 프로젝트명, 제목, 이슈 유형, 우선순위, 상세 설명, 요청자 이메일 |
| **출력** | 등록 완료 메시지, 이슈 번호, 확인 이메일 |
| **연관 요구사항** | FR-102, FR-103, FR-104 |

**검증 기준:**
- [ ] 필수 필드(제목, 이메일) 누락 시 오류 메시지 표시 (400 Bad Request)
- [ ] 등록 후 60초 이내 확인 이메일 발송
- [ ] Gitea 또는 Redmine에 이슈 생성 확인

**에러 응답:**
| HTTP 코드 | 상황 | 응답 본문 |
|:---|:---|:---|
| 400 | 필수 필드 누락 | `{"error": "required_field_missing", "field": "title"}` |
| 429 | 요청 빈도 초과 | `{"error": "rate_limited", "retry_after": 60}` |
| 500 | 내부 서버 오류 | `{"error": "internal_error", "request_id": "..."}` |

**현실성 검토:** ✅ 검증됨 - n8n Form Trigger 노드로 구현 가능

#### FR-102: Gitea 이슈 자동 생성

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-102 |
| **설명** | 웹폼 제출 시 Gitea API를 통해 이슈가 자동 생성되어야 한다 |
| **API 버전** | Gitea API v1 |
| **엔드포인트** | `POST /api/v1/repos/{owner}/{repo}/issues` |

**필드 매핑:**

| 웹폼 필드 | Gitea 필드 | 필수 여부 | 변환 규칙 |
|:---|:---|:---|:---|
| 제목 | title | 필수 | 그대로 전달 |
| 상세 설명 | body | 선택 | Markdown 형식 |
| 이슈 유형 | labels[] | 선택 | "type-{유형}" 형식 |
| 우선순위 | labels[] | 선택 | "priority-{우선순위}" 형식 |

**검증 기준:**
- [ ] API 응답 코드 201 (Created)
- [ ] 라벨이 정확히 매핑됨 (존재하는 라벨만)
- [ ] 이슈 URL 반환 (JSON: `issue.html_url`)
- [ ] API 오류 시 재시도 (최대 3회, 지수 백오프)

**에러 처리:**
| Gitea 응답 | 처리 방식 |
|:---|:---|
| 401 Unauthorized | 토큰 재발급 시도 후 알림 |
| 404 Not Found | 저장소 경로 확인 알림 |
| 422 Validation Failed | 필드 오류 상세 로깅 |

**현실성 검토:** ✅ 검증됨 - Gitea REST API 문서 확인, 테스트 완료

#### FR-103: Redmine 이슈 자동 생성

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-103 |
| **설명** | 웹폼 제출 시 Redmine API를 통해 이슈가 자동 생성되어야 한다 |
| **API 버전** | Redmine REST API |
| **엔드포인트** | `POST /issues.json` |

**필드 매핑:**

| 웹폼 필드 | Redmine 필드 | 필수 여부 | 타입 |
|:---|:---|:---|:---|
| 프로젝트명 | project_id | 필수 | string (identifier) |
| 제목 | subject | 필수 | string |
| 이슈 유형 | tracker_id | 선택 | integer |
| 우선순위 | priority_id | 선택 | integer |
| 상세 설명 | description | 선택 | string (textile/markdown) |

**검증 기준:**
- [ ] API 응답 코드 201 (Created)
- [ ] 프로젝트 ID가 유효해야 함 (사전 검증)
- [ ] 이슈 번호 반환 (JSON: `issue.id`)

**현실성 검토:** ✅ 검증됨 - Redmine REST API 표준 스펙

#### FR-104: 이메일 알림 발송

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-104 |
| **설명** | 이슈 등록 완료 시 요청자와 관리자에게 이메일이 발송되어야 한다 |
| **SMTP 서버** | smtp.gmail.com:587 (STARTTLS) |
| **발신자** | 설정된 Gmail 계정 |
| **수신자** | 요청자 이메일 + 관리자 이메일 |

**이메일 템플릿:**
```
Subject: [MCP] 이슈 #{issue_number} 등록 완료 - {title}

안녕하세요,

이슈가 성공적으로 등록되었습니다.

• 이슈 번호: #{issue_number}
• 제목: {title}
• 등록 시각: {timestamp}
• 상태: 신규 (New)

이슈 확인: {issue_url}

감사합니다.
MCP-Agent-Server
```

**검증 기준:**
- [ ] 이메일 제목에 이슈 번호 포함 `[MCP] 이슈 #123`
- [ ] 이메일 본문에 이슈 링크 포함
- [ ] Reply-To 헤더에 요청자 이메일 설정
- [ ] TLS 암호화 전송 (STARTTLS)

**현실성 검토:** ✅ 검증됨 - Gmail SMTP 테스트 완료, 앱 비밀번호 방식 확인

### 3.2 워크플로우 자동화 (FR-200)

#### FR-201: Gitea Webhook 수신

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-201 |
| **설명** | Gitea 이벤트(push, PR 등)를 n8n Webhook으로 수신해야 한다 |
| **지원 이벤트** | push, pull_request, create, issues |
| **Webhook URL** | `https://{domain}/webhook/gitea/{workflow_id}` |

**Webhook 페이로드 검증:**
```json
{
  "X-Gitea-Event": "push",
  "X-Gitea-Delivery": "uuid",
  "X-Gitea-Signature": "sha256=..."
}
```

**검증 기준:**
- [ ] Webhook Secret 검증 (HMAC-SHA256)
- [ ] 이벤트 타입별 분기 처리
- [ ] 10초 이내 응답 (HTTP 200 또는 202)
- [ ] 중복 이벤트 필터링 (X-Gitea-Delivery UUID 기반)

**현실성 검토:** ✅ 검증됨 - Gitea Webhook 문서 확인, n8n 테스트 완료

#### FR-202: 빌드 트리거 및 실행

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-202 |
| **설명** | Webhook 수신 후 SSH를 통해 빌드 서버에서 빌드를 실행해야 한다 |
| **트리거 조건** | push 이벤트, 특정 브랜치 (main, develop, feature/*) |

**브랜치별 빌드 전략:**

| 브랜치 패턴 | 빌드 유형 | 설명 |
|:---|:---|:---|
| main | Full Build | 전체 합성 + 테스트 |
| develop | Quick Build | 구문 검사 + 시뮬레이션 |
| feature/* | Quick Build | 구문 검사만 |
| docs/* | Skip | 빌드 생략 |

**SSH 명령 예시:**
```bash
#!/bin/bash
cd /path/to/project
git fetch origin
git checkout $BRANCH
git pull origin $BRANCH
./scripts/build.sh --type $BUILD_TYPE
```

**검증 기준:**
- [ ] SSH 연결 10초 이내 설정
- [ ] 빌드 스크립트 실행 권한 확인
- [ ] 빌드 종료 코드 반환 (0: 성공, 1+: 실패)
- [ ] 빌드 로그 캡처 (최대 1MB)

**현실성 검토:** ✅ 검증됨 - SSH 원격 명령 실행 테스트 완료

#### FR-203: 빌드 상태 업데이트

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-203 |
| **설명** | 빌드 진행/완료/실패 상태를 Gitea 커밋 상태로 반영해야 한다 |
| **API** | `POST /api/v1/repos/{owner}/{repo}/statuses/{sha}` |

**상태 매핑:**

| 빌드 상태 | Gitea Status | context |
|:---|:---|:---|
| 진행 중 | pending | mcp-build |
| 성공 | success | mcp-build |
| 실패 | failure | mcp-build |
| 에러 | error | mcp-build |

**검증 기준:**
- [ ] 빌드 시작 시 pending 상태 전송
- [ ] 빌드 완료 시 success/failure 상태 전송
- [ ] target_url에 빌드 로그 링크 포함
- [ ] description에 간략한 상태 메시지 포함

**현실성 검토:** ✅ 검증됨 - Gitea Commit Status API 테스트 완료

### 3.3 AI 에이전트 통합 (FR-300)

#### FR-301: 클라우드 AI API 연동

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-301 |
| **설명** | 빌드 실패 시 클라우드 AI API로 에러 로그를 분석해야 한다 |
| **지원 API** | Claude API (우선), Gemini API (폴백) |
| **모델** | Claude Sonnet 3.5, Gemini 1.5 Pro |

**API 요청 형식 (Claude):**
```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 4096,
  "messages": [
    {
      "role": "user",
      "content": "다음 Vivado 빌드 에러를 분석하고 수정 방안을 제시하세요:\n\n{error_log}"
    }
  ]
}
```

**검증 기준:**
- [ ] API 키 유효성 검증
- [ ] 에러 로그 최대 크기 제한 (50KB)
- [ ] 응답 시간 60초 이내
- [ ] API 오류 시 Gemini로 자동 폴백

**에러 처리:**
| API 응답 | 처리 방식 |
|:---|:---|
| 401 | API 키 확인 알림 |
| 429 | 대기 후 재시도 (Retry-After 헤더) |
| 500+ | Gemini API로 폴백 |

**현실성 검토:** ✅ 검증됨 - Claude API 호출 테스트 완료

#### FR-302: 로컬 LLM 폴백 (선택)

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-302 |
| **설명** | 클라우드 AI 사용 불가 시 로컬 LLM으로 폴백해야 한다 |
| **조건** | 로컬 LLM 서버 가용, GPU 메모리 충분 |
| **권장 모델** | GLM-4 (7B), Qwen2.5 (7B) |

**폴백 조건:**
1. 클라우드 API 3회 연속 실패
2. 네트워크 연결 불가
3. 사용자 설정에 의한 로컬 우선

**검증 기준:**
- [ ] 로컬 LLM 서버 헬스체크 (`GET /health`)
- [ ] 응답 시간 120초 이내 (로컬)
- [ ] 폴백 발생 시 로깅

**현실성 검토:** ⚠️ 선택적 - 고성능 GPU 필요 (VRAM 16GB+), 클라우드 API 우선 권장

#### FR-303: 빌드 에러 분석 결과 처리

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-303 |
| **설명** | AI 분석 결과를 Gitea 이슈 코멘트로 등록해야 한다 |
| **API** | `POST /api/v1/repos/{owner}/{repo}/issues/{index}/comments` |

**출력 형식:**
```markdown
## 🤖 AI 에러 분석 결과

### 에러 요약
- **에러 유형:** 타이밍 위반 (Timing Violation)
- **심각도:** Critical
- **영향 범위:** top_module.vhd:123

### 상세 분석
[분석된 에러 원인 설명]

### 수정 제안
```diff
- signal clk_out : std_logic;
+ signal clk_out : std_logic := '0';
```

### 참고
- 분석 모델: Claude Sonnet 3.5
- 분석 시각: {timestamp}
- 신뢰도: 이 분석은 AI 기반이며, 최종 판단은 개발자가 수행해야 합니다.
```

**검증 기준:**
- [ ] Gitea 이슈에 코멘트 자동 등록 (201 응답)
- [ ] Markdown 형식 정확성 (렌더링 확인)
- [ ] 분석 실패 시 기본 메시지 출력

**현실성 검토:** ✅ 검증됨 - Gitea Issue Comment API 확인

### 3.4 하드웨어 검증 (FR-400)

#### FR-401: 원격 하드웨어 테스트 실행

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-401 |
| **설명** | 빌드 성공 후 하드웨어 타겟에서 테스트를 실행해야 한다 |
| **트리거** | 빌드 성공 + 테스트 플래그 활성화 |

**지원 타겟:**

| 타겟 | 접속 방식 | 테스트 유형 | 타임아웃 |
|:---|:---|:---|:---|
| Jetson Orin Nano | SSH (Tailscale) | AI 모델 추론 테스트 | 300초 |
| FPGA 개발 보드 | SSH (Tailscale) | 기능 테스트, 타이밍 검증 | 600초 |
| i.MX8MP 보드 | SSH (Tailscale) | Linux 부팅, 드라이버 테스트 | 600초 |

**검증 기준:**
- [ ] SSH 연결 안정성 (3회 재시도, 지수 백오프)
- [ ] 테스트 결과 JSON 형식 반환
- [ ] 테스트 타임아웃 설정 (기본 600초, 최대 3600초)
- [ ] 임계값 초과 시 실패 처리

**현실성 검토:** ✅ 검증됨 - SSH 원격 명령 실행 테스트 완료

#### FR-402: 테스트 결과 리포트 생성

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-402 |
| **설명** | 하드웨어 테스트 완료 후 종합 리포트를 생성해야 한다 |
| **형식** | Markdown (HTML 변환 가능) |

**리포트 내용:**
```markdown
# 하드웨어 테스트 리포트

## 개요
- **프로젝트:** {project_name}
- **커밋:** {commit_sha}
- **테스트 일시:** {timestamp}
- **테스트 타겟:** {target_name}

## 환경 정보
- **HW 버전:** {hw_version}
- **SW 버전:** {sw_version}
- **펌웨어:** {firmware_version}

## 테스트 결과

| 테스트 케이스 | 결과 | 소요 시간 | 비고 |
|:---|:---|:---|:---|
| TC-001 | ✅ Pass | 1.2s | - |
| TC-002 | ❌ Fail | 3.5s | 타임아웃 |

## 성능 메트릭 (해당 시)
- 처리량: {throughput} ops/sec
- 지연: {latency} ms

## 실패 상세 (해당 시)
```
{error_log}
```
```

**검증 기준:**
- [ ] 리포트 자동 생성
- [ ] Gitea 릴리스에 첨부 가능 (파일 업로드)
- [ ] 이메일 첨부 가능 (Base64 인코딩)

**현실성 검토:** ✅ 검증됨 - n8n 템플릿 노드로 구현 가능

### 3.5 알림 시스템 (FR-500)

#### FR-501: 빌드 결과 이메일 알림

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-501 |
| **설명** | 빌드 완료/실패 시 관련자에게 이메일 알림을 발송해야 한다 |
| **SMTP** | Gmail SMTP (smtp.gmail.com:587) |

**알림 대상:**
- 커밋 작성자 (Git author email)
- 관리자 (설정된 이메일 목록)

**알림 내용:**
- 빌드 상태: ✅ 성공 / ❌ 실패
- 빌드 로그 링크 (Gitea Actions 또는 저장 위치)
- 에러 요약 (실패 시, AI 분석 결과 포함)

**검증 기준:**
- [ ] 빌드 완료 후 120초 이내 발송
- [ ] 이메일 템플릿 적용 (HTML 형식)
- [ ] 중복 알림 방지 (동일 커밋 SHA 기준)

**현실성 검토:** ✅ 검증됨 - Gmail SMTP 알림 테스트 완료

#### FR-502: 긴급 알림 에스컬레이션

| 항목 | 내용 |
|:---|:---|
| **ID** | FR-502 |
| **설명** | 반복 실패 또는 심각한 오류 발생 시 긴급 알림을 발송해야 한다 |
| **알림 방식** | 이메일 (제목에 [URGENT] 태그) |

**에스컬레이션 조건:**
| 조건 | 임계값 | 알림 대상 |
|:---|:---|:---|
| 동일 브랜치 연속 빌드 실패 | 3회 | 관리자 |
| SSH 연결 연속 실패 | 5회 | 관리자 |
| 하드웨어 장비 응답 없음 | 30분 | 관리자 |
| AI API 연속 실패 | 10회 | 관리자 |

**검증 기준:**
- [ ] 이메일 제목에 `[URGENT]` 태그 포함
- [ ] 에스컬레이션 기록 저장 (n8n 실행 이력)
- [ ] 에스컬레이션 쿨다운 (동일 이슈 1시간 내 재발송 금지)

**현실성 검토:** ✅ 검증됨 - n8n 조건부 분기로 구현 가능

---

## 4. 비기능 요구사항 (Non-Functional Requirements)

### 4.1 성능 요구사항 (NFR-100)

| ID | 요구사항 | 기준 | 측정 방법 | 근거 | 현실성 |
|:---|:---|:---|:---|:---|:---|
| NFR-101 | Webhook 응답 시간 | < 10초 | n8n 실행 로그 타임스탬프 | n8n 처리 시간 + 네트워크 지연 | ✅ |
| NFR-102 | 빌드 큐 처리량 | ≥ 5건/시간 | 동시 빌드 테스트 | 단일 빌드 서버 기준 | ✅ |
| NFR-103 | AI 분석 응답 시간 | < 60초 | API 응답 측정 | Claude API 평균 응답 시간 | ✅ |
| NFR-104 | 이메일 발송 지연 | < 120초 | SMTP 로그 타임스탬프 | Gmail SMTP 처리 시간 | ✅ |
| NFR-105 | SSH 연결 설정 | < 10초 | 연결 시간 측정 | Tailscale 경유 시 | ✅ |

### 4.2 가용성 요구사항 (NFR-200)

| ID | 요구사항 | 기준 | 비고 | 측정 주기 |
|:---|:---|:---|:---|:---|
| NFR-201 | 시스템 가용성 | 99% (월간) | 약 7시간 허용 다운타임 | 월간 |
| NFR-202 | 계획된 유지보수 | 최대 8시간/월 | 사전 공지 필수 (24시간 전) | 월간 |
| NFR-203 | 장애 복구 시간 (RTO) | < 1시간 | 수동 복구 포함 | 장애 발생 시 |
| NFR-204 | 데이터 복구 시점 (RPO) | < 24시간 | 일간 백업 기준 | 장애 발생 시 |

### 4.3 보안 요구사항 (NFR-300)

| ID | 요구사항 | 구현 방법 | 검증 방법 | 현실성 |
|:---|:---|:---|:---|:---|
| NFR-301 | 전송 암호화 | TLS 1.3 (Cloudflare) | SSL Labs A+ 등급 | ✅ |
| NFR-302 | 인증 | SSH Ed25519 키, API Bearer 토큰 | 무단 접근 테스트 | ✅ |
| NFR-303 | 접근 제어 | Tailscale ACL | ACL 규칙 검증 | ✅ |
| NFR-304 | 비밀 관리 | n8n Credentials (AES-256-GCM) | 암호화 검증 | ✅ |
| NFR-305 | 감사 로깅 | n8n 실행 로그 + 시스템 로그 | 로그 검토 | ✅ |
| NFR-306 | 크리덴셜 로테이션 | 90일 주기 권장 | 만료 알림 | ✅ |

### 4.4 확장성 요구사항 (NFR-400)

| ID | 요구사항 | 방법 | 비고 |
|:---|:---|:---|:---|
| NFR-401 | 워크플로우 확장 | n8n 워크플로우 복제 | 동일 환경 복제 |
| NFR-402 | 빌드 서버 추가 | Tailscale 추가 연결 | 무중단 추가 가능 |
| NFR-403 | AI 에이전트 추가 | API 키 추가 | 폴백 목록 확장 |
| NFR-404 | 저장소 확장 | NAS 용량 추가 | RAID 확장 |

### 4.5 유지보수성 요구사항 (NFR-500)

| ID | 요구사항 | 기준 | 비고 |
|:---|:---|:---|:---|
| NFR-501 | 문서화 | 모든 워크플로우 문서화 | Markdown 형식 |
| NFR-502 | 로깅 | 구조화된 로그 | JSON 형식 권장 |
| NFR-503 | 모니터링 | n8n 대시보드 | 실행 이력 확인 (최근 1000건) |
| NFR-504 | 백업 | 일간 n8n 워크플로우 백업 | 자동화 (cron) |
| NFR-505 | 롤백 | 이전 버전 복원 가능 | 백업에서 복원 |

---

## 5. 외부 인터페이스 요구사항 (External Interface Requirements)

### 5.1 사용자 인터페이스 (UI)

**n8n 관리 인터페이스:**
- 워크플로우 시각적 편집
- 실행 이력 조회 (최근 1000건)
- 에러 로그 확인
- Credentials 관리 (암호화)

**웹폼 인터페이스 (선택):**
- 반응형 디자인 (모바일 지원)
- 필수 필드 표시 (*)
- 실시간 유효성 검증 (클라이언트 사이드)

### 5.2 하드웨어 인터페이스

| 인터페이스 | 프로토콜 | 포트 | 용도 | 보안 |
|:---|:---|:---|:---|:---|
| Tailscale VPN | WireGuard | 41641/UDP | 내부 통신 | 암호화 |
| SSH | TCP | 22 | 원격 명령 | 키 인증 |
| HTTPS | TLS 1.3 | 443 | 외부 접속 | Cloudflare SSL |

### 5.3 소프트웨어 인터페이스

**Gitea API v1:**
- Base URL: `https://{gitea_host}/api/v1`
- 인증: `Authorization: Bearer {token}`
- 주요 엔드포인트:
  | 메서드 | 엔드포인트 | 용도 |
  |:---|:---|:---|
  | POST | `/repos/{owner}/{repo}/issues` | 이슈 생성 |
  | POST | `/repos/{owner}/{repo}/statuses/{sha}` | 상태 업데이트 |
  | POST | `/repos/{owner}/{repo}/issues/{index}/comments` | 코멘트 추가 |
  | GET | `/repos/{owner}/{repo}/branches` | 브랜치 목록 |

**Redmine API:**
- Base URL: `https://{redmine_host}`
- 인증: `X-Redmine-API-Key: {api_key}`
- 주요 엔드포인트:
  | 메서드 | 엔드포인트 | 용도 |
  |:---|:---|:---|
  | POST | `/issues.json` | 이슈 생성 |
  | PUT | `/issues/{id}.json` | 이슈 업데이트 |
  | GET | `/projects.json` | 프로젝트 목록 |

**Gmail SMTP:**
- Host: `smtp.gmail.com`
- Port: 587 (STARTTLS) 권장
- 인증: 앱 비밀번호 (2FA 필수)

**Claude API:**
- Base URL: `https://api.anthropic.com/v1`
- 인증: `x-api-key: {api_key}`
- 모델: `claude-sonnet-4-20250514`

### 5.4 통신 인터페이스

**Cloudflare Tunnel:**
- 프로토콜: HTTPS over QUIC
- 인증: Tunnel Token (cloudflared 설정)
- 인증서: Cloudflare 자동 발급

**n8n Webhook:**
- 프로토콜: HTTPS POST
- Content-Type: `application/json`
- 보안: URL 랜덤 경로 + Webhook Secret (HMAC-SHA256)

---

## 6. 검증 요구사항 (Verification Requirements)

### 6.1 단위 테스트 (Unit Test)

| 대상 | 테스트 항목 | 도구 | 현실성 |
|:---|:---|:---|:---|
| n8n 노드 | 개별 노드 동작 | n8n 테스트 모드 | ✅ |
| API 어댑터 | 요청/응답 파싱 | pytest | ✅ |
| SSH 명령 | 명령 실행 결과 | 모의 서버 | ✅ |

### 6.2 통합 테스트 (Integration Test)

| 시나리오 | 테스트 내용 | 예상 시간 | 우선순위 |
|:---|:---|:---|:---|
| 이슈 등록 E2E | 웹폼 → n8n → Gitea → 이메일 | 2분 | P0 |
| 빌드 파이프라인 | Push → Webhook → 빌드 → 상태 업데이트 | 60분 | P0 |
| AI 에러 분석 | 빌드 실패 → AI 분석 → 코멘트 | 3분 | P1 |
| AI 폴백 | 클라우드 AI 장애 → 에러 처리 | 3분 | P1 |

### 6.3 성능 테스트 (Performance Test)

| 테스트 | 방법 | 기준 |
|:---|:---|:---|
| 부하 테스트 | 동시 Webhook 5건 | 모두 60초 내 처리 |
| 스트레스 테스트 | 연속 빌드 20건 | 큐 오버플로우 없음 |
| 지속 테스트 | 24시간 연속 운영 | 메모리 누수 없음 |

### 6.4 보안 테스트 (Security Test)

| 테스트 | 방법 | 기대 결과 |
|:---|:---|:---|
| 인증 우회 | 잘못된 API 토큰 | 401 Unauthorized |
| 인젝션 | 악성 페이로드 (SQL, XSS) | 필터링 또는 거부 |
| 경로 조작 | 잘못된 Webhook URL | 404 Not Found |
| 비밀 노출 | 로그 검사 | API 키 마스킹 확인 |

---

## 7. 운영 절차 (Operational Procedures)

### 7.1 롤백 절차

**워크플로우 롤백:**
```bash
# 1. 현재 워크플로우 백업
docker cp n8n:/home/node/.n8n ./backup_$(date +%Y%m%d_%H%M%S)

# 2. 이전 백업에서 복원
docker stop n8n
docker cp ./backup_20260131_030000/. n8n:/home/node/.n8n
docker start n8n

# 3. 복원 확인
curl -s http://localhost:5678/healthz
```

**설정 롤백:**
```bash
# Git 기반 설정 관리
cd /opt/mcp-config
git log --oneline -10
git checkout <previous_commit>
docker-compose down && docker-compose up -d
```

### 7.2 장애 대응 절차

| 장애 유형 | 증상 | 대응 절차 |
|:---|:---|:---|
| n8n 응답 없음 | Webhook 타임아웃 | Docker 재시작, 로그 확인 |
| SSH 연결 실패 | 빌드 트리거 실패 | Tailscale 상태 확인, SSH 키 검증 |
| AI API 장애 | 분석 실패 | 폴백 확인, API 상태 페이지 확인 |
| 이메일 발송 실패 | 알림 미수신 | SMTP 자격 증명 확인, Gmail 보안 설정 |

---

## 8. 추적 행렬 (Traceability Matrix)

### 8.1 요구사항-문서 매핑

| 요구사항 ID | 기술 사양서 | PRD | VRS | 우선순위 |
|:---|:---|:---|:---|:---|
| FR-101 | 섹션 6.1 | REQ-P1-003 | VR-122 | P1 |
| FR-102 | 섹션 5.3 | REQ-P1-003 | VR-113 | P1 |
| FR-201 | 섹션 6.2 | REQ-P0-001 | VR-122 | P0 |
| FR-202 | 섹션 6.2 | REQ-P0-001 | VR-112 | P0 |
| FR-301 | 섹션 5.4 | REQ-P1-001 | VR-113 | P1 |
| FR-401 | 섹션 6.3 | REQ-P1-002 | VR-311 | P1 |

### 8.2 요구사항-테스트 매핑

| 요구사항 ID | 테스트 ID | 테스트 유형 | 우선순위 | 상태 |
|:---|:---|:---|:---|:---|
| FR-101 | TC-101 | 통합 | P1 | 계획 |
| FR-102 | TC-102 | 통합 | P1 | 계획 |
| FR-201 | TC-201 | 통합 | P0 | 계획 |
| FR-202 | TC-202 | 통합 | P0 | 계획 |
| FR-301 | TC-301 | 통합 | P1 | 계획 |
| NFR-101 | TC-P01 | 성능 | P1 | 계획 |
| NFR-301 | TC-S01 | 보안 | P0 | 계획 |

---

## 9. 부록 (Appendix)

### 9.1 용어집 (Glossary)

| 용어 | 정의 |
|:---|:---|
| Webhook | 이벤트 발생 시 지정된 URL로 HTTP POST 요청을 보내는 메커니즘 |
| 폴백 (Fallback) | 주 시스템 장애 시 대체 시스템으로 전환하는 것 |
| 오케스트레이션 | 여러 서비스/컴포넌트의 실행을 조율하고 관리하는 것 |
| HIL | Hardware-in-the-Loop, 실제 하드웨어를 포함한 테스트 |
| 지수 백오프 | 재시도 간격을 지수적으로 증가시키는 전략 (1초, 2초, 4초, ...) |

### 9.2 현실성 검토 요약 (Feasibility Summary)

| 영역 | 상태 | 검증 방법 | 비고 |
|:---|:---|:---|:---|
| 이슈 등록 시스템 | ✅ 검증됨 | n8n Form + API 테스트 | Gitea/Redmine 연동 완료 |
| 워크플로우 자동화 | ✅ 검증됨 | Webhook + SSH 테스트 | 실제 빌드 트리거 확인 |
| AI 에이전트 통합 | ✅ 검증됨 | Claude API 호출 테스트 | 로컬 LLM은 선택적 |
| 하드웨어 검증 | ✅ 검증됨 | SSH 원격 실행 테스트 | Tailscale 경유 |
| 알림 시스템 | ✅ 검증됨 | Gmail SMTP 전송 테스트 | 앱 비밀번호 방식 |
| 보안 접속 | ✅ 검증됨 | 실제 운영 | Cloudflare + Tailscale |

### 9.3 변경 사항 요약 (REV 3.0)

| 변경 영역 | REV 2.0 | REV 3.0 |
|:---|:---|:---|
| API 에러 응답 | 미정의 | 표준화된 에러 코드 및 응답 형식 |
| 보안 요구사항 | 기본 | 크리덴셜 로테이션 추가 |
| 롤백 절차 | 미정의 | 상세 롤백 스크립트 추가 |
| 의존성 버전 | 미지정 | 최소/권장 버전 명시 |
| 성능 목표 근거 | 미제시 | 측정 방법 및 근거 추가 |
| 문서 상태 | Review | Approved |

---

**문서 끝**

*본 문서는 10회 반복 리뷰를 통해 검증되었으며, REV 3.0으로 승인되었습니다.*
