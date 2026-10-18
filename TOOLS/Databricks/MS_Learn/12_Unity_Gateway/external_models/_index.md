---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models

**Learn page, split into 15 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/)

<!-- explainer:start -->
> **From Microsoft Learn** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page describes external models configured directly on a Model Serving endpoint. To register external model providers as governed Unity Catalog objects that you can query across workspaces and track spend on, see [Model providers external to Databricks](<../model_provider_services.md>).

Important

The code examples in this article demonstrate usage of the [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) MLflow Deployments CRUD API.

This article describes external models in Model Serving including its supported model providers and limitations.

## Sections (read in order)

1. [What are external models?](<01_What_are_external_models.md>)
2. [Model providers](<02_Model_providers.md>)
3. [Supported models](<03_Supported_models.md>)
4. [Endpoint configuration](<04_Endpoint_configuration.md>)
5. [Configure the provider for an endpoint](<05_Configure_the_provider_for_an_endp.md>)
6. [Configure the provider for an endpoint - OpenAI](<06_Configure_the_provider_for_an_endp.md>)
7. [Configure the provider for an endpoint - Cohere](<07_Configure_the_provider_for_an_endp.md>)
8. [Configure the provider for an endpoint - Anthropic](<08_Configure_the_provider_for_an_endp.md>)
9. [Configure the provider for an endpoint - Azure OpenAI](<09_Configure_the_provider_for_an_endp.md>)
10. [Configure the provider for an endpoint - Google Cloud Vertex AI](<10_Configure_the_provider_for_an_endp.md>)
11. [Configure the provider for an endpoint - Amazon Bedrock](<11_Configure_the_provider_for_an_endp.md>)
12. [Configure the provider for an endpoint - AI21 Labs](<12_Configure_the_provider_for_an_endp.md>)
13. [Configure the provider for an endpoint - Custom provider](<13_Configure_the_provider_for_an_endp.md>)
14. [Configure AI Gateway on an endpoint](<14_Configure_AI_Gateway_on_an_endpoin.md>)
15. [Query an external model endpoint](<15_Query_an_external_model_endpoint.md>)
