---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking_observability/01_What_MLflow_provides"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Experiment tracking and observability - What MLflow provides

[← overview](<_index.md>) · [How MLflow runs are created →](<02_How_MLflow_runs_are_created.md>) · section 1/4 of [Experiment tracking and observability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Track experiments, metrics, and artifacts with MLflow, share experiments with your team, monitor GPU resources, and view logs on AI Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An MLflow experiment groups related training runs, and each run provides a persistent record of the training configuration and results.

- **Metrics and parameters**: Record training loss, evaluation metrics, learning rates, and hyperparameters, then compare them across runs.
- **System metrics**: View GPU, CPU, and memory utilization for managed runs on the **System metrics** tab.
- **Logs**: View driver output for a job-backed workload on the run's **Logs** tab.
- **Artifacts and models**: Store model files, configurations, and other outputs with the run. Use a Unity Catalog volume for large or durable artifacts.
- **Sharing and collaboration**: Grant access to an experiment so that other workspace users can view and compare its runs. See [Organize training runs with MLflow experiments](<../experiments/_index.md>).
- **Framework integrations**: Use MLflow integrations with Hugging Face Transformers, PyTorch Lightning, and other supported libraries.

For job-backed workloads, such as workloads submitted with `databricks air run`, the Azure Databricks job run complements MLflow by recording execution status, compute, attempts, and driver output.
