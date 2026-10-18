---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_migrate_ssis_job_ssms"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-migrate-ssis-job-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate SQL Server Agent jobs to ADF with SSMS

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-migrate-ssis-job-ssms)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes how to migrate SQL Server Integration Services (SSIS) jobs to Azure Data Factory pipelines/activities/triggers by using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-migrate-ssis-job-ssms](https://learn.microsoft.com/en-us/azure/data-factory/how-to-migrate-ssis-job-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

When [migrating on-premises SQL Server Integration Services (SSIS) workloads to SSIS in ADF](<../13_Authoring_Deployment_and_Scenarios/scenario_ssis_migration_overview/_index.md>), after SSIS packages are migrated, you can do batch migration of SQL Server Agent jobs with job step type of SQL Server Integration Services Package to Azure Data Factory (ADF) pipelines/activities/schedule triggers via SQL Server Management Studio (SSMS) **SSIS Job Migration Wizard**.

In general, for selected SQL agent jobs with applicable job step types, **SSIS Job Migration Wizard** can:

- map on-premises SSIS package location to where the packages are migrated to, which are accessible by SSIS in ADF.
    > **Note**
    > Package location of File System is supported only.
- migrate applicable jobs with applicable job steps to corresponding ADF resources as below:

|SQL Agent job object  |ADF resource  |Notes|
|---------|---------|---------|
|SQL Agent job|pipeline     |Name of the pipeline will be *Generated for \<job name>*. <br> <br> Built-in agent jobs are not applicable: <li> SSIS Server Maintenance Job <li> syspolicy_purge_history <li> collection_set_* <li> mdw_purge_data_* <li> sysutility_*|
|SSIS job step|Execute SSIS package activity|<li> Name of the activity will be \<step name>. <li> Proxy account used in job step will be migrated as Windows authentication of this activity. <li> *Execution options* except *Use 32-bit runtime* defined in job step will be ignored in migration. <li> *Verification* defined in job step will be ignored in migration.|
|schedule      |schedule trigger        |Name of the schedule trigger will be *Generated for \<schedule name>*. <br> <br> Below options in SQL Agent job schedule will be ignored in migration: <li> Second-level interval. <li> *Start automatically when SQL Server Agent starts* <li> *Start whenever the CPUs become idle* <li> *weekday* and *weekend day* &gt;time zone&lt; <br> Below are the differences after SQL Agent job schedule is migrated to ADF schedule trigger: <li> ADF Schedule Trigger subsequent run is independent of the execution state of the antecedent triggered run. <li> ADF Schedule Trigger recurrence configuration differs from Daily frequency in SQL agent job.|

- generate Azure Resource Manager (ARM) templates in local output folder, and deploy to data factory directly or later manually. For more information about ADF Resource Manager templates, see [Microsoft.DataFactory resource types](https://learn.microsoft.com/en-us/azure/templates/microsoft.datafactory/allversions).

## Prerequisites

The feature described in this article requires SQL Server Management Studio version 18.5 or higher. To get the latest version of SSMS, see [Download SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms).

## Migrate SSIS jobs to ADF

1. In SSMS, in Object Explorer, select SQL Server Agent, select Jobs, then right-click and select **Migrate SSIS Jobs to ADF**.
![Screenshot shows SQL Server Management Studio Object Explorer, where you can select Jobs, then Migrate S S I S Jobs to A D F.](<../_media/menu_2ae142.png>)

1. Sign In Azure, select Azure Subscription, Data Factory, and Integration Runtime. Azure Storage is optional, which is used in the package location mapping step if SSIS jobs to be migrated have SSIS File System packages.
![menu](<../_media/step1_2ecc32.png>)

1. Map the paths of SSIS packages and configuration files in SSIS jobs to destination paths where migrated pipelines can access. In this mapping step, you can:

    1. Select a source folder, then **Add Mapping**.
    1. Update source folder path. Valid paths are folder paths or parent folder paths of packages.
    1. Update destination folder path. Default is relative path to the default Storage account, which is selected in step 1.
    1. Delete a selected mapping via **Delete Mapping**.
![Screenshot shows the Map S S I S Package and Configuration Paths page, where you can add mapping.](<../_media/step2_37d66d.png>)
![Screenshot shows the Map S S I S Package and Configuration Paths page, where you can update the source and destination folder paths.](<../_media/step2_1_2c7157.png>)

1. Select applicable jobs to migrate, and configure the settings of corresponding *Executed SSIS Package activity*.

    - *Default Setting*, applies to all selected steps by default. For more information of each property, see *Settings tab* for the [Execute SSIS Package activity](<how_to_invoke_ssis_package_ssis_activity/_index.md>) when package location is *File System (Package)*.
    ![Screenshot shows the Select S S I S Jobs page, where you can configure the settings of corresponding Executed SSIS Package activity.](<../_media/step3_1_2728cb.png>)
    - *Step Setting*, configure setting for a selected step.
        
        **Apply Default Setting**: default is selected. Unselect to configure setting for selected step only.  
        For more information of other properties, see *Settings tab* for the [Execute SSIS Package activity](<how_to_invoke_ssis_package_ssis_activity/_index.md>) when package location is *File System (Package)*.
    ![Screenshot shows the Select S S I S Jobs page, where you can apply the default settings.](<../_media/step3_2_b6598c.png>)

1. Generate and deploy ARM template.
    1. Select or input the output path for the ARM templates of the migrated ADF pipelines. Folder will be created automatically if not exists.
    2. Select the option of **Deploy ARM templates to your data factory**:
        - Default is unselected. You can deploy generated ARM templates later manually.
        - Select to deploy generated ARM templates to data factory directly.
    ![Screenshot shows the Configure Migration page, where you can select or input the output path for the ARM templates of the migrated ADF pipelines and select the option of Deploy ARM templates to your data factory.](<../_media/step4_feeaa1.png>)

1. Migrate, then check results.
![Screenshot shows the Migration Result page, which displays the progress of the migration.](<../_media/step5_0944e8.png>)

## Related content

[Run and monitor pipeline](<how_to_invoke_ssis_package_ssis_activity/_index.md>)
