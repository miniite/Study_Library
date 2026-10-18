---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Machine learning on Azure Databricks

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/)

<!-- explainer:start -->
> **From Microsoft Learn** - Build, deploy, and manage classic ML and deep learning applications on Databricks using a unified data and ML platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build, deploy, and manage machine learning applications on Azure Databricks. The integrated platform unifies the entire ML lifecycle from data preparation to production monitoring.

Looking for AI agents? See [Develop agents on Azure Databricks](<../13_Develop_agents/agents.md>).

## Get started

Try a quickstart, vibe code a model, and use notebooks.

| Guide | Description |
| --- | --- |
| [Get started: Build your first machine learning model on Databricks](<../04_Get_started_tutorials/ml_get_started/_index.md>) | Build and deploy a simple classification model with scikit-learn. |
| [Use Genie Code for data science](<../11_Genie/ds_agent.md>) | Use an agent to explore data, build models, and iterate. |
| [Databricks notebooks](<../20_Notebooks/notebooks.md>) | Collaborative development environment with support for Python, R, Scala, and SQL. |
| [Concepts: Data science and machine learning on Azure Databricks](<concepts.md>) | Learn the core concepts behind data science and machine learning on Azure Databricks. |

## Train classic machine learning models

Engineer features, create machine learning models, and track experiments.

| Feature | Description |
| --- | --- |
| [Feature Store](<feature_store/_index.md>) | Do feature engineering, manage features in Unity Catalog, and serve features in production. |
| [Model training examples](<training_examples.md>) | Explore end-to-end examples for training classic ML models with popular libraries. |
| [Databricks Runtime for ML](<databricks_runtime_ml.md>) | Pre-configured clusters with scikit-learn, XGBoost, MLflow, and other ML libraries, plus support for deep learning frameworks. |
| [MLflow tracking](<tracking/_index.md>) | Track experiments, compare model performance, and manage the complete model development lifecycle. |

## Train deep learning models

Use managed compute and built-in frameworks to develop deep learning models.

| Feature | Description |
| --- | --- |
| [AI Runtime](<ai_runtime.md>) | Use serverless GPU compute for custom deep learning training and inference workloads. |
| [Distributed training examples](<distributed_training_76c108.md>) | Explore examples of distributed deep learning using Ray, TorchDistributor, and DeepSpeed. |
| [DL best practices](<dl_best_practices/_index.md>) | Learn about framework choice, data loading, distributed scaling, and managing the deep learning model lifecycle. |
| [Ray on Databricks](<ray_66f134.md>) | Scale ML workloads with distributed computing for large-scale model training and inference. |

## Deploy and serve models

Deploy models to production with scalable endpoints for real-time, streaming, or batch inference.

| Feature | Description |
| --- | --- |
| [Model Serving](<model_serving/_index.md>) | Deploy custom models and LLMs as REST endpoints with automatic scaling and GPU support. |
| [AI Gateway](<../12_Unity_Gateway/overview_serving_endpoints.md>) | Govern and monitor access to models served on Azure Databricks with usage tracking, payload logging, and security controls. |
| [Batch inference](<model_inference.md>) | Deploy models for batch and streaming inference and prediction on large datasets. |
| [Foundation model APIs](<../12_Unity_Gateway/foundation_model_apis.md>) | Access and query state-of-the-art AI models hosted by Databricks. |

## Monitor and govern ML systems

Ensure model quality, data integrity, and compliance with comprehensive monitoring and governance tools.

| Feature | Description |
| --- | --- |
| [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) | Govern data, features, models, and functions with unified access control, lineage tracking, and discovery. |
| [MLflow for Models](<mlflow/_index.md>) | Manage the full ML lifecycle, from experiments and models to evaluation and deployment. |
| [Anomaly detection](<../27_Unity_Catalog/anomaly_detection/_index.md>) | Monitor data freshness and completeness at the catalog level. |
| [Data profiling](<../27_Unity_Catalog/data_profiling/_index.md>) | Monitor data quality, model performance, and prediction drift with automated alerts and root cause analysis. |

## Productionize ML workflows

Scale machine learning operations with automated workflows, CI/CD integration, and production-ready pipelines.

| Feature | Description |
| --- | --- |
| [Models in Unity Catalog](<manage_model_lifecycle/_index.md>) | Use the model registry in Unity Catalog for centralized governance and to manage the model lifecycle, including deployments. |
| [Lakeflow Jobs](<../07_Data_Engineering/jobs.md>) | Build automated workflows for ML pipelines. |
| [Declarative Automation Bundles](<../23_Developers/bundles_ac2b9f.md>) | Manage Azure Databricks infrastructure as code for CI/CD, including ML training and deployment. |
| [MLOps workflows](<mlops_workflow/_index.md>) | Learn about end-to-end MLOps with automated training, testing, and deployment pipelines. |
