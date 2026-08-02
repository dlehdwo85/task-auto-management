# 윤비서 실사이트 조사 — 접근 상태 보고 (BLOCKED)

**작성 일시:** 2026-08-02 13:22 UTC
**결론:** 이 실행 환경의 **아웃바운드 네트워크 정책(egress policy)** 이 대상 두 호스트를 차단하여, 요청하신 라이브 브라우저 조사(접속·클릭·캡처·네트워크 분석)를 **수행하지 못했습니다.** 사실을 추정으로 대체하지 않기 위해, 조사 결과 문서(`01-analysis-yunbiseo.md`)를 실측 내용으로 교체하는 작업은 **보류**합니다.

---

## 1. 요청 대상 URL
| # | URL | 목적 |
|---|-----|------|
| 1 | https://www.yunaisolution.com/ | 윤자동/윤비서 공식 소개 |
| 2 | https://yunbiseo-demo.vercel.app/ | 윤비서 체험 데모 |

## 2. 시도한 접근 경로 (3가지, 모두 차단)
| 경로 | 방법 | 결과 |
|------|------|------|
| A. 헤드리스 브라우저 | Playwright + Chromium(사전설치) → HTTPS_PROXY 경유 | `net::ERR_TUNNEL_CONNECTION_FAILED` (프록시 CONNECT 403) |
| B. curl 직접 | `curl https://…` | `curl: (56) CONNECT tunnel failed, response 403` |
| C. WebFetch 도구 | 별도 egress 경로 | `HTTP 403 Forbidden` |

## 3. 정책 거부 증빙 (프록시 로그, 원문)
`$HTTPS_PROXY/__agentproxy/status` → `recentRelayFailures`:
```json
{ "kind": "connect_rejected",
  "detail": "gateway answered 403 to CONNECT (policy denial or upstream failure)",
  "host": "www.yunaisolution.com:443" }
{ "kind": "connect_rejected",
  "detail": "gateway answered 403 to CONNECT (policy denial or upstream failure)",
  "host": "yunbiseo-demo.vercel.app:443" }
```
> 에이전트 프록시 README 명시: *"403/407 = 대상 호스트가 조직의 egress 정책상 허용되지 않음. 우회하지 말고 보고할 것."* → 정책 준수하여 우회 시도하지 않음.

## 4. 접근 가능 / 불가능 범위 구분
| 구분 | 상태 |
|------|------|
| ✅ 접근 가능 | GitHub(스코프 내), npm/pypi 등 개발 레지스트리, WebSearch(검색 API) |
| ❌ 접근 불가 | `yunaisolution.com`, `yunbiseo-demo.vercel.app` (및 대부분의 일반 외부 웹) — **환경 네트워크 정책 차단** |

## 5. 확인한 것 / 추정 / 미확인 (엄격 구분)
- **직접 확인한 사실:** 두 호스트 모두 3개 경로에서 정책 403으로 차단됨(위 증빙). 랜딩·데모의 실제 화면/메뉴/기능은 **1건도 확인하지 못함**.
- **추정:** 없음(추정으로 대체하지 않음).
- **미확인:** 랜딩 문구, 체험 버튼, 사이드바 메뉴, 대시보드, 각 기능 화면, AI 비서 대화, API 호출, 콘솔/네트워크 오류, 모바일/데스크톱 레이아웃 — **전부 미확인.**

## 6. 이 차단을 해제하는 방법 (택 1, 사용자 조치 필요)
차단은 코드로 우회할 수 없고 **환경 설정**의 문제입니다. 아래 중 하나가 필요합니다.

1. **환경 네트워크 정책 변경(권장):** Claude Code on the web에서 이 세션 환경의 네트워크 정책을 외부 웹 접근이 허용되는 정책으로 변경(또는 두 호스트를 허용목록에 추가). 문서: https://code.claude.com/docs/en/claude-code-on-the-web · 관리자 설정에서 조정 가능. → 이후 재요청 시 Playwright로 전체 조사(스크린샷·메뉴 클릭·네트워크 캡처) 수행.
2. **자료 직접 제공:** 데모의 화면 캡처(사이드바/대시보드/각 메뉴), 화면 녹화, 또는 메뉴/버튼 텍스트를 붙여넣기. → 실측 기반 분석 가능.
3. **동일 계정의 다른 환경/로컬에서 재실행:** 외부 웹이 열린 환경에서 이 작업 재지시.

## 7. 별도 확인 필요 — DAGYM ERP 비교
요청하신 "윤비서 ↔ 현재 DAGYM ERP" 기능 비교표 작성을 위해서는 **DAGYM ERP의 현재 기능/코드**가 필요합니다.
- 현재 세션 스코프 리포지토리는 `dlehdwo85/task-auto-management` **한 곳**이며 비어 있습니다(커밋 없음). DAGYM ERP 코드가 여기 없습니다.
- 필요: DAGYM ERP 리포지토리명(있다면 세션에 추가) **또는** 현재 ERP의 기능 목록/화면/DB 개요.

## 8. 현재까지의 산출물 처리 방침
- 기존 `01-analysis-yunbiseo.md`의 "전문가 재구성" 분석은 **삭제하지 않되, 상단에 '미검증·실측 대기' 배너**를 부착하여 승인된 기획이 아님을 명시(사용자 지시대로 "참고자료"로만 유지).
- 네트워크 허용 또는 자료 제공 후, 실측 결과로 **전면 교체**하고 변경 이력에 "무엇이 잘못된 가정이었는지" 명시 예정.
