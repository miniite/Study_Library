---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_kafka_output"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apache Kafka output binding for Azure Functions

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-output)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Functions to write messages to an Apache Kafka stream.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-kafka-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The output binding enables an Azure Functions app to send messages to a Kafka topic. 

> **Important**
> Kafka bindings are available for Functions on the [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan), [Elastic Premium Plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan), and [Dedicated (App Service) plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan). They are only supported on version 4.x of the Functions runtime.

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Annotations](<03_Annotations.md>)
4. [Configuration](<04_Configuration.md>)
5. [Configuration](<05_Configuration.md>)
6. [Usage](<06_Usage.md>)
7. [Connections](<07_Connections.md>)
