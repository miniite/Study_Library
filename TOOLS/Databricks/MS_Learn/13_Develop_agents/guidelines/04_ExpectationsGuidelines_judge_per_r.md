---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/04_ExpectationsGuidelines_judge_per_r"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - `ExpectationsGuidelines()` judge: per-row guidelines

[← `Guidelines()` judge: global guidelines](<03_Guidelines_judge_global_guidelines.md>) · [Best practices for writing effective guidelines →](<05_Best_practices_for_writing_effecti.md>) · section 4/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `ExpectationsGuidelines` judge evaluates against row-specific guidelines from domain experts. This allows different evaluation criteria for each example in your dataset.

### When to use

Use this judge when:

- You have domain experts who have labeled specific examples with custom guidelines
- Different rows require different evaluation criteria

### Example

In your guideline, refer to the app's inputs as the `request` and the app's outputs as the `response`.

```python
from mlflow.genai.scorers import ExpectationsGuidelines
import mlflow

# Dataset with per-row guidelines
data = [
    {
        "inputs": {"question": "What is the capital of France?"},
        "outputs": "The capital of France is Paris.",
        "expectations": {
            "guidelines": ["The response must be factual and concise"]
        }
    },
    {
        "inputs": {"question": "How to learn Python?"},
        "outputs": "You can read a book or take a course.",
        "expectations": {
            "guidelines": ["The response must be helpful and encouraging"]
        }
    }
]

# Evaluate with per-row guidelines
results = mlflow.genai.evaluate(
    data=data,
    scorers=[ExpectationsGuidelines()]
)
```

### Return values

Guidelines judges return an [`mlflow.entities.Feedback`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Feedback) object containing:

- `value`: `"yes"` (meets guidelines) or `"no"` (fails guidelines)
- `rationale`: Detailed explanation of why the content passed or failed
- `name`: The assessment name (either provided or auto-generated)
- `error`: Error details if evaluation failed
