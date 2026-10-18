---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/configure_networking_how_to"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to use a secured storage account with Azure Functions

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a secured storage account in a virtual network as the default storage account for a function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions requires an Azure Storage account when you create a function app instance. This default storage account is used by the Functions runtime to maintain the health of your function app. For more information, see [Storage considerations for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/_index.md>). This article shows you how to use a secured storage account as the default storage account. For an in-depth tutorial on how to create your function app with inbound and outbound access restrictions, see the [Integrate with a virtual network](<../../03_Tutorials/functions_create_vnet/_index.md>) tutorial. To learn more about Azure Functions and networking, see [Azure Functions networking options](<../functions_networking_options/_index.md>).

## Sections (read in order)

1. [Restrict your storage account to a virtual network](<01_Restrict_your_storage_account_to_a.md>)
2. [Secure storage during function app creation](<02_Secure_storage_during_function_app.md>)
3. [Secure storage for an existing function app](<03_Secure_storage_for_an_existing_fun.md>)
