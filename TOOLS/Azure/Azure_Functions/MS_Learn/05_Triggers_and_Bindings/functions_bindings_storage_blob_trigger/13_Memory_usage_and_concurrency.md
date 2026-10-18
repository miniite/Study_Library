---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/13_Memory_usage_and_concurrency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage trigger for Azure Functions - Memory usage and concurrency

[← Blob receipts](<12_Blob_receipts.md>) · [overview ↑](<_index.md>) · section 13/13 of [Azure Blob storage trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/13)** - Learn how to use Azure Function to run your custom code based on changes in an Azure Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you bind to an [output type](#usage) that doesn't support streaming, such as `string`, or `Byte[]`, the runtime must load the entire blob into memory more than one time during processing. This can result in higher-than expected memory usage when processing blobs. When possible, use a stream-supporting type. Type support depends on the C# mode and extension version. For more information, see [Binding types](<../functions_bindings_storage_blob/03_Binding_types.md#binding-types>).
At this time, the runtime must load the entire blob into memory more than one time during processing. This can result in higher-than expected memory usage when processing blobs. 
Memory usage can be further impacted when multiple function instances are concurrently processing blob data. If you are having memory issues using a Blob trigger, consider reducing the number of concurrent executions permitted. Reducing the concurrency can have the side effect of increasing the backlog of blobs waiting to be processed. The memory limits of your function app depend on the plan. For more information, see [Service limits](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>).  
 
The way that you can control the number of concurrent executions depends on the version of the Storage extension you are using.

**Extension 5.x and higher**

When using version 5.0.0 of the Storage extension or a later version, you control trigger concurrency by using the `maxDegreeOfParallelism` setting in the [blobs configuration in host.json](<../functions_bindings_storage_blob/05_host_json_settings.md#hostjson-settings>). 

**Pre-extension 5.x**

Because the blob trigger uses a queue internally, the maximum number of concurrent function invocations is controlled by the [queues configuration in host.json](<../functions_bindings_storage_queue/_index.md>). 

---

Limits apply separately to each function that uses a blob trigger.

## host.json properties

The [host.json](<../../11_Reference/functions_host_json/03_blobs.md#blobs>) file contains settings that control blob trigger behavior. See the [host.json settings](<../functions_bindings_storage_blob/05_host_json_settings.md#hostjson-settings>) section for details regarding available settings.

## Next steps

- [Respond to blob storage events using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>)
- [Read blob storage data when a function runs](<../functions_bindings_storage_blob_input/_index.md>)
- [Write blob storage data from a function](<../functions_bindings_storage_blob_output/_index.md>)
