---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/secure_your_azure_data_factory/01_Network_security"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Secure your Azure Data Factory deployment - Network security

[← overview](<_index.md>) · [Identity and access management →](<02_Identity_and_access_management.md>) · section 1/6 of [Secure your Azure Data Factory deployment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to secure Azure Data Factory, with best practices for network security, identity and access management, data protection, logging, governance, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/secure-your-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Network security is essential for protecting your Azure Data Factory from unauthorized access and potential threats, and for protecting your data in movement. Implementing robust network security measures helps to isolate and secure your data integration processes.

- **Isolate integration runtimes with virtual networks**: Use virtual networks to create isolated network environments for your integration runtimes and data sources, enabling segmentation of workloads based on risk. For more information, see [Join Azure-SSIS integration runtime to a virtual network](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>) and [Join your Azure integration runtime to a managed virtual network](<../../03_Tutorials/tutorial_managed_virtual_network_migrate.md>).
- **Control traffic flow with network security groups (NSGs)**: For SSIS and self-hosted integration runtimes joined to your virtual network, apply NSGs to control inbound and outbound traffic by using a "deny by default, permit by exception" approach. On an Azure-SSIS integration runtime, port 3389 (RDP) is open by default at the NIC-level NSG for optional Microsoft support troubleshooting. Use a subnet-level NSG to restrict or close it. NSGs don't apply to managed virtual networks. For more information, see [Network security groups](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/network-security-groups-overview).
- **Secure self-hosted integration runtime communication with TLS/SSL**: When you deploy multiple self-hosted integration runtime nodes for load balancing and high availability, enable remote access from intranet with TLS/SSL certificates to secure communication between nodes. For more information, see [Enable remote access from intranet with TLS/SSL certificate](<../../03_Tutorials/tutorial_enable_remote_access_intranet_tls_ss.md>).
- **Connect privately with Azure Private Link**: Use a private endpoint to connect to Azure Data Factory from your self-hosted integration runtime and Azure resources, preventing exposure to the public internet and reducing attack vectors. For more information, see [Azure Private Link for Data Factory](<../data_factory_private_link/_index.md>).
- **Restrict outbound access with a managed virtual network**: Provision your Azure integration runtime inside a managed virtual network so that data movement uses managed private endpoints to reach data stores, keeping traffic off the public internet. For more information, see [Managed virtual network and managed private endpoints](<../managed_virtual_network_private_endpoint/_index.md>).
