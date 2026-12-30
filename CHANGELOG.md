# ABAP 실습 학습 가이드 — 작업 이력

## 2026-12-30 | BC414 실습 추가, BC410 범위 조정, 직접 입력 연습

- [학습 사이트](https://pjh-sap.github.io/ABAP/)에서 [BC405](https://pjh-sap.github.io/ABAP/?book=BC405) 17개 실습·80단계, [BC410](https://pjh-sap.github.io/ABAP/?book=BC410) 8개 실습·47단계, [BC414](https://pjh-sap.github.io/ABAP/?book=BC414) 5개 실습·12단계 순으로 선택한다. 처음 방문할 때 BC414가 열리고 기존 방문자는 마지막 선택을 유지한다.
- BC414 사진 9장을 실습 순서로 정리했다. 1번 고객 한 건 등록, 2번 여행사 주소 일괄 변경, 3번 예약과 항공편의 LUW, 4번 잠금 객체 3종, 5번 예약 취소·생성 시 잠금과 해제를 다룬다. 한글 번역과 목적을 먼저 보여 주고 영문 원문, 힌트, 풀이를 각각 펼칠 수 있다. 4번의 번호 문항 3개는 각각 한 단계로 센다.
- 교재 사진에 포함되지 않은 템플릿의 변수명, 함수 인터페이스와 예외 번호는 예시로 구분했다. 특히 3번의 네 함수 조합과 호출 순서는 실습 환경의 SE37과 SAPMBC414_BOOK_LUW_S에서 확인해야 한다. SAP 시스템에서 코드를 실행하거나 DB를 변경하지 않았다.
- BC410의 9번 실습 6단계를 본문, 목차, 로드맵, 검색, 진행률, 핵심 용어에서 제외했다. 통합 코드는 8번 마지막으로 옮겨 예약 테이블 컨트롤 선언, 조회, PBO·PAI 반복을 제거했다. 7~8번에서 쓰는 0130은 빈 탭으로 유지한다. BC405의 9번은 그대로다.
- 세 교재의 복사 버튼과 클립보드 복사 스크립트를 제거했다. 본문과 코드의 선택, 드래그, 복사·잘라내기 이벤트와 단축키를 제한한다. 검색어 편집, 검색창 복사·붙여넣기와 인쇄 기능은 유지한다. 직접 타이핑 연습용이며 공개 소스와 화면 캡처까지 제한하는 보안 기능은 아니다.
- 후속 작업 시 main 브랜치의 index.html을 기준으로 수정한다. BC405는 #study, BC410과 BC414는 각각 #course410과 #course414 템플릿에 있다. 기존 교재별 진도 키와 단계 ID를 계속 사용한다. 교재를 추가할 때 상단 선택 링크, books, 검색 접두어, 목차, 단계 수와 진행률 표시를 함께 확인한다.
- 검증한 항목은 139개 단계의 구조와 링크, 기존 문제 원문 및 풀이 보존, 교재 전환과 뒤로 가기, 목차 접기, 복사 이벤트와 검색 입력 예외다. 브라우저 이벤트는 모의 테스트를 포함한다.
- [사이트 변경 커밋 e98178e](https://github.com/pjh-sap/ABAP/commit/e98178eecfd7565ea7040b594c43e3f74b43d20c)

## 2026-12-30 | 문제 번역 오른쪽으로 원문·힌트·풀이 이동

- [BC405](https://pjh-sap.github.io/ABAP/?book=BC405) 80단계와 [BC410](https://pjh-sap.github.io/ABAP/?book=BC410) 53단계에서 한글 문제를 전체 너비로 표시한다. 기존 하단 세 줄을 없애고 문제 번역 제목 오른쪽에 영문 원문(파랑), 힌트(연두), 풀이(회색) 버튼을 배치했다.
- 버튼을 누르면 해당 내용이 한글 문제 아래에 펼쳐진다. 여러 항목을 동시에 펼칠 수 있고 같은 버튼을 다시 누르거나 펼친 내용의 제목을 눌러 닫을 수 있다. 좁은 화면은 아이콘부터 줄이고 긴 제목은 줄을 바꾼다.
- index.html의 initBook에서 검색 색인을 만든 뒤 taskTools로 .task-inner에 버튼을 붙인다. 기존 details의 open 상태와 aria-expanded를 동기화한다. 검색 자동 펼침, 원문 전체 펼치기, 목차와 교재별 진도 키를 유지한다. Business Example과 최종 통합 코드는 별도다.
- [화면 변경 커밋 cfe79c6](https://github.com/pjh-sap/ABAP/commit/cfe79c665278ab38a9889799f9ee97bbd962dc6f)

## 2026-12-30 | 실습별 영문 원문·핵심 힌트·풀이 버튼 높이 축소

- [BC405](https://pjh-sap.github.io/ABAP/?book=BC405) 80단계와 [BC410](https://pjh-sap.github.io/ABAP/?book=BC410) 53단계의 원문, 힌트, 풀이 버튼을 조정했다. 설정 풀이, 코드 풀이, 작업 방법은 같은 규칙을 사용한다.
- 세 버튼의 위아래 여백을 10px에서 5px로, 칸 사이 간격을 9px에서 5px로 줄였다. summary의 최소 높이는 PC에서 32px, 너비 680px 이하 또는 터치 중심 기기에서 38px이다.
- index.html의 .task-inner 안에 있는 단계별 버튼만 변경했다. 버튼 글자 크기, 펼친 본문과 코드, Business Example과 최종 통합 코드 영역은 유지했다.
- [화면 변경 커밋 53c8a1a](https://github.com/pjh-sap/ABAP/commit/53c8a1abaa431540f5fc687a63d48ef94c36f39b)

## 2026-12-30 | BC405·BC410 실습 목차 접기와 펼치기

- [BC405](https://pjh-sap.github.io/ABAP/?book=BC405)와 [BC410](https://pjh-sap.github.io/ABAP/?book=BC410) 모두 고정 검색창 왼쪽에 목차 버튼을 추가했다. 진행률과 인쇄 버튼은 기존처럼 스크롤에 따라 사라진다.
- PC는 기본적으로 왼쪽 목차를 표시한다. 접으면 본문이 목차 너비와 열 사이 여백까지 사용한다. 창 너비가 901px 이상이면 271px, 681~900px이면 205px 넓어진다. 같은 브라우저에서 두 교재가 접기 상태를 공유한다.
- 화면 너비가 680px 이하이면 목차는 기본으로 접힌다. 목차 버튼을 누르면 검색창 아래에 목록이 열리고, 실습을 선택하거나 바깥을 누르거나 Esc를 누르면 닫힌다.
- index.html의 두 교재에 .toc-toggle과 #exercise-toc을 연결했다. initBook 안에서 PC와 모바일 배치를 전환하고 문서 이벤트는 교재 전환 시 해제한다. PC 목차 상태의 저장 키는 abap-study-toc-closed이고 진도 저장 키와 실습 본문은 그대로다.
- [화면 변경 커밋 c4271a4](https://github.com/pjh-sap/ABAP/commit/c4271a43d40955291f35e1e8c321fa0c47240aac)

## 2026-12-28 | BC405 선택 시 이전 디자인이 다시 표시되는 문제 수정

- BC410에서 BC405를 눌렀을 때 브라우저가 해당 주소에 저장해 둔 구버전을 불러와 진행률까지 고정되는 현상을 확인했다.
- 두 교재 버튼은 이제 동일 문서 안에서 본문을 전환한다. 민트색 헤더, 제목과 검색창 스타일을 공유하고 선택한 교재의 실습, 검색 결과, 진행률만 표시한다.
- 직접 열기와 공유 주소는 [BC405](https://pjh-sap.github.io/ABAP/?book=BC405), [BC410](https://pjh-sap.github.io/ABAP/?book=BC410) 그대로다. 뒤로 가기와 앞으로 가기는 popstate에서 처리한다. 수정 전 페이지가 열려 있으면 최초 한 번 새로고침해야 할 수 있다.
- index.html 끝의 스크립트에서 show가 기존 문서 이벤트와 크기 관찰을 해제하고, 선택한 본문을 복제한 뒤 initBook으로 기능을 연결한다. 실습 원문과 진도 키는 바꾸지 않았다.
- [교재 전환 수정 커밋 3a1743d](https://github.com/pjh-sap/ABAP/commit/3a1743d66bbdb5bb8b5434a99589a59caa34ad20)

## 2026-12-28 | 검색창만 상단에 고정하고 제목과 색상 변경

- [ABAP 실습 문제 학습](https://pjh-sap.github.io/ABAP/)으로 화면 제목과 브라우저 탭 제목을 통일했다. 상단은 밝은 민트색, 선택한 교재는 짙은 초록색으로 변경했다.
- BC405와 BC410 모두 검색 입력창 한 줄만 고정한다. 빠른 검색, 학습 진행률, 원문 전체 펼치기, 체크 초기화, 인쇄 버튼은 본문과 함께 스크롤된다. 모바일에서는 검색 라벨을 화면에서 숨기고 스크린 리더용으로 유지한다.
- 두 교재의 .toolbar에는 검색창과 검색 결과만 둔다. .study-controls는 그 아래의 별도 영역이다. 목차와 검색 결과로 이동할 때 .toolbar의 실제 높이만큼 여백을 둔다.
- 두 교재의 실습 26개, Task 133개, 진도 저장 키와 기존 공유 주소를 유지했다.
- [화면 변경 커밋 f07ecb5](https://github.com/pjh-sap/ABAP/commit/f07ecb575bd576f050b94971f1ecb60dc2faa221)

## 2026-12-28 | 교재 선택과 BC410 Exercise 1~9 추가

- [기존 사이트](https://pjh-sap.github.io/ABAP/) 제목 아래에서 [BC405](https://pjh-sap.github.io/ABAP/?book=BC405)와 [BC410](https://pjh-sap.github.io/ABAP/?book=BC410)을 선택한다. 기본값은 BC410이며 같은 브라우저에서 마지막으로 선택한 교재를 기억한다.
- BC405는 1~12, 14, 18~21번으로 실습 17개와 Task 80개를 유지한다. 13·15·16·17번은 계속 제외한다. BC410은 Unit 1~7의 실습 1~9번으로 Task 53개다. 선택 과제는 4번의 8·9단계와 6번의 6·7단계다.
- 교재 사진 16장에서 문제 상황, 지시문, 표, Note와 Hint를 텍스트로 옮겼다. 각 Task에는 번역과 접이식 영문 원문, 핵심 힌트, 설정 또는 코드 풀이가 있다. 1~5번은 제공된 12월 24·28일 강의 내용도 참고했다.
- 1~3번은 모듈 풀, 0100 항공편 조회와 0150 시각 팝업이다. 4~6번은 GUI 상태, 라디오 버튼, 입력 검증이다. 7~9번은 서브스크린, 탭스트립과 예약 테이블 컨트롤이다. [최종 통합 코드](https://pjh-sap.github.io/ABAP/?book=BC410#solution)는 12조 기준 학습 예시다. SAP 시스템 실행은 미검증이다. 선택 과제 SAVE는 실습 데이터를 변경한다.
- 검증한 항목은 두 교재의 내부 링크, DOM에 사용하는 ID, 133개 Task의 체크박스·힌트·풀이 연결, 각 스크립트의 문법, BC410의 Flow Logic과 모듈 대응이다. BC405 실습 본문은 이전 버전과 일치한다.
- [본문 변경 커밋 2276db7](https://github.com/pjh-sap/ABAP/commit/2276db731d5846ff5f17d144866b612967131921)

### 다음 작업을 위한 구조

- 저장소 pjh-sap/ABAP의 main 루트에 있는 최신 index.html과 CHANGELOG.md를 읽고 수정한다. 이전 기록에 나오는 단일 교재 설명보다 이 구조를 우선한다.
- index.html에서 BC405 본문은 #study 안에, BC410 본문은 template#course410 안에 있다. 교재를 고르면 해당 본문만 남긴 뒤 검색, 진도, 원문, 코드 복사와 인쇄 기능을 초기화한다. 검색과 체크 초기화의 범위는 현재 교재다.
- 새 공유 링크는 ?book=BC410#ex번호 또는 ?book=BC405#ex번호로 작성한다. 기존 쿼리 없는 #ex번호 링크는 BC405 전용으로 유지한다. 두 교재의 진도 키는 bc405-integrated-study-progress-v1과 bc410-integrated-study-progress-v1이다. 마지막 교재는 abap-study-last-book에 저장한다.
- 새 실습은 해당 교재 블록의 glossary 앞에 추가한다. 실습 번호, 번역·영문·힌트·풀이, 목차, 로드맵, 상단 교재별 실습 수, 검색 안내, 진도와 푸터를 함께 확인한다. 기존 진도용 data-task는 변경하지 않는다. 원본 사진을 공개 파일에 삽입하지 않는다.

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
