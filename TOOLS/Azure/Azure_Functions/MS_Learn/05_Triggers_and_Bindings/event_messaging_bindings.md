---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_messaging_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-messaging-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to eventing and messaging services from Azure Functions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/event-messaging-bindings)

<!-- explainer:start -->
> **From Microsoft Learn** - Provides an overview of how to connect your functions to other messaging and event-driven services in Azure, such as Azure Service Bus, Azure Event Grid, and Azure Event Hubs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-messaging-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/event-messaging-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a cloud computing service, Azure Functions is frequently used to move data between various Azure services. To make it easier for you to connect your code to other services, Functions implements a set of binding extensions to connect to these services. To learn more, see [Azure Functions triggers and bindings concepts](<functions_triggers_bindings/_index.md>).

By definition, Azure Functions executions are stateless. If you need to connect your code to services in a more stateful way, consider instead using [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/common/what-is-durable-task) or [Azure Logic Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../logic-apps/logic-apps-overview). 

Triggers and bindings are provided to consuming and emitting data easier. There may be cases where you need more control over the service connection, or you just feel more comfortable using a client library provided by a service SDK. In those cases, you can use a client instance from the SDK in your function execution to access the service as you normally would. When using a client directly, you need to pay attention to the effect of scale and performance on client connections. To learn more, see the [guidance on using static clients](<../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>). 

You can't obtain the client instance used by a service binding from your function execution. 

The rest of this article provides specific guidance for integrating your code with the specific Azure services supported by Functions.     

## Event Grid

Event Grid is an Azure service that sends HTTP requests to notify you about events that happen in publishers. A _publisher_ is the service or resource that originates the event. For example, an Azure blob storage account is a publisher, and [a blob upload or deletion is an event](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/blobs/storage-blob-event-overview). Some [Azure services have built-in support for publishing events to Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/concepts#event-sources).

Event *handlers* receive and process events. Azure Functions is one of several [Azure services that have built-in support for handling Event Grid events](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/overview#event-handlers). Functions provides an Event Grid trigger, which invokes a function when an event is received from Event Grid. A similar output binding can be used to send events from your function to an [Event Grid custom topic](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/post-to-custom-topic).

You can also use an HTTP trigger to handle Event Grid Events. To learn more, see [Receive events to an HTTP endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-grid/receive-events). We recommend using the Event Grid trigger over HTTP trigger.

Azure Functions provides built-in integration with Azure Event Grid by using [triggers and bindings](<functions_triggers_bindings/_index.md>). 

To learn how to configure and locally evaluate your Event Grid trigger and bindings, see [How to work with Event Grid triggers and bindings in Azure Functions](<../08_Deployment_and_Integration/event_grid_how_tos/_index.md>) 

For more information about Event Grid trigger and output binding definitions and examples, see one of the following reference articles:

+ [Azure Event Grid bindings for Azure Functions](<functions_bindings_event_grid/_index.md>)
+ [Azure Event Grid trigger for Azure Functions](<functions_bindings_event_grid_trigger/_index.md>) 
+ [Azure Event Grid output binding for Azure Functions](<functions_bindings_event_grid_output/_index.md>)  

## Next steps

To learn more about Event Grid with Functions, see the following articles:

+ [Azure Event Grid bindings for Azure Functions](<functions_bindings_event_grid/_index.md>)
+ [Tutorial: Automate resizing uploaded images using Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/resize-images-on-storage-blob-upload-event)
