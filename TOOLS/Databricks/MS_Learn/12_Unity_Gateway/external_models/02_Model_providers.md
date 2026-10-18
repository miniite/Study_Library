---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/02_Model_providers"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Model providers

[← What are external models?](<01_What_are_external_models.md>) · [Supported models →](<03_Supported_models.md>) · section 2/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

External models in Model Serving is designed to support a variety of model providers. A provider represents the source of the machine learning models, such as OpenAI, Anthropic, and so on. Each provider has its specific characteristics and configurations that are encapsulated within the `external_model` field of the [external model endpoint configuration](#endpoint).

The following providers are supported:

- **openai**: For models offered by [OpenAI](https://platform.openai.com/) and the [Azure](https://learn.microsoft.com/en-us/azure/cognitive-services/openai/) integrations for Azure OpenAI and Azure OpenAI with AAD.
- **anthropic**: For models offered by [Anthropic](https://docs.anthropic.com/claude/docs).
- **cohere**: For models offered by [Cohere](https://docs.cohere.com/docs).
- **amazon-bedrock**: For models offered by [Amazon Bedrock](https://aws.amazon.com/bedrock/).
- **google-cloud-vertex-ai**: For models offered by [Google Cloud Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/models).
- **databricks-model-serving**: For Model Serving endpoints with compatible schemas. See [Endpoint configuration](#endpoint).
- **custom**: For alternate providers or models behind custom proxies that are OpenAI API compatible, but not directly supported by Databricks.

To request support for a provider not listed here, try using the **custom** provider option or reach out to your Databricks account team.
