---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/monitor_in_production"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/monitor-in-production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor in production

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/monitor-in-production)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor your production agents continuously using MLflow scorers to detect quality issues and regressions automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/monitor-in-production](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/monitor-in-production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tip

Using a coding agent? Paste this prompt:

```
Read the documentation at https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/monitor-in-production and set up production quality monitoring for my agent.
```

Optionally, install [mlflow/skills](https://github.com/mlflow/skills) for a deeper integration with MLflow.

Production monitoring continuously runs MLflow scorers on a sample of your live production traces and attaches the results as feedback, so quality problems surface automatically after deployment. It closes the loop — the same scorers you built during evaluation now watch production.

## Quick overview: score your production traces

Register one built-in scorer and start it with a sampling configuration:

```python
from mlflow.genai.scorers import Safety, ScorerSamplingConfig

# Register a built-in scorer against your experiment, then start monitoring
safety = Safety().register(name="safety")
safety = safety.start(sampling_config=ScorerSamplingConfig(sample_rate=1.0))
```

Then view the results:

1. Navigate to the MLflow experiment.
2. Open the **Traces** tab to see the scorer's feedback attached to sampled traces.
3. Use the monitoring dashboards to track quality trends over time.

If your traces are stored in Unity Catalog, you must first configure a SQL warehouse for monitoring to work. See [Configure a SQL warehouse for Unity Catalog traces](<production_monitoring/_index.md>).

The quick overview scored production traces with one built-in scorer. The subsections below cover registering multiple and custom scorers, controlling sampling and cost, and operating monitoring at scale.

## Next steps

- [Set up production monitoring](<production_monitoring/_index.md>) — Set up production monitoring.
- [Manage production scorers](<manage_production_scorers/_index.md>) — Manage production scorers.
- [Agent observability recipes](<recipes.md>) — Recipes for agents.
