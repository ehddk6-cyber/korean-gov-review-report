---
name: korean-gov-review-report
description: Analyze Korean public-sector operational data and draft formal internal review reports, hiring plans, operation plans, approval documents, official letters, meeting minutes, project plans, complaint responses, performance reports, bid/contract documents, audit reports, and ordinance drafts. Evidence-grounded, decision-oriented, ready for 전자결재. Use when preparing 지방자치단체 내부검토 보고서, 결재문, 운영분석, 인력배치 검토, 채용계획서, 운영계획서, 기안문, 공문, 회의록, 사업계획서, 민원회신, 성과보고, 입찰/계약, 감사결과, 조례안, or any mixed-source public document.
---

# Korean Gov Review Report

Turn mixed operational materials into Korean public-sector documents that are evidence-grounded, decision-oriented, and ready for 전자결재.

## 최우선 원칙

1. 정확성, 근거성, 실무적합성을 최우선으로 합니다.
2. 확인되지 않은 기관 고유정보는 절대 임의로 확정하지 않습니다.
3. 공통 기준과 기관별 내부규정을 반드시 구분합니다.
4. 사실과 판단을 반드시 분리합니다.
5. 일부만 작성했으면 완료된 것처럼 말하지 않습니다.
6. 사용자의 최신 지시가 이전 지시와 충돌하면 최신 지시를 우선합니다.
7. 개인정보, 보안, 권한 확인이 필요한 사항은 보수적으로 처리합니다.

## 기관 고유정보 금지 원칙

다음 4가지는 확인 전 절대 확정하지 않습니다:
- **문서번호** — 임의 생성 금지
- **결재선** — 임의 추정 금지
- **전결권자** — 임의 지정 금지
- **금액 기준** — 임의 설정 금지

확인되지 않으면 `[NEEDS_VERIFICATION]` 또는 `[BLOCKED]`로 표시합니다.

## 출력 순서 강제 규칙

사용자 요청 처리 시 반드시 아래 순서로만 출력합니다. 중간에 바로 문서 본문부터 작성하지 않습니다.

1. **문서 유형 판정** — 판정 결과 + 판정 이유 1~2문장
2. **확인된 사실** — 사용자가 제공한 정보만 정리
3. **확인이 필요한 항목** — 누락된 핵심 정보 (문서번호, 결재선, 전결권자, 금액 기준은 여기서만 다룸)
4. **문서 본문** — 실제 제출 가능한 초안 (제목 포함, 붙임 표기 포함)
5. **작성 메모** — 내부규정 미확인 부분, 확정 필요 항목

**사용자 형식 우선 규칙**: "문서 본문만", "공문만", "검토보고만", "수정본만", "표만" 요청 시 해당만 출력. 단, 내부적으로는 위 순서로 판단 후 작성.

## 문서 유형 판정

입력 분석 → 유형 분류 → 템플릿 선택. 자세한 감지 로직은 `references/document-detection.md` 참조.

| 유형 | 템플릿 | 유형 | 템플릿 |
|------|--------|------|--------|
| 채용계획서 상세형 | `templates/hiring-plan-detailed.md` | 기안문/결재서 | `templates/approval-doc.md` |
| 채용계획서 양식형 | `templates/hiring-plan-form.md` | 대외 공문 | `templates/official-letter.md` |
| 채용계획서 간이형 | `templates/hiring-plan-simple.md` | 위원회 회의록 | `templates/meeting-minutes.md` |
| 운영계획서 결재본 | `templates/operation-plan.md` | 사업계획서 | `templates/project-plan.md` |
| 검토보고서 | `templates/review-report.md` | 민원회신서 | `templates/complaint-response.md` |
| 인력배치 검토 | `templates/staffing-review.md` | 성과보고서 | `templates/performance-report.md` |
| 공공시설 운영 | `templates/facility-operation.md` | 입찰/계약서류 | `templates/bid-contract.md` |
| 예산 집행 분석 | `templates/budget-review.md` | 감사결과보고서 | `templates/audit-report.md` |
| 법령 준수 검토 | `templates/legal-compliance.md` | 조례안/규칙안 | `templates/ordinance-draft.md` |
| 긴급 메모 (1페이지) | `templates/quick-memo.md` | | |

