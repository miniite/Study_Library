---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Package-based deployment for Azure Functions - Run functions from the deployment package

[← Deploy by using an Azure Resource Manager template](<06_Deploy_by_using_an_Azure_Resource.md>) · [Deployment customization →](<08_Deployment_customization.md>) · section 7/10 of [Package-based deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how to create and deploy a package file and run your Azure Functions directly from the package.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push](https://learn.microsoft.com/en-us/azure/azure-functions/deployment-zip-push); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Running directly from the deployment package skips copying files into the `wwwroot` directory. Instead, the Functions runtime mounts the package as a read-only `wwwroot` directory. This approach:

- Reduces file copy locking issues.
- Verifies the files that are running in your app.
- Improves Azure Resource Manager deployment performance.
- Can reduce cold-start time, particularly for JavaScript apps with large npm package trees.

### Flex Consumption package configuration

Flex Consumption apps run from a package by default. Don't add the `WEBSITE_RUN_FROM_PACKAGE` app setting. Deployment settings, including the storage container and its authentication method, are properties of the function app resource. For more information, see [Deployment](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/07_Deployment.md#deployment>).

### Premium and Dedicated package configuration

Set `WEBSITE_RUN_FROM_PACKAGE` to `1` to run directly from the locally deployed package. The runtime stores the package in the `c:\home\data\SitePackages` folder on Windows or `/home/data/SitePackages` folder on Linux.

### Consumption package configuration

The supported `WEBSITE_RUN_FROM_PACKAGE` value depends on the operating system:

| Operating system | Value | Behavior |
| --- | --- | --- |
| Windows | `1` | The app runs from a package in the `c:\home\data\SitePackages` folder. |
| Linux | `<URL>` | The app runs from the package at the specified URL. Use a private Azure Blob Storage container accessed by using a managed identity. |

> **Important**
> Function apps still running the [end-of-life v3 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-versions#retired-versions) on Linux in a Consumption plan stop running after September 30, 2026. To avoid service disruption, [migrate your app to the v4 runtime](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migrate-version-3-version-4).
>
> The option to host function apps on Linux in a Consumption plan is retiring on 30 September 2028. The Linux Consumption plan isn't getting any new features or [language versions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/supported-languages). Apps running on Windows in a Consumption plan aren't currently affected. [Migrate your apps to the Flex Consumption plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/migration/migrate-plan-consumption-to-flex) before the retirement date.

### Package deployment considerations

Keep these requirements and limitations in mind when you deploy and run your function app from a package:

- The package must use .zip format. Tar and gzip formats aren't supported.
- The maximum package size is 1 GB. The deployment uses temporary storage when it unpacks project files, so the app must also have enough temporary storage. The Consumption plan provides [500 MB of temporary storage per plan](<../../01_Overview_and_Resources/functions_scale/06_Service_limits.md#service-limits>).
- When you run from a package, files in `wwwroot` are read-only, including in the Azure portal.
- You can't use the local cache when running from a package.
- Don't set `WEBSITE_RUN_FROM_PACKAGE` when you request a remote build. Instead, set `SCM_DO_BUILD_DURING_DEPLOYMENT=true`. On Linux, also set `ENABLE_ORYX_BUILD=true`.
- `WEBSITE_RUN_FROM_PACKAGE` doesn't work with MSDeploy. Use zip deployment instead.

### Add the WEBSITE_RUN_FROM_PACKAGE setting

There are several ways that you can add, update, and delete function app settings:

- [In the Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-how-to-use-azure-function-app-settings#settings)
- [By using the Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/appsettings#az-functionapp-config-appsettings-set)
- [By using Azure PowerShell](https://learn.microsoft.com/en-us/powershell/module/az.functions/update-azfunctionappsetting)

Changes to function app settings require your function app to be restarted.

### Run from a package uploaded by zip deployment

Set `WEBSITE_RUN_FROM_PACKAGE` to `1` before you deploy the package. The zip deployment API copies the package to the `SitePackages` folder instead of extracting its contents to `wwwroot`. The deployment also creates a *packagename.txt* file that identifies the package to mount. After the app restarts, the package mounts as the read-only `wwwroot` directory. Linux Consumption apps don't support this setting value and must instead [run from an external package URL](#run-from-an-external-package-url).

When deployment restarts the app, currently running function executions terminate. For information about writing functions that handle restarts safely, see [Write functions to be stateless](<../../07_Security_Monitoring_and_Troubleshooting/performance_reliability/03_Write_functions_to_be_stateless.md#write-functions-to-be-stateless>).

### Run from an external package URL

Use an external package URL when you need to manage package storage yourself. You need this option to run a locally built package on a Linux Consumption app. It's not supported on Flex Consumption.

> **Note**
> You can't change an existing function app that uses `WEBSITE_RUN_FROM_PACKAGE=1` to run from an external package URL. To use an external package URL, create a new function app and set `WEBSITE_RUN_FROM_PACKAGE` to the package URL.

Use a private Blob Storage container and grant the function app's managed identity access to the package. Use managed identity because SAS tokens expire and require maintenance. Whenever you publish an updated package, you must [manually sync triggers](<../functions_deployment_technologies/03_Key_concepts.md#trigger-syncing>). If you update the package in place without changing its URL, restart the function app before you sync triggers.

### Manually upload a package to Azure Blob Storage

1. Create a .zip deployment package.

1. In the [Azure portal](https://portal.azure.com), go to your storage account.

1. Under **Data storage**, select **Containers**, and then create or select a private container.

1. Upload the package to the container.

1. Select the uploaded blob and copy its URL. If you don't use a managed identity, generate a SAS URL instead.

1. In your function app, expand **Settings**, select **Environment variables**, and then select **Add** on the **App settings** tab.

1. Add a setting named `WEBSITE_RUN_FROM_PACKAGE` with the package URL as its value.

1. Apply the changes, restart the app, and [manually sync triggers](<../functions_deployment_technologies/03_Key_concepts.md#trigger-syncing>).

### Fetch a package from Azure Blob Storage by using a managed identity

You can configure Azure Blob Storage to [authorize requests with Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory?toc=%2fazure%2fstorage%2fblobs%2ftoc.json). This configuration means that instead of generating a SAS key with an expiration, you can instead rely on the application's [managed identity](https://learn.microsoft.com/en-us/azure/app-service/overview-managed-identity).

By default, the app's system-assigned identity is used. If you wish to specify a user-assigned identity, you can set the `WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID` app setting to the resource ID of that identity. The setting can also accept `SystemAssigned` as a value, which is equivalent to omitting the setting.

To enable the package to be fetched using the identity:

1. Ensure that the blob is [configured for private access](https://learn.microsoft.com/en-us/azure/storage/blobs/anonymous-read-access-configure#set-the-anonymous-access-level-for-a-container).

1. Grant the identity the [Storage Blob Data Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#storage-blob-data-reader) role with scope over the package blob. See [Assign an Azure role for access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access) for details on creating the role assignment.

1. Set the `WEBSITE_RUN_FROM_PACKAGE` application setting to the blob URL of the package. This URL is usually of the form `https://<storage-account-name>.blob.core.windows.net/<container-name>/<path-to-package>` or similar.

1. If you wish to specify a user-assigned identity, you can set the `WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID` app setting to the resource ID of that identity. The setting can also accept *SystemAssigned* as a value, although this is the same as omitting the setting altogether. A resource ID is a standard representation for a resource in Azure. For a user-assigned managed identity, that is going to be `/subscriptions/subid/resourcegroups/rg-name/providers/Microsoft.ManagedIdentity/userAssignedIdentities/identity-name`. The resource ID of a user-assigned managed identity can be obtained in the **Settings** > **Properties** > **ID for the user assigned managed identity**.
