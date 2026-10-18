---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_best_practices/05_Consider_concurrency"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for reliable Azure Functions - Consider concurrency

[← Write robust functions](<04_Write_robust_functions.md>) · [Maximize availability →](<06_Maximize_availability.md>) · section 5/7 of [Best practices for reliable Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn best practices for designing, deploying, and maintaining efficient function code running in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As demand builds on your function app because of incoming events, Consumption and Premium plans scale out the function apps. It's important to understand how your function app responds to load and how the triggers can be configured to handle incoming events. For a general overview, see [Event-driven scaling in Azure Functions](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>).

Dedicated (App Service) plans require you to provide scaling for your function apps.

### Worker process count

In some cases, it's more efficient to handle the load by creating multiple processes, called language worker processes, in the instance before scale-out. The [FUNCTIONS_WORKER_PROCESS_COUNT](<../../11_Reference/functions_app_settings/_index.md>) setting controls the maximum number of language worker processes allowed. The default for this setting is `1`, which means that multiple processes aren't used. After the maximum number of processes are reached, the function app scales out to more instances to handle the load. This setting doesn't apply for [C# class library functions](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), which run in the host process.

When you use `FUNCTIONS_WORKER_PROCESS_COUNT` on a Premium plan or Dedicated (App Service) plan, consider the number of cores provided by your plan. For example, the Premium plan `EP2` provides two cores, so you should start with a value of `2` and increase by two as needed, up to the maximum.

### Trigger configuration

When you plan for throughput and scaling, understand how the different types of triggers process events. Some triggers give you control over batching behaviors and concurrency. Adjusting these values can help each instance scale appropriately for the demands of the invoked functions. You apply these configuration options to all triggers in a function app, and maintain them in the host.json file for the app. For settings details, see the Configuration section of the specific trigger reference.

To learn more about how Functions processes message streams, see [Azure Functions reliable event processing](<../../05_Triggers_and_Bindings/functions_reliable_event_processing/_index.md>).

### Plan for connections

Connection limits apply to function apps running in [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>). These limits apply to each instance. Because of these limits and as a general best practice, optimize your outbound connections from your function code. For more information, see [Manage connections in Azure Functions](<../manage_connections/_index.md>).

### Language-specific considerations

For your language of choice, keep in mind the following considerations:

**C#**

- [Use async code but avoid blocking calls](<../performance_reliability/06_Scalability_best_practices.md#use-async-code-but-avoid-blocking-calls>).

- [Use cancellation tokens](<../../04_Languages_and_Development/functions_dotnet_class_library/11_Cancellation_tokens.md#cancellation-tokens>) (in-process only).

**Java**

- For applications that are a mix of CPU-bound and IO-bound operations, consider using [more worker processes](<../../11_Reference/functions_app_settings/_index.md>).

**JavaScript**

- [Use `async` and `await`](<../../04_Languages_and_Development/functions_reference_node/24_Recommendations.md#use-async-and-await>).

- [Use multiple worker processes for CPU bound applications](<../../04_Languages_and_Development/node_scale_performance/02_Improving_throughput_performance.md#use-multiple-language-worker-processes>).

**PowerShell**

- [Review the concurrency considerations](<../../04_Languages_and_Development/functions_reference_powershell/10_Concurrency.md#concurrency>).

**Python**

- [Improve throughput performance of Python apps in Azure Functions](<../../04_Languages_and_Development/python_scale_performance_reference/_index.md>)

---
