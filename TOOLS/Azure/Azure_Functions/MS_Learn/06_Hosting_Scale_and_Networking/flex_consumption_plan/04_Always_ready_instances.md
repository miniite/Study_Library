---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Always ready instances

[← Per-function scaling](<03_Per_function_scaling.md>) · [Scale-out rate →](<05_Scale_out_rate.md>) · section 4/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Flex Consumption includes an _always ready_ feature that you can use to choose instances that are always running and assigned to each of your per-function scale groups or functions. Always ready is a great option for scenarios where you need to have a minimum number of instances always ready to handle requests. For example, it reduces your application's cold start latency. The default is 0 (zero).

For example, if you set always ready to 2 for your HTTP group of functions, the platform keeps two instances always running for those functions. Those instances process your function executions first. Depending on concurrency settings, the platform scales beyond those two instances by using on-demand instances.

You can configure no fewer than two always-ready instances per function or function group while [zone redundancy is enabled](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions?pivots=flex-consumption-plan#availability-zone-support). 

Always ready instances are separate from on-demand instances: the [maximum instance count](#maximum-instance-count-the-ceiling) limits only on-demand instances and doesn't apply to always ready instances.

To learn how to configure always ready instances, see [Set always ready instance counts](<../flex_consumption_how_to/14_Set_always_ready_instance_counts.md#set-always-ready-instance-counts>).

## Concurrency

Concurrency refers to the number of parallel executions of a function on an instance of your app. You can set a maximum number of concurrent executions that each instance handles at any given time. Concurrency directly affects how your app scales. At lower concurrency levels, you need more instances to handle the event-driven demand for a function. While you can control and fine-tune the concurrency, the platform provides defaults that work for most cases. 

To learn how to set concurrency limits for HTTP trigger functions, see [Set HTTP concurrency limits](<../flex_consumption_how_to/15_Set_HTTP_concurrency_limits.md#set-http-concurrency-limits>). To learn how to set concurrency limits for non-HTTP trigger functions, see [Target Base Scaling](<../../05_Triggers_and_Bindings/functions_target_based_scaling/_index.md>).
