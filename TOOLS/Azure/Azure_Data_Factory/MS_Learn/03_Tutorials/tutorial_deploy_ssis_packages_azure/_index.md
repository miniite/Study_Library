---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Provision the Azure-SSIS integration runtime in Azure Data Factory

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to provision the Azure-SSIS integration runtime in Azure Data Factory so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This tutorial provides steps for using the Azure portal to provision an Azure-SQL Server Integration Services (SSIS) integration runtime (IR) in Azure Data Factory (ADF). An Azure-SSIS IR supports:

- Running packages deployed into SSIS catalog (SSISDB) hosted by Azure SQL Database server/Managed Instance (Project Deployment Model)
- Running packages deployed into file system, Azure Files, or SQL Server database (MSDB) hosted by Azure SQL Managed Instance (Package Deployment Model)

After an Azure-SSIS IR is provisioned, you can use familiar tools to deploy and run your packages in Azure. These tools are already Azure-enabled and include SQL Server Data Tools (SSDT), SQL Server Management Studio (SSMS), and command-line utilities like [dtutil](https://learn.microsoft.com/en-us/sql/integration-services/dtutil-utility) and [AzureDTExec](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_azure_enabled_dtex/_index.md>).

For conceptual information on Azure-SSIS IRs, see [Azure-SSIS integration runtime overview](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>).

In this tutorial, you complete the following steps:

> [!div class="checklist"]
> * Create a data factory.
> * Provision an Azure-SSIS integration runtime.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create an Azure-SSIS integration runtime](<02_Create_an_Azure_SSIS_integration_r.md>)
3. [Provision an Azure-SSIS integration runtime - General settings page](<03_Provision_an_Azure_SSIS_integratio.md>)
4. [Provision an Azure-SSIS integration runtime - Deployment settings page](<04_Provision_an_Azure_SSIS_integratio.md>)
5. [Provision an Azure-SSIS integration runtime - Advanced settings page](<05_Provision_an_Azure_SSIS_integratio.md>)
6. [Provision an Azure-SSIS integration runtime - Connections pane](<06_Provision_an_Azure_SSIS_integratio.md>)
7. [Deploy SSIS packages](<07_Deploy_SSIS_packages.md>)
