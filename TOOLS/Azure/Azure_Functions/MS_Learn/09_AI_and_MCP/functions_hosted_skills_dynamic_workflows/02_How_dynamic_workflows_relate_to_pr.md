---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/02_How_dynamic_workflows_relate_to_pr"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic workflows in Azure Functions hosted skills - How dynamic workflows relate to programmatic tool calling

[← Why dynamic workflows](<01_Why_dynamic_workflows.md>) · [When to use dynamic workflows →](<03_When_to_use_dynamic_workflows.md>) · section 2/5 of [Dynamic workflows in Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how dynamic workflows let Azure Functions hosted skills run durable multistep tool plans with fan-out, waits, progress tracking, and completion summaries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dynamic workflows are similar in shape to Anthropic's [programmatic tool calling pattern](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling). In that pattern, the model creates a structured tool plan and the runtime executes it outside the normal tool-by-tool chat loop. This approach can reduce token use and latency because intermediate results stay outside the model context, and one model-authored plan can represent multiple tool calls.

Dynamic workflows apply that pattern to Azure Functions and add a durability and operations layer:

| Capability | Programmatic tool calling pattern | Dynamic workflows |
| --- | --- | --- |
| Plan-shaped tool calls | Yes | Yes |
| Lower token use and latency for multi-tool work | Yes | Yes |
| Durable execution across worker restarts | No | Yes, by using Durable Functions |
| Durable waits and timers | No | Yes |
| Outside-the-loop list, inspect, cancel, and terminate | No | Yes |
| Operator visibility in Durable Task Scheduler | No | Yes, when configured |
