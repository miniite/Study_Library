---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_slots"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions deployment slots

**Learn page, split into 8 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Functions deployment slots to test changes in staging, swap them into production with minimal downtime, and roll back by using the portal or Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-slots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On hosting plans that support deployment slots, your function app can run separate instances called *slots*. Each slot is a separate environment with its own host name. Access to a slot's endpoint depends on the networking and access restrictions you configure for that slot. One slot is always the production slot, and you can swap an available staging slot with the production slot on demand.

The number of available slots depends on your specific hosting option:

| Hosting option | Slots (including production) |
| ---- | ---- |
| [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) | 2 (one production slot and one staging slot) |
| [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | Not currently supported. For zero-downtime deployments, see [Site update strategies in Flex Consumption](<../flex_consumption_site_updates/_index.md>). |
| [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | 3 |
| [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | [1-20](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/azure-subscription-service-limits#azure-app-service-limits) |
| [Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview) | Deployment slots don't apply. Use [revisions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions). |

Select your hosting plan at the top of this article to view the guidance that applies to your function app.

## Sections (read in order)

1. [Deploy without slots on Flex Consumption + Deploy with revisions on Azure Container Apps](<01_Deploy_without_slots_on_Flex_Consu.md>)
2. [Why use slots?](<02_Why_use_slots.md>)
3. [Swap operations](<03_Swap_operations.md>)
4. [Manage settings](<04_Manage_settings.md>)
5. [Add a slot](<05_Add_a_slot.md>)
6. [Swap slots](<06_Swap_slots.md>)
7. [Remove a slot](<07_Remove_a_slot.md>)
8. [Considerations](<08_Considerations.md>)
