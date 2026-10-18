---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/custom_scorer_reference/01_scorer_decorator"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Code-based scorer reference - `@scorer` decorator

[← overview](<_index.md>) · [Inputs →](<02_Inputs.md>) · section 1/7 of [Code-based scorer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Reference for custom code-based scorers in MLflow GenAI evaluation: function and class signatures, inputs, outputs, metric naming, error handling, and accessing secrets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/custom-scorer-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Most code-based scorers should be defined using the [`@scorer` decorator](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.scorer). The signature for such scorers is as follows:

```python
from mlflow.genai.scorers import scorer
from typing import Optional, Any
from mlflow.entities import Feedback

@scorer
def my_custom_scorer(
    *,  # All arguments are keyword-only
    inputs: Optional[dict[str, Any]],       # App's raw input, a dictionary of input argument names and values
    outputs: Optional[Any],                 # App's raw output
    expectations: Optional[dict[str, Any]], # Ground truth, a dictionary of label names and values
    trace: Optional[mlflow.entities.Trace]  # Complete trace with all spans and metadata
) -> Union[int, float, bool, str, Feedback, List[Feedback]]:
    # Your evaluation logic here
```

For more flexibility than the `@scorer` decorator allows, define scorers using the [`Scorer` class](#scorer-class).
