---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/10_Azure_App_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Azure App Configuration

[← Manage SDK client connections - SqlClient connections](<09_Manage_SDK_client_connections_SqlC.md>) · [Related content →](<11_Related_content.md>) · section 10/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure App Configuration is an Azure service that you can use to centrally manage application settings. App Configuration supports hierarchical key-value pairs and versioning, and it integrates with Azure Key Vault for more secure secret management. For more information, see [What is Azure App Configuration?](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-app-configuration/overview)

For improved security, your function app uses managed identities with Microsoft Entra authentication to access settings in an Application Store. For more information, see [Use App Configuration references for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/app-service-configuration-references).

> **Note**
> When using [Azure App Configuration](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-app-configuration/quickstart-azure-functions-csharp) to store settings for managed identity-based connections, references must use a key separator of `:` or `/` in the format `<CONNECTION_NAME_PREFIX>:fullyQualifiedNamespace`. When you use the regular application setting delimiter of `__`, reference names don't resolve correctly.
