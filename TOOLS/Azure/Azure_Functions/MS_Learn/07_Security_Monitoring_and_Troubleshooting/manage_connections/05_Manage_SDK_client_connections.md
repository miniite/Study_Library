---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/05_Manage_SDK_client_connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Manage SDK client connections

[← Grant permissions to an identity](<04_Grant_permissions_to_an_identity.md>) · [Manage SDK client connections - Reuse client instances →](<06_Manage_SDK_client_connections_Reus.md>) · section 5/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create your own client SDK connections in function code, always reuse client instances across invocations rather than creating new ones. This best practice on all hosting plans reduces latency, avoids socket exhaustion, and improves resource efficiency.
