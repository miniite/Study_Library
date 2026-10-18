---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking/03_Where_MLflow_runs_are_logged"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track model development using MLflow - Where MLflow runs are logged

[← MLflow tracking API](<02_MLflow_tracking_API.md>) · [Log runs and models to an experiment →](<04_Log_runs_and_models_to_an_experime.md>) · section 3/5 of [Track model development using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about MLflow experiments and tracking for agents, LLM applications, and ML model training runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking](https://learn.microsoft.com/en-us/azure/databricks/mlflow/tracking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides a hosted MLflow tracking server that stores your experiment data in your workspace with no setup required. You can also configure MLflow to use different tracking servers when needed.

MLflow tracking is controlled by two settings:

- **Tracking URI**: Determines which server to use (defaults to current Databricks workspace)
- **Experiment**: Determines which experiment in that server to log to

```python
import mlflow

# By default MLflow logs to the Databricks-hosted workspace tracking server. You can connect to a different server using the tracking URI.
mlflow.set_tracking_uri("databricks://remote-workspace-url")

# Set experiment in the tracking server
mlflow.set_experiment("/Shared/my-experiment")
```

If no active experiment is set, runs are logged to the [notebook experiment](<../experiments/_index.md>).

For more information about controlling where your MLflow data is stored, see [Choose where your MLflow data is stored](<../tracking_server_configuration.md>).
