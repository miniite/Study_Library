---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_use_sql_managed_instance_with_ir/02_Clean_up_SSISDB_logs"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure SQL Managed Instance with SQL Server Integration Services (SSIS) in Azure Data Factory or Azure Synapse Analytics - Clean up SSISDB logs

[← Provision Azure-SSIS IR with SSISDB hosted by Azure SQL Managed Instance](<01_Provision_Azure_SSIS_IR_with_SSISD.md>) · [overview ↑](<_index.md>) · section 2/2 of [Use Azure SQL Managed Instance with SQL Server Integration Services (SSIS) in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to use Azure SQL Managed Instance with SQL Server Integration Services (SSIS) in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir](https://learn.microsoft.com/en-us/azure/data-factory/how-to-use-sql-managed-instance-with-ir); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SSISDB logs retention policy are defined by below properties in [catalog.catalog_properties](https://learn.microsoft.com/en-us/sql/integration-services/system-views/catalog-catalog-properties-ssisdb-database):

- OPERATION_CLEANUP_ENABLED

    When the value is TRUE, operation details and operation messages older than RETENTION_WINDOW (days) are deleted from the catalog. When the value is FALSE, all operation details and operation messages are stored in the catalog. Note: a SQL Server job performs the operation cleanup.

- RETENTION_WINDOW

    The number of days that operation details and operation messages are stored in the catalog. When the value is -1, the retention window is infinite. Note: If no cleanup is desired, set OPERATION_CLEANUP_ENABLED to FALSE.

To remove SSISDB logs that are outside the retention window set by the administrator, you can trigger the stored procedure `[internal].[cleanup_server_retention_window_exclusive]`. Optionally, you can schedule SQL Managed Instance agent job execution to trigger the stored procedure.

## Related content

- [Execute SSIS packages by Azure SQL Managed Instance Agent job](<../how_to_invoke_ssis_package_managed_instance_a/_index.md>)
- [Set up Business continuity and disaster recovery (BCDR)](<../configure_bcdr_azure_ssis_integration_runtime/_index.md>)
- [Migrate on-premises SSIS workloads to SSIS in ADF](<../../13_Authoring_Deployment_and_Scenarios/scenario_ssis_migration_overview/_index.md>)
