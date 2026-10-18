---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/01_Managed_virtual_network"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Managed virtual network

[← overview](<_index.md>) · [Managed private endpoints →](<02_Managed_private_endpoints.md>) · section 1/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create an Azure integration runtime within a Data Factory managed virtual network, the integration runtime is provisioned with the managed virtual network. It uses private endpoints to securely connect to supported data stores.

Creating an integration runtime within a managed virtual network ensures the data integration process is isolated and secure.

Benefits of using a managed virtual network:

- With a managed virtual network, you can offload the burden of managing the virtual network to Data Factory. You don't need to create a subnet for an integration runtime that could eventually use many private IPs from your virtual network and would require prior network infrastructure planning.
- You don't need deep Azure networking knowledge to securely do data integrations. Instead, getting started with secure extract, transform, and load (ETL) is much simpler for data engineers.
- A managed virtual network along with managed private endpoints protects against data exfiltration.

The data factory supports the managed virtual network only in the same region as the data factory.

> [!Note]
> An existing global integration runtime can't switch to an integration runtime in a Data Factory managed virtual network and vice versa.

![Diagram that shows Data Factory managed virtual network architecture.](<../../_media/managed_vnet_architecture_diagram_06f9a3.png>)

There are two ways to enable managed virtual network in your data factory:
1. Enable managed virtual network during the creation of data factory.

![Screenshot of enabling managed virtual network during the creation of data factory.](<../../_media/managed_vnet_creation_1_39766a.png>)

2. Enable managed virtual network in integration runtime.

![Screenshot of enabling managed virtual network in integration runtime.](<../../_media/managed_vnet_creation_2_acf6c4.png>)
