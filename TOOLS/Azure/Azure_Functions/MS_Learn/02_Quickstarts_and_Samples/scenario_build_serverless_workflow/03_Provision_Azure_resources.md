---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_build_serverless_workflow/03_Provision_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Build a serverless workflow using Durable Functions - Provision Azure resources

[← Initialize the project](<02_Initialize_the_project.md>) · [Run in your local environment →](<04_Run_in_your_local_environment.md>) · section 3/6 of [Quickstart: Build a serverless workflow using Durable Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a Durable Functions project to a Flex Consumption plan on Azure Functions. The project demonstrates the fan-out/fan-in pattern.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-build-serverless-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This project uses the `azd provision` command to create the required Azure resources, including a new function app in a Flex Consumption plan, a Durable Task Scheduler, and a task hub.

>**Tip**
>The project includes a set of Bicep files (in the `infra` folder) that `azd` uses to create a secure deployment to a Flex consumption plan that follows best practices.

1. Go back to the root project folder (the folder that contains the `azure.yaml` file):

    ```console
    cd ..
    ```

1. Make sure you're still in the root project folder (the folder that contains the `azure.yaml` file).

2. Run this command to authenticate with your Azure account:

    ```console
    azd auth login
    ```

3. Run this command from the root project folder to have `azd` create the required Azure resources:

    ```console
    azd provision
    ```

    The root folder contains the `azure.yaml` definition file required by `azd`.

4. When prompted, provide these required deployment parameters:

    | Parameter | Description |
    | ---- | ---- |
    | _Azure subscription_ | Subscription in which your resources are created. If your account has more than one tenant, you must first choose your tenant. |
    | _Azure location_ | Azure region in which to create the resource group that contains the new Azure resources. Only regions that currently support the Flex Consumption plan are shown. |
    | _vnetEnabled_ | Whether to deploy in a virtual network. For this quickstart, select **false**. |
    
    The `azd provision` command uses your responses to these prompts with the Bicep configuration files to create and configure these required Azure resources:

    + Flex Consumption plan and function app
    + Azure Storage (required) and Application Insights (recommended)
    + Durable Task Scheduler and task hub
    + Access policies and roles for your account
    + Service-to-service connections using managed identities (instead of stored connection strings)

    After the command completes successfully, you see links to the resources you created. 

    Provisioning also runs a post-provision script that generates a _local.settings.json_ file in your app folder. This file contains the connection settings for the deployed Durable Task Scheduler endpoint, which you need to run the project locally.

## Start Azurite

To run the project locally, the Functions runtime needs a local storage emulator. The `"AzureWebJobsStorage": "UseDevelopmentStorage=true"` setting in the local.settings.json file directs the runtime to use Azurite for this purpose.

In a new terminal window, run this command to start Azurite: 

```console
azurite --skipApiVersionCheck --location ~/azurite-data
```

Keep Azurite running in this terminal window while testing locally.
