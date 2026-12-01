# 청년층 혼인 변화와 결혼 의향 분석

AI데이터분석실습 최종 튜토리얼 (개발 중)

## Data collection — 2026-12-01

- 기존 집계자료 17 CSV (공식 통계표 전사 및 탐색용 합본; 수치 검증 필요)
- 성별·연령별 혼인율 1990–2025 (288행, 공식 보고서 전사; 원문 대조 필요)
- 국민여가활동조사 2006–2022, 11개 조사연도 (SPSS 원자료 및 코드북): https://www.data.go.kr/data/15119009/fileData.do
- 청년삶실태조사 2022 (14,966행), 2024 (15,098행), CSV 및 코드북: https://mdis.mods.go.kr/dwnlSvc/ofrSurvSearch.do?curMenuNo=UI_POR_P9240
- 집계자료 출처: https://kosis.kr/ ; https://www.index.go.kr/ ; https://stat.kisdi.re.kr/

## Workflow
Data collection → Data processing → EDA → hypothesis testing & ML → insights. EDA에서 가설을 발굴하며 실제 혼인율과 개인 결혼 계획은 별개 결과로 취급한다. 서로 다른 설문 응답자를 결합하지 않는다.

원자료 및 개인별 파생 데이터는 공개 저장소에 게시하지 않는다. 이용 조건을 준수하여 직접 다운로드하고 로컬에서 분석한다. 최종 제출물은 Notebook 및 HTML이다. 현재는 개발 중이며 제출본이 아니다.
