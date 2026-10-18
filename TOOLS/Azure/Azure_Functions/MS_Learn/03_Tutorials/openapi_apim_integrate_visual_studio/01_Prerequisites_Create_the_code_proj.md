---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/openapi_apim_integrate_visual_studio/01_Prerequisites_Create_the_code_proj"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create serverless APIs in Visual Studio using Azure Functions and API Management integration - Prerequisites + Create the code project

[← overview](<_index.md>) · [Install the OpenAPI extension →](<02_Install_the_OpenAPI_extension.md>) · section 1/6 of [Create serverless APIs in Visual Studio using Azure Functions and API Management integration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Use Visual Studio to create an HTTP triggered function that uses an OpenAPI definition (formerly swagger) to expose a serverless API using API Management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/openapi-apim-integrate-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

* [Visual Studio](https://azure.microsoft.com/products/visual-studio/). Make sure you select the **Azure development** workload during installation.

* An active [Azure subscription](/azure/developer/#understanding-accounts-subscriptions-and-billing
), create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

The Azure Functions project template in Visual Studio creates a project that you can publish to a function app in Azure. You'll also create an HTTP triggered function from a template that supports OpenAPI definition file (formerly Swagger file) generation.

1. From the Visual Studio menu, select **File** > **New** > **Project**.

1. In **Create a new project**, enter *functions* in the search box, choose the **Azure Functions** template, and then select **Next**.

1. In **Configure your new project**, enter a **Project name** for your project like `TurbineRepair`, and then select **Next**.

1. For the **Additional information** settings, select one of these options for **Functions worker**, where the option you choose depends on your chosen process model:

    ### [Isolated worker model](#tab/isolated-process)

    **.NET 8.0 Isolated (Long Term Support)**: Your C# functions run in the isolated worker model, which is recommended. For more information, see the [isolated worker model guide](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>).

    ### [In-process](#tab/in-process)

    > **Important**
> [Support will end for the in-process model on November 10, 2026](https://aka.ms/azure-functions-retirements/in-process-model). We highly recommend that you [migrate your apps to the isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model) for full support.

    **.NET 8.0 (Long Term Support)**: Your C# functions run in the [in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), which will be retired. To learn more, see the [in-process model guide](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>).

    ---

1. For the rest of the options, use the values in the following table:

    | Setting      | Value  | Description                      |
    | ------------ |  ------- |----------------------------------------- |
    | **Function template** | **Empty** | This creates a project without a trigger, which gives you more control over the name of the HTTP triggered function when you add it later.   |
    | **Use Azurite for runtime storage account (AzureWebJobsStorage)**  | **Selected** | You can use the emulator for local development of HTTP trigger functions. Because a function app in Azure requires a storage account, one is assigned or created when you publish your project to Azure. |

1. Select **Create** to create the function project.

Next, you update the project by installing the OpenAPI extension for Azure Functions, which enables the discoverability of API endpoints in your app.
