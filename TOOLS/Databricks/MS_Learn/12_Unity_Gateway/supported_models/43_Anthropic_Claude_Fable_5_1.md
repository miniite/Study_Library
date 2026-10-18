---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/43_Anthropic_Claude_Fable_5_1"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Anthropic Claude Fable 5.1

[← Anthropic Claude Sonnet 4.5](<42_Anthropic_Claude_Sonnet_4_5.md>) · [Anthropic Claude Fable 5 →](<44_Anthropic_Claude_Fable_5.md>) · section 43/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 43/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with the terms of Anthropic's [usage policy](<../acceptable_use_models.md>). See also the Databricks [Master Cloud Services Agreement](https://www.databricks.com/legal/mcsa) and, where applicable, the Databricks [Business Associate Agreement](https://www.databricks.com/legal/baa).

Important

For Claude Fable 5.1, prompts and responses are retained for 30 days for trust and safety purposes. Customers who opt out of data retention cannot use Claude Fable 5.1. This data is processed by automated safety systems and may in certain instances be flagged for human review. The data is deleted automatically after 30 days, except in the event of a safety investigation, or legal requirements to retain the data beyond 30 days. Anthropic is a limited subprocessor for this safety retention purpose.

**Model service name**: `system.ai.claude-fable-5-1`

**Endpoint name**: `databricks-claude-fable-5-1`

**Supported inputs**: text, image

Claude Fable 5.1 is Anthropic's frontier multimodal reasoning model for long-running agentic coding, knowledge work, and scientific discovery. It uses always-on adaptive thinking and supports per-turn effort controls and thinking updates between tool calls for sustained, complex workflows.

Claude Fable 5.1 accepts `low`, `medium`, `high`, `xhigh`, and `max` effort levels. Reasoning cannot be disabled. See [Query reasoning models](<../query_reason_models/_index.md>) for details.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.

This endpoint is hosted by Databricks within the Databricks security perimeter.
