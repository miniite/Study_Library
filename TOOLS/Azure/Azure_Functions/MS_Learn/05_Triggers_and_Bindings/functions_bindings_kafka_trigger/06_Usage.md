---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_kafka_trigger/06_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apache Kafka trigger for Azure Functions - Usage

[← Configuration](<05_Configuration.md>) · [Connections →](<07_Connections.md>) · section 6/7 of [Apache Kafka trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Use Azure Functions to run your code based on events from an Apache Kafka stream.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Isolated worker model**

The Kafka trigger currently supports Kafka events as strings and string arrays that are JSON payloads.

**In-process model**

The Kafka trigger passes Kafka events to the function as `KafkaEventData<string>` objects or arrays. The trigger also supports strings and string arrays that are JSON payloads.
 
---

The Kafka trigger passes Kafka messages to the function as strings. The trigger also supports string arrays that are JSON payloads.

In a Premium plan, you must enable runtime scale monitoring for the Kafka output to scale out to multiple instances. To learn more, see [Enable runtime scaling](<../functions_bindings_kafka.md#enable-runtime-scaling>). 

You can't use the **Test/Run** feature of the **Code + Test** page in the Azure portal to work with Kafka triggers. You must instead send test events directly to the topic being monitored by the trigger.  

For a complete set of supported host.json settings for the Kafka trigger, see [host.json settings](<../functions_bindings_kafka.md#hostjson-settings>).