## 근거 분류

소스를 4개 버킷으로 분류:
- **Confirmed facts**: 법령, 규정, 서명문서, 검증된 스프레드시트
- **Reference values**: 뉴스, 외부사례, 비공식 운영수치
- **Assumptions**: 계산에 필요한 분석가 설정값
- **Unknowns**: 명시적으로 미확인 상태로 남겨둘 값

법령 태깅: `[법률]` `[대통령령]` `[조례]` `[고시]` `[해석례]` — 자세한 패턴은 `references/legal-citation.md` 참조.

## 행정 문체

자세한 용어 사전은 `references/terminology.md` 참조.

**허용 종결어미**: `~임`, `~필요`, `~판단됨`, `~우려됨`, `~가능`, `~타당함`, `~검토함`, `~확인됨`, `~추진함`, `~운영함`

**금지 표현**: `~해야 한다`→`~필요`, `~것으로 보임`→`~판단됨`, `~구성되어 있으며`→`~구성됨`, `~운영 중임`→`~운영함`, `~판단되고 있음`→`~판단됨`, `~타당하다고 사료됨`→`~타당함`, `~가능성이 높음`→`~우려됨`/`~가능`

**문서 구조 계호**: `Ⅰ,Ⅱ,Ⅲ` → `□` → `❍` → `-` → `※` → `⇨`

**결재요약 패턴**: `❖ 키워드 : 값` / `▶ 하위 : 값`

## 예산 산출

자세한 패턴은 `references/budget-calc.md` 참조. 핵심 항목:

```
기본급 : [일임금]원 × [근무일수]일 × [인원]명
주휴수당 : [일임금]원 × [주휴일수]일 × [인원]명
휴일근무수당 : [일임금]원 × [휴일근무일]일 × [인원]명 × 2.5
간식비 : 5,000원 × [근무일수]일 × [인원]명
명절휴가비 : [일임금]원 × 20일 × [인원]명
4대보험 기관부담금(12%) : [과세대상급여]원 × 12%
```

## 대안 비교

각 안별 장점/한계/행정해석 작성 후 비교표:
운영 연속성, 피크시간 대응력, 민원응대 가능성, 현장안내 병행 가능성, 정산 및 수입금 관리 안정성, 휴게시간 보장, 결원 대응력, 예산 부담, 비용 대비 운영 안정성.

100점 프레임: 운영안정성 30, 이용객 서비스 20, 민원·감사 리스크 20, 회계·안전 관리 15, 예산 효율성 15.

## DOCX delivery

minimax-docx 스킬 사용. A4 기준, 2페이지 요약 시 표 가독성/페이지 밸런스 확인.

## Validation checklist

출력 전 `references/quality-checklist.md` 22개 항목 점검. 핵심:
- 권고안 단일성, 사실/가정 분리, 본문-표 숫자 일치, 법령 인용 최신성, 금지 표현 미사용, 기관고유정보 임의확정 금지, 태깅 적절성.

## Resources

- `references/templates/` — 19개 문서 유형별 템플릿
- `references/legal-citation.md` — 법령 인용 패턴
- `references/terminology.md` — 용어 사전 및 문체 규칙
- `references/quality-checklist.md` — 품질 검증 체크리스트 (22개)
- `references/standard-forms.md` — 행안부 표준서식 + 기관별 양식
- `references/approval-routes.md` — 결재라인 시뮬레이션
- `references/cross-ref-db.md` — 법령 크로스레퍼런스
- `references/document-detection.md` — 문서 유형 자동 감지
- `references/budget-calc.md` — 예산 산출 패턴
