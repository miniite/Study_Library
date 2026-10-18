---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription

**Learn page, split into 14 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Previous versions of the Azure Functions Blob Storage trigger poll your storage container for changes. More recent versions of the Blob Storage extension (5.x+) instead use an Event Grid event subscription on the container. This event subscription reduces latency by triggering your function instantly as changes occur in the subscribed container. 

This article shows how to create a function that runs based on events raised when a blob is added to a container. You use Visual Studio Code for local development and to validate your code before deploying your project to Azure.

Because the Azure Functions extension for Visual Studio Code doesn't currently create Go projects, you use Core Tools in the Visual Studio Code terminal to create the project.

> [!div class="checklist"]
> * Create an event-based Blob Storage triggered function in a new project.
> * Validate locally within Visual Studio Code by using the Azurite emulator.
> * Create a blob storage container in a new storage account in Azure.
> * Create a function app in the Flex Consumption plan.
> * Create an event subscription to the new blob container.
> * Deploy and validate your function code in Azure.

This article supports version 4 of the Node.js programming model for Azure Functions.
This article supports version 2 of the Python programming model for Azure Functions.
This article creates a C# app that runs in isolated worker mode, which supports .NET 8.0.
This article uses the Azure Functions Go worker, which is currently in preview.

> **Tip**
> This tutorial shows you how to create an app that runs on the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>). The Flex Consumption plan only supports the event-based version of the Blob Storage trigger.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create a Blob triggered function](<02_Create_a_Blob_triggered_function.md>)
3. [Update the trigger source](<03_Update_the_trigger_source.md>)
4. [(Optional) Review the code](<04_Optional_Review_the_code.md>)
5. [Prepare local storage emulation](<05_Prepare_local_storage_emulation.md>)
6. [Run the function locally](<06_Run_the_function_locally.md>)
7. [Prepare the Azure Storage account](<07_Prepare_the_Azure_Storage_account.md>)
8. [Create the function app](<08_Create_the_function_app.md>)
9. [Update application settings](<09_Update_application_settings.md>)
10. [Create and deploy the function app](<10_Create_and_deploy_the_function_app.md>)
11. [Build the endpoint URL](<11_Build_the_endpoint_URL.md>)
12. [Create the event subscription](<12_Create_the_event_subscription.md>)
13. [Upload a file to the container](<13_Upload_a_file_to_the_container.md>)
14. [Clean up resources](<14_Clean_up_resources.md>)
