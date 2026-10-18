---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/45_Anthropic_Claude_Opus_5_5"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Anthropic Claude Opus 5.5

[← Anthropic Claude Fable 5](<44_Anthropic_Claude_Fable_5.md>) · [Anthropic Claude Opus 5 →](<46_Anthropic_Claude_Opus_5.md>) · section 45/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 45/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with the terms of Anthropic's [usage policy](<../acceptable_use_models.md>). See also the Databricks [Master Cloud Services Agreement](https://www.databricks.com/legal/mcsa) and, where applicable, the Databricks [Business Associate Agreement](https://www.databricks.com/legal/baa).

**Model service name**: `system.ai.claude-opus-5-5`

**Endpoint name**: `databricks-claude-opus-5-5`

**Supported inputs**: text, image

Claude Opus 5.5 is a multimodal reasoning model for complex coding, agentic workflows, and long-context analysis. It uses adaptive thinking to allocate reasoning effort dynamically and supports image input and multi-step tool use.

Claude Opus 5.5 accepts `low`, `medium`, `high`, `xhigh`, and `max` effort levels. Databricks uses `medium` by default, and reasoning cannot be disabled. See [Query reasoning models](<../query_reason_models/_index.md>) for details.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

This endpoint is hosted by Databricks within the Databricks security perimeter.
