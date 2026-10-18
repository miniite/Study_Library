---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking_observability/04_Track_notebook_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Experiment tracking and observability - Track notebook workloads

[← Track Databricks CLI workloads](<03_Track_Databricks_CLI_workloads.md>) · [overview ↑](<_index.md>) · section 4/4 of [Experiment tracking and observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Track experiments, metrics, and artifacts with MLflow, share experiments with your team, monitor GPU resources, and view logs on AI Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From a notebook, you can run code directly in the attached session or run distributed training through the `@distributed` decorator from the Databricks AI Runtime SDK.

### Run code directly in a notebook

Code run directly in an attached notebook does not automatically create an MLflow run. Select an experiment, then start a run or enable autologging:

```python
import mlflow

mlflow.set_experiment("/Users/<username>/my-experiment")

with mlflow.start_run(run_name="baseline"):
    train()
```

To enable PyTorch Lightning autologging, use the following pattern:

```python
mlflow.pytorch.autolog()

with mlflow.start_run(run_name="lightning-baseline"):
    trainer.fit(model, datamodule=datamodule)
```

For Hugging Face Transformers, configure `TrainingArguments` as follows:

```python
from transformers import TrainingArguments

args = TrainingArguments(
    output_dir="/Volumes/<catalog>/<schema>/<volume>/checkpoints",
    report_to="mlflow",
    run_name="llama7b-sft-lr3e5",
    logging_steps=50,
)
```

### Use the Databricks AI Runtime SDK

For distributed training from a notebook, use the `@distributed` decorator from the Databricks AI Runtime SDK (`databricks-sdk-air`). The SDK is available under the `databricks.air` namespace in GPU environment version 6 and above, or as `serverless_gpu` in GPU environment version 5 and below.

```python
from databricks.air import distributed

@distributed()
def train():
    # Training code
    ...

train.distributed()
```

Each `.distributed()` call creates an MLflow run automatically. The default experiment is `/Users/{WORKSPACE_USER}/{notebook-name}`. To select another experiment, set it before you call `.distributed()`:

```python
mlflow.set_experiment("/Users/<username>/my-experiment")
train.distributed()
```

When you call `.distributed()` inside an active run, AI Runtime creates a nested child run:

```python
with mlflow.start_run() as parent_run:
    train.distributed()
```

To resume a previous run, set `MLFLOW_RUN_ID` before `.distributed()`:

```python
import os

os.environ["MLFLOW_RUN_ID"] = "<previous-run-id>"
train.distributed()
```

Use the run link in the cell output or the notebook **Experiment** panel to open the MLflow run.

### View logs

- **Notebook output**: Standard output and errors from the training code appear in the notebook cell output.
- **MLflow logs**: For job-backed notebook workloads such as `.distributed(remote=True)` calls, the MLflow **Logs** tab displays output from the associated job run.

### Monitor live GPU resources

The notebook **GPU resources** pane shows live GPU utilization, memory, and temperature for single-node and multi-node workloads. Use the MLflow **System metrics** tab when you need a persistent record tied to a run.

To open the pane, connect the notebook to AI Runtime, then click ![Chip icon.](<../../_media/chipicon_d069e3_b4573a.svg>) **GPU resources** in the right side pane.

![GPU resources pane showing utilization, memory, and temperature metrics for each GPU.](<../../_media/gpu_resources_panel_90d90a_450020.png>)

The pane polls metrics every 10 seconds and retains up to 2 hours of history. Click ![Refresh icon.](<../../_media/refreshicon_5cd452_286656.svg>) **Refresh** to fetch the latest values. After 5 minutes of inactivity, the pane pauses. Reopen it to resume monitoring.

## Troubleshoot access to logs

The **Logs** tab on an MLflow run page streams output from the associated Azure Databricks job run. Access to the MLflow experiment does not imply access to the job.

If the tab shows **You don't have access to these logs**, ask a user with **Can Manage** permission or a workspace admin to grant you at least **Can View** on the job. See [Control access to a job](<../../07_Data_Engineering/privileges_e21d18/_index.md>).

## Global limits in Azure Databricks

See [Resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits).
