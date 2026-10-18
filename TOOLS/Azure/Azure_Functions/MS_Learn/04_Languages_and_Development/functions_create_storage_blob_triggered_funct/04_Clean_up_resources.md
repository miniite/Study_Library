---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_storage_blob_triggered_funct/04_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in Azure that's triggered by Blob storage - Clean up resources

[← Test the function](<03_Test_the_function.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a function in Azure that's triggered by Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use Azure Functions to create a serverless function that is invoked by items added to a Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Other quickstarts in this collection build upon this quickstart. If you plan to work with subsequent quickstarts, tutorials, or with any of the services you've created in this quickstart, don't clean up the resources.

*Resources* in Azure refer to function apps, functions, storage accounts, and so forth. They're grouped into *resource groups*, and you can delete everything in a group by deleting the group.

You've created resources to complete these quickstarts. You might be billed for these resources, depending on your [account status](https://azure.microsoft.com/account/) and [service pricing](https://azure.microsoft.com/pricing/). If you don't need the resources anymore, here's how to delete them:

1. In the Azure portal, go to the **Resource group** page. 

   To get to that page from the function app page, select the **Overview** tab, and then select the link under **Resource group**.

   ![Screenshot that shows select the resource group to delete from the function app page.](<../../_media/functions_app_delete_resource_group_96e861.png>)

   To get to that page from the dashboard, select **Resource groups**, and then select the resource group that you used for this article.

1. In the **Resource group** page, review the list of included resources, and verify that they're the ones you want to delete.

1. Select **Delete resource group** and follow the instructions.

   Deletion might take a couple of minutes. When it's done, a notification appears for a few seconds. You can also select the bell icon at the top of the page to view the notification.

## Next steps

You have created a function that runs when a blob is added to or updated in Blob storage. For more information about Blob storage triggers, see [Azure Functions Blob storage bindings](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/_index.md>).

Now that you've created your first function, let's add an output binding to the function that writes a message to a Storage queue.

> [!div class="nextstepaction"]
> [Add messages to an Azure Storage queue using Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-integrate-storage-queue-output-binding)
