---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/function_calling/02_Supported_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Function calling on Azure Databricks - Supported models

[← What is function calling?](<01_What_is_function_calling.md>) · [Use function calling →](<03_Use_function_calling.md>) · section 2/3 of [Function calling on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about function calling on Databricks, including what it is, when to use it and how to implement it with your AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the supported models and which model serving feature makes each model available. See [Applicable model terms](<../acceptable_use_models.md>) for these models.

- For models made available by Foundation Model APIs, see [Foundation Model APIs limits](<../../15_Machine_learning/model_serving_limits.md#fmapi-limits>) for region availability.
- For models made available by External models, see [Region availability](<../../15_Machine_learning/model_serving_limits.md#regions>) for region availability.

Important

- Starting December 11, 2024, Meta-Llama-3.3-70B-Instruct replaces support for Meta-Llama-3.1-70B-Instruct in Foundation Model APIs pay-per-token endpoints.

| Model | Made available using model serving feature | Notes |
| --- | --- | --- |
| [Claude-Fable-5.1](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Gemini 3.1 Flash Lite](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. For Google Gemini endpoints, the `id` field on `function_call` and `function_response` content parts is not supported. |
| [Claude-Sonnet-5.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Sonnet-5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Sonnet-4.6](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Sonnet-4.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Haiku-5.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Haiku-4.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Qwen3.5 122B A10B](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput endpoints. |
| [Qwen3-Next 80B A3B Instruct](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [GPT OSS 20B](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput endpoints. |
| [GPT OSS 120B](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput endpoints. |
| [Gemma-3-12B](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput endpoints. |
| [Claude-Opus-5.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-4.8](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-4.7](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-4.6](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-4.5](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Claude-Opus-4.1](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token endpoints. |
| [Meta-Llama-4-Maverick](<../supported_models/34_Meta_Llama_4_Maverick.md#meta-llama-4-maverick>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput workloads. |
| [Meta-Llama-3.3-70B-Instruct](<../supported_models/_index.md>) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput workloads. |
| [Meta-Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct) | Foundation Model APIs | Supported on pay-per-token and provisioned throughput workloads. |
| [Gemini 4 Argon](<../supported_models/_index.md>) | ADI Services | Supported on pay-per-token endpoints through [ADI Services](https://docs.databricks.com/adi). |
| [DeepSeek V4.1 Flash](<../supported_models/_index.md>) | ADI Services | Supported on pay-per-token endpoints through [ADI Services](https://docs.databricks.com/adi). |
| gpt-4o | External models |  |
| gpt-4o-2024-08-06 | External models |  |
| gpt-4o-2024-05-13 | External models |  |
| gpt-4o-mini | External models |  |
| claude-3-5-sonnet-latest | External models | Anthropic model provider |
| claude-3-5-haiku-latest | External models | Anthropic model provider |
| claude-3-5-opus-latest | External models | Anthropic model provider |
| claude-3-5-sonnet-20241022 | External models | Anthropic model provider. This model supports tool calling using [Computer Use (beta)](https://docs.anthropic.com/en/docs/build-with-claude/computer-use). |
| claude-3-5-haiku-20241022 | External models | Anthropic model provider |
| claude-3-5-sonnet-20240620 | External models | Anthropic model provider |
| claude-3-haiku-20240307 | External models | Anthropic model provider |
| claude-3-opus-20240229 | External models | Anthropic model provider |
| claude-3-sonnet-20240229 | External models | Anthropic model provider |
| claude-3-5-sonnet-20241022-v2:0 | External models | Bedrock Anthropic model provider. This model supports tool calling using [Computer Use (beta)](https://docs.aws.amazon.com/bedrock/latest/userguide/computer-use.html). |
| claude-3-5-haiku-20241022-v1:0 | External models | Bedrock Anthropic model provider |
| claude-3-5-sonnet-20240620-v1:0 | External models | Bedrock Anthropic model provider |
| claude-3-sonnet-20240229-v1:0 | External models | Bedrock Anthropic model provider |
| claude-3-opus-20240229-v1:0 | External models | Bedrock Anthropic model provider |
