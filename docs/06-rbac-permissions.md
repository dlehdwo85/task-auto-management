# 06. 권한체계 설계 (RBAC + ABAC + 멀티테넌시)

윤비서류의 "역할 고정·모듈 단위" 권한을 넘어, **역할(RBAC) × 스코프(조직/지점/시설/프로젝트) × 속성 정책(ABAC)** 의 3중 구조로 설계합니다.

## A. 개념 모델
```
User ──(Membership)── Organization
        └ MembershipRole( role, scope_type, scope_id )   ← 역할을 "어디에" 부여했는가
Role ──(RolePermission)── Permission( 'task.create', ... )
ResourcePolicy( subject, resource, action, effect )       ← 예외적 allow/deny (ABAC)
```
- **권한 판정** = RBAC 허용(역할이 권한 보유) **AND** 스코프 일치 **AND** ABAC deny 없음.
- 우선순위: **명시적 deny > 명시적 allow > 역할 기반 allow > 기본 거부**.

## B. 시스템 기본 역할 (템플릿, 테넌트가 커스터마이즈 가능)
| 역할 | 설명 | 대표 권한 |
|------|------|-----------|
| `owner` | 테넌트 소유자 | 전체 + 결제/삭제 |
| `org_admin` | 조직 관리자 | 사용자·권한·설정·연동 |
| `site_manager` | 지점/단지 관리자 | 해당 site 전 모듈 관리 |
| `facility_manager` | 시설 담당(예: 헬스장장) | 해당 facility 예약·회원·점검·결제 |
| `manager` | 팀장 | 팀 업무·결재 승인·리포트 |
| `member` | 일반 직원 | 본인 업무·결재 상신·조회 |
| `field_staff` | 현장 직원(강사·경비·미화) | 예약·체크인·점검·민원(모바일) |
| `finance` | 회계 | 비용·결제·정산·계약 |
| `guest` | 외부/제한 | 지정 리소스 읽기 |
| `member_user` | 회원/입주민(고객 포털) | 본인 예약·결제·민원 |

## C. 스코프 (Scoping) — 핵심 차별점
역할은 항상 **스코프에 바인딩**됩니다.
```
MembershipRole 예시:
  (홍길동, site_manager, scope=site,     scope_id=A단지)
  (김강사, facility_manager, scope=facility, scope_id=A단지-헬스장)
  (박대리, member,          scope=org,      scope_id=전체)
  (이과장, manager,         scope=project,  scope_id=리모델링PJ)
```
→ 위탁운영사가 **여러 단지·여러 시설**을 관리할 때, 사람마다 담당 범위를 정확히 제한.

## D. 권한 네임스페이스 (permissions)
```
<module>.<action>[.<qualifier>]
task.create | task.read | task.update | task.delete | task.assign
approval.submit | approval.approve | approval.delegate | approval.admin
reservation.read | reservation.create | reservation.checkin | reservation.override
member.read | member.write | member.export
payment.charge | payment.refund | payment.reconcile
access.control | face.enroll
report.view | kpi.view.finance | automation.manage
org.settings | user.manage | role.manage | integration.manage | audit.view
ai.use | ai.action.execute        ← AI가 대신 실행할 수 있는 액션 권한(사용자 위임)
```

## E. ABAC 규칙 (resource_policies) 예시
```
- 조건부 허용: finance 역할은 자기 site의 payment.refund 가능하되, 100만원 초과는 deny(→결재 필요)
- 시간 제한: field_staff 는 근무시간(08~22) 내에만 access.control
- 데이터 민감도: face_profiles 원본 조회는 org_admin + audit 남김
- 소유 기반: member 는 본인이 assignee/reporter 인 task 만 update
```
정책은 `subject_type(role|membership) × resource_type × action × condition(jsonb) × effect(allow|deny)` 로 표현.

## F. 구현 (Supabase RLS + 앱 계층)
```sql
-- 헬퍼: 현재 사용자가 특정 권한을 특정 스코프에서 갖는가
create function has_permission(perm text, res_site uuid default null,
                              res_facility uuid default null,
                              res_project uuid default null)
returns boolean language sql stable as $$
  select exists (
    select 1
    from membership_roles mr
    join role_permissions rp on rp.role_id = mr.role_id
    join permissions p on p.id = rp.permission_id
    where mr.membership_id = current_membership_id()
      and p.key = perm
      and (mr.scope_type = 'org'
        or (mr.scope_type='site'     and mr.scope_id = res_site)
        or (mr.scope_type='facility' and mr.scope_id = res_facility)
        or (mr.scope_type='project'  and mr.scope_id = res_project))
  )
  and not exists ( -- 명시적 deny 우선
    select 1 from resource_policies pol
    where pol.effect='deny' and pol.action=perm
      and pol.organization_id = auth_org_id()
      and policy_matches(pol, res_site, res_facility, res_project)
  );
$$;
```
- **1차 방어선**: DB RLS(테넌트 격리 + 권한). **2차**: 앱 서버 가드(액션별 `assertPermission`). **3차**: UI 렌더 가드(권한 없는 버튼 숨김).
- **감사**: 권한 변경·민감 액션은 `audit_logs`에 before/after 기록.

## G. AI 권한 위임 (중요)
- AI가 사용자를 대신해 액션(결재 상신·업무 생성·예약 취소)을 실행할 때, **실행 주체는 해당 사용자**로 간주 → 사용자의 권한 범위 내에서만 가능.
- 위험 액션(`ai.action.execute` 필요 + 승인 게이트)은 사람이 **명시 승인** 후 실행, `ai_tool_calls`에 `approved_by` 기록.

## H. 보안 부가
- 2FA/SSO(SAML·OIDC, Enterprise), 세션 관리, IP 허용목록(Enterprise), 데이터 보존/삭제 정책(개인정보), 안면/생체 데이터는 벤더 위임 + 참조만 저장(국내 개인정보보호법 고려).
