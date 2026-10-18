---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving/01_What_is_Model_Serving"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy models using Model Serving - What is Model Serving?

[← overview](<_index.md>) · [Models you can deploy →](<02_Models_you_can_deploy.md>) · section 1/5 of [Deploy models using Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about Model Serving and what it offers for ML and AI model deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving provides a unified interface to deploy, govern, and query AI models for real-time and batch inference. Each model you serve is available as a REST API that you can integrate into your web or client application.

Model Serving provides a highly available and low-latency service for deploying models. The service automatically scales up or down to meet demand changes, saving infrastructure costs while optimizing latency performance. This functionality uses [serverless compute](<../../17_Architecture/high_level_architecture.md#serverless>). See the [Model Serving pricing page](https://www.databricks.com/product/pricing/model-serving) for more details.

Model Serving offers a unified REST API and MLflow Deployment API for CRUD and querying tasks. In addition, it provides a single UI to manage all your models and their respective serving endpoints. You can also access models directly from SQL using [AI Functions](<../../13_Develop_agents/ai_functions/_index.md>) for easy integration into analytics workflows.

AI Functions and Model Serving are tightly integrated for batch inference scenarios. You can use any of the task-specific AI Functions or `ai-query` in your batch inference pipelines. If you choose to use a pre-provisioned model that is hosted and managed by Databricks, you don't need to configure a model serving endpoint yourself.

See the following guides to get started:

- For performing batch inference, see [Transform unstructured data using AI Functions](<../../13_Develop_agents/ai_functions/_index.md>).
- For an introductory tutorial on how to serve custom models on Azure Databricks for real-time inference, see [Tutorial: Deploy and query a custom model](<../model_serving_intro.md>).
- For a getting started tutorial on how to query a foundation model on Databricks for real-time inference, see [Get started querying LLMs on Databricks](<../llm_serving_intro.md>).
