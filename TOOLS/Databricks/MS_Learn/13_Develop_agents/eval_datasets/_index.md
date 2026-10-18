---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/eval_datasets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Evaluation dataset reference

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets)

<!-- explainer:start -->
> **From Microsoft Learn** - Evaluation datasets in MLflow store test inputs and ground-truth expectations for GenAI evaluation, with a defined schema and built-in lineage tracking.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/eval-datasets); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Evaluation datasets in MLflow define the structured test data used to evaluate your agent: `inputs`, optional ground-truth `expectations`, and lineage fields such as source and tags. This page documents the dataset schema and links to the most frequently used SDK methods and classes.

For general information and examples of how to use evaluation datasets, see [Evaluate your agent](<../eval_harness/_index.md>).

## Sections (read in order)

1. [Evaluation dataset schema](<01_Evaluation_dataset_schema.md>)
2. [MLflow evaluation dataset UI](<02_MLflow_evaluation_dataset_UI.md>)
3. [MLflow evaluation dataset SDK reference](<03_MLflow_evaluation_dataset_SDK_refe.md>)
