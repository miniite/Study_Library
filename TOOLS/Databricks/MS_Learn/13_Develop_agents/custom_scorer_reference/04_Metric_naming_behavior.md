---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference/04_Metric_naming_behavior"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference - Metric naming behavior

[← Outputs](<03_Outputs.md>) · [Access secrets in scorers →](<05_Access_secrets_in_scorers.md>) · section 4/7 of [Code-based scorer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As you define scorers, use clear, consistent names that indicate the scorer's purpose. These names appear as metric names in your evaluation and monitoring results and dashboards. Follow MLflow naming conventions such as `safety_check` or `relevance_monitor`.

When you define scorers using either the [`@scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.scorer) decorator or the [`Scorer` class](#scorer-class), the metric names in the traces created by evaluation and monitoring follow these rules:

1. If the scorer returns one or more `Feedback` objects, then `Feedback.name` fields take precedence, if specified.
2. For primitive return values or unnamed `Feedback`s, the function name (for the `@scorer` decorator) or the `Scorer.name` field (for the `Scorer` class) is used.

The following table summarizes metric naming behavior:

| Return value | `@scorer` decorator behavior | `Scorer` class behavior |
| --- | --- | --- |
| Primitive value (`int`, `float`, `str`) | Function name | `name` field |
| Feedback without name | Function name | `name` field |
| Feedback with name | `Feedback` name | `Feedback` name |
| `List[Feedback]` with names | `Feedback` names | `Feedback` names |

For evaluation and monitoring, all metrics must have distinct names. If a scorer returns `List[Feedback]`, then each `Feedback` in the `List` must have a distinct name.

For examples of naming behavior, see [Naming conventions in scorers](<../code_based_scorer_examples/_index.md>).
