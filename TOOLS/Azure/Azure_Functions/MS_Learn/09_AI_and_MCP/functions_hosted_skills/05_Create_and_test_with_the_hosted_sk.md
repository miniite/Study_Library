---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/05_Create_and_test_with_the_hosted_sk"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Create and test with the hosted skills canvas

[← Hosted skills project files](<04_Hosted_skills_project_files.md>) · [Trigger hosted skills from events →](<06_Trigger_hosted_skills_from_events.md>) · section 5/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As part of the hosted skills preview, Azure Functions provides an optional hosted skills canvas in GitHub Copilot. The canvas is an [interactive surface](https://docs.github.com/copilot/how-tos/github-copilot-app/working-with-canvas-extensions) where you and GitHub Copilot can create a starter app, choose Timer, HTTP, or Queue event controls, edit the skill instructions, select a compatible model, start the local Functions host, invoke the trigger, and inspect the activity and result.

From the canvas, you can open the generated project in Visual Studio Code or use the built-in **Deploy to Azure** action. The deployment action uses the Azure Developer CLI (`azd`).

The canvas guides and visualizes the development workflow, but it doesn't replace the hosted skills runtime or project format. An app created through the canvas remains a standard Python v2 function app that uses the [hosted skills project files](#hosted-skills-project-files). You can continue to edit, run, and deploy the app outside the canvas.

The canvas quickstart focuses on creating, running, and inspecting one local Timer-triggered hosted skill. For the guided workflow, see [Build and test a hosted skill with the Azure Functions hosted skills canvas](<../functions_hosted_skills_canvas.md>).

## App startup process

When the Functions host loads the app, the [`create_function_app`](https://github.com/Azure/azure-functions-agents-runtime/blob/main/src/azure_functions_agents/app.py#L90) method discovers `.agent.md` files, MCP servers, skills, and custom tools in the project. It validates the configuration, assembles the tools for each hosted skill, and registers the required triggers and endpoints.

When a trigger fires, the runtime builds the hosted skill with its resolved instructions, model, tools, and session history, then executes it.
