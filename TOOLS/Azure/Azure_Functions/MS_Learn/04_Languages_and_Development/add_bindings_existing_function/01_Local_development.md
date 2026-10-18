---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/add_bindings_existing_function/01_Local_development"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/add-bindings-existing-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect functions to Azure services using bindings - Local development

[← overview](<_index.md>) · [Azure portal →](<02_Azure_portal.md>) · section 1/2 of [Connect functions to Azure services using bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to add bindings that connect to other Azure services to an existing function in your Azure Functions project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/add-bindings-existing-function](https://learn.microsoft.com/en-us/azure/azure-functions/add-bindings-existing-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you develop functions locally, you need to update the function code to add bindings. For languages that use function.json, [Visual Studio Code](#visual-studio-code) provides tooling to add bindings to a function.  

### Manually add bindings based on examples

When adding a binding to an existing function, you need to add binding-specific attributes to the function definition in code. 
When adding a binding to an existing function, you need to add binding-specific annotations to the function definition in code.
When adding a binding to an existing function, you need to update the function code and add a definition to the function.json configuration file. 
When adding a binding to an existing function, you need to update the function definition depending on your model:

**v2**
You need to add binding-specific annotations to the function definition in code.
**v1**
You need to update the function code and add a definition to the function.json configuration file.

---

In Go, you configure supported triggers by using the fluent registration API in your `main()` function. Each trigger type has a dedicated registration method with functional options for configuration. No separate binding configuration file is needed.

The following example shows an [HTTP triggered function](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>). If you need to write to Queue Storage from a Go function, use the Azure SDK for Go directly because Queue Storage output bindings aren't currently supported by the Go worker:

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"

    "github.com/azure/azure-functions-golang-worker/sdk"
    "github.com/azure/azure-functions-golang-worker/worker"
)

func main() {
    app := sdk.FunctionApp()
    app.HTTP("HttpExample", httpHandler,
        sdk.WithMethods("GET", "POST"),
        sdk.WithAuth("anonymous"),
    )
    worker.Start(app)
}

