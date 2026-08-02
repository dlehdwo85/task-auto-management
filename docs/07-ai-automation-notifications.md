# 07. AI 구조 · 자동화 구조 · 알림 구조

## PART 1. AI 아키텍처

### 1-A. 설계 철학
윤비서류의 "기능별로 흩뿌린 AI"를 넘어, **하나의 AI 오케스트레이터(에이전트) + 도구(Tools) + 지식(RAG) + 가드레일(승인·감사)** 로 통합합니다. AI는 "무엇을 아느냐"가 아니라 "무엇을 **안전하게 실행**하느냐"로 신뢰를 얻습니다.

### 1-B. 레이어 구조
```
┌ UX: ⌘K / AI 패널 / 홈 브리핑 / 인라인 제안 ─────────────────┐
│ Orchestrator (Vercel AI SDK + Claude opus-5/sonnet-5)         │
│   ├ Intent 분류 · 계획(plan) · 도구 선택 · 스트리밍 응답        │
│   ├ Tools(툴콜):                                              │
│   │   read.*  (tasks,reservations,members,kpi...)   ← 조회     │
│   │   write.* (createTask, promoteActionItem, submitApproval, │
│   │            createReservation, assignTask...)   ← 실행       │
│   │   analyze.*(summarizeMeeting, prioritize, detectConflict)  │
│   ├ RAG: knowledge_docs + pgvector 임베딩 검색(근거 카드)       │
│   ├ Guardrails: 권한체크·PII 마스킹·승인 게이트·비용 상한       │
│   └ Memory: ai_threads / 조직 컨텍스트 / 사용자 선호            │
│ Audit: ai_runs · ai_tool_calls (입력·출력·승인·비용 전량 기록) │
└──────────────────────────────────────────────────────────────┘
```

### 1-C. 요구된 AI 기능 → 구현 방식
| 기능 | 구현 |
|------|------|
| **AI 업무추천** | 사용자 이력·업무량·마감 임박도 → 랭킹(툴 `read.tasks`+휴리스틱/LLM) |
| **AI 일정추천/자동생성** | 캘린더 빈 슬롯·업무 기한·이동 고려 → 이벤트 생성 제안(승인 후 `write.createEvent`) |
| **AI 회의요약** | STT(옵션)·메모 → 요약·결정·액션아이템 추출(`analyze.summarizeMeeting`), 액션→업무 승격 |
| **AI 업무분배** | 팀 업무량·역량 태그·스코프 → 담당자 추천/자동배정(`write.assignTask`, 승인옵션) |
| **AI 업무우선순위** | 마감·의존성·영향도·SLA → `ai_priority_score` 산정, 정렬 반영 |
| **AI 지연업무 감지** | 배치 잡: `due_at < now & status!=done` → 알림·에스컬레이션 |
| **AI 일정충돌 감지** | 참석자/리소스/예약 겹침 스캔 → 경고·대안 슬롯 제시 |
| **자동 리포트/KPI** | 스케줄 잡이 데이터 집계 → LLM이 서술형 요약 문장 생성 |
| **대화형 비서** | 자연어 → 계획→툴콜→근거와 함께 응답, 위험 액션 승인 게이트 |

### 1-D. 신뢰·안전 (B2B 필수)
- **근거 제시**: 모든 사실 응답에 출처(문서/레코드) 카드.
- **승인 게이트**: 상태 변경·전송·결제·삭제·상신 등은 사람 승인 후 실행.
- **권한 상속**: AI 액션은 요청 사용자의 권한 내에서만([06](./06-rbac-permissions.md) G).
- **감사·비용**: `ai_runs`(토큰·비용)·`ai_tool_calls`(액션) 전량 로깅, 테넌트별 사용량 상한/과금.
- **모델 전략**: 라우팅 — 요약/분류=경량(sonnet/haiku), 복잡 추론/계획=opus. 실패 시 폴백·재시도.
- **프라이버시**: PII 마스킹, 테넌트 데이터 격리(임베딩도 `organization_id` 스코프), 학습 미사용 옵트.

---

## PART 2. 자동화 구조 (No-code Automation Builder)

### 2-A. 모델: Trigger → Condition → Action (Zapier/Make 스타일, 내장)
```
automations(
  trigger:   { type:'event', event:'reservation.created' | 'schedule', cron:'0 9 * * *'
             | 'record.changed', table:'tasks', when:'status=done' }
  conditions:[ { field, op, value } , ... ]        # AND/OR 그룹
  actions:   [ { type:'create_task'|'send_notification'|'submit_approval'
               |'send_webhook'|'assign'|'ai_summarize'|'update_field', params } ]
)
```
### 2-B. 실행 엔진
- 이벤트 소스: DB 변경(Postgres 트리거→큐), 스케줄(Cron), 웹훅 인입, 도메인 이벤트.
- 러너: Edge Function/Inngest가 `automations` 평가 → 액션 실행 → `automation_runs` 기록(멱등·재시도).
- 안전장치: 무한루프 방지(depth 제한), 레이트리밋, 테스트 실행(`/automations/{id}/test`), 버전/롤백.

### 2-C. 사전 제공 템플릿(레시피)
- "회의 종료 → 회의록 미작성 시 담당자 알림"
- "시설점검 이상 발견 → 민원 티켓 + 담당자 배정 자동"
- "회원권 만료 D-7 → 회원에게 안내 + 영업 담당 업무 생성"
- "결재 24시간 미승인 → 상급자 에스컬레이션"
- "예약 노쇼 → 회원 상태 태깅 + 패스 차감 룰"
- "매주 월 9시 → 지점별 KPI 리포트 자동 생성·발송"

---

## PART 3. 알림 구조

### 3-A. 파이프라인
```
Event → Notification Router → (사용자 선호/근무시간 필터) → Channel Fan-out
                                                          ├ In-app(Realtime)
                                                          ├ Push(웹/모바일 PWA)
                                                          ├ Email
                                                          ├ Kakao 알림톡/SMS (옵션)
                                                          └ Webhook/Slack (옵션)
```
### 3-B. 데이터
- `notifications`(개별 수신), `notification_prefs`(카테고리별 채널·방해금지 시간대).
- 카테고리: `mention`, `assignment`, `approval`, `reservation`, `payment`, `inspection`, `ticket`, `ai_briefing`, `system`.

### 3-C. 정책 (윤비서 개선점: 알림 과부하 방지)
- **묶음(Digest)**: 저우선 알림은 시간대별 묶음 발송.
- **우선순위**: 긴급(에스컬레이션·SLA 임박)은 즉시·다채널, 일반은 in-app 우선.
- **방해금지**: 근무시간/야간 무음(현장 강사·경비 교대 고려).
- **채널 폴백**: in-app 미확인 N분 → push → email 순 에스컬레이션.
- **읽음/액션 추적**: 알림에서 바로 승인·완료 등 액션(딥링크 `workable`).
- **AI 브리핑**: 매일 아침 개인화 요약 1건으로 산발 알림 대체(오늘 할 일·지연·충돌).

### 3-D. 실시간 채널
Supabase Realtime `org:{id}:notifications:{userId}` 구독 → 배지·토스트 즉시 반영, 읽음 동기화.
