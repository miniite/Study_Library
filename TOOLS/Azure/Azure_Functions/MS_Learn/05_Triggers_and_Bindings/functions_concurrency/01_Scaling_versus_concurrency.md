---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_concurrency/01_Scaling_versus_concurrency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Concurrency in Azure Functions - Scaling versus concurrency

[← overview](<_index.md>) · [Fixed per-instance concurrency →](<02_Fixed_per_instance_concurrency.md>) · section 1/5 of [Concurrency in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Become familiar with concurrency behavior of event-driven triggers in Azure Functions. Find information about fixed per-instance and dynamic concurrency models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For functions that use event-based triggers or respond to HTTP requests, you can quickly reach the limits of concurrent executions during periods of high demand. During such periods, you must be able to scale your function app by adding instances to avoid a backlog in processing incoming requests. The way that we scale your app depends on your hosting plan:

| Scale type | Hosting plans | Description |
| ----- | ---- | ---- |
| Dynamic (event-driven) scaling |[Consumption](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>)<br/>[Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)<br/>[Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)|  In a dynamic scale plan, the host scales the number of function app instances up or down based on the number of incoming events. For more information, see [Event-driven scaling in Azure Functions](<../event_driven_scaling/_index.md>). |
| Manual scaling | [Dedicated (App Service) plans](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | When you host your function app in a Dedicated plan, you must manually configure your instances during periods of higher load or [set up an autoscale scheme](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md#scaling>). |

Before any scaling might occur, your function app attempts to handle increases in load by handling multiple invocations of the same type in a single instance. As a result, these concurrent executions on a given instance directly impact scale decisions. For instance, when an app in a dynamic scale plan hits a concurrency limit, it might need to scale to keep up with incoming demand.

The balance of scale versus concurrency you try to achieve in your app depends on where bottlenecks might occur: in processing (CPU-intensive process limitations) or in a downstream service (I/O-based limitations).
