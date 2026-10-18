---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_go/01_Getting_started_Programming_model"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Go developer reference - Getting started + Programming model

[← overview](<_index.md>) · [Project structure →](<02_Project_structure.md>) · section 1/6 of [Azure Functions Go developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Understand how to develop Go function apps for Azure Functions using the Go worker SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-go); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Getting started

Choose the environment that fits your workflow and get started with Azure Functions for Go:

- [Command line quickstart](<../../02_Quickstarts_and_Samples/how_to_create_function_azure_cli/_index.md>)

## Prerequisites

- [Go 1.24](https://go.dev/dl/) or later
- [Azure Functions Core Tools](<../functions_run_local/01_Install_the_Azure_Functions_Core_T.md#install-the-azure-functions-core-tools>) version `4.12` or later. Run `func --version` to verify your installed version.
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) version `2.87.0` or later, when you create Azure resources or deploy packages to Azure. Run `az version` to verify your installed version.

The Go worker uses a code-first programming model. You define serverless functions and their triggers by using idiomatic Go handlers.

### Entry point

Every Go code project starts with a `main()` function that creates a `FunctionApp`, registers functions, and starts the worker:

```go
package main

import (
    "fmt"
    "net/http"

    "github.com/azure/azure-functions-golang-worker/sdk"
    "github.com/azure/azure-functions-golang-worker/worker"
)

func main() {
    app := sdk.FunctionApp()

    app.HTTP("hello", hello,
        sdk.WithMethods("GET", "POST"),
        sdk.WithAuth("anonymous"),
    )

    worker.Start(app)
}

func hello(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "world"
    }
    fmt.Fprintf(w, "Hello, %s!", name)
}
```

### Function registration

Register functions by using the fluent builder API with the functional options pattern. Each trigger type has a registration method on the `App` object:

```go
// HTTP trigger
app.HTTP("myHttpFunc", handler,
    sdk.WithMethods("GET", "POST"),
    sdk.WithAuth("anonymous"),
)

// Timer trigger
app.Timer("myTimerFunc", handler,
    sdk.WithSchedule("0 */5 * * * *"),
)

// Azure Cosmos DB trigger
app.CosmosDB("myCosmosFunc", handler,
    sdk.WithDatabase("mydb"),
    sdk.WithContainer("mycontainer"),
    sdk.WithConnection("CosmosDBConnection"),
)

// Azure Service Bus trigger
app.ServiceBusQueue("myServiceBusFunc", handler,
    sdk.WithQueueName("myqueue"),
    sdk.WithConnection("ServiceBusConnection"),
)

// Event Hubs trigger
app.EventHub("myEventHubFunc", handler,
    sdk.WithEventHubName("myeventhub"),
    sdk.WithConnection("EventHubConnection"),
)

// Event Grid trigger
app.EventGrid("myEventGridFunc", handler)

// Blob trigger (extension model)
app.Blob("myBlobFunc", handler,
    sdk.WithPath("mycontainer/{name}"),
    sdk.WithConnection("AzureWebJobsStorage"),
)
```
