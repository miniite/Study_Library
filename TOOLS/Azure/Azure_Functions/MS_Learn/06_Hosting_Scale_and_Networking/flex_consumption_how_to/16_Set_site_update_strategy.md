---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/16_Set_site_update_strategy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Set site update strategy

[← Set HTTP concurrency limits](<15_Set_HTTP_concurrency_limits.md>) · [Configure site-scoped certificates →](<17_Configure_site_scoped_certificates.md>) · section 16/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Flex Consumption plan uniquely supports two different site update strategies that control how your function app handles code deployments and configuration changes. By default, Flex Consumption plan apps use the `Recreate` strategy, which terminates currently executing functions during deployments. To enable zero-downtime deployments, you can configure the `RollingUpdate` strategy instead. For more information, see [Site update strategies in Flex Consumption](<../../08_Deployment_and_Integration/flex_consumption_site_updates/_index.md>).

> **Note**
> Site update strategy configuration is currently in public preview and is only available through Bicep or ARM templates. You can't configure this setting by using the Azure CLI, Azure portal, or Visual Studio Code.

**Azure CLI**

The Azure CLI doesn't currently support site update strategy configuration. Use Bicep or ARM templates as described in [Configure site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/03_Configure_your_update_strategy.md#configure-your-update-strategy>).

**Azure portal**

The Azure portal doesn't currently support site update strategy configuration. Use Bicep or ARM templates as described in [Configure site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/03_Configure_your_update_strategy.md#configure-your-update-strategy>).

**Visual Studio Code**

Visual Studio Code doesn't currently support site update strategy configuration. Use Bicep or ARM templates as described in [Configure site update strategy](<../../08_Deployment_and_Integration/flex_consumption_site_updates/03_Configure_your_update_strategy.md#configure-your-update-strategy>).

---

## Configure end-to-end TLS encryption

End-to-end (E2E) TLS encryption encrypts traffic between the Azure platform front ends and the workers that run your functions.

Enable E2E TLS encryption by setting the `endToEndEncryptionEnabled` site property to `true` in an ARM or Bicep template.

For more information about how E2E TLS encryption protects traffic, see [End-to-end TLS encryption in Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-tls#end-to-end-tls-encryption).
