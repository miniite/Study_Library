---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_recover_storage_account/01_Storage_account_was_deleted_Storag"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot error: "Azure Functions Runtime is unreachable" - Storage account was deleted + Storage account application settings were deleted

[← overview](<_index.md>) · [Storage account is inaccessible →](<02_Storage_account_is_inaccessible.md>) · section 1/4 of [Troubleshoot error: "Azure Functions Runtime is unreachable"](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to troubleshoot an invalid storage account. It describes various causes for a specific runtime error.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account](https://learn.microsoft.com/en-us/azure/azure-functions/functions-recover-storage-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Storage account was deleted

Every function app requires a storage account that is used by the Functions host to operate. If that default host storage account is deleted, your function app won't run.

Start by looking up your storage account name in your application settings. Either `AzureWebJobsStorage` or `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` contains the name of your storage account as part of a connection string. For more information, see [App settings reference for Azure Functions](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>).

Search for your storage account in the Azure portal to see whether it still exists. If it has been deleted, re-create the storage account and replace your storage connection strings. Your function code is lost, and you need to redeploy it.

In the preceding step, if you can't find a storage account connection string, it was likely deleted or overwritten. Deleting application settings most commonly happens when you're using deployment slots or Azure Resource Manager scripts to set application settings.

### Required application settings

- Required:
  - [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)
- Required for Elastic Premium and Consumption plan functions:
  - [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>)
  - [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>)

For more information, see [App settings reference for Azure Functions](<../../11_Reference/functions_app_settings/_index.md>).

### Guidance

- Don't check **slot setting** for any of these settings. If you swap deployment slots, the function app breaks.
- Don't modify these settings as part of automated deployments.
- These settings must be provided and valid at creation time. An automated deployment that doesn't contain these settings results in a function app that doesn't run, even if the settings are added later.

## Storage account credentials are invalid

The previously discussed storage account connection strings must be updated if you regenerate storage keys. For more information about storage key management, see [Create an Azure Storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create).
