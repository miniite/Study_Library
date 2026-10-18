---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/07_Supported_AI_tools"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Supported AI tools

[← Trigger hosted skills from events](<06_Trigger_hosted_skills_from_events.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions hosted skills support several types of tools. Start with configured capabilities, and use custom Python tools for app-specific logic that doesn't fit those options.

### Remote MCP servers

Define remote HTTP or streamable HTTP MCP servers in `mcp.json`. The runtime discovers these servers and makes their tools available to all hosted skills. Use remote MCP servers when hosted skills need to call tools hosted by another service or compose capabilities across app boundaries.

### Azure connectors

Connectors let hosted skills work with external services without custom API client code. A [Connector Namespace](https://learn.microsoft.com/en-us/azure/azure-functions/../connector-namespace/connector-namespace-overview) hosts connections, triggers, and MCP servers for services such as Microsoft 365 Outlook, Teams, Salesforce, SAP, or SQL. Use connector triggers to start hosted skills from external events, and connector MCP tools to call service actions from hosted skill instructions.

### Skills

Store reusable prompt assets under the `skills/` folder. Each skill folder contains a `SKILL.md` file with a name, description, and markdown instructions. The runtime automatically discovers skills and makes them available to hosted skills. Skills help keep base instructions small while making domain-specific guidance available when needed.

### Sandboxed execution

The runtime can use Azure Container Apps dynamic sessions to give hosted skills an `execute_python` tool. This tool runs Python in an isolated session pool, which is useful for code execution and data analysis. Configure the session pool endpoint in `agents.config.yaml`.

### Custom Python tools

Use custom Python tools for app-specific capabilities. Add `.py` files to the `tools/` folder and decorate functions with `@tool` from the runtime package. The runtime automatically discovers and registers these tools.

For configuration details, field tables, and code examples for each tool type, see [Azure Functions hosted skills reference](<../functions_hosted_skills_reference/04_MCP_server_configuration_mcp_json.md#mcp-server-configuration-mcpjson>).

### Dynamic workflows

Dynamic workflows let supported AI tasks start durable, multistep plans made of workflow-safe tool calls, subagent tasks, and waits. They extend the programmatic tool calling pattern with Durable Functions so a task can fan out work, run isolated specialists, wait on durable timers, survive worker restarts, and keep large intermediate results out of the conversation until a final summary is ready.

In the current experimental v1 surface, enable workflows in an independently runnable `.agent.md` file. Workflow tasks can call Python functions that you explicitly decorate with `@workflow_tool` or specialist tasks that you grant through `workflows.subagents`. For more information, see [Dynamic workflows in Azure Functions hosted skills](<../functions_hosted_skills_dynamic_workflows/_index.md>).

## Sessions and state

Multi-turn interactions need session history. In Azure, the runtime stores session history in Blob Storage through the function app's `AzureWebJobsStorage` account. For local development, the runtime falls back to file-based session history. Sandboxed execution is also session-aware and uses isolated sessions for unrelated runs.

## Observability

Starting with `azure-functions-agents-runtime` version `0.1.0b6`, the runtime includes an observability feature set that's still in active development and subject to change.

For the latest configuration details, telemetry fields, and usage guidance, use the runtime repository documentation:

+ [Observability in azure-functions-agents-runtime](https://github.com/Azure/azure-functions-agents-runtime/blob/main/docs/observability.md)

## Related content

+ [Azure Functions Agents Runtime documentation](https://azure.github.io/azure-functions-agents-runtime/)
+ [Azure Functions hosted skills reference](<../functions_hosted_skills_reference/_index.md>)
+ [Build and test a hosted skill with the Azure Functions hosted skills canvas](<../functions_hosted_skills_canvas.md>)
+ [Build an event-driven AI app with Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [Dynamic workflows in Azure Functions hosted skills](<../functions_hosted_skills_dynamic_workflows/_index.md>)
+ [Use AI tools and models in Azure Functions](<../../01_Overview_and_Resources/functions_create_ai_enabled_apps/_index.md>)
+ [Build a custom remote MCP server using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_custom_remote_mcp_server/_index.md>)
+ [Flex Consumption plan hosting](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)
