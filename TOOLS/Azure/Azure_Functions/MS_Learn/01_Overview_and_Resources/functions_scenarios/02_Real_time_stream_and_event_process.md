---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scenarios/02_Real_time_stream_and_event_process"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions scenarios - Real-time stream and event processing

[← Process file uploads](<01_Process_file_uploads.md>) · [Build AI-enabled apps →](<03_Build_AI_enabled_apps.md>) · section 2/8 of [Azure Functions scenarios](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Identify common scenarios that use Azure Functions to provide serverless compute resources in an Azure cloud-based architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scenarios); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Cloud applications, IoT devices, and networking devices generate and collect a large amount of customer data. Azure Functions can process that data in near real-time as the hot path, then store it in [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/overview) for use in an analytics dashboard.

Your functions can also use low-latency event triggers, like Event Grid, and real-time outputs like SignalR to process data in near real-time.

![Diagram of a real-time stream process using Azure Functions.](<../../_media/real_time_stream_processing_762100.png>)

For example, you can use the event hubs trigger to read from an event hub and the output binding to write to an event hub after debatching and transforming the events:

```csharp
[FunctionName("ProcessorFunction")]
public static async Task Run(
    [EventHubTrigger(
        "%Input_EH_Name%",
        Connection = "InputEventHubConnectionSetting",
        ConsumerGroup = "%Input_EH_ConsumerGroup%")] EventData[] inputMessages,
    [EventHub(
        "%Output_EH_Name%",
        Connection = "OutputEventHubConnectionSetting")] IAsyncCollector<SensorDataRecord> outputMessages,
    PartitionContext partitionContext,
    ILogger log)
{
    var debatcher = new Debatcher(log);
    var debatchedMessages = await debatcher.Debatch(inputMessages, partitionContext.PartitionId);

    var xformer = new Transformer(log);
    await xformer.Transform(debatchedMessages, partitionContext.PartitionId, outputMessages);
}
```
+ [Sample: Streaming at scale with Azure Event Hubs, Functions, and Azure SQL](https://github.com/Azure-Samples/streaming-at-scale/tree/main/eventhubs-functions-azuresql)
+ [Sample: Streaming at scale with Azure Event Hubs, Functions, and Cosmos DB](https://github.com/Azure-Samples/streaming-at-scale/tree/main/eventhubs-functions-cosmosdb)
+ [Sample: Streaming at scale with Azure Event Hubs with Kafka producer, Functions with Kafka trigger and Cosmos DB](https://github.com/Azure-Samples/streaming-at-scale/tree/main/eventhubskafka-functions-cosmosdb)
+ [Sample: Streaming at scale with Azure IoT Hub, Functions, and Azure SQL](https://github.com/Azure-Samples/streaming-at-scale/tree/main/iothub-functions-azuresql)
+ [Azure Event Hubs trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
+ [Apache Kafka trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)

+ [Azure Event Hubs trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
+ [Apache Kafka trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)

+ [Azure Event Hubs trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
+ [Apache Kafka trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)

+ [Azure Event Hubs trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
+ [Apache Kafka trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)

+ [Sample: Azure Functions Kafka trigger](https://github.com/azure/azure-functions-kafka-extension/tree/main/samples/WalletProcessing_KafkademoSample)
+ [Azure Event Hubs trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_trigger/_index.md>)
+ [Apache Kafka trigger for Azure Functions](<../../05_Triggers_and_Bindings/functions_bindings_kafka_trigger/_index.md>)
