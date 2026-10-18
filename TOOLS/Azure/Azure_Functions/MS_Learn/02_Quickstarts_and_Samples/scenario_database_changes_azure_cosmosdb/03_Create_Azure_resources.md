---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_database_changes_azure_cosmosdb/03_Create_Azure_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions - Create Azure resources

[← Initialize the project](<02_Initialize_the_project.md>) · [Run the function locally →](<04_Run_the_function_locally.md>) · section 3/6 of [Quickstart: Respond to database changes in Azure Cosmos DB using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure. The project features an Azure Cosmos DB trigger function that runs in response to changes in an Azure Cosmos DB database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-database-changes-azure-cosmosdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This project is configured to use the `azd provision` command to create a function app in a Flex Consumption plan, along with other required Azure resources that follows current best practices.

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette, search for and run the command `Azure Developer CLI (azd): Sign In with Azure Developer CLI`, and then sign in using your Azure account.

1. Press <kbd>F1</kbd> to open the command palette, search for and run the command `Azure Developer CLI (azd): Provision Azure resources (provision)` to create the required Azure resources:

1. When prompted in the Terminal window, provide these required deployment parameters:

    | Prompt | Description |
    | ---- | ---- |
    | Select an Azure Subscription to use | Choose the subscription in which you want your resources to be created.|
    | _location_ deployment parameter | Azure region in which to create the resource group that contains the new Azure resources. Only regions that currently support the Flex Consumption plan are shown.|
    | _vnetEnabled_ deployment parameter | While the template supports creating resources inside a virtual network, to simplify deployment and testing, choose `False`. |

    The `azd provision` command uses your response to these prompts with the Bicep configuration files to create and configure these required Azure resources, following the latest best practices:

    + Flex Consumption plan and function app
    + Azure Cosmos DB account
    + Azure Storage (required) and Application Insights (recommended)
    + Access policies and roles for your account
    + Service-to-service connections using managed identities (instead of stored connection strings)

    Post-provision hooks also generate the _local.settings.json_ file required when running locally. This file also contains the settings required to connect to your Azure Cosmos DB database in Azure.

    > **Tip**
    > Should any steps fail during provisioning, you can rerun the `azd provision` command again after resolving any issues.

    After the command completes successfully, you can run your project code locally and trigger on the Azure Cosmos DB database in Azure.
