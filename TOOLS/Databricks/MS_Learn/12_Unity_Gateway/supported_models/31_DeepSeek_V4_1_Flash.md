---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/31_DeepSeek_V4_1_Flash"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - DeepSeek V4.1 Flash

[← Moonshot AI Kimi K3](<30_Moonshot_AI_Kimi_K3.md>) · [DeepSeek V4 Flash (0731) →](<32_DeepSeek_V4_Flash_0731.md>) · section 31/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 31/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model service name**: `system.ai.deepseek-v4-1-flash`

**Endpoint name**: `databricks-deepseek-v4-1-flash`

**Supported inputs**: text, image

**Availability**: Pay-per-token (including [priority pay-per-token](<../priority_mode.md>)) and [reserved provisioned throughput](<../reserved_provisioned_throughput/_index.md>). See [supported regions](<../model_region_availability.md>).

DeepSeek V4.1 Flash is a multimodal mixture-of-experts model with 552 billion backbone parameters developed by DeepSeek and hosted by Databricks. It supports reasoning, coding, and agentic tool use. For model architecture, evaluations, and limitations, see the [DeepSeek V4.1 Flash model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash).

This model supports adjustable reasoning effort. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
