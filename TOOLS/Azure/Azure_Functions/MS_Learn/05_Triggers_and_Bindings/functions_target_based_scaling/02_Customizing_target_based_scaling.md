---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_target_based_scaling/02_Customizing_target_based_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Target-based scaling - Customizing target-based scaling

[← Considerations](<01_Considerations.md>) · [Supported extensions →](<03_Supported_extensions.md>) · section 2/9 of [Target-based scaling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Explains target-based scaling behaviors of Consumption plan and Premium plan function apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can make the scaling behavior more or less aggressive based on your app's workload by adjusting _target executions per instance_. Each extension has different settings that you can use to set _target executions per instance_. 

This table summarizes the `host.json` values that are used for the _target executions per instance_ values and the defaults:

| Extension                                                      | host.json values                                                  | Default Value |
| -------------------------------------------------------------- | ----------------------------------------------------------------- | ------------- |
| Event Hubs (Extension v5.x+)                                   | extensions.eventHubs.maxEventBatchSize                            |       100<sup>*</sup>      |
| Event Hubs (Extension v3.x+)                                   | extensions.eventHubs.eventProcessorOptions.maxBatchSize           |       10      |
| Event Hubs (if defined)                                        | extensions.eventHubs.targetUnprocessedEventThreshold              |       n/a     |
| Service Bus (Extension v5.x+, Single Dispatch)                 | extensions.serviceBus.maxConcurrentCalls                          |       16      |
| Service Bus (Extension v5.x+, Single Dispatch Sessions Based)  | extensions.serviceBus.maxConcurrentSessions                       |       8       |
| Service Bus (Extension v5.x+, Batch Processing)                | extensions.serviceBus.maxMessageBatchSize                         |       1000    |
| Service Bus (Functions v2.x+, Single Dispatch)                 | extensions.serviceBus.messageHandlerOptions.maxConcurrentCalls    |       16      |
| Service Bus (Functions v2.x+, Single Dispatch Sessions Based)  | extensions.serviceBus.sessionHandlerOptions.maxConcurrentSessions |       2000    |
| Service Bus (Functions v2.x+, Batch Processing)                | extensions.serviceBus.batchOptions.maxMessageCount                |       1000    |
| Storage Queue                                                  | extensions.queues.batchSize                                       |       16      |

<sup>*</sup> The default `maxEventBatchSize` changed in [v6.0.0](https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.EventHubs/6.0.0) of the `Microsoft.Azure.WebJobs.Extensions.EventHubs` package. In earlier versions, this value was 10.

For some binding extensions, the _target executions per instance_ configuration is set using a function attribute:

| Extension         | Function trigger setting | Default Value | 
| ----------------- | ------------------------ | ------------- |
| Apache Kafka      | `lagThreshold`           |   1000        |
| Azure Cosmos DB   | `maxItemsPerInvocation`  |    100        |

To learn more, see the [example configurations for the supported extensions](#supported-extensions).

## Premium plan with runtime scale monitoring enabled

When [runtime scale monitoring](<../../06_Hosting_Scale_and_Networking/functions_networking_options/17_Connecting_to_Azure_Services_throu.md#virtual-network-triggers-non-http>) is enabled, the extensions themselves handle dynamic scaling because the [scale controller](<../event_driven_scaling/01_Runtime_scaling.md#runtime-scaling>) doesn't have access to services secured by a virtual network. After you enable runtime scale monitoring, you'll need to upgrade your extension packages to these minimum versions to unlock the extra target-based scaling functionality: 

| Extension Name | Minimum Version Needed | 
| -------------- | ---------------------- |
| Apache Kafka   |         3.9.0          | 
| Azure Cosmos DB |         4.1.0         |
| Event Hubs     |         5.2.0          |
| Service Bus    |         5.9.0          |
| Storage Queue  |         5.1.0          |

## Dynamic concurrency support

Target-based scaling introduces faster scaling, and uses defaults for _target executions per instance_. When using Service Bus, Storage queues, or Kafka, you can also enable [dynamic concurrency](<../functions_concurrency/05_Dynamic_concurrency.md#dynamic-concurrency>). In this configuration, the _target execution per instance value is determined automatically by the dynamic concurrency feature. It starts with limited concurrency and identifies the best setting over time.
