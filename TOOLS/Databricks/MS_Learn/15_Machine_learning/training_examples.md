---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/training_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/training-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model training examples

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/training-examples)

<!-- explainer:start -->
> **From Microsoft Learn** - Explore examples of training machine learning and deep learning models in Azure Databricks with popular open-source libraries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/training-examples](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/training-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section includes examples showing how to train machine learning models on Azure Databricks using many popular open-source libraries.

You can also use [AutoML](<automl.md>), which automatically prepares a dataset for model training, performs a set of trials using open-source libraries such as scikit-learn and XGBoost, and creates a Python notebook with the source code for each trial run so you can review, reproduce, and modify the code.

## Machine learning examples

| Package | Notebook(s) | Features |
| --- | --- | --- |
| scikit-learn | [Machine learning tutorial](<scikit_learn.md#basic-example>) | Unity Catalog, classification model, MLflow, automated hyperparameter tuning with Hyperopt and MLflow |
| scikit-learn | [End-to-end example](<scikit_learn.md#e2e-example>) | Unity Catalog, classification model, MLflow, automated hyperparameter tuning with Hyperopt and MLflow, XGBoost |
| MLlib | [MLlib examples](<mllib.md>) | Binary classification, decision trees, GBT regression, Structured Streaming, custom transformer |
| xgboost | [XGBoost examples](<xgboost.md>) | Python, PySpark, and Scala, single node workloads and distributed training |

## Hyperparameter tuning examples

For general information about hyperparameter tuning in Azure Databricks, see [Hyperparameter tuning](<automl_hyperparam_tuning.md>).

Note

The open-source version of [Hyperopt](https://github.com/hyperopt/hyperopt) is no longer being maintained.

Hyperopt is not included in Databricks Runtime for Machine Learning after 16.4 LTS ML. Azure Databricks recommends using either [Optuna](<optuna.md>) for single-node optimization or [RayTune](https://docs.ray.io/en/latest/tune/index.html) for a similar experience to the deprecated Hyperopt distributed hyperparameter tuning functionality. Learn more about using [RayTune](<ray_mlflow/_index.md>) on Azure Databricks.

| Package | Notebook | Features |
| --- | --- | --- |
| Optuna | [Get started with Optuna](<optuna.md>) | Optuna, distributed Optuna, scikit-learn, MLflow |
| Hyperopt | [Distributed hyperopt](<hyperopt_spark_mlflow_integration.md>) | Distributed hyperopt, scikit-learn, MLflow |
| Hyperopt | [Compare models](<hyperopt_model_selection.md>) | Use distributed hyperopt to search hyperparameter space for different model types simultaneously |
| Hyperopt | [Distributed training algorithms and hyperopt](<hyperopt_distributed_ml.md>) | Hyperopt, MLlib |
| Hyperopt | [Hyperopt best practices](<hyperopt_best_practices.md>) | Best practices for datasets of different sizes |
