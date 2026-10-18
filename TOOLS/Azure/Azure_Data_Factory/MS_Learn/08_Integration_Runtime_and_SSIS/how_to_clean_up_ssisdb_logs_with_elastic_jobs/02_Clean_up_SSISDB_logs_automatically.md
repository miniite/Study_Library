---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_clean_up_ssisdb_logs_with_elastic_jobs/02_Clean_up_SSISDB_logs_automatically"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to clean up SSISDB logs automatically - Clean up SSISDB logs automatically via ADF or Synapse Pipelines

[← SSISDB log clean-up properties and stored procedures](<01_SSISDB_log_clean_up_properties_and.md>) · [Clean up SSISDB logs automatically via Azure SQL Managed Instance Agent →](<03_Clean_up_SSISDB_logs_automatically.md>) · section 2/5 of [How to clean up SSISDB logs automatically](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - This article describes how to clean up SSIS project deployment and package execution logs stored in SSISDB by invoking the relevant SSISDB stored procedure automatically via Azure Data Factory, Azure SQL Managed Instance Agent, or Elastic Database Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs](https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Regardless whether you use Azure SQL database server/Managed Instance to host SSISDB, you can always use ADF to clean up SSISDB logs automatically on schedule. To do so, you can prepare an Execute SSIS Package activity in ADF pipeline with an embedded package containing a single Execute SQL Task that invokes the relevant SSISDB stored procedures. See example 4) in our blog: [Run Any SQL Anywhere in 3 Easy Steps with SSIS in Azure Data Factory](https://techcommunity.microsoft.com/t5/sql-server-integration-services/run-any-sql-anywhere-in-3-easy-steps-with-ssis-in-azure-data/ba-p/2457244).

![SSISDB log clean-up via ADF](<../../_media/run_sql_ssis_activity_ssis_parameters_ss_a1775f.png>)

For the **SQLStatementSource** parameter, you can enter `EXEC internal.cleanup_server_retention_window_exclusive` to clean up SSIS package execution logs. 

To clean up SSIS job logs, you can add `EXEC internal.cleanup_completed_jobs_exclusive [@minutesToKeep=’Number of minutes to set as retention period’]`. 

To clean up SSIS IR operation logs, you can add `EXEC internal.cleanup_expired_worker [@hoursToKeep=’Number of hours to set as retention period’] `.

Once your ADF pipeline is prepared, you can attach a schedule trigger to run it periodically, see [How to trigger ADF pipeline on a schedule](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal#trigger-the-pipeline-on-a-schedule).
