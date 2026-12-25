<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Art-Therapy-Dialogue-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Art Therapy Dialogue · Level 2 — Explorer

## Trace the two app requests

| Part | What it uses |
| --- | --- |
| Drawing analysis | A detector summary is passed into a language-model request. |
| Separate text question | The text button makes its own request independently of drawing analysis. |
| Export | The report includes the input drawing, summary and generated message. |
| Evaluation plots | Revision 4 visualizes supplied score arrays in a separate notebook. |

Read the dialogue design in the article separately from the two request paths in the app. The visualization notebook does not make or measure a new dialogue.

Detected objects supply context for the language model.

The response should stay grounded in what the drawing shows.

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

## Materials at this reading level

- [Revision 1 · Four modules in the first draft](../revisions/paper-1.md#user-content-reading-level-2)
- [Revision 2 · Evaluation descriptions and results](../revisions/paper-2.md#user-content-reading-level-2)
- [Revision 3 · Drawing-analysis workflow](../revisions/paper-3.md#user-content-reading-level-2)
- [Revision 4 · Score arrays and box plots](../revisions/paper-4.md#user-content-reading-level-2)
- [Revision 5 · Editorial revision and published edition](../revisions/paper-5.md#user-content-reading-level-2)
- [Base notebook · Drawing, response and PDF](../revisions/app.md#user-content-reading-level-2)
