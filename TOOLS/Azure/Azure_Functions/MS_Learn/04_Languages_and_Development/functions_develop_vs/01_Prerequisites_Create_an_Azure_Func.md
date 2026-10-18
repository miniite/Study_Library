---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_develop_vs/01_Prerequisites_Create_an_Azure_Func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Azure Functions using Visual Studio - Prerequisites + Create an Azure Functions project

[← overview](<_index.md>) · [Work with app settings locally →](<02_Work_with_app_settings_locally.md>) · section 1/11 of [Develop Azure Functions using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Find out how to use Azure Functions Tools for Visual Studio 2022 to develop and test C# class library function apps and publish them to Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Visual Studio 2022, including the **Azure development** workload. 
- Other resources that you need, such as an Azure Storage account, are created in your subscription during the publishing process.

-

The Azure Functions project template in Visual Studio creates a C# class library project that you can publish to a function app in Azure. You can use a function app to group functions as a logical unit for easier management, deployment, scaling, and sharing of resources.

1. From the Visual Studio menu, select **File** > **New** > **Project**.

1. In the **Create a new project** dialog, enter **functions** in the search box, select the **Azure Functions** template, and then select **Next**.

1. In the **Configure your new project** dialog, for **Project name**, enter a name for your project, and then select **Next**. The function app name must be valid as a C# namespace, so don't use underscores, hyphens, or any other nonalphanumeric characters.

1. In the **Additional information** dialog, take the actions listed in the following table:
   ::: zone pivot="isolated"  

   | Setting      | Action  | Description                      |
   | ------------ | ------ |--------------------------------- |
   | **Functions worker** | Select **.NET 8.0 Isolated (Long Term Support)**. | Visual Studio creates a function project that runs in an [isolated worker process](<../dotnet_isolated_process_guide/_index.md>). The isolated worker process also supports other versions of .NET and .NET Framework that don't offer long term support (LTS). For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).   |
   | **Function** | Select **Http trigger**. | Visual Studio creates a function triggered by an HTTP request. |
   | **Use Azurite for runtime storage account (AzureWebJobsStorage)**  | Select this checkbox. | Because a function app in Azure requires a storage account, one is assigned or created when you publish your project to Azure. An HTTP trigger doesn't use a Storage account connection string. All other trigger types require a valid Storage account connection string. |
   | **Authorization level** | Select **Anonymous**. | When you use this authorization setting, any client can trigger the created function without providing a key. This configuration makes it easy to test your new function. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>).|

   ![Screenshot of the Visual Studio Additional information dialog that shows configured settings like an isolated .NET version for the Functions worker.](<../../_media/functions_project_settings_v4_isolated_6c2842.png>)

   ::: zone-end  
   ::: zone pivot="in-proc"  

   | Setting      | Action  | Description                      |
   | ------------ | ------ |--------------------------------- |
   | **Functions worker** | Select **.NET 8.0 In-process (Long Term Support)**. | Visual Studio creates a function project that runs in-process with version 4.x of the Functions runtime. For more information, see [Azure Functions runtime versions overview](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>).   |
   | **Function** | Select **Http trigger**. | Visual Studio creates a function triggered by an HTTP request. |
   | **Use Azurite for runtime storage account (AzureWebJobsStorage)**  | Select this checkbox. | Because a function app in Azure requires a storage account, one is assigned or created when you publish your project to Azure. An HTTP trigger doesn't use a Storage account connection string. All other trigger types require a valid Storage account connection string. |
   | **Authorization level** | Select **Anonymous** | When you use this authorization setting, any client can trigger the created function without providing a key. This configuration makes it easy to test your new function. For more information, see [Authorization level](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>). |

   ![Screenshot of the Visual Studio Additional information dialog that shows configured settings like an in-process .NET version for the Functions worker.](<../../_media/functions_project_settings_32f843.png>)

   ::: zone-end

   Make sure you set the **Authorization level** to **Anonymous**. If you select the default level of **Function**, you're required to present the [function key](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>) in requests to access your function endpoint.

1. Select **Create** to create the function project and HTTP trigger function.

After you create a Functions project, the project template creates a C# project, installs the `Microsoft.Azure.Functions.Worker` and `Microsoft.Azure.Functions.Worker.Sdk` NuGet packages, and sets the target framework. 
After you create a Functions project, the project template creates a C# project, installs the `Microsoft.NET.Sdk.Functions` NuGet package, and sets the target framework. 
The new project has the following files:

- *host.json*: This file provides a way for you to configure the Functions host. These settings apply both when running locally and in Azure. For more information, see [host.json reference](<../../11_Reference/functions_host_json/_index.md>).

- *local.settings.json*: This file maintains settings that you use when you run functions locally. These settings aren't used when your app runs in Azure. For more information, see [Work with app settings locally](#local-settings).

  > **Important**
  > Because the *local.settings.json* file can contain secrets, you must exclude it from your project source control. In the **Properties** dialog for this file, make sure the **Copy to Output Directory** setting is set to **Copy if newer**.

For more information, see [Project structure](<../dotnet_isolated_process_guide/03_Project_structure.md#project-structure>) in the isolated worker guide.
For more information, see [Functions class library project](<../functions_dotnet_class_library/02_Functions_class_library_project.md#functions-class-library-project>).
