---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/event_driven_scaling"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Event-driven scaling in Azure Functions

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Functions automatically scales your function apps based on event demand in the Flex Consumption, Premium, and Consumption hosting plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling](https://learn.microsoft.com/en-us/azure/azure-functions/event-driven-scaling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions automatically scales out your function app by adding instances based on the number of incoming events. How your app scales, including the rate of scale-out, maximum instances, and whether functions scale independently, depends on your hosting plan:

| Hosting plan | Event-driven scaling | Details |
| --- | --- | --- |
| [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | ✓ Per-function scaling | Select **Flex Consumption plan** above |
| [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | ✓ App-level scaling | Select **Premium plan** above |
| [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) (legacy) | ✓ App-level scaling | Select **Consumption plan** above |
| [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | Not applicable | Uses [App Service scaling](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/manage-scale-up) |
| [Container Apps](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>) | Not applicable | Uses [Container Apps scaling](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app) |

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Event-driven scaling doesn't apply to the Dedicated (App Service) plan. The Dedicated plan doesn't scale dynamically based on events. For scaling options in the Dedicated plan, see [Scale up an app in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/manage-scale-up).

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Event-driven scaling doesn't apply when running functions on Azure Container Apps. When hosted on Container Apps, scaling is managed by the Container Apps environment. For more information, see [Set scaling rules in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/scale-app).

## Sections (read in order)

1. [Runtime scaling](<01_Runtime_scaling.md>)
2. [Cold start](<02_Cold_start.md>)
3. [Understanding scaling behaviors](<03_Understanding_scaling_behaviors.md>)
4. [Limit scale-out](<04_Limit_scale_out.md>)
5. [Scale-in behaviors](<05_Scale_in_behaviors.md>)
6. [Per-function scaling](<06_Per_function_scaling.md>)
7. [Best practices and patterns for scalable apps](<07_Best_practices_and_patterns_for_sc.md>)
