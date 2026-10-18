---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/04_4_Train_models_and_track_experimen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 4. Train models and track experiments

[← 3. Prepare data and features](<03_3_Prepare_data_and_features.md>) · [5. Evaluate →](<05_5_Evaluate.md>) · section 4/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data science and ML applications use many different approaches, each of which has its own requirements for ML algorithms and libraries, compute requirements, and workflows. Azure Databricks provides flexible environments and compute for different workloads, with experiment tracking unified under [MLflow](https://mlflow.org/).

### Environments and compute

By default, use [serverless compute](<../../18_Compute/serverless.md>) for both interactive notebooks and automated jobs. Serverless compute starts instantly and scales up and down automatically with your workload.

For GPU acceleration, attach GPUs to your serverless compute, which then uses the [AI Runtime](<../ai_runtime.md>), an environment preconfigured for GPU training and inference.

For both CPU and GPU workloads, you can also use [classic compute](<../../18_Compute/use_compute.md>) with the [Databricks Runtime for Machine Learning](<../databricks_runtime_ml.md>).

Customize any of the preceding environments with your ML libraries. With environments often highly customized for ML applications, leverage MLflow tracking to record dependencies, verify reproducibility, and avoid training-serving skew.

### MLflow tracking

Use [Azure Databricks-managed MLflow](https://www.databricks.com/product/managed-mlflow) for tracking your experimentation and logging model metadata:

- [Organize project logs in **experiments**](<../experiments/_index.md>), with recorded **runs** for training or evaluation.
- In each run, log parameters, metrics, and artifacts [automatically](https://mlflow.org/docs/latest/ml/tracking/autolog/) or [manually](https://mlflow.org/docs/latest/ml/tracking/quickstart/).
- During experimentation, [compare runs in the MLflow UI](<../visualize_runs.md>) to find the best-performing configuration.
- [Log models with MLflow](<../logged_model/_index.md>) to store model artifacts with full provenance: which dataset, which code, and which environment produced this model. This metadata simplifies deploying models to production, plus auditing and troubleshooting.

### Get started with modeling

[Genie Code](<../../11_Genie/ds_agent.md>) can generate a complete ML notebook from a plain-language description of the prediction task, including feature selection from the Feature Store, ML training, and MLflow tracking.

Also see [resources for hyperparameter tuning](<../automl_hyperparam_tuning.md>), [model training examples](<../training_examples.md>), and [Ray on Databricks](<../ray_66f134.md>).

For deep learning and GPU-accelerated classic ML training, see [AI Runtime examples](<../examples.md>).
