---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/13_Google_Gemini_3_8_Flash"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Google Gemini 3.8 Flash

[← OpenAI GPT-5 mini](<12_OpenAI_GPT_5_mini.md>) · [Google Gemini 3.7 Flash →](<14_Google_Gemini_3_7_Flash.md>) · section 13/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

See [Applicable model terms](<../acceptable_use_models.md>) for Gemini 3.8 Flash.

This model is hosted on a global endpoint and requires [cross geography routing to be enabled](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).

**Model service name**: `system.ai.gemini-3-8-flash`

**Endpoint name**: `databricks-gemini-3-8-flash`

**Supported inputs**: text, image, video, audio

Gemini 3.8 Flash is a multimodal AI model developed and trained by Google. It supports function calling and hybrid reasoning for general-purpose and multimodal workloads. The `reasoning_effort` parameter accepts values of `"low"`, `"medium"` (default), or `"high"`. Gemini 3.8 Flash does not support `"minimal"`. [Learn more about Gemini 3.8 Flash](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini/3-8-flash).

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
