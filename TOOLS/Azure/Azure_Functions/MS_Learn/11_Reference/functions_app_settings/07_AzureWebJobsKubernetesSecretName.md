---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference/functions_app_settings/07_AzureWebJobsKubernetesSecretName"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/11_Reference"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# App settings reference for Azure Functions - AzureWebJobsKubernetesSecretName

[← AzureWebJobsFeatureFlags](<06_AzureWebJobsFeatureFlags.md>) · [AzureWebJobsSecretStorageKeyVaultName →](<08_AzureWebJobsSecretStorageKeyVaultN.md>) · section 7/30 of [App settings reference for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/30)** - Reference documentation for the Azure Functions app settings or environment variables used to configure functions apps.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-app-settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Indicates the Kubernetes Secrets resource used for storing keys. Supported only when running in Kubernetes. 

|Key|Sample value|
|---|------------|
|AzureWebJobsKubernetesSecretName|`<SECRETS_RESOURCE>`|

Considerations when you use a Kubernetes Secrets resource:

- You must also set `AzureWebJobsSecretStorageType` to `kubernetes`. When `AzureWebJobsKubernetesSecretName` isn't set, the repository is considered read only. In this case, the values must be generated before deployment. 
- The [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) generates the values automatically when deploying to Kubernetes.
- [Immutable secrets](https://kubernetes.io/docs/concepts/configuration/secret/#secret-immutable) aren't supported and using them results in runtime errors.

To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

## AzureWebJobsSecretStorageKeyVaultClientId

The client ID of the user-assigned managed identity or the app registration used to access the vault where keys are stored. This setting requires you to set `AzureWebJobsSecretStorageType` to `keyvault`. Supported in version 4.x and later versions of the Functions runtime.

|Key|Sample value|
|---|------------|
|AzureWebJobsSecretStorageKeyVaultClientId|`<CLIENT_ID>`|

To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).

## AzureWebJobsSecretStorageKeyVaultClientSecret

The secret for client ID of the user-assigned managed identity or the app registration used to access the vault where keys are stored. This setting requires you to set `AzureWebJobsSecretStorageType` to `keyvault`. Supported in version 4.x and later versions of the Functions runtime.

|Key|Sample value|
|---|------------|
|AzureWebJobsSecretStorageKeyVaultClientSecret|`<CLIENT_SECRET>`|

To learn more, see [Manage key storage](<../../06_Hosting_Scale_and_Networking/function_keys_how_to/_index.md>).
