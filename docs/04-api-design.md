# 04. API 설계

## A. 원칙
- **주 통신**: Next.js **Server Actions** (내부 UI 뮤테이션) + **Route Handlers**(`/api/v1/*`, 외부/모바일/웹훅).
- **읽기**: React Query가 Route Handler 또는 Supabase 클라이언트(RLS 적용) 직접 호출.
- **스타일**: RESTful + 리소스 중심, 커서 페이지네이션, 표준 에러 포맷.
- **버저닝**: `/api/v1`. 하위호환 깨질 때만 `v2`.
- **인증**: 세션(쿠키, Supabase Auth) 또는 `Authorization: Bearer <api_key>`(외부).
- **테넌시**: 모든 요청은 현재 `organization_id` 컨텍스트에서 실행(헤더 `X-Org-Id` 또는 세션). RLS로 격리 이중 보증.
- **검증**: 입력/출력 **Zod 스키마**, OpenAPI 3.1 자동 생성.

## B. 공통 규약
```
GET    /api/v1/{resource}            목록 (필터·정렬·커서)
POST   /api/v1/{resource}            생성
GET    /api/v1/{resource}/{id}       단건
PATCH  /api/v1/{resource}/{id}       부분 수정
DELETE /api/v1/{resource}/{id}       소프트 삭제
POST   /api/v1/{resource}/{id}/{action}   도메인 액션(예: approve, promote)
```

**목록 응답**
```json
{ "data": [ ... ],
  "page": { "next_cursor": "eyJ...", "has_more": true, "total_estimate": 1240 } }
```
**에러 포맷 (RFC 9457 Problem Details 기반)**
```json
{ "type":"/errors/validation", "title":"Invalid request",
  "status":422, "detail":"due_at must be in the future",
  "errors":[{"field":"due_at","code":"future"}], "trace_id":"..." }
```
공통: 커서 페이지네이션, `?fields=`(부분응답), `?include=`(연관 확장), `Idempotency-Key`(POST 결제/생성), `429` 레이트리밋(`RateLimit-*` 헤더).

## C. 도메인별 엔드포인트 (대표)

### C-1. 워크 코어
```
GET   /api/v1/tasks?status=doing&assignee=me&site=..&cursor=..
POST  /api/v1/tasks
PATCH /api/v1/tasks/{id}                     # 상태·담당·기한 변경
POST  /api/v1/tasks/{id}/comments
POST  /api/v1/tasks/bulk                      # 대량 상태변경(보드 DnD)
GET   /api/v1/projects/{id}/board            # 칸반 집계
GET   /api/v1/saved-views?module=tasks
```
### C-2. 전자결재
```
POST  /api/v1/approvals                       # 기안(양식+결재선)
POST  /api/v1/approvals/{id}/submit
POST  /api/v1/approvals/{id}/steps/{stepId}/approve   # 승인
POST  /api/v1/approvals/{id}/steps/{stepId}/reject
POST  /api/v1/approvals/{id}/delegate         # 대결/위임
GET   /api/v1/approvals?box=inbox|drafts|sent|done
```
### C-3. 캘린더·회의
```
GET   /api/v1/events?from=..&to=..&site=..
POST  /api/v1/events
POST  /api/v1/meeting-notes/{id}/summarize    # AI 회의요약(비동기 job)
POST  /api/v1/action-items/{id}/promote       # → task 승격
```
### C-4. CRM·계약
```
GET   /api/v1/customers ; POST /api/v1/deals ; PATCH /api/v1/deals/{id} (stage 이동)
POST  /api/v1/contracts/{id}/send-signature   # 전자서명 요청
POST  /api/v1/webhooks/sign/{provider}        # 서명 콜백(수신)
```
### C-5. 현장 운영 (차별화)
```
# 예약
GET   /api/v1/facilities/{id}/availability?date=..     # 슬롯 가용성
POST  /api/v1/reservations                              # 예약(Idempotency-Key)
POST  /api/v1/reservations/{id}/check-in
POST  /api/v1/reservations/{id}/cancel
# 회원/입주민
GET   /api/v1/members?kind=resident|gym_member&site=..
POST  /api/v1/members/{id}/passes                       # 회원권 발급
# 출입/안면
POST  /api/v1/access/events                             # 단말→서버 출입 이벤트 수집
POST  /api/v1/members/{id}/face-enroll                  # 안면 등록(벤더 위임)
# 결제
POST  /api/v1/payments                                  # 결제 생성(Idempotency-Key)
POST  /api/v1/webhooks/pg/{provider}                    # PG 결제 콜백
# 점검/민원
POST  /api/v1/inspections ; PATCH /api/v1/inspections/{id}
POST  /api/v1/tickets ; POST /api/v1/tickets/{id}/assign
```
### C-6. AI · 자동화 · 리포트
```
POST  /api/v1/ai/threads/{id}/messages         # 스트리밍(SSE), 툴콜 포함
POST  /api/v1/ai/actions/{callId}/approve      # 위험 액션 승인 게이트
GET   /api/v1/ai/threads/{id}
POST  /api/v1/automations ; POST /api/v1/automations/{id}/test
GET   /api/v1/reports/{id}/run ; GET /api/v1/kpi?metric=..&period=..
```
### C-7. 플랫폼/관리
```
POST  /api/v1/orgs/{id}/invitations
POST  /api/v1/orgs/{id}/roles ; PATCH /api/v1/memberships/{id}/roles
GET   /api/v1/audit-logs?from=..&actor=..
POST  /api/v1/webhooks ; GET /api/v1/webhooks/{id}/deliveries
GET   /api/v1/openapi.json                     # OpenAPI 스펙
```

## D. 실시간 (Realtime)
- Supabase Realtime 채널: `org:{id}:tasks`, `org:{id}:channel:{cid}`, `org:{id}:notifications`, `site:{id}:reservations`.
- 알림·채팅·보드 이동·예약 현황을 실시간 반영. AI 응답은 SSE 스트리밍.

## E. 비동기 작업 (Jobs)
- 큐(Supabase Cron/Edge 또는 Inngest): `meeting.summarize`, `report.generate`, `kpi.snapshot`, `overdue.detect`, `conflict.detect`, `automation.run`, `webhook.deliver`, `payment.reconcile`.
- 각 잡은 멱등, 재시도(지수 백오프), 결과를 `*_runs` 테이블에 감사.

## F. 웹훅 (Outbound)
- 이벤트: `task.completed`, `approval.approved`, `reservation.created`, `payment.paid`, `member.checked_in` 등.
- 서명: `X-Signature: hmac-sha256`, 재시도/DLQ, `webhook_deliveries` 감사.

## G. 외부 연동 어댑터 (Anti-corruption Layer)
| 연동 | 방향 | 방식 |
|------|------|------|
| 하이링크 | 양방향 | REST/웹훅, 입주민·공지·예약 동기화 |
| 안면인식 | 인바운드 | 단말 SDK → `/access/events`, 벤더에 임베딩 위임 |
| 출입 컨트롤러 | 양방향 | 디바이스 API, 개폐 명령/이벤트 |
| PG(결제) | 양방향 | 결제창 + 웹훅 콜백 |
| 주차 | 인바운드 | 차량 입출차 이벤트 |
> 모든 외부 연동은 `integrations` 설정 + 어댑터 모듈로 격리해 코어 도메인 오염 방지.
