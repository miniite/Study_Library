---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_target_based_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Target-based scaling

**Learn page, split into 9 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling)

<!-- explainer:start -->
> **From Microsoft Learn** - Explains target-based scaling behaviors of Consumption plan and Premium plan function apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/functions-target-based-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Target-based scaling provides a fast and intuitive scaling model for customers and is currently supported for these binding extensions:

- [Apache Kafka](#apache-kafka)
- [Azure Cosmos DB](#azure-cosmos-db)
- [Azure Event Hubs](#event-hubs)
- [Azure Queue Storage](#storage-queues)
- [Azure Service Bus (queue and topics)](#service-bus-queues-and-topics)

Target-based scaling replaces the previous Azure Functions incremental scaling model as the default for these extension types. Incremental scaling added or removed a maximum of one worker at [each new instance rate](<../event_driven_scaling/03_Understanding_scaling_behaviors.md#understanding-scaling-behaviors>), with complex decisions for when to scale. In contrast, target-based scaling allows scale up of four instances at a time, and the scaling decision is based on a simple target-based equation:

![Illustration of the equation: desired instances = event source length / target executions per instance.](<../../_media/target_based_scaling_formula_dffc1d.png>)

In this equation, _event source length_ refers to the number of events that must be processed. The default _target executions per instance_ values come from the Software Development Kits (SDKs) used by the Azure Functions extensions. You don't need to make any changes for target-based scaling to work.

## Sections (read in order)

1. [Considerations](<01_Considerations.md>)
2. [Customizing target-based scaling](<02_Customizing_target_based_scaling.md>)
3. [Supported extensions](<03_Supported_extensions.md>)
4. [Supported extensions - Service Bus queues and topics](<04_Supported_extensions_Service_Bus_q.md>)
5. [Supported extensions - Event Hubs](<05_Supported_extensions_Event_Hubs.md>)
6. [Supported extensions - Storage Queues](<06_Supported_extensions_Storage_Queue.md>)
7. [Supported extensions - Azure Cosmos DB](<07_Supported_extensions_Azure_Cosmos.md>)
8. [Supported extensions - Apache Kafka](<08_Supported_extensions_Apache_Kafka.md>)
9. [Next steps](<09_Next_steps.md>)
