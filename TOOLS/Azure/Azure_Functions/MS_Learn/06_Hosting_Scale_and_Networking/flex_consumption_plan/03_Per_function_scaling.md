---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Per-function scaling

[← Instance sizes](<02_Instance_sizes.md>) · [Always ready instances →](<04_Always_ready_instances.md>) · section 3/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Concurrency](#concurrency) is a key factor that determines how Flex Consumption function apps scale. To improve the scale performance of apps with various trigger types, the Flex Consumption plan provides a more deterministic way of scaling your app on a per-function basis. 

This _per-function scaling_ behavior is part of the hosting platform, so you don't need to configure your app or change the code. For more information, see [Per-function scaling](<../../05_Triggers_and_Bindings/event_driven_scaling/06_Per_function_scaling.md#per-function-scaling>) in the Event-driven scaling article.

In per-function scaling, the platform makes decisions for certain function triggers based on group aggregations. This table shows the defined set of function scale groups:  

| Scale groups | Triggers in group | Settings value |
| ---- | ---- | --- |
| HTTP triggers |[HTTP trigger](<../../05_Triggers_and_Bindings/functions_bindings_http_webhook_trigger/_index.md>)<br/>[SignalR trigger](<../../05_Triggers_and_Bindings/functions_bindings_signalr_service_trigger/_index.md>) | `http` |
| Blob storage triggers<br/>(Event Grid-based) |  [Blob storage trigger](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/_index.md>) | `blob`|
| Durable Functions | [Orchestration trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-bindings#orchestration-trigger)<br/>[Activity trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-bindings#activity-trigger)<br/>[Entity trigger](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-bindings#entity-trigger) | `durable` |

The platform scales all other functions in the app individually in their own set of instances. The platform references these instances by using the convention `function:<NAMED_FUNCTION>`.
