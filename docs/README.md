# DAGYM WORK / HI-LINK WORK — 기획 · 설계 문서

> 차세대 AI 업무관리 자동화 플랫폼 (B2B SaaS)
> 참고 서비스: **윤비서** (AI 그룹웨어 · 업무자동화 SaaS)
> 상태: **설계 승인 대기 (구현 전)** · 최종 업데이트 2026-08-02

---

## 0. 이 문서 묶음의 목적

이 저장소의 `docs/`는 **구현을 시작하기 전** 검토·승인을 받기 위한 기획·분석 준비 산출물입니다.
윤비서의 공개된 **기능 흐름·업무 자동화 개념만 참고**하고(디자인·문구·화면배치·소스 복제 금지),
**기존 DAGYM ERP를 확장**하여 부족한 **업무 자동화·AI 기능을 보완**하는 것이 목표입니다.

> 🔧 **프로젝트 방향 (정정됨)**: 이 작업은 빈 저장소에 **신규 시스템을 만드는 것이 아닙니다.**
> 이미 개발 중인 **DAGYM ERP**(Next.js 14 · TypeScript · Supabase · Tailwind · Vercel · 멀티테넌트,
> 본사/직원 대시보드 · CRM/영업 · 업무/일정 · 지점/직원 · 근태/연차 · 전자계약/서명 · 이메일 · 매출 KPI ·
> 체크리스트 · 시설/커뮤니티 운영 보유)를 **확장**합니다. 아래 `02~09` 설계 문서는 신규 구축을 가정해 작성되어
> **잠정(provisional)** 상태이며, ERP 인벤토리 확인 후 "확장 설계"로 재작성됩니다. 근거 상태: [research/evidence-status.md](./research/evidence-status.md).

> 🚫 **[중요] 현재 이 문서 묶음은 승인된 기획이 아니며, 윤비서 분석은 실측 대기 상태입니다.**
> 사용자가 확인해 준 실제 사이트(`www.yunaisolution.com`, `yunbiseo-demo.vercel.app`)에 대한 라이브 조사는
> **이 환경의 아웃바운드 네트워크 정책(egress) 차단으로 수행하지 못했습니다** (브라우저·curl·WebFetch 3경로 모두 정책 403).
> → 상태·증빙: [research/00-live-investigation-status.md](./research/00-live-investigation-status.md)
> [01. 윤비서 분석](./01-analysis-yunbiseo.md)의 내용은 **미검증 추정(전문가 재구성)** 이며 참고자료로만 유지합니다.
> **해결:** 환경 네트워크 정책을 외부 웹 허용으로 변경하거나, 데모 화면 캡처/텍스트를 제공해 주시면 실측으로 전면 교체합니다.

---

## 1. 문서 인덱스 (요청 15개 산출물 매핑)

| # | 문서 | 요청 항목 커버리지 |
|---|------|-------------------|
| 01 | [윤비서 분석 리포트](./01-analysis-yunbiseo.md) | 2단계 ①~⑫ (개요·기능·프로세스·흐름·화면·권한·AI·장단점·개선·벤치마킹·제외) |
| 02 | [제품 전략 · IA · 메뉴구조](./02-product-strategy-ia.md) | ① 전체 IA, ② 메뉴구조 |
| 03 | [DB 설계 · ERD](./03-database-erd.md) | ③ DB 설계, ⑪ ERD |
| 04 | [API 설계](./04-api-design.md) | ④ API 설계 |
| 05 | [화면 설계 · 컴포넌트 설계](./05-ux-screens-components.md) | ⑤ 화면설계, ⑥ 컴포넌트 설계 |
| 06 | [권한체계 설계 (RBAC/ABAC)](./06-rbac-permissions.md) | ⑦ 권한체계 설계 |
| 07 | [AI · 자동화 · 알림 구조](./07-ai-automation-notifications.md) | ⑧ AI 구조, ⑨ 자동화 구조, ⑩ 알림 구조 |
| 08 | [프로젝트 폴더 구조](./08-project-structure.md) | ⑫ 폴더 구조 |
| 09 | [개발 우선순위 · MVP · 로드맵](./09-roadmap-mvp-priority.md) | ⑬ 우선순위, ⑭ MVP, ⑮ 로드맵 |

