---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/14_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Clean up resources

[← Upload a file to the container](<13_Upload_a_file_to_the_container.md>) · [overview ↑](<_index.md>) · section 14/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you continue to the [next step](#next-steps) and add an Azure Storage queue binding to your function, you'll need to keep all your resources in place to build on what you've already done.

Otherwise, you can use the following steps to delete the function app and its related resources to avoid incurring any further costs.

1. In Visual Studio Code, press <kbd>F1</kbd> to open the command palette. In the command palette, search for and select `Azure: Open in portal`.

1. Choose your function app and press <kbd>Enter</kbd>. The function app page opens in the Azure portal.

3. In the **Overview** tab, select the named link next to **Resource group**.

   ![Screenshot of select the resource group to delete from the function app page.](<../../_media/functions_app_delete_resource_group_0b7eb5.png>)

1. On the **Resource group** page, review the list of included resources, and verify that they're the ones you want to delete.

5. Select **Delete resource group**, and follow the instructions.

   Deletion may take a couple of minutes. When it's done, a notification appears for a few seconds. You can also select the bell icon at the top of the page to view the notification.

For more information about Functions costs, see [Estimating Consumption plan costs](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-consumption-costs).

## Next steps

- [Working with blobs](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs.md#working-with-blobs>)
- [Automate resizing uploaded images using Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/resize-images-on-storage-blob-upload-event)
- [Event Grid trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>)
