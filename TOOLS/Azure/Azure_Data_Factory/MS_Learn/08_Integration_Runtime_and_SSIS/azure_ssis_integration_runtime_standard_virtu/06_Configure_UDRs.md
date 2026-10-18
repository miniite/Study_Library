---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_standard_virtu/06_Configure_UDRs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard virtual network injection method - Configure UDRs

[← Configure an NSG](<05_Configure_an_NSG.md>) · [Configure the relevant resource group →](<07_Configure_the_relevant_resource_gr.md>) · section 6/9 of [Standard virtual network injection method](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn how to configure a virtual network for standard injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to audit/inspect the outbound traffic from your Azure-SSIS IR, you can use [user-defined routes (UDRs)](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/virtual-networks-udr-overview) to redirect it to an on-premises firewall appliance via [Azure ExpressRoute](https://azure.microsoft.com/services/expressroute/) forced tunneling that advertises a border gateway protocol (BGP) route *0.0.0.0/0* to the virtual network, to a network virtual appliance (NVA) configured as firewall, or to [Azure Firewall](https://learn.microsoft.com/en-us/azure/data-factory/../firewall/overview) service.

![NVA scenario for Azure-SSIS IR](<../../_media/azure_ssis_ir_nva_fd260f.png>)

To make it work, you must ensure the following:

- The traffic between Azure Batch management service and your Azure-SSIS IR shouldn't be routed to a firewall appliance/service.

- The firewall appliance/service should allow the outbound traffic required by Azure-SSIS IR.

If the traffic between Azure Batch management service and your Azure-SSIS IR is routed to a firewall appliance/service, it will be broken due to asymmetric routing. UDRs must be defined for this traffic, such that it can go out through the same routes it came in. You can configure UDRs to route the traffic between Azure Batch management service and your Azure-SSIS IR with the next hop type as *Internet*.

For example, if your Azure-SSIS IR is located in *UK South* and you want to inspect the outbound traffic using Azure Firewall, you can first get the IP ranges for *BatchNodeManagement.UKSouth* service tag from the [Service tag IP range download link](https://www.microsoft.com/download/details.aspx?id=56519) or the [Service tag discovery API](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/service-tags-overview#service-tags-on-premises). You can then configure the following UDRs for relevant IP range routes with the next hop type as *Internet* and *0.0.0.0/0* route with the next hop type as *Virtual appliance*.

![Azure Batch UDR settings](<../../_media/azurebatch_udr_settings_d57a07.png>)

> **Note**
> This approach incurs an additional maintenance cost, since you need to regularly check the relevant IP ranges and add UDRs for new ones to avoid breaking your Azure-SSIS IR. We recommend checking them monthly, because when a new IP range appears for the relevant service tag, it will take another month to go into effect. 

You can run following PowerShell script to add UDRs for Azure Batch management service:

```powershell
$Location = "[location of your Azure-SSIS IR]"
$RouteTableResourceGroupName = "[name of Azure resource group that contains your route table]"
$RouteTableResourceName = "[resource name of your route table]"
$RouteTable = Get-AzRouteTable -ResourceGroupName $RouteTableResourceGroupName -Name $RouteTableResourceName
$ServiceTags = Get-AzNetworkServiceTag -Location $Location
$BatchServiceTagName = "BatchNodeManagement." + $Location
$UdrRulePrefixForBatch = $BatchServiceTagName
if ($ServiceTags -ne $null)
{
    $BatchIPRanges = $ServiceTags.Values | Where-Object { $_.Name -ieq $BatchServiceTagName }
    if ($BatchIPRanges -ne $null)
    {
        Write-Host "Start adding UDRs to your route table..."
        for ($i = 0; $i -lt $BatchIPRanges.Properties.AddressPrefixes.Count; $i++)
        {
            $UdrRuleName = "$($UdrRulePrefixForBatch)_$($i)"
            Add-AzRouteConfig -Name $UdrRuleName `
                -AddressPrefix $BatchIPRanges.Properties.AddressPrefixes[$i] `
                -NextHopType "Internet" `
                -RouteTable $RouteTable `
                | Out-Null
            Write-Host "Add $UdrRuleName to your route table..."
        }
        Set-AzRouteTable -RouteTable $RouteTable
    }
}
else
{
    Write-Host "Failed to fetch Azure service tag, please confirm that your location is valid."
}
```

Following our guidance in the [Configure an NSG](#nsg) section above, you must implement similar rules on the firewall appliance/service to allow the outbound traffic from your Azure-SSIS IR:

- If you use Azure Firewall:
  - You must open port *443* for outbound TCP traffic with *AzureCloud* service tag as destination.

  - If you use Azure SQL Database server/Managed Instance to host SSISDB, you must open ports *1433, 11000-11999* for outbound TCP traffic with *Sql/VirtualNetwork* service tag as destination.

  - If you use Azure Storage blob container to store your standard custom setup script/files, you must open port *443* for outbound TCP traffic with *Storage/VirtualNetwork* service tag as destination.

  - If you need to access Azure Files, you must open port *445* for outbound TCP traffic with *Storage/VirtualNetwork* service tag as destination.

- If you use other firewall appliance/service:
  - You must open port *443* for outbound TCP traffic with *0.0.0.0/0* or the following Azure environment-specific FQDNs as destination.

    | Azure environment | FQDN |
    |-------------------|-------|
    | <b>Azure Public</b> | <ul><li><b>Azure Data Factory (Management)</b><ul><li>_\*.frontend.clouddatahub.net_</li></ul></li><li><b>Azure Batch Node (Management)</b><ul><li>_BatchNodeManagement.\<region\>_</li></ul></li><li><b>Azure Storage (Management)</b><ul><li>_\*.blob.core.windows.net_</li><li>_\*.table.core.windows.net_</li></ul></li><li><b>Azure Container Registry (Custom Setup)</b><ul><li>_\*.azurecr.io_</li></ul></li><li><b>Event Hubs (Logging)</b><ul><li>_\*.servicebus.windows.net_</li></ul></li><li><b>Microsoft Logging service (Internal Use)</b><ul><li>_gcs.prod.monitoring.core.windows.net_</li><li>_prod.warmpath.msftcloudes.com_</li><li>_azurewatsonanalysis-prod.core.windows.net_</li></ul></li></ul> |
    | <b>Azure Government</b> | <ul><li><b>Azure Data Factory (Management)</b><ul><li>_\*.frontend.datamovement.azure.us_</li></ul></li><li><b>Azure Batch Node (Management)</b><ul><li>_BatchNodeManagement.\<region\>_</li></ul></li><li><b>Azure Storage (Management)</b><ul><li>_\*.blob.core.usgovcloudapi.net_</li><li>_\*.table.core.usgovcloudapi.net_</li></ul></li><li><b>Azure Container Registry (Custom Setup)</b><ul><li>_\*.azurecr.us_</li></ul></li><li><b>Event Hubs (Logging)</b><ul><li>_\*.servicebus.usgovcloudapi.net_</li></ul></li><li><b>Microsoft Logging service (Internal Use)</b><ul><li>_fairfax.warmpath.usgovcloudapi.net_</li><li>_azurewatsonanalysis.usgovcloudapp.net_</li></ul></li></ul> |
    | <b>Microsoft Azure operated by 21Vianet</b> | <ul><li><b>Azure Data Factory (Management)</b><ul><li>_\*.frontend.datamovement.azure.cn_</li></ul></li><li><b>Azure Batch Node (Management)</b><ul><li>_BatchNodeManagement.\<region\>_</li></ul></li><li><b>Azure Storage (Management)</b><ul><li>_\*.blob.core.chinacloudapi.cn_</li><li>_\*.table.core.chinacloudapi.cn_</li></ul></li><li><b>Azure Container Registry (Custom Setup)</b><ul><li>_\*.azurecr.cn_</li></ul></li><li><b>Event Hubs (Logging)</b><ul><li>_\*.servicebus.chinacloudapi.cn_</li></ul></li><li><b>Microsoft Logging service (Internal Use)</b><ul><li>_mooncake.warmpath.chinacloudapi.cn_</li><li>_azurewatsonanalysis.chinacloudapp.cn_</li></ul></li></ul> |

  - If you use Azure SQL Database server/Managed Instance to host SSISDB, you must open ports *1433, 11000-11999* for outbound TCP traffic with *0.0.0.0/0* or your Azure SQL Database server/Managed Instance FQDN as destination.

  - If you use Azure Storage blob container to store your standard custom setup script/files, you must open port *443* for outbound TCP traffic with *0.0.0.0/0* or your Azure Blob Storage FQDN as destination.

  - If you need to access Azure Files, you must open port *445* for outbound TCP traffic with *0.0.0.0/0* or your Azure Files FQDN as destination.

- If you configure a virtual network service endpoint for Azure Storage/Container Registry/Event Hubs/SQL by enabling *Microsoft.Storage*/*Microsoft.ContainerRegistry*/*Microsoft.EventHub*/*Microsoft.Sql* resources, respectively, in your subnet, all traffic between your Azure-SSIS IR and these services in the same/paired regions will be routed to Azure backbone network instead of your firewall appliance/service.

- You should open port *80* for outbound TCP traffic with the following certificate revocation list (CRL) download sites as destination:

  - *crl.microsoft.com:80*
  - *mscrl.microsoft.com:80*
  - *crl3.digicert.com:80*
  - *crl4.digicert.com:80*
  - *ocsp.digicert.com:80*
  - *cacerts.digicert.com:80*
  
  If you use certificates with different CRLs, you should also add their download sites as destination. For more information, see the [Certificate revocation list](https://social.technet.microsoft.com/wiki/contents/articles/2303.understanding-access-to-microsoft-certificate-revocation-list.aspx) article.

  If you block this traffic, you might experience a performance degradation when starting your Azure-SSIS IR and lose the capability to check CRLs when using certificates, which is not recommended from the security point of view.

If you need not audit/inspect the outbound traffic from your Azure-SSIS IR, you can use UDRs to force all traffic with the next hop type as *Internet*:

- When using Azure ExpressRoute, you can configure a UDR for *0.0.0.0/0* route in your subnet with the next hop type as *Internet*. 

- When using an NVA, you can modify the existing UDR for *0.0.0.0/0* route in your subnet to switch the next hop type from *Virtual appliance* to *Internet*.

![Add a route](<../../_media/add_route_for_vnet_23ece2.png>)

> **Note**
> Configuring UDRs with the next hop type as *Internet* doesn't mean all traffic will go over the Internet. As long as the destination address belongs to one of Azure services, Azure will route all traffic to that address over Azure backbone network instead of the Internet.
