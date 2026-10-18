---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/foundation_model_apis"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks Foundation Model APIs

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides an overview of the Foundation Model APIs in Databricks. It includes requirements for use, supported models, and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides an overview of Foundation Model APIs on Azure Databricks. It includes requirements for use, supported models, and limitations.

## What are Databricks Foundation Model APIs?

[Model Serving](<../15_Machine_learning/model_serving/_index.md>) now supports Foundation Model APIs which allow you to access and query state-of-the-art open models from a serving endpoint. These models are hosted by Databricks and you can quickly and easily build applications that use them without maintaining your own model deployment. Foundation Model APIs is a [Databricks Designated Service](https://learn.microsoft.com/en-us/azure/databricks/resources/designated-services), which means that it uses [Databricks Geos](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos) to manage data residency when processing customer content.

The Foundation Model APIs are provided in the following modes:

- Pay-per-token: This is the easiest way to start accessing foundation models on Databricks and is recommended for beginning your journey with Foundation Model APIs. For production workloads, Databricks recommends [priority pay-per-token](#priority-mode), also referred to as priority mode, for latency-sensitive workloads that need more consistent performance under load.
- Provisioned throughput: This mode is recommended for all production workloads, especially those that require high throughput, performance guarantees, fine-tuned models, or have additional security requirements. Provisioned throughput endpoints are available with compliance certifications like HIPAA.
- AI Functions optimized models: This mode is recommended for batch inference workloads. You can choose to run batch inference using any AI or ML model using AI Functions.

See [Use Foundation Model APIs](#use-foundation-apis) for guidance on how to use these modes and the supported models.

Using the Foundation Model APIs you can do the following:

- Query a generalized LLM to verify a project's validity before investing more resources.
- Query a generalized LLM to create a quick proof-of-concept for an LLM-based application before investing in training and deploying a custom model.
- Use a foundation model, along with a vector index, to build a chatbot using retrieval augmented generation (RAG).
- Replace proprietary models with open alternatives to optimize for cost and performance.
- Efficiently compare LLMs to see the best candidate for your use case, or swap a production model with a better performing one.
- Build an LLM application for development or production on top of a scalable, SLA-backed LLM serving solution that can support your production traffic spikes.

## Requirements

- Databricks API token to authenticate endpoint requests.
- Serverless compute (for provisioned throughput models).
- A workspace in one of the following supported regions:
  - [Pay-per-token regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).
  - [Provisioned throughput regions](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

## Use Foundation Model APIs

You have multiple options for using the Foundation Model APIs.

Most Foundation Model APIs are compatible with OpenAI, so you can use the OpenAI client for querying. You can also use the UI, the Foundation Models APIs Python SDK, the MLflow Deployments SDK, or the REST API for querying supported models. OpenJev models use the [TypeSafe System One API](<query_systemone_models.md>). Databricks recommends using the OpenAI client SDK or API for extended interactions with compatible models and the UI for trying out the feature.

See [Use foundation models](<score_foundation_models/_index.md>) for scoring examples.

### Pay-per-token Foundation Model APIs

Preconfigured endpoints that serve the pay-per-token models are accessible in your Azure Databricks workspace. These pay-per-token models are recommended for getting started. To access them in your workspace, click **AI Gateway** in the workspace sidebar. The pay-per-token models are listed on the **Models** tab as system-provided model services. See [System-provided model services](<foundation_model_overview/02_Use_a_model.md#system-provided-model-services>) .

![Serving endpoints list](<../_media/serving_endpoints_list_f8081f_077b74.png>)

- [Supported pay-per-token models](<foundation_model_overview/_index.md>).
- See [Use foundation models](<score_foundation_models/_index.md>) for guidance on how to query Foundation Model APIs.
- See [Foundation model REST API reference](<api_reference/_index.md>) for required parameters and syntax.

#### Priority pay-per-token

Priority pay-per-token, also referred to as priority mode, is a pay-per-token capability for latency-sensitive, real-time applications. When you send a request with the `service_tier` parameter set to `"priority"`, Azure Databricks admits the request ahead of standard best-effort pay-per-token traffic for more consistent latency under load. Priority mode is opt-in per request, requires no commitment, and is billed at a higher per-token rate.

See [Priority pay-per-token for Foundation Model APIs](<priority_mode.md>).

### Provisioned throughput Foundation Model APIs

Provisioned throughput provides endpoints with optimized inference for foundation model workloads that require performance guarantees. Databricks recommends provisioned throughput for production workloads.

- [Provisioned throughput supported model architectures](<model_region_availability.md>).
- See [On-demand provisioned throughput Foundation Model APIs](<deploy_prov_throughput_foundation_model_apis.md>) for a step-by-step guide on how to deploy Foundation Model APIs in provisioned throughput mode.

Provisioned throughput support includes:

- **Base models of all sizes**. Base models can be accessed using the Databricks Marketplace, or you can alternatively download them from Hugging Face or another external source and register them in the Unity Catalog. The latter approach works with any fine-tuned variant of the supported models.
- **Fine-tuned variants of base models**, such as models that are fine-tuned on proprietary data.
- **Fully custom weights and tokenizers**, such as those trained from scratch or continued pre-trained or **other variations using the base model architecture** (for example, CodeLlama).

### AI Functions for batch inference

See [Transform unstructured data using AI Functions](<../13_Develop_agents/ai_functions/_index.md>).

See [Deploy batch inference pipelines](<../15_Machine_learning/batch_inference_pipelines/_index.md>) for how to create batch inference pipelines using AI Functions.

## Limitations

See [Foundation Model APIs limits](<../15_Machine_learning/model_serving_limits.md#fmapi-limits>).

## Additional resources

- [Use foundation models](<score_foundation_models/_index.md>)
- [On-demand provisioned throughput Foundation Model APIs](<deploy_prov_throughput_foundation_model_apis.md>)

- [Foundation model REST API reference](<api_reference/_index.md>)
- [foundation model Unity Catalog permissions](<model_uc_permissions.md>)

- [Deploy batch inference pipelines](<../15_Machine_learning/batch_inference_pipelines/_index.md>)
- [Detailed list of models supported by Databricks Foundation Model APIs](<supported_models/_index.md>)
