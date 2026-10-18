---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/01_Runtime_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Runtime scaling

[← overview](<_index.md>) · [Cold start →](<02_Cold_start.md>) · section 1/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions uses a component called the *scale controller* to monitor the rate of events and determine whether to scale out or scale in. The scale controller uses heuristics for each trigger type. For example, when you're using an Azure Queue storage trigger, it uses [target-based scaling](<../functions_target_based_scaling/_index.md>).

![Diagram showing the scale controller monitoring events and creating instances.](<../../_media/central_listener_3392fc.png>)

The unit of scale for Azure Functions is the function app. When the function app scales out, it allocates more resources to run multiple instances of the Azure Functions host. Conversely, as compute demand decreases, the scale controller removes function host instances. The number of instances is eventually "scaled in" when no functions are running within a function app.

Each instance of the Functions host in the Consumption plan is limited, typically to 1.5 GB of memory and one CPU. An instance of the host supports the entire function app, so all functions in an app share resources and scale at the same time. When function apps share the same Consumption plan, they still scale independently.

The specific size of the Premium plan determines the available memory and CPU for all apps in that plan on that instance. The plan scales out its instances based on the scaling needs of the apps in the plan, and the apps scale within the plan as needed.

Unlike the other dynamic plans, the Flex Consumption plan uses a deterministic per-function scaling model. In this model, each function is independently scaled based on the number of events and concurrency settings, except for HTTP, Blob, and orchestration (Durable) triggered functions which scale in their own groups. For more information, see [Per-function scaling](#per-function-scaling).

The platform manages the *rate* at which it adds instances (the scale curve), separately from the [maximum instance count](#limit-scale-out). For more information about how the scale curve works, throttling behavior, and best practices for high-rate scaling, see [Scale-out rate](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/05_Scale_out_rate.md#scale-out-rate>).
