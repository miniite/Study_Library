---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ml_capabilities/04_Track_and_manage_experiments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks data science and ML capabilities - Track and manage experiments

[← Train ML models](<03_Train_ML_models.md>) · [Deploy and serve models →](<05_Deploy_and_serve_models.md>) · section 4/8 of [Azure Databricks data science and ML capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Use Databricks for building, deploying, and monitoring machine learning models at scale across the full ML lifecycle.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/concepts/ml-capabilities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Azure Databricks-managed MLflow](https://www.databricks.com/product/managed-mlflow) provides the foundation for reproducible, auditable ML development. Its integrations with [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) and Git provide tracking and lineage for data and code assets. Each model version in the registry links back to the training run, dataset, environment, and git commit that produced it, providing a complete audit trail for any deployed model.

| Category | Features |
| --- | --- |
| Experiment tracking | [MLflow tracking](<../tracking/_index.md>) logs parameters, metrics, and artifacts for every training run. Compare runs in the MLflow UI to identify the best-performing configuration. |
| Model registry | [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>) provides an MLflow model registry integrated with Unity Catalog. Versioned model artifacts are governed with lifecycle aliases (`Staging`, `Production`), access control, lineage, and cross-workspace sharing. |
| Reproducibility | Notebooks and code can be versioned using [Databricks Git folders](<../../23_Developers/repos.md>) and integrated with any Git provider. |
