---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/ray_mlflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integrate MLflow and Ray

**Learn page, split into 3 sections** · `integration` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to integrate MLflow and Ray to track distributed AI workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/ray-mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize their AI applications while controlling costs and managing access to models and data. With over 30 million monthly downloads, thousands of organizations rely on MLflow each day to ship AI to production with confidence. Combining Ray with MLflow allows you to distribute workloads with Ray and track models, metrics, parameters, and metadata generated during training with MLflow.

This article covers how to integrate MLflow with the following Ray components:

- [Ray Core](#ray-core): General-purpose distributed applications that aren't covered by Ray Tune and Ray Train
- [Ray Train](#ray-train): Distributed model training
- [Ray Tune](#ray-tune): Distributed hyperparameter tuning

- [Model Serving](#model-serving): Deploying models for real-time inference

## Sections (read in order)

1. [Integrate Ray Core and MLflow](<01_Integrate_Ray_Core_and_MLflow.md>)
2. [Ray Train and MLflow](<02_Ray_Train_and_MLflow.md>)
3. [Ray Tune and MLflow](<03_Ray_Tune_and_MLflow.md>)
