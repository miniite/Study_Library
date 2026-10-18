---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_consumption_costs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimating consumption-based costs

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to better estimate the costs that you might incur when running your function app in either the Consumption plan or the Flex Consumption plan in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to estimate plan costs for both the [Flex Consumption plan](<../flex_consumption_plan/_index.md>) and the legacy [Consumption plan](<../consumption_plan.md>). 

Choose the hosting option that best supports the feature, performance, and cost requirements for your function executions. For more information, see [Azure Functions scale and hosting](<../../01_Overview_and_Resources/functions_scale/_index.md>).

This article focuses on the two consumption plans because billing in these plans depends on active periods of executions inside each instance. 

**Flex Consumption plan**

Provides fast horizontal scaling, with flexible compute options, virtual network integration, and full support for connections using Microsoft Entra ID authentication. In this plan, instances dynamically scale out based on configured per-instance concurrency, incoming events, and per-function workloads for optimal efficiency. Flex Consumption is the recommended plan for serverless hosting. For more information, see [Azure Functions Flex Consumption plan hosting](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan).

**Consumption plan**

Provides dynamic scale and serverless hosting when your app must run on Windows, on the full .NET Framework, or with full support for PowerShell. Use the Flex Consumption plan for hosting new apps, unless your app requires these specialized hosting conditions. For more information, see [Azure Functions Consumption plan hosting](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/consumption-plan).

---

Durable Functions can also run in both of these plans. For more information about the cost considerations when using Durable Functions, see [Durable Functions billing](https://learn.microsoft.com/en-us/azure/azure-functions/../durable-task/durable-functions/durable-functions-billing).

## Sections (read in order)

1. [Consumption-based costs](<01_Consumption_based_costs.md>)
2. [Behaviors affecting execution time](<02_Behaviors_affecting_execution_time.md>)
3. [Viewing and estimating costs from metrics](<03_Viewing_and_estimating_costs_from.md>)
4. [Other related costs](<04_Other_related_costs.md>)
