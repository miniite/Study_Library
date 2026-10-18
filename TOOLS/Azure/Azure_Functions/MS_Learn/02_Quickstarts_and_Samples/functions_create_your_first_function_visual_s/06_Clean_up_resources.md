---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_your_first_function_visual_s/06_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create your first C# function in Azure using Visual Studio - Clean up resources

[← Verify your function in Azure](<05_Verify_your_function_in_Azure.md>) · [overview ↑](<_index.md>) · section 6/6 of [Quickstart: Create your first C# function in Azure using Visual Studio](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - In this quickstart, you learn how to use Visual Studio to create and publish a C# HTTP triggered function to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-your-first-function-visual-studio); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Resources* in Azure refer to function apps, functions, storage accounts, and so forth. They're grouped into *resource groups*, and you can delete everything in a group by deleting the group.

You created Azure resources to complete this quickstart. You could be billed for these resources, depending on your [account status](https://azure.microsoft.com/account/) and [service pricing](https://azure.microsoft.com/pricing/). Other quickstarts in this collection build upon this quickstart. If you plan to work with subsequent quickstarts, tutorials, or with any of the services you've created in this quickstart, don't clean up the resources.

Use the following steps to delete the function app and its related resources to avoid incurring any further costs.

1. In the Visual Studio Publish dialogue, in the Hosting section, select **Open in Azure portal**. 

1. In the function app page, select the **Overview** tab and then select the link under **Resource group**.

   ![Select the resource group to delete from the function app page](<../../_media/functions_app_delete_resource_group_f4331b.png>)

2. In the **Resource group** page, review the list of included resources, and verify that they're the ones you want to delete.
 
3. Select **Delete resource group**, and follow the instructions.

   Deletion may take a couple of minutes. When it's done, a notification appears for a few seconds. You can also select the bell icon at the top of the page to view the notification.

## Next steps

In this quickstart, you used Visual Studio to create and publish a C# function app in Azure with a simple HTTP trigger function.

To learn more about working with C# functions that run in an isolated worker process, see the [Guide for running C# Azure Functions in an isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>). Check out [.NET supported versions](<../../04_Languages_and_Development/functions_dotnet_class_library/01_Supported_versions.md#supported-versions>) to see other versions of supported .NET versions in an isolated worker process.

Advance to the next article to learn how to add an Azure Storage queue binding to your function:
> [!div class="nextstepaction"]
> [Add an Azure Storage queue binding to your function](<../functions_add_output_binding_storage_queue_vs/_index.md>)
