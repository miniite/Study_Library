---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/managed_virtual_network_private_endpoint/06_Outbound_connection"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Data Factory managed virtual network - Outbound connection

[← Create a managed virtual network via Azure PowerShell](<05_Create_a_managed_virtual_network_v.md>) · [Limitations and known issues →](<07_Limitations_and_known_issues.md>) · section 6/7 of [Azure Data Factory managed virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about managed virtual network and managed private endpoints in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint](https://learn.microsoft.com/en-us/azure/data-factory/managed-virtual-network-private-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Supported data sources and services

The following services have native private endpoint support. They can be connected through private link from a Data Factory managed virtual network:

- Azure Databricks
- Azure Functions (Premium plan)
- Azure Key Vault
- Azure Machine Learning
- Azure Private Link
- Microsoft Purview

For the support of data sources, you can refer to [connector overview](<../../05_Connectors_and_Data_Movement/connector_overview/_index.md>). You can access all data sources that are supported by Data Factory through a public network.

### On-premises data sources

To learn how to access on-premises data sources from a managed virtual network by using a private endpoint, see [Access on-premises SQL Server from a Data Factory managed virtual network using a private endpoint](<../../03_Tutorials/tutorial_managed_virtual_network_on_premise_s/_index.md>).

### Outbound communications through public endpoint from a Data Factory managed virtual network

All ports are opened for outbound communications.
