---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_foundation_model_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create foundation model serving endpoints

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to format scoring requests for your served foundation model, and how to send those requests to the model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/create-foundation-model-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn how to create model serving endpoints that deploy and serve foundation models.

[Model Serving](<../../15_Machine_learning/model_serving/_index.md>) supports the following models:

- [External models](<../external_models/_index.md>). These are foundation models that are hosted outside of Databricks. Endpoints that serve external models can be centrally governed and customers can establish rate limits and access control for them. Examples include foundation models like OpenAI's GPT-4 and Anthropic's Claude.

- State-of-the-art open foundation models made available by [Foundation Model APIs](<../foundation_model_apis.md>). These models are curated foundation model architectures that support optimized inference. Base models, like Meta-Llama-3.3-70B-Instruct and GTE-Large, are available for immediate use with **pay-per-token** pricing. Production workloads, using base or fine-tuned models, can be deployed with performance guarantees using **provisioned throughput**.

Model Serving provides the following options for model serving endpoint creation:

- The Serving UI
- REST API
- MLflow Deployments SDK

For creating endpoints that serve traditional ML or Python models, see [Create custom model serving endpoints](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>).

## Sections (read in order)

1. [Requirements + Create a foundation model serving endpoint](<01_Requirements_Create_a_foundation_m.md>)
2. [Create an external model serving endpoint](<02_Create_an_external_model_serving_e.md>)
3. [Update model serving endpoints](<03_Update_model_serving_endpoints.md>)
