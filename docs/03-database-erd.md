# 03. DB 설계 · ERD

- **DBMS**: Supabase Postgres 15
- **멀티테넌시**: **단일 DB + `organization_id` 파티션 키 + RLS(Row Level Security)** (권장) — 운영 단순·스케일 용이, 위탁운영사의 다단지 관리에 최적.
- **키**: 모든 테이블 `id uuid default gen_random_uuid()`, `created_at/updated_at timestamptz`, 소프트삭제 `deleted_at`.
- **감사**: 핵심 테이블은 `audit_log`로 변경 추적(트리거).
- **네이밍**: snake_case, 복수형 테이블, FK `<entity>_id`.

---

## A. 스키마 계층

```
tenancy   : organizations, sites, facilities, departments, positions,
            users, memberships, teams, team_members, invitations
authz     : roles, permissions, role_permissions, resource_policies, api_keys
work       : projects, tasks, task_dependencies, workables, comments, attachments,
            activities, tags, taggables, saved_views
approval  : approval_templates, approval_lines, approvals, approval_steps
calendar  : events, event_attendees, meeting_notes, action_items
comms     : channels, channel_members, messages, announcements, notifications,
            notification_prefs
hr        : attendance, leave_types, leave_requests, work_schedules
crm       : customers, deals, deal_stages, activities_crm, vendors, bids, contracts,
            signatures, invoices, expenses
field     : members, member_passes, reservations, resources, checkins, access_logs,
            face_profiles, payments, inspections, inspection_items, tickets(민원),
            community_posts
ai        : ai_threads, ai_messages, ai_runs, ai_tool_calls, knowledge_docs,
            embeddings(pgvector), automations, automation_runs, reports, kpi_snapshots
platform  : audit_logs, files, webhooks, webhook_deliveries, integrations,
            feature_flags, usage_meters
```

---

## B. 핵심 테이블 정의 (대표)

### B-1. 테넌시 & 조직
```sql
-- 테넌트(고객사/위탁운영사)
organizations(
  id uuid pk, name text, slug text unique, plan text,       -- basic|pro|enterprise
  branding jsonb, settings jsonb, enabled_packs text[],      -- ['community','fitness',...]
  created_at, updated_at, deleted_at)

-- 지점/단지 (아파트 단지, 센터 등)
sites(
  id uuid pk, organization_id fk, name text, type text,      -- apartment|center|office
  address jsonb, geo point, timezone text, settings jsonb, ...)

-- 시설 (헬스장, GX룸, 골프장, 사우나, 주차장 ...)
facilities(
  id uuid pk, organization_id fk, site_id fk, name text,
  category text,                                             -- gym|gx|golf|sauna|cafe|study|guestroom|parking
  capacity int, open_hours jsonb, settings jsonb, ...)

departments(id, organization_id, site_id nullable, parent_id self-fk, name, ...)
positions(id, organization_id, name, rank int)               -- 직급(결재선용)

-- 플랫폼 계정 (Supabase auth.users 와 1:1)
users(id uuid pk = auth.uid, email, name, phone, avatar_url, locale, ...)

-- 조직-사용자 소속(멀티테넌트 참여)
memberships(
  id uuid pk, organization_id fk, user_id fk, department_id fk,
  position_id fk, primary_site_id fk, status text,           -- active|invited|suspended
  employee_no text, joined_at, unique(organization_id,user_id))

teams(id, organization_id, name, ...); team_members(team_id, membership_id)
invitations(id, organization_id, email, role_id, token, expires_at, ...)
```

### B-2. 권한 (authz) — 상세는 [06 RBAC](./06-rbac-permissions.md)
```sql
roles(id, organization_id nullable, key, name, is_system bool)       -- org_admin|manager|member|guest|field_staff...
permissions(id, key)                                                 -- 'task.create','approval.approve',...
role_permissions(role_id, permission_id)
membership_roles(membership_id, role_id, scope_type, scope_id)       -- 역할을 지점/시설/프로젝트 스코프에 바인딩
resource_policies(id, organization_id, subject_type, subject_id,
                  resource_type, resource_id, action, effect)        -- ABAC allow/deny
api_keys(id, organization_id, name, hashed_key, scopes text[], ...)
```

