---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference/03_Outputs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference - Outputs

[← Inputs](<02_Inputs.md>) · [Metric naming behavior →](<04_Metric_naming_behavior.md>) · section 3/7 of [Code-based scorer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scorers can return different types of [simple values](#simple-outputs) or [rich Feedback objects](#feedback-outputs) depending on your evaluation needs.

| Return Type | MLflow UI Display | Use Case |
| --- | --- | --- |
| `"yes"`/`"no"` | Pass/Fail | Binary evaluation |
| `True`/`False` | True/False | Boolean checks |
| `int`/`float` | Numeric value | Scores, counts |
| [`Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Feedback) | Value + rationale | Detailed assessment |
| `List[`[`Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Feedback)`]` | Multiple metrics | Multi-aspect evaluation |

### Simple values

Simple values are used for straightforward pass/fail or numeric assessments. The following examples show simple scorers for an agent that returns a string as a response.

```python
@scorer
def response_length(outputs: str) -> int:
    # Return a numeric metric
    return len(outputs.split())

@scorer
def contains_citation(outputs: str) -> str:
    # Return pass/fail string
    return "yes" if "[source]" in outputs else "no"
```

### Rich feedback

Return a [`Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Feedback) object or list of `Feedback` objects for detailed assessments with scores, rationales, and metadata.

```python
from mlflow.entities import Feedback, AssessmentSource

@scorer
def content_quality(outputs):
    return Feedback(
        value=0.85,  # Can be numeric, boolean, string, or other types
        rationale="Clear and accurate, minor grammar issues",
        # Optional: source of the assessment. Several source types are supported,
        # such as "HUMAN", "CODE", "LLM_JUDGE".
        source=AssessmentSource(
            source_type="HUMAN",
            source_id="grammar_checker_v1"
        ),
        # Optional: additional metadata about the assessment.
        metadata={
            "annotator": "me@example.com",
        }
    )
```

Multiple feedback objects can be returned as a list. Each feedback should have the `name` field specified, and those names are displayed as separate metrics in the evaluation results.

```python
@scorer
def comprehensive_check(inputs, outputs):
    return [
        Feedback(name="relevance", value=True, rationale="Directly addresses query"),
        Feedback(name="tone", value="professional", rationale="Appropriate for audience"),
        Feedback(name="length", value=150, rationale="Word count within limits")
    ]
```
