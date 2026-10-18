---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and manage function apps in the Flex Consumption plan - Configure deployment settings

[← Configure virtual network integration - Troubleshoot network performance](<11_Configure_virtual_network_integrat.md>) · [Configure instance memory →](<13_Configure_instance_memory.md>) · section 12/19 of [Create and manage function apps in the Flex Consumption plan](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/19)** - Learn how to create function apps hosted in the Flex Consumption plan in Azure Functions and how to modify specific settings for an existing function app.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the Flex Consumption plan, an Azure Blob Storage container holds the deployment package with your app's code. By default, deployments use the same storage account (`AzureWebJobsStorage`) and connection string that the Functions runtime uses to maintain your app. The `DEPLOYMENT_STORAGE_CONNECTION_STRING` application setting stores the connection string. However, you can designate a blob container in a separate storage account as the deployment source for your code. You can also change the authentication method used to access the container.

A customized deployment source should meet these criteria:

- The storage account must already exist.
- The container to use for deployments must also exist.
- When more than one app uses the same storage account, each app should have its own deployment container. Using a unique container for each app prevents deployment packages from being overwritten, which would happen if apps shared the same container.

When you configure deployment storage authentication, keep these considerations in mind:

- As a security best practice, use managed identities when connecting to Azure Storage from your apps. For more information, see [Connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).
- When you use a connection string to connect to the deployment storage account, the application setting that contains the connection string must already exist.
- When you use a user-assigned managed identity, you link the provided identity to the function app. You also assign the `Storage Blob Data Contributor` role scoped to the deployment storage account to the identity.
- When you use a system-assigned managed identity, you create an identity when a valid system-assigned identity doesn't already exist in your app. When a system-assigned identity exists, you assign the `Storage Blob Data Contributor` role scoped to the deployment storage account to the identity.

To configure deployment settings when you create your function app in the Flex Consumption plan:

**Azure CLI**

Use the [`az functionapp create`] command and supply these extra options that customize deployment storage:

| Parameter | Description |
| --- | --- |
| `--deployment-storage-name` | The name of the deployment storage account. |
| `--deployment-storage-container-name` | The name of the container in the account to contain your app's deployment package. |
| `--deployment-storage-auth-type`| The authentication type to use for connecting to the deployment storage account. Accepted values include `StorageAccountConnectionString`, `UserAssignedIdentity`, and `SystemAssignedIdentity`. |
| `--deployment-storage-auth-value` | When using  `StorageAccountConnectionString`, set this parameter to the name of the application setting that contains the connection string to the deployment storage account. When you set `UserAssignedIdentity`, set this parameter to the name of the resource ID of the identity you want to use. |

This example creates a function app in the Flex Consumption plan with a separate deployment storage account and user assigned identity:

```azurecli
az functionapp create --resource-group <RESOURCE_GROUP> --name <APP_NAME> --storage-account <STORAGE_NAME> --runtime dotnet-isolated --runtime-version 8.0 --flexconsumption-location "<REGION>" --deployment-storage-name <DEPLOYMENT_ACCOUNT_NAME> --deployment-storage-container-name <DEPLOYMENT_CONTAINER_NAME> --deployment-storage-auth-type UserAssignedIdentity --deployment-storage-auth-value <MI_RESOURCE_ID>
```

**Azure portal**

You can't currently configure deployment storage when creating your app in the Azure portal. To configure deployment storage during app creation, use Azure CLI to create your app.

You can use the portal to modify the deployment settings of an existing app, as detailed in the next section.

**Visual Studio Code**

You can't currently configure deployment storage when creating your app in Azure using Visual Studio Code.

---

You can also modify the deployment storage configuration for an existing app.

**Azure CLI**

Use the [`az functionapp deployment config set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/config#az-functionapp-deployment-config-set) command to modify the deployment storage configuration.

```azurecli
az functionapp deployment config set --resource-group <RESOURCE_GROUP> --name <APP_NAME> --deployment-storage-name <DEPLOYMENT_ACCOUNT_NAME> --deployment-storage-container-name <DEPLOYMENT_CONTAINER_NAME>
```

**Azure portal**

1. In your function app page in the [Azure portal], expand **Settings** in the left menu and select **Deployment settings**.

1. Under **Application package location**, select an existing **Storage account** and then select an existing empty **container** in the account.

1. Under **Storage authentication**, select your preferred authentication type:

    - When you select **Connection string**, select the name of the app setting that contains the connection string for the deployment storage account.

    - When you select **User assigned identity**, select the identity you want to use.

1. Select **Save** to update the app.

**Visual Studio Code**

You can't currently configure deployment storage for your app in Azure by using Visual Studio Code.

---
