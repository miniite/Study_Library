---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/04_Send_a_custom_provider_API_key_in"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Send a custom provider API key in a header

[← Authenticate Azure OpenAI or Microsoft Foundry with a service credential](<03_Authenticate_Azure_OpenAI_or_Micro.md>) · [Back a provider credential with a Unity Catalog secret →](<05_Back_a_provider_credential_with_a.md>) · section 4/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A custom provider sends its API key as a bearer token by default. When your endpoint expects the key in a specific header instead, use API key header authentication and name the header yourself. Azure Databricks then sends the key on each outbound request as `<header name>: <header value>`.

Create the model provider service as described in [Create a model provider service](#create-mps). Select **Custom** as the provider type, then set **Auth method** to **API key header** and supply the **Header name** your endpoint expects (such as `X-API-Key` or `Ocp-Apim-Subscription-Key`) along with the **Header value**.

The two methods are mutually exclusive: a custom provider uses either a bearer token or a named header, not both. Header authentication takes exactly one header.

The header name must be a valid HTTP header name: letters, digits, and the characters `` !#$%&'*+-.^_`|~ ``, up to 255 characters. Any other character is rejected, including spaces, colons, slashes, and line breaks.
