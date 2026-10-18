---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/05_Choose_queue_based_Azure_Functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Choose queue-based Azure Functions tools for Microsoft Foundry Agent Service

[← Choose how to expose an MCP endpoint](<04_Choose_how_to_expose_an_MCP_endpoi.md>) · [Agentic workflows →](<06_Agentic_workflows.md>) · section 5/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft Foundry Agent Service also provides an Azure Functions-specific tool for asynchronous function calling. The agent places a request in an Azure Queue Storage input queue. A queue-triggered function processes the request and returns the result through an output queue.

Use this Foundry-specific integration for background operations that don't require an immediate response and benefit from reliable message delivery and retries. For synchronous interactions or tools that you want to reuse with other AI clients, use an MCP server instead.

Queue-based Azure Functions tools require a Foundry agent with the standard setup. To review supported SDKs and build a tool, see [Use Azure Functions with Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/azure-functions).