### B-3. 워크 코어 (통합 그래프의 핵심)
```sql
projects(id, organization_id, site_id, name, status, owner_id,
         start_date, due_date, progress numeric, ...)

tasks(
  id uuid pk, organization_id fk, project_id fk nullable, title text,
  description text, status text,                             -- todo|doing|review|done|blocked
  priority text,                                             -- low|med|high|urgent (AI 산정 가능)
  assignee_id fk, reporter_id fk, due_at timestamptz, start_at,
  estimate_min int, ai_priority_score numeric, is_overdue bool,
  parent_task_id self-fk, order_key text, ...)
task_dependencies(task_id, depends_on_task_id, type)          -- FS/SS/FF...

-- Polymorphic 공통 요소 (전 모듈 재사용)
comments(id, organization_id, workable_type, workable_id, author_id, body, mentions uuid[], ...)
attachments(id, organization_id, workable_type, workable_id, file_id fk, ...)
activities(id, organization_id, workable_type, workable_id, actor_id, verb, meta jsonb, at) -- 활동 타임라인
tags(id, organization_id, name, color); taggables(tag_id, workable_type, workable_id)
saved_views(id, organization_id, owner_id, module, name, filters jsonb, layout text)  -- 뷰 커스터마이즈
```
> `workable_type/workable_id` 로 task/meeting/deal/ticket 등 어떤 노드에도 코멘트·첨부·활동·태그·알림·AI를 부착.

### B-4. 전자결재
```sql
approval_templates(id, organization_id, name, form_schema jsonb, category)
approvals(
  id, organization_id, template_id, requester_id, title, form_data jsonb,
  status text,                                               -- draft|pending|approved|rejected|canceled
  current_step int, linked_task_id fk nullable, ...)
approval_steps(
  id, approval_id, step_order int, approver_id, type text,   -- approve|agree|reference
  mode text,                                                 -- sequential|parallel
  delegate_of uuid nullable,                                 -- 대결
  is_final_authority bool,                                   -- 전결
  state text, acted_at, comment)
```

### B-5. 캘린더 · 회의록
```sql
events(id, organization_id, site_id, title, type, start_at, end_at,
       location, facility_id fk nullable, rrule text, created_by, ...)
event_attendees(event_id, membership_id, response text)
meeting_notes(id, organization_id, event_id fk, title, raw_transcript text,
              ai_summary text, ai_decisions jsonb, created_by, ...)
action_items(id, organization_id, meeting_note_id, text, assignee_id,
             due_at, promoted_task_id fk nullable)            -- 회의→업무 승격 링크
```

### B-6. 커뮤니케이션 · 알림
```sql
channels(id, organization_id, name, type, is_private); channel_members(...)
messages(id, organization_id, channel_id, author_id, body, thread_root_id, attachments, ...)
announcements(id, organization_id, site_id, title, body, audience jsonb, pinned bool, publish_at, ...)
notifications(id, organization_id, user_id, type, title, body, link,
              workable_type, workable_id, channel text, read_at, ...)
notification_prefs(user_id, category, channels text[], quiet_hours jsonb)
```

### B-7. CRM · 영업 · 계약
```sql
customers(id, organization_id, name, type, contacts jsonb, tags, owner_id, ...)
deal_stages(id, organization_id, name, order); 
deals(id, organization_id, customer_id, stage_id, amount, currency, owner_id, close_date, ...)
vendors(id, organization_id, name, category, contacts jsonb, rating, ...)   -- 업체/협력사
bids(id, organization_id, title, vendor_id, amount, status, due_at, ...)     -- 입찰
contracts(id, organization_id, party_type, party_id, title, terms jsonb, status, file_id, ...)
signatures(id, organization_id, contract_id, signer_email, status, signed_at, provider_ref)
invoices(id, organization_id, ...); expenses(id, organization_id, membership_id, amount, category, receipt_file_id, approval_id fk, ...)
```

