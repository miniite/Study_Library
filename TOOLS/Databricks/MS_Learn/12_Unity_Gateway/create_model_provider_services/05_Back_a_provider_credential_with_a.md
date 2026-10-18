---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_model_provider_services/05_Back_a_provider_credential_with_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage providers with Model Provider Services - Back a provider credential with a Unity Catalog secret

[← Send a custom provider API key in a header](<04_Send_a_custom_provider_API_key_in.md>) · [Grant access to a model provider service →](<06_Grant_access_to_a_model_provider_s.md>) · section 5/10 of [Create and manage providers with Model Provider Services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Create and manage a model provider service in Unity Catalog. Register an external provider, store credentials, grant access, and configure AI Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/create-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of storing a provider credential inline, you can point a model provider service at a customer-owned [Unity Catalog secret](<../../26_Security_compliance/unity_catalog_secrets/_index.md>) that holds the value. Azure Databricks reads the secret at query time under the model provider service owner's access and never copies the value onto the model provider service, so rotating the secret takes effect with no change to the model provider service.

This works for any provider whose credential is a single inline value: OpenAI, Azure OpenAI, Anthropic, Amazon Bedrock, Amazon Bedrock Mantle, Microsoft Foundry, Google Gemini Enterprise, and Custom.

Create the model provider service as described in [Create a model provider service](#create-mps). Select the provider type and enter its connection details. For the credential (such as the **API key**), change the authentication type from **Plaintext** to **Secret**, then select the catalog, schema, and secret that identify your Unity Catalog secret.

Confirm the following requirements:

- The owner of the model provider service has `READ SECRET` on the Unity Catalog secret. Because Azure Databricks re-checks the owner's access when serving requests, the owner must keep it for as long as the provider is in use. Revoking it stops queries for everyone, even callers who hold `EXECUTE` on the provider. To grant the owner access to the secret:

  ```sql
  GRANT READ SECRET ON SECRET <catalog>.<schema>.<secret> TO `<model-provider-service-owner>`;
  ```
- The Unity Catalog secret exists before you reference it. To create and govern Unity Catalog secrets, see [Secrets in Unity Catalog](<../../26_Security_compliance/unity_catalog_secrets/_index.md>).

Callers who query the provider need the same grants as for any other provider. They don't need any privilege on the Unity Catalog secret, which is what keeps the secret value out of their reach.

To rotate the credential, update the Unity Catalog secret's value, with no change to the model provider service.

If you delete the Unity Catalog secret, queries fail. The model provider service keeps the now-broken reference so you can see the dependency, and you can restore the provider by updating it to reference a secret that still exists.

Deleting a model provider service never deletes the Unity Catalog secret it references.
