---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_concurrency/03_HTTP_trigger_concurrency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Concurrency in Azure Functions - HTTP trigger concurrency

[← Fixed per-instance concurrency](<02_Fixed_per_instance_concurrency.md>) · [Determine optimal fixed per-instance concurrency →](<04_Determine_optimal_fixed_per_instan.md>) · section 3/5 of [Concurrency in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Become familiar with concurrency behavior of event-driven triggers in Azure Functions. Find information about fixed per-instance and dynamic concurrency models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-concurrency); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Flex Consumption plan_ 

HTTP trigger concurrency is a special type of fixed per-instance concurrency. In HTTP trigger concurrency, the default concurrency also depends on the [instance size](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/02_Instance_sizes.md#instance-sizes>).

The Flex Consumption plan scales all HTTP trigger functions together as a group. For more information, see [Per-function scaling](<../event_driven_scaling/06_Per_function_scaling.md#per-function-scaling>).

The following table indicates the default concurrency setting for HTTP triggers on a given instance, based on the configured instance memory size:

| Instance size (MB) | Default concurrency<sup>*</sup> |
| ---- | ---- |
| 512 |  4 |
| 2,048 | 16 |
| 4,096 | 32 |

<sup>*</sup>In Python apps, all instance sizes use an HTTP trigger concurrency level of one by default.

These default values should work well for most cases, and you can start with them. Consider that at a given number of HTTP requests, increasing the HTTP concurrency value reduces the number of instances required to handle HTTP requests. Likewise, decreasing the HTTP concurrency value requires more instances to handle the same load. 

If you need to fine-tune the HTTP concurrency, you can do so by using the Azure CLI. For more information, see [Set HTTP concurrency limits](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/15_Set_HTTP_concurrency_limits.md#set-http-concurrency-limits>).

The default concurrency values in the preceding table apply only when you don't set your own HTTP concurrency setting. When you don't explicitly set an HTTP concurrency setting, the default concurrency increases as shown in the table when you change the instance size. After you specifically set an HTTP concurrency value, that value is maintained despite changes in the instance size.
