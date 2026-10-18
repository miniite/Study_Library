---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/07_AI_tools_and_frameworks_for_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - AI tools and frameworks for Azure Functions

[← Agentic workflows](<06_Agentic_workflows.md>) · [overview ↑](<_index.md>) · section 7/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Functions, you can build apps in your preferred language and use your favorite libraries. Because of this flexibility, you can use a wide range of AI libraries and frameworks in your AI-enabled function apps.

These Microsoft AI platforms and frameworks support different application architectures:

| Platform or framework | Best fit | How it works with Azure Functions |
| --- | --- | --- |
| [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview) | Code-first agent logic and workflows that run in your application | Run the framework SDKs in your function code. |
| [Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) | Managed agents that use Functions-hosted tools | Create and manage agents as a hosted service. Foundry agents can call tools hosted by Functions through MCP, queues, or OpenAPI. |
| [Microsoft Foundry SDKs](https://learn.microsoft.com/en-us/azure/foundry/) | Direct model and service calls that don't require a managed agent | Call Foundry models and services directly from your function code. |

In Functions, your apps can also reference third-party libraries and frameworks, so you can use all of your favorite AI tools and libraries in your AI-enabled functions.

## Related articles

+ [Azure Functions scenarios](<../functions_scenarios/_index.md>)
+ [Use connectors in Azure Functions](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>)

[MCP binding extension]: functions-bindings-mcp.md
