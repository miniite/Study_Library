---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Define connections

[← Authentication methods](<02_Authentication_methods.md>) · [Grant permissions to an identity →](<04_Grant_permissions_to_an_identity.md>) · section 3/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

At runtime, your function app accesses connection information as environment variables from these locations:

| Environment | Where settings are stored |
| --- | --- |
| **Azure** | [Application settings](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>) (encrypted at rest) |
| **Local development** | [local.settings.json](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) (optionally encrypted) |

In both environments, settings are exposed to your code as environment variables. The specific settings you need depend on both the [connection type](#connection-categories) and the [authentication method](#authentication-methods) you choose.
*[variant: functions-auth-identity]*

When you use Microsoft Entra authentication to connect to an Azure service, the specific app settings you use depend on the connected service and whether you're using a system-assigned or user-assigned identity to authenticate the connection.

The identities that you use for your connections must have permissions to perform the intended actions. For most Azure services, this requirement means you need to [assign a role in Azure RBAC](https://learn.microsoft.com/en-us/azure/azure-functions/../role-based-access-control/role-assignments-steps), using either built-in or custom roles that provide those permissions. To learn more, see [Grant permissions to an identity](#grant-permissions-to-an-identity). 

Keep these considerations in mind when using identity-based connections: 

+ In a Functions-hosted app, identity-based connections use a [managed identity](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/overview-managed-identity). The system-assigned identity, which is specific to your app, is used by default. However, user-assigned identities, which also require the `*__credential` and `*__clientID` properties, are more flexible and recommended.    

+ When your app runs in other contexts, such as local development, your developer identity is used instead. For more information, see the [local development](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>) article.

+ Identity-based connections are only supported on version 4.x and later of the Functions runtime. If you're running a legacy C# app on version 1.x of the Functions runtime, you must first [migrate to version 4.x](<../../10_Migration_Guides/migrate_version_1_version_4/_index.md>).

**Host required**

You can configure your function app to use an identity instead of a connection string when connecting to the default storage account (`AzureWebJobsStorage`) and other host-required connections. 

Managed identity support for `AzureWebJobsStorage` varies by hosting plan:

| Hosting plan | MI for host storage | Azure Files requirement | Recommendation |
| --- | --- | --- | --- |
| [Flex Consumption](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) | Full support | None (no Azure Files) | Recommended for MI |
| [Dedicated (App Service)](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) | Full support | None (no dynamic scaling) | Full MI, no workaround needed |
| [Consumption](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) | Blobs, queues, tables | Key Vault or remove Azure Files | Store `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` in Key Vault |
| [Elastic Premium](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) | Blobs, queues, tables | Key Vault or remove Azure Files | Store `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` in Key Vault |

Before using managed identities for host-required connections, consider these limitations:

+ For Consumption and Premium plans, implement one of these workarounds for Azure Files:
    + Store only the `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` connection string in Key Vault, which is the next most secure option.
    + Create a Consumption or Premium plan app that runs without Azure Files. There are performance impacts when running without Azure Files. For more information, see [Create an app without Azure Files](<../storage_considerations/07_Create_an_app_without_Azure_Files.md#create-an-app-without-azure-files>).
+ These triggers rely on `AzureWebJobsStorage` to run correctly: 
    + Azure Blob Storage
    + Azure Event Hubs
    + Durable Functions (by default)
    + Timer
  
    If your app uses any of these extensions, make sure its version also supports managed identities. 
+ `AzureWebJobsStorage` maintains deployment artifacts in server-side (remote) builds in a Linux Consumption plan. In this scenario, you must deploy and run your app from an [external deployment package](<../../08_Deployment_and_Integration/deployment_zip_push/07_Run_functions_from_the_deployment.md#run-from-an-external-package-url>).
+ Other components of your function app might reuse the `AzureWebJobsStorage` connection, which could include storage binding extensions or storage clients created using the Azure SDK. When using managed identities, create new application settings for these nonhost components, even when they support managed identities.  

These specific app settings define identity-based connections to both [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>) and [`APPLICATIONINSIGHTS_CONNECTION_STRING`](<../../11_Reference/functions_app_settings/_index.md>). For a storage account that uses the standard Azure DNS endpoints, set `AzureWebJobsStorage__accountName`. For a storage account in a sovereign cloud or that uses custom DNS, instead set the three service-specific URI settings.

| Setting | Description | 
| ---------- | ------------ | 
| [`AzureWebJobsStorage__accountName`](<../../11_Reference/functions_app_settings/_index.md>) | The name of the default storage account. Use this setting when the account uses standard Azure DNS endpoints. This syntax is unique to `AzureWebJobsStorage`. |
| [`AzureWebJobsStorage__blobServiceUri`](<../../11_Reference/functions_app_settings/_index.md>)| The URI for Blob Storage in the default storage account. Required for sovereign clouds or a custom storage DNS, such as: `https://mystorageaccount.blob.contoso.com`. `HTTPS` is required. |
| [`AzureWebJobsStorage__queueServiceUri`](<../../11_Reference/functions_app_settings/_index.md>) | The URI for Queue Storage in the default storage account. Required for sovereign clouds or a custom storage DNS, such as: `https://mystorageaccount.queue.contoso.com`. `HTTPS` is required.|
| [`AzureWebJobsStorage__tableServiceUri`](<../../11_Reference/functions_app_settings/_index.md>) | The URI for Table Storage in the default storage account. Required for sovereign clouds or a custom storage DNS, such as: `https://mystorageaccount.table.contoso.com`. `HTTPS` is required. |
| [`AzureWebJobsStorage__credential`](<../../11_Reference/functions_app_settings/_index.md>) |Set to `managedidentity` to use managed identity authentication. A managed identity must be available in the hosting environment.|
| [`AzureWebJobsStorage__clientId`](<../../11_Reference/functions_app_settings/_index.md>) or<br/>[`AzureWebJobsStorage__managedIdentityResourceId`](<../../11_Reference/functions_app_settings/_index.md>) | Returns a specific user-assigned identity used to obtain an access token for managed identity authentication. When neither is set, the system-assigned identity of the application is used. |
| [`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`](<../../11_Reference/functions_app_settings/_index.md>) | Enables connections to Application Insights using Microsoft Entra authentication. Set to either `Authorization=AAD` (system-assigned) or `ClientId=<YOUR_CLIENT_ID>;Authorization=AAD` (user-assigned). |

Because the double-underscore value (`__`) is interpreted at runtime as a colon (`:`), the series of settings are interpreted as properties of the `AzureWebJobsStorage` object. Choose the example that matches your storage account configuration.

#### Use standard Azure DNS endpoints for AzureWebJobsStorage

For a storage account that uses standard Azure DNS endpoints, use these app settings:

+ `AzureWebJobsStorage__accountName=<ACCOUNT_NAME>`
+ `AzureWebJobsStorage__credential=managedidentity`
+ `AzureWebJobsStorage__clientId=<MY_USER_ASSIGNED_IDENTITY_ID>`

At runtime, the host interprets these settings as a complex `AzureWebJobsStorage` setting:

```json
"AzureWebJobsStorage":
{
    "accountName": "<ACCOUNT_NAME>",
    "credential": "managedidentity",
    "clientId": "<MY_USER_ASSIGNED_IDENTITY_ID>"
}
```

#### Use custom DNS or sovereign cloud endpoints for AzureWebJobsStorage

For a storage account that uses custom DNS or is in a sovereign cloud, use these app settings:

+ `AzureWebJobsStorage__blobServiceUri=https://<ACCOUNT_NAME>.blob.contoso.com`
+ `AzureWebJobsStorage__queueServiceUri=https://<ACCOUNT_NAME>.queue.contoso.com`
+ `AzureWebJobsStorage__tableServiceUri=https://<ACCOUNT_NAME>.table.contoso.com`
+ `AzureWebJobsStorage__credential=managedidentity`
+ `AzureWebJobsStorage__clientId=<MY_USER_ASSIGNED_IDENTITY_ID>`

At runtime, the host interprets these settings as a complex `AzureWebJobsStorage` setting:

```json
"AzureWebJobsStorage":
{
    "blobServiceUri": "https://<ACCOUNT_NAME>.blob.contoso.com",
    "queueServiceUri": "https://<ACCOUNT_NAME>.queue.contoso.com",
    "tableServiceUri": "https://<ACCOUNT_NAME>.table.contoso.com",
    "credential": "managedidentity",
    "clientId": "<MY_USER_ASSIGNED_IDENTITY_ID>"
}
```

You must also grant permissions for the identity in the default storage account so that the host can connect with sufficient permissions to perform the required tasks. To learn how, see [Grant permissions to an identity](#grant-permissions-to-an-identity). 

**Bindings**

These binding extensions currently support identity-based connections:

| Binding extension  | Minimum extension package version (.NET) | Minimum [extension bundle version](<../../05_Triggers_and_Bindings/functions_bindings_register.md#extension-bundles>) |
|--------|-----------------|---------|
| [Azure Blob storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/_index.md>) |  5.0.0 | 3.3.0  |
| [Azure Cosmos DB (NoSQL API)][cosmosv4] | 4.0.0 | 4.0.2 |
| [Azure Event Grid](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>) | 3.3.0 | 3.3.0 |
| [Azure Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>) | 5.0.0 | 3.3.0 |
| [Azure Queues storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>) | 5.0.0 | 3.3.0 |
| [Azure Tables storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_table/_index.md>)<sup>*</sup>  | 1.0.0 | 3.3.0 |
| [Azure Service Bus](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/_index.md>) | 5.0.0 | 3.3.0 |
| [Azure SignalR](<../../05_Triggers_and_Bindings/functions_bindings_signalr_service/_index.md>) | 1.7.0 | 3.6.1 |
| [Azure SQL Database](<../../03_Tutorials/functions_identity_access_azure_sql_with_mana.md>) | 3.0.0 | 3.3.0 |
| [Durable Functions](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-configure-managed-identity) | 2.7.0 | 3.3.0 |

<sup>*</sup>Also supports the [Azure Cosmos DB Table API][cosmosv4]. 

For managed identities, the overall connection is made up of multiple individual settings, each prefixed with `<CONNECTION_NAME_PREFIX>`, which is unique to your binding-specific connection setting. `<CONNECTION_NAME_PREFIX>` is then used as the value of the `connection` property required by your specific service connection. 

The way that you compose a managed identity connection property depends on the kind of identity you are using:

| Identity type | Required connection properties |
| ----- | ----- | 
| System-assigned | `<CONNECTION_NAME_PREFIX>__credential=managedidentity`  |
| User-assigned (client ID) | `<CONNECTION_NAME_PREFIX>__credential=managedidentity`<br/>`<CONNECTION_NAME_PREFIX>__clientId=<CLIENT_ID>` |
| User-assigned (resource ID) | `<CONNECTION_NAME_PREFIX>__credential=managedidentity`<br/>`<CONNECTION_NAME_PREFIX>__managedIdentityResourceId=<RESOURCE_ID>` |

You need to include one or more of these settings when defining a managed identity connection for your binding, depending on the kind of identity:  

| Setting name |   Description |
|---|---|
| `<CONNECTION_NAME_PREFIX>__clientId` | Sets the specific user-assigned identity to use when obtaining an access token. Requires that `<CONNECTION_NAME_PREFIX>__credential`is set to `managedidentity`. The property accepts a client ID corresponding to a user-assigned identity assigned to the application. It's invalid to specify both a Resource ID and a client ID. If not specified, the system-assigned identity is used. This property is used differently in [local development scenarios](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>), when `credential` shouldn't be set. |
|  `<CONNECTION_NAME_PREFIX>__credential` | Defines how an access token is obtained for the connection. Use `managedidentity` for managed identity authentication. This value is only valid when a managed identity is available in the hosting environment. |
|  `<CONNECTION_NAME_PREFIX>__managedIdentityResourceId` | When `credential` is set to `managedidentity`, this property can be set to specify the resource Identifier to be used when obtaining a token. The property accepts a resource identifier corresponding to the resource ID of the user-defined managed identity. It's invalid to specify both a resource ID and a client ID. If neither are specified, the system-assigned identity is used. This property is used differently in [local development scenarios](<../../04_Languages_and_Development/functions_develop_local/03_Local_project_files.md#local-settings-file>), when `credential` shouldn't be set. |

Because the double-underscore value (`__`) is interpreted at runtime as a colon (`:`), the series of settings are interpreted as properties of the `<CONNECTION_NAME_PREFIX>` object. For example, consider these Azure Event Hubs extension settings:

+ `MyEventHubConnection__fullyQualifiedNamespace=<MY_EVENT_HUB_DNS>.servicebus.windows.net` 
+ `MyEventHubConnection__credential=managedidentity`
+ `MyEventHubConnection__clientId=<MY_USER_ASSIGNED_IDENTITY_ID>`

At runtime, these settings are collectively interpreted by the host as a single `MyEventHubConnection` setting like this:

```json
"MyEventHubConnection":
{
    "fullyQualifiedNamespace": "<MY_EVENT_HUB_DNS>.servicebus.windows.net",
    "credential": "managedidentity",
    "clientId": "<MY_USER_ASSIGNED_IDENTITY_ID>"
}
```

These other settings are required by specific binding extensions:

| Extension | Setting name | Description |
| ----- | ----- | ----- |
| Azure Blob Storage  |  `<CONNECTION_NAME_PREFIX>__blobServiceUri`<sup>*</sup> | The URI of the blob storage service to which you're connecting, such as `https://<STORAGE_ACCOUNT_NAME>.blob.core.windows.net`. For a Blob Storage trigger, you must also set `<CONNECTION_NAME_PREFIX>__queueServiceUri` to the Queue Storage URI of the same account, which is used to track [poison blobs]. | 
| Azure Cosmos DB | `<CONNECTION_NAME_PREFIX>__accountEndpoint` | The Azure Cosmos DB account endpoint URI, such as `https://<database_account_name>.documents.azure.com:443/`.|       
| Azure Event Hubs | `<CONNECTION_NAME_PREFIX>__fullyQualifiedNamespace` | The fully qualified namespace of the event hub, such as `<MY_EVENT_HUB_DNS>.servicebus.windows.net`. | 
| Azure Event Grid (output) | `<CONNECTION_NAME_PREFIX>__topicEndpointUri` | The topic endpoint used by the output binding to write to the topic, such as `https://<TOPIC_NAME>.centralus-1.eventgrid.azure.net/api/events`. |
| Azure Queue storage | `<CONNECTION_NAME_PREFIX>__queueServiceUri`<sup>*</sup> | The URI of the queue storage service to which you're connecting, such as `https://<STORAGE_ACCOUNT_NAME>.queue.core.windows.net`. |
| Azure Service Bus | `<CONNECTION_NAME_PREFIX>__fullyQualifiedNamespace` | The fully qualified Service Bus namespace, such as `<service_bus_namespace>.servicebus.windows.net`  |
| Azure SignalR | `<CONNECTION_NAME_PREFIX>__serviceUri`| The URI of the SignalR service, such as `https://<SIGNALR_RESOURCE_NAME>.service.signalr.net`.|
| Azure Table storage | `<CONNECTION_NAME_PREFIX>__tableServiceUri`<sup>*</sup> | The URI of the table storage service to which you're connecting, such as `https://<STORAGE_ACCOUNT_NAME>.table.core.windows.net`. |
| Durable Functions | `<CONNECTION_NAME_PREFIX>__blobServiceUri`<br/>`<CONNECTION_NAME_PREFIX>__queueServiceUri`<br/>`<CONNECTION_NAME_PREFIX>__tableServiceUri` | You must also set the data plane URIs of the Blob storage, Queue storage, and Table storage services. |

<sup>*</sup> You can use `<CONNECTION_NAME_PREFIX>__serviceUri` as an alias. When both forms are provided, the more specific form is used, such as `blobServiceUri`. You can't use the general `serviceUri` form when the overall connection configuration must support more than one blob, queue, and/or table service.

For each binding, you must also grant permissions for the identity in the remote service so that your app can connect with sufficient permissions to perform the required tasks. To learn how, see [Grant permissions to an identity](#grant-permissions-to-an-identity).

**Client SDK**

Use client SDKs to manually create and manage connections to other Azure and third-party services. Many Azure SDKs enable you to use Microsoft Entra ID with managed identities to avoid using shared secrets. Follow the guidance for your specific Azure SDK for information on how to connect by using managed identities.

> **Caution**
> Don't use the Azure SDK's [`EnvironmentCredential`][environment-credential] environment variables because they can unintentionally affect other connections. Azure Functions doesn't fully support these environment variables when deployed.

The Azure SDK's [`EnvironmentCredential`][environment-credential] environment variables can also be set, but Functions doesn't process these variables for scaling in Consumption plans. These environment variables aren't specific to any one connection and apply as a default unless a corresponding property is set for a given connection. For example, if you set `AZURE_CLIENT_ID`, the connection uses it as if `<CONNECTION_NAME_PREFIX>__clientId` had been configured. Explicitly setting `<CONNECTION_NAME_PREFIX>__clientId` overrides this default.

[environment-credential]: /dotnet/api/azure.identity.environmentcredential

---
