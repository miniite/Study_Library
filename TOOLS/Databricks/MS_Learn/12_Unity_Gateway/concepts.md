---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Gateway concepts

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect applications and agents to AI models and tools with Unity Gateway. Manage access, routing, usage, and cost in one place.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/concepts](https://learn.microsoft.com/en-us/azure/databricks/unity-gateway/concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Gateway brings registration, discovery, and access to AI models and tools into one place. Control who can use them, monitor usage, and manage cost across applications and agents.

Unity Gateway uses these concepts to manage models, model providers, tools, skills, and guardrails implemented with [service policies](<../27_Unity_Catalog/service_policies/_index.md>):

| Concept | What it does | Example |
| --- | --- | --- |
| Model | An LLM or embedding model. A registered model needs a model service to serve requests. | `gpt-astra-6`. |
| Model service | An endpoint that translates and routes inference requests to one or more models, with [traffic splitting and fallbacks](<configure_traffic_splitting.md>). Supports [real-time requests](<query_model_services.md>), plus [batch inference](<query_model_services.md#ai-query>). | `frontier-model`: GPT Astra 6 on Azure Databricks, with Claude Opus 5 as a fallback. `opus-5`: Opus 5 provided by Azure Databricks, with AWS Bedrock as a fallback. |
| [Model provider](<model_provider_services.md>) | A connection that routes requests to an external model provider using centrally managed credentials. | `anthropic-prod`: A connection to Anthropic. |
| [MCP](<mcp_tools.md>) | An interface for agents to discover and call tools through the Model Context Protocol (MCP). | `support-tools`: Tools for Slack and Jira. |
| [Skill](<uc_skills.md>) | Reusable instructions and files an agent loads to guide its work. | `customer-support`: A support playbook. |
| [Service policy](<../27_Unity_Catalog/service_policies/_index.md>) | Implements guardrails that check requests and responses to AI services, using built-in, custom, or [external](<../27_Unity_Catalog/external_policies/_index.md>) policies. | The built-in [`detect_sensitive_data`](<../27_Unity_Catalog/detect_sensitive_data/_index.md>) policy detects configured types of sensitive data, such as credit card numbers, in model requests and responses. It blocks or redacts matches. |

## How the pieces fit together

Call a model service to reach `gpt-astra-6` on Azure Databricks, with the same model available through `aws-bedrock` as a fallback. You can change models or fallbacks without changing the name your application calls. Attach the built-in Sensitive Data Detection service policy to the model service to check requests and responses for configured sensitive-data categories.

![The codex agent loads the customer-support skill and calls a model service protected by the detect_sensitive_data service policy, which checks model requests and responses. The model service routes to gpt-astra-6 on Databricks or falls back to the same model through the aws-bedrock model provider. The agent also accesses Slack and Jira through MCP.](<../_media/unity_gateway_concepts_9ee7a1_b7414b.png>)

## Call models and tools

Replace `<workspace-url>` and the illustrative names with your own. See the [quickstart](<quickstart.md>) to set `DATABRICKS_TOKEN`.

### Model service

Model services support unified APIs such as [OpenAI-compatible Chat Completions](<query_model_services.md#query-model-services-with-unified-apis>) and provider-native APIs such as [Anthropic Messages](<query_anthropic_messages.md>) for compatible models.

Call `frontier-model` with the unified Chat Completions API. The service chooses the model:

```bash
curl "https://<workspace-url>/ai-gateway/mlflow/v1/chat/completions" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "production.ai.frontier-model",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

See [Query foundation and embedding models](<query_model_services.md>) for SDK examples and other APIs.

### Model provider

Call an external model through `anthropic-prod` using the Anthropic Messages API. The header selects the connection, and Unity Gateway supplies its credentials:

```bash
curl "https://<workspace-url>/ai-gateway/anthropic/v1/messages" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Databricks-Model-Provider-Service: production.ai.anthropic-prod" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

See [Query external model providers (model provider services)](<query_model_provider_services.md>) for supported provider APIs.

### MCP

List the tools available through `support-tools`:

```bash
curl "https://<workspace-url>/ai-gateway/mcp-services/production.ai.support-tools" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```

See [Use MCP tools in a Python agent](<../13_Develop_agents/use_mcp_tools/_index.md>) for tool calls and agent integrations.

## Unity Catalog and access control

Unity Gateway integrates with [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>) to control who [creates services](<model_services/_index.md>), [onboards model providers](<create_model_provider_services/_index.md>), calls them, or shares access. Unity Catalog also governs registered models, skills, and who can [attach service policies](<../27_Unity_Catalog/create_service_policy/_index.md>).

### Unity Catalog securables

Models, model services, model providers, MCPs, and skills are [Unity Catalog securables](<../27_Unity_Catalog/securable_objects/_index.md>): objects you can grant permissions on. Their names follow `catalog.schema.name`, such as `production.ai.frontier-model`. Azure Databricks-provided model services are registered in `system.ai`.

A model provider is registered as a model provider service in Unity Catalog. Service policies attach to services and aren't standalone securables.

In Unity Catalog, a model is an asset at rest: versions, metadata, and artifacts. Registering it doesn't make it callable. For external models, register the model provider connection instead of the model.

### Key permissions

Grant permissions to users, groups, or service principals. For [model services](<govern_model_services.md>), [model providers](<govern_model_provider_services.md>), and [MCPs](<govern_mcp_service/_index.md>), the main permissions separate use from administration:

| Privilege | What it allows |
| --- | --- |
| `EXECUTE` | Call a model service, a model provider, or an MCP. |
| `CREATE SERVICE` | Create services and onboard model providers in a schema. |
| `READ METADATA` | Inspect configuration. |
| `MANAGE` | Change configuration and grant access to others. |

Callers also need `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema. Service policies constrain authorized calls. They don't grant access. See each concept's page for its full permission requirements.

## Get started

Start with a ready-to-use model service from `system.ai`, or connect your coding agent:

| Topic | Description |
| --- | --- |
| [Send your first request](<quickstart.md>) | Query a model and see its usage in the gateway. |
| [Connect a coding agent](<coding_agent_quickstart.md>) | Use your preferred coding agent with models provided by Azure Databricks. |
| [Monitor usage](<observability.md>) | Inspect model and tool activity, performance, and cost. |
| [Set up governance](<../27_Unity_Catalog/ai_governance.md>) | Configure access and policies for your organization's AI usage. |
