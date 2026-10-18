---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/03_When_to_use_dynamic_workflows"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic workflows in Azure Functions hosted skills - When to use dynamic workflows

[← How dynamic workflows relate to programmatic tool calling](<02_How_dynamic_workflows_relate_to_pr.md>) · [How a workflow runs →](<04_How_a_workflow_runs.md>) · section 3/5 of [Dynamic workflows in Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how dynamic workflows let Azure Functions hosted skills run durable multistep tool plans with fan-out, waits, progress tracking, and completion summaries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use dynamic workflows when a hosted skill needs to run work that's larger than a single chat turn or direct tool call. Good fits include:

+ Fan-out/fan-in patterns that gather evidence from several independent sources in parallel, such as logs, metrics, and deployment history.
+ Running isolated specialist hosted skills in parallel and combining their responses.
+ Running a multistep plan where later steps depend on earlier tool results.
+ Waiting for a durable timer without keeping a worker busy.
+ Keeping large intermediate results out of the hosted skill's conversation context until a final result or summary is available.
+ Tracking and controlling long-running work from outside the model loop.

>**Tip**
>If the work can finish in a single tool call or needs an immediate user response at every step, use direct tool calling instead of a dynamic workflow.
