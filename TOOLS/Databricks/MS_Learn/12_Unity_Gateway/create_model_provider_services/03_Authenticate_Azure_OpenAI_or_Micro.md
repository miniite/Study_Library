---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/03_Authenticate_Azure_OpenAI_or_Micro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Authenticate Azure OpenAI or Microsoft Foundry with a service credential

[← Create a model provider service](<02_Create_a_model_provider_service.md>) · [Send a custom provider API key in a header →](<04_Send_a_custom_provider_API_key_in.md>) · section 3/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can authenticate an Azure OpenAI or Microsoft Foundry provider with a [service credential](<../../06_Data_guides/service_credentials.md>) instead of storing an API key or a Microsoft Entra ID service principal client secret. A service credential holds an Azure identity that Unity Catalog governs, so no long-lived secret is copied into the model provider service: Azure Databricks obtains short-lived tokens from that identity to authenticate each request.

Create the model provider service as described in [Create a model provider service](#create-mps). Select **Azure OpenAI** or **Microsoft Foundry** as the provider type and enter its connection details, including the endpoint base URL. Then set **Auth method** to **Service credential** and select the credential instead of entering an API key or client secret. A service credential replaces only the secret, so the endpoint base URL is still required.

Confirm the following requirements:

- The owner of the model provider service has `ACCESS` on the service credential. Because Azure Databricks re-checks the owner's access when serving requests, the owner must keep it for as long as the provider is in use. Revoking it stops queries for everyone, even callers who hold `EXECUTE` on the provider. To grant the owner access to the credential:

  ```sql
  GRANT ACCESS ON SERVICE CREDENTIAL <service-credential-name> TO `<model-provider-service-owner>`;
  ```
- The credential's purpose is **service**, not storage.
- The credential is available in the workspaces requests come from. Its workspace bindings still apply, so a request from a workspace the credential isn't bound to fails there, even though the model provider service itself is reachable from any workspace that shares the metastore.
- The service credential's Azure identity is authorized to call the Azure OpenAI or Microsoft Foundry deployments you plan to query. To create a service credential, see [Create service credentials](<../../06_Data_guides/service_credentials.md>).

Callers who query the provider need the same grants as for any other provider. They don't need any privilege on the service credential, which is what keeps the credential itself out of their reach.

The model provider service tracks a credential by its internal identifier, so you can rename a credential without query failure.

If you delete a credential, queries fail and there is no warning that a model provider service references it. Confirm that there are no references to this credential before you delete it.

You can't switch an existing model provider service between service credential and API key or client secret authentication. Create a new model provider service instead.
