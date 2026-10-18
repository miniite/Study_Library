---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/scenario_ssis_migration_overview/03_Migration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate on-premises SSIS workloads to SSIS in ADF or Synapse Pipelines - Migration

[← Assessment](<02_Assessment.md>) · [Additional resources →](<04_Additional_resources.md>) · section 3/4 of [Migrate on-premises SSIS workloads to SSIS in ADF or Synapse Pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Migrate on-premises SSIS workloads to SSIS in ADF.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview](https://learn.microsoft.com/en-us/azure/data-factory/scenario-ssis-migration-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Depending on the [storage types](#four-storage-types-for-ssis-packages) of source SSIS packages, the steps to migrate  **SSIS packages** and **SQL Server Agent jobs** that schedule SSIS package executions may vary.

It is also a practical way to use [SSIS DevOps Tools](https://learn.microsoft.com/en-us/sql/integration-services/devops/ssis-devops-overview), to do batch package redeployment to the migration destination.  

| **Package storage type** |How to migrate SSIS packages|How to migrate SSIS jobs|
|-|-|-|
|SSISDB|Redeploy packages via SSDT/SSMS to SSISDB hosted in Azure SQL or SQL Managed Instance. For more info, see [Deploying SSIS packages in Azure](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-deploy-run-monitor-tutorial). |<li> Migrate from SQL Server Agent on premises to SQL Managed Instance agent via scripts/manual copy. For more info, see [run SSIS packages via Azure SQL Managed Instance Agent](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/_index.md>) <li>Convert them into ADF pipelines/activities/triggers via scripts/SSMS/ADF portal. For more info, see [SSMS scheduling feature](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages-ssms).|
|File System|Redeploy them to file shares/Azure Files via dtinstall/dtutil/manual copy, or to keep in file systems to access via VNet/Self-Hosted IR. For more info, see [dtutil utility](https://learn.microsoft.com/en-us/sql/integration-services/dtutil-utility).|<li>Migrate from SQL Server Agent on premises to SQL Managed Instance agent via scripts/manual copy. For more info, see [run SSIS packages via Azure SQL Managed Instance Agent](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/_index.md>) <li> Migrate with [SSIS Job Migration Wizard in SSMS](<../../08_Integration_Runtime_and_SSIS/how_to_migrate_ssis_job_ssms.md>) <li>Convert them into ADF pipelines/activities/triggers via scripts/SSMS/ADF portal. For more info, see [SSMS scheduling feature](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages-ssms).|
|SQL Server (MSDB)|Export them to file systems/file shares/Azure Files via SSMS/dtutil. For more info, see [Exporting SSIS packages](https://learn.microsoft.com/en-us/sql/integration-services/service/package-management-ssis-service#import-and-export-packages).|Convert them into ADF pipelines/activities/triggers via scripts/SSMS/ADF portal. For more info, see [SSMS scheduling feature](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages-ssms).|
|Package Store|Export them to package store via SSMS/dtutil or redeploy them to package store via dtinstall/dtutil/manual copy. For more info, see [Manage packages with Azure-SSIS Integration Runtime package store](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_package_store/_index.md>).|<li>Migrate from SQL Server Agent on premises to SQL Managed Instance agent via scripts/manual copy. For more info, see [run SSIS packages via Azure SQL Managed Instance Agent](<../../08_Integration_Runtime_and_SSIS/how_to_invoke_ssis_package_managed_instance_a/_index.md>) <li> Convert them into ADF pipelines/activities/triggers via scripts/SSMS/ADF portal. For more info, see [SSMS scheduling feature](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-schedule-packages-ssms).|
