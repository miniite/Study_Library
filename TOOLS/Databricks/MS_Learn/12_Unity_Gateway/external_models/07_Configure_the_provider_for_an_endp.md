---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/07_Configure_the_provider_for_an_endp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Configure the provider for an endpoint - Cohere

[← Configure the provider for an endpoint - OpenAI](<06_Configure_the_provider_for_an_endp.md>) · [Configure the provider for an endpoint - Anthropic →](<08_Configure_the_provider_for_an_endp.md>) · section 7/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Configuration Parameter | Description | Required | Default |
| --- | --- | --- | --- |
| `cohere_api_key` | The Azure Databricks secret key reference for a Cohere API key. If you prefer to paste your API key directly, see `cohere_api_key_plaintext`. | You must provide an API key using one of the following fields: `cohere_api_key` or `cohere_api_key_plaintext`. |  |
| `cohere_api_key_plaintext` | The Cohere API key provided as a plaintext string. If you prefer to reference your key using Azure Databricks Secrets, see `cohere_api_key`. | You must provide an API key using one of the following fields: `cohere_api_key` or `cohere_api_key_plaintext`. |  |
| `cohere_api_base` | The base URL for the Cohere service. | No |  |
