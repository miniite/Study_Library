---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/03_Tools_and_MCP_servers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Tools and MCP servers

[← Agent bindings for Python](<02_Agent_bindings_for_Python.md>) · [Choose how to expose an MCP endpoint →](<04_Choose_how_to_expose_an_MCP_endpoi.md>) · section 3/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI models and agents use _function calling_ to request external resources known as _tools_. By using function calling, models and agents can dynamically invoke specific functionality based on the context of a conversation or task.

Functions is particularly well-suited for implementing function calling in agentic workflows because it efficiently scales to handle demand and provides [binding extensions](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>) that simplify connecting agents with remote Azure services. When you build or host AI tools in Functions, you also get serverless pricing models and platform security features.

MCP is the industry standard for interacting with remote servers. It provides a standardized way for AI models and agents to communicate with external systems. By using an MCP server, these AI clients can efficiently determine the tools and capabilities of an external system.

Azure Functions currently supports exposing your function code by using these types of tools: 

| Tool type | Description |
| ------ | ----- |
| [Built-in MCP endpoint for hosted skills](#azure-functions-hosted-skills) | Expose hosted skills that apply AI reasoning as tools through a built-in MCP endpoint. |
| [Remote MCP server](#choose-how-to-expose-an-mcp-endpoint) | Create deterministic MCP tools or host SDK-based MCP servers for synchronous tool calls. |
| [Queue-based Azure Functions tool](#choose-queue-based-azure-functions-tools-for-microsoft-foundry-agent-service) | Use the Microsoft Foundry-specific tool for asynchronous function calling through message queues. |
