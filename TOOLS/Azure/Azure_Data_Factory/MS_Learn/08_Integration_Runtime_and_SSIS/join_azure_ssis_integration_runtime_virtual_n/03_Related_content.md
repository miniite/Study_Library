---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/03_Related_content"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network - Related content

[← Access to other cloud data stores](<02_Access_to_other_cloud_data_stores.md>) · [overview ↑](<_index.md>) · section 3/3 of [Join Azure-SSIS integration runtime to a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to join Azure-SSIS integration runtime to a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Configure a virtual network to inject Azure-SSIS IR](<../azure_ssis_integration_runtime_virtual_networ/_index.md>)
- [Express virtual network injection method](<../azure_ssis_integration_runtime_express_virtua/_index.md>)
- [Standard virtual network injection method](<../azure_ssis_integration_runtime_standard_virtu/_index.md>)
- [Join Azure-SSIS IR to a virtual network via ADF UI](<../join_azure_ssis_integration_runtime_vi_d682d2/_index.md>)
- [Join Azure-SSIS IR to a virtual network via Azure PowerShell](<../join_azure_ssis_integration_runtime_vi_289ef4/_index.md>)

For more information about Azure-SSIS IR, see the following articles: 

- [Azure-SSIS IR](<../concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>). This article provides general conceptual information about IRs, including Azure-SSIS IR. 
- [Tutorial: Deploy SSIS packages to Azure](<../../03_Tutorials/tutorial_deploy_ssis_packages_azure/_index.md>). This tutorial provides step-by-step instructions to create your Azure-SSIS IR. It uses Azure SQL Database server to host SSISDB. 
- [Create an Azure-SSIS IR](<../create_azure_ssis_integration_runtime.md>). This article expands on the tutorial. It provides instructions on using Azure SQL Database server configured with a virtual network service endpoint/IP firewall rule/private endpoint or Azure SQL Managed Instance that joins a virtual network to host SSISDB. It shows you how to join your Azure-SSIS IR to a virtual network. 
- [Monitor an Azure-SSIS IR](<../../11_Monitoring_Troubleshooting_and_Cost/monitor_integration_runtime/03_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>). This article shows you how to retrieve and understand information about your Azure-SSIS IR.
- [Manage an Azure-SSIS IR](<../../11_Monitoring_Troubleshooting_and_Cost/manage_azure_ssis_integration_runtime.md>). This article shows you how to stop, start, or delete your Azure-SSIS IR. It also shows you how to scale out your Azure-SSIS IR by adding more nodes.
