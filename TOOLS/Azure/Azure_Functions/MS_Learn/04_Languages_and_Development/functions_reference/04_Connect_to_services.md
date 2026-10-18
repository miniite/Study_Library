---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference/04_Connect_to_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer guide - Connect to services

[← Deployment](<03_Deployment.md>) · [Open source repositories →](<05_Open_source_repositories.md>) · section 4/5 of [Azure Functions developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn the Azure Functions concepts and techniques that you need to develop functions in Azure, across all programming languages and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A major requirement of any cloud-based compute service is reading data from and writing data to other cloud services. Functions provides an extensive set of bindings that makes it easier for you to connect to services without having to work with client SDKs. 

Whether you use the binding extensions provided by Functions or you work with client SDKs directly, you securely store connection data and don't include it in your code. 

### Default host storage

Azure Functions requires an Azure Storage account when you create a function app instance. This [default storage account](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>) is used internally by the Functions host and some binding extensions. 

To learn about how to securely define connections to the default storage account, see [Define connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

### Bindings

Functions provides bindings for many Azure services and a few third-party services, which are implemented as extensions. For more information, see the [complete list of supported bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings.md#supported-bindings>). 

Binding extensions can support both inputs and outputs, and many triggers also act as input bindings. Bindings let you configure the connection to services so that the Functions host can handle the data access for you. For more information, see [Azure Functions triggers and bindings concepts](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>). 

If you're having issues with errors coming from bindings, see the [Azure Functions Binding Error Codes](<../../07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/_index.md>) documentation.
To learn about how to securely define connections in bindings to remote services, see [Define connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

### Common properties for identity-based connections

Identity-based connections for Azure Functions use managed identities for authentication. The system-assigned identity is used by default, but you can specify a user-assigned identity with the `credential` and `clientId` properties. For full details on configuring identity-based connections, including required app settings and RBAC permissions, see [Define managed identity connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>).

### Local development with identity-based connections

When running locally, identity-based connections use your developer identity (such as your Azure CLI login) instead of a managed identity. You don't need to set the `credential` or `clientId` properties during local development. For more information, see [Local development with identity-based connections](<../functions_develop_local/03_Local_project_files.md#local-settings-file>).

### Client SDKs

While Functions provides bindings to simplify data access in your function code, you can also use a client SDK in your project to directly access a given service. You might need to use client SDKs directly if your functions require a functionality of the underlying SDK that's not supported by the binding extension. Your functions code can't access the underlying clients used by your binding extensions. You must independently create and manage any client instances you need to use in your functions.

Consider these issues when creating and using client SDKs in your function code:

+ Use the same process for storing and accessing connection strings that binding extensions use. To learn more, see [Define connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/03_Define_connections.md#define-connections>). 

+ When you host your app in a [Consumption plan](<../../06_Hosting_Scale_and_Networking/consumption_plan.md>), there's a limit on the total number of outbound connections across all instances. This limit means you must be careful to avoid <em>port exhaustion</em>. To learn more, see [Manage SDK client connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/05_Manage_SDK_client_connections.md#manage-sdk-client-connections>). 
+ When you create a client SDK instance in your functions, get the connection info required by the client from [Environment variables](<../functions_dotnet_class_library/13_Environment_variables.md#environment-variables>).
+ When you create a client SDK instance in your functions, get the connection info required by the client from [Environment variables](<../functions_reference_java/12_View_logs_and_trace.md#environment-variables>).
+ When you create a client SDK instance in your functions, get the connection info required by the client from [Environment variables](<../functions_reference_node/21_Environment_variables.md#environment-variables>).
+ When you create a client SDK instance in your functions, get the connection info required by the client from [Environment variables](<../functions_reference_powershell/09_Environment_variables.md#environment-variables>).
+ When you create a client SDK instance in your functions, get the connection info required by the client from [Environment variables](<../functions_reference_python/_index.md>).

## Reporting Issues

| Item | Description | Link |
| --- | --- | --- |
| Runtime |Script Host, Triggers & Bindings, Language Support |[File an Issue](https://github.com/Azure/azure-webjobs-sdk-script/issues) |
| Templates |Code Issues with Creation Template |[File an Issue](https://github.com/Azure/azure-webjobs-sdk-templates/issues) |
