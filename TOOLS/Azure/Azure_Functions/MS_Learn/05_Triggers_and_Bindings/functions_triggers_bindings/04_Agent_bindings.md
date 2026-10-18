---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_triggers_bindings/04_Agent_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions triggers and bindings - Agent bindings

[← SDK types](<03_SDK_types.md>) · [Code examples for bindings →](<05_Code_examples_for_bindings.md>) · section 4/6 of [Azure Functions triggers and bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to use triggers and bindings to connect your Azure function to online events and cloud-based services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> Agent bindings for Python function apps are currently in preview. Features, package names, and configuration can change before general availability.

Agent bindings let you inject an `Agent` object into a Python function while retaining standard Azure Functions triggers, bindings, and application logic. Use agent bindings when part of a function workflow benefits from agentic reasoning but your function code must remain in control of execution.

Agent bindings also support Durable Functions orchestrations. The replay-safe `context.call_agent()` API runs agent operations in an activity so that orchestration replay remains deterministic.

Agent bindings are available for the Python v2 programming model. For more information, see [Agent bindings for Python function apps](<../../09_AI_and_MCP/functions_agent_bindings/_index.md>).
