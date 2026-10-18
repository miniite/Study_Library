---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/how_to_create_function_vs_code/09_Create_the_function_app_in_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy function code to Azure using Visual Studio Code - Create the function app in Azure

[← Sign in to Azure](<08_Sign_in_to_Azure.md>) · [Compile the custom handler for Azure →](<10_Compile_the_custom_handler_for_Azu.md>) · section 9/12 of [Quickstart: Create and deploy function code to Azure using Visual Studio Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Learn how to create a function, then publish the local code project to serverless hosting in Azure Functions using the Azure Functions extension in Visual Studio Code.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code](https://learn.microsoft.com/en-us/azure/azure-functions/how-to-create-function-vs-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you create a function app in the Flex Consumption plan along with related resources in your Azure subscription. Many of the resource creation decisions are made for you based on default behaviors. For more control over the created resources, you must instead [create your function app with advanced options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#publish-to-azure).

1. In Visual Studio Code, select F1 to open the command palette. At the prompt (`>`), enter and then select **Azure Functions: Create Function App in Azure**.

1. At the prompts, provide the following information:

    |Prompt|Action|
    |--|--|
    |**Select subscription**| Select the Azure subscription to use. The prompt doesn't appear when you have only one subscription visible under **Resources**. |
    |**Enter a new function app name**| Enter a globally unique name that's valid in a URL path. The name you enter is validated to make sure that it's unique in Azure Functions. |
    |**Select a location for new resources**| Select an Azure region. For better performance, select a [region](https://azure.microsoft.com/explore/global-infrastructure/geographies/) near you. Only regions supported by Flex Consumption plans are displayed. |
    |**Select a runtime stack**| Select the language version you currently run locally. |
    | **Select resource authentication type** | Select **Managed identity**, which is the most secure option for connecting to the [default host storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#storage-account-guidance). |

    In the **Azure: Activity Log** panel, the Azure extension shows the status of individual resources as they're created in Azure.

    ![Screenshot that shows the log of Azure resource creation.](<../../_media/resource_activity_log_fe985b.png>)

1. When the function app is created, the following related resources are created in your Azure subscription. The resources are named based on the name you entered for your function app.

    + A [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview), which is a logical container for related resources.
+ A function app, which provides the environment for executing your function code. A function app lets you group functions as a logical unit for easier management, deployment, and sharing of resources within the same hosting plan.
+ An Azure App Service plan, which defines the underlying host for your function app.
+ A standard [Azure Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-account-create), which is used by the Functions host to maintain state and other information about your function app.
+ An Application Insights instance that's connected to the function app, and which tracks the use of your functions in the app.
+ A user-assigned managed identity that's added to the [Storage Blob Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/storage#storage-blob-data-contributor) role in the new default host storage account.

    A notification is displayed after your function app is created and the deployment package is applied.

    > **Tip**
> By default, the Azure resources required by your function app are created based on the name you enter for your function app. By default, the resources are created with the function app in the same, new resource group. If you want to customize the names of the associated resources or reuse existing resources, [publish the project with advanced create options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-vs-code#publish-to-azure).
