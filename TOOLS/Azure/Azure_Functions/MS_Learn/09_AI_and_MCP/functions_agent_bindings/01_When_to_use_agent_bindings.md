---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_agent_bindings/01_When_to_use_agent_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent bindings for Python in Azure Functions - When to use agent bindings

[← overview](<_index.md>) · [Why use agent bindings? →](<02_Why_use_agent_bindings.md>) · section 1/8 of [Agent bindings for Python in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Add agentic behaviors to existing Python functions while keeping deterministic application logic in code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use agent bindings when an Azure Function needs agentic reasoning for part of a workflow, but your application must retain control over its trigger, validation, branching, error handling, and response. Common scenarios include:

+ **Assess an HTTP request.** Validate an order with deterministic code, ask an agent to assess fulfillment risk, and use the result to construct the HTTP response.
+ **Enrich or classify events.** Receive a queue message, Event Grid event, or other trigger payload and use an agent to classify, summarize, or enrich the data before your function writes the result.
+ **Add reasoning to a durable workflow.** Call an agent from a Durable Functions orchestrator through the replay-safe `context.call_agent()` API, then use the result in later orchestration steps.

Agent bindings are a good fit when the function's deterministic code should remain the coordinator. The agent performs a bounded reasoning task and returns control to the handler or orchestration.
