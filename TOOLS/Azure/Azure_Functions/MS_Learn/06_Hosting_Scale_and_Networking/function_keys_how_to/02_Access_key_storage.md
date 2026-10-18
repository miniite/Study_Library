---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/function_keys_how_to/02_Access_key_storage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with access keys in Azure Functions - Access key storage

[← Access key types](<01_Access_key_types.md>) · [Call endpoints with access keys →](<03_Call_endpoints_with_access_keys.md>) · section 2/5 of [Work with access keys in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about access keys in Azure Functions, including how to get and renew keys and how to use access keys when calling function endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/function-keys-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a name="manage-key-storage"></a>

Your function app in Azure stores keys and encrypts them at rest. By default, the `AzureWebJobsStorage` setting stores keys in a Blob storage container in the provided account. Use the [`AzureWebJobsSecretStorageType`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobssecretstoragetype>) setting to override this default behavior and store keys in one of these alternate locations:

> **Important**
> Access keys are part of your app's secret store and have their own lifecycle, independent of the functions they protect. Deleting a function doesn't delete or rotate the keys held in the secret store. Because a key's storage location is derived from the app name, recreating a function with the same name reuses the previously stored keys instead of generating new ones. This behavior applies to all secret storage providers, including Blob storage and Key Vault. Deleting and recreating a function isn't a substitute for key rotation: to revoke a key when a credential is exposed or you're removing someone's access, you must explicitly rotate or delete it, as described in [Renew or create access keys](#renew-or-create-access-keys).

| Location | Value | Description | 
| --------- | --------- | --------- |
| A second storage account | `blob` | Stores keys in Blob storage in a storage account that's different from the one used by the Functions runtime. The specific account and container used are defined by a shared access signature (SAS) URL set in the [`AzureWebJobsSecretStorageSas`](<../../11_Reference/functions_app_settings/09_AzureWebJobsSecretStorageKeyVaultU.md#azurewebjobssecretstoragesas>) setting. You must maintain the `AzureWebJobsSecretStorageSas` setting when the SAS URL changes. |
| [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) | `keyvault` | Stores keys in the key vault set in [`AzureWebJobsSecretStorageKeyVaultUri`](<../../11_Reference/functions_app_settings/09_AzureWebJobsSecretStorageKeyVaultU.md#azurewebjobssecretstoragekeyvaulturi>). |
| File system | `files` | Keys are persisted on the local file system. File system storage isn't recommended. |
| Kubernetes Secrets | `kubernetes` | Stores keys in the resource set in [`AzureWebJobsKubernetesSecretName`](<../../11_Reference/functions_app_settings/07_AzureWebJobsKubernetesSecretName.md#azurewebjobskubernetessecretname>). Supported only when your function app is deployed to Kubernetes. The [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) generates the values automatically when you use it to deploy your app to a Kubernetes cluster. [Immutable secrets](https://kubernetes.io/docs/concepts/configuration/secret/#secret-immutable) aren't supported. |
| Azure Container Apps secrets | `containerapps` | Keys are stored in the Azure Container Apps secrets store, which is the internal secrets management system for Container Apps. Supported only when your function app is deployed to Azure Container Apps. For information, see [Configure the Container Apps secret store](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-secrets-host-keys#configure-the-container-apps-secret-store). |

When you use Key Vault for key storage, the app settings you need depend on how the app authenticates to Key Vault: a system-assigned managed identity, a user-assigned managed identity, or an app registration.

| Setting name | System-assigned | User-assigned | App registration | 
| --- | --- | --- | --- |
| [`AzureWebJobsSecretStorageKeyVaultUri`](<../../11_Reference/functions_app_settings/09_AzureWebJobsSecretStorageKeyVaultU.md#azurewebjobssecretstoragekeyvaulturi>) | Yes | Yes | Yes |
| [`AzureWebJobsSecretStorageKeyVaultClientId`](<../../11_Reference/functions_app_settings/07_AzureWebJobsKubernetesSecretName.md#azurewebjobssecretstoragekeyvaultclientid>) | No | Yes | Yes |
| [`AzureWebJobsSecretStorageKeyVaultClientSecret`](<../../11_Reference/functions_app_settings/07_AzureWebJobsKubernetesSecretName.md#azurewebjobssecretstoragekeyvaultclientsecret>) | No | No | Yes |
| [`AzureWebJobsSecretStorageKeyVaultTenantId`](<../../11_Reference/functions_app_settings/08_AzureWebJobsSecretStorageKeyVaultN.md#azurewebjobssecretstoragekeyvaulttenantid>) | No | No | Yes |

> **Important**
>  Secrets aren't scoped to individual function apps through the `AzureWebJobsSecretStorageKeyVaultUri` setting. If multiple function apps are configured to use the same Key Vault they share the same secrets, potentially leading to key collisions or overwrites. To avoid unintended behavior, we recommend that you use a separate Key Vault instance for each function app.
