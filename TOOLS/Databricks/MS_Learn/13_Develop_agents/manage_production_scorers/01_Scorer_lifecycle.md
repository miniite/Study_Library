---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manage_production_scorers/01_Scorer_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage production scorers - Scorer lifecycle

[← overview](<_index.md>) · [Manage scorers →](<02_Manage_scorers.md>) · section 1/3 of [Manage production scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Manage the lifecycle of production scorers in MLflow: list, update, stop, restart, and delete scorers used for GenAI quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/manage-production-scorers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scorer lifecycles are centered around MLflow experiments. Scorers are *immutable*: each lifecycle operation returns a new scorer instance rather than modifying the original.

| State | Description | API |
| --- | --- | --- |
| Unregistered | Scorer function is defined but not known to the server. |  |
| Registered | Scorer is registered to the active MLflow experiment. | [`.register()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.register) |
| Active | Scorer is running with a sample rate > 0. | [`.start()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.start) |
| Stopped | Scorer is registered but not running (sample rate = 0). | [`.stop()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.Scorer.stop) |
| Deleted | The scorer has been removed from the server and is no longer associated with the experiment. | [`delete_scorer()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.genai.html#mlflow.genai.scorers.delete_scorer) |

### Lifecycle example

The following example demonstrates a scorer moving through all lifecycle states:

```python
from mlflow.genai.scorers import Safety, scorer, ScorerSamplingConfig, delete_scorer

# Register → Start → Update → Stop → Delete
safety_judge = Safety().register(name="safety_check")
safety_judge = safety_judge.start(
    sampling_config=ScorerSamplingConfig(sample_rate=1.0),
)
safety_judge = safety_judge.update(
    sampling_config=ScorerSamplingConfig(sample_rate=0.8),
)
safety_judge = safety_judge.stop()
delete_scorer(name="safety_check")
```
