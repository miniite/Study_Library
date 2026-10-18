---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_blob_storage_events/05_Run_the_function_locally"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to blob storage events by using Azure Functions - Run the function locally

[← Set up local storage emulator](<04_Set_up_local_storage_emulator.md>) · [Review the code (optional) →](<06_Review_the_code_optional.md>) · section 5/8 of [Quickstart: Respond to blob storage events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure Functions. The project features a Blob Storage trigger that runs in response to blob storage events.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio Code integrates with [Azure Functions Core tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) to let you run this project on your local development computer by using the Azurite emulator. The `PDFProcessorSTORAGE` environment variable defines the storage account connection, which is also set to `"UseDevelopmentStorage=true"` in the local.settings.json file when running locally.

1. Run this command from the `src` project folder in a terminal or command prompt:

    ::: zone pivot="programming-language-csharp, programming-language-powershell,programming-language-python"
    ```console
    func start
    ```
    ::: zone-end
    ::: zone pivot="programming-language-java"
    ```console
    mvn clean package
    mvn azure-functions:run
    ```
    ::: zone-end
    ::: zone pivot="programming-language-javascript"
    ```console
    npm install
    func start
    ```
    ::: zone-end
    ::: zone pivot="programming-language-typescript"
    ```console
    npm install
    npm start
    ```
    ::: zone-end

    When the Functions host starts, it writes the name of the trigger and the trigger type to the terminal output. In Functions, the project root folder contains the host.json file.

1. With Core Tools still running in **Terminal**, open the `test.http` file in your project and select **Send Request** to trigger the `ProcessBlobUpload` function by sending a test blob event to the blob event webhook.

    This step simulates receiving an event from an event subscription when running locally, and you should see the request and processed file information written in the logs. If you aren't using _REST Client_, you must use another secure REST tool to call the endpoint with the payload in `test.http`.

1. In the Workspace area for the blob container, expand **processed-pdf** and verify that the function processed the PDF file and copied it with a `processed-` prefix.

1. When you're done, press Ctrl+C in the terminal window to stop the `func.exe` host process.
