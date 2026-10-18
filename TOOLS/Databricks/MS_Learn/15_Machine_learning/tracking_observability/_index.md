---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/tracking_observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Experiment tracking and observability

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Track experiments, metrics, and artifacts with MLflow, share experiments with your team, monitor GPU resources, and view logs on AI Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/tracking-observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Runtime integrates with MLflow to provide experiment tracking and observability. MLflow provides a single place for a run's parameters, metrics, GPU system metrics, logs, and artifacts, whether you develop in a notebook, submit a workload with the `databricks air` CLI, or schedule a job.

## Sections (read in order)

1. [What MLflow provides](<01_What_MLflow_provides.md>)
2. [How MLflow runs are created](<02_How_MLflow_runs_are_created.md>)
3. [Track Databricks CLI workloads](<03_Track_Databricks_CLI_workloads.md>)
4. [Track notebook workloads](<04_Track_notebook_workloads.md>)
