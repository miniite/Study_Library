---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/dl_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for deep learning on Azure Databricks

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn best practices for each stage of deep learning model development in Databricks from resource management to model serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article includes tips for deep learning on Azure Databricks and information about built-in tools and libraries designed to optimize deep learning workloads such as the following:

- [Delta](<../../21_Tables/delta/_index.md>) to load data
- [Optuna](<../automl_hyperparam_tuning.md#optuna-overview>) to parallelize training
- [Pandas UDFs](<../../23_Developers/pandas/_index.md>) for inference

Azure Databricks provides pre-built deep learning infrastructure with Databricks Runtime for Machine Learning, which includes the most common deep learning libraries like TensorFlow, PyTorch, and Keras. It also has built-in, pre-configured GPU support including drivers and supporting libraries.

Databricks Runtime ML also includes all of the capabilities of the Azure Databricks workspace, such as cluster creation and management, library and environment management, code management with Databricks Git folders, automation support including Lakeflow Jobs and APIs, and integrated MLflow for model development tracking and model deployment and serving.

## Sections (read in order)

1. [Resource and environment management](<01_Resource_and_environment_managemen.md>)
2. [Best practices for loading data](<02_Best_practices_for_loading_data.md>)
3. [Best practices for training deep learning models](<03_Best_practices_for_training_deep_l.md>)
4. [Best practices for inference](<04_Best_practices_for_inference.md>)
