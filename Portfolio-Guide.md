# Deposit Radar · 설계와 검증

## 데이터 구조

등급과 위험 요약 → 대응 안내 JSON → 템플릿 → 등급별 PDF. 이 그림은 기능을 설명하는 논리 데이터 구조입니다.

```mermaid
flowchart LR
    N0["등급과 위험 요약"] --> N1["대응 안내 JSON"] --> N2["템플릿"] --> N3["등급별 PDF"]
```

## 데이터 흐름

```mermaid
flowchart LR
    N0["등기부 분석"] --> N1["등급 판정"] --> N2["JSON 대응 안내"] --> N3["PDF"]
```

규칙이 위험 등급을 결정하면 등급별 고정 문구에 모델이 작성한 요약·체크리스트를 더합니다. 템플릿에 넣은 내용을 PDF로 렌더링합니다.

## 어디서 확인할 수 있나

| 단계 | 구현·기록 |
|---|---|
| 위험 판정 | [risk_engine.py](https://github.com/jinsan02/2025_DACON_seSACThon_Deposit_Radar/blob/09cb9ec718e537ab40c104100079e5df7f18f4e6/risk_engine.py) |
| 요약·체크리스트 | [llm_engine.py](https://github.com/jinsan02/2025_DACON_seSACThon_Deposit_Radar/blob/09cb9ec718e537ab40c104100079e5df7f18f4e6/llm_engine.py) |
| PDF 출력 | [pdf_maker.py](https://github.com/jinsan02/2025_DACON_seSACThon_Deposit_Radar/blob/09cb9ec718e537ab40c104100079e5df7f18f4e6/pdf_maker.py) |

## 검증 결과와 범위

팀이 예선 14위로 본선에 진출했습니다. RED·AMBER·GREEN 세 종류의 예시 PDF를 만들었습니다. 정책 검색을 붙이는 RAG는 후속 제안이었습니다.

[기존 상세 문서](https://github.com/jinsan02/2025_DACON_seSACThon_Deposit_Radar/blob/09cb9ec718e537ab40c104100079e5df7f18f4e6/README.md)

## 결과를 다시 확인하는 방법

가압류와 압류가 들어간 사례의 판정 순서를 확인합니다. 생성 모델의 요약이 등급별 고정 경고를 대체하지 않는지, 긴 답변에서도 PDF가 잘리지 않는지 예시 리포트와 대조합니다.
