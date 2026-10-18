---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow/04_ML_model_development"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow on Databricks - ML model development

[← Agents and LLM applications](<03_Agents_and_LLM_applications.md>) · [Open source vs. Databricks-managed MLflow features →](<05_Open_source_vs_Databricks_managed.md>) · section 4/5 of [MLflow on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about MLflow on Databricks. MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/](https://learn.microsoft.com/en-us/azure/databricks/mlflow/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow on Databricks provides experiment tracking, model evaluation, a production model registry, and model deployment tools for ML model development.

The following diagram shows how Databricks integrates with MLflow to train and deploy machine learning models.

![MLflow integrates with Databricks to develop and deploy ML models.](<../../_media/mlflow_databricks_integration_ml_d63fd8_af1cfe.png>)

Databricks-managed MLflow is built on Unity Catalog and the Cloud Data Lake to unify all your data and AI assets in the ML lifecycle:

1. **Feature Store:** Databricks automated feature lookups simplifies integration and reduces mistakes.
2. **Train models:** Use Azure Databricks AI features to train models or fine-tune foundation models.
3. **Tracking**: MLflow tracks training by logging parameters, metrics, and artifacts to evaluate and compare model performance.
4. **Model Registry:** MLflow Model Registry, integrated with Unity Catalog centralizes AI models and artifacts.
5. **Model Serving:** Model Serving deploys models to a REST API endpoint.
6. **Monitoring:** Model Serving automatically captures requests and responses to monitor and debug models. MLflow augments this data with trace data for each request.

### Model training

MLflow Models are at the core of AI and ML development on Databricks. MLflow Models are a standardized format for packaging machine learning models and AI agents. The standardized format ensures that models and agents can be used by downstream tools and workflows on Databricks.

- MLflow documentation - [Models](https://mlflow.org/docs/latest/models.html).

Databricks provides features to help you train different kinds of ML models.

- [Train AI models](<../train_model.md>).

### Experiment tracking

Databricks uses MLflow experiments as organizational units to track your work while developing models.

Experiment tracking lets you log and manage parameters, metrics, artifacts, and code versions during machine learning training and agent development. Organizing logs into experiments and runs allows you to compare models, analyze performance, and iterate more easily.

- [Experiment tracking using Databricks](<../tracking/_index.md>).
- See MLflow documentation for general information on [runs and experiment tracking](https://mlflow.org/docs/latest/tracking.html).

### Model Registry with Unity Catalog

MLflow Model Registry is a centralized model repository, UI, and set of APIs for managing the model deployment process.

Databricks integrates Model Registry with Unity Catalog to provide centralized governance for models. Unity Catalog integration allows you to access models across workspaces, track model lineage, and discover models for reuse.

- [Manage models using Databricks Unity Catalog](<../manage_model_lifecycle/_index.md>).
- See MLflow documentation for general information on [Model Registry](https://mlflow.org/docs/latest/model-registry.html).

### Model Serving

Databricks Model Serving is tightly integrated with MLflow Model Registry and provides a unified, scalable interface for deploying, governing, and querying AI models. Each model you serve is available as a REST API that you can integrate into web or client applications.

While they are distinct components, Model Serving heavily relies on MLflow Model Registry to handle model versioning, dependency management, validation, and governance.

- [Model Serving using Databricks](<../model_serving/_index.md>).
