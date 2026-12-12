<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="base.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=Art-Therapy-Dialogue-Project&amp;view=doc&amp;file=docs%2Fversions%2Fbase.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-기본-앱"></a>

# 기본 앱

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

그림 업로드 →YOLO 탐지 여부 →상담형 메시지 →PDF를 Gradio 화면에서 연결하는 노트북 앱입니다. 텍스트 질문 버튼은 별도 요청을 처리합니다.

[목적·구성·사용법·결과의 상세 안내](../revisions/app.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

노트북 설정셀에서 모델·작업·폰트 경로를 본인 환경에 맞춥니다.
2. 입력 폴더와 모델 가중치를 준비한 뒤 초기화셀을 확인합니다.
3. Gradio 화면에서 그림을 올려 분석 버튼을 누르고 메시지와 PDF를 확인합니다.
4. 오른쪽 질문은 독립 요청으로 사용하고 필요한 결과는 다음 실행 전에 별도로 보관합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| **그림 분석** | analyze_and_suggest가 RGB를 BGR로 바꾸어 저장하고 YOLO를 호출합니다. |
| **탐지 조건** | conf0.05·imgsz640으로 검출한 상자의 존재를 요약합니다. |
| **별도 질문** | ask_gpt는 질문 한 건만 보내며 이전 그림·대화 이력을 자동 결합하지 않습니다. |
| **PDF** | build_pdf가 분석 요약·생성 메시지·입력 그림을 A4에 저장합니다. |

<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

**화면의 탐지 성공은 검출 상자가 한 개 이상 있다는 뜻입니다.**

그림 전체에 대한 이해나 심리 진단 정확도를 의미하지 않습니다.

[전체 설명으로 이동](../revisions/app.md)
