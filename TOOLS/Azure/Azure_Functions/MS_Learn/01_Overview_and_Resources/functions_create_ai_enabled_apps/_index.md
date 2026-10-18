---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions provides serverless compute resources that integrate with AI and Azure services to help you build cloud-hosted intelligent applications. This article surveys AI-related scenarios, integrations, and resources that you can use in your function apps.

Use the following table to choose an integration based on how work starts and how other components consume it:

| Option | Best fit | Invocation model | Key considerations |
| --- | --- | --- | --- |
| [Azure Functions hosted skills](#azure-functions-hosted-skills) | Add AI reasoning to event-driven workloads by using declarative instructions and tools. | Functions triggers or optional built-in HTTP and MCP endpoints | Preview |
| [Agent bindings for Python](#agent-bindings-for-python) | Add bounded Agent reasoning to a Python function while retaining code-driven control of validation, branching, errors, and outputs. | A standard Functions trigger invokes Python code, which calls an injected Microsoft Agent Framework `Agent` object | Preview; Python only |
| [Model Context Protocol (MCP) endpoint implementations](#choose-how-to-expose-an-mcp-endpoint) | Expose synchronous, reusable tools to Microsoft Foundry agents and other MCP clients. | Streamable HTTP | Choose among hosted skills, the generally available MCP extension, and preview SDK-based hosting. |
| [Queue-based Azure Functions tools](#choose-queue-based-azure-functions-tools-for-microsoft-foundry-agent-service) | Run asynchronous background tools for Microsoft Foundry agents. | Azure Queue Storage input and output queues | Foundry-specific; requires a Foundry agent with the standard setup. |
| [Agentic workflows](#agentic-workflows) | Coordinate long-running or multistep AI work that must survive restarts and waits. | Durable orchestrations started by application events | Choose direct Durable Functions orchestration or hosted-skills dynamic workflows. |

This article is language-specific, so make sure you choose your programming language at the [top of the page](#top).

## Sections (read in order)

1. [Azure Functions hosted skills](<01_Azure_Functions_hosted_skills.md>)
2. [Agent bindings for Python](<02_Agent_bindings_for_Python.md>)
3. [Tools and MCP servers](<03_Tools_and_MCP_servers.md>)
4. [Choose how to expose an MCP endpoint](<04_Choose_how_to_expose_an_MCP_endpoi.md>)
5. [Choose queue-based Azure Functions tools for Microsoft Foundry Agent Service](<05_Choose_queue_based_Azure_Functions.md>)
6. [Agentic workflows](<06_Agentic_workflows.md>)
7. [AI tools and frameworks for Azure Functions](<07_AI_tools_and_frameworks_for_Azure.md>)
