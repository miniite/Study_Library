---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/automl_hyperparam_tuning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hyperparameter tuning

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about automated MLflow tracking and hyperparameter tuning in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/automl-hyperparam-tuning/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python libraries like Optuna, Ray Tune, and Hyperopt simplify and automate hyperparameter tuning to efficiently find an optimal set of hyperparameters for machine learning models. These libraries scale across multiple computes to quickly find hyperparameters with minimal manual orchestration and configuration requirements.

## Optuna

[Optuna](https://github.com/optuna/optuna) is a light-weight framework that makes it easy to define a dynamic search space for hyperparameter tuning and model selection. Optuna includes some of the latest optimization and machine learning algorithms.

Optuna can be easily parallelized with Joblib to scale workloads, and integrated with MLflow to track hyperparameters and metrics across trials.

To get started with Optuna, see [Hyperparameter tuning with Optuna](<optuna.md>).

## Ray Tune

Databricks Runtime ML includes Ray, an open-source framework used for parallel compute processing. Ray Tune is a hyperparameter tuning library that comes with Ray and uses Ray as a backend for distributed computing.

For details on how to run Ray on Databricks, see [What is Ray on Azure Databricks?](<ray_66f134.md>). For examples of Ray Tune, see [Ray Tune documentation](https://docs.ray.io/en/latest/tune/tutorials/tune-distributed.html).

## Hyperopt

Note

The open-source version of [Hyperopt](https://github.com/hyperopt/hyperopt) is no longer being maintained.

Hyperopt is not included in Databricks Runtime for Machine Learning after 16.4 LTS ML. Azure Databricks recommends using either [Optuna](<optuna.md>) for single-node optimization or [RayTune](https://docs.ray.io/en/latest/tune/index.html) for a similar experience to the deprecated Hyperopt distributed hyperparameter tuning functionality. Learn more about using [RayTune](<ray_mlflow/_index.md>) on Azure Databricks.

[Hyperopt](https://github.com/hyperopt/hyperopt) is a Python library used for distributed hyperparameter tuning and model selection. Hyperopt works with both distributed ML algorithms such as Apache Spark MLlib and Horovod, as well as with single-machine ML models such as scikit-learn and TensorFlow.

To get started using Hyperopt, see [Use distributed training algorithms with Hyperopt](<hyperopt_distributed_ml.md>).

## MLlib automated MLflow tracking

Note

MLlib automated MLflow tracking is deprecated and disabled by default on clusters that run Databricks Runtime 10.4 LTS ML and above.

Instead, use [MLflow PySpark ML autologging](https://www.mlflow.org/docs/latest/python_api/mlflow.pyspark.ml.html#mlflow.pyspark.ml.autolog) by calling `mlflow.pyspark.ml.autolog()`, which is enabled by default with [Databricks Autologging](<databricks_autologging/_index.md>).

With MLlib automated MLflow tracking, when you run tuning code that uses CrossValidator or TrainValidationSplit, hyperparameters and evaluation metrics are automatically logged in MLflow.
