---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/scikit_learn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/scikit-learn"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use scikit-learn on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/scikit-learn)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to train machine learning models using scikit-learn in Azure Databricks. Basic classification model. End-to-end example of ML on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/scikit-learn](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/scikit-learn); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page provides examples of how you can use the `scikit-learn` package to train machine learning models in Azure Databricks. [scikit-learn](https://scikit-learn.org/stable/index.html) is one of the most popular Python libraries for single-node machine learning and is included in Databricks Runtime and Databricks Runtime ML. See [Databricks Runtime release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/) for the scikit-learn library version included with your cluster's runtime.

You can [import these notebooks](<../20_Notebooks/notebook_export_import.md#import-notebook>) and run them in your Azure Databricks workspace.

## Basic example using scikit-learn

This notebook provides a quick overview of machine learning model training on Azure Databricks. It uses the `scikit-learn` package to train a simple classification model. It also illustrates the use of [MLflow](<mlflow/_index.md>) to track the model development process, and [Optuna](<automl_hyperparam_tuning.md#optuna-overview>) to automate hyperparameter tuning.

Tip

Tell Genie Code to do this for you:

```
Create tables in Unity Catalog for these datasets and then use those tables to train a classification model to predict wine quality.
/databricks-datasets/wine-quality/winequality-white.csv and /databricks-datasets/wine-quality/winequality-red.csv
```

If your workspace is enabled for Unity Catalog, use this version of the notebook:

#### scikit-learn classification notebook (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning-with-unity-catalog.html)

If your workspace is not enabled for Unity Catalog, use this version of the notebook:

#### scikit-learn classification notebook

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/ml-quickstart-training.html)

## End-to-end example using scikit-learn on Azure Databricks

This notebook uses scikit-learn to illustrate a complete end-to-end example of loading data, model training, distributed hyperparameter tuning, and model inference. It also illustrates model lifecycle management using MLflow Model Registry to log and register your model.

If your workspace is enabled for Unity Catalog, use this version of the notebook:

#### Use scikit-learn with MLflow integration on Databricks (Unity Catalog)

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-end-to-end-example-uc.html)

If your workspace is not enabled for Unity Catalog, use this version of the notebook:

#### Use scikit-learn with MLflow integration on Databricks

[Get notebook](https://docs.databricks.com/notebooks/source/mlflow/mlflow-end-to-end-example.html)
