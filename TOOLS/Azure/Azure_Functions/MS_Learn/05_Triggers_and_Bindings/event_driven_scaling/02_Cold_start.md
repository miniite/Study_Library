---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling/02_Cold_start"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions - Cold start

[← Runtime scaling](<01_Runtime_scaling.md>) · [Understanding scaling behaviors →](<03_Understanding_scaling_behaviors.md>) · section 2/7 of [Event-driven scaling in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your function app stays idle for a few minutes, the platform might scale the number of instances running your app down to zero. The next request experiences the added latency of scaling from zero to one. This latency is referred to as a *cold start*. The number of dependencies your function app requires can affect the cold start time. Cold start is more of an issue for synchronous operations, such as HTTP triggers that must return a response. If cold starts are impacting your functions, consider using a plan that supports mitigation strategies:

| Plan | Cold start mitigation | Details |
| --- | --- | --- |
| [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/04_Always_ready_instances.md#always-ready-instances>) | Always ready instances | Configurable per function group |
| [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/02_Eliminate_cold_starts.md#eliminate-cold-starts>) | Prewarmed and always ready instances | Minimum of one instance always running |
| [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) (legacy) | None | Cold starts are expected in this plan |
| [Dedicated plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md#always-on>) | Always on setting | App runs continuously; no dynamic scaling |

As you can see in this table, both Flex Consumption and Premium plans provide ways to eliminate cold starts in your apps.
