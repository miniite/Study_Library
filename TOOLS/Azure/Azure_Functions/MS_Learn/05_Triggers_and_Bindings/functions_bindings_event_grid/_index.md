---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid bindings for Azure Functions

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to handle Event Grid events in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This reference shows how to connect to Azure Event Grid using Azure Functions triggers and bindings.  

Event Grid is an Azure service that sends HTTP requests to notify you about events that happen in publishers. A _publisher_ is the service or resource that originates the event. For example, an Azure blob storage account is a publisher, and [a blob upload or deletion is an event](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/blobs/storage-blob-event-overview). Some [Azure services have built-in support for publishing events to Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/concepts#event-sources).

Event *handlers* receive and process events. Azure Functions is one of several [Azure services that have built-in support for handling Event Grid events](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/overview#event-handlers). Functions provides an Event Grid trigger, which invokes a function when an event is received from Event Grid. A similar output binding can be used to send events from your function to an [Event Grid custom topic](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/post-to-custom-topic).

You can also use an HTTP trigger to handle Event Grid Events. To learn more, see [Receive events to an HTTP endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/receive-events). We recommend using the Event Grid trigger over HTTP trigger. 

| Action | Type |
|---------|---------|
| Run a function when an Event Grid event is dispatched | [Trigger][trigger] |
| Sends an Event Grid event | [Output binding][binding] |
| Control the returned HTTP status code |  [HTTP endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/receive-events) |

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Binding types](<03_Binding_types.md>)
4. [Next steps](<04_Next_steps.md>)
