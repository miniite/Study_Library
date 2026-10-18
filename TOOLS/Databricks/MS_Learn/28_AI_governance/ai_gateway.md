---
id: "TOOLS/Databricks/MS_Learn/28_AI_governance/ai_gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/28_AI_governance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI governance with Unity Gateway

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern enterprise AI with Unity Gateway: control access, implement guardrails with service policies, manage traffic, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway is the Azure Databricks governance solution for enterprise AI. Built on Unity Catalog, it extends governance beyond your data and AI assets to the runtime interactions between models, agents, MCP servers, and tools. Control which AI services teams can use, route and manage AI traffic, set guardrails with [service policies](<../27_Unity_Catalog/service_policies/_index.md>), and monitor usage from one control plane.

Azure Databricks serves large language models (LLMs) natively through [Foundation Model APIs](<../12_Unity_Gateway/foundation_model_apis.md>), so you get pay-per-token access to models such as GPT, Claude, and Gemini with no infrastructure to run. You can also connect external model providers and route to their APIs through the same access control and traffic management.

## Get started

Set up and apply AI governance across your AI assets, traffic, and service behavior.

| Topic | Description |
| --- | --- |
| [Tutorial: Control a coding agent's model access with Unity Gateway](<../12_Unity_Gateway/govern_coding_agent_models.md>) | Route an external coding agent through governed model services, then control who can access models and cap the agent's consumption and spend. |
| [Tutorial: Control a coding agent's GitHub MCP access](<../12_Unity_Gateway/govern_coding_agent_tutorial.md>) | Restrict a coding agent's access to GitHub MCP tools using Unity Catalog permissions and a built-in service policy. |
| [Govern models and MCPs with GRANT policies](<../12_Unity_Gateway/govern_access_to_models_with_grant_policies/_index.md>) | Govern access to models, model services, model provider services, and MCP services in `system.ai` with system-provided or custom governed tags. |
| [Tutorial: Add service policy guardrails to a model service](<../12_Unity_Gateway/moderate_tutorial/_index.md>) | Implement guardrails on a model service using built-in and custom service policies. |
| [Tutorial: Track foundation model spend by user, team, or project](<../12_Unity_Gateway/track_cost_tutorial/_index.md>) | Identify LLM spend drivers by attributing cost to users, teams, or projects with service tags and request tags. |

## Control access to AI services

Register AI assets as Unity Catalog securable objects, then grant and revoke access with the same privileges you use for tables and volumes. Agents are governed through these same securables: an agent is registered as a Unity Catalog model, and the tools it calls are governed as MCP services, functions, and connections.

| Topic | Description |
| --- | --- |
| [Model services](<../12_Unity_Gateway/model_services/_index.md>) | Query foundation models served natively in `system.ai` with no setup, and govern access through Unity Catalog privileges. |
| [External model providers](<../12_Unity_Gateway/model_provider_services.md>) | Connect providers such as OpenAI and Anthropic with bring your own key (BYOK), and govern them through one control point. |
| [Models](<../15_Machine_learning/manage_model_lifecycle/_index.md>) | Govern registered models, including Azure Databricks-served foundation models, with Unity Catalog privileges. |
| [Foundation model permissions](<../12_Unity_Gateway/model_uc_permissions.md>) | Restrict which Azure Databricks-served foundation models your organization can access, account-wide or per group. |
| [MCP tools](<../12_Unity_Gateway/mcp_tools.md>) | Govern MCP servers registered as Unity Catalog securables, with tool filtering and service policies. |
| [Custom tools](<../13_Develop_agents/create_custom_tool/_index.md>) | Govern the Unity Catalog functions that agents use as tools, with the same privileges you use for data. |
| [HTTP connections](<../06_Data_guides/http/_index.md>) | Govern the Unity Catalog connections used to reach external APIs and MCP servers. |
| [Create custom model services](<../12_Unity_Gateway/model_services/_index.md>) | Optional: Add your own governed endpoints when you need models beyond the ready-to-use `system.ai` defaults. |

## Route and manage AI traffic

Unity Gateway routes requests to your model and MCP services from a central control plane, so you can manage capacity, availability, and spend across providers.

| Topic | Description |
| --- | --- |
| [Apply rate limits](<../12_Unity_Gateway/rate_limits.md>) | Enforce consumption limits on model services and MCP services to manage capacity and cost. |
| [Configure traffic splitting and fallbacks](<../12_Unity_Gateway/configure_traffic_splitting.md>) | Distribute requests across multiple model destinations and add failover to increase availability. |
| [Route coding tasks with Smart Routing](<../12_Unity_Gateway/coding_agent_model_selection.md#smart-routing>) | Automatically select the best model and harness for each coding task to control AI spend without sacrificing quality. |
| [Manage budgets](<../12_Unity_Gateway/budgets.md>) | Monitor spend and set per-user thresholds and hard caps. |

## Set guardrails and access policies

Service policies are the mechanisms you use to implement guardrails for AI services. They control how each request and response proceeds, based on its content and on who is making the call.

| Topic | Description |
| --- | --- |
| [Service policies for AI securables](<../27_Unity_Catalog/service_policies/_index.md>) | How service policies govern the content of requests and responses to AI services, using built-in, custom, and external policies. |
| [Create and attach a service policy](<../27_Unity_Catalog/create_service_policy/_index.md>) | How to write a service policy function and attach it to an MCP service or model service. |
| [Enforce a partner guardrail with an external service policy](<../27_Unity_Catalog/external_policies/_index.md>) | How to enforce a third-party guardrail vendor's decisions on model and MCP services with an external service policy. |

## Monitor usage, cost, and risk

Track activity, spend, and outcomes across all Unity Gateway services.

| Topic | Description |
| --- | --- |
| [Observability overview](<../12_Unity_Gateway/observability.md>) | Choose the right tool to monitor AI usage, cost, performance, and activity across services. |
| [Monitor usage](<../12_Unity_Gateway/usage_tracking/_index.md>) | Track requests, token usage, and latency across Unity Gateway using system tables. |
| [Analyze cost](<../12_Unity_Gateway/cost_observability/_index.md>) | Attribute Azure Databricks cost to services, target models, principals, and tags. |
| [Audit requests and responses](<../12_Unity_Gateway/inference_tables.md>) | Log requests and responses to Unity Catalog Delta tables for monitoring and debugging. |
