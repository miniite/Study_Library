---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_premium_plan/05_Region_max_scale_out"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions Premium plan - Region max scale-out

[← Premium plan settings](<04_Premium_plan_settings.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Functions Premium plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn about details and configuration options (virtual network, no cold start, unlimited execution duration) for the Azure Functions Premium plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists currently supported maximum scale-out values for a single Premium plan in each region and OS configuration:

|Region| Windows | Linux |
|--| -- | -- |
|Australia Central| 100 | 20 |
|Australia Central 2| 100 | Not Available |
|Australia East| 100 | 40 |
|Australia Southeast | 100 | 20 |
|Brazil South| 100 | 20 |
|Canada Central| 100 | 100 |
|Central India| 100 | 20 |
|Central US| 100 | 100 |
|China East 2| 20 | 20 |
|China North 2| 20 | 20 |
|China North 3| 20 | 20 |
|East Asia| 100 | 20 |
|East US | 100 | 100 |
|East US 2| 80 | 100 |
|France Central| 100 | 60 |
|Germany West Central| 100 | 20 |
|Israel Central| 100 | 20 |
|Italy North | 100 | 20 |
|Japan East| 100 | 20 |
|Japan West| 100 | 20 |
|Jio India West| 100 | 20 |
|Korea Central| 100 | 20 |
|Korea South| 40 | 20 |
|Mexico Central| 20 | 20 |
|North Central US| 100 | 20 |
|North Europe| 100 | 100 |
|Norway East| 100 | 20 |
|South Africa North| 100 | 20 |
|South Africa West| 20 | 20 |
|South Central US| 100 | 100 |
|South India | 100 | Not Available |
|Southeast Asia| 100 | 20 |
|Spain Central| 20 | 20 |
|Switzerland North| 100 | 20 |
|Switzerland West| 100 | 20 |
|UAE North| 100 | 100 |
|UK South| 100 | 100 |
|UK West| 100 | 20 |
|USGov Arizona| 20 | 20 |
|USGov Texas| 20 | Not Available |
|USGov Virginia| 80 | 20 |
|West Central US| 100 | 20 |
|West Europe| 100 | 100 |
|West India| 100 | 20 |
|West US| 100 | 100 |
|West US 2| 100 | 20 |
|West US 3| 100 | 20 |

For more information, see [Products available by region](https://azure.microsoft.com/global-infrastructure/services/?products=functions).

## Related content

* [Understand Azure Functions hosting options](<../../01_Overview_and_Resources/functions_scale/_index.md>)
* [Event-driven scaling in Azure Functions](<../../05_Triggers_and_Bindings/event_driven_scaling/_index.md>)
