---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/52_Thinking_Machine_Labs_Inkling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Thinking Machine Labs Inkling

[← Anthropic Claude Opus 4.1](<51_Anthropic_Claude_Opus_4_1.md>) · [GTE Large (En) →](<53_GTE_Large_En.md>) · section 52/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 52/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Thinking Machine Labs Inkling will be retired on October 30, 2026. See [Deprecated and retired models](<../retired_models_policy/_index.md>) for the recommended replacement model and guidance for how to migrate during deprecation.

Important

Inkling is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

**Model service name**: `system.ai.inkling`

**Endpoint name**: `databricks-inkling`

**Supported inputs**: text, image

Inkling is a mixture of experts (MoE) language model with 975 billion total parameters and 41 billion active parameters developed by Thinking Machine Labs. The model supports a context length of 1 million tokens and is optimized for coding, reasoning, and agentic tool-use tasks.

This model always reasons. See [Query reasoning models](<../query_reason_models/_index.md>) for supported `reasoning_effort` values and defaults.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
