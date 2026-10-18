---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_harness/04_Answer_sheet_evaluation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluate your agent - Answer sheet evaluation

[← Direct evaluation (recommended)](<03_Direct_evaluation_recommended.md>) · [View results in UI →](<05_View_results_in_UI.md>) · section 4/6 of [Evaluate your agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use mlflow\.genai.evaluate() to test agent quality against datasets and scorers, comparing app versions and catching regressions before release.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-harness); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use this mode when you can't - or don't want to - run your agent directly during evaluation. For example, you already have outputs (for example, from external systems, historical traces, or batch jobs) and you just want to score them. You provide the inputs and the output, and `evaluate()` runs scorers and logs an evaluation run.

Important

If you use an answer sheet with different traces than your production environment, you may need to re-write your scorer functions to use them for [production monitoring](<../manage_production_scorers/_index.md>).

As shown in the diagram, you provide evaluation data and selected scorers as inputs to `mlflow.genai.evaluate()`. Evaluation data can consist of existing traces, or of inputs and pre-computed outputs. If inputs and pre-computed outputs are provided, `mlflow.genai.evaluate()` constructs traces from the inputs and outputs. For both input options, `mlflow.genai.evaluate()` runs the scorers on the traces and outputs feedback from the scorers.

![How evaluate works with answer sheet](<../../_media/eval_with_answer_sheet_c81f92_c1cceb.png>)

### Data formats for answer sheet evaluation

For schema details, see [Evaluation dataset reference](<../eval_datasets/_index.md>).

**If inputs and outputs are provided**

| Field | Data type | Required | Description |
| --- | --- | --- | --- |
| `inputs` | `dict[Any, Any]` | Yes | Original inputs to your agent |
| `outputs` | `dict[Any, Any]` | Yes | Pre-computed outputs from your app |
| `expectations` | `dict[str, Any]` | No | Optional ground truth for scorers |

**If existing traces are provided**

| Field | Data type | Required | Description |
| --- | --- | --- | --- |
| `trace` | `mlflow.entities.Trace` | Yes | MLflow Trace objects with inputs/outputs |
| `expectations` | `dict[str, Any]` | No | Optional ground truth for scorers |

### Example using inputs and outputs

The following code shows an example of how to run the evaluation:

```python
import mlflow
from mlflow.genai.scorers import Safety, RelevanceToQuery

# Pre-computed results from your agent
results_data = [
    {
        "inputs": {"question": "What is MLflow?"},
        "outputs": {"response": "MLflow is an open-source platform for managing machine learning workflows, including tracking experiments, packaging code, and deploying models."},
    },
    {
        "inputs": {"question": "How do I get started?"},
        "outputs": {"response": "To get started with MLflow, install it using 'pip install mlflow' and then run 'mlflow ui' to launch the web interface."},
    }
]

# Evaluate pre-computed outputs
evaluation = mlflow.genai.evaluate(
    data=results_data,
    scorers=[Safety(), RelevanceToQuery()]
)
```

### Example using existing traces

The following code shows how to run the evaluation using existing traces:

```python
import mlflow

# Retrieve traces from production
traces = mlflow.search_traces(
    filter_string="trace.status = 'OK'",
)

# Evaluate problematic traces
evaluation = mlflow.genai.evaluate(
    data=traces,
    scorers=[Safety(), RelevanceToQuery()]
)
```
