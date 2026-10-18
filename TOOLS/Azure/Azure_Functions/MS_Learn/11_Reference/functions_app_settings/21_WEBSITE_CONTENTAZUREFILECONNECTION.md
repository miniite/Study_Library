---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/21_WEBSITE_CONTENTAZUREFILECONNECTION"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - WEBSITE\_CONTENTAZUREFILECONNECTIONSTRING

[← WEBSITE\_AUTH\_ENCRYPTION\_KEY](<20_WEBSITE_AUTH_ENCRYPTION_KEY.md>) · [WEBSITE\_CONTENTOVERVNET →](<22_WEBSITE_CONTENTOVERVNET.md>) · section 21/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connection string for storage account where the function app code and configuration are stored in event-driven scaling plans. For more information, see [Storage account connection setting](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/03_Storage_account_guidance.md#storage-account-connection-setting>).

|Key|Sample value|
|---|------------|
|WEBSITE_CONTENTAZUREFILECONNECTIONSTRING|`DefaultEndpointsProtocol=https;AccountName=...`|

This setting is required for both Consumption and Elastic Premium plan apps. It's not required for Dedicated plan apps, which Functions doesn't dynamically scale. 

The Flex Consumption plan is the recommended serverless hosting plan for Azure Functions. It provides faster scaling, reduced cold starts, private networking, and more control over performance and cost compared to the Consumption plan. If you're currently using the Consumption plan, we recommend that you [migrate to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex). For more information, see [Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan).

Changing or removing this setting can cause your function app to not start. To learn more, see [this troubleshooting article](<../../07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/_index.md>).

Azure Files doesn't currently support using managed identity when accessing the file share. For more information, see [Azure Files supported authentication scenarios](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-files-active-directory-overview#supported-authentication-scenarios). 

You might use a [KeyVault reference](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) for this connection setting. However, additional configuration is required to create and dynamically scale a function app in a Premium or Consumption plan when the storage connection string is maintained in a KeyVault. For more information, see [Considerations for Azure Files mounting](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references#considerations-for-azure-files-mounting).
