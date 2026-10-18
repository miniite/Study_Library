---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings_agent_framework_dura"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a Microsoft Agent Framework agent binding in a Durable orchestration

**Learn page, split into 4 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable)

<!-- explainer:start -->
> **From Microsoft Learn** - Add Microsoft Agent Framework reasoning to a replay-safe Durable Functions orchestration while retaining deterministic workflow logic.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework-durable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you combine deterministic Durable Functions orchestration with Microsoft Agent Framework reasoning. An HTTP-triggered function starts an orchestration, an activity prepares order data, and the orchestrator calls an agent to assess fulfillment risk. You then run the app locally and poll the orchestration for its result.

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Add the Durable Functions and agent call](<02_Add_the_Durable_Functions_and_agen.md>)
3. [Start the orchestration](<03_Start_the_orchestration.md>)
4. [Troubleshooting](<04_Troubleshooting.md>)
