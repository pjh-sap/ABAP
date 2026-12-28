# BC405 ABAP 학습 가이드 — 작업 이력

## 2026-12-28 | Unit 8 · Exercise 21 추가

- [Exercise 21 · ABAP 리포트에서 다른 프로그램 호출하기](https://pjh-sap.github.io/ABAP/#ex21)를 20번 뒤에 추가했다. 현재 **Exercise 1~12, 14, 18~21**로 총 **17개 실습, 80개 Task**다. 13·15·16·17번은 계속 제외한다.
- 교재 359쪽과 이어지는 페이지에서 문제 상황, 네 단계와 힌트를 영문 텍스트로 옮기고 한글로 번역했다. 두 페이지에 걸친 Task 4는 하나로 연결했다. 세 동작의 대상 행과 데이터 전달 방식을 비교하는 표를 추가했다.
- 12월 23일 강의의 Exercise 21 실습을 참고했다. Task 2는 DOUBLE_CLICK과 SUBMIT, Task 3은 MAINTAIN과 SAP 메모리의 CAR·CON, Task 4는 MULTI_ROWS와 ABAP 메모리의 BC405·MEM_IT_SPFLI를 다룬다.
- [Task 4 코드 풀이](https://pjh-sap.github.io/ABAP/#ex21-task4)에 BC405_CALL_T1 복사본에 적용할 변경 코드를 모았다. 기본 호출 대상은 12조 예시 ZBC405_12_ALV다. 실제 14번 리포트의 이름과 선택 조건을 확인하고, 템플릿에 있는 등록 구문을 중복 추가하지 않는다. SAP 실행 검증은 하지 않았다.
- 목차, 로드맵, 빠른 검색(SUBMIT), 핵심 용어와 진도 총계를 갱신했다. 기존 실습 본문과 저장 키를 유지했다. HTML 구조와 내부 링크, 80개 Task의 체크박스·힌트·풀이 연결, 스크립트 문법과 예제의 이벤트 등록 및 메모리 이름을 확인했다.
- [본문 변경 커밋 db8c690](https://github.com/pjh-sap/ABAP/commit/db8c690f848c075c5cf6acd36fa5179457bffe25) · [기존 북마크 주소](https://pjh-sap.github.io/ABAP/)

## 2026-12-22 | Exercise 20 추가

- [Exercise 20 · 항공사별 집계 결과를 HAVING으로 걸러 정렬하기](https://pjh-sap.github.io/ABAP/#ex20)를 19번 다음에 추가했다. 현재 **Exercise 1~12, 14, 18~20**으로 총 **16개 실습, 76개 Task**다. 13·15·16·17번은 계속 제외한다.
- 교재 두 쪽에서 Business Example과 5개 Task, 힌트 2개를 한글과 영문 텍스트로 옮겼다. 결과 필드 7개, 선택 조건 3개, 정렬 기준 2개를 표로 정리했다.
- Task 2에서 항공사별 노선 수와 운항 횟수를 구분했다. Task 3은 SO_CAR를 WHERE에, SO_AVGMX와 SO_AVGOC를 HAVING에 적용한다. Task 4는 두 평균값의 내림차순 정렬을 다룬다. [Task 5](https://pjh-sap.github.io/ABAP/#ex20-task5)에 전체 화면 ALV를 포함한 12조 기준 통합 예제를 넣었다. SAP에서 실행 검증은 하지 않았다.
- 목차, 로드맵, 진도 총계, 빠른 검색과 핵심 용어를 갱신했다. 기존 실습 본문과 진도 저장 키를 유지했다. 76개 Task의 체크박스·힌트·풀이 연결, 내부 링크, HTML 구조와 스크립트 문법을 확인했다.
- [본문 변경 커밋 a851452](https://github.com/pjh-sap/ABAP/commit/a8514525fddafe4e9f97ae73f44d56e4b626da2c) · [기존 북마크 주소](https://pjh-sap.github.io/ABAP/)

## 2026-12-22 | Exercise 19 추가

- [Exercise 19 · GROUP BY로 항공사·노선별 운항 실적 집계](https://pjh-sap.github.io/ABAP/#ex19)를 18번 다음에 추가했다. 현재 **Exercise 1~12, 14, 18~19**로 총 **15개 실습, 71개 Task**다. 13·15·16·17번은 계속 제외한다.
- 321쪽 Business Example, 4개 Task와 5개 필드 표를 한글 및 영문 텍스트로 수록했다. 영문 표의 Carrier name을 그대로 옮기고 한글 해설에는 CARRID가 항공사 코드임을 명시했다.
- 각 단계에 접이식 힌트와 풀이를 넣었다. Task 2는 SFLIGHT의 CARRID와 CONNID별 SUM과 COUNT, Task 3은 전체 화면 ALV, Task 4는 12조 기준 전체 예제와 검산 방법을 다룬다. SAP 실행 검증은 하지 않았다.
- 목차, 로드맵, 고정 검색창의 빠른 검색, 용어와 진도 총계를 갱신했다. 기존 실습 본문과 진도 저장 키를 유지하고 71개 Task의 체크박스·힌트·풀이 연결, 내부 링크와 스크립트 문법을 확인했다.
- [본문 변경 커밋 7b57268](https://github.com/pjh-sap/ABAP/commit/7b57268378689e5d65fe08b4e0dc3c32b30b3392) · [기존 북마크 주소](https://pjh-sap.github.io/ABAP/)

## 2026-12-22 | Exercise 18 추가 및 수업 범위 정리

- 현재 수록 범위는 **Exercise 1~12, 14, 18**로 총 **14개 실습, 67개 Task**다. 13번은 기존대로 제외하고 15·16번을 삭제했다. 17번은 추가하지 않았다. 교재 번호는 유지한다.
- [Exercise 18 · INNER JOIN으로 항공편 데이터 조회](https://pjh-sap.github.io/ABAP/#ex18)를 14번 뒤에 추가했다. 교재 사진에서 영문과 9개 필드 표를 텍스트로 옮기고 한글 번역, 핵심 힌트, 코드 풀이를 4개 Task로 구성했다.
- Task 2는 SPFLI와 SFLIGHT를 CARRID, CONNID로 연결한다. Task 3에서 SAPLANE을 PLANETYPE으로 연결하고, Task 4에 선택 조건과 SALV 출력을 포함한 전체 예시를 실었다. SAPLANE의 PLANETYPE은 중복 필드명을 피하기 위해 PLANE_MODEL로 구분했다.
- 목차, 로드맵, 검색, 핵심 용어와 진도 집계에서 제외한 실습을 정리했다. 빠른 검색에 INNER JOIN을 추가했다.
- 기존 실습 1~12, 14의 본문과 완료 표시용 키를 유지했다. HTML 구조, 내부 링크, Task 수, 스크립트 문법과 저장소 파일 일치를 확인했다. SAP 시스템에서의 코드 실행은 검증하지 않았다.
- [본문 변경 커밋 4dffc40](https://github.com/pjh-sap/ABAP/commit/4dffc4035ccac738cdce738ff34c85ca5b61e767) · [사이트](https://pjh-sap.github.io/ABAP/)

### 다음 작업 시 참고

- 저장소 `pjh-sap/ABAP`의 `main`에서 최신 `index.html`과 이 파일을 먼저 확인한다. 사이트는 루트의 단일 HTML에 스타일과 동작을 포함한다.
- 새 실습은 교재 번호로 `#ex번호`, `#ex번호-task번호`를 지정하고 기존 ID 및 진도 저장 키 `bc405-integrated-study-progress-v1`을 유지한다. 제외한 실습은 별도 요청이 있을 때만 복원한다.
- 교재 사진은 삽입하지 않는다. 한국어 번역을 기본으로 보여 주고 영문 원문, 교재·강의 범위의 힌트와 코드 풀이를 각각 접을 수 있게 한다. 상단 고정 검색, 코드 복사, 체크박스와 기존 디자인을 유지한다.
- 배포 후 사이트 주소와 누적 작업 이력을 함께 전달한다.

## 2026-12-18 | 첫 GitHub Pages 배포

### 학습 콘텐츠
- BC405 Exercise 1~16 통합본 반영 (Exercise 13 제외, 총 15개 Exercise / 72개 Task).
- 한글 번역을 기본 표시하고, 영문 원문을 복사 가능한 텍스트로 제공.
- 각 Task의 핵심 힌트 및 코드 답안을 접기/펼치기 방식으로 제공.
- 코드와 힌트는 교재 및 제공된 강의 자료의 학습 범위를 기준으로 작성.
- 기존 디자인, 고정 검색창, 진도 체크 기능 유지.

### 배포
- 저장소: [pjh-sap/ABAP](https://github.com/pjh-sap/ABAP)
- 배포 브랜치 및 경로: `main` / `(root)`
- 진입 파일: `index.html`
- GitHub Pages 소스 설정 완료.
- 사이트 주소: https://pjh-sap.github.io/ABAP/
- 최초 HTML 업로드 커밋: [743205f](https://github.com/pjh-sap/ABAP/commit/743205fc948ac4f63f104c649325dc0a6bcf8e1c)
- 배포 검증: GitHub Pages build/deploy 성공 및 공개 사이트 접속 확인.
- 기능 검증: Exercise 13 제외, 15개 Exercise / 72개 Task, 삽입된 사진 0개, 상단 검색창 고정, `DOUBLE_CLICK` 검색 결과 정상 표시 확인.
- 코드 답안의 SAP 시스템 실제 실행 검증은 별도 필요.

### 이후 업데이트 방식
1. 요청받은 Exercise 또는 기능을 기존 통합 페이지에 반영한다.
2. 변경된 `index.html`과 이 Markdown 작업 이력을 GitHub의 `main`에 업데이트한다.
3. GitHub Pages 배포 상태를 확인한 뒤 동일한 최신 사이트 주소와 작업 이력을 제공한다.
4. 이 파일의 기존 기록을 유지하며 최신 날짜의 변경 사항을 위에 추가한다.
