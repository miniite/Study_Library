---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_python/10_Getting_started_Building_your_func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer reference guide for Python apps - Getting started + Building your function app - Agent bindings

[← Getting started + Building your function app - SDK type bindings](<09_Getting_started_Building_your_func.md>) · [Getting started + Building your function app - Environment variables →](<11_Getting_started_Building_your_func.md>) · section 10/16 of [Azure Functions developer reference guide for Python apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/16)** - Understand how to develop, validate, and deploy your Python code projects to Azure Functions using the Python library for Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

Agent bindings let you inject an Agent object into a function while retaining standard Azure Functions triggers, bindings, and application logic. You can use Agent bindings to combine deterministic code with agentic reasoning, including in Durable Functions orchestrations. For more information, see [Agent bindings for Python function apps](<../../09_AI_and_MCP/functions_agent_bindings/_index.md>).
