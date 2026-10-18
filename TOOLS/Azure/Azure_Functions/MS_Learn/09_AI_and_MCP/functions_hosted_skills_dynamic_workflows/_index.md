---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic workflows in Azure Functions hosted skills

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how dynamic workflows let Azure Functions hosted skills run durable multistep tool plans with fan-out, waits, progress tracking, and completion summaries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dynamic workflows are a feature of [Azure Functions hosted skills](<../functions_hosted_skills/_index.md>). They let a hosted skill start a durable, multistep workflow of tool calls and waits without you writing Durable Functions orchestration code.

For the most up-to-date and comprehensive runtime documentation, see [Dynamic workflows in Azure Functions Agents Runtime](https://azure.github.io/azure-functions-agents-runtime/workflows/).

> **Important**
> Azure Functions hosted skills is currently in preview. Features, configuration names, and supported connectors can change before general availability.

Instead of calling tools one at a time through the conversation loop, dynamic workflows let the AI model generate a structured plan of tool calls. The runtime executes the plan as a Durable Functions orchestration that can fan out, wait, survive restarts, and remain observable while only the final result enters the hosted skill's context.

## Sections (read in order)

1. [Why dynamic workflows](<01_Why_dynamic_workflows.md>)
2. [How dynamic workflows relate to programmatic tool calling](<02_How_dynamic_workflows_relate_to_pr.md>)
3. [When to use dynamic workflows](<03_When_to_use_dynamic_workflows.md>)
4. [How a workflow runs](<04_How_a_workflow_runs.md>)
5. [Workflow subagents](<05_Workflow_subagents.md>)
