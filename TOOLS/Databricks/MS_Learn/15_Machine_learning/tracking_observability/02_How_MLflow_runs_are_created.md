---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking_observability/02_How_MLflow_runs_are_created"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Experiment tracking and observability - How MLflow runs are created

[← What MLflow provides](<01_What_MLflow_provides.md>) · [Track Databricks CLI workloads →](<03_Track_Databricks_CLI_workloads.md>) · section 2/4 of [Experiment tracking and observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Track experiments, metrics, and artifacts with MLflow, share experiments with your team, monitor GPU resources, and view logs on AI Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

How you start or join an MLflow run depends on how you start the workload:

| How you run the workload | How the MLflow run starts | How to select the experiment |
| --- | --- | --- |
| Databricks CLI (`databricks air run`) | Each attempt creates a run automatically. | Set `experiment_name` in the workload YAML. |
| Notebook with the Databricks AI Runtime SDK (`.distributed()`) | Each call creates a run automatically. | Call `mlflow.set_experiment()` before `.distributed()`, or set `MLFLOW_EXPERIMENT_NAME`. |
| Code run directly in an attached notebook | No run is created automatically. Use `mlflow.start_run()` or autologging. | Call `mlflow.set_experiment()` in the notebook. |
| Scheduled `ai_runtime_task` | The task creates a run automatically. | Set `experiment` in the task configuration. See [AI Runtime task](<../../23_Developers/job_task_types.md#ai-runtime-task>). |

After your code starts or joins the correct run, use the MLflow tracking API to record custom training data. For supported frameworks, you can use autologging instead of adding individual logging calls. For deep learning patterns, see [MLflow 3 deep learning workflow](<../../04_Get_started_tutorials/mlflow3_dl_workflow.md>).

Use the following practices when you configure MLflow tracking:

- Set `step` to a meaningful value such as the global batch or epoch. Log at an interval instead of every batch. MLflow limits the number of metric steps per run. See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
- For distributed training, log a metric from rank 0 only so that each value is recorded one time.
- For notebook workflows, use absolute experiment paths, such as `/Users/<username>/my-experiment` or `/Workspace/Shared/<team>/my-experiment`. Put experiments that you want to share in a shared workspace folder.
- Store large, durable checkpoints in a Unity Catalog volume. For checkpointing patterns, see [Improve training performance and resiliency on AI Runtime](<../performance_and_resiliency/_index.md>).

Note

Use MLflow 3.7 and above for the examples on this page.
