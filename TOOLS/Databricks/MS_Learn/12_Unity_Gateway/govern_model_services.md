---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_model_services"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover and govern access to model services

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-services)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover model services across workspaces and govern access with Unity Catalog privileges, including restricting system.ai models for teams.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Discover the [model services](<model_services/_index.md>) available to you, and govern access to them with Unity Catalog privileges.

## Requirements

- To manage a model service, you must have the `MANAGE` privilege on it, or `MANAGE` on its catalog or schema. To manage system-provided model services in `system.ai`, you must be a metastore administrator or have `MANAGE` on `system.ai`.

## Discover model services

To find the model services available to you in Catalog Explorer, the Unity Gateway UI, or the Unity Catalog REST API, see [model services](<model_services/_index.md>).

## Govern access with Unity Catalog privileges

Govern access to a model service with the same Unity Catalog privileges you use for other securables. To query a model service, a user needs `EXECUTE` on it and `USE CATALOG` and `USE SCHEMA` on its catalog and schema.

To manage access in Catalog Explorer, open the model service and use its **Permissions** tab:

- To grant a team access, click **Grant**, select the team, and grant `EXECUTE`. Make sure the team also has `USE CATALOG` and `USE SCHEMA` on the model service's catalog and schema.
- To revoke access, select the team's `EXECUTE` grant and click **Revoke**.

Note

Privilege and service policy changes can take a few minutes to propagate on query requests. During that time, requests might still use the previous privileges.

Azure Databricks uses definer's privileges to invoke a model service, which means it evaluates the query against the *owner's* Unity Catalog privileges rather than the caller's. When a user queries a model service, Azure Databricks checks that the owner has `EXECUTE` on the referenced destinations. The caller does not need direct access to them.

Destinations include Databricks-hosted models and any [model provider services](<model_provider_services.md>) the model service routes to. To reference a model provider service as a destination, the owner needs `EXECUTE`, `USE CATALOG`, and `USE SCHEMA` on it. Because invocation uses the owner's privileges, the owner must keep `EXECUTE` on every referenced model provider service, primary and fallback. If the owner loses `EXECUTE` on one, requests to the model service fail.

## Restrict a system-provided model service

By default, all account users can query the system-provided model services in `system.ai`. To prevent all users from querying a specific model service, such as a higher-cost model, open that model service in Catalog Explorer and, on its **Permissions** tab, add a `DENY` on `EXECUTE` for the **account users** group.

## Restrict all system-provided model services to a team

To restrict all current and future model services in `system.ai` to an AI platform team, manage privileges on the `system.ai` schema itself in Catalog Explorer. On the schema's **Permissions** tab:

- Remove the **account users** group's `USE SCHEMA` and `EXECUTE` privileges on `system.ai`.
- Grant `USE SCHEMA` and `EXECUTE` on `system.ai` to the AI platform team only.

Granting a privilege on the schema applies it to all current and future model services in that schema.

## Offer different model services to different teams

To give a wider user base and a smaller group of power users different models and quotas, create a separate model service for each group, then grant `EXECUTE` accordingly. Create the model services in the Unity Gateway UI or Catalog Explorer. See [create model services](<model_services/_index.md>).

After you create the model services, grant `EXECUTE` to each group from each model service's **Permissions** tab in Catalog Explorer:

- Grant `EXECUTE` on the standard model service to the **account users** group.
- Grant `EXECUTE` on the power-user model service to the power users group only.

You can configure different rate limits on each model service to manage capacity and cost. See [Apply rate limits to model and MCP services](<rate_limits.md>).

## Govern the content of model service interactions

Important

Service policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Unity Gateway is generally available, but its beta capabilities are enabled separately. An account admin must turn on the **Unity Gateway** beta features from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

Unity Catalog privileges control whether a principal can query a model service. To govern how each interaction proceeds (for example, to block a response that contains unsafe content or PII), attach a service policy to the model service. Service policies are how you implement guardrails on a model service: built-in guardrails cover common risks such as PII, prompt injection, and unsafe content, custom policies enforce rules specific to your organization, and external service policies enforce a third-party guardrail vendor's decisions.

Note

`ASK` approval is available only for MCP Services during the input phase. If a custom SQL or Python policy returns `ASK` for a Model Service, Azure Databricks blocks the request or response because Model Services cannot ask the user for approval.

To learn about service policies and attach one, see:

- [Service policies for AI securables](<../27_Unity_Catalog/service_policies/_index.md>): Concepts, built-in guardrails, and evaluation model.
- [Create and attach a service policy](<../27_Unity_Catalog/create_service_policy/_index.md>): Write a policy function and attach it to a service.
- [Enforce a partner guardrail with an external service policy](<../27_Unity_Catalog/external_policies/_index.md>): Enforce a third-party guardrail vendor's decisions on a service.
- [Tutorial: Add service policy guardrails to a model service](<moderate_tutorial/_index.md>): A hands-on tutorial that applies guardrails and custom policies to a model service.

## Next steps

- [Model services](<model_services/_index.md>)
- [Create and manage model services](<model_services/_index.md>)
- [Query model services](<query_model_services.md>)
- [Integrate with coding agents](<coding_agent_quickstart.md>)
