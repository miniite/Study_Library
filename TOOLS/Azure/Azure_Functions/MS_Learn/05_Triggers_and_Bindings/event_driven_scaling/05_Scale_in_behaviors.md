---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/05_Scale_in_behaviors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Scale-in behaviors

[← Limit scale-out](<04_Limit_scale_out.md>) · [Per-function scaling →](<06_Per_function_scaling.md>) · section 5/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Event-driven scaling automatically reduces capacity when demand for your functions is reduced. It makes this reduction by draining instances of their current function executions and then removes those instances. This behavior is logged as drain mode. The grace period for functions that are currently executing can extend up to 10 minutes for Consumption plan apps and up to 60 minutes for Flex Consumption and Premium plan apps. Event-driven scaling and this behavior don't apply to Dedicated plan apps. 

The following considerations apply for scale-in behaviors: 

* For apps running on Windows in a Consumption plan, only apps created after May 2021 have drain mode behaviors enabled by default.
* To enable graceful shutdown for functions using the Service Bus trigger, use version 4.2.0 or a later version of the [Service Bus Extension](<../functions_bindings_service_bus/_index.md>).
