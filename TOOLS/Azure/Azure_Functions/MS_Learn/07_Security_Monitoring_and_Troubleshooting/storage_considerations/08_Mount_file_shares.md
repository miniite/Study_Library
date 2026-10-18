---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/storage_considerations/08_Mount_file_shares"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage considerations for Azure Functions - Mount file shares

[← Create an app without Azure Files](<07_Create_an_app_without_Azure_Files.md>) · [overview ↑](<_index.md>) · section 8/8 of [Storage considerations for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn about the storage requirements of Azure Functions and about encrypting stored data, including important considerations for your function app instances.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_This functionality is available only when running on Linux._

You can mount Azure Files shares to your Linux function apps, which you can use to access existing files, machine learning models, or large binaries in your functions. For conceptual guidance on choosing between storage mounts, bindings, and external databases, see [Choose a file access strategy for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/concept-file-access-options).

Flex Consumption supports only Server Message Block (SMB) Azure Files mounts.

Use the following command to mount an existing share to your Linux function app.

**Azure CLI**

[az webapp config storage-account add](https://learn.microsoft.com/en-us/cli/azure/webapp/config/storage-account#az-webapp-config-storage-account-add)

In this command, `share-name` is the name of the existing Azure Files share. `custom-id` can be any string that uniquely defines the share when mounted to the function app. Also, `mount-path` is the path from which the share is accessed in your function app. `mount-path` must be in the format `/dir-name`, and it can't start with `/home`.

For a complete example, see [Create a Python function app and mount an Azure Files share](https://github.com/Azure-Samples/azure-cli-samples/tree/master/azure-functions/functions-cli-mount-files-storage-linux). 

**Azure PowerShell**

[New-AzWebAppAzureStoragePath](https://learn.microsoft.com/en-us/powershell/module/az.websites/new-azwebappazurestoragepath)

In this command, `-ShareName` is the name of the existing Azure Files share. `-MountPath` is the path from which the share is accessed in your function app. `-MountPath` must be in the format `/dir-name`, and it can't start with `/home`. After you create the path, use the `-AzureStoragePath` parameter of [Set-AzWebApp](https://learn.microsoft.com/en-us/powershell/module/az.websites/set-azwebapp) to add the share to the app.

For a complete example, see [Create a serverless Python function app and mount file share](<../../02_Quickstarts_and_Samples/create_resources_azure_powershell.md#create-a-serverless-python-function-app-and-mount-file-share>). 

---

For Functions on Azure Container Apps, configure an Azure Files volume on the container app. For more information, see [Use storage mounts in Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/storage-mounts).

Storage mounts aren't supported on the Consumption plan.

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

## Related articles

- [Azure Functions scale and hosting](<../../01_Overview_and_Resources/functions_scale/_index.md>)
- [How to troubleshoot storage-related issues](<../functions_recover_storage_account/_index.md>)

[listKeys operation]: /rest/api/storagerp/storage-accounts/list-keys
