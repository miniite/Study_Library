---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/01_Why_dynamic_workflows"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic workflows in Azure Functions hosted skills - Why dynamic workflows

[← overview](<_index.md>) · [How dynamic workflows relate to programmatic tool calling →](<02_How_dynamic_workflows_relate_to_pr.md>) · section 1/5 of [Dynamic workflows in Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how dynamic workflows let Azure Functions hosted skills run durable multistep tool plans with fan-out, waits, progress tracking, and completion summaries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are four basic limitations to hosted skills calling tools directly in the model loop:

+ **Token cost.** Every intermediate tool result is added to the model's context. A multistep plan can spend tokens on raw data that the model only needs to summarize.
+ **Latency.** Each direct tool call is another model round trip. Long or branchy work runs serially through the model loop instead of running independent work in parallel.
+ **Durability.** Inline work can be lost if the worker restarts, and there's no first-class way to sleep on a timer or wait for a long-running external signal.
+ **Observability.** Operators can't easily list, inspect, or cancel in-flight work without going through the chat session.

Dynamic workflows address these limitations by moving plan execution into a durable orchestration. The hosted skill starts the workflow, receives a workflow ID, and can end its turn. The orchestrator runs workflow-safe tools and durable timers. The chat UI and operations surfaces can track the workflow independently, and the hosted skill picks back up when the workflow completes.
