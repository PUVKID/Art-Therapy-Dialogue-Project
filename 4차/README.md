<!-- ky-reader:start -->
<p align="center"><a href="../README.md"><img src="../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="README.md">한국어</a> &nbsp; · &nbsp; <a href="../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Art-Therapy-Dialogue-Project&amp;view=doc&amp;file=4%EC%B0%A8%2FREADME.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-4차"></a>

# 4차

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>

**논문 읽기:** 곽윤석·김남기의 논문은 Journal of KIIT 24(10), 77 –84 쪽, 2026-10-31에 게재되었습니다.

전체 8쪽 게재본은 [공식 DOI 페이지](https://doi.org/10.14801/jkiit.2026.24.10.77)에서 읽을 수 있습니다.

**HWP는 기존 투고 원고**입니다.

게재본 PDF는 저장소에 첨부하지 않습니다.

과거 차수의 파일 구성도·해시·쪽 수는 해당 투고 자료의 이력으로 읽어 주세요.
<!-- reading-levels17:end -->

정서적 적절성·언어 자연스러움·공감의 32개 점수 배열을 기술 통계와 박스 플롯으로 정리한 평가 시각화 단계입니다.

8 쪽 원고의 탐지 지표 해석과 구현 경로도 구체화합니다.

| 주요 구성 | 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 점수 배열 | 정서적 적절성 3점 2·4점 10·5점 20명, 언어 자연스러움 3점 1·4점 5·5점 26명, 공감 3점 2·4점 12·5점 18명으로 구성합니다. |
| <a id="layout18-table-1-row-2"></a> 기술 통계 | 평균·중앙값·ddof =1 표준 편차·25/75백분위수를 출력합니다. |
| <a id="layout18-table-1-row-3"></a> 박스플롯 | 세 평가 항목의 중앙값·사분위수·이상값을 같은 축에서 표시합니다. |
| <a id="layout18-table-1-row-4"></a> 그림 저장 | 나눔고딕 Bold 축과 600dpi PNG·Colab 다운로드를 구성합니다. |


<a id="-이용-순서"></a>

<img src="../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이용 순서

1.

노트북을 열고 점수 배열과 항목 이름을 먼저 확인합니다.
2. Colab용 apt 설치·다운로드 셀과 로컬 환경에서 사용할 셀을 구분합니다.
3. 통계 출력에서 참가자 수 32와 평균·중앙값·표준 편차를 확인합니다.
4. 박스플롯의 중앙값·사분위수·이상값을 보고 축·라벨·저장 해상도를 확인합니다.

| 차수·단계 | 주요 내용 | 자료 | 직전 비교 |
| :---: | :--- | :---: | :---: |
| **[4차](../docs/revisions/paper-4.md)** | <a id="layout18-table-2-row-1-field-1"></a>정서적 적절성·언어 자연스러움·공감의 32개 점수 배열을 기술 통계와 박스 플롯으로 정리한 평가 시각화 단계입니다. 8 쪽 원고의 탐지 지표 해석과 구현 경로도 구체화합니다. | [폴더](.) | [전체 비교](../docs/revision-diffs/paper-4.diff) |


[프로젝트](../README.md) · [전체 차수](../docs/REVISION_INDEX.md)
