---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_hosted_skills/03_Review_the_project"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build an event-driven AI app with Azure Functions hosted skills - Review the project

[← Initialize the project](<02_Initialize_the_project.md>) · [Authorize the connection →](<04_Authorize_the_connection.md>) · section 3/6 of [Quickstart: Build an event-driven AI app with Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create and deploy an event-driven AI app that uses a model deployment, sandboxed execution, and optional MCP tools from a Microsoft 365 Outlook connector with Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you deploy, review the project files that define the app:

| File or folder | Purpose |
| --- | --- |
| `src/main.agent.md` | Defines the chat hosted skill and enables built-in endpoints for the debug chat UI. This hosted skill can use sandboxed Python code execution and doesn't use the Microsoft 365 Outlook managed MCP server. |
| `src/daily_microsoft_blog_summary.agent.md` | Defines the timer-triggered blog summary hosted skill. The YAML front matter declares the timer trigger, and the markdown body contains the hosted skill instructions. |
| `src/agents.config.yaml` | Defines app-wide runtime defaults, including the model deployment and Azure Container Apps dynamic session pool endpoint used by hosted skills in the app. |
| `src/mcp.json` | Lists the remote MCP servers available to the hosted skills. In this template, `src` is the function app project root, and this file includes the managed MCP server endpoint for Microsoft 365 Outlook when email delivery is enabled. |
| `infra/` | Contains the Bicep files used by `azd` to provision the function app, storage, monitoring, Foundry resources, model deployment, session pool, optional Connector Namespace resources, and identity configuration. |
| `src/function_app.py` | Required bootstrap file for the Functions host. You usually don't need to edit this file. |

The timer-triggered hosted skill is defined in `daily_microsoft_blog_summary.agent.md`. The front matter declares the timer schedule, and the markdown instructions tell the task to gather recent Microsoft blog posts, create a digest, and send email when `TO_EMAIL` is configured.

## Deploy to Azure

Use `azd up` to provision Azure resources and deploy the function app.

1. In the Terminal, run this command from the root of the initialized project:

    ```console
    azd up
    ```

1. When prompted, select the Azure subscription and location to use for the resource group.

    The template uses its default Microsoft Foundry model deployment settings unless you customize the Bicep parameters.

After the command finishes, the app is deployed to a new function app in Azure. The deployment output includes links to the created resources.
