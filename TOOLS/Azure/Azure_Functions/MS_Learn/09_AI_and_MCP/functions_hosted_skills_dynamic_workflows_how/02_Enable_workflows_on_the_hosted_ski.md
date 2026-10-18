---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/02_Enable_workflows_on_the_hosted_ski"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and run dynamic workflows with Azure Functions hosted skills - Enable workflows on the hosted skill

[← Prerequisites](<01_Prerequisites.md>) · [Create workflow-safe tools →](<03_Create_workflow_safe_tools.md>) · section 2/5 of [Create and run dynamic workflows with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Enable dynamic workflows for Azure Functions hosted skills, create workflow-safe tools, run a workflow locally, and use the Durable Task Scheduler emulator.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add `workflows.enabled: true` to the front matter of the `.agent.md` file where you want to use dynamic workflows. The following example shows a hosted skill with workflows enabled:

```markdown
---
name: Incident Triage Assistant
description: Investigates incidents by gathering evidence from multiple sources in parallel, correlating findings, and producing a written report.
builtin_endpoints: true
workflows:
  enabled: true
---

You are an incident-triage assistant. When a user describes a production incident, gather evidence from logs, metrics, and deployment history. When the work involves multiple evidence sources or a settling delay, run it as a workflow and summarize the final result for the user.
```

When you set `workflows.enabled` to `true`, the runtime adds the workflow-management tools described in the [dynamic workflows overview](<../functions_hosted_skills_dynamic_workflows/04_How_a_workflow_runs.md#workflow-management-tools>).
