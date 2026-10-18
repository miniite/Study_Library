---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/ssis_integration_runtime_management_troublesh/03_Virtual_network_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot SSIS Integration Runtime management - Virtual network configuration

[← Custom setup issues](<02_Custom_setup_issues.md>) · [Static public IP addresses configuration →](<04_Static_public_IP_addresses_configu.md>) · section 3/4 of [Troubleshoot SSIS Integration Runtime management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This article provides troubleshooting guidance for management issues of SSIS Integration Runtime (SSIS IR)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot](https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you join SSIS IR to Azure Virtual Network, SSIS IR uses the virtual network that's under the user subscription. For more information, see [Join an Azure-SSIS Integration Runtime to a virtual network](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>).
After SSIS IR starts successfully, if you encounter network connection problems, you can try to use [diagnose connectivity tool](<../ssis_integration_runtime_diagnose_connectivit.md>) to diagnose the problem yourself.
When there's a Virtual Network-related issue, you'll see one of the following errors.

### InvalidVnetConfiguration

This error can occur for a variety of reasons. To troubleshoot it, see the [Forbidden](#forbidden), [InvalidPropertyValue](#invalidpropertyvalue), and [MisconfiguredDnsServerOrNsgSettings](#misconfigureddnsserverornsgsettings) sections.

### Forbidden

This kind of error might resemble this: `SubnetId is not enabled for current account. Microsoft.Batch resource provider is not registered under the same subscription of VNet.`

These details mean that Azure Batch can't access your virtual network. Register the Microsoft.Batch resource provider under the same subscription as Virtual Network.

### InvalidPropertyValue

This kind of error might resemble one of the following: 

- “Either the specified VNet doesn't exist, or the Batch service doesn't have access to it.”
- “The specified subnet xxx doesn't exist.”

These errors mean the virtual network doesn't exist, the Azure Batch service can't access it, or the subnet provided doesn't exist. Make sure the virtual network and subnet exist and that Azure Batch can access them.

### MisconfiguredDnsServerOrNsgSettings

This kind of error message can look like this: “Failed to provision Integration Runtime in VNet. If the DNS server or NSG settings are configured, make sure the DNS server is accessible and NSG is configured properly.”

In this situation, you probably have a customized configuration of DNS server or NSG settings, which prevents the Azure server name required by SSIS IR from being resolved or accessed. For more information, see [SSIS IR Virtual Network configuration](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>). If you’re still having problems, contact the Azure Data Factory support team.

### VNetResourceGroupLockedDuringUpgrade

SSIS IR will be automatically updated regularly. A new Azure Batch pool is created during upgrade and the old Azure Batch pool is deleted. Also, Virtual Network-related resources for the old pool are deleted, and the new Virtual Network-related resources are created under your subscription. This error means that deleting Virtual Network-related resources for the old pool failed because of a delete lock at the subscription or resource group level. Because the customer controls and sets the delete lock, they must remove the delete lock in this situation.

### VNetResourceGroupLockedDuringStart

If SSIS IR provisioning fails, all the resources that were created are deleted. However, if there's a resource delete lock at the subscription or resource group level, Virtual Network resources aren't deleted as expected. To fix this error, remove the delete lock and restart the IR.

### VNetResourceGroupLockedDuringStop/VNetDeleteLock

When you stop SSIS IR, all the resources related to Virtual Network are deleted. But deletion can fail if there's a resource delete lock at the subscription or resource group level. Here, too, the customer controls and sets the delete lock. Therefore, they must remove the delete lock and then stop SSIS IR again.

### NodeUnavailable

This error occurs when IR is running, and it means that IR has become unhealthy. This error is always caused by a change in the DNS server or NSG configuration that blocks SSIS IR from connecting to a necessary service. Because configuration of DNS server and NSG is controlled by the customer, the customer must fix the blocking issues on their end. For more information, see [SSIS IR Virtual Network configuration](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>). If you’re still having problems, contact the Azure Data Factory support team.
