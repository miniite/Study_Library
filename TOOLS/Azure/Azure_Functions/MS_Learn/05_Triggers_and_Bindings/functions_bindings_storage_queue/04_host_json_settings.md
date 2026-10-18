---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_queue/04_host_json_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Queue storage trigger and bindings for Azure Functions overview - host.json settings

[← Binding types](<03_Binding_types.md>) · [overview ↑](<_index.md>) · section 4/4 of [Azure Queue storage trigger and bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Understand how to use the Azure Queue storage trigger and output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes the configuration settings available for this binding in version 2.x and later. Settings in the host.json file apply to all functions in a function app instance. For more information about function app configuration settings, see [host.json reference for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-host-json).

```json
{
    "version": "2.0",
    "extensions": {
        "queues": {
            "maxPollingInterval": "00:00:02",
            "visibilityTimeout" : "00:00:30",
            "batchSize": 16,
            "maxDequeueCount": 5,
            "newBatchThreshold": 8,
            "messageEncoding": "base64"
        }
    }
}
```

|Property  |Default | Description |
|---------|---------|---------|
|maxPollingInterval|00:01:00|The maximum interval between queue polls. The minimum interval is 00:00:00.100 (100 ms). Intervals increment up to `maxPollingInterval`. The default value of `maxPollingInterval` is 00:01:00 (1 min). `maxPollingInterval` must not be less than 00:00:00.100 (100 ms). The data type is a `TimeSpan`.|
|visibilityTimeout|00:00:00|The time interval between retries when processing of a message fails. |
|batchSize|16|The number of queue messages that the Functions runtime retrieves simultaneously and processes in parallel. When the number being processed gets down to the `newBatchThreshold`, the runtime gets another batch and starts processing those messages. So the maximum number of concurrent messages being processed per function is `batchSize` plus `newBatchThreshold`. This limit applies separately to each queue-triggered function. <br><br>If you want to avoid parallel execution for messages received on one queue, you can set `batchSize` to 1. However, this setting eliminates concurrency as long as your function app runs only on a single virtual machine (VM). If the function app scales out to multiple VMs, each VM could run one instance of each queue-triggered function.<br><br>The maximum `batchSize` is 32. |
|maxDequeueCount|5|The number of times to try processing a message before moving it to the poison queue.|
|newBatchThreshold|N*batchSize/2|Whenever the number of messages being processed concurrently gets down to this number, the runtime retrieves another batch.<br><br>`N` represents the number of vCPUs available when running on App Service or Premium Plans. Its value is `1` for the Consumption Plan.|
|messageEncoding|base64|The encoding format for messages. Valid values are `base64` and `none`.|

> **Note**
> The `messageEncoding` setting is only available in [Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues) NuGet package version 5.x+.  
> **Note**
> The `messageEncoding` setting is only available in [extension bundle](<../extension_bundles/_index.md>) version 4.x and higher.

## Next steps

- [Run a function as queue storage data changes (Trigger)](<../functions_bindings_storage_queue_trigger/_index.md>)
- [Write queue storage messages (Output binding)](<../functions_bindings_storage_queue_output/_index.md>)
 
[NuGet package]: https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Storage
[Update your extensions]: ./functions-bindings-register.md

[Azure.Storage.Queues]: /dotnet/api/azure.storage.queues
[Microsoft.Azure.Storage.Queues]: /dotnet/api/microsoft.azure.storage.queue

[C# scripting]: ./functions-reference-csharp.md
