---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_provider_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Model providers external to Databricks

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-provider-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Register model providers external to Databricks through model provider services, then govern credentials, access, usage, and cost with Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bring model capacity from external providers, such as OpenAI, Anthropic, or Amazon Bedrock, to Azure Databricks through a model provider service in Unity Catalog. A model provider service provides one control point for encrypted credentials, access, usage, and cost. Register each provider one time, and many users and model services can route to it without handling the credentials.

On Azure Databricks, an external model provider is a Unity Catalog securable object (a model provider service) that stores a provider's connection details and encrypted credentials. Because Unity Catalog stores providers, you govern access with the same privileges you use for data, query external models through Unity Gateway without exposing secrets, and track usage and cost from a single governance layer.

## What is a model provider service?

A model provider service lives in a Unity Catalog catalog and schema and uses a three-part name, such as `main.default.openai_prod`. It holds:

- The **provider type** (for example, OpenAI or Amazon Bedrock).
- The **connection configuration** for that provider, such as an endpoint base URL or cloud region.
- The provider **credentials**, which Azure Databricks encrypts and stores. Azure Databricks does not return credentials on read. For Azure OpenAI and Microsoft Foundry, you can reference an existing service credential by name instead of storing a key or secret, and the credential stays where it is. See [Authenticate Azure OpenAI or Microsoft Foundry with a service credential](<create_model_provider_services/_index.md>).

Because a model provider service is a Unity Catalog securable, you manage it the same way you manage other governed objects:

- Grant and revoke access with Unity Catalog privileges.
- Discover it in Catalog Explorer alongside your other data and AI assets.
- Configure Unity Gateway features such as rate limits and inference tables on it.

Callers query a model provider service directly through Unity Gateway by referencing its name, and they don't see the stored credentials. A model provider service can also supply the external provider that a model service routes to, giving administrators a single, governed chokepoint for provider credentials.

## Supported providers

A model provider service supports only the following external providers and authentication methods.

| Provider | Authentication |
| --- | --- |
| OpenAI | API key |
| Azure OpenAI | API key, Microsoft Entra ID service principal (tenant ID, client ID, and client secret), or a [service credential](<../06_Data_guides/service_credentials.md>) |
| Anthropic | API key |
| Amazon Bedrock (bedrock-runtime) | AWS access key pair (access key ID and secret access key) |
| Amazon Bedrock Mantle (bedrock-mantle) | AWS access key pair (access key ID and secret access key) |
| Microsoft Foundry | API key, Microsoft Entra ID service principal (tenant ID, client ID, and client secret), or a [service credential](<../06_Data_guides/service_credentials.md>) |
| Google Gemini Enterprise | Service account key (JSON), with GCP project ID and region |
| Custom | Bearer token, or an API key sent in an HTTP header you name, with an endpoint base URL |

The **Amazon Bedrock** provider connects to the AWS `bedrock-runtime` endpoint. **Amazon Bedrock Mantle** is a separate provider for `bedrock-mantle`. The two endpoints have different API support and can use different model IDs.

When a custom provider's endpoint expects its API key in a specific header rather than as a bearer token, you can name that header. See [Send a custom provider API key in a header](<create_model_provider_services/_index.md>).

Instead of storing a provider credential inline, you can back it with a customer-owned Unity Catalog secret, so the value stays governed in Unity Catalog and rotating it takes effect with no change to the model provider service. See [Back a provider credential with a Unity Catalog secret](<create_model_provider_services/_index.md>).

## Why govern external providers in Unity Catalog?

Without a central registry, every team that uses an external model embeds its own provider credentials in application code or notebooks. Model provider services move that configuration into Unity Catalog so you can:

- **Define a provider once.** Register the credentials and connection details in one place, then let many users and model services share it without ever handling the secret.
- **Govern access with Unity Catalog privileges.** Use the same `GRANT` and `REVOKE` statements you use for other securables to govern who can query each provider.
- **Query across workspaces.** A model provider service is available in any workspace that shares its metastore.
- **Track usage and cost.** Unity Gateway records usage for queries that route through a model provider service. See [Track model usage](<usage_tracking/_index.md>). Azure Databricks also computes estimated spend for requests routed to external models. See [External models](<cost_observability/02_External_models.md#external-models>).
- **Track lineage.** See the model services that route to a provider and the downstream assets that consume its payloads. See [Track model service and provider lineage](<ai_gateway_service_lineage.md>).

## Privileges

The following Unity Catalog privileges apply to model provider services. A principal also needs `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema.

| Privilege | Grants the ability to |
| --- | --- |
| `CREATE SERVICE` (on the schema) | Create a model provider service in the schema. |
| `EXECUTE` | Query the model provider service through Unity Gateway. |
| `READ METADATA` | View the model provider service and its configuration without querying it. |
| `MANAGE` | Edit, delete, and grant access to the model provider service. |

For how to grant and revoke these privileges, see [Discover and govern access to external model providers (model provider services)](<govern_model_provider_services.md>).

## Track model provider service spend in budgets

To include estimated model provider service spend in a [Unity Gateway budget](<budgets.md>), select **Include external model usage** when creating the budget. External model spend then counts toward the budget's alert and block usage thresholds.

External model spend estimates reflect any [price multiplier](<create_model_provider_services/07_Configure_features.md#configure-a-price-multiplier>) configured on the model provider service.

For more information about estimated external model spend, see [External models](<cost_observability/02_External_models.md#external-models>).

## Next steps

- [Create and manage providers with Model Provider Services](<create_model_provider_services/_index.md>)
- [Query external model providers (model provider services)](<query_model_provider_services.md>)
- [Discover and govern access to external model providers (model provider services)](<govern_model_provider_services.md>)
- [Track model usage](<usage_tracking/_index.md>)
- [Analyze Unity Gateway cost](<cost_observability/_index.md>)
- [Track model service and provider lineage](<ai_gateway_service_lineage.md>)
