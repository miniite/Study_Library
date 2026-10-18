---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_build_serverless_workflow/05_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a serverless workflow using Durable Functions - Review the code (optional)

[← Run in your local environment](<04_Run_in_your_local_environment.md>) · [Invoke the function on Azure →](<06_Invoke_the_function_on_Azure.md>) · section 5/6 of [Quickstart: Build a serverless workflow using Durable Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a Durable Functions project to a Flex Consumption plan on Azure Functions. The project demonstrates the fan-out/fan-in pattern.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review the code that implements the fan-out/fan-in pattern:

The title fetching activities are tracked using a dynamic task list. The line `await Task.WhenAll(parallelTasks);` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-dotnet-azd).
The title fetching activities are tracked using a dynamic task list. The line `yield context.task_all(tasks)` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-python-azd).
The title fetching activities are tracked using a dynamic task list. The line `yield context.df.Task.all(parallelTasks)` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-typescript-azd).
The title fetching activities are tracked using a dynamic task list. The line `ctx.allOf(parallelTasks).await()` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-java-azd).
The title fetching activities are tracked using a dynamic task list. The line `yield context.df.Task.all(parallelTasks)` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-javascript-azd).
The title fetching activities are tracked using a dynamic task list. The line `Wait-ActivityFunction -Task $parallelTasks` waits for all the called activities, which run concurrently, to complete. When done, all outputs are aggregated as a formatted string.

You can review the complete template project [here](https://github.com/Azure-Samples/durable-functions-quickstart-powershell-azd).

After you verify your functions locally, it's time to deploy them to Azure.

## Deploy to Azure

Run this command from the root project folder to deploy your code project to the function app in Azure:

```console
azd deploy
```

The `azd deploy` command packages and deploys your code to the function app created during provisioning. After the command completes, the app starts and runs in the deployed package.
