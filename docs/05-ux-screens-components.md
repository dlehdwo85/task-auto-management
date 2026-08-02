# 05. 화면 설계 · 컴포넌트 설계

## A. 디자인 시스템 원칙 (Notion·Linear·Slack·Mixpanel 수준)
- **속도 우선**: 낙관적 업데이트, 스켈레톤, 프리페치, 100ms 상호작용.
- **키보드 우선**: `⌘K` 커맨드 팔레트가 앱의 중심(생성·이동·검색·AI 호출).
- **밀도 조절**: Comfortable/Compact 토글, 뷰 전환(리스트·보드·간트·캘린더·테이블).
- **일관성**: shadcn/ui + 디자인 토큰(색·간격·타이포·radius), 라이트/다크.
- **접근성**: WCAG AA, 포커스 링, ARIA, 키보드 내비.
- **반응형**: 데스크톱(관리) / 모바일 PWA(현장) 분리 설계.

### 디자인 토큰 (요약)
```
color: brand / neutral(1..12) / semantic(success,warn,danger,info)
space: 4,8,12,16,24,32   radius: sm8/md12/lg16   shadow: sm/md/lg
type : Pretendard, mono=JetBrains; scale 12/14/16/20/24/32
```

---

## B. 주요 화면 (와이어프레임 개요)

### B-1. 홈 (My Work) — 개인화 대시보드
```
┌ 상단바: 조직▾  ⌘K검색  ＋빠른생성  🔔  🤖  프로필 ─────────────┐
├ 좌 GNB ┆  👋 좋은 아침, ○○님   [오늘 · 이번주 토글]            │
│        ┆  ┌ 오늘 할 일 (AI 우선순위 정렬) ─────┐ ┌ 결재 대기 ─┐ │
│        ┆  │ ▢ 긴급  시설점검 3건            │ │ 3건 승인    │ │
│        ┆  │ ▢ 높음  회원 상담 콜백          │ └───────────┘ │
│        ┆  └──────────────────────────────┘ ┌ 오늘 일정 ──┐ │
│        ┆  ┌ AI 브리핑: "지연 2건·일정충돌 1건 감지" ▸조치 │ │ 10:00 회의 │ │
│        ┆  └────────────────────────────────────────┘ └──────────┘ │
└────────┴──────────────────────────────────────────────────────────┘
```
- **AI 브리핑 카드**: 지연/충돌/추천을 요약, "조치" 클릭 시 AI가 대응안 제시.
- 위젯은 드래그로 재배치, 역할별 기본 프리셋.

### B-2. 업무 보드/리스트
- 뷰 스위처(리스트·칸반·간트·캘린더·테이블), 그룹핑(담당·상태·프로젝트·site).
- 인라인 편집(제목·담당·기한 클릭 편집), 다중선택 대량액션, DnD 상태변경(낙관적).
- 우측 패널: 태스크 상세(설명·서브태스크·의존성·댓글·활동·AI 요약).

### B-3. 전자결재
- 3-분할: 결재함(inbox/drafts/sent/done) · 문서 리스트 · 문서 상세(결재선 시각화, 단계별 상태, 전결/대결 배지).
- 기안 작성: 양식 선택 → 폼(RHF+Zod) → 결재선 빌더(직급/조직 규칙 자동 추천 + AI 추천).

### B-4. 회의록 (AI)
- 실시간 메모 에디터 + "요약 생성" → AI 요약·결정사항·**액션아이템**.
- 액션아이템 → 원클릭 "업무로 승격"(담당·기한 지정), 참석자에게 알림.

### B-5. 현장 운영 (예약 캘린더)
- 리소스 타임라인(레인/타석/룸/좌석 × 시간축), 드래그로 예약 생성.
- 회원 검색·회원권 확인·결제 연동, 노쇼/체크인 상태.

### B-6. 회원/입주민 360
- 프로필 헤더(사진·연락처·동호수/회원권) + 탭(예약·출입기록·결제·상담·민원·문서).

### B-7. 시설 점검 (모바일)
- 체크리스트 카드, 항목별 정상/이상 + 사진 촬영, 이상 시 → 민원/업무 자동 생성.

### B-8. 리포트/KPI
- KPI 타일 + 트렌드 스파크라인, 퍼널(가입→예약→결제), 이상탐지 하이라이트, 자동 요약 문장.

### B-9. AI 비서 (전역 패널)
- 우측 슬라이드 패널 또는 ⌘K → 대화. 근거(출처 카드) 표시, 액션 제안 시 **승인 버튼**, 실행 결과 인라인.

---

## C. 컴포넌트 아키텍처

### C-1. 계층
```
components/
├ ui/           # shadcn 원자 (Button, Input, Dialog, Popover, Command, ...)
├ primitives/   # 확장 원자 (DataTable, KanbanBoard, GanttChart, Calendar,
│               #  ResourceTimeline, CommandPalette, RichEditor, FileDropzone)
├ patterns/     # 조합 (EntityHeader, DetailPanel, FilterBar, ViewSwitcher,
│               #  ActivityTimeline, CommentThread, ApprovalLine, KpiTile,
│               #  AIAssistantPanel, NotificationList, EmptyState)
└ features/     # 도메인 (TaskBoard, ApprovalForm, MeetingNotes, ReservationGrid,
                #  MemberProfile, InspectionChecklist, DealPipeline, ...)
```

### C-2. 핵심 재사용 컴포넌트 (워크 그래프가 만든 재사용)
| 컴포넌트 | 역할 | 재사용처 |
|----------|------|----------|
| `<EntityHeader>` | 제목·상태·담당·태그·액션 | task/approval/deal/ticket/member |
| `<DetailPanel>` | 우측 상세 슬라이드 | 전 모듈 |
| `<CommentThread>` | 코멘트·멘션 | 전 모듈(polymorphic workable) |
| `<ActivityTimeline>` | 활동 로그 | 전 모듈 |
| `<ViewSwitcher>` + `<SavedViews>` | 뷰/필터 저장 | 리스트형 모듈 |
| `<FilterBar>` | 필터·정렬·검색 | 리스트형 모듈 |
| `<AIActionCard>` | AI 제안+승인 | 전역 |
| `<StatusBadge>`/`<PriorityBadge>` | 상태 표시 | 전 모듈 |

### C-3. 상태·데이터 규약
- 서버 상태: **React Query** (키: `['tasks', orgId, filters]`), 낙관적 업데이트 + 롤백.
- UI 상태: **Zustand**(패널 open, 뷰 설정, 커맨드 팔레트).
- 폼: **RHF + Zod**(스키마 = API 스키마 재사용).
- 데이터 페칭: RSC에서 초기 로드 → 클라이언트 React Query hydrate.
- 실시간: Supabase Realtime 구독 → 쿼리 캐시 무효화.

### C-4. 성능
- 라우트 코드 스플리팅, 무거운 뷰(간트/타임라인) 지연 로드, 리스트 가상화(TanStack Virtual), 이미지 최적화(next/image), 엣지 캐싱.

### C-5. 국제화/현지화
- `next-intl`, 기본 ko-KR, 통화/시간대 site 단위. 카피는 존댓말 톤.
