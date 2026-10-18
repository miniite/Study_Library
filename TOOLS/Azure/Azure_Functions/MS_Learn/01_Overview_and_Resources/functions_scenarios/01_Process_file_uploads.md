---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/01_Process_file_uploads"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Process file uploads

[← overview](<_index.md>) · [Real-time stream and event processing →](<02_Real_time_stream_and_event_process.md>) · section 1/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use functions in several ways to process files into or out of a blob storage container. To learn more about options for triggering on a blob container, see [Working with blobs](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs.md#working-with-blobs>) in the best practices documentation.

For example, in a retail solution, a partner system can submit product catalog information as files into blob storage. You can use a blob-triggered function to validate, transform, and process the files into the main system as you upload them.

![Diagram of a file upload process using Azure Functions.](<../../_media/process_file_uploads_6bdbb1.png>)

The following tutorials use an Azure Blob trigger (Azure Event Grid based) to process files in a blob container:

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd-eventgrid-blob)
+ [Tutorial (events): Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)
+ [Tutorial (polling): Upload and analyze a file with Azure Functions and Blob Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/blob-upload-function-trigger)

For example, you can use the Blob trigger with an event subscription on blob containers:

```csharp
[FunctionName("ProcessCatalogData")]
public static async Task Run([BlobTrigger("catalog-uploads/{name}", Source = BlobTriggerSource.EventGrid, Connection = "<NAMED_STORAGE_CONNECTION>")] Stream myCatalogData, string name, ILogger log)
{
    log.LogInformation($"C# Blob trigger function Processed blob\n Name:{name} \n Size: {myCatalogData.Length} Bytes");

    using (var reader = new StreamReader(myCatalogData))
    {
        var catalogEntry = await reader.ReadLineAsync();
        while(catalogEntry !=null)
        {
            // Process the catalog entry
            // ...

            catalogEntry = await reader.ReadLineAsync();
        }
    }
}
```

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Tutorial: Process images by using FFmpeg on a mounted Azure Files share](<../../03_Tutorials/tutorial_ffmpeg_processing_azure_files.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-python-azd-eventgrid-blob)
+ [Sample: FFmpeg image processing with Azure Files storage mount](https://github.com/Azure-Samples/Azure-Functions-Flex-Consumption-with-Azure-Files-OS-Mount-Samples)
+ [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-javascript-azd-eventgrid-blob)
+ [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-powershell-azd-eventgrid-blob)
+ [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-typescript-azd-eventgrid-blob)
+ [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)

+ [Quickstart: Respond to blob storage events by using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
+ [Sample: Blob trigger with the Event Grid source type](https://github.com/Azure-Samples/functions-quickstart-java-azd-eventgrid-blob)
+ [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>)
