---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent in a Python function

**Learn page, split into 3 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework)

<!-- explainer:start -->
> **From Microsoft Learn** - Add Microsoft Agent Framework reasoning to an HTTP-triggered Python function while retaining deterministic application logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you add Microsoft Agent Framework reasoning to an HTTP-triggered Python function. The function prepares order data in code before a Microsoft Agent Framework `Agent` assesses the order. You then run and debug the function app locally.

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

This quickstart focuses on direct, non-Durable agent invocation. For an explanation of agent bindings and Durable Functions support, see [Agent bindings for Python function apps](<../functions_agent_bindings/_index.md>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Add the function and agent binding](<02_Add_the_function_and_agent_binding.md>)
3. [Run locally](<03_Run_locally.md>)
