---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring/04_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring - Best practices

[← Get started](<03_Get_started.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Set up production monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Sampling strategy

- For critical scorers such as safety and security checks, use `sample_rate=1.0`.
- For expensive scorers, such as complex LLM judges, use lower sample rates (0.05-0.2).
- For iterative improvement during development, use moderate rates (0.3-0.5).
- Balance coverage with cost, as shown in the following examples:

  ```python
  # High-priority scorers: higher sampling
  safety_judge = Safety().register(name="safety")
  safety_judge = safety_judge.start(sampling_config=ScorerSamplingConfig(sample_rate=1.0))  # 100% coverage for critical safety

  # Expensive scorers: lower sampling
  complex_scorer = ComplexCustomScorer().register(name="complex_analysis")
  complex_scorer = complex_scorer.start(sampling_config=ScorerSamplingConfig(sample_rate=0.05))  # 5% for expensive operations
  ```

### Filter traces

Use the `filter_string` parameter in `ScorerSamplingConfig` to control which traces a scorer evaluates. This uses the same filter syntax as `mlflow.search_traces()`.

```python
from mlflow.genai.scorers import Safety, ScorerSamplingConfig

# Only evaluate traces that completed successfully
safety_judge = Safety().register(name="safety")
safety_judge = safety_judge.start(
    sampling_config=ScorerSamplingConfig(
        sample_rate=1.0,
        filter_string="attributes.status = 'OK'"
    ),
)
```

You can combine multiple conditions:

```python
import time

# Evaluate successful traces from the last 24 hours
one_day_ago = int((time.time() - 86400) * 1000)
safety_judge = safety_judge.start(
    sampling_config=ScorerSamplingConfig(
        sample_rate=0.5,
        filter_string=f"attributes.status = 'OK' AND attributes.timestamp_ms > {one_day_ago}"
    ),
)
```

### Custom scorer design

Keep custom scorers self-contained, as shown in the following example:

```python
@scorer
def well_designed_scorer(inputs, outputs):
    # All imports inside the function
    import re
    import json

    # Handle missing data gracefully
    response = outputs.get("response", "")
    if not response:
        return 0.0

    # Return consistent types
    return float(len(response) > 100)
```
