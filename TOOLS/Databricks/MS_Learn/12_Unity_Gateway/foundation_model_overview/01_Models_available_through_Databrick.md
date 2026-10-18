---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/foundation_model_overview/01_Models_available_through_Databrick"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks-hosted inference - Models available through Databricks

[← overview](<_index.md>) · [Use a model →](<02_Use_a_model.md>) · section 1/2 of [Databricks-hosted inference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Run inference through Unity Gateway on Databricks-hosted models. Choose a frontier proprietary or open-weight model and serving capacity for your workload.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following models are hosted by Databricks. Each model name links to its specifications.

Model assets in `system.ai` are listed globally. Seeing a model there does not mean it is available in your workspace. Availability depends on your workspace region, cross-geo settings, and model availability. Check the Unity Gateway UI for the corresponding model service and confirm that you have permission to query it.

Listing a model does not send customer data to it for inference. See [Model availability by region](<../model_region_availability.md>) for regional details.

Note

On Azure Databricks, OpenAI and Google Gemini models, along with Zhipu AI GLM 5.3, GLM 5.3 Flash, and GLM 5.2 (legacy), Moonshot AI Kimi K3, Thinking Machine Labs Inkling, and DeepSeek V4.1 Flash and V4 Flash, are available through ADI Services, provided by Databricks. For these model descriptions, see [Detailed list of models supported by Databricks Foundation Model APIs](<../supported_models/_index.md>). For setup and access, see [ADI Services](https://docs.databricks.com/adi).

Important

DeepSeek V4 Flash (0731) is deprecated and is planned for retirement on November 5, 2026. See [Deprecated and retired models](<../retired_models_policy/_index.md>) for the recommended replacement model and guidance for how to migrate during deprecation.

| Provider | Model family | Models |
| --- | --- | --- |
| Anthropic | Claude Haiku | [Claude Haiku 5.5](<../supported_models/_index.md>), [Claude Haiku 4.5](<../supported_models/_index.md>) |
| Anthropic | Claude Sonnet | [Claude Sonnet 5.5](<../supported_models/_index.md>), [Claude Sonnet 5](<../supported_models/_index.md>), [Claude Sonnet 4.6](<../supported_models/_index.md>), [Claude Sonnet 4.5](<../supported_models/_index.md>) |
| Anthropic | Claude Fable | [Claude Fable 5.1](<../supported_models/_index.md>), [Claude Fable 5](<../supported_models/_index.md>) |
| Anthropic | Claude Opus | [Claude Opus 5](<../supported_models/_index.md>), [Claude Opus 4.8](<../supported_models/_index.md>), [Claude Opus 4.7](<../supported_models/_index.md>), [Claude Opus 4.6](<../supported_models/_index.md>), [Claude Opus 4.5](<../supported_models/_index.md>), [Claude Opus 4.1](<../supported_models/_index.md>) |
| OpenAI | GPT | [GPT-6 Astra](<../supported_models/04_OpenAI_GPT_6_Luna.md#openai-gpt-6-astra>), [GPT-5.6 Sol](<../supported_models/_index.md>), [GPT-5.6 Terra](<../supported_models/_index.md>), [GPT-5.6 Luna](<../supported_models/_index.md>), [GPT-5.5 Pro](<../supported_models/_index.md>), [GPT-5.5](<../supported_models/_index.md>), [GPT-5.4](<../supported_models/_index.md>), [GPT-5.4 mini](<../supported_models/_index.md>), [GPT-5.4 nano](<../supported_models/_index.md>), [GPT-5.2](<../supported_models/_index.md>), [GPT-5.1](<../supported_models/_index.md>), [GPT-5](<../supported_models/11_OpenAI_GPT_5_1.md#openai-gpt-5>), [GPT-5 mini](<../supported_models/12_OpenAI_GPT_5_mini.md#openai-gpt-5-mini>), [GPT-5 nano](<../supported_models/12_OpenAI_GPT_5_mini.md#openai-gpt-5-nano>) |
| OpenAI | GPT Codex | [GPT-5.3 Codex](<../supported_models/_index.md>) |
| OpenAI | GPT OSS | [GPT OSS 120B](<../supported_models/_index.md>), [GPT OSS 20B](<../supported_models/_index.md>) |
| Google | Gemini Flash | [Gemini 3.6 Flash](<../supported_models/_index.md>), [Gemini 3.5 Flash](<../supported_models/_index.md>), [Gemini 3.5 Flash Lite](<../supported_models/_index.md>), [Gemini 3.1 Flash Lite](<../supported_models/_index.md>), [Gemini 3 Flash](<../supported_models/_index.md>) |
| Google | Gemini Argon | [Gemini 4 Argon](<../supported_models/_index.md>) |
| Google | Gemini Pro | [Gemini 3.1 Pro Preview](<../supported_models/_index.md>) |
| Google | Gemini image generation | [Gemini 3.1 Flash Image](<../supported_models/_index.md>), [Gemini 3 Pro Image](<../supported_models/_index.md>) |
| Google | Gemma | [Gemma 3 12B](<../supported_models/_index.md>) |
| Meta | Llama | [Llama 4 Maverick](<../supported_models/34_Meta_Llama_4_Maverick.md#meta-llama-4-maverick>), [Llama 3.3 70B Instruct](<../supported_models/_index.md>), [Llama 3.1 8B Instruct](<../supported_models/_index.md>) |
| Alibaba Cloud | Qwen | [OpenJev (Qwen3.5 4B)](<../supported_models/23_OpenJev_Qwen3_5_4B.md#openjev-qwen35-4b>), [Qwen3.5 122B A10B](<../supported_models/_index.md>), [Qwen3-Embedding-0.6B](<../supported_models/_index.md>), [Qwen3-Next 80B A3B Instruct](<../supported_models/_index.md>) |
| Moonshot AI | Kimi | [Kimi K3](<../supported_models/_index.md>) |
| Zhipu AI | GLM | [GLM 5.3](<../supported_models/_index.md>), [GLM 5.3 Flash](<../supported_models/_index.md>), [GLM 5.2 (legacy)](<../supported_models/_index.md>) |
| DeepSeek | DeepSeek | [V4.1 Flash](<../supported_models/_index.md>), [V4 Flash (0731)](<../supported_models/32_DeepSeek_V4_Flash_0731.md#deepseek-v4-flash-0731>) |
| Thinking Machine Labs | Inkling | [Inkling](<../supported_models/_index.md>) |
| Alibaba | GTE | [GTE Large (En)](<../supported_models/_index.md>) |

For deprecated models and recommended replacements, see [Deprecated and retired models](<../retired_models_policy/_index.md>).
