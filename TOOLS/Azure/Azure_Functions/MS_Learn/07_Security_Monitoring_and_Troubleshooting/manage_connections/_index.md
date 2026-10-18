---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article is the primary reference for how Azure Functions connects to remote services. It provides specific guidance based on connection type and authentication method. 

> **Important**
> Use managed identities with Microsoft Entra ID whenever possible. This authentication method eliminates secrets and provides the highest security.

## Sections (read in order)

1. [Connection categories](<01_Connection_categories.md>)
2. [Authentication methods](<02_Authentication_methods.md>)
3. [Define connections](<03_Define_connections.md>)
4. [Grant permissions to an identity](<04_Grant_permissions_to_an_identity.md>)
5. [Manage SDK client connections](<05_Manage_SDK_client_connections.md>)
6. [Manage SDK client connections - Reuse client instances](<06_Manage_SDK_client_connections_Reus.md>)
7. [Manage SDK client connections - Connection limits in a Consumption plan](<07_Manage_SDK_client_connections_Conn.md>)
8. [Manage SDK client connections - Client code examples](<08_Manage_SDK_client_connections_Clie.md>)
9. [Manage SDK client connections - SqlClient connections](<09_Manage_SDK_client_connections_SqlC.md>)
10. [Azure App Configuration](<10_Azure_App_Configuration.md>)
11. [Related content](<11_Related_content.md>)
