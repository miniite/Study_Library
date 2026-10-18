---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/code_based_scorer_examples/05_Example_4_Return_multiple_feedback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer examples - Example 4: Return multiple feedback objects

[← Example 3: Use `expectations`](<04_Example_3_Use_expectations.md>) · [Example 5: Use your own LLM for a judge →](<06_Example_5_Use_your_own_LLM_for_a_j.md>) · section 5/11 of [Code-based scorer examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Examples of custom code-based scorers for MLflow GenAI evaluation, including trace access, wrapping LLM judges, expectations, multiple feedback objects, and error handling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A single scorer can return a list of [`Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html?highlight=feedback#mlflow.entities.Feedback) objects, allowing one scorer to assess multiple quality facets (such as PII, sentiment, and conciseness) simultaneously.

Each `Feedback` object should have a unique `name`, which becomes the metric name in the results. See the [details on metric names](<../custom_scorer_reference/_index.md>).

This example demonstrates a scorer that returns two distinct pieces of feedback for each trace:

1. `is_not_empty_check`: A boolean indicating if the response content is non-empty.
2. `response_char_length`: A numeric value for the character length of the response.

```python
import mlflow
from mlflow.genai.scorers import scorer
from mlflow.entities import Feedback, Trace # Ensure Feedback and Trace are imported
from typing import Any, Optional

@scorer
def comprehensive_response_checker(outputs: str) -> list[Feedback]:
    feedbacks = []
    # 1. Check if the response is not empty
    feedbacks.append(
        Feedback(name="is_not_empty_check", value="yes" if outputs != "" else "no")
    )
    # 2. Calculate response character length
    char_length = len(outputs)
    feedbacks.append(Feedback(name="response_char_length", value=char_length))
    return feedbacks

# Evaluate the scorer using the pre-generated traces from the prerequisite code block.
multi_feedback_eval_results = mlflow.genai.evaluate(
    data=generated_traces,
    scorers=[comprehensive_response_checker]
)
```

The result will have two columns: `is_not_empty_check` and `response_char_length` as assessments.

![Multi-feedback results](<../../_media/multi_feedback_results_1aa948_1568f7.png>)
