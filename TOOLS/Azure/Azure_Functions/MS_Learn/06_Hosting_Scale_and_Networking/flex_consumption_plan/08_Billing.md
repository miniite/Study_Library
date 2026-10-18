---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_plan/08_Billing"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Flex Consumption plan hosting - Billing

[← Deployment](<07_Deployment.md>) · [Regional subscription memory quotas →](<09_Regional_subscription_memory_quota.md>) · section 8/10 of [Azure Functions Flex Consumption plan hosting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Running your function code in the Azure Functions Flex Consumption plan provides virtual network integration, dynamic scale (to zero), and reduced cold starts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two modes by which your costs are determined when running your apps in the Flex Consumption plan. Each mode is determined on a per-instance basis.

| Billing mode | Description |
| ---- | ---- |
| **On Demand** | When running in _on demand_ mode, you are billed only for the amount of time your function code is executing on your available instances. In on demand mode, no minimum instance count is required. You're billed for:<br/><br/>• The total amount of memory provisioned while each on demand instance is _actively_ executing functions (in GB-seconds), minus a free grant of GB-s per month.<br/>• The total number of executions, minus a free grant (number) of executions per month. |
| **Always ready** | You can configure one or more instances, assigned to specific trigger types (HTTP/Durable/Blob) and individual functions, that are always available to handle requests. When you have any always ready instances enabled, you're billed for:<br/><br/>• The total amount of memory provisioned across all of your always ready instances, known as the _baseline_ (in GB-seconds).<br/>• The total amount of memory provisioned during the time each always ready instance is _actively_ executing functions (in GB-seconds).<br/>• The total number of executions.<br/><br/>In always ready billing, there are no free grants. |

For the most up-to-date information on execution pricing, always ready baseline costs, and free grants for on demand executions, see the [Azure Functions pricing page](https://azure.microsoft.com/pricing/details/functions/#pricing).

The minimum billable execution period for both execution modes is 1,000 ms. After that point, the billing rounds up to the nearest 100 ms. You can find details on the Flex Consumption plan billing meters in the [Monitoring reference](<../../07_Security_Monitoring_and_Troubleshooting/monitor_functions_reference.md#metrics>).

For details about how costs are calculated when you run in a Flex Consumption plan, including examples, see [Consumption-based costs](<../functions_consumption_costs/01_Consumption_based_costs.md#consumption-based-costs>) and [Viewing cost-related data](<../functions_consumption_costs/03_Viewing_and_estimating_costs_from.md#viewing-and-estimating-costs-from-metrics>).

## Supported language stack versions

This table shows the language stack versions that are currently supported for Flex Consumption apps:

| Language stack  | Required version |
| --- | :-----: |
| C# (isolated worker model)<sup>1</sup> | .NET 8, .NET 9, .NET 10 |
| Java | Java 8, Java 11, Java 17, Java 21, Java 25 |
| Node.js | Node.js 22, Node.js 24   |
| PowerShell | PowerShell 7.6, PowerShell 7.4 |
| Python | Python 3.10, Python 3.11, Python 3.12, Python 3.13, Python 3.14  | 
| Custom handlers | 1.0 |

1. The [C# in-process model](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) isn't supported. You need to [migrate your .NET project to the isolated worker model](<../../10_Migration_Guides/migrate_dotnet_to_isolated_model/_index.md>).
