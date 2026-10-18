---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/02_Create_a_Blob_triggered_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Create a Blob triggered function

[← Prerequisites](<01_Prerequisites.md>) · [Update the trigger source →](<03_Update_the_trigger_source.md>) · section 2/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a Blob Storage trigger function by using Visual Studio Code, you also create a new project. You need to edit the function to consume an event subscription as the source, rather than use the regular polled container.

1. In Visual Studio Code, press F1 to open the command palette, enter `Azure Functions: Create Function...`, and select **Create new project**.

1. For your project workspace, select a directory location. Make sure that you either create a new folder or choose an empty folder for the project workspace.

    Don't choose a project folder that's already part of a workspace.

1. At the prompts, provide the following information:

   ::: zone pivot="programming-language-csharp"
   |Prompt|Action|
   |--|--|
   |**Select a language**| Select `C#`. |
   |**Select a .NET runtime**| Select `.NET 8.0 Isolated LTS`. |
   |**Select a template for your project's first function**| Select `Azure Blob Storage trigger (using Event Grid)`. |
   |**Provide a function name**| Enter `EventGridBlobTrigger`. |
   |**Provide a namespace** | Enter `My.Functions`. |
   |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
   |**Select subscription**| Select your subscription, if needed.|
   |**Select a storage account**| Use Azurite emulator for local storage. |
   |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   ::: zone-end
   ::: zone pivot="programming-language-python"
   |Prompt|Action|
   |--|--| 
   |**Select a language**| Select `Python`. |
   |**Select a Python programming model** | Select `Model V2` |
   |**Select a Python interpreter to create a virtual environment**| Select your preferred Python interpreter. If an option isn't shown, enter the full path to your Python binary. |
   |**Select a template for your project's first function**| Select `Blob trigger`. (The event-based template isn't yet available.)|
   |**Provide a function name**| Enter `EventGridBlobTrigger`. |
   |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |
   |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
   |**Select subscription**| Select your subscription, if needed.|
   |**Select a storage account**| Use Azurite emulator for local storage. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   ::: zone-end  
   ::: zone pivot="programming-language-java"
   |Prompt|Action|
   |--|--|
   |**Select a language**| Select `Java`. |
   |**Select a version of Java**| Select `Java 11` or `Java 8`, the Java version on which your functions run in Azure and that you've locally verified. |
   | **Provide a group ID** | Select `com.function`. |
   | **Provide an artifact ID** | Select `EventGridBlobTrigger` (or the default). |
   | **Provide a version** | Select `1.0-SNAPSHOT`. |
   | **Provide a package name** | Select `com.function`. |
   | **Provide an app name** | Accept the generated name starting with `EventGridBlobTrigger`. |
   | **Select the build tool for Java project** | Select `Maven`. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   
   An HTTP triggered function (`HttpExample`) is created for you. You won't use this function and must instead create a new function.
   ::: zone-end  
   ::: zone pivot="programming-language-typescript"  
   |Prompt|Action|  
   |--|--|
   |**Select a language for your function project**| Select `TypeScript`. |
   |**Select a TypeScript programming model**| Select `Model V4`. |
   |**Select a template for your project's first function**| Select `Azure Blob Storage trigger (using Event Grid)`. |
   |**Provide a function name**| Enter `EventGridBlobTrigger`. |
   |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
   |**Select subscription**| Select your subscription, if needed.|
   |**Select a storage account**| Use Azurite emulator for local storage. |
   |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   ::: zone-end
   ::: zone pivot="programming-language-javascript"
   |Prompt|Action|
   |--|--|
   |**Select a language for your function project**| Select `JavaScript`. |
   |**Select a JavaScript programming model**| Select `Model V4`. |
   |**Select a template for your project's first function**| Select `Azure Blob Storage trigger (using Event Grid)`. |
   |**Provide a function name**| Enter `eventGridBlobTrigger`. |
   |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
   |**Select subscription**| Select your subscription, if needed.|
   |**Select a storage account**| Use Azurite emulator for local storage. |
   |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   ::: zone-end
   ::: zone pivot="programming-language-powershell"
   |Prompt|Action|
   |--|--|
   |**Select a language for your function project**| Select `PowerShell`. |
   |**Select a template for your project's first function**| Select `Azure Blob Storage trigger (using Event Grid)`. |
   |**Provide a function name**| Enter `EventGridBlobTrigger`. |
   |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
   |**Select subscription**| Select your subscription, if needed.|
   |**Select a storage account**| Use Azurite emulator for local storage. |
   |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |
   |**Select how you would like to open your project**| Select `Open in current window`. |
   ::: zone-end

1. Open an empty folder in Visual Studio Code, and then open the integrated terminal.

1. Run the following command to create a Go function project in the current folder:

    ```console
    func init --worker-runtime go
    ```

1. Replace the contents of _main.go_ with the following code:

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

    func EventGridBlobTrigger(ctx context.Context, client *blob.Client) error {
        download, err := client.DownloadStream(ctx, nil)
        if err != nil {
            return fmt.Errorf("failed to download blob: %w", err)
        }
        defer download.Body.Close()

        content, err := io.ReadAll(download.Body)
        if err != nil {
            return fmt.Errorf("failed to read blob: %w", err)
        }

        log.Printf("Go Blob trigger function processed blob, %d bytes", len(content))
        return nil
    }

    func main() {
        app := sdk.FunctionApp()
        app.Blob("EventGridBlobTrigger", EventGridBlobTrigger,
            sdk.WithPath("samples-workitems/{name}"),
            sdk.WithConnection("AzureWebJobsStorage"),
            sdk.WithSource("EventGrid"),
        )
        worker.Start(app)
    }
    ```

1. Run the following command to update the project dependencies:

    ```console
    go mod tidy
    ```

The blank import for `triggers/blob` registers the Blob trigger client factory. The `WithSource("EventGrid")` option configures the trigger to use an event subscription instead of container polling.

4. In the command palette, enter `Azure Functions: Create Function...` and select `EventGridBlobTrigger`. If you don't see this template, first select **Change template filter** > **All**.

5. At the prompts, provide the following information:

    |Prompt|Action|
    |--|--|
    | **Provide a package name** | Select `com.function`. |
    | **Provide a function name** | Enter `EventGridBlobTrigger`. |
    |**Select setting from "local.settings.json"**| Select `Create new local app setting`. |
    |**Select subscription**| Select your subscription.|
    |**Select a storage account**| Use Azurite emulator for local storage. |
    |**The path within your storage account that the trigger will monitor**| Accept the default value `samples-workitems`. |

You now have a function that can be triggered by events in a Blob Storage container.
