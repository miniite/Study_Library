---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/04_Grant_permissions_to_an_identity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Grant permissions to an identity

[← Define connections](<03_Define_connections.md>) · [Manage SDK client connections →](<05_Manage_SDK_client_connections.md>) · section 4/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use managed identities with Microsoft Entra ID authentication, you must specifically assign permissions to the identity your app uses when making connections to the remote service. The easiest way to grant least-privilege permissions to your app is by assigning built-in roles. 

Keep these recommendations in mind when granting RBAC permissions to your app's identities: 

+ Whenever possible, adhere to the _principle of least privilege_ by granting the identity only the minimum required privileges. For example, if the app only needs to read from a data source, use a role that only has permission to read and not to write data.
+ Don't use broad built-in roles like [Owner](https://learn.microsoft.com/en-us/azure/azure-functions/../role-based-access-control/built-in-roles#owner), even just to get the app to work. 
+ After you create or modify a role assignment, it can take up to 10 minutes for the change to propagate. During this time, your function might receive authorization errors (403) even though the role is correctly assigned. If you encounter errors immediately after creating a role assignment, wait a few minutes and retry. 
+ When multiple connections require permissions to the same service, use the role that is the minimum subset of permissions for all connections to that service. 
+ Several bindings require broader permissions in your storage account than what is required by the `AzureWebJobsStorage` connection. 
+ To access keys in Key Vault by using managed identities, assign your app to the [Key Vault Secrets User] role. You can also use a Key Vault access policy to assign the **Get** secrets permission to the managed identity. For more information, see [grant an identity in your app access to your key vault](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references#grant-your-app-access-to-a-key-vault). 
+ This article refers only to [built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles) that provide minimum permissions. Depending on your app requirements, you might instead need to create your own [custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles). 

**Host required**

The permissions you need depend on the kind of connection:

+ **`AzureWebJobsStorage`**: The [Storage Blob Data Owner] role provides the minimum storage account permissions for the host-required `AzureWebJobsStorage` connection. This role gives the level of storage access that the Functions host needs while following the principle of _least privilege_.

    For some types of problems, Functions can raise diagnostic events to help you troubleshoot, even when your app can't start. You must also add the [Storage Table Data Contributor] role, which provides access to Table Storage where those diagnostic events are persisted. Without these extra permissions, you might see warnings in your logs about the inability to write these events.

    Several other bindings might require you to use a slightly broader role. The **Host-required storage** column of the table in the **Bindings** tab lists these role requirements.

+ **`APPLICATIONINSIGHTS_AUTHENTICATION_STRING`**: The [Monitoring Metrics Publisher](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/monitor#monitoring-metrics-publisher) role grants the minimum permissions the host needs to connect to Application Insights for logging. 

> **Note**
> When using `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` to connect to Application Insights using Microsoft Entra authentication, you should also [Disable local authentication for Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-ad-authentication#disable-local-authentication). This configuration requires Microsoft Entra authentication in order for telemetry to be ingested into your workspace.  

**Bindings**

The minimum role-based access permissions depend on the specific binding type. This table indicates the recommended role to assign to your identities for a given trigger or binding:

| Extension | Trigger | Input binding | Output binding | Host-required storage<sup>1</sup> |
| ---- | --- | --- | ------| --- |
| [Azure Blob storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob/_index.md>) | [Storage Blob Data Owner]<br/>[Storage Queue Data Contributor]<sup>4</sup> |[Storage Blob Data Reader] |[Storage Blob Data Owner]|[Storage Queue Data Contributor]<br/>[Storage Account Contributor]|
| [Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2/_index.md>)<sup>2</sup> |[Cosmos DB Built-in Data Contributor]<sup>3</sup>|[Cosmos DB Built-in Data Reader]|[Cosmos DB Built-in Data Contributor]| n/a |
| [Azure Event Grid](<../../05_Triggers_and_Bindings/functions_bindings_event_grid/_index.md>) |n/a|n/a|[EventGrid Contributor]<br/>[EventGrid Data Sender]|n/a |
| [Azure Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs/_index.md>) |[Azure Event Hubs Data Receiver]<br/>[Azure Event Hubs Data Owner] |n/a|[Azure Event Hubs Data Sender]|[Storage Blob Data Owner] |
| [Azure Queue storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>)         |[Storage Queue Data Reader]<br/>[Storage Queue Data Message Processor]|n/a|[Storage Queue Data Contributor]<br/>[Storage Queue Data Message Sender] | n/a |
| [Azure Service Bus](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/_index.md>)             |[Azure Service Bus Data Receiver]<sup>5</sup><br/>[Azure Service Bus Data Owner]|n/a|[Azure Service Bus Data Sender]|n/a |
| [Azure SignalR](<../../05_Triggers_and_Bindings/functions_bindings_signalr_service/_index.md>)             |[SignalR Service Owner]|[SignalR Service Owner]|[SignalR Service Owner]|n/a|
| [Azure SQL Database](<../../05_Triggers_and_Bindings/functions_bindings_azure_sql/_index.md>)<sup>6</sup> | `db_datareader` | `db_datareader` | `db_datawriter` | n/a |
| [Azure Table storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_table/_index.md>)         |n/a|[Storage Table Data Reader]|[Storage Table Data Contributor] |n/a|
| [Timer trigger](<../../05_Triggers_and_Bindings/functions_bindings_timer/_index.md>) | n/a | n/a | n/a| [Storage Blob Data Owner]<sup>7</sup>| 

1. Extension trigger requires extra permissions in the default storage account beyond what the `AzureWebJobsStorage` connection requires. 
2. Azure Cosmos DB for NoSQL doesn't use Azure RBAC for data operations. Instead, it uses a custom RBAC system that is built on similar concepts. To learn how to set these Azure Cosmos DB-specific roles, see [Use data plane role-based access control with Azure Cosmos DB for NoSQL](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-setup-rbac). 
3. When using managed identities, the container on which you trigger must already exist.
4. The Blob Storage trigger also requires permissions to write [poison blobs] to a queue in the same storage account.
5. For triggering from Service Bus topics, the role assignment needs to have effective scope over the Service Bus subscription resource. If only the topic is included, an error occurs. Some clients, such as the Azure portal, don't expose the Service Bus subscription resource as a scope for role assignment. In this case, the Azure CLI may be used instead. To learn more, see [Built-in roles for Azure Service Bus](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/service-bus-managed-service-identity#understand-service-bus-rbac-scope-levels).
6. Permissions are granted to your managed identity directly in the database. For more information, see [Grant SQL database access to the managed identity](<../../03_Tutorials/functions_identity_access_azure_sql_with_mana.md#grant-sql-database-access-to-the-managed-identity>).
7. To ensure one execution per event, locks are taken with blobs using the `AzureWebJobsStorage` connection.

When you use the [Durable Functions extension](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview), grant the minimum storage account permissions provided by these roles:

+ [Storage Blob Data Contributor]
+ [Storage Queue Data Contributor]
+ [Storage Table Data Contributor]

Durable Functions uses blobs, queues, and tables to coordinate activity functions and maintain orchestration state. It uses the AzureWebJobsStorage connection for all of these by default, but you can specify a different connection in the [Durable Functions extension configuration](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-bindings#host-json).  

**Client SDK**

When you use managed identity-based connections with Azure client SDKs, review the documentation for your specific SDK to determine what permissions and roles are required to perform your tasks. 

---
*[variant: functions-auth-keyvault]*

>**Note**
>Use Key Vault only for connections that don't currently support Microsoft Entra ID with Azure managed identities.

Because some services don't yet support Microsoft Entra authentication, your app might still require secrets in certain cases. For these cases, [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/overview) can help streamline the management lifecycle for secrets-based authentication. Your app can use Key Vault to more securely store and access shared secrets, including the default storage account connection string. Although connections still use shared secrets, Key Vault provides a higher level of security for your secrets, including key maintenance and rotation. Your app can connect to Key Vault by using managed identities, even when the service itself doesn't yet support managed identity-based connections. 

When you use Key Vault, create your application setting for the connection by using a [Key Vault reference](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) instead of the actual secret. For more information, see [Source app settings from key vault](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references#source-app-settings-from-key-vault).

Keep these considerations in mind when maintaining connections in Key Vault:

+ To access keys in the vault, you must [grant an identity in your app access to your key vault](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references#grant-your-app-access-to-a-key-vault). 

+ You can use Key Vault to store settings for your managed identity-based connections. When your app uses Key Vault, references must use a key separator of `:` or `/`, such as `Storage1:blobServiceUri`. When you use the regular application setting delimiter of `__`, reference names don't resolve correctly.

**Host required**

You can configure the [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>) setting to return a [Key Vault reference](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) that contains the connection string instead of returning the connection string itself. To learn how, see [Use Key Vault references as app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references).

Azure Files doesn't currently support managed identity connections. Because of this limitation, use Key Vault to secure the `WEBSITE_CONTENTAZUREFILECONNECTIONSTRING` setting, which is required for dynamic scaling by both Consumption and Premium plans. The [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>) is also a dynamic plan that doesn't use Azure Files and fully supports managed identity connections.

**Bindings**

If the version of your binding extension doesn't yet support managed identity-based authentication, at a minimum, use Key Vault to centrally secure and manage your connection secrets. Then your app can connect to Key Vault by using managed identities, even when you can't use managed identities to directly connect to storage.  

When you use Key Vault, you store the actual connection string for the binding in your vault. Then the value in your connection setting is a [Key Vault reference](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references) that contains the connection string instead of being the connection string itself. To learn how to use Key Vault references in your function app settings, see [Use Key Vault references as app settings in Azure App Service and Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references).

**Client SDK**

You can use client SDKs to manually create and manage connections to other Azure and third-party services. When your SDKs make remote connections, you can improve security by storing your connection strings and other secrets required by your app in Azure Key Vault. Then, your app can instead store a reference to the vault location in application settings. Your app code then requests the connection string by using the setting key as an environmental variable, and the returned reference value is used to securely obtain the actual connection string from the vault. For more information, see [Use Key Vault references as app settings in Azure App Service and Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-key-vault-references).

Using Key Vault centralizes secret management in a secured location with rotation support. 

---
*[variant: functions-auth-secret]*

>**Caution**
>Avoid working directly with shared secrets. Whenever possible, use a more secure method of authentication for your connections.

Mitigate the potential downside risks of lost or compromised secrets by using managed identities with Microsoft Entra ID authentication. When the remote service doesn't support managed identities, at least use Azure Key Vault, which more securely maintains shared secrets. 

If for some reason you can't use a more secure authentication method, the platform encrypts data in your application settings while at rest. Migrate your apps away from using shared secrets to a more secure authentication method as soon as possible.

**Host required**

Set the connection string for the default storage account in the [`AzureWebJobsStorage`](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>) setting. This setting is the default connection behavior when you create your function app.

**Bindings**

When the connection name resolves to a single exact value, the host identifies the value as a _connection string_, which typically includes a secret. The details of a connection string depend on the service to which you connect. 

**Client SDK**

When your SDK-based clients make remote connections, at a minimum, store connection strings and other shared secrets in application settings. Reference the keys of those stored connection values as environment variables in your code. To learn more, see [Configure an App Service app](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/configure-common). 

---
