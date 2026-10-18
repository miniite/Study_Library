---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/04_Publish_the_project_to_Azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio - Publish the project to Azure

[← Run the function locally](<03_Run_the_function_locally.md>) · [Verify your function in Azure →](<05_Verify_your_function_in_Azure.md>) · section 4/6 of [Quickstart: Create your first C# function in Azure using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio can publish your local project to Azure. Before you can publish your project, you must have a function app in your Azure subscription. If you don't already have a function app in Azure, Visual Studio can help you create one before you publish your project. In this article, you create a function app that runs on Linux in a Flex Consumption plan, which is the recommended plan for event-driven and secure serverless functions.

1. In **Solution Explorer**, right-click the project and then select **Publish**.

1. On the **Publish** page, make the following selections:
   - On **Target**, select **Azure**, and then select **Next**.
   - On **Specific target**, select **Azure Function App**, and then select **Next**.  
   - On **Functions instance**, select **Create new**.

   ![Screenshot of the Publish page. In the Functions instance section, a resource group is visible, and Create new is highlighted.](<../../_media/visual_studio_tools_functions_instance_f07b3a.png>)

1. Create a new instance by using the values specified in the following table:

   | Setting      | Value  | Description                                |
   | ------------ |  ------- | -------------------------------------------------- |
   | **Name** | A globally unique name | The name must uniquely identify your new function app. Accept the suggested name or enter a new name. The following characters are valid: `a-z`, `0-9`, and `-`. |
   | **Subscription name** | The name of your subscription | The function app is created in an Azure subscription. Accept the default subscription or select a different one from the list. |
   | **[Resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview)** | The name of your resource group |  The function app is created in a resource group. Select **New** to create a new resource group. You can also select an existing resource group from the list. |
   | **[Plan Type](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale)** | **Flex Consumption** | When you publish your project to a function app that runs in a [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan), you might pay only for executions of your functions app. Other hosting plans can incur higher costs.<blockquote>**IMPORTANT:**<br/>When creating a Flex Consumption plan, you must first select **App service plan** and then reselect **Flex Consumption** to clear an issue with the dialog.</blockquote> |
   | **Operating system** | **Linux** | The Flex Consumption plan currently requires Linux. |
   | **Location** | The location of the app service | Select a location in an [Azure region supported by the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-how-to#view-currently-supported-regions). When an unsupported region is selected, the **Create** button is grayed-out. |
   | **Instance memory size** | **2048** | The [memory size of the virtual machine instances](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan#instance-sizes) in which the app runs is unique to the Flex Consumption plan. |  
   | **[Azure Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations)** | A general-purpose storage account | The Functions runtime requires a Storage account. Select **New** to configure a general-purpose storage account. You can also use an existing account that meets the [storage account requirements](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#storage-account-requirements).  |
   | **[Application Insights](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-monitoring)** | An Application Insights instance | You should turn on Application Insights integration for your function app. Select **New** to create a new instance, either in a new or in an existing Log Analytics workspace. You can also use an existing instance.  |

   ![Screenshot of the Function App Create new dialog. Fields for the name, subscription, resource group, plan, and other settings are filled in.](<../../_media/functions_vs_function_app_82ed8c.png>)

1. Select **Create** to create a function app and its related resources in Azure. The status of resource creation is shown in the lower-left corner of the window.

1. Select **Finish**. The **Publish profile creation progress** window appears. When the profile is created, select **Close**.

1. On the publish profile page, select **Publish** to deploy the package that contains your project files to your new function app in Azure.

   When deployment is complete, the root URL of the function app in Azure is shown on the publish profile page.

1. On the publish profile page, go to the **Hosting** section. Select the ellipsis (**...**), and then select **Open in Azure portal**. The new function app Azure resource opens in the Azure portal.

    ![Screenshot of the publish profile page. In the Hosting section, the ellipsis shortcut menu is open, and Open in Azure portal is highlighted.](<../../_media/visual_studio_tools_functions_publish_co_1d7e22.png>)
