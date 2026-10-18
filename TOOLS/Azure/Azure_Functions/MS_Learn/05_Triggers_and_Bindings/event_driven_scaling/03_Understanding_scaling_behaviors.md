---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/03_Understanding_scaling_behaviors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Understanding scaling behaviors

[← Cold start](<02_Cold_start.md>) · [Limit scale-out →](<04_Limit_scale_out.md>) · section 3/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scaling can vary based on several factors. Apps scale differently based on the triggers and language selected. Be aware of these intricacies of scaling behaviors:

* **Maximum instances:** A single function app scales out to a [maximum allowed by the plan](<../../01_Overview_and_Resources/functions_scale/04_Scale.md#scale>). However, a single instance [can process more than one message or request at a time](<../functions_concurrency/_index.md>). You can [specify a lower maximum](#limit-scale-out) to throttle scale as required.

* **New instance rate:** For HTTP triggers, the platform allocates new instances at most once per second. For non-HTTP triggers, the platform allocates new instances at most once every 30 seconds. Scaling is faster when running in a [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>).

* **Target-based scaling:** Target-based scaling provides a fast and intuitive scaling model for customers. Currently, this scaling method is supported for Service Bus queues and topics, Storage queues, Event Hubs, Apache Kafka, and Azure Cosmos DB extensions. Make sure to review [target-based scaling](<../functions_target_based_scaling/_index.md>) to understand their scaling behavior.

* **Per-function scaling:** With some notable exceptions, functions running in the Flex Consumption plan scale on independent instances. The exceptions include HTTP triggers and Blob storage (Event Grid) triggers. Each of these trigger types scale together as a group on the same instances. Likewise, the triggers of all Durable Functions also share instances and scale together. For more information, see [per-function scaling](#per-function-scaling).

* **Maximum monitored triggers:** Currently, the scale controller can only monitor up to 100 triggers to make scaling decisions. When your app has more than 100 event-based triggers, scale decisions are based on only the first 100 triggers that execute. For more information, see [Best practices and patterns for scalable apps](#best-practices-and-patterns-for-scalable-apps).
