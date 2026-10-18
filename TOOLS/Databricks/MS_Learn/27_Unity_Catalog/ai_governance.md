---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ai_governance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/ai-governance"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI governance guide

**Learn page** · `get-started` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/ai-governance)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern AI on Azure Databricks: control access and traffic, implement guardrails with service policies, and monitor usage with Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/ai-governance](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/ai-governance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI governance keeps the AI your organization uses safe, compliant, and cost-controlled. On Azure Databricks, Unity Gateway is the control plane for AI. It routes every model and MCP request, enforces rate limits and cost controls, applies [service policies](<service_policies/_index.md>) to implement guardrails, and records usage across any model provider and any coding agent. Unity Catalog governs the assets behind it, such as models, MCP servers, and functions, with the same privileges and policies you use for data. As a result, you don't maintain a separate access model for AI.

This governance applies to external AI, not just Azure Databricks-hosted resources. You govern the following in the same way:

- **External coding agents**, such as Claude Code, Codex, Cursor, and Gemini CLI, by routing them through a Azure Databricks model service.
- **External MCP servers**, registered as Unity Catalog MCP Services.
- **External models** from any provider, such as OpenAI, Anthropic, and Google, accessed through Unity Gateway.

This guide is for workspace and account administrators setting up AI governance for the first time. After you complete it, your teams can use AI productively while Azure Databricks enforces your rules automatically.

For a hands-on start, go to the tutorial: [govern a coding agent's GitHub access](<../12_Unity_Gateway/govern_coding_agent_tutorial.md>) or [moderate a model service's content](<../12_Unity_Gateway/moderate_tutorial/_index.md>).

## How AI governance works on Azure Databricks

Unity Catalog is the foundation for AI governance on Azure Databricks. It governs your AI assets as securables, the same way it governs your data. Unity Gateway is the control plane for the traffic to those assets, and service policies govern the content of each request and response. AI governance spans three dimensions:

- **Asset governance**: Unity Catalog manages every model, MCP server, function, and connection as a securable object, governed with the same privileges and [ABAC GRANT policies](<grant_policies/_index.md>) you use for tables and volumes.
- **Traffic governance**: Unity Gateway routes every model service and MCP service request from a central control plane, and enforces rate limits, budgets, and usage tracking.
- **Behavior governance**: [Service policies](<service_policies/_index.md>) allow or deny individual requests and responses. On MCP Services, they can also require approval for input calls, based on who is calling and what the request contains.

When an agent calls a tool or model, Azure Databricks authenticates the request, authorizes it against Unity Catalog, and routes it through Unity Gateway before it reaches any external system:

![A coding agent authenticates through Databricks Unified Auth and passes the request on the user's behalf to Unity Gateway, which authorizes it against Unity Catalog and routes it to internal MCP tools, such as DBSQL and Genie, and to external MCP servers and LLM providers.](<../_media/ai_governance_overview_e2b5de_9d2e56.png>)

## Prerequisites

- A workspace that is enabled for Unity Catalog. See [Get started with Unity Catalog](<get_started.md>).
- To use service policies (in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)), account administrator access to turn on the **Unity Gateway** beta features from the account console **Previews** page, or an account administrator who can turn it on for you.

## Set up AI governance

Set up governance across your AI assets, traffic, and service behavior, and then confirm that it works. Unity Gateway and Unity Catalog asset governance are generally available. Service policies are in Beta and require enabling the **Unity Gateway** preview, described in the service policies step below.

### Step 1: Govern access to your AI assets in Unity Catalog

Unity Catalog manages AI assets as securable objects, so you grant and revoke access to them with the same privileges and [ABAC GRANT policies](<grant_policies/_index.md>) you use for tables and volumes. Focus on the two primary AI assets:

- **MCP Services**: Govern access to MCP servers registered as Unity Catalog securables, with tool filtering and service policies. See [MCP Services in Unity Catalog](<../12_Unity_Gateway/govern_mcp_service/_index.md>).
- **Models**: Govern access to registered ML models, including Azure Databricks-hosted foundation models. See [Manage model lifecycle](<../15_Machine_learning/manage_model_lifecycle/_index.md>).

Unity Catalog also governs the [functions](<../13_Develop_agents/create_custom_tool/_index.md>) that agents use as tools, with the same privileges. For tool use in agents, MCP Services provide the richest governance, including tool filtering and service policies.

Grant only the privileges each principal needs. Access to an AI asset determines what an agent acting on a user's behalf can reach.

### Step 2: Route and control AI traffic with Unity Gateway

Unity Gateway is the agent control plane. It routes traffic to the model and MCP services your organization uses, enforces cost controls, and records usage from one place, through the same Unity Catalog governance layer:

1. Review how Unity Gateway works and how to get started. See [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>).
2. Create model services for your LLMs, including Azure Databricks-hosted and external-provider models. See [Create a custom model service](<../12_Unity_Gateway/model_services/_index.md>) .
3. Point your coding agent at a Azure Databricks model service, so its traffic is governed and costed through Unity Gateway. See [Get started with coding agents](<../12_Unity_Gateway/coding_agent_quickstart.md>).
4. Set rate limits and spend caps to protect capacity and control cost. See [Apply rate limits to model and MCP services](<../12_Unity_Gateway/rate_limits.md>).
5. Govern access to MCP servers registered as Unity Catalog MCP Services, with grants, tool selection, and service policies. See [Govern an MCP](<../12_Unity_Gateway/govern_mcp_service/_index.md>).

### Step 3: Apply service policies to requests and responses

Important

Service policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Unity Gateway is generally available, but its beta capabilities are enabled separately. An account admin must turn on the **Unity Gateway** beta features from the account console **Previews** page. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).

After you govern your assets and traffic, add controls on the content of individual requests and responses. Service policies implement guardrails for AI services. A service policy is a type of [attribute-based access control (ABAC) policy](<abac.md>) scoped to AI services. Attach a service policy to a Model Service, Model Provider Service, or MCP Service to **allow** or **deny** an interaction based on its content. On an MCP Service, an input policy can also require human approval. For example, block a request that contains PII or deny an out-of-policy tool call.

Azure Databricks has built-in service policies (guardrails) for common risks such as PII, prompt injection, and unsafe content. You can also author a custom one, or enforce a third-party guardrail vendor's decisions with an [external service policy](<external_policies/_index.md>). See [Service policies for AI securables](<service_policies/_index.md>) and [Create and attach a service policy](<create_service_policy/_index.md>).

### Step 4: Monitor usage and cost

Confirm that your governance is working and track activity over time:

- Track model and MCP usage, including who called what and when, in governed [usage tables](<../12_Unity_Gateway/usage_tracking/_index.md>).
- Analyze [cost](<../12_Unity_Gateway/cost_observability/_index.md>) across models, principals, and tags.
- Inspect full request and response payloads in [inference tables](<../12_Unity_Gateway/inference_tables.md>).

## Tutorials

Put these capabilities into practice with a tutorial:

- [Tutorial: Control a coding agent's GitHub MCP access](<../12_Unity_Gateway/govern_coding_agent_tutorial.md>)
- [Tutorial: Add service policy guardrails to a model service](<../12_Unity_Gateway/moderate_tutorial/_index.md>)

## Next steps

- Learn how [service policies](<service_policies/_index.md>) control the content of requests and responses.
- Explore [Unity Gateway](<../28_AI_governance/ai_gateway.md>) for full model service and MCP service governance.
