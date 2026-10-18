---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/22_WEBSITE_CONTENTOVERVNET"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_CONTENTOVERVNET

[← WEBSITE\_CONTENTAZUREFILECONNECTIONSTRING](<21_WEBSITE_CONTENTAZUREFILECONNECTION.md>) · [WEBSITE\_CONTENTSHARE →](<23_WEBSITE_CONTENTSHARE.md>) · section 22/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> WEBSITE_CONTENTOVERVNET is a legacy app setting that has been replaced by the [vnetContentShareEnabled](#vnetcontentshareenabled) site property.

A value of `1` enables your function app to scale across stamps when you have your storage account restricted to a virtual network. You should enable this setting when restricting your storage account to a virtual network. Only required when using `WEBSITE_CONTENTSHARE` and `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`. To learn more, see [Restrict your storage account to a virtual network](<../../06_Hosting_Scale_and_Networking/configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>).

|Key|Sample value|
|---|------------|
|WEBSITE_CONTENTOVERVNET|`1`|

This app setting is required for cross-stamp scaling on the [Elastic Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) and [Dedicated (App Service) plans](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) (Standard and higher) when the storage account is VNet-restricted. Without this setting, the function app can only scale within a single stamp (approximately 1-20 instances). Not supported when running on a [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>).

> **Note**
> You must take special care when routing to the content share in a storage account shared by multiple function apps in the same plan. For more information, see [Consistent routing through virtual networks](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#consistent-routing-through-virtual-networks) in the Storage considerations article.
