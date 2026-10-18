---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/end_to_end_example"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/end-to-end-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: End-to-end classic ML models on Azure Databricks

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow/end-to-end-example)

<!-- explainer:start -->
> **From Microsoft Learn** - An end-to-end example of training classic machine learning models on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/end-to-end-example](https://learn.microsoft.com/en-us/azure/databricks/mlflow/end-to-end-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial notebook presents an end-to-end example of training a classic ML model in Azure Databricks, including loading data, visualizing the data, setting up a parallel hyperparameter optimization, and using MLflow to review the results, register the model, and perform inference on new data using the registered model in a Spark UDF.

You can [import this notebook](<../20_Notebooks/notebook_export_import.md>) and run it yourself, or copy code-snippets and ideas for your own use.

## Notebook

### MLflow 3

This version of the notebook uses [MLflow 3](<mlflow_3_install/_index.md>) and Unity Catalog.

#### XGBoost MLflow 3 tutorial (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-classic-ml-e2e-mlflow-3.html)

### MLflow 2.x

If your workspace is enabled for Unity Catalog, use this version of the notebook:

#### XGBoost MLflow tutorial (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-classic-ml-e2e.html)

If your workspace is not enabled for Unity Catalog, use this version of the notebook:

#### Use scikit-learn with MLflow integration on Databricks

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-end-to-end-example.html)
