---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/01_Connection_categories"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Connection categories

[← overview](<_index.md>) · [Authentication methods →](<02_Authentication_methods.md>) · section 1/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions connections fall into these basic categories: 

+ **Host required**: Connections the Functions host needs to operate, such as storage and monitoring.
+ **Bindings**: Connections that the host manages for your triggers and bindings.
+ **Client SDK**: Connections you create and manage in your own function code.

> **Tip**
> Functions also supports *managed connectors* (in preview), which let you connect to services like Office 365, Teams, and SharePoint with built-in OAuth and webhook handling through a Connector Namespace. For more information, see [Use connectors in Azure Functions](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>).

**Host required**

The Functions host requires your app to have these specific named connections, which support both function executions and logging:

+ [**`AzureWebJobsStorage`**](<../../11_Reference/functions_app_settings/10_AzureWebJobsSecretStorageType.md#azurewebjobsstorage>): Functions uses this default storage account to enable core behaviors, such as coordinating singleton execution of timer triggers and default storage for function access keys. The host requires this connection to a supported storage account. Your function app can't start without this connection setting. For more information, see [Storage considerations for Azure Functions](<../storage_considerations/_index.md>).

+ [**`APPLICATIONINSIGHTS_CONNECTION_STRING`**](<../../11_Reference/functions_app_settings/_index.md>): You should also configure the host to write logs to an Application Insights instance.

+ [**`WEBSITE_CONTENTAZUREFILECONNECTIONSTRING`**](<../../11_Reference/functions_app_settings/_index.md>): Used only by apps that run in a [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>) or [Elastic Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>). Defines the storage account that contains the Azure Files share that maintains the deployment package for your app.

**Bindings**

Any binding extension that connects to a remote service must store connection information in app settings. These triggers and bindings have a `connection` property that you set to the name or prefix of the setting that contains the connection information. The exact requirements for both the key name and value of these settings depend on the kind of authentication used in the connection. For a complete list of binding extensions, see [supported services](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>).

The Functions host manages these connections for you and uses them to read data in to and write data out from your functions. You can't use the clients for these connections directly in your code.

In cases where it makes sense, your storage bindings can use the same storage account as the host storage account (`AzureWebJobsStorage`). For more information, see [Shared storage accounts](<../storage_considerations/03_Storage_account_guidance.md#shared-storage-accounts>).

**Client SDK**

Client SDK instances always require a connection to reach a remote service. Maintain this connection information, at a minimum, in application settings and obtain it at runtime in your code by using environment variables. You're responsible for managing and disposing of any client SDK connections you create. When running in the [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>), you must also [consider the limitation on client connections](#manage-sdk-client-connections).

---
