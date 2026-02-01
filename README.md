# MCP-Agent-Server

> FPGA/임베디드 시스템 개발 팀을 위한 지능형 개발 워크플로우 자동화 플랫폼

![Project Status](https://img.shields.io/badge/status-planning-blue)
![Version](https://img.shields.io/badge/version-0.1.0--alpha-orange)
![License](https://img.shields.io/badge/license-Apache%202.0-green)

## 개요

MCP-Agent-Server는 n8n 워크플로우 엔진을 핵심으로, AI 에이전트, DevOps 도구(Gitea/Redmine), 하드웨어 검증 인프라를 통합하여 개발 생산성을 향상시키는 자동화 플랫폼입니다.

### 핵심 가치 제안

- ✅ **자동화된 파이프라인**: 이슈 등록부터 빌드 알림까지 완전 자동화
- 🤖 **AI 기반 분석**: 클라우드 AI를 활용한 빌드 에러 자동 분석 (Claude API)
- 🔒 **보안 우선**: Cloudflare Tunnel + Tailscale VPN 보안 아키텍처
- ✅ **검증 중심**: 모든 코드 변경에 대한 자동 빌드 트리거

## 주요 기능

### 1. 이슈 등록 시스템 (FR-100)
- 웹폼을 통한 외부 이슈 접수
- Gitea/Redmine 자동 이슈 생성
- 즉시 확인 이메일 발송

### 2. 워크플로우 자동화 (FR-200)
- Gitea Webhook 기반 빌드 트리거
- 브랜치별 빌드 전략 (main: full, feature: quick)
- Gitea 커밋 상태 실시간 업데이트

### 3. AI 에이전트 통합 (FR-300)
- 빌드 실패 시 AI 에러 로그 분석
- Gitea 이슈 코멘트로 분석 결과 자동 등록
- 클라우드 API (Claude) 우선, 로컬 LLM 선택적 폴백

### 4. 하드웨어 검증 (FR-400)
- SSH 기반 원격 하드웨어 테스트 실행
- Jetson, FPGA 보드 등 다양한 타겟 지원
- 자동 테스트 리포트 생성

### 5. 알림 시스템 (FR-500)
- 빌드 완료/실패 시 이메일 알림
- 연속 실패 시 에스컬레이션 알림

## 시스템 아키텍처

```
┌────────────────────────────────────────────────────────────────┐
│                   MCP-Agent-Server Architecture                  │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐   │
│  │  웹폼 이슈    │     │  자동 빌드    │     │  원격 HW     │   │
│  │  등록 (P1)   │ ──▶ │  & 알림 (P0)  │ ──▶ │  테스트(P1)  │   │
│  └──────────────┘     └──────────────┘     └──────────────┘   │
│                              │                                 │
│                              ▼                                 │
│                       ┌──────────────┐                        │
│                       │  AI 에러     │                        │
│                       │  분석 (P1)   │                        │
│                       └──────────────┘                        │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │                    n8n Orchestration                      │ │
│  │  • Webhook 기반 이벤트 처리                               │ │
│  │  • 조건부 워크플로우 분기                                  │ │
│  │  • SSH 원격 실행                                         │ │
│  │  • 이메일 알림 (Gmail SMTP)                              │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

## 시작하기

### 사전 요구사항

| 구성요소 | 최소 사양 | 권장 사양 |
|:---|:---|:---|
| **오케스트레이션 서버** | Raspberry Pi 5 (4GB) | Raspberry Pi 5 (8GB + NVMe SSD) |
| **DevOps 서버** | Synology DS220+ | Synology DS920+ |
| **빌드 서버** | 8코어 CPU, 32GB RAM | 16코어 CPU, 64GB RAM |
| **네트워크** | Tailscale VPN | Tailscale + Cloudflare Tunnel |

### 설치 절차

#### 1. 저장소 클론

```bash
# 메인 저장소
git clone https://github.com/your-org/mcp-system.git
cd mcp-system

# Worktree 목록 확인
git worktree list
```

#### 2. 기능별 Worktree

```bash
# 이슈 등록 시스템
cd ../mcp-issue-registration

# 워크플로우 자동화
cd ../mcp-workflow-automation

# AI 통합
cd ../mcp-ai-integration

# 하드웨어 검증
cd ../mcp-hardware-verification

# 알림 시스템
cd ../mcp-notification-system
```

#### 3. 인프라 설정

자세한 설치 절차은 [기술 사양서](./MCP-TECHNICAL-SPECIFICATION_REV3.0.md)을 참조하세요.

```bash
# Docker Compose 시작
cd /path/to/mcp-system
docker-compose up -d

# n8n 접속
# http://localhost:5678
```

## 프로젝트 구조

```
mcp-system/
├── .moai/                          # MoAI-ADK 설정
│   ├── config/                     # 프로젝트 설정
│   ├── specs/                      # SPEC 문서
│   └── project/                    # 프로젝트 문서
├── .claude/                        # Claude Code 설정
│   ├── agents/                     # 에이전트 정의
│   ├── skills/                     # 스킬 정의
│   └── rules/                      # 규칙 정의
├── docs/                           # 문서
│   ├── MCP-PRODUCT-PRD_REV3.0.md
│   ├── MCP-SYSTEM-REQUIREMENTS_REV3.0.md
│   ├── MCP-TECHNICAL-SPECIFICATION_REV3.0.md
│   └── MCP-VERIFICATION-REQUIREMENTS_REV3.0.md
├── scripts/                        # 스크립트
├── docker/                         # Docker 설정
├── README.md                       # 이 파일
└── PROJECT_STATUS.md               # 프로젝트 진행 상황
```

## 개발 가이드

### Worktree 사용법

```bash
# worktree 목록 확인
git worktree list

# worktree 생성
git worktree add -b feature/new-feature ../mcp-new-feature master

# worktree 삭제
git worktree remove ../mcp-new-feature

# worktree 정리
git worktree prune
```

### 커밋 컨벤션

```
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 변경
style: 코드 스타일 변경 (로직 변경 없음)
refactor: 코드 리팩토링
test: 테스트 추가/수정
chore: 빌드/설정 변경
```

### 개발 워크플로우

1. **기능 브랜치 생성**: 해당 worktree에서 작업
2. **개발 및 테스트**: 로컬에서 테스트
3. **커밋 및 푸시**: 변경사항 커밋
4. **Pull Request**: 코드 리뷰 요청
5. **병합**: master 브랜치에 병합

## 문서

- [제품 요구사항 문서 (PRD)](./MCP-PRODUCT-PRD_REV3.0.md)
- [시스템 요구사항 명세서 (SRS)](./MCP-SYSTEM-REQUIREMENTS_REV3.0.md)
- [기술 사양서 (TSD)](./MCP-TECHNICAL-SPECIFICATION_REV3.0.md)
- [검증 요구사항 명세서 (VRS)](./MCP-VERIFICATION-REQUIREMENTS_REV3.0.md)
- [프로젝트 진행 상황](./PROJECT_STATUS.md)

## 로드맵

### Phase 1: 핵심 자동화 (v0.1.0) - 2주
- [x] n8n 환경 구축 ✅
- [x] Cloudflare Tunnel 설정 ✅
- [x] Tailscale VPN 설정 ✅
- [x] Form Trigger/Webhook 연동 ✅
- [x] Form 이메일 알림 구현 ✅
- [ ] Gitea Webhook 연동
- [ ] 빌드 트리거 구현
- [ ] 커밋 상태 업데이트

### Phase 2: AI 통합 (v0.2.0) - 3주
- [ ] Claude API 연동
- [ ] 에러 로그 분석 워크플로우
- [ ] Gitea 이슈 코멘트
- [ ] 웹폼 이슈 등록
- [ ] Gemini API 폴백

### Phase 3: 하드웨어 검증 (v0.3.0) - 3주
- [ ] SSH 원격 테스트 실행
- [ ] 테스트 결과 수집
- [ ] 테스트 결과 리포트
- [ ] Gitea 연동
- [ ] 문서화

## 기여 방법

1. Fork this repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 라이선스

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 연락처

- 프로젝트 관리자: admin@example.com
- 이슈 트래커: [GitHub Issues](https://github.com/your-org/mcp-system/issues)

## 인정

- [n8n](https://n8n.io) - 워크플로우 자동화 플랫폼
- [Gitea](https://gitea.io) - Git 서비스
- [Anthropic Claude](https://www.anthropic.com) - AI API
- [Cloudflare](https://www.cloudflare.com) - Tunnel 서비스
- [Tailscale](https://tailscale.com) - VPN 서비스

---

**버전**: 0.1.0-alpha
**최종 업데이트**: 2026-02-01
**문서 상태**: Active
