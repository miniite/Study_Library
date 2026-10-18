---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_azure_ssis_integration_runtime_portal"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create an Azure-SSIS integration runtime via Azure portal

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create an Azure-SSIS integration runtime in Azure Data Factory via Azure portal so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal](https://learn.microsoft.com/en-us/azure/data-factory/create-azure-ssis-integration-runtime-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article shows you how to create an Azure-SQL Server Integration Services (SSIS) integration runtime (IR) in Azure Data Factory (ADF) or Synapse Pipelines via Azure portal.

> **Note**
> There are certain features that are not available for Azure-SSIS IR in Azure Synapse Analytics, please check the [limitations](https://aka.ms/AAfq9i3).

## Sections (read in order)

1. [Provision an Azure-SSIS integration runtime](<01_Provision_an_Azure_SSIS_integratio.md>)
2. [Provision an Azure-SSIS integration runtime - General settings page](<02_Provision_an_Azure_SSIS_integratio.md>)
3. [Provision an Azure-SSIS integration runtime - Deployment settings page](<03_Provision_an_Azure_SSIS_integratio.md>)
4. [Provision an Azure-SSIS integration runtime - Advanced settings page](<04_Provision_an_Azure_SSIS_integratio.md>)
5. [Provision an Azure-SSIS integration runtime - Connections pane](<05_Provision_an_Azure_SSIS_integratio.md>)
6. [Azure SSIS integration runtimes in the portal](<06_Azure_SSIS_integration_runtimes_in.md>)
7. [Related content](<07_Related_content.md>)
