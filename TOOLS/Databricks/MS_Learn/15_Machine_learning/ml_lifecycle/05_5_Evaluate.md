---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_lifecycle/05_5_Evaluate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning lifecycle - 5. Evaluate

[← 4. Train models and track experiments](<04_4_Train_models_and_track_experimen.md>) · [6. Register, stage and test models →](<06_6_Register_stage_and_test_models.md>) · section 5/8 of [Machine learning lifecycle](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Understand the end-to-end ML lifecycle on Databricks, from use-case scoping and data preparation through training, evaluation, staging, production deployment, and ongoing monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-lifecycle); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

During development, define quality evaluation metrics based on the requirements from scoping:

- Your base metrics might be common ML metrics like accuracy, AUC, RMSE or domain-specific metrics.
- Your evaluation might also include derived metrics, such as bias and fairness across population segments, measured by comparing base metrics across segments of your data.

Define metrics using your chosen ML library or framework, using [MLflow's built-in metrics module](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.metrics.html), or your custom logic. For all metrics, [log metrics in MLflow runs](<../logged_model/_index.md>) to link them to their corresponding models. The metrics you define during development and training can be reused later as metrics for [production monitoring](#monitor).
