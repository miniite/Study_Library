---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_host_json_v1/07_serviceBus"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# host.json reference for Azure Functions 1.x - serviceBus

[← queues](<06_queues.md>) · [singleton →](<08_singleton.md>) · section 7/8 of [host.json reference for Azure Functions 1.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Reference documentation for the Azure Functions host.json file with the v1 runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1](https://learn.microsoft.com/en-us/azure/azure-functions/functions-host-json-v1); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configuration setting for [Service Bus triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus).

```json
{ 
    "serviceBus": {
      "maxConcurrentCalls": 16,
      "prefetchCount": 100,
      "autoRenewTimeout": "00:05:00",
      "autoComplete": true
    }
}
```

|Property  |Default | Description |
|---------|---------|---------| 
|maxConcurrentCalls|16|The maximum number of concurrent calls to the callback that the message pump should initiate. By default, the Functions runtime processes multiple messages concurrently. To direct the runtime to process only a single queue or topic message at a time, set `maxConcurrentCalls` to 1. | 
|prefetchCount|n/a|The default PrefetchCount that will be used by the underlying ServiceBusReceiver.| 
|autoRenewTimeout|00:05:00|The maximum duration within which the message lock will be renewed automatically.|
|autoComplete|true|When true, the trigger completes the message processing automatically on successful execution of the operation. When false, it is the responsibility of the function to complete the message before returning.|
