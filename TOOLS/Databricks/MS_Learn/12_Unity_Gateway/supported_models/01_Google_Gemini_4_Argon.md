---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/01_Google_Gemini_4_Argon"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Google Gemini 4 Argon

[← overview](<_index.md>) · [OpenAI GPT-6.1 Sol →](<02_OpenAI_GPT_6_1_Sol.md>) · section 1/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Customers are responsible for ensuring their compliance with [applicable model terms](<../acceptable_use_models.md>).

This model uses a global endpoint and requires [cross geography routing to be enabled](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).

- **Model service name**: `system.ai.databricks-gemini-4-argon`
- **Endpoint name**: `databricks-gemini-4-argon`
- **Supported inputs**: text, image, video, audio

Gemini 4 Argon is a multimodal reasoning model developed and trained by Google. It supports function calling, coding, and complex reasoning over text, images, video, and audio. [Learn more about Gemini 4 Argon](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/guides/gemini-4-argon).

The model is hosted by Databricks. On Azure, it is provided as an ADI Service, hosted and invoiced by Databricks.

For reasoning controls, supported values, and defaults, see [Query reasoning models](<../query_reason_models/_index.md>). Reasoning cannot be disabled.

This model supports pay-per-token workloads. See [supported regions](<../model_region_availability.md>).

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
