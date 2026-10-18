---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/02_Instance_sizes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Instance sizes

[← Benefits](<01_Benefits.md>) · [Per-function scaling →](<03_Per_function_scaling.md>) · section 2/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create your function app in a Flex Consumption plan, you can select the memory size of the instances on which your app runs. See [Billing](#billing) to learn how instance memory sizes affect the costs of your function app. 

Currently, Flex Consumption offers these instance size options:

| Instance Memory (MB) | CPU Cores |
|-----------------|-----------|
| 512             | 0.25      |
| 2048            | 1         |
| 4096            | 2         |

> **Note**
> The CPU core values shown are typical allocations for instances with the specified memory size. However, initial instances might have slightly different core allocations to improve performance. Each Flex Consumption instance also includes an extra 272 MB of memory allocated by the platform as a buffer for system and host processes. This extra memory doesn't affect billing. You pay for the configured instance memory size shown in the preceding table.

When deciding which instance memory size to use with your apps, consider the following factors:

+ Use the 2,048-MB instance memory size as the default for most scenarios. Use the 512-MB and 4,096-MB instance memory sizes for scenarios that best suit your application's concurrency or processing power requirements. For more information, see [Configure instance memory](<../flex_consumption_how_to/13_Configure_instance_memory.md#configure-instance-memory>). 
+ You can change the instance memory size at any time. For more information, see [Configure instance memory](<../flex_consumption_how_to/13_Configure_instance_memory.md#configure-instance-memory>).
+ Your function code and the Functions host share instance resources.
+ The larger the instance memory size, the more each instance can handle concurrent executions or more intensive CPU or memory workloads. Specific scale decisions are workload-specific.
+ The default concurrency of HTTP triggers depends on the instance memory size. For more information, see [HTTP trigger concurrency](<../../05_Triggers_and_Bindings/functions_concurrency/03_HTTP_trigger_concurrency.md#http-trigger-concurrency>). 
+ Available CPUs and network bandwidth are proportional to a specific instance size.