### B-8. 현장 운영 (field) — 차별화 핵심
```sql
-- 회원/입주민 (피트니스 회원 + 아파트 입주민 통합 모델)
members(
  id, organization_id, site_id, kind text,                  -- resident|gym_member|visitor
  name, phone, unit_no text nullable,                        -- 동/호 (입주민)
  household_id uuid nullable, status text, ...)
member_passes(id, organization_id, member_id, facility_id, type,  -- 회원권/이용권
              starts_at, ends_at, remaining int, ...)

resources(id, organization_id, facility_id, name, kind, capacity, slot_minutes int, ...)  -- 예약 대상(레인/타석/룸/좌석)
reservations(
  id, organization_id, facility_id, resource_id, member_id, 
  starts_at, ends_at, status text,                          -- booked|checked_in|canceled|no_show
  payment_id fk nullable, source text, ...)

checkins(id, organization_id, member_id, facility_id, method text, at)      -- qr|face|nfc|manual
access_logs(id, organization_id, site_id, device_id, member_id nullable,
            direction text, method text, result text, at, raw jsonb)         -- 출입 기록
face_profiles(id, organization_id, member_id, provider text, external_ref text, status)  -- 안면인식(임베딩 원본은 벤더 보관, ref만)
payments(id, organization_id, member_id, amount, method, status, provider_ref, paid_at, meta jsonb)

inspections(id, organization_id, facility_id, template_id, inspector_id, status, scheduled_at, done_at)  -- 시설점검
inspection_items(id, inspection_id, label, result text, note, photo_file_id)
tickets(id, organization_id, site_id, reporter_member_id, category, title,   -- 민원
        body, status text, priority, assignee_id, sla_due_at, ...)
community_posts(id, organization_id, site_id, author_id, type, title, body, ...) -- 커뮤니티 운영 게시물
```

### B-9. AI · 자동화 · 리포트 — 상세는 [07](./07-ai-automation-notifications.md)
```sql
ai_threads(id, organization_id, user_id, title, context jsonb)
ai_messages(id, thread_id, role, content, created_at)
ai_runs(id, organization_id, thread_id, model, status, tokens_in, tokens_out, cost, ...)
ai_tool_calls(id, ai_run_id, tool, args jsonb, result jsonb, approved_by, executed_at)  -- 액션 감사
knowledge_docs(id, organization_id, source, title, uri, chunk_count, ...)               -- RAG 소스
embeddings(id, organization_id, doc_id, chunk text, vector vector(1536), meta jsonb)     -- pgvector
automations(id, organization_id, name, trigger jsonb, conditions jsonb, actions jsonb, enabled bool)
automation_runs(id, automation_id, status, input jsonb, output jsonb, at)
reports(id, organization_id, name, spec jsonb, schedule text, last_run_at)
kpi_snapshots(id, organization_id, site_id, metric text, value numeric, period, captured_at)
```

### B-10. 플랫폼 공통
```sql
audit_logs(id, organization_id, actor_id, action, target_type, target_id, before jsonb, after jsonb, ip, at)
files(id, organization_id, bucket, path, name, mime, size, uploaded_by, ...)  -- Supabase Storage
webhooks(id, organization_id, url, events text[], secret, enabled)
integrations(id, organization_id, provider, config jsonb, status)             -- hilink|face|door|pg
usage_meters(id, organization_id, metric, value, period)                      -- seat/AI 사용량 과금
```

---

