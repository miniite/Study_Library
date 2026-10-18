---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/06_Event_Hubs_bindings_in_runtime_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Event Hubs bindings in runtime 1.x

[← Table Storage bindings in runtime 1.x](<05_Table_Storage_bindings_in_runtime.md>) · [Event Grid bindings in runtime 1.x →](<07_Event_Grid_bindings_in_runtime_1_x.md>) · section 6/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runtime 1.x included the Event Hubs binding and didn't require a separate extension. It exposed the deprecated [Microsoft.Azure.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.eventhubs.eventdata) type. Event Hubs triggers supported `EventData`, JSON-serializable types, `string`, and `byte[]` for a single event, and `EventData[]` and `string[]` for a batch. Output bindings supported `EventData`, JSON-serializable types, `string`, and `byte[]`.

For an Event Hubs trigger or output binding in *function.json*, runtime 1.x uses the `path` property for the event hub name. Later runtime versions use `eventHubName`. When the event hub name is also present in the connection string, that value overrides the property at runtime.

The runtime 1.x *host.json* file uses a top-level `eventHub` object:

```json
{
	"eventHub": {
		"maxBatchSize": 64,
		"prefetchCount": 256,
		"batchCheckpointFrequency": 1
	}
}
```

| Property | Default | Description |
| --- | --- | --- |
| `maxBatchSize` | 64 | The maximum event count received per receive loop. |
| `prefetchCount` | 300 | The default prefetch count used by the underlying `EventProcessorHost`. |
| `batchCheckpointFrequency` | 1 | The number of event batches to process before creating an Event Hubs cursor checkpoint. |

For the complete configuration reference, see the [`eventHub` section of the runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/02_DocumentDB.md#eventhub>).
