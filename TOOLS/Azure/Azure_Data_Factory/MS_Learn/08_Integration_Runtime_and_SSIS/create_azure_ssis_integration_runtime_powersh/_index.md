---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_powersh"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure-SSIS integration runtime via Azure PowerShell

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create an Azure-SSIS integration runtime in Azure Data Factory via Azure PowerShell so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-powershell](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article shows you how to create an Azure-SQL Server Integration Services (SSIS) integration runtime (IR) in Azure Data Factory (ADF) via Azure PowerShell.

> **Note**
> For Azure-SSIS IR in Azure Synapse Analytics, replace with corresponding Azure Synapse Analytics PowerShell interfaces:  [Set-AzSynapseIntegrationRuntime (Az.Synapse)](https://learn.microsoft.com/en-us/powershell/module/az.synapse/set-azsynapseintegrationruntime), [Start-AzSynapseIntegrationRuntime](https://learn.microsoft.com/en-us/powershell/module/az.synapse/start-azsynapseintegrationruntime) and [Stop-AzSynapseIntegrationRuntime](https://learn.microsoft.com/en-us/powershell/module/az.synapse/stop-azsynapseintegrationruntime).

## Sections (read in order)

1. [Create variables](<01_Create_variables.md>)
2. [Validate the connection to database server](<02_Validate_the_connection_to_databas.md>)
3. [Configure a virtual network](<03_Configure_a_virtual_network.md>)
4. [Create an integration runtime](<04_Create_an_integration_runtime.md>)
5. [Start the integration runtime](<05_Start_the_integration_runtime.md>)
6. [Full script](<06_Full_script.md>)
7. [Related content](<07_Related_content.md>)
