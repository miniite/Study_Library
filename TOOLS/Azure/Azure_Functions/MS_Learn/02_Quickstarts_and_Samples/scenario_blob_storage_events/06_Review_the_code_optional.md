---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/scenario_blob_storage_events/06_Review_the_code_optional"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Respond to blob storage events by using Azure Functions - Review the code (optional)

[← Run the function locally](<05_Run_the_function_locally.md>) · [Create Azure resources and deploy →](<07_Create_Azure_resources_and_deploy.md>) · section 6/8 of [Quickstart: Respond to blob storage events by using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to use the Azure Developer CLI (azd) to create resources and deploy a local project to a Flex Consumption plan on Azure Functions. The project features a Blob Storage trigger that runs in response to blob storage events.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events](https://learn.microsoft.com/en-us/azure/azure-functions/scenario-blob-storage-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can review the code that defines the Event Grid blob trigger in the [ProcessBlobUpload.cs project file](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob/blob/main/src/ProcessBlobUpload.cs). The function demonstrates how to:

- Use `BlobTrigger` with `Source = BlobTriggerSource.EventGrid` for near real-time processing
- Bind to `BlobClient` for the source blob and `BlobContainerClient` for the destination
- Process blob content and copy it to another container by using streams
You can review the code that defines the Event Grid blob trigger in the [function_app.py project file](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventgrid-blob/blob/main/src/function_app.py). The function demonstrates how to:

- Use `@app.blob_trigger` with `source="EventGrid"` for near real-time processing
- Access blob content using the `InputStream` parameter
- Copy processed files to the destination container using the Azure Storage SDK
You can review the code that defines the Event Grid blob trigger in the [processBlobUpload.ts project file](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob/blob/main/src/functions/processBlobUpload.ts). The function demonstrates how to:

- Use `app.storageBlob()` with `source: 'EventGrid'` for near real-time processing
- Access blob content using the Node.js Azure Storage SDK
- Process and copy files to the destination container asynchronously
You can review the code that defines the Event Grid blob trigger in the [ProcessBlobUpload.java project file](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventgrid-blob/blob/main/src/src/main/java/com/microsoft/azure/samples/ProcessBlobUpload.java). The function demonstrates how to:

- Use `@BlobTrigger` with `source = "EventGrid"` for near real-time processing
- Access blob content using `BlobInputStream` parameter
- Copy processed files to the destination container using Azure Storage SDK for Java
You can review the code that defines the Event Grid blob trigger in the [ProcessBlobUpload/run.ps1 project file](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob/blob/main/src/processBlobUpload/run.ps1) and the corresponding [function.json](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob/blob/main/src/processBlobUpload/function.json). The function demonstrates how to:

- Configure blob trigger with `"source": "EventGrid"` in function.json for near real-time processing
- Access blob content using PowerShell Azure Storage cmdlets
- Process and copy files to the destination container using Azure PowerShell modules

After you review and verify your function code locally, it's time to publish the project to Azure.
