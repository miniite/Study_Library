---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/03_Works_with_other_Microsoft_AI_plat"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Works with other Microsoft AI platforms

[← Why use Functions for your AI apps?](<02_Why_use_Functions_for_your_AI_apps.md>) · [Hosted skills project files →](<04_Hosted_skills_project_files.md>) · section 3/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions hosted skills are complementary to other Microsoft AI offerings and can be used alongside them. Their sweet spot is building cloud-hosted, event-driven intelligent capabilities on Azure Functions through an approachable programming model. Hosted skills can expose capabilities through HTTP or MCP for use by other applications, agents, and agent harnesses.

Choose the Azure capability that best fits your scenario:

| Scenario | Option |
| --- | --- |
| Expose deterministic functions as tools for another AI client | [Azure Functions MCP extension](<../../01_Overview_and_Resources/functions_create_ai_enabled_apps/_index.md>) |
| Long-running, multi-step orchestration with human-in-the-loop approvals | [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-overview) |
| Create and manage AI agents without custom hosting | [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/overview) or [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) |

## Project definition

An Azure Functions hosted skills app is a standard Python v2 function app project deployed along with [hosted skills project files](#hosted-skills-project-files). The following project files are always required for Python function apps:

| File | Purpose |
| --- | --- |
| `function_app.py` | Imports `create_function_app()` and returns the configured Azure Functions app. |
| `host.json` | Configures the Azure Functions host. |
| `requirements.txt` | Includes the hosted skills runtime package and any app-specific Python dependencies. |

For more information, see the [Azure Functions developer reference guide for Python apps](<../../04_Languages_and_Development/functions_reference_python/_index.md>).
