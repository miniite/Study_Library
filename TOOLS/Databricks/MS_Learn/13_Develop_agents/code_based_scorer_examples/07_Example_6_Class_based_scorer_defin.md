---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/code_based_scorer_examples/07_Example_6_Class_based_scorer_defin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer examples - Example 6: Class-based scorer definition (offline evaluation only)

[← Example 5: Use your own LLM for a judge](<06_Example_5_Use_your_own_LLM_for_a_j.md>) · [Example 7: Error handling in scorers →](<08_Example_7_Error_handling_in_scorer.md>) · section 7/11 of [Code-based scorer examples](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Examples of custom code-based scorers for MLflow GenAI evaluation, including trace access, wrapping LLM judges, expectations, multiple feedback objects, and error handling.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/code-based-scorer-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a scorer requires state, then the [@scorer](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.scorer) decorator-based definition may not suffice. Instead, use the [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) base class for more complex scorers. The [`Scorer`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.Scorer) class is a Pydantic object, so you can define additional fields and use them in the `__call__` method.

Note

Class-based `Scorer` subclasses are supported for offline evaluation with `mlflow.genai.evaluate()` only. They cannot be registered for [production monitoring](<../production_monitoring/_index.md>). To use custom scorers in production monitoring, use the [`@scorer` decorator](<../custom_scorers.md#scorer-decorator>).

```python
from mlflow.genai.scorers import Scorer
from mlflow.entities import Feedback
from typing import Optional

# Scorer class is a Pydantic object
class ResponseQualityScorer(Scorer):

    # The `name` field is mandatory
    name: str = "response_quality"

    # Define additional fields
    min_length: int = 50
    required_sections: Optional[list[str]] = None

    # Override the __call__ method to implement the scorer logic
    def __call__(self, outputs: str) -> Feedback:
        issues = []

        # Check length
        if len(outputs.split()) < self.min_length:
            issues.append(f"Too short (minimum {self.min_length} words)")

        # Check required sections
        missing = [s for s in self.required_sections if s not in outputs]
        if missing:
            issues.append(f"Missing sections: {', '.join(missing)}")

        if issues:
            return Feedback(
                value=False,
                rationale="; ".join(issues)
            )

        return Feedback(
            value=True,
            rationale="Response meets all quality criteria"
        )

response_quality_scorer = ResponseQualityScorer(required_sections=["# Summary", "# Sources"])

# Evaluate the scorer using the pre-generated traces from the prerequisite code block.
class_based_scorer_results = mlflow.genai.evaluate(
    data=generated_traces,
    scorers=[response_quality_scorer]
)
```
