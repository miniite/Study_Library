---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ragas/03_Create_a_scorer_by_name"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RAGAS scorers - Create a scorer by name

[← Available RAGAS scorers](<02_Available_RAGAS_scorers.md>) · [overview ↑](<_index.md>) · section 3/3 of [RAGAS scorers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use RAGAS scorers with MLflow to evaluate retrieval quality, answer generation, agent behavior, and text similarity in your agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/third-party-scorers/ragas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can dynamically create a scorer using `get_scorer` by passing the metric name as a string:

```python
from mlflow.genai.scorers.ragas import get_scorer

scorer = get_scorer(
    metric_name="Faithfulness",
    model="databricks:/databricks-gpt-5-mini",
)
feedback = scorer(trace=trace)
```

## Configuration

RAGAS scorers accept metric-specific parameters as keyword arguments to the constructor. LLM-based metrics require a `model` parameter. Non-LLM metrics do not require a model.

```python
from mlflow.genai.scorers.ragas import Faithfulness, ExactMatch

# LLM-based metric with model specification
scorer = Faithfulness(model="databricks:/databricks-gpt-5-mini")

# Non-LLM metric (no model required)
deterministic_scorer = ExactMatch()
```

For metric-specific parameters and advanced usage options, see the [RAGAS documentation](https://docs.ragas.io/).
