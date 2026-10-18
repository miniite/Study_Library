---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/11_Polling_and_latency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage trigger for Azure Functions - Polling and latency

[← Blob name patterns](<10_Blob_name_patterns.md>) · [Blob receipts →](<12_Blob_receipts.md>) · section 11/13 of [Azure Blob storage trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Learn how to use Azure Function to run your custom code based on changes in an Azure Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Polling works as a hybrid between inspecting logs and running periodic container scans. Blobs are scanned in groups of 10,000 at a time with a continuation token used between intervals. If your function app is on the Consumption plan, there can be up to a 10-minute delay in processing new blobs if a function app has gone idle. 

> **Warning**
> [Storage logs are created on a "best effort"](https://learn.microsoft.com/en-us/rest/api/storageservices/About-Storage-Analytics-Logging) basis. There's no guarantee that all events are captured. Under some conditions, logs may be missed. 

If you require faster or more reliable blob processing, you should consider switching your hosting to use an App Service plan with Always On enabled, which may result in increased costs. You might also consider using a trigger other than the classic polling blob trigger. For more information and a comparison of the various triggering options for blob storage containers, see [Trigger on a blob container](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs.md#trigger-on-a-blob-container>).
