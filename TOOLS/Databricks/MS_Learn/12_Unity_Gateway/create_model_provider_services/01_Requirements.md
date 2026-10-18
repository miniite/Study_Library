---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Requirements

[← overview](<_index.md>) · [Create a model provider service →](<02_Create_a_model_provider_service.md>) · section 1/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- `CREATE SERVICE` on the schema where you create the model provider service, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema.
- The credentials for the external provider you want to register (for example, an OpenAI API key or an AWS access key pair).
- To authenticate Azure OpenAI or Microsoft Foundry with a service credential instead of a key or secret, you must have an existing service credential and `ACCESS` on it. See [Authenticate Azure OpenAI or Microsoft Foundry with a service credential](#azure-service-credential).

To back a provider credential with a customer-owned Unity Catalog secret instead of storing the value inline, you must have an existing Unity Catalog secret and `READ SECRET` on it. See [Back a provider credential with a Unity Catalog secret](#uc-secret-auth).
