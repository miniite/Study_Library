---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/06_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - OpenAI

[← Configure the provider for an endpoint](<05_Configure_the_provider_for_an_endp.md>) · [Configure the provider for an endpoint - Cohere →](<07_Configure_the_provider_for_an_endp.md>) · section 6/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `openai_api_key` | The Azure Databricks secret key reference for an OpenAI API key using the OpenAI service. If you prefer to paste your API key directly, see `openai_api_key_plaintext`. | You must provide an API key using one of the following fields: `openai_api_key` or `openai_api_key_plaintext`. |  |
| `openai_api_key_plaintext` | The OpenAI API key using the OpenAI service provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `openai_api_key`. | You must provide an API key using one of the following fields: `openai_api_key` or `openai_api_key_plaintext` must be provided. |  |
| `openai_api_type` | An optional field to specify the type of OpenAI API to use. | No | `openai` |
| `openai_api_base` | The base URL for the OpenAI API. | No | `https://api.openai.com/v1` |
| `openai_api_version` | An optional field to specify the OpenAI API version. | No |  |
| `openai_organization` | An optional field to specify the organization in OpenAI. | No |  |
