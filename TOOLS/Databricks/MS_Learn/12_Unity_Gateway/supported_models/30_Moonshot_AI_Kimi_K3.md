---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/30_Moonshot_AI_Kimi_K3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Moonshot AI Kimi K3

[← Zhipu AI GLM 5.2 (legacy)](<29_Zhipu_AI_GLM_5_2_legacy.md>) · [DeepSeek V4.1 Flash →](<31_DeepSeek_V4_1_Flash.md>) · section 30/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with [applicable model terms](<../acceptable_use_models.md>).

**Model service name**: `system.ai.kimi-k3`

**Endpoint name**: `databricks-kimi-k3`

**Supported inputs**: text, image

Kimi K3 is a 2.8-trillion-parameter model developed by Moonshot AI with native vision capabilities. The model supports a context length of 1 million tokens and is designed for long-horizon coding, knowledge work, and reasoning.

This model supports adjustable reasoning effort. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
