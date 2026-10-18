---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_model_provider_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-provider-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover and govern access to external model providers (model provider services)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-provider-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover model provider services and govern access to external providers with Unity Catalog privileges, including offering providers to different teams.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-provider-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-provider-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Discover the [external model providers](<model_provider_services.md>) (model provider services) available to you, and govern access to them with Unity Catalog privileges.

## Requirements

- To manage a model provider service, you must have the `MANAGE` privilege on it, or `MANAGE` on its catalog or schema.

## Discover model provider services

A model provider service is a Unity Catalog securable, so it appears in Catalog Explorer under its catalog and schema alongside your other data and AI assets. Use Catalog Explorer to find the model provider services you have access to and inspect their provider type and configuration. The service does not display credentials.

## Govern access with Unity Catalog privileges

Grant or revoke access to a model provider service with the same `GRANT` and `REVOKE` statements you use for other Unity Catalog securables. To query a model provider service, a user needs `EXECUTE` on it and `USE CATALOG` and `USE SCHEMA` on its catalog and schema.

```sql
-- Grant access to a team
GRANT USE CATALOG ON CATALOG main TO ai_team;
GRANT USE SCHEMA ON SCHEMA main.default TO ai_team;
GRANT EXECUTE ON MODEL PROVIDER SERVICE main.default.openai_prod TO ai_team;

-- Revoke access
REVOKE EXECUTE ON MODEL PROVIDER SERVICE main.default.openai_prod FROM ai_team;
```

Note

Privilege and service policy changes can take a few minutes to propagate on query requests. During that time, requests might still use the previous privileges.

Callers query a model provider service without ever seeing its credentials: Unity Gateway attaches the stored credential at request time. Granting `EXECUTE` therefore lets a team use a provider without distributing its API key.

Rotate or replace the stored credential by updating the model provider service. Editing a model provider service requires `MANAGE` on it, held either directly or inherited from the parent catalog or schema. Grant `MANAGE` only to principals you intend to let configure which provider credential the service uses. The service does not return the stored credential in plaintext on read. Updating the service replaces the credential and does not reveal it.

### Providers backed by a service credential

An Azure OpenAI or Microsoft Foundry provider can authenticate with a service credential instead of a stored key or secret. Access then depends on two objects rather than one:

- Callers still need the same grants as any other provider. Using a service credential adds no requirement: callers need no privilege on the credential itself.
- The model provider service's owner must hold `ACCESS` on the service credential, and must keep it. Azure Databricks re-checks the owner's access when serving requests, so revoking the owner's `ACCESS` disables the provider for everyone, even callers who hold `EXECUTE`.

For how to configure this authentication method, see [Authenticate Azure OpenAI or Microsoft Foundry with a service credential](<create_model_provider_services/_index.md>).

### Providers backed by a Unity Catalog secret

A provider credential can be backed by a customer-owned Unity Catalog secret instead of a stored inline value. Access then depends on two objects rather than one:

- Callers still need the same grants as any other provider. Using a Unity Catalog secret adds no requirement: callers need no privilege on the secret itself.
- The model provider service's owner must hold `READ SECRET` on the Unity Catalog secret, and must keep it. Azure Databricks re-checks the owner's access when serving requests, so revoking the owner's `READ SECRET` disables the provider for everyone, even callers who hold `EXECUTE`.

For how to configure this authentication method, see [Back a provider credential with a Unity Catalog secret](<create_model_provider_services/_index.md>).

## Offer different providers to different teams

To give different teams access to different providers, create a separate model provider service for each and grant `EXECUTE` accordingly. For example, create one service for a lower-cost provider for general use and another for a premium provider for a smaller group. See [Create and manage providers with Model Provider Services](<create_model_provider_services/_index.md>).

```sql
-- All users can query the standard provider
GRANT EXECUTE ON MODEL PROVIDER SERVICE ai_platform.default.standard TO `account users`;

-- Only power users can query the premium provider
GRANT EXECUTE ON MODEL PROVIDER SERVICE ai_platform.default.premium TO ai_power_users;
```

Configure different rate limits on each model provider service to manage capacity and cost. See [Apply rate limits to model and MCP services](<rate_limits.md>).

## Govern the content of interactions

Important

Service policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Unity Gateway is generally available, but its beta capabilities are enabled separately. An account admin must turn on the **Unity Gateway** beta features from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Unity Catalog privileges determine whether a principal can query a model provider service. To govern how each interaction proceeds, for example, to block a response that contains unsafe content or PII, attach a service policy to the model provider service. Service policies are how you implement guardrails: built-in guardrails cover common risks such as PII, prompt injection, and unsafe content, custom policies enforce rules specific to your organization, and external service policies enforce a third-party guardrail vendor's decisions.

Note

`ASK` approval is available only for MCP Services during the input phase. If a custom SQL or Python policy returns `ASK` for a Model Provider Service, Azure Databricks blocks the request or response because Model Provider Services cannot ask the user for approval.

Note

Service policies are not evaluated on [passthrough requests](<query_model_provider_services.md#query-an-unmanaged-path-passthrough>), which Unity Gateway forwards to the provider unchanged when you enable **Forward all URL paths**. They apply only to the provider's [supported API paths](<query_model_provider_services.md#query-supported-apis>).

To learn about service policies and attach one, see:

- [Service policies for AI securables](<../27_Unity_Catalog/service_policies/_index.md>) for concepts, built-in guardrails, and evaluation model.
- [Create and attach a service policy](<../27_Unity_Catalog/create_service_policy/_index.md>) for how to write a policy function and attach it to a service.
- [Enforce a partner guardrail with an external service policy](<../27_Unity_Catalog/external_policies/_index.md>) for how to enforce a third-party guardrail vendor's decisions on a service.

## Next steps

- [Model providers external to Databricks](<model_provider_services.md>)
- [Create and manage providers with Model Provider Services](<create_model_provider_services/_index.md>)
- [Query external model providers (model provider services)](<query_model_provider_services.md>)
- [Track model usage](<usage_tracking/_index.md>)
