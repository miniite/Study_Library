---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking_observability/03_Track_Databricks_CLI_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Experiment tracking and observability - Track Databricks CLI workloads

[← How MLflow runs are created](<02_How_MLflow_runs_are_created.md>) · [Track notebook workloads →](<04_Track_notebook_workloads.md>) · section 3/4 of [Experiment tracking and observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Track experiments, metrics, and artifacts with MLflow, share experiments with your team, monitor GPU resources, and view logs on AI Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you submit a workload with `databricks air run`, AI Runtime creates a Azure Databricks job run for execution details and an MLflow run for experiment data. The original submission and its retries share one job run, while each attempt creates a separate MLflow run in the same experiment so that you can compare attempts.

GPU, CPU, and memory system metrics are captured automatically for each managed run and appear on the MLflow **System metrics** tab.



### Configure and log to the run

Use the workload YAML to select the experiment and optionally configure the run name and artifact location. The following example shows the MLflow fields only:

```yaml
experiment_name: my-training
mlflow_run_name: baseline-lr3e5
mlflow_artifact_location: /Volumes/main/default/mlflow-artifacts/my-training
```

For field requirements, defaults, and supported values, see [Workload YAML reference](<../yaml_config/_index.md>).

AI Runtime exposes the managed run ID through `MLFLOW_RUN_ID`. To log your own parameters, metrics, and artifacts to that run, reopen it with the [MLflow tracking API](<../tracking/_index.md>):

```python
import os

import mlflow

# Log from rank 0 only because all nodes share the same MLFLOW_RUN_ID.
if os.environ.get("RANK", "0") == "0":
    with mlflow.start_run(run_id=os.environ["MLFLOW_RUN_ID"]):
        mlflow.log_param("learning_rate", 3e-4)
        for step, loss in enumerate(training_losses):
            mlflow.log_metric("train_loss", loss, step=step)
```

### Find runs and logs

Logs are available through both the Databricks CLI and the MLflow run page. Use the following commands to find workloads, inspect a workload, and stream or download logs:

```bash
databricks air list --all-status
databricks air get <job-run-id>
databricks air logs <job-run-id>
databricks air logs <job-run-id> --node 2
databricks air logs <job-run-id> --download-to ./logs/
```
