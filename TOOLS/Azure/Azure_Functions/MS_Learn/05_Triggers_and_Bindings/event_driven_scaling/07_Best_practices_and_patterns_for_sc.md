---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/07_Best_practices_and_patterns_for_sc"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Best practices and patterns for scalable apps

[← Per-function scaling](<06_Per_function_scaling.md>) · [overview ↑](<_index.md>) · section 7/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Many aspects of a function app impact how it scales, including host configuration, runtime footprint, and resource efficiency. For more information, see the [scalability section of the performance considerations article](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/06_Scalability_best_practices.md#scalability-best-practices>). You should also be aware of how connections behave as your function app scales. For more information, see [How to manage connections in Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).

If your app has more than 100 functions that use event-based triggers, consider breaking the app into one or more apps, where each app has fewer than 100 event-based functions.

For more information on scaling in Python and Node.js, see the **Scaling and performance** section of the [Azure Functions Python developer guide](<../../04_Languages_and_Development/functions_reference_python/_index.md>) and the **Scaling and concurrency** section of the [Azure Functions Node.js developer guide](<../../04_Languages_and_Development/functions_reference_node/_index.md>).

## Next steps

To learn more, see the following articles:

- [Improve the performance and reliability of Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/_index.md>)
- [Azure Functions reliable event processing](<../functions_reliable_event_processing/_index.md>)
- [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)

[Flex Consumption plan]: flex-consumption-plan.md
[Consumption plan]: consumption-plan.md
[Premium plan]: functions-premium-plan.md
[Azure Functions pricing page]: https://azure.microsoft.com/pricing/details/functions
