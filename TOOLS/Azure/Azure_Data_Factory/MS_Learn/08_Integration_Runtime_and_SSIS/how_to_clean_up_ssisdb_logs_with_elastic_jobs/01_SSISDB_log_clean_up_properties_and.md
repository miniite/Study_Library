---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/how_to_clean_up_ssisdb_logs_with_elastic_jobs/01_SSISDB_log_clean_up_properties_and"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to clean up SSISDB logs automatically - SSISDB log clean-up properties and stored procedures

[← overview](<_index.md>) · [Clean up SSISDB logs automatically via ADF or Synapse Pipelines →](<02_Clean_up_SSISDB_logs_automatically.md>) · section 1/5 of [How to clean up SSISDB logs automatically](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - This article describes how to clean up SSIS project deployment and package execution logs stored in SSISDB by invoking the relevant SSISDB stored procedure automatically via Azure Data Factory, Azure SQL Managed Instance Agent, or Elastic Database Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs](https://learn.microsoft.com/en-us/azure/data-factory/how-to-clean-up-ssisdb-logs-with-elastic-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage SSIS package execution logs, you can configure SSISDB log clean-up properties by connecting to SSISDB hosted by your Azure SQL Database server/Managed Instance using SQL Server Management Studio (SSMS), see [Connecting to SSISDB](https://learn.microsoft.com/en-us/sql/integration-services/lift-shift/ssis-azure-deploy-run-monitor-tutorial?view=sql-server-ver15&preserve-view=true#connect-to-the-ssisdb-database). Once connected, on the **Object Explorer** window of SSMS, you can expand the **Integration Services Catalogs** node, right-click on the **SSISDB** subnode, and select the **Properties** menu item to open **Catalog Properties** dialog box. On the **Catalog Properties** dialog box, you can find the following SSISDB log clean-up properties:

- **Clean Logs Periodically**: Enables the clean-up of package execution logs, by default set to *True*.
- **Retention Period (days)**: Specifies the maximum age of retained logs (in days), by default set to *365* and older logs are deleted when the relevant SSISDB stored procedure is invoked.
- **Periodically Remove Old Versions**: Enables the clean-up of stored project versions, by default set to *True*.
- **Maximum Number of Versions per Project**: Specifies the maximum number of stored project versions, by default set to *10* and older versions are deleted when the relevant SSISDB stored procedure is invoked.

![SSISDB log clean-up properties](<../../_media/clean_up_logs_ssms_ssisdb_properties_a85f3f.png>)

Once SSISDB log clean-up properties are configured, you can invoke the relevant SSISDB stored procedure, `[internal].[cleanup_server_retention_window_exclusive]`, to clean up SSIS package execution logs.

To clean up SSIS job logs, you can invoke the relevant SSISDB stored procedure, `[internal].[cleanup_completed_jobs_exclusive]`. The retention period is by default set to 60 minutes and older logs are deleted when the stored procedure is invoked.

To clean up SSIS IR operation logs, you can invoke the relevant SSISDB stored procedure, `[internal].[cleanup_expired_worker]`. The retention period is by default set to 168 hours and older logs are deleted when the stored procedure is invoked.

These SSISDB stored procedures clean up different SSISDB tables:

| SSISDB stored procedures | SSISDB tables to clean up |
|--------------------------|---------------------------|
| `[internal].[cleanup_server_retention_window_exclusive]` | `[internal].[event_message_context_scaleout]`<br/>`[internal].[event_messages_scaleout]`<br/>`[internal].[executable_statistics]`<br/>`[internal].[execution_component_phases]`<br/>`[internal].[execution_data_statistics]`<br/>`[internal].[execution_data_taps]`<br/>`[internal].[execution_parameter_values]`<br/>`[internal].[execution_parameter_values_noncatalog]`<br/>`[internal].[execution_property_override_values]`<br/>`[internal].[execution_property_override_values_noncatalog]`<br/>`[internal].[executions]`<br/>`[internal].[executions_noncatalog]`<br/>`[internal].[extended_operation_info]`<br/>`[internal].[operation_messages]`<br/>`[internal].[operation_messages_scaleout]`<br/>`[internal].[operation_permissions]`<br/>`[internal].[operations]`<br/>`[internal].[validations]` |
| `[internal].[cleanup_completed_jobs_exclusive]` | `[internal].[job_worker_agents]`<br/>`[internal].[jobs]`<br/>`[internal].[tasks]` |
| `[internal].[cleanup_expired_worker]` | `[internal].[worker_agents]` |

These SSISDB stored procedures can also be invoked automatically on schedule via ADF, Azure SQL Managed Instance Agent, or Elastic Database Jobs.
