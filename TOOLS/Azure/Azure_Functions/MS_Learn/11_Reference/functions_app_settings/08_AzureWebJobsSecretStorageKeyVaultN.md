---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/08_AzureWebJobsSecretStorageKeyVaultN"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - AzureWebJobsSecretStorageKeyVaultName

[← AzureWebJobsKubernetesSecretName](<07_AzureWebJobsKubernetesSecretName.md>) · [AzureWebJobsSecretStorageKeyVaultUri →](<09_AzureWebJobsSecretStorageKeyVaultU.md>) · section 8/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_This setting is deprecated and was only used when running on version 3.x of the Azure Functions runtime._ 

The name of a key vault instance used to store keys. This setting was only used in version 3.x of the Functions runtime, which is no longer supported. For version 4.x, instead use `AzureWebJobsSecretStorageKeyVaultUri`. This setting requires you to set `AzureWebJobsSecretStorageType` to `keyvault`. 

The vault must have an access policy corresponding to the system-assigned managed identity of the hosting resource. The access policy should grant the identity the following secret permissions: `Get`,`Set`, `List`, and `Delete`.

When your functions run locally, the developer identity is used. Settings must be in the [local.settings.json file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>).

|Key|Sample value|
|---|------------|
|AzureWebJobsSecretStorageKeyVaultName|`<VAULT_NAME>`|

To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

## AzureWebJobsSecretStorageKeyVaultTenantId

The tenant ID of the app registration used to access the vault where keys are stored. This setting requires you to set `AzureWebJobsSecretStorageType` to `keyvault`. Supported in version 4.x and later versions of the Functions runtime. To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

|Key|Sample value|
|---|------------|
|AzureWebJobsSecretStorageKeyVaultTenantId|`<TENANT_ID>`|
