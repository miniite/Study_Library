---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_packages_azure_powershel"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up an Azure-SSIS IR in Azure Data Factory by using PowerShell

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up an Azure-SSIS Integration Runtime in Azure Data Factory with PowerShell so you can deploy and run SSIS packages in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-packages-azure-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This tutorial provides steps for using PowerShell to provision an Azure-SQL Server Integration Services (SSIS) Integration Runtime (IR) in Azure Data Factory (ADF). An Azure-SSIS IR supports:

- Running packages deployed into SSIS catalog (SSISDB) hosted by Azure SQL Database server/Managed Instance (Project Deployment Model)
- Running packages deployed into file system, Azure Files, or SQL Server database (MSDB) hosted by Azure SQL Managed Instance (Package Deployment Model)

After an Azure-SSIS IR is provisioned, you can use familiar tools to deploy and run your packages in Azure. These tools are already Azure-enabled and include SQL Server Data Tools (SSDT), SQL Server Management Studio (SSMS), and command-line utilities like [dtutil](https://learn.microsoft.com/en-us/sql/integration-services/dtutil-utility) and [AzureDTExec](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_azure_enabled_dtex/_index.md>).

For conceptual information on Azure-SSIS IRs, see [Azure-SSIS integration runtime overview](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/04_Azure_SSIS_integration_runtime.md#azure-ssis-integration-runtime>).

> **Note**
> This article demonstrates using Azure PowerShell to set up an Azure-SSIS IR. To use the Azure portal or an Azure Data Factory app to set up the Azure-SSIS IR, see [Tutorial: Set up an Azure-SSIS IR](<../tutorial_deploy_ssis_packages_azure/_index.md>). 

In this tutorial, you will:
> [!div class="checklist"]
> * Create a data factory.
> * Create an Azure-SSIS Integration Runtime.
> * Start the Azure-SSIS Integration Runtime.
> * Review the complete script.
> * Deploy SSIS packages.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create variables](<02_Create_variables.md>)
3. [Validate the connection to your database server](<03_Validate_the_connection_to_your_da.md>)
4. [Create an Azure-SSIS Integration Runtime](<04_Create_an_Azure_SSIS_Integration_R.md>)
5. [Start the Azure-SSIS Integration Runtime](<05_Start_the_Azure_SSIS_Integration_R.md>)
6. [Full script](<06_Full_script.md>)
7. [Monitor and manage your Azure-SSIS IR](<07_Monitor_and_manage_your_Azure_SSIS.md>)
8. [Deploy SSIS packages](<08_Deploy_SSIS_packages.md>)
