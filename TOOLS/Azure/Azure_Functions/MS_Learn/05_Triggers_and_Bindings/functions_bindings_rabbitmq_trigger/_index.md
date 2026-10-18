---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_rabbitmq_trigger"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RabbitMQ trigger for Azure Functions overview

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-trigger)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to run an Azure Function when a RabbitMQ message is created.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-rabbitmq-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the RabbitMQ trigger to respond to messages from a RabbitMQ queue.

> **Note**
> The RabbitMQ bindings are only fully supported on [Elastic Premium](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan) and [Dedicated (App Service)](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan) plans. [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan) and [Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/consumption-plan) plans aren't yet supported.
>
> RabbitMQ bindings aren't supported by the Azure Functions v1.x runtime.

For information on setup and configuration details, see the [overview](<../functions_bindings_rabbitmq.md>).

## Sections (read in order)

1. [Example](<01_Example.md>)
2. [Attributes](<02_Attributes.md>)
3. [Annotations](<03_Annotations.md>)
4. [Configuration](<04_Configuration.md>)
5. [Usage](<05_Usage.md>)
