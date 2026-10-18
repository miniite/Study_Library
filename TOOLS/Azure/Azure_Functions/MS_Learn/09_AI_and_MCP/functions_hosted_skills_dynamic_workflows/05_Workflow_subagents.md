---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/05_Workflow_subagents"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic workflows in Azure Functions hosted skills - Workflow subagents

[← How a workflow runs](<04_How_a_workflow_runs.md>) · [overview ↑](<_index.md>) · section 5/5 of [Dynamic workflows in Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how dynamic workflows let Azure Functions hosted skills run durable multistep tool plans with fan-out, waits, progress tracking, and completion summaries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-dynamic-workflows); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A workflow-enabled hosted skill can grant access to specialist hosted skills in its `workflows.subagents` configuration. Each specialist is another `.agent.md` file in the same hosted skills app.

The following front matter lets the coordinator use two specialists:

```markdown
---
name: PR Status Portfolio Coordinator
description: Reviews pull requests and produces an actionable report.
workflows:
  enabled: true
  subagents:
    - agent: pr_status_analyst
      when: Review one pull request and summarize its current status
    - agent: actionable_report_writer
      when: Combine pull-request summaries into an actionable portfolio report
---
```

The `agent` value is the specialist's file-name slug. For example, `pr_status_analyst` refers to `pr_status_analyst.agent.md`. The optional `when` value helps the model decide when to use the specialist. The runtime validates each specialist against this explicit grant before scheduling the workflow.

The model can generate a `sub_agent` workflow task with `id`, `agent`, and a self-contained `task`. A subagent task can also use `depends_on`, `when`, and `for_each`.

```json
{
  "id": "analyze_pr",
  "type": "sub_agent",
  "agent": "pr_status_analyst",
  "task": "Review the supplied pull request and summarize its current status."
}
```

Each subagent invocation is stateless and isolated:

+ The specialist uses its own model, instructions, tools, MCP servers, skills, and timeout.
+ The specialist doesn't receive the coordinator's conversation history, sandbox, workflow-management tools, or chat-time delegation tools.
+ A specialist failure or timeout fails the parent workflow.
+ Specialist tools should tolerate re-execution because a worker failure can cause a subagent to run more than once.

For an end-to-end example that runs parallel PR analyst tasks and combines their summaries into a report, see the [workflow subagents sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-subagents-preview).

## Storage backend

Dynamic workflows use Durable Functions internally and support the same storage backends. By default, workflows use the Azure Storage account that your function app already has. For production workloads, you can switch to [Durable Task Scheduler (DTS)](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/develop-with-durable-task-scheduler), which provides a dashboard with per-instance task state, retry history, and controls for in-flight work. [The how-to guide](<../functions_hosted_skills_dynamic_workflows_how/_index.md>) covers both options.

## Considerations

Keep these current limitations in mind when you use dynamic workflows:

+ Workflow-safe tool handlers must be synchronous and return JSON-serializable values.
+ The AI model generates the workflow plan at run time. You can't define static workflow templates in YAML or Markdown.
+ You can't configure per-task retry and timeout policies.
+ Large-output handling and MCP Tasks integration aren't available.

## Next steps

Configure workflow-safe tools and run your workflow locally:

> [!div class="nextstepaction"]
> [Create and run dynamic workflows](<../functions_hosted_skills_dynamic_workflows_how/_index.md>)

## Related content

+ [Dynamic workflows in Azure Functions Agents Runtime](https://azure.github.io/azure-functions-agents-runtime/workflows/)
+ [Azure Functions hosted skills](<../functions_hosted_skills/_index.md>)
+ [Build an event-driven AI app with Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [Workflow incident triage sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-incident-triage)
+ [Workflow subagents sample](https://github.com/Azure/azure-functions-agents-runtime/tree/main/samples/workflow-subagents-preview)
+ [Durable Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)
