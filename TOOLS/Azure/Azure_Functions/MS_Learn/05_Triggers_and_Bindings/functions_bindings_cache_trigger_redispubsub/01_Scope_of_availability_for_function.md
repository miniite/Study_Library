---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cache_trigger_redispubsub/01_Scope_of_availability_for_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RedisPubSubTrigger for Azure Functions - Scope of availability for functions triggers

[← overview](<_index.md>) · [Examples →](<02_Examples.md>) · section 1/7 of [RedisPubSubTrigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to use RedisPubSubTrigger Azure Function with Azure Cache for Redis.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cache-trigger-redispubsub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Trigger Type    | Azure Managed Redis | Azure Cache for Redis |
|---------|:-----:|:-----------------:|
| Pub/Sub Trigger | Yes   | Yes               |

> **Important**
> When using Azure Managed Redis or the Enterprise tiers of Azure Cache for Redis, use port 10000 rather than port 6380 or 6379.
>

> **Warning**
> This trigger isn't supported on a [Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan) or a [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan) plan because Redis PubSub requires clients to always be actively listening to receive all messages. For consumption plans, your function might miss certain messages published to the channel.
>

> **Important**
> The Node.js v4 model for Functions isn't yet supported by the Azure Cache for Redis extension. For more details about how the v4 model works, refer to the [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node). To learn more about the differences between v3 and v4, refer to the [migration guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-node-upgrade-v4).  

> **Important**
> The Python v2 model for Functions isn't yet supported by the Azure Cache for Redis extension. For more details about how the v2 model works, refer to the [Azure Functions Python developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python).
