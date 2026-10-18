---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_premium_plan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Premium plan

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about details and configuration options (virtual network, no cold start, unlimited execution duration) for the Azure Functions Premium plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Functions Elastic Premium plan is a dynamic scale hosting option for function apps. For other hosting plan options, see [Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>).

>**Important**
>Azure Functions can run on the Azure App Service platform. In the App Service platform, plans that host Premium plan function apps are referred to as *Elastic* Premium plans, with SKU names like `EP1`. If you choose to run your function app on a Premium plan, make sure to create a plan with an SKU name that starts with "E", such as `EP1`. App Service plan SKU names that start with "P", such as `P1V2` (Premium V2 Small plan), are actually [Dedicated hosting plans](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dedicated-plan). Because they are Dedicated and not Elastic Premium, plans with SKU names starting with "P" won't scale dynamically and may increase your costs.

Premium plan hosting provides the following benefits for your functions:

* *Always ready* and *prewarmed* instances to avoid cold starts
* Virtual network connectivity
* Support for [longer runtime durations](#longer-run-duration)
* [Choice of Premium instance sizes](#available-instance-skus)
* More predictable pricing, compared with the Consumption plan
* High-density app allocation for plans with multiple function apps
* Support for [Linux container deployments](<../container_concepts/_index.md>)

When you use the Premium plan, you add and remove instances of the Azure Functions host based on the number of incoming events, just like the [Flex Consumption plan](<../flex_consumption_plan/_index.md>) and the [Consumption plan](<../consumption_plan.md>). You can deploy multiple function apps to the same Premium plan. You can configure the compute instance size, base plan size, and maximum plan size.

## Sections (read in order)

1. [Billing](<01_Billing.md>)
2. [Eliminate cold starts](<02_Eliminate_cold_starts.md>)
3. [Rapid elastic scale](<03_Rapid_elastic_scale.md>)
4. [Premium plan settings](<04_Premium_plan_settings.md>)
5. [Region max scale-out](<05_Region_max_scale_out.md>)
