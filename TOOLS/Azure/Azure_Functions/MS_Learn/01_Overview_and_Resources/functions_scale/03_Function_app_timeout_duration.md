---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources/functions_scale/03_Function_app_timeout_duration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/01_Overview_and_Resources"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosting options - Function app timeout duration

[← Operating system support](<02_Operating_system_support.md>) · [Scale →](<04_Scale.md>) · section 3/10 of [Azure Functions hosting options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Compare the various options you need to consider when choosing a hosting plan in which to run your function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `functionTimeout` property in the [host.json](<../../11_Reference/functions_host_json/06_functionTimeout.md#functiontimeout>) project file sets the timeout duration for functions in a function app. This property applies specifically to function executions. After the trigger starts function execution, the function needs to return or respond within the timeout duration. When an execution exceeds this duration, a timeout error occurs and the language worker process restarts. For C# apps running in-process, the host process itself restarts. To avoid timeouts and subsequent process restarts, it's important to [write robust functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/04_Write_robust_functions.md#write-robust-functions>). For more information, see [Improve Azure Functions performance and reliability](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/01_Avoid_long_running_functions.md#make-sure-background-tasks-complete>). 

The following table shows the default and maximum values (in minutes) for specific plans:

| Plan | Default | Maximum<sup>1</sup> |  
| ------ | --------- | --------- |
| **[Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>)** | 30 | Unbounded<sup>2</sup> |
| **[Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>)** | 30 | Unbounded<sup>2</sup> |
| **[Dedicated plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>)** | 30 | Unbounded<sup>3</sup> |
| **[Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview)** | 30 | Unbounded<sup>4</sup> |
| **[Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>)** | 5 | 10 |  

1. Regardless of the function app timeout setting, 230 seconds is the maximum amount of time that an HTTP triggered function can take to respond to a request. This limit exists because of the [default idle timeout of Azure Load Balancer](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/faq-availability-performance-application-issues.yml#why-does-my-request-time-out-after-230-seconds). For longer processing times, consider using the [Durable Functions async pattern](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-http-features#async-operation-tracking) or [defer the actual work and return an immediate response](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/01_Avoid_long_running_functions.md#avoid-long-running-functions>).
2. There's no maximum execution timeout duration enforced. However, the grace period given to a function execution is 60 minutes [during scale in](<../../05_Triggers_and_Bindings/event_driven_scaling/05_Scale_in_behaviors.md#scale-in-behaviors>) for the Flex Consumption and Premium plans, and a grace period of 10 minutes is given during platform updates.
3. Requires the App Service plan be set to [Always On](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan#always-on). A grace period of 10 minutes is given during platform updates.
4. When the [minimum number of replicas](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app#scale-definition) is set to zero, the default timeout depends on the specific triggers used in the app.

These values assume that the Azure Functions host process starts and runs correctly. There's a maximum timeout of 60 seconds for the language-specific worker process to also start. The worker process startup timeout isn't currently configurable.

## Language support

For details on current native language stack support in Functions, see [Supported languages in Azure Functions](<../../04_Languages_and_Development/supported_languages/_index.md>).
