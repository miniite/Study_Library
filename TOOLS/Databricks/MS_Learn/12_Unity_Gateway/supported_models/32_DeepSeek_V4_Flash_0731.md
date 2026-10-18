---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/32_DeepSeek_V4_Flash_0731"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - DeepSeek V4 Flash (0731)

[← DeepSeek V4.1 Flash](<31_DeepSeek_V4_1_Flash.md>) · [Google Gemma 3 12B →](<33_Google_Gemma_3_12B.md>) · section 32/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

DeepSeek V4 Flash (0731) is deprecated and is planned for retirement on November 5, 2026. See [Deprecated and retired models](<../retired_models_policy/_index.md>) for the recommended replacement model and guidance for how to migrate during deprecation.

**Model service name**: `system.ai.deepseek-v4-flash-0731`

**Endpoint name**: `databricks-deepseek-v4-flash-0731`

**Supported inputs**: text

DeepSeek V4 Flash (0731) is a hybrid mixture of experts (MoE) language model with 284 billion total parameters and 13 billion active parameters developed by DeepSeek. The model is optimized for fast, cost-efficient reasoning, coding, and agentic tool use.

This model supports adjustable reasoning effort. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

## OpenAI GPT OSS 120B

**Model service name**: `system.ai.gpt-oss-120b`

**Endpoint name**: `databricks-gpt-oss-120b`

**Supported inputs**: text

GPT OSS 120B is a state-of-the-art, reasoning model with chain-of-thought and adjustable reasoning effort levels built and trained by OpenAI. It is OpenAI's flagship open-weight model and features a 128K token context window. The model is built for high-quality reasoning tasks.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

## OpenAI GPT OSS 20B

**Model service name**: `system.ai.gpt-oss-20b`

**Endpoint name**: `databricks-gpt-oss-20b`

**Supported inputs**: text

GPT OSS 20B is a state-of-the-art, lightweight reasoning model built and trained by OpenAI. This model has a 128K token context window and excels at real-time copilots and batch inference tasks.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
