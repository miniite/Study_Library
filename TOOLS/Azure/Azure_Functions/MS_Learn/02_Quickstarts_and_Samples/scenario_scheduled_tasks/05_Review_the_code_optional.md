---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_scheduled_tasks/05_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Run scheduled tasks using Azure Functions - Review the code (optional)

[← Run in your local environment](<04_Run_in_your_local_environment.md>) · [Deploy to Azure →](<06_Deploy_to_Azure.md>) · section 5/6 of [Quickstart: Run scheduled tasks using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a scheduled task project to a Flex Consumption plan on Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-scheduled-tasks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review the code that defines the Timer trigger function:
     

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-timer).

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-java-azd-timer).

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-timer).

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-timer).

The timer trigger is defined in the corresponding [function.json](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-timer/blob/main/src/timerFunction/function.json).

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-timer).

You can review the complete template project [here](https://github.com/Azure-Samples/functions-quickstart-python-azd-timer).

> **Tip**
> The `runOnStartup` option is useful during development and testing because the function runs immediately when the host starts. In production, you should set this to `false` to avoid unexpected executions during deployments or restarts.

After you verify your function locally, it's time to publish it to Azure.
