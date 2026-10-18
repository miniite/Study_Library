---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/11_Build_the_endpoint_URL"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Build the endpoint URL

[← Create and deploy the function app](<10_Create_and_deploy_the_function_app.md>) · [Create the event subscription →](<12_Create_the_event_subscription.md>) · section 11/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create an event subscription, you need to provide Event Grid with the URL of the specific endpoint to report Blob Storage events. This _blob extension_ URL is composed of these parts:

| Part | Example                                         |
| --- |-------------------------------------------------|
| Base function app URL | `https://<FUNCTION_APP_NAME>.azurewebsites.net` | 
| Blob-specific path | `/runtime/webhooks/blobs`                       |
| Function query string | `?functionName=Host.Functions.<FUNCTION_NAME>`  |
| Blob extension access key | `&code=<BLOB_EXTENSION_KEY>`                    | 

While your app connects to the storage account by using Microsoft Entra ID authentication, the blob extension access key helps protect your blob extension webhook from unauthorized access. To find your blob extension access key:  
    
1. In Visual Studio Code, select the Azure icon in the Activity bar. In **Resources**, expand your subscription, expand **Function App**, right-click the function app you created, and select **Open in portal**.

1. Under **Functions** in the left menu, select **App keys**. 
 
1. Under **System keys**, select the key named **blobs_extension**, and copy the key **Value**. 

    Include this value in the query string of the new endpoint URL.  

1. Create a new endpoint URL for the Blob Storage trigger based on the following example: 

    ```http
    https://<FUNCTION_APP_NAME>.azurewebsites.net/runtime/webhooks/blobs?functionName=Host.Functions.EventGridBlobTrigger&code=<BLOB_EXTENSION_KEY>
    ```

    In this example, replace `<FUNCTION_APP_NAME>` with the name of your function app, and `<BLOB_EXTENSION_KEY>` with the value you got from the portal. If you used a different name for your function, replace `EventGridBlobTrigger` with that function name.

You can now use this endpoint URL to create an event subscription.
