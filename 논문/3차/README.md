<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Art-Therapy-Dialogue-Project&amp;view=doc&amp;file=%EB%85%BC%EB%AC%B8%2F3%EC%B0%A8%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-논문3차"></a>

# 논문/3차

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>

**논문 읽기:** 곽윤석·김남기의 논문은 Journal of KIIT 24(10), 77 –84 쪽, 2026-10-31에 게재되었습니다.

전체 8쪽 게재본은 [공식 DOI 페이지](https://doi.org/10.14801/jkiit.2026.24.10.77)에서 읽을 수 있습니다.

**HWP는 기존 투고 원고**입니다.

게재본 PDF는 저장소에 첨부하지 않습니다.

과거 차수의 파일 구성도·해시·쪽 수는 해당 투고 자료의 이력으로 읽어 주세요.
<!-- reading-levels17:end -->

제목을 객체 검출·생성형 언어 모델 기반 그림 심리 분석 시스템으로 바꾸고 데이터·대화·보고서 구조를 확장한 6 쪽 원고 단계입니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| **연구 질문 정리** | 우울증 대상 표현에서 그림 심리분석 시스템의 설계·구현으로 제목과 범위를 정리합니다. |
| **합성 데이터** | 33개 클래스·클래스당 10000장, 총 330000장 구성을 서술합니다. |
| **설명 확장** | 성인 32명 시뮬레이션 평가와 관련 연구·PDF 보고서의 설명을 확장합니다. |
| **그림 입력** | 그림 객체를 탐지하고 결과를 텍스트로 요약하는 경로를 설명합니다. |
| **대화 생성** | YOLO 요약을 GPT-4o-mini 요청의 문맥으로 이용합니다. |

<a id="-이용-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이용 순서

1.

원고의 해당 단계 설명과 직전 비교를 먼저 읽어 변경한 부분을 확인합니다.
2. 현재 첨부된 공식 게재 페이지에서 객체 탐지·대화·보고서의 연결을 읽습니다.
3. 구현을 보려면 그림 자료/app.ipynb의 설정과 analyze_and_suggest·ask_gpt를 나누어 살펴봅니다.
4. 평가 수치를 읽을 때 학습 자료 기준 지표, 점수 배열과 실제 원응답의 범위를 구분합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :---: | :--- | :---: | :---: |
| **[3차 원고](../../docs/revisions/paper-3.md)** | <a id="layout18-table-2-row-1-field-1"></a>제목을 객체 검출·생성형 언어 모델 기반 그림 심리 분석 시스템으로 바꾸고 데이터·대화·보고서 구조를 확장한 6 쪽 원고 단계입니다. | [폴더](.) | [전체 비교](../../docs/revision-diffs/paper-3.diff) |


[프로젝트](../../README.md) · [전체 차수](../../docs/REVISION_INDEX.md)
