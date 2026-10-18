---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_canvas"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-canvas"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build and test a hosted skill with the Azure Functions hosted skills canvas

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-canvas)

<!-- explainer:start -->
> **From Microsoft Learn** - Use the Azure Functions hosted skills canvas in GitHub Copilot to create a local hosted skill, run it, inspect the result, and continue development.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-canvas](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-canvas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this quickstart, you use the Azure Functions hosted skills canvas in GitHub Copilot to create a hosted skill that summarizes GitHub repository activity, run it locally, and inspect the result.
The canvas provides visible controls and results while GitHub Copilot helps you complete the workflow.

> **Important**
> Azure Functions hosted skills is currently in preview. Features, configuration names, and supported connectors can change before general availability.

## Prerequisites

+ The standalone [GitHub Copilot app](https://docs.github.com/copilot/get-started/quickstart-copilot-app).
   >**Note**
   >This app is separate from the GitHub Copilot extension for Visual Studio Code. For Copilot Business or Copilot Enterprise, your administrator must enable the GitHub Copilot app policy.
+ [Azure Functions Core Tools version 4](<../04_Languages_and_Development/functions_run_local/_index.md>).
+ Node.js 22 or later. The canvas and Azure Functions Core Tools use Node.js.
+ Azurite.
+ Python 3.13 or later for the generated app, provided by either:
   + `uv` (recommended), which lets the canvas provision Python.
   + An existing Python 3.13 or later installation.
+ Access to at least one model in your GitHub Copilot app session.

## Install the plugin

Install the full Azure Functions Hosted Skills plugin. The plugin includes the canvas and the launcher skills that open it from chat.

1. Open the GitHub Copilot app, and then sign in to GitHub. If you're already signed in, continue to the next step.

1. In the model picker below the prompt box, confirm that at least one named model is available. The canvas discovers eligible models from your current session; it doesn't maintain a separate model list.

1. Select **Customize**, and then confirm that **Canvas** is available.

1. Select **Customize** > **Plugins**. Under **Available**, select **awesome-copilot** from the marketplace list, find **Azure Functions Hosted Skills**, and then select **+ Install**.

   If **awesome-copilot** isn't listed, select the settings icon. In **Source**, enter `github/awesome-copilot`, select **Add**, and then select **awesome-copilot** from the marketplace list.

1. Fully quit and reopen GitHub Copilot so that it loads the canvas and launcher skills.

## Open the canvas

In the signed-in GitHub Copilot app, start a new chat and enter this prompt:

```text
Open Azure Functions Hosted Skills canvas
```

The hosted skills canvas opens beside the chat.

![Screenshot of the Azure Functions Hosted Skills canvas open beside a GitHub Copilot chat, with a local function app selected.](<../_media/canvas_overview_43fe2c.png>)

## Create and start the hosted skill

1. Select **Local Function App**.

   Review the Timer trigger schedule and the generated skill instructions.

   ![Screenshot of the Timer trigger schedule and generated skill instructions in the hosted skills canvas.](<../_media/timer_and_instructions_8e2390.png>)

1. Select **Start local function**.

   The canvas prepares an isolated Python environment, installs the app dependencies, and starts the local Functions host.

## Invoke the Timer skill

1. With the local Functions host running, select **Timer**.

1. Select **Invoke Trigger**.

   ![Screenshot of the Invoke Trigger button in the hosted skills canvas.](<../_media/invoke_trigger_471ac8.png>)

1. In **Agent digest**, confirm that the hosted skill returned a repository activity summary.

   ![Screenshot of an Agent digest result showing a repository activity summary with work items, issues, and pull requests.](<../_media/agent_digest_bb09dd.png>)

1. Review **Trigger activity**, **Commands**, and **Local function host log** for the invocation status and execution details.

You now have a local Python Azure Functions app with a Timer-triggered hosted skill. The app files include `host.json` and at least one `.agent.md` file.

## Develop, deploy, or troubleshoot

From the canvas, choose the next step that matches what you want to do.

**Open in VS Code**

Select **Open in VS Code** to continue developing the generated app locally. You can edit the project files, add tools, or review the app configuration in Visual Studio Code.

![Screenshot of the Open in VS Code button in the hosted skills canvas.](<../_media/open_in_vs_code_fc29c0.png>)

**Deploy to Azure**

Select **Deploy to Azure** to deploy the hosted skill from an isolated copy by using the Azure Developer CLI (`azd`). This workflow also requires [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) authentication, an Azure subscription, a supported Azure-hosted model, and permission to create resources and assign roles. Azure resources can incur charges.

![Screenshot of the Deploy to Azure button in the hosted skills canvas.](<../_media/deploy_to_azure_45507d.png>)

For the complete deployment workflow, see [Build an event-driven AI app with Azure Functions hosted skills](<../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>).

**Doctor**

If you encounter a setup or startup issue, select **Doctor**, and then select **Run Doctor** to run the canvas's built-in readiness check. Follow the provided guidance to resolve any reported requirements. The check is read-only; it doesn't install software, sign you in, or change Azure resources.

![Screenshot of the Doctor readiness check showing local development requirements with a Ready status.](<../_media/doctor_readiness_71cfbf.png>)

---

## Clean up

Stop the local Functions host in the canvas. If you started Azurite manually, stop it by pressing Ctrl+C in its terminal. If you no longer need the sample, delete the generated app folder from your worktree. Review the folder first so that you don't delete changes that you want to keep.

## Related content

+ [Azure Functions hosted skills](<functions_hosted_skills/_index.md>)
+ [Build an event-driven AI app with Azure Functions hosted skills](<../02_Quickstarts_and_Samples/scenario_hosted_skills/_index.md>)
+ [Azure Functions hosted skills reference](<functions_hosted_skills_reference/_index.md>)
