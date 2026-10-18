---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/01_Access_to_on_premises_data_stores"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network - Access to on-premises data stores

[← overview](<_index.md>) · [Access to other cloud data stores →](<02_Access_to_other_cloud_data_stores.md>) · section 1/3 of [Join Azure-SSIS integration runtime to a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to join Azure-SSIS integration runtime to a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your SSIS packages access on-premises data stores, you can join your Azure-SSIS IR to a virtual network that is connected to the on-premises network. Alternatively, you can configure and manage a self-hosted IR as proxy for your Azure-SSIS IR. For more information, see [Configure a self-hosted IR as proxy for Azure-SSIS IR](<../self_hosted_integration_runtime_proxy_ssis/_index.md>). 

When joining your Azure-SSIS IR to a virtual network, remember these important points: 

- If no virtual network is connected to your on-premises network, first create an [Azure Resource Manager virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/quick-create-portal#create-a-virtual-network) for your Azure-SSIS IR to join. Then configure a site-to-site [VPN gateway connection](https://learn.microsoft.com/en-us/azure/data-factory/../vpn-gateway/vpn-gateway-howto-site-to-site-classic-portal) or [Azure ExpressRoute](https://learn.microsoft.com/en-us/azure/data-factory/../expressroute/expressroute-howto-linkvnet-classic) connection from that virtual network to your on-premises network. 

- If an Azure Resource Manager virtual network is already connected to your on-premises network in the same location as your Azure-SSIS IR, you can join your IR to that virtual network. 

- If a classic virtual network is already connected to your on-premises network in a different location from your Azure-SSIS IR, you can create an [Azure Resource Manager virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/quick-create-portal#create-a-virtual-network) for your Azure-SSIS IR to join. Then configure a [classic-to-Azure Resource Manager virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../vpn-gateway/vpn-gateway-connect-different-deployment-models-portal) connection. 
 
- If an Azure Resource Manager network is already connected to your on-premises network in a different location from your Azure-SSIS IR, you can first create an [Azure Resource Manager virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/quick-create-portal#create-a-virtual-network) for your Azure-SSIS IR to join. Then configure an [Azure Resource Manager-to-Azure Resource Manager virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../vpn-gateway/vpn-gateway-howto-vnet-vnet-resource-manager-portal) connection.

## Hosting SSISDB in Azure SQL Database server or Managed instance

If you host SSISDB in Azure SQL Database server configured with a virtual network service endpoint, make sure that you join your Azure-SSIS IR to the same virtual network and subnet.

If you host SSISDB in Azure SQL Managed Instance that joins a virtual network, make sure that you join your Azure-SSIS IR to the same virtual network, but in a different subnet than the managed instance. To join your Azure-SSIS IR to a different virtual network than the managed instance, we recommend either virtual network peering (which is limited to the same region) or virtual network-to-virtual network connection. For more information, see [Connect your application to Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/connect-application-instance).

## Access to Azure data stores

If your SSIS packages access Azure data stores/resources that support [virtual network service endpoints](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/virtual-network-service-endpoints-overview) and you want to secure access to those resources from Azure-SSIS IR, you can join your Azure-SSIS IR to a virtual network subnet configured for virtual network service endpoints and then add a virtual network rule on the firewall of relevant resources to allow access from the same subnet.
