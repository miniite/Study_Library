---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_networking_options/03_Quickstart_resources"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions networking options - Quickstart resources

[← Choose a networking path](<02_Choose_a_networking_path.md>) · [Inbound access restrictions →](<04_Inbound_access_restrictions.md>) · section 3/20 of [Azure Functions networking options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/20)** - Explore all supported Azure Functions networking features, including IP restrictions, private and service endpoints, and virtual network integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-networking-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following resources to quickly get started with Azure Functions networking scenarios. These resources are referenced throughout the article.

* ARM templates, Bicep files, and Terraform templates:
  * [Private HTTP triggered function app](https://github.com/Azure-Samples/function-app-with-private-http-endpoint)
  * [Private Event Hubs triggered function app](https://github.com/Azure-Samples/function-app-with-private-eventhub)
* ARM templates only:
  * [Function app with Azure Storage private endpoints](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.web/function-app-storage-private-endpoints).
  * [Azure function app with Virtual Network Integration](https://github.com/Azure-Samples/function-app-arm-templates/tree/main/function-app-vnet-integration).
* Tutorials:
  * [Integrate Azure Functions with an Azure virtual network by using private endpoints](<../../03_Tutorials/functions_create_vnet/_index.md>)
  * [Restrict your storage account to a virtual network](<../configure_networking_how_to/01_Restrict_your_storage_account_to_a.md#restrict-your-storage-account-to-a-virtual-network>).
  * [Control Azure Functions outbound IP with an Azure virtual network NAT gateway](<../../03_Tutorials/functions_how_to_use_nat_gateway/_index.md>).
