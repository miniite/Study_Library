---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale/04_Scale"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options - Scale

[← Function app timeout duration](<03_Function_app_timeout_duration.md>) · [Cold start behavior →](<05_Cold_start_behavior.md>) · section 4/10 of [Azure Functions hosting options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table compares the scaling behaviors of the various hosting plans.  
Maximum instances are given on a per-function app (Consumption), per-plan (Premium/Dedicated), or per-function group (Flex Consumption) basis, unless otherwise indicated. In the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>), the maximum instance count applies to the on-demand instances in each [function group](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>) rather than to the app's combined instances, and it doesn't include [always ready instances](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>). 

| Plan | Scale out | Max # instances | 
| --- | --- | --- |
| **[Flex Consumption plan]** | Fast event-driven scaling decisions are calculated on a per-function basis, called [per-function scaling](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/03_Per_function_scaling.md#per-function-scaling>), which provides a more deterministic way of scaling the functions in your app. Except for HTTP, Blob storage (Event Grid), and Durable Functions, all other function trigger types in your app scale on independent instances. All HTTP triggers in your app scale together as a group on the same instances, as do all Blob storage (Event Grid) triggers. All Durable Functions triggers also share instances and scale together.  | 1000<sup>1</sup> |
| **[Premium plan]** | [Event driven](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>). Scale out automatically, even during periods of high load. Azure Functions infrastructure scales CPU and memory resources by adding more instances of the Functions host, based on the number of events that its functions are triggered on. | **Windows:** 100<sup>6</sup><br/>**Linux:** 20-100<sup>2,6</sup>| 
| **[Dedicated plan]** | Manual/autoscale |10-30<sup>3</sup><br/>100 (ASE)| 
| **[Container Apps]** | [Event driven](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>). Scale out automatically, even during periods of high load. Azure Functions infrastructure scales CPU and memory resources by adding more instances of the Functions host, based on the number of events that its functions are triggered on. | 300-1000<sup>4</sup>  |
| **[Consumption plan]** | [Event driven](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>). Automatic scale based on the source of events. Functions infrastructure scales resources by adding more instances of the function host, based on the number of incoming trigger events. | **Windows:** 200<br/>**Linux:** 100<sup>5</sup>  | 

1. Flex Consumption plan has a regional subscription quota that limits the total memory usage of all instances across a given region. For more information, see [Regional subscription memory quotas](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/09_Regional_subscription_memory_quota.md#regional-subscription-memory-quotas>). Flex Consumption plans currently only support Linux.
2. In some regions, Linux apps on a Premium plan can scale to 100 instances. For more information, see the [Premium plan article](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/05_Region_max_scale_out.md#region-max-scale-out>). 
3. For specific limits for the various App Service plan options, see the [App Service plan limits](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/azure-subscription-service-limits#azure-app-service-limits).
4. On Container Apps, the default is 10 instances, but you can set the [maximum number of replicas](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-definition), which has an overall maximum of 1000. This setting is honored as long as there's enough cores quota available. For more information, see [Quotas for Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/quotas). When you create your function app from the Azure portal, you're limited to 300 instances.
5. During scale-out, there's currently a limit of 500 instances per subscription per hour for Linux apps on a Consumption plan. 
6. For private endpoint restricted http triggers, scaling out is limited to at most 20 instances.
