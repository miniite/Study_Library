---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/production_monitoring/03_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up production monitoring - Get started

[← Configure a SQL warehouse for Unity Catalog traces](<02_Configure_a_SQL_warehouse_for_Unit.md>) · [Best practices →](<04_Best_practices.md>) · section 3/5 of [Set up production monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Set up automated quality monitoring in MLflow by scheduling scorers to run on a sample of production GenAI traces for continuous quality assessment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/production-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitoring begins the moment you start a scorer. Register a scorer with your experiment, then start it with a sampling configuration using the `.register()` and `.start()` pattern:

```python
from mlflow.genai.scorers import Safety, ScorerSamplingConfig

# Register and start a built-in judge
safety_judge = Safety().register(name="safety")
safety_judge = safety_judge.start(sampling_config=ScorerSamplingConfig(sample_rate=0.7))
```

This same two-step pattern works for any scorer type: built-in judges, custom judges, code-based scorers, and multi-turn judges.

For the scorer and judge types available, see [Scorers and judges](<../scorers.md>).

Note

At any given time, at most 20 scorers can be associated with an experiment for continuous quality monitoring.

## View results

After scheduling scorers, allow 15-20 minutes for initial processing. Then:

1. Navigate to your MLflow experiment.
2. Open the **Traces** tab to see assessments attached to traces.
3. Use the monitoring dashboards to track quality trends.

For multi-turn judges, assessments are attached to the first trace in each session. See [How assessments are stored](<../evaluate_conversations/04_Multi_turn_judges.md#how-assessments-are-stored>) for details.
