---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to join Azure-SSIS integration runtime to a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

When using SQL Server Integration Services (SSIS) in Azure Data Factory (ADF), you should join your Azure-SSIS integration runtime (IR) to a virtual network in the following scenarios:

- You want to access on-premises data stores/resources from SSIS packages that run on your Azure-SSIS IR without configuring and managing a self-hosted IR as proxy.

- You want to use Azure SQL Database server configured with a private endpoint/IP firewall rule/virtual network service endpoint or Azure SQL Managed Instance that joins a virtual network to host SSIS catalog database (SSISDB).

- You want to access Azure data stores/resources configured with a private endpoint/IP firewall rule/virtual network service endpoint from SSIS packages that run on your Azure-SSIS IR.

- You want to access other cloud data stores/resources configured with an IP firewall rule from SSIS packages that run on your Azure-SSIS IR.

ADF lets you join your Azure-SSIS IR to a virtual network created through Azure Resource Manager or classic deployment model.

> **Important**
> The classic virtual network is being deprecated, so use the Azure Resource Manager virtual network instead. If you already use the classic virtual network, switch to the Azure Resource Manager virtual network as soon as possible.

The [Configure Azure-SSIS IR to join a virtual network](<../../03_Tutorials/tutorial_deploy_ssis_virtual_network/_index.md>) tutorial shows the minimum steps with express virtual network injection method via Azure portal/ADF UI. This article and other ones like the [Configure a virtual network to inject Azure-SSIS IR](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) article expand on the tutorial and describe all optional steps:

- If you use the standard virtual network injection method.
- If you use the classic virtual network.
- If you bring your own static public IP (BYOIP) addresses for Azure-SSIS IR.
- If you use your own domain name system (DNS) server.
- If you use a network security group (NSG).
- If you use user-defined routes (UDRs).
- If you use customized Azure-SSIS IR.
- If you use Azure PowerShell to provision your Azure-SSIS IR.

## Sections (read in order)

1. [Access to on-premises data stores](<01_Access_to_on_premises_data_stores.md>)
2. [Access to other cloud data stores](<02_Access_to_other_cloud_data_stores.md>)
3. [Related content](<03_Related_content.md>)
