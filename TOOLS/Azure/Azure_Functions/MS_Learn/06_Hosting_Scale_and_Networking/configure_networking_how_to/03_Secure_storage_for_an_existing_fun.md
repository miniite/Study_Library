---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/configure_networking_how_to/03_Secure_storage_for_an_existing_fun"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to use a secured storage account with Azure Functions - Secure storage for an existing function app

[← Secure storage during function app creation](<02_Secure_storage_during_function_app.md>) · [overview ↑](<_index.md>) · section 3/3 of [How to use a secured storage account with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to use a secured storage account in a virtual network as the default storage account for a function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you have an existing function app, you can directly configure networking on the storage account being used by the app. However, this process results in your function app being down while you configure networking and while your function app restarts.

To minimize downtime, you can instead swap-out an existing storage account for a new, secured storage account.

### 1. Enable virtual network integration

As a prerequisite, you need to enable virtual network integration for your function app:

1. Choose a function app with a storage account that doesn't have service endpoints or private endpoints enabled.

1. [Enable virtual network integration](<../functions_networking_options/_index.md>) for your function app.

### 2. Create a secured storage account

Set up a secured storage account for your function app:

1. [Create a second storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create). This storage account is the secured storage account for your function app to use instead of its original unsecured storage account. You can also use an existing storage account not already being used by Functions.

1. Save the connection string for this storage account to use later. 

1. [Create a file share](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/files/storage-how-to-create-file-share#create-a-file-share) in the new storage account. For your convenience, you can use the same file share name from your original storage account. Otherwise, if you use a new file share name, you must update your app setting.

1. Secure the new storage account in one of the following ways:

    * [Create a private endpoint](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-private-endpoints#creating-a-private-endpoint). As you set up your private endpoint connection, create private endpoints for the `file`, `blob` and `table` subresources. For Durable Functions, you must also make `queue` subresources accessible through private endpoints. If you're using a custom or on-premises Domain Name System (DNS) server, [configure your DNS server](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-private-endpoints#dns-changes-for-private-endpoints) to resolve to the new private endpoints.

    * [Restrict traffic to specific subnets](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-network-security#grant-access-from-a-virtual-network). Ensure your function app is network integrated with an allowed subnet and that the subnet has only one of these service endpoints defined: 
        * `Microsoft.Storage`: use when your app is in the same region as your virtual network.
        * `Microsoft.Storage.Global`:  use when your app is in a different region than your virtual network. 

1. Copy the file and blob content from the current storage account used by the function app to the newly secured storage account and file share. [AzCopy](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-use-azcopy-blobs-copy) and [Azure Storage Explorer](https://techcommunity.microsoft.com/blog/azuredevcommunityblog/azure-tips-and-tricks---how-to-move-azure-storage-blobs-between-containers/3545304) are common methods. If you use Azure Storage Explorer, you might need to allow your client IP address access to your storage account's firewall.

Now you're ready to configure your function app to communicate with the newly secured storage account.

### 3. Enable application and configuration routing

> **Note**
> These configuration steps are required only for the [Elastic Premium](<../functions_premium_plan/_index.md>) and [Dedicated (App Service)](<../dedicated_plan.md>) hosting plans.
> The [Flex Consumption plan](<../flex_consumption_plan/_index.md>) doesn't require site settings to configure networking.

You're now ready to route your function app's traffic to go through the virtual network:

1. Enable [application routing](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration#application-routing) to route your app's traffic to the virtual network:

    1. In your function app, expand **Settings**, and then select **Networking**. In the **Networking** page, under **Outbound traffic configuration**, select the subnet associated with your virtual network integration.

    1. In the new page, under **Application routing**, select **Outbound internet traffic**.

1. If your app uses an Azure Files share, enable [content share routing](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-vnet-integration#content-share) by selecting **Content storage** under **Configuration routing**. This allows your app to communicate with Azure Files using the virtual network.

> **Note**
> You must take special care when routing to the content share in a storage account shared by multiple function apps in the same plan. For more information, see [Consistent routing through virtual networks](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#consistent-routing-through-virtual-networks) in the Storage considerations article.

### 4. Update application settings

Finally, you need to update your application settings to point to the new secure storage account:

1. In your function app, expand **Settings**, and then select **Environment variables**.
1. In the **App settings** tab, update the following settings by selecting each setting, editing it, and then selecting **Apply**:

    | Setting name | Value | Comment |
    |----|----|----|
    | [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>)| Storage connection string | Use the connection string for your new secured storage account, which you saved earlier. |
    | [`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`](<../../11_Reference/functions_app_settings/_index.md>) | Storage connection string | Use the connection string for your new secured storage account, which you saved earlier. Only relevant if your app is using Azure Files. |
    | [`WEBSITE_CONTENTSHARE`](<../../11_Reference/functions_app_settings/_index.md>) | File share | Use the name of the file share created in the secured storage account where the project deployment files reside. Only relevant if your app is using Azure Files. |

1. Select **Apply**, and then **Confirm** to save the new application settings in the function app. This causes the function app to restart.

After the function app finishes restarting, it connects to the secured storage account.

## Next steps

> [!div class="nextstepaction"]
> [Azure Functions networking options](<../functions_networking_options/_index.md>)
