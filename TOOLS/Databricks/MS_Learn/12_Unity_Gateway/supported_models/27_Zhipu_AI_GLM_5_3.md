---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/27_Zhipu_AI_GLM_5_3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Zhipu AI GLM 5.3

[← Alibaba Cloud Qwen3-Next 80B A3B Instruct](<26_Alibaba_Cloud_Qwen3_Next_80B_A3B_I.md>) · [Zhipu AI GLM 5.3 Flash →](<28_Zhipu_AI_GLM_5_3_Flash.md>) · section 27/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Model service name**: `system.ai.glm-5-3`

**Endpoint name**: `databricks-glm-5-3`

**Supported inputs**: text

GLM-5.3 is a text-only mixture of experts (MoE) language model developed by Zhipu AI for coding and agentic tool use. It supports function calling, parallel tool calls, structured output, a context window of up to 1,048,576 tokens, and up to 65,536 output tokens. Reasoning is always enabled: `reasoning_effort` accepts `low`, `high`, and `max`; omitted, `minimal`, `medium`, or `xhigh` values use `max`, and `none` is rejected. See [Query reasoning models](<../query_reason_models/_index.md>) and the [Z.ai GLM-5.3 documentation](https://docs.z.ai/guides/llm/glm-5.3).

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
