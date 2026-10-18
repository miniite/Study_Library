---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/02_Authentication_methods"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Authentication methods

[← Connection categories](<01_Connection_categories.md>) · [Define connections →](<03_Define_connections.md>) · section 2/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

>**Important**
>When possible, use managed identities for your connections. This approach eliminates secrets entirely. When the target service doesn't support Microsoft Entra ID authentication, use Azure Key Vault to centrally manage secrets. Only use shared secrets directly in app settings as a last resort.

Functions supports these authentication methods when connecting to remote services:

| Authentication method | Security | When to use |
| ----- | --- | --- |
| **Managed identities** | Highest | Target service supports Microsoft Entra ID. No secrets to manage. |
| **Azure Key Vault** | High | Service doesn't support managed identities, or you need centralized secret management with rotation. |
| **Shared secret** | Low | Legacy default. Migrate to managed identities or Key Vault as soon as possible. |

Choose your preferred authentication method at the [top of the article](#top) to see detailed configuration guidance.
