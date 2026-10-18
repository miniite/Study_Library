---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/supported_models/19_Google_Gemini_3_1_Flash_Image"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detailed list of models supported by Databricks Foundation Model APIs - Google Gemini 3.1 Flash Image

[← Google Gemini 3.1 Pro Preview](<18_Google_Gemini_3_1_Pro_Preview.md>) · [Google Gemini 3.1 Flash Lite →](<20_Google_Gemini_3_1_Flash_Lite.md>) · section 19/54 of [Detailed list of models supported by Databricks Foundation Model APIs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/54)** - This article describes the state-of-the-art foundation models hosted by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/supported-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

See [Applicable model terms](<../acceptable_use_models.md>) for Gemini 3.1 Flash Image.

This model is hosted on a global endpoint and requires [cross geography routing to be enabled](https://learn.microsoft.com/en-us/azure/databricks/resources/databricks-geos#cross-geo-processing).

This model generates images as output, in addition to text. Google uses pass-through pricing for this model, and output image tokens are billed separately from output text tokens. See [Google's Gemini 3.1 Flash Image pricing](https://ai.google.dev/gemini-api/docs/pricing#gemini-3.1-flash-image) for details.

Gemini 3.1 Flash Image is only available through Foundation Model APIs pay-per-token. It isn't supported for provisioned throughput, AI Functions batch inference, `ai_query`, or AI Playground.

**Model service name**: `system.ai.gemini-3-1-flash-image`

**Endpoint name**: `databricks-gemini-3-1-flash-image`

**Supported inputs**: text, image

Gemini 3.1 Flash Image is Google's image-generation Gemini model. A single request can return generated images alongside text. This model doesn't support function calling.

AI models can make mistakes, misunderstand intent, and hallucinate or give incorrect answers. Databricks recommends customers evaluate their models to ensure they're operating as intended.
