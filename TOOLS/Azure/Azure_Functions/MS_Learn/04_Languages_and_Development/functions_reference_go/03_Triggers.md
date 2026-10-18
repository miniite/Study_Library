---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/03_Triggers"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - Triggers

[← Project structure](<02_Project_structure.md>) · [HTTP triggers →](<04_HTTP_triggers.md>) · section 3/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Go worker organizes triggers into two tiers based on their dependency requirements:

### Core triggers

Core triggers receive their payload inline via gRPC. The Azure Functions host serializes the trigger data into the gRPC message, and the worker deserializes it into typed Go structs. These triggers have:

- **Typed handler signatures** with compile-time safety
- **No external Azure SDK dependencies**: only `encoding/json` is needed
- **Bounded payloads**: change-feed documents, messages, and events are discrete, size-limited objects

Supported core triggers:

| Trigger | Handler signature | Registration method |
|---|---|---|
| HTTP | `func(http.ResponseWriter, *http.Request)` | `app.HTTP()` |
| Timer | `TimerHandler` | `app.Timer()` |
| Azure Cosmos DB | `func(context.Context, []bindings.CosmosDocument) error` | `app.CosmosDB()` |
| Azure Service Bus (Queue) | `ServiceBusHandler` | `app.ServiceBusQueue()` |
| Azure Service Bus (Topic) | `ServiceBusHandler` | `app.ServiceBusTopic()` |
| Event Hubs | `EventHubHandler` | `app.EventHub()` |
| Event Grid | `EventGridHandler` | `app.EventGrid()` |

### Extension triggers

Extension triggers provide an authenticated Azure SDK client instead of raw data. The host sends only metadata (such as container name and blob path), and the worker constructs a client scoped to the specific resource. These triggers have:

- **SDK client injection**: the handler receives a ready-to-use client
- **Isolated dependencies**: Azure SDK packages live in `triggers/<name>/`
- **Streaming support**: enables reading large payloads without buffering through gRPC

To use an extension trigger, add a blank import for the extension package:

```go
import _ "github.com/azure/azure-functions-golang-worker/triggers/blob"
```

| Trigger | Handler receives | Registration method |
|---|---|---|
| Blob Storage | `*blob.Client` | `app.Blob()` |

#### Blob trigger example

```go
package main

import (
    "context"
    "fmt"
    "io"
    "log"

    "github.com/Azure/azure-sdk-for-go/sdk/storage/azblob/blob"
    "github.com/azure/azure-functions-golang-worker/sdk"
    _ "github.com/azure/azure-functions-golang-worker/triggers/blob"
    "github.com/azure/azure-functions-golang-worker/worker"
)

func main() {
    app := sdk.FunctionApp()
    app.Blob("processBlobTrigger", processBlob,
        sdk.WithPath("samples-workitems/{name}"),
        sdk.WithConnection("AzureWebJobsStorage"),
    )
    worker.Start(app)
}

func processBlob(ctx context.Context, client *blob.Client) error {
    get, err := client.DownloadStream(ctx, nil)
    if err != nil {
        return fmt.Errorf("download error: %w", err)
    }
    data, _ := io.ReadAll(get.Body)
    get.Body.Close()
    log.Printf("Blob size: %d bytes", len(data))
    return nil
}
```
