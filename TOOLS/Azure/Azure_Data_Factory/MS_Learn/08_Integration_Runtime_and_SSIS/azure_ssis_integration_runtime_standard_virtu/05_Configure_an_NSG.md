---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_standard_virtu/05_Configure_an_NSG"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard virtual network injection method - Configure an NSG

[← Configure a custom DNS server](<04_Configure_a_custom_DNS_server.md>) · [Configure UDRs →](<06_Configure_UDRs.md>) · section 5/9 of [Standard virtual network injection method](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Learn how to configure a virtual network for standard injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to use an NSG on the subnet joined by your Azure-SSIS IR, allow the following inbound and outbound traffic:

| Direction | Transport protocol | Source | Source ports | Destination | Destination ports | Comments | 
|-----------|--------------------|--------|--------------|-------------|-------------------|----------| 
| Inbound | TCP | *BatchNodeManagement* | * | *VirtualNetwork* | *29876, 29877* (if you join your SSIS IR to an Azure Resource Manager virtual network)<br/><br/>*10100, 20100, 30100* (if you join your SSIS IR to a classic virtual network)| The Data Factory service uses these ports to communicate with your Azure-SSIS IR nodes in the virtual network.<br/><br/>Whether or not you create an NSG on the subnet, Data Factory always configures an NSG on the network interface card (NIC) attached to virtual machines that host your Azure-SSIS IR.<br/><br/>Only inbound traffic from Data Factory IP addresses on the specified ports is allowed by the NIC-level NSG.<br/><br/>Even if you open these ports to internet traffic at the subnet level, traffic from IP addresses that aren't Data Factory IP addresses is still blocked at the NIC level. | 
| Inbound | TCP | *CorpNetSaw* | * | *VirtualNetwork* | *3389* | (Optional) Only required when a Microsoft support engineer asks you to open port *3389* for advanced troubleshooting and can be closed right after troubleshooting.<br/><br/>*CorpNetSaw* service tag permits only secure access workstation (SAW) machines in Microsoft corporate network to access your Azure-SSIS IR via remote desktop protocol (RDP).<br/><br/>This service tag can't be selected from Azure portal and is only available via Azure PowerShell/CLI.<br/><br/>In the NIC-level NSG, port *3389* is open by default, but you can control it with a subnet-level NSG, while outbound traffic on it is disallowed by default on your Azure-SSIS IR nodes using Windows firewall rule. | 

| Direction | Transport protocol | Source | Source ports | Destination | Destination ports | Comments |
|-----------|--------------------|--------|--------------|-------------|-------------------|----------|
| Outbound | TCP | *VirtualNetwork* | * | *AzureCloud* | *443* | Required for your Azure-SSIS IR to access Azure services, such as Azure Storage and Azure Event Hubs. | 
| Outbound | TCP | *VirtualNetwork* | * | *Internet* | *80* | (Optional) Your Azure-SSIS IR uses this port to download a certificate revocation list (CRL) from the Internet.<br/><br/>If you block this traffic, you might experience a performance degradation when starting your Azure-SSIS IR and lose the capability to check CRLs when using certificates, which is not recommended from the security point of view.<br/><br/>If you want to narrow down destinations to certain FQDNs, see the **Configure UDRs** section below | 
| Outbound | TCP | *VirtualNetwork* | * | *Sql/VirtualNetwork* | *1433, 11000-11999* | (Optional) Only required if you use Azure SQL Database server/Managed Instance to host SSIS catalog (SSISDB).<br/><br/>If your Azure SQL Database server/Managed Instance is configured with a public endpoint/virtual network service endpoint, use *Sql* service tag as destination.<br/><br/>If your Azure SQL Database server/Managed Instance is configured with a private endpoint, use *VirtualNetwork* service tag as destination.<br/><br/>If your server connection policy is set to *Proxy* instead of *Redirect*, only port *1433* is required. | 
| Outbound | TCP | *VirtualNetwork* | * | *Storage/VirtualNetwork* | *443* | (Optional) Only required if you use Azure Storage blob container to store your standard custom setup script/files.<br/><br/>If your Azure Storage is configured with a public endpoint/virtual network service endpoint, use *Storage* service tag as destination.<br/><br/>If your Azure Storage is configured with a private endpoint, use *VirtualNetwork* service tag as destination. | 
| Outbound | TCP | *VirtualNetwork* | * | *Storage/VirtualNetwork* | *445* | (Optional) Only required if you need to access Azure Files.<br/><br/>If your Azure Storage is configured with a public endpoint/virtual network service endpoint, use *Storage* service tag as destination.<br/><br/>If your Azure Storage is configured with a private endpoint, use *VirtualNetwork* service tag as destination. |
