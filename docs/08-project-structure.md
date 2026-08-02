# 08. 프로젝트 폴더 구조

**모노레포(Turborepo) + 기능 기반(feature-first) 모듈화**. 도메인 경계를 폴더로 강제해 유지보수·확장성 확보.

```
dagym-work/
├ apps/
│  ├ web/                          # Next.js 15 (App Router) — 관리자/데스크톱
│  │  ├ src/
│  │  │  ├ app/
│  │  │  │  ├ (auth)/              # 로그인/초대/온보딩
│  │  │  │  ├ (app)/               # 인증 후 셸 (GNB 레이아웃)
│  │  │  │  │  ├ home/
│  │  │  │  │  ├ tasks/  projects/  calendar/  meetings/
│  │  │  │  │  ├ approvals/  chat/  files/  announcements/
│  │  │  │  │  ├ crm/  deals/  vendors/  contracts/
│  │  │  │  │  ├ field/            # 현장 팩
│  │  │  │  │  │  ├ reservations/  members/  facilities/
│  │  │  │  │  │  ├ access/  payments/  inspections/  tickets/
│  │  │  │  │  ├ hr/  expenses/  reports/  automations/
│  │  │  │  │  └ settings/         # 조직/권한/연동/AI/알림
│  │  │  │  ├ api/v1/              # Route Handlers (외부/모바일/웹훅)
│  │  │  │  └ layout.tsx
│  │  │  ├ features/               # ⭐ 도메인 로직 (핵심)
│  │  │  │  ├ tasks/    { components/ hooks/ api/ schema.ts store.ts }
│  │  │  │  ├ approvals/  meetings/  crm/  reservations/  members/
│  │  │  │  ├ ai/        # 오케스트레이터 UI·훅
│  │  │  │  └ ...        # 모듈별 동일 구조
│  │  │  ├ components/  { ui/ primitives/ patterns/ }   # 05 문서
│  │  │  ├ lib/         { supabase/ auth/ rbac/ query/ utils/ i18n/ }
│  │  │  ├ server/      { actions/ services/ jobs/ webhooks/ guards/ }
│  │  │  └ styles/
│  │  └ next.config.ts
│  ├ mobile/                       # 현장 PWA (Next.js 또는 Expo) — 예약·출입·점검
│  └ admin-docs/                   # (선택) 내부 운영 문서 사이트
├ packages/
│  ├ db/                           # Supabase: migrations, seed, RLS 정책, types 생성
│  │  ├ migrations/  policies/  seed/  types.ts
│  ├ core/                         # 순수 도메인 (엔터티·유즈케이스, 프레임워크 독립)
│  ├ api-contracts/                # Zod 스키마 + OpenAPI (프론트/백 공유)
│  ├ ai/                           # 툴 정의·프롬프트·RAG·가드레일
│  ├ automations/                  # 트리거·조건·액션 엔진
│  ├ integrations/                 # 어댑터: hilink/ face/ door/ pg/ parking/
│  ├ ui/                           # 공유 디자인 시스템(shadcn 확장)
│  ├ config/                       # eslint/tsconfig/tailwind preset
│  └ notifications/                # 알림 라우터·채널 어댑터
├ supabase/                        # 로컬 개발(config, functions/ = Edge Functions)
│  └ functions/  { ai-run/ automation-run/ report-gen/ detect-overdue/ webhook-deliver/ }
├ tests/           { e2e(Playwright)/ integration/ }
├ docs/            # 본 기획·설계 문서
├ .github/workflows/               # CI: lint·typecheck·test·migrate·deploy
├ turbo.json  pnpm-workspace.yaml  package.json
└ README.md
```

### 규약
- **feature-first**: 각 모듈은 `components/hooks/api/schema/store`를 자기 폴더에 캡슐화 → 모듈 추가/삭제가 국소적(현장 팩 on/off 용이).
- **의존 방향**: `app → features → components/lib → packages/core`. 역방향 금지(ESLint boundaries).
- **공유 계약**: 프론트·백엔드가 `packages/api-contracts`의 Zod 스키마 공유(타입 단일 출처).
- **DB as code**: 스키마·RLS·seed는 `packages/db` 마이그레이션으로 버전관리, 타입 자동 생성.
- **환경**: `.env`(local/preview/prod), 시크릿은 Vercel/Supabase 관리. `PLAYWRIGHT_BROWSERS_PATH` 등 유지.
