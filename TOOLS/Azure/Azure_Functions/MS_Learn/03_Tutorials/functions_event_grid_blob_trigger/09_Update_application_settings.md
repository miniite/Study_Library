---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/09_Update_application_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Update application settings

[← Create the function app](<08_Create_the_function_app.md>) · [Create and deploy the function app →](<10_Create_and_deploy_the_function_app.md>) · section 9/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because the publishing process doesn't automatically upload required application settings from the `local.settings.json` file, you must upload them to your function app so that your function runs correctly in Azure. 

1. In the command palette, enter `Azure Functions: Download Remote Settings...`, and in the **Select a resource** prompt choose the name of your function app.

1. When prompted that the `AzureWebJobsStorage` setting already exists, select **Yes** to overwrite the local emulator setting with the actual storage account connection string from Azure.

1. In the `local.settings.json` file, replace the local emulator setting with same connection string used for`AzureWebJobsStorage`.

1. Remove the `FUNCTIONS_WORKER_RUNTIME` entry, which isn't supported in a Flex Consumption plan.   

1. In the command palette, enter `Azure Functions: Upload Local Settings...`, and in the **Select a resource** prompt choose the name of your function app.

Now both the Functions host and the trigger share the same storage account.