### 리서치 · 자료수집 문서 (실측 준비)
| 문서 | 용도 |
|------|------|
| [research/evidence-status.md](./research/evidence-status.md) | 근거 4등급(실측/제공/공개문구/추정) 기준·현 상태 |
| [research/00-live-investigation-status.md](./research/00-live-investigation-status.md) | 윤비서 라이브 조사 차단 기록·증빙 |
| [research/yunbiseo-evidence-template.md](./research/yunbiseo-evidence-template.md) | 윤비서 화면 자료 수집 템플릿(대표님 입력용) |
| [research/yunbiseo/](./research/yunbiseo/) | 기능별 캡처 폴더 + 이미지 분석(1이미지=1md) |
| [research/dagym-erp-feature-inventory-template.md](./research/dagym-erp-feature-inventory-template.md) | 기존 ERP 기능 인벤토리 양식 |
| [research/yunbiseo-vs-dagym-template.md](./research/yunbiseo-vs-dagym-template.md) | 윤비서↔DAGYM 비교표 뼈대 |

---

## 2. 제품 한 줄 정의

> **"현장(피트니스·아파트 커뮤니티·시설)과 본사 업무를 하나로 잇고, AI가 업무를 추천·배분·요약·감지하는 운영 OS."**

- **누가**: 다중 지점/시설을 운영하는 커뮤니티·피트니스·시설관리 사업자 (B2B, 멀티테넌트)
- **무엇을**: 업무/프로젝트/결재/CRM/시설/회원/근태 + 현장 특화(출입·예약·결제·안면인식)
- **어떻게**: Notion급 편집성 · Linear급 속도 · Slack급 소통 · Mixpanel급 인사이트 + **AI 오케스트레이션**

---

## 3. 기술 스택 (확정 제안)

| 레이어 | 선택 | 비고 |
|--------|------|------|
| 프레임워크 | **Next.js 15 (App Router)** + TypeScript | RSC + Server Actions |
| DB / Auth / Storage / Realtime | **Supabase (Postgres 15)** | RLS 기반 멀티테넌시 |
| 스타일 | **TailwindCSS + shadcn/ui** | 디자인 토큰 기반 |
| 서버상태 | **TanStack React Query v5** | 캐시·낙관적 업데이트 |
| 클라이언트상태 | **Zustand** | 경량 UI 상태 |
| 폼/검증 | **React Hook Form + Zod** | 타입 안전 스키마 |
| AI | **Vercel AI SDK + Claude (claude-opus-5 / sonnet-5)** | 툴콜·스트리밍 |
| 백그라운드 작업 | **Supabase Cron + Edge Functions / Inngest** | 자동화·리포트·감지 |
| 배포 | **Vercel** + Supabase | Preview 환경 |
| 관측 | **Sentry + PostHog** | 에러·제품 분석 |

---

## 4. 지금 필요한 결정 (승인 포인트)

이 설계안 검토 후 아래를 확정해 주시면 구현에 착수합니다.

1. **서비스명 확정**: `DAGYM WORK` vs `HI-LINK WORK` (또는 신규)
2. **MVP 범위 승인**: [09 로드맵](./09-roadmap-mvp-priority.md)의 Phase 1 범위
3. **멀티테넌시 모델**: 단일 DB + RLS(권장) vs 스키마 분리
4. **현장 연동 우선순위**: 하이링크/안면인식/출입/결제 중 1차 연동 대상
5. **윤비서 실제 자료 제공 여부**: 분석 정밀 보정을 위한 캡처/URL

> 승인 전까지 애플리케이션 코드는 작성하지 않습니다. 이 문서들이 리뷰 산출물입니다.