## C. RLS(행 수준 보안) 정책 개요
```sql
-- 모든 테넌트 테이블에 적용되는 표준 정책 (예: tasks)
alter table tasks enable row level security;

create policy tenant_isolation on tasks
  using (organization_id = auth_org_id());     -- JWT claim/멤버십 기반 현재 테넌트

create policy read_scoped on tasks for select
  using (organization_id = auth_org_id()
     and has_permission('task.read', site_id));  -- 권한+스코프 함수 (06 문서)
```
`auth_org_id()`, `has_permission(perm, scope)` 는 SQL/PLpgSQL 헬퍼로 구현. 앱 서버(Service Role)는 RLS 우회 시 반드시 `organization_id` 명시.

---

## D. 인덱싱/성능
- 모든 테넌트 테이블: `(organization_id, ...)` 복합 인덱스 선두.
- `tasks(organization_id, status, due_at)`, `reservations(facility_id, starts_at)`, `access_logs(site_id, at)` 등 조회 패턴 기반.
- `embeddings`: `ivfflat`/`hnsw` 벡터 인덱스.
- 대용량 로그(`access_logs`,`audit_logs`,`activities`): 월 파티셔닝 고려.

---

## E. ERD (핵심 도메인, Mermaid)

```mermaid
erDiagram
  ORGANIZATIONS ||--o{ SITES : has
  ORGANIZATIONS ||--o{ MEMBERSHIPS : has
  ORGANIZATIONS ||--o{ ROLES : defines
  SITES ||--o{ FACILITIES : has
  SITES ||--o{ MEMBERS : registers
  USERS ||--o{ MEMBERSHIPS : joins
  MEMBERSHIPS ||--o{ MEMBERSHIP_ROLES : granted
  ROLES ||--o{ ROLE_PERMISSIONS : includes
  PERMISSIONS ||--o{ ROLE_PERMISSIONS : in

  ORGANIZATIONS ||--o{ PROJECTS : owns
  PROJECTS ||--o{ TASKS : contains
  TASKS ||--o{ TASK_DEPENDENCIES : links
  MEMBERSHIPS ||--o{ TASKS : assigned

  ORGANIZATIONS ||--o{ APPROVALS : processes
  APPROVALS ||--o{ APPROVAL_STEPS : has
  APPROVALS }o--|| TASKS : "linked (optional)"

  ORGANIZATIONS ||--o{ EVENTS : schedules
  EVENTS ||--o{ MEETING_NOTES : produces
  MEETING_NOTES ||--o{ ACTION_ITEMS : extracts
  ACTION_ITEMS }o--|| TASKS : "promoted to"

  ORGANIZATIONS ||--o{ CUSTOMERS : manages
  CUSTOMERS ||--o{ DEALS : has
  ORGANIZATIONS ||--o{ CONTRACTS : signs
  CONTRACTS ||--o{ SIGNATURES : requires

  FACILITIES ||--o{ RESOURCES : offers
  RESOURCES ||--o{ RESERVATIONS : booked
  MEMBERS ||--o{ RESERVATIONS : makes
  MEMBERS ||--o{ MEMBER_PASSES : holds
  MEMBERS ||--o{ CHECKINS : logs
  MEMBERS ||--o{ FACE_PROFILES : enrolls
  RESERVATIONS ||--o{ PAYMENTS : charges
  FACILITIES ||--o{ INSPECTIONS : audited
  INSPECTIONS ||--o{ INSPECTION_ITEMS : checks
  SITES ||--o{ TICKETS : receives

  ORGANIZATIONS ||--o{ AUTOMATIONS : runs
  ORGANIZATIONS ||--o{ AI_THREADS : hosts
  AI_THREADS ||--o{ AI_MESSAGES : contains
  AI_RUNS ||--o{ AI_TOOL_CALLS : executes
  ORGANIZATIONS ||--o{ NOTIFICATIONS : emits
  ORGANIZATIONS ||--o{ AUDIT_LOGS : records
```

> 위 ERD는 "통합 워크 그래프"의 핵심 관계를 보여줍니다: **회의 → 액션아이템 → 업무 → 결재**, **회원 → 예약/출입/결제**가 데이터 레벨에서 연결됩니다.
