---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/event_grid_how_tos/01_Create_an_event_subscription"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to work with Event Grid triggers and bindings in Azure Functions - Create an event subscription

[← overview](<_index.md>) · [Obtain the system key →](<02_Obtain_the_system_key.md>) · section 1/6 of [How to work with Event Grid triggers and bindings in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Contains various procedures for integrating Azure Event Grid and Azure Functions using triggers and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos](https://learn.microsoft.com/en-us/azure/azure-functions/event-grid-how-tos); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To start receiving Event Grid HTTP requests, you need a subscription to events raised by Event Grid. Event subscriptions specify the endpoint URL that invokes the function. When you create an event subscription from your function's **Integration** tab in the [Azure portal](https://portal.azure.com), the URL is supplied for you. When you programmatically create an event subscription or when you create the event subscription from Event Grid, you'll need to provide the endpoint. The endpoint URL contains a system key, which you must obtain from Functions administrator REST APIs.

## Get the webhook endpoint URL

The following example shows the URL pattern for an Event Grid triggered function:

```http
https://{functionappname}.azurewebsites.net/runtime/webhooks/eventgrid?functionName={functionname}&code={systemkey}
```

>**Note**
>There is a version of the Blob storage trigger that also uses event subscriptions. The endpoint URL for this kind of Blob storage trigger has a path of `/runtime/webhooks/blobs`, whereas the path for an Event Grid trigger would be `/runtime/webhooks/EventGrid`. For a comparison of options for processing blobs, see [Trigger on a blob container](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs.md#trigger-on-a-blob-container>).
