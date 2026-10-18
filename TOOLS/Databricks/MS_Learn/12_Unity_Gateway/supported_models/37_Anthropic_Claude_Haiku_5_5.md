---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/37_Anthropic_Claude_Haiku_5_5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Anthropic Claude Haiku 5.5

[← Meta Llama 3.1 8B Instruct](<36_Meta_Llama_3_1_8B_Instruct.md>) · [Anthropic Claude Haiku 4.5 →](<38_Anthropic_Claude_Haiku_4_5.md>) · section 37/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 37/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with the terms of Anthropic's [usage policy](<../acceptable_use_models.md>). See also the Databricks [Master Cloud Services Agreement](https://www.databricks.com/legal/mcsa) and, where applicable, the Databricks [Business Associate Agreement](https://www.databricks.com/legal/baa).

**Model service name**: `system.ai.claude-haiku-5-5`

**Endpoint name**: `databricks-claude-haiku-5-5`

**Supported inputs**: text, image

Claude Haiku 5.5 is an Anthropic model designed for high-volume, speed-sensitive workloads. It supports tool use through the Anthropic Messages API.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

Claude Haiku 5.5 supports hybrid reasoning with `low`, `medium`, and `high` effort levels. Databricks uses `medium` when you omit the effort, and you can disable reasoning. See [Query reasoning models](<../query_reason_models/_index.md>) for supported values and request examples.

This endpoint is hosted by Databricks within the Databricks security perimeter.
