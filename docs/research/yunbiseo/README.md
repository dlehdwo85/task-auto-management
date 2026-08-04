# 윤비서 화면 증빙 · 이미지 분석 폴더

대표님이 제공하는 **윤비서 실제 화면 캡처**를 기능별로 저장하고, 각 이미지에 대한 분석을 같은 이름의 Markdown으로 작성하는 공간입니다.

## 폴더 구조
```
docs/research/yunbiseo/
├─ screenshots/     # 분류 전 임시 업로드(나중에 기능 폴더로 이동)
├─ landing/         # 랜딩/소개/체험 버튼
├─ dashboard/       # 통합 대시보드
├─ tasks/           # 할 일 / 칸반보드
├─ calendar/        # 일정 관리
├─ meeting/         # 미팅 / 회의록
├─ project/         # 프로젝트 관리
├─ crm/             # 고객관리 / 리드관리
├─ sales/           # 영업 진행상태 / 매출 / 입금
├─ estimate/        # 견적서
├─ contract/        # 계약 / 전자서명
├─ payment/         # 입금 / 결제
├─ ai-assistant/    # AI 비서 대화
├─ automation/      # 자동화(이메일·견적·계약·반복)
└─ mobile/          # 모바일 레이아웃
```

## 이미지 파일명 규칙
```
<기능>-<화면>-<번호>.png     (소문자, 하이픈, 공백/한글 금지)
예) dashboard-main.png
    dashboard-main-mobile.png
    crm-list.png · crm-detail.png · crm-create-modal.png
    tasks-kanban.png · tasks-detail.png
    ai-assistant-chat-01.png
```
- 같은 화면의 확대/부분은 `-detail`, `-modal`, `-empty`, `-filter` 등 접미사 사용.
- 모바일은 `-mobile` 접미사 또는 `mobile/` 폴더 사용.

## 분석 문서 규칙 (1이미지 = 1 Markdown, 같은 이름)
```
dashboard/dashboard-main.png   ← 대표님이 넣는 캡처
dashboard/dashboard-main.md    ← 제가 작성하는 분석
```
분석 md는 이 폴더의 [`_IMAGE-ANALYSIS-TEMPLATE.md`](./_IMAGE-ANALYSIS-TEMPLATE.md) 구조를 따릅니다.
각 분석 문서에는 반드시 아래를 포함합니다:
화면에서 직접 읽을 수 있는 문구 / 메뉴명 / 버튼명 / 표 컬럼 / 카드 및 KPI / 상태값 / 필터 /
사용자 행동 / 연결되는 다음 화면 / DAGYM ERP 적용 아이디어 / 확실하지 않은 부분.

## 캡처 제공 방법 (택1)
1. **Git**: 이 세션에서 대표님이 캡처를 각 기능 폴더에 커밋 → 제가 pull 후 분석.
2. **붙여넣기/업로드**: 대화창에 이미지를 첨부하거나 텍스트로 화면 내용을 붙여넣기 → 제가 해당 폴더에 `.md`로 정리(캡처 파일은 대표님이 나중에 커밋).
3. **채워진 evidence 템플릿**: [`../yunbiseo-evidence-template.md`](../yunbiseo-evidence-template.md)를 채워서 전달.

## 사실/추정 표기 (필수)
분석 시 모든 항목에 표식을 답니다: `[F]`사실(화면에서 직접 읽음) · `[G]`추정 · `[?]`미확인 · `[-]`해당없음.
**사실과 추정을 절대 섞지 않습니다.**
