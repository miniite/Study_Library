---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/28_Zhipu_AI_GLM_5_3_Flash"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Zhipu AI GLM 5.3 Flash

[← Zhipu AI GLM 5.3](<27_Zhipu_AI_GLM_5_3.md>) · [Zhipu AI GLM 5.2 (legacy) →](<29_Zhipu_AI_GLM_5_2_legacy.md>) · section 28/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model service name**: `system.ai.glm-5-3-flash`

**Endpoint name**: `databricks-glm-5-3-flash`

**Supported inputs**: text, image

GLM-5.3-Flash is a natively multimodal mixture of experts (MoE) model with 320 billion total parameters and 18 billion active parameters developed by Zhipu AI. The model supports a context length of 1,048,576 tokens and is optimized for reasoning, coding, and agentic tool use. [Learn more about GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash).

This model always reasons, and reasoning cannot be disabled. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
