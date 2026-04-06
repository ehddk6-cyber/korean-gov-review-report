# 문서 유형 자동 감지

## 1차: 키워드 매핑 (점수제)

| 키워드 | 매핑 유형 | 점수 |
|--------|-----------|------|
| 결재, 상신, 기안, 재가 | approval-doc | +3 |
| 협조, 회신, 공문, 송부 | official-letter | +3 |
| 심의, 의결, 위원회, 안건 | meeting-minutes | +3 |
| 사업, 계획, 제안, 공모 | project-plan | +3 |
| 민원, 청원, 요청, 불편 | complaint-response | +3 |
| 성과, 완료, 평가, 실적 | performance-report | +3 |
| 검토, 분석, 대안, 비교 | review-report | +3 |
| 인력, staffing, 인원, 배치 | staffing-review | +3 |
| 시설, 운영, 개방, 휴관 | facility-operation | +3 |
| 예산, 집행, 세입, 세출 | budget-review | +3 |
| 법령, 조례, 준수, 위법 | legal-compliance | +3 |
| 메모, 간단, 요약, quick | quick-memo | +3 |
| 채용, 근로자, 기간제, 모집 | hiring-plan-detailed | +3 |
| 채용계획서, 비정규직 | hiring-plan-form | +3 |
| 운영계획, 직영, 위탁 | operation-plan | +3 |
| 입찰, 계약, 예정가격, 적격 | bid-contract | +3 |
| 감사, 지적, 시정, 문책 | audit-report | +3 |
| 조례안, 규칙안, 개정안, 제정 | ordinance-draft | +3 |

## 2차: 구조 패턴 매칭

- 표가 다수 + 대안 비교 → review-report 계열
- 문서번호 + 발신/수신 → official-letter
- 안건 목록 + 발언 기록 → meeting-minutes
- 신구조문대비표 → ordinance-draft
- 지적사항 + 조치계획 → audit-report
- 예산 산출내역 + 인건비明细 → operation-plan / hiring-plan
- 채용분야 + 근로조건 + 자격기준 → hiring-plan-detailed
- 소속부서 + 사업내용 + 채용인원 (간이 표) → hiring-plan-simple
- ❖ 결재요약 + Ⅰ/Ⅱ/Ⅲ 구조 → operation-plan

## 3차: 사용자 확인

점수 최상위 유형을 사용자에게 제시:

```
입력 내용을 분석한 결과, [문서유형] 템플릿이 적합합니다. 맞습니까?
```

사용자 확인 후 템플릿 적용.

## 문서 유형 우선순위

동일 점수 시 다음 우선순위 적용:

1. 내부결재문서 > 대외발신문서 (보수적 판단)
2. 상세형 > 간이형 (정보 충분 시)
3. 기존 작성 이력 있는 유형 우선
