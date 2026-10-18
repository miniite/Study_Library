---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_use_sql_managed_instance_with_ir"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure SQL Managed Instance with SQL Server Integration Services (SSIS) in Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure SQL Managed Instance with SQL Server Integration Services (SSIS) in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

You can now move your SQL Server Integration Services (SSIS) projects, packages, and workloads to the Azure cloud. Deploy, run, and manage SSIS projects and packages on Azure SQL Database or SQL Managed Instance with familiar tools such as SQL Server Management Studio (SSMS). This article highlights the following specific areas when using Azure SQL Managed Instance with Azure-SSIS integration runtime (IR):

- [Provision an Azure-SSIS IR with SSIS catalog (SSISDB) hosted by Azure SQL Managed Instance](#provision-azure-ssis-ir-with-ssisdb-hosted-by-azure-sql-managed-instance)
- [Execute SSIS packages by Azure SQL Managed Instance Agent job](<../how_to_invoke_ssis_package_managed_instance_a/_index.md>)
- [Clean up SSISDB logs by Azure SQL Managed Instance Agent job](#clean-up-ssisdb-logs)
- [Azure-SSIS IR failover with Azure SQL Managed Instance](<../configure_bcdr_azure_ssis_integration_runtime/_index.md>)
- [Migrate on-premises SSIS workloads to SSIS in ADF](<../../13_Authoring_Deployment_and_Scenarios/scenario_ssis_migration_overview/_index.md>)

## Sections (read in order)

1. [Provision Azure-SSIS IR with SSISDB hosted by Azure SQL Managed Instance](<01_Provision_Azure_SSIS_IR_with_SSISD.md>)
2. [Clean up SSISDB logs](<02_Clean_up_SSISDB_logs.md>)