func httpHandler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        var body struct{ Name string }
        json.NewDecoder(r.Body).Decode(&body)
        name = body.Name
    }
    if name == "" {
        w.WriteHeader(http.StatusBadRequest)
        fmt.Fprint(w, "Please pass a name on the query string or in the request body.")
        return
    }
    // Queue output bindings are not yet supported in the Go worker.
    // Use the Azure SDK for Go to write to Queue Storage directly.
    fmt.Fprintf(w, "Hello, %s!", name)
}
```

> **Note**
> The Go worker currently supports triggers only. Input and output bindings, such as Queue Storage output bindings, aren't yet available. Use the [Azure SDK for Go](https://github.com/Azure/azure-sdk-for-go) to interact with other Azure services directly from your function code.

The Go worker currently supports the following trigger types:

| Trigger type | Registration method | Examples |
|---|---|---|
| [HTTP](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>) | `app.HTTP()` | [HTTP samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/httpTrigger) |
| [Timer](<../../05_Triggers_and_Bindings/functions_bindings_timer/_index.md>) | `app.Timer()` | [Timer samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/timerTrigger) |
| [Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_trigger/_index.md>) | `app.CosmosDB()` | [Cosmos DB samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/cosmosDBTrigger) |
| [Azure Service Bus (Queue)](<../../05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/_index.md>) | `app.ServiceBusQueue()` | [Service Bus queue samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/serviceBusQueueTrigger) |
| [Azure Service Bus (Topic)](<../../05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/_index.md>) | `app.ServiceBusTopic()` | [Service Bus topic samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/serviceBusTopicTrigger) |
| [Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>) | `app.EventHub()` | [Event Hubs samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/eventHubTrigger) |
| [Event Grid](<../../05_Triggers_and_Bindings/functions_bindings_event_grid_trigger/_index.md>) | `app.EventGrid()` | [Event Grid samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/eventGridTrigger) |
| [Blob Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>) | `app.Blob()` | [Blob samples](https://github.com/Azure/azure-functions-golang-worker/tree/main/samples/blobTrigger) |

For more information, see the [Go developer reference](<../functions_reference_go/_index.md>).

The following example shows the function definition after adding a [Queue Storage output binding](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output) to an [HTTP triggered function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger):  
**Isolated process**
Because an HTTP triggered function also returns an HTTP response, the function returns a `MultiResponse` object, which represents both the HTTP and queue output.

```csharp
[Function("HttpExample")]
public MultiResponse Run([HttpTrigger(AuthorizationLevel.Function, "get", "post")] HttpRequest req)
```

This example is the definition of the `MultiResponse` object that includes the output binding:

```csharp
public class MultiResponse
{
    [QueueOutput("outqueue",Connection = "AzureWebJobsStorage")]
    public string[] Messages { get; set; }
    public IActionResult HttpResponse { get; set; }
}
```

This example uses [ASP.NET Core integration](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#aspnet-core-integration). If you aren't using ASP.NET Core integration, you need to change `HttpRequest` to `HttpRequestData` and `IActionResult` to `HttpResponseData`.

**In-process**

---
Messages are sent to the queue when the function completes. The way you define the output binding depends on your process model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).  

  
For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).  
**v4**

**v3**

--- 

The way you define the output binding depends on the version of your Node.js model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   

For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   
**v2**

**v1**

---

The way you define the output binding depends on the version of your Python model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).   
**v4**

**v3**

--- 

The way you define the output binding depends on the version of your Node.js model. For more information, including links to example binding code that you can refer to, see [Add bindings to a function](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/add-bindings-existing-function#manually-add-bindings-based-on-examples).

Use the following table to find examples of specific binding types that you can use to guide you in updating an existing function. First, choose the language tab that corresponds to your project. 

Binding code for C# depends on the [specific process model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#benefits-of-the-isolated-worker-model).

**Isolated process**

| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/storage/Microsoft.Azure.WebJobs.Extensions.Storage.Blobs) |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-csharp) |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | [Link](https://learn.microsoft.com/en-us/samples/azure-samples/azure-sql-binding-func-dotnet-todo/todo-backend-dotnet-azure-sql-bindings-azure-functions/) |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd) |
| Model Context Protocol | [Tool Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-tool-trigger#example)<br/>[Resource Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-resource-trigger#example)<br/>[Prompt Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-prompt-trigger#example) | [Link](https://github.com/Azure-Samples/remote-mcp-functions-dotnet) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/storage/Microsoft.Azure.WebJobs.Extensions.Storage.Queues/samples/functionapp) |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/servicebus/Microsoft.Azure.WebJobs.Extensions.ServiceBus) |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Managed connectors | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-connectors-overview#connector-based-triggers) | [Link](https://github.com/Azure-Samples/functions-connectors-net) |

**In-process**

| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/storage/Microsoft.Azure.WebJobs.Extensions.Storage.Blobs) |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-csharp) |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | [Link](https://learn.microsoft.com/en-us/samples/azure-samples/azure-sql-binding-func-dotnet-todo/todo-backend-dotnet-azure-sql-bindings-azure-functions/) |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/storage/Microsoft.Azure.WebJobs.Extensions.Storage.Queues/samples/functionapp) |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | [Link](https://github.com/Azure/azure-sdk-for-net/tree/main/sdk/servicebus/Microsoft.Azure.WebJobs.Extensions.ServiceBus) |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | [Link](https://github.com/Azure/azure-webjobs-sdk-extensions/tree/dev/sample/ExtensionsSample/Samples) |

---

| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | [Link](https://github.com/Azure-Samples/java-functions-eventhub-cosmosdb) |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-java) |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| Model Context Protocol | [Tool Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-tool-trigger#example)<br/>[Resource Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-resource-trigger#example)<br/>[Prompt Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-prompt-trigger#example) | [Link](https://github.com/Azure-Samples/remote-mcp-functions-java) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | [Link](https://github.com/Azure-Samples/azure-functions-samples-java/tree/master/triggers-bindings/src/main/java/com/functions) |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | |
| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-blob-sdk-bindings-nodejs) |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | [Link](https://github.com/Azure-Samples/functions-docs-javascript/tree/master/functions-add-output-binding-cosmosdb-cli-v4-programming-model) |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-node) |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/functions-docs-javascript/tree/master/functions-typescript) |
| Model Context Protocol | [Tool Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-tool-trigger#example)<br/>[Resource Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-resource-trigger#example)<br/>[Prompt Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-prompt-trigger#example) | [Link](https://github.com/Azure-Samples/remote-mcp-functions-typescript) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | [Link](https://github.com/Azure-Samples/functions-docs-javascript/tree/master/functions-add-output-binding-storage-queue-cli-v4-programming-model) |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-servicebus-sdk-bindings-nodejs/tree/main/serviceBusSampleWithComplete) |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | |
| Managed connectors | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-connectors-overview#connector-based-triggers) | [Link](https://github.com/Azure-Samples/functions-connectors-typescript) |
| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-powershell-azd) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | |
Binding code for Python depends on the Python model version.

**v2**

| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | [Link](https://github.com/Azure-Samples/azure-functions-blob-sdk-bindings-python) |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-python-azd-cosmosdb) |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-python) |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-python-http-azd) |
| Model Context Protocol | [Tool Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-tool-trigger#example)<br/>[Resource Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-resource-trigger#example)<br/>[Prompt Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp-prompt-trigger#example) | [Link](https://github.com/Azure-Samples/remote-mcp-functions-python) |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | [Link](https://github.com/Azure-Samples/functions-quickstart-python-azd-service-bus) |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | |
| Managed connectors | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-connectors-overview#connector-based-triggers) | [Link](https://github.com/Azure-Samples/functions-connectors-python) |

**v1**
| Service | Examples | Samples |
| ---- | ----- | ------ |
| Blob Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob-output#example) | |
| Azure Cosmos DB |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-output#example) | |
| Azure Data Explorer |[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-input#examples)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer-output#examples) | |
| Azure SQL |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql-output#example) | [Link](https://github.com/Azure/Webjobs.Extensions.Kusto/tree/main/samples/samples-python) |
| Event Grid |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid-output#example) | |
| Event Hubs |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs-output#example) | |
| IoT Hub |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot-output#example) | |
| HTTP |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook-trigger#example) | |
| Queue Storage | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue-output#example) | |
| RabbitMQ |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq-output#example) |
| SendGrid | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid#example) | |
| Service Bus |[Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-output#example) | |
| Azure SignalR Service| [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-trigger#example)<br/>[Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-input#example)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service-output) | |
| Table Storage| [Input](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-input)<br/>[Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table-output) | |
| Timer | [Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer#example) | |
| Twilio | [Output](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio#example) | |

---

### Visual Studio Code

When you use Visual Studio Code to develop your function and your function uses a function.json file, the Azure Functions extension can automatically add a binding to an existing function.json file. To learn more, see [Add input and output bindings](<../functions_develop_vs_code/_index.md>).
