---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/09_AzureWebJobsSecretStorageKeyVaultU"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - AzureWebJobsSecretStorageKeyVaultUri

[← AzureWebJobsSecretStorageKeyVaultName](<08_AzureWebJobsSecretStorageKeyVaultN.md>) · [AzureWebJobsSecretStorageType →](<10_AzureWebJobsSecretStorageType.md>) · section 9/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The URI of a key vault instance used to store keys. Supported in version 4.x and later versions of the Functions runtime. We recommend this setting for using a key vault instance for key storage. This setting requires you to set `AzureWebJobsSecretStorageType` to `keyvault`.

The `AzureWebJobsSecretStorageKeyVaultUri` value should be the full value of **Vault URI** displayed in the **Key Vault overview** tab, including `https://`.

The vault must have an access policy corresponding to the system-assigned managed identity of the hosting resource. The access policy should grant the identity the following secret permissions: `Get`,`Set`, `List`, and `Delete`. <br/>When your functions run locally, the developer identity is used, and settings must be in the [local.settings.json file](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>).

|Key|Sample value|
|---|------------|
|AzureWebJobsSecretStorageKeyVaultUri|`https://<VAULT_NAME>.vault.azure.net`|

> **Important**
>  Secrets aren't scoped to individual function apps through the `AzureWebJobsSecretStorageKeyVaultUri` setting. If multiple function apps are configured to use the same Key Vault they share the same secrets, potentially leading to key collisions or overwrites. To avoid unintended behavior, we recommend that you use a separate Key Vault instance for each function app.

To learn more, see [Manage Key Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-functions/function-keys-how-to#manage-key-storage).

## AzureWebJobsSecretStorageSas

A Blob Storage SAS URL for a second storage account used for key storage. By default, Functions uses the account set in `AzureWebJobsStorage`. When using this secret storage option, make sure that `AzureWebJobsSecretStorageType` isn't explicitly set or is set to `blob`. To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

|Key|Sample value|
|--|--|
|AzureWebJobsSecretStorageSas| `<BLOB_SAS_URL>` |
