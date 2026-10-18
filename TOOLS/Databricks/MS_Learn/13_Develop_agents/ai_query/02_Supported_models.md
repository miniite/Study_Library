---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_query/02_Supported_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ai_query - Supported models

[← Requirements + Best practices](<01_Requirements_Best_practices.md>) · [Use `ai_query` with foundation models →](<03_Use_ai_query_with_foundation_model.md>) · section 2/4 of [Use ai_query](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use ai\_query, the general-purpose AI Function that queries any supported model directly from SQL or Python on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`ai_query` supports Databricks-hosted models, provisioned throughput models, custom models, and external models.

The following table summarizes the supported model types, the associated models, and model serving endpoint configuration requirements for each.

| Type | Description | Supported models | Requirements |
| --- | --- | --- | --- |
| Databricks-hosted models | Azure Databricks hosts these foundation models and offers `system.ai` model services that you can query using `ai_query`. See [Model availability by region](<../../12_Unity_Gateway/model_region_availability.md>) for which models are supported for each Model Serving feature and their region availability. | See [Databricks-hosted inference](<../../12_Unity_Gateway/foundation_model_overview/_index.md>) for the full list of supported foundation models on Model Serving. These models are supported and optimized for getting started with batch inference and production workflows:   - `system.ai.qwen35-122b-a10b` - `system.ai.qwen3-next-80b-a3b-instruct` - `system.ai.claude-opus-4-8` - `system.ai.claude-opus-4-7` - `system.ai.claude-opus-4-6` - `system.ai.claude-sonnet-4-6` - `system.ai.gpt-oss-20b` - `system.ai.gpt-oss-120b` - `system.ai.gemma-3-12b` - `system.ai.llama-4-maverick` - `system.ai.meta-llama-3-3-70b-instruct` - `system.ai.meta-llama-3-1-8b-instruct` - `system.ai.qwen3-embedding-0-6b` - `system.ai.gte-large-en`   OpenAI and Google Gemini models are only available through ADI Services, provided by Databricks. To access these models in your Azure Databricks environment, see [ADI Services](https://docs.databricks.com/adi). Other Azure Databricks-hosted models are available for use with AI Functions, but are not recommended for batch inference production workflows at scale. These other models are made available for real-time inference using [Foundation Model APIs pay-per-token](<../../12_Unity_Gateway/foundation_model_apis.md>). | Databricks Runtime 15.4 LTS or above is required to use this functionality. Requires no endpoint provisioning or configuration. Your use of these models is subject to the [Applicable model terms](<../../12_Unity_Gateway/acceptable_use_models.md>) and AI Functions [region availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support). |
| Provisioned throughput models | AI Functions works with provisioned throughput models deployed on Model Serving. | - Fine-tuned foundation models deployed on Model Serving - Provisioned throughput models deployed on Model Serving | - For fine-tuned foundation models, you must [create a provisioned throughput endpoint](<../../12_Unity_Gateway/deploy_prov_throughput_foundation_model_apis.md>) in Model Serving. See  [Use `ai_query` with foundation models](#foundation-model) for notebook examples. - AI Functions does not use the compute provisioned to the endpoint. AI Functions fully manages the scaling used for batch inference. |
| Custom models and external models | You can bring your own custom or external models and query them using AI Functions. AI Functions offers flexibility so you can query models for real-time inference or batch inference scenarios. | - Foundation models hosted outside of Azure Databricks. These models are made available using [external models](<../../12_Unity_Gateway/external_models/_index.md>). See [Access foundation models hosted outside of Databricks](<../../12_Unity_Gateway/foundation_model_endpoints_legacy.md#external-model>) for a list of supported external models. - Custom traditional ML and DL models | - For external models, you must [create an external model serving endpoint](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>). - For custom traditional ML and DL models, you must [create a custom model serving endpoint](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>). See  [Use `ai_query` with traditional ML models](#custom-model) for a notebook example. |
