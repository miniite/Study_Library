---
id: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks/concepts/07_AI_and_machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/02_What_is_Databricks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks components - AI and machine learning

[← Data engineering](<06_Data_engineering.md>) · [Data warehousing →](<08_Data_warehousing.md>) · section 7/8 of [Azure Databricks components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn fundamental Azure Databricks components such as workspaces, data objects, clusters, machine learning models, and access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts](https://learn.microsoft.com/en-us/azure/databricks/getting-started/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides an integrated end-to-end environment with managed services for developing and deploying AI and machine learning applications.

### Machine learning runtime

To help you develop ML and AI models, Databricks provides a Databricks Runtime for Machine Learning, which automates compute creation with pre-built machine learning and deep learning infrastructure including the most common ML and DL libraries. It also has built-in, pre-configured GPU support including drivers and supporting libraries. Browse to information about the latest runtime releases from [Databricks Runtime release notes versions and compatibility](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/).

### Experiment

A collection of [MLflow runs](<../../15_Machine_learning/tracking/_index.md>) for developing agents, LLM applications, and ML models. See [Organize training runs with MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

### Features

Features are an important component of ML models. A feature store enables feature sharing and discovery across your organization and also ensures that the same feature computation code is used for model training and inference. See [Databricks Feature Store](<../../15_Machine_learning/feature_store/_index.md>).

### AI models

Databricks supports the exploration, development, and deployment of AI models, including:

- AI playground, a chat-like environment in the workspace where you can test, prompt, and compare LLMs. See [Chat with LLMs and prototype AI apps using AI Playground](<../../13_Develop_agents/ai_playground.md>).
- A built-in set of pre-configured foundation models that you can query:
  - See [Pay-per-token Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md#token-foundation-apis>).
  - See [[Recommended] Deploy foundation models from Unity Catalog](/azure/databricks/machine-learning/foundation-model-apis/deploy-prov-throughput-foundation-model-apis.md#uc) for foundation models you can serve with a single click.
- Third-party hosted LLMs, called [external models](<../../12_Unity_Gateway/external_models/_index.md>). These models are meant to be used as-is.
- Capabilities to customize a foundation model to optimize its performance for your specific application (often called fine-tuning). See [Foundation Model Fine-tuning (EoL)](<../../15_Machine_learning/foundation_model_training.md>).

### Model registry

Databricks provides a hosted version of MLflow Model Registry in Unity Catalog. Models registered in Unity Catalog inherit centralized access control, lineage, and cross-workspace discovery and access. See [Manage model lifecycle in Unity Catalog](<../../15_Machine_learning/manage_model_lifecycle/_index.md>).

### Model serving

Model Serving provides a unified interface to deploy, govern, and query AI models. Each model you serve is available as a REST API that you can integrate into your web or client application. With Model Serving, you can deploy your own models, foundation models, or third-party models hosted outside of Databricks. See [Deploy models using Model Serving](<../../15_Machine_learning/model_serving/_index.md>).
