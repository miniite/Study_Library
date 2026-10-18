---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_add_output_binding_storage_queue_cl/04_Update_the_tests"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Azure Functions to Azure Storage using command line tools - Update the tests

[← Add code to use the output binding](<03_Add_code_to_use_the_output_binding.md>) · [Run the function locally →](<05_Run_the_function_locally.md>) · section 4/7 of [Connect Azure Functions to Azure Storage using command line tools](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to connect Azure Functions to an Azure Storage queue by adding an output binding to your command line project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli](https://learn.microsoft.com/en-us/azure/azure-functions/functions-add-output-binding-storage-queue-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because the archetype also creates a set of tests, you need to update these tests to handle the new `msg` parameter in the `run` method signature.  

Browse to the location of your test code under _src/test/java_, open the *Function.java* project file, and replace the line of code under `//Invoke` with the following code:

Replace the contents of *main.go* with the following code. This implementation reads the `AzureWebJobsStorage` connection string, creates the `outqueue` queue if it doesn't exist, and writes a message by using the Azure Queue Storage SDK:

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "os"

    "github.com/Azure/azure-sdk-for-go/sdk/storage/azqueue"
    "github.com/azure/azure-functions-golang-worker/sdk"
    "github.com/azure/azure-functions-golang-worker/worker"
)

func HTTPTriggerHandler(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        var body struct{ Name string }
        if err := json.NewDecoder(r.Body).Decode(&body); err == nil {
            name = body.Name
        }
    }
    if name == "" {
        http.Error(w, "Pass a name in the query string or request body.", http.StatusBadRequest)
        return
    }

    queueClient, err := azqueue.NewQueueClientFromConnectionString(
        os.Getenv("AzureWebJobsStorage"),
        "outqueue",
        nil,
    )
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    if _, err := queueClient.Create(r.Context(), nil); err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    message := "Name passed to the function: " + name
    if _, err := queueClient.EnqueueMessage(r.Context(), message, nil); err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    fmt.Fprintf(w, "Hello, %s!", name)
}

func main() {
    app := sdk.FunctionApp()
    app.HTTP("HttpExample", HTTPTriggerHandler,
        sdk.WithMethods("GET", "POST"),
        sdk.WithAuth("anonymous"),
    )
    worker.Start(app)
}
```

Observe that you *don't* need to write any code for authentication, obtain a queue reference, or write data. All these integration tasks are conveniently handled in the Azure Functions runtime and queue output binding.
