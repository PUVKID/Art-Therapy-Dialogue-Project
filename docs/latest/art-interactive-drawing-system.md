<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="art-interactive-drawing-system.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Art-Therapy-Dialogue-Project&amp;view=doc&amp;file=docs%2Flatest%2Fart-interactive-drawing-system.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-객체-검출과-생성형-언어모델을-결합한-상호작용-기반-그림-심리분석-시스템의-설계-및-구현"></a>

# 객체 검출과 생성형 언어모델을 결합한 상호작용 기반 그림 심리분석 시스템의 설계 및 구현

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>

**논문 읽기:** 곽윤석·김남기의 논문은 Journal of KIIT 24(10), 77 –84 쪽, 2026-10-31에 게재되었습니다.

전체 8쪽 게재본은 [공식 DOI 페이지](https://doi.org/10.14801/jkiit.2026.24.10.77)에서 읽을 수 있습니다.

**HWP는 기존 투고 원고**입니다.

게재본 PDF는 저장소에 첨부하지 않습니다.

과거 차수의 파일 구성도·해시·쪽 수는 해당 투고 자료의 이력으로 읽어 주세요.
<!-- reading-levels17:end -->

객체 검출·생성형 언어 모델 기반 그림 심리 분석의 연구 본문을 유지하면서 소속·서지·저자 소개를 정리한 8 쪽 최종 수정 원고입니다.

[목적·구성·사용법·결과의 상세 안내](../revisions/paper-5.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

원고의 해당 단계 설명과 직전 비교를 먼저 읽어 변경한 부분을 확인합니다.
2. 현재 첨부된 공식 게재 페이지에서 객체 탐지·대화·보고서의 연결을 읽습니다.
3. 구현을 보려면 그림 자료/app.ipynb의 설정과 analyze_and_suggest·ask_gpt를 나누어 살펴봅니다.
4. 평가 수치를 읽을 때 학습 자료 기준 지표, 점수 배열과 실제 원응답의 범위를 구분합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| <a id="layout18-table-1-row-1"></a> 최종 연구 본문 | 33 클래스 330000장 합성 객체와 YOLOv8n·대화·보고서 설계를 설명합니다. |
| <a id="layout18-table-1-row-2"></a> 지표와 한계 | mAP50 약 0.92·mAP50-95 약 0.78은 학습 자료 기준 탐지 지표입니다. |
| <a id="layout18-table-1-row-3"></a> 최종 수정 | 접수 2026-09-03·수정 09-23·채택 09-26, 권 24·호 10·2026-10-31 표기와 소속·소개 문구를 정리합니다. |
| <a id="layout18-table-1-row-4"></a> 그림 입력 | 그림 객체를 탐지하고 결과를 텍스트로 요약하는 경로를 설명합니다. |
| <a id="layout18-table-1-row-5"></a> 대화 생성 | YOLO 요약을 GPT-4o-mini 요청의 문맥으로 이용합니다. |


<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

**원고는 객체 탐지와 언어 모델을 연결하는 시스템을 설명합니다.**

실제 그림을 언어 모델이 직접 보는 것과 탐지 요약을 텍스트로 전달하는 것은 구분해 읽습니다.

<details>
<summary><strong>파일·크기·SHA-256과 자료 연결</strong></summary>

| 원문 파일 | 바이트 | SHA-256 |
| :---: | ---: | :--- |
| <a id="layout18-table-2-row-1"></a> [공식 게재 페이지](https://doi.org/10.14801/jkiit.2026.24.10.77) | 466330 | `ae4c9ec2feb7daaef6f1a52ff85dc37432c7f6eafe153a338876c743a2e4a4de` |
| <a id="layout18-table-2-row-2"></a> [게재 논문 읽기](https://doi.org/10.14801/jkiit.2026.24.10.77) | 872960 | `32ed87bde6355bae939df74394be3ededb110472fa97e72f7898d81736293803` |


</details>

[전체 설명으로 이동](../revisions/paper-5.md)
