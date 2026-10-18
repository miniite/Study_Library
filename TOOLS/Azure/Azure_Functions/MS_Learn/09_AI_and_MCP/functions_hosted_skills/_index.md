---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills)

<!-- explainer:start -->
> **From Microsoft Learn** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions hosted skills let you add AI reasoning to your function apps. In an `.agent.md` file, you provide natural-language instructions, a trigger configuration, and optional tool bindings. When an event fires, the runtime calls a model, runs any tools the model requests, and returns a result. You deploy the app like any other function app.

To get started, choose the experience that matches your goal:

+ To create and test a hosted skill locally by using an interactive canvas in
  GitHub Copilot, see [Build and test a hosted skill with the Azure Functions
  hosted skills canvas](<../functions_hosted_skills_canvas.md>).
+ To provision Azure resources and deploy a complete hosted skills app by
  using the Azure Developer CLI (`azd`), see [Build an event-driven AI app with
  Azure Functions hosted skills](<../../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>).

For the most up-to-date and comprehensive runtime documentation, see [Azure Functions Agents Runtime](https://azure.github.io/azure-functions-agents-runtime/).

> **Important**
> Azure Functions hosted skills is currently in preview. Features, configuration names, and supported connectors can change before general availability.

A *hosted skill* is a single unit of AI-powered work defined in an `.agent.md` file. Each hosted skill maps to one Azure Function. A *skill* on its own refers to reusable Markdown guidance stored in a `SKILL.md` file that hosted skills can load on demand.

## Sections (read in order)

1. [When to use hosted skills](<01_When_to_use_hosted_skills.md>)
2. [Why use Functions for your AI apps?](<02_Why_use_Functions_for_your_AI_apps.md>)
3. [Works with other Microsoft AI platforms](<03_Works_with_other_Microsoft_AI_plat.md>)
4. [Hosted skills project files](<04_Hosted_skills_project_files.md>)
5. [Create and test with the hosted skills canvas](<05_Create_and_test_with_the_hosted_sk.md>)
6. [Trigger hosted skills from events](<06_Trigger_hosted_skills_from_events.md>)
7. [Supported AI tools](<07_Supported_AI_tools.md>)
