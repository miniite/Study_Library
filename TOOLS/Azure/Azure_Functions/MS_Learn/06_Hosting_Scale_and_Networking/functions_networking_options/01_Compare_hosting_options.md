---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/01_Compare_hosting_options"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Compare hosting options

[← overview](<_index.md>) · [Choose a networking path →](<02_Choose_a_networking_path.md>) · section 1/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Networking support differs by [hosting option](<../../01_Overview_and_Resources/functions_scale/_index.md>). Compare the options before you select a plan-specific pivot.

| Hosting option | Inbound access restrictions | Private endpoint for the function app | Outbound virtual network connectivity | Where to start |
| --- | --- | --- | --- | --- |
| [Flex Consumption](<../flex_consumption_plan/_index.md>) | Supported | Supported | Supported | Use this article for the decision path and [Manage Flex Consumption](<../flex_consumption_how_to/05_Configure_virtual_network_integrat.md#configure-virtual-network-integration>) for plan-specific configuration. |
| [Consumption](<../consumption_plan.md>) | Supported | Not supported | Not supported | Use [App Service access restrictions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-ip-restrictions) to control inbound access. |
| [Elastic Premium](<../functions_premium_plan/_index.md>) | Supported | Supported | Supported | Use this article for Functions-specific behavior and [App Service virtual network integration](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration) for shared networking mechanics. |
| [Dedicated (App Service)](<../dedicated_plan.md>) | Supported | Supported | Supported | Use this article for Functions-specific behavior and [App Service virtual network integration](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration) for shared networking mechanics. |
| [Azure Container Apps (legacy)](<../functions_container_apps_hosting/_index.md>) | Managed by the Container Apps environment | Not supported for the function app | Managed by the Container Apps environment | Use the legacy Functions article for this hosting model. For the recommended hosting model, use the [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview). |

Custom containers hosted directly on Elastic Premium or Dedicated plans use the networking behavior of their Functions hosting plan. This scenario is separate from both Azure Container Apps hosting models.
