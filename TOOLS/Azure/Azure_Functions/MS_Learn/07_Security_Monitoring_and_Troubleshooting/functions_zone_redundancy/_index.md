---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_zone_redundancy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure zone redundancy for Azure Functions

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure zone redundancy for Azure Functions, create zone-redundant Function Apps, and migrate existing function apps to use multiple availability zones.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-zone-redundancy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Zone redundancy enables your function apps to be resilient to problems in Azure availability zones, so your app remains available when a datacenter or zone has an outage. This article provides step-by-step guidance for configuring Azure Functions to be zone-redundant, depending on your hosting plan. For information about how availability zones work with Azure Functions, see [Reliability in Azure Functions](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions).

Availability zone configuration for Azure Functions depends on your [Functions hosting plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale):

| Hosting plan | Support level | Configuration section |
| ----- | ----- | ----- |
| [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan) | GA | Select **Flex Consumption** at the top of this article. |
| [Elastic Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/functions-premium-plan) | GA | Select **Premium** at the top of this article. |
| [Dedicated (App Service) plan](https://learn.microsoft.com/en-us/azure/azure-functions/dedicated-plan) | GA | See [Configure availability zones for App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/how-to-zone-redundancy). |
| [Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan) | n/a | Not supported by the Consumption plan. |

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Zone redundancy isn't supported in the Consumption plan. Consider migrating to the [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) or [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) for availability zone support.

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

For Dedicated (App Service) plan zone redundancy configuration, see [Configure availability zones for App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/how-to-zone-redundancy).

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

When running functions on Azure Container Apps, availability zone redundancy is configured at the Container Apps environment level. See [Reliability in Azure Container Apps](https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps).

> **Important**
> Before configuring zone redundancy, review the requirements and details listed in [Reliability in Azure Functions - Resilience to availability zone failures](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions?pivots=flex-consumption#resilience-to-availability-zone-failures).

> **Important**
> Before configuring zone redundancy, review the requirements and details listed in [Reliability in Azure Functions - Resilience to availability zone failures](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions?pivots=premium#resilience-to-availability-zone-failures).
> 
> You can enable or disable availability zones on existing Elastic Premium plans using the Azure CLI. For more information, including important details about Elastic Premium-specific capacity behaviors, see [Enable zone redundancy on an existing plan](#enable-zone-redundancy-on-an-existing-plan).

## Sections (read in order)

1. [View regions that support availability zones + Create a zone-redundant function app](<01_View_regions_that_support_availabi.md>)
2. [Enable zone redundancy on an existing plan](<02_Enable_zone_redundancy_on_an_exist.md>)
3. [Next steps](<03_Next_steps.md>)
