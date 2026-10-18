---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/29_Zhipu_AI_GLM_5_2_legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Zhipu AI GLM 5.2 (legacy)

[← Zhipu AI GLM 5.3 Flash](<28_Zhipu_AI_GLM_5_3_Flash.md>) · [Moonshot AI Kimi K3 →](<30_Moonshot_AI_Kimi_K3.md>) · section 29/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 29/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model service name**: `system.ai.glm-5-2`

**Endpoint name**: `databricks-glm-5-2`

**Supported inputs**: text

Note

This model is a [legacy](<../retired_models_policy/01_Model_lifecycle_policy.md#model-lifecycle-policy>) model. It is no longer recommended for new workloads.

GLM-5.2 is a mixture of experts (MoE) language model with 753 billion total parameters developed by Zhipu AI. The model supports a context length of 1 million tokens and is optimized for long-horizon reasoning, coding, and agentic tool use.

This model supports adjustable reasoning effort. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
