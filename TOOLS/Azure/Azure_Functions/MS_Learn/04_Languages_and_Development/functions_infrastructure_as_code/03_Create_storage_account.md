---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_infrastructure_as_code/03_Create_storage_account"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate resource deployment for your function app in Azure Functions - Create storage account

[← Prerequisites](<02_Prerequisites.md>) · [Create Application Insights →](<04_Create_Application_Insights.md>) · section 3/17 of [Automate resource deployment for your function app in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/17)** - Learn how to build, validate, and use a Bicep file or an Azure Resource Manager template to deploy your function app and related Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code](https://learn.microsoft.com/en-us/azure/azure-functions/functions-infrastructure-as-code); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All function apps require an Azure storage account. You need a general-purpose account that supports blobs, tables, queues, and files. For more information, see [Azure Functions storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).

> **Important**
> The storage account is used to store important app data, sometimes including the application code itself. You should limit access from other apps and users to the storage account.

This example section creates a Standard general-purpose v2 storage account: 

**Bicep**

```bicep
resource storageAccount 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    supportsHttpsTrafficOnly: true
    defaultToOAuthAuthentication: true
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
  }
}
```
For more context, see the complete [main.bicep](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-linux-consumption/main.bicep#L37) file in the templates repository.
For more context, see the complete [storage-PrivateEndpoint.bicep](https://github.com/Azure-Samples/functions-quickstart-dotnet-azd/blob/main/infra/app/storage-PrivateEndpoint.bicep) file in the sample repository.

**ARM template**

```json
"resources": [
  {
    "type": "Microsoft.Storage/storageAccounts",
    "apiVersion": "2023-05-01",
    "name": "[parameters('storageAccountName')]",
    "location": "[parameters('location')]",
    "kind": "StorageV2",
    "sku": {
      "name": "Standard_LRS"
    },
    "properties": {
      "supportsHttpsTrafficOnly": true,
      "defaultToOAuthAuthentication": true,
      "allowBlobPublicAccess": false,
      "minimumTlsVersion": "TLS1_2"
    }
  }
]
```

For more context, see the complete [azuredeploy.json](https://github.com/Azure-Samples/function-app-arm-templates/blob/main/function-app-linux-consumption/azuredeploy.json#L77) file in the templates repository.

---

The function app needs a connection to this storage account. Configure this connection by using the `AzureWebJobsStorage` setting. For more information, see [Application configuration](#application-configuration).

> **Tip**
> For better security, add `allowSharedKeyAccess: false` to your storage account properties and use managed identity-based connections instead of connection strings. The Flex Consumption plan examples in this article use this approach, including the `AzureWebJobsStorage__*` identity-based settings and a system-assigned managed identity. For more information, see [Connecting to host storage with an identity](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

> **Tip**
> For better security, set `allowSharedKeyAccess` to `false` on your storage account and use managed identity-based connections instead of connection strings. For more information, see [Connecting to host storage with an identity](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

> **Important**
> The Elastic Premium and Consumption plans use Azure Files for content sharing, and Azure Files doesn't currently support managed identity-based connections. This limitation means these plans require shared key access to the storage account, so don't set `allowSharedKeyAccess` to `false`. When you must use connection strings, store them in Azure Key Vault and use [Key Vault references](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) in your app settings instead of storing keys directly. If you want to remove the Azure Files dependency, see [Create an app without Azure Files](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/07_Create_an_app_without_Azure_Files.md#create-an-app-without-azure-files>).

### Deployment storage container

To deploy to an app running in the Flex Consumption plan, you need a container in Azure Blob Storage as the deployment source. You can use either the default storage account or specify a separate storage account. For more information, see [Configure deployment settings](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>). 

You must configure this deployment account when you create your app, including the specific container used for deployments. To learn more about configuring deployments, see [Deployment sources](#deployment-sources).

This example shows how to create a container in the storage account:

**Bicep**

This example shows how to use the [AVM for storage accounts](https://github.com/Azure/bicep-registry-modules/tree/main/avm/res/storage/storage-account) to create the blob storage container along with the storage account. For the snippet in context, see [this deployment example](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/IaC/bicep/main.bicep#L133).

**ARM template**

For the snippet in context, see [this deployment example](https://github.com/Azure-Samples/azure-functions-flex-consumption-samples/blob/main/IaC/armtemplate/azuredeploy.json#L121).

---

[Configure other deployment settings with the app itself](#deployment-sources). 

### Enable storage logs

Because the storage account is used for important function app data, monitor the account for modification of that content. To monitor your storage account, configure Azure Monitor resource logs for Azure Storage. In this example section, a Log Analytics workspace named `myLogAnalytics` is used as the destination for these logs. 

**Bicep**

```bicep
resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' existing = {
  name:'default'
  parent:storageAccountName
}

resource storageDataPlaneLogs 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  name: '${storageAccountName}-logs'
  scope: blobService
  properties: {
    workspaceId: myLogAnalytics.id
    logs: [
      {
        category: 'StorageWrite'
        enabled: true
      }
    ]
    metrics: [
      {
        category: 'Transaction'
        enabled: true
      }
    ]
  }
}
```

**ARM template**

```json
"resources": [
  {
    "type": "Microsoft.Insights/diagnosticSettings",
    "apiVersion": "2021-05-01-preview",
    "scope": "[format('Microsoft.Storage/storageAccounts/{0}/blobServices/default', parameters('storageAccountName'))]",
    "name": "[parameters('storageDataPlaneLogsName')]",
    "properties": {
        "workspaceId": "[resourceId('Microsoft.OperationalInsights/workspaces', parameters('myLogAnalytics'))]",
        "logs": [
          {
            "category": "StorageWrite",
            "enabled": true
          }
        ],
        "metrics": [
          {
            "category": "Transaction",
            "enabled": true
          }
        ]
    }
  }
]
```

---

You can use the same workspace for the Application Insights resource defined later. For more information, including how to work with these logs, see [Monitoring Azure Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/monitor-blob-storage).
