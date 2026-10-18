---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_create_ai_enabled_apps/06_Agentic_workflows"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use AI tools and models in Azure Functions - Agentic workflows

[← Choose queue-based Azure Functions tools for Microsoft Foundry Agent Service](<05_Choose_queue_based_Azure_Functions.md>) · [AI tools and frameworks for Azure Functions →](<07_AI_tools_and_frameworks_for_Azure.md>) · section 6/7 of [Use AI tools and models in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Compare Azure Functions options for hosted skills, Model Context Protocol (MCP) tools, agentic workflows, Microsoft Foundry agents, and AI frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-ai-enabled-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task) when your application code defines a reliable sequence of agent calls, model calls, approvals, and other work. Durable Functions preserves orchestration state across waits and restarts and supports common patterns such as function chaining, fan-out/fan-in, and human interaction.

If you use Azure Functions hosted skills, [dynamic workflows](<../../09_AI_and_MCP/functions_hosted_skills_dynamic_workflows/_index.md>) provide a preview option in which a model creates a structured plan of tool calls, subagent tasks, and waits. The hosted-skills runtime executes that plan as a Durable Functions orchestration. Use direct tool calling when work can finish in one interaction, and use a dynamic workflow when work must run beyond a single turn, fan out, wait, or survive restarts.

| Option | Who defines the workflow | Best fit | Key considerations |
| --- | --- | --- | --- |
| Direct Durable Functions orchestration | Application code | Predictable workflows with explicit control flow, retries, waits, and approvals | Use the Durable Functions programming model for your language. |
| Hosted-skills dynamic workflow | AI model | Adaptive workflows that plan tool calls, subagent tasks, waits, and fan-out at runtime | Preview; requires Azure Functions hosted skills. |

For implementation guidance, see [Application patterns](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/durable-task-sequence) and [Create and run dynamic workflows](<../../09_AI_and_MCP/functions_hosted_skills_dynamic_workflows_how/_index.md>).
